# Market Microstructure & Smart Order Routing

**Repository:** [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) | **Wiki Home:** [inference-exchange/wiki](https://github.com/qzyu999/inference-exchange/wiki/) | **Module:** `inference_exchange/coordinator/matching/`

## Abstract

Standard LLM routers treat provider selection as a static lookup table: a consumer picks a model name, and the proxy forwards the request down a hardcoded fallback list at a fixed price. **Inference Exchange** ([qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange)) replaces static routing with a continuous, multi-attribute order book. Providers publish live asks (`ProviderOffer`) describing their supported models, output price per million tokens, measured generation throughput, current load factor, reputation, and verified trust level. Consumers submit orders (`Order`) with explicit execution constraints and preference profiles (`balanced`, `cheapest`, `fastest`, or `most_secure`). This page develops the formal market microstructure of the exchange—from hard constraint admission (`ROUTE-001` and `ROUTE-002`) to the normalized sub-score functions, reputation scaling, and session-affinity bonuses implemented in `inference_exchange/coordinator/matching/strategy.py`—and shows how hardware specialization naturally separates compute-bound prefill from bandwidth-bound decode.

## Table of Contents

* **Abstract**
* **Theory Piece**
  * **1. Introduction: Static Routers vs. Multi-Attribute Order Books** *(Drafted Below)*
  * **2. Order Book State Space & Hard Constraint Admission** *(Drafted Below)*
    * **2.1 Provider Offer & Consumer Order Tuples**
    * **2.2 Hard Admission Filters (`ROUTE-001` & `ROUTE-002`)**
  * **3. Multi-Attribute Scoring Formulation** *(Drafted Below)*
    * **3.1 Rational & Linear Sub-Score Normalization**
    * **3.2 Preference Weight Profiles**
    * **3.3 Reputation Scaling & KV-Cache Session Affinity**
  * **4. Clearing Strategies & Hardware Specialization** *(Drafted Below)*
    * **4.1 Continuous Greedy Clearing vs. Batch Auctions**
    * **4.2 Prefill vs. Decode Microstructure**
* **Computational Piece** *(Up Next — Piece 2)*
  * **1. Coordinator Matching Pipeline (`strategy.py` & `provider_hub.py`)**
  * **2. Empirical Walkthrough: Scoring Heterogeneous Providers**

## Theory Piece

### 1. Introduction: Static Routers vs. Multi-Attribute Order Books

In a conventional financial exchange, a limit order book matches buyers and sellers along a single primary dimension—price—subject to time priority. Compute inference, however, is a **multi-attribute service good**. Two providers serving the exact same open-weights model checkpoint (for example, `Qwen3.8-27B` or `Llama-3.1-70B`) are not interchangeable solely by price:

* **Latency & Throughput Variance:** A lightly loaded workstation or datacenter node streaming at 90 tokens/sec delivers a qualitatively different interactive coding experience than a congested node generating 12 tokens/sec.
* **Security & Attestation Asymmetry:** A hobbyist spot node running an unverified binary (`L0 Open`) cannot substitute for a hardware-attested Apple Silicon node enforcing macOS Hardened Runtime and end-to-end X25519 encryption (`L3 Confidential`) when the prompt contains proprietary source code or regulated records.
* **Stateful KV-Cache Locality:** Unlike stateless HTTP requests, multi-turn agentic conversations accumulate a large key-value (KV) prefix cache in accelerator memory. Routing turn $t+1$ back to the same provider that served turn $t$ avoids recomputing the prompt prefill.

Because of these three properties, an inference exchange cannot clear strictly on lowest price. Instead, the coordinator must evaluate each incoming request against active provider offers using a **constrained multi-attribute utility function** that enforces hard safety boundaries first and optimizes weighted performance trade-offs second.

### 2. Order Book State Space & Hard Constraint Admission

#### 2.1 Provider Offer & Consumer Order Tuples

At any instant $t$, the supply side of the order book consists of a set of active provider offers $\mathcal{P}_t = \{p_1, p_2, \dots, p_n\}$. Each `ProviderOffer` $p \in \mathcal{P}_t$ is characterized by the tuple:

$$p = \left( \mathcal{M}_p, P_p, T_p, c_p, L_p, R_p, K_p \right)$$

where:

* $\mathcal{M}_p$: Set of model identifiers currently loaded or servable by provider $p$.
* $P_p \ge 0$: Ask price in USD per million output tokens (`price_per_mtok_output`).
* $T_p \ge 0$: Measured generation throughput in tokens per second (`measured_throughput_tps`).
* $c_p \in \{0, 1, 2, 3\}$: Verified OCIP confidence level (`confidence_level.value`, corresponding to `L0` through `L3`).
* $L_p \in [0, 1]$: Current utilization load factor (`load_factor`, ratio of active requests to total concurrency slots).
* $R_p \in [0, 1]$: Historical reliability and completion reputation score (`reputation_score`).
* $K_p \in \mathbb{Z}_{\ge 0}$: Remaining available concurrency slots (`remaining_slots`).

On the demand side, an incoming consumer request is represented as an `Order` tuple:

$$r = \left( m_r, P_{\max}, c_{\min}, \pi_r, a_r, t_r \right)$$

where $m_r$ is the target model, $P_{\max}$ is the optional maximum price ceiling (`max_price_per_mtok`), $c_{\min}$ is the minimum acceptable trust tier (`min_confidence`), $\pi_r \in \{\texttt{balanced}, \texttt{cheapest}, \texttt{fastest}, \texttt{most\_secure}\}$ is the routing preference, $a_r$ is the optional prior provider ID for session affinity (`session_affinity_provider_id`), and $t_r$ is the submission timestamp (`submitted_at`).

#### 2.2 Hard Admission Filters (`ROUTE-001` & `ROUTE-002`)

Before any continuous scoring takes place, the matching engine applies four strict boolean admission filters. A candidate provider $p$ is immediately rejected (assigned a sentinel score of $-1$) if any of the following conditions fail:

1. **No Silent Trust Downgrade (`ROUTE-001` / Principle P1):** The provider's confidence level must meet or exceed the order's minimum requirement:
   $$c_p \ge c_{\min}$$
   A cheaper or faster provider at a lower trust tier is never substituted when a consumer requests `hardened` (`L2`) or `confidential` (`L3`) execution.
2. **Hard Price Ceiling (`ROUTE-002`):** If the consumer specifies a maximum bid price $P_{\max}$, any ask exceeding that ceiling is filtered out:
   $$P_p \le P_{\max}$$
3. **Model Compatibility:** Unless the order specifies `"default"`, the requested model must be present in the provider's active set:
   $$m_r \in \mathcal{M}_p$$
4. **Liveness & Concurrency Capacity:** The provider must be marked available (`is_available == True`) and have at least one open execution slot:
   $$K_p > 0$$

We denote the subset of providers passing all four hard constraints for order $r$ as the **eligible set** $\mathcal{E}(r) \subseteq \mathcal{P}_t$.

### 3. Multi-Attribute Scoring Formulation

#### 3.1 Rational & Linear Sub-Score Normalization

For every eligible provider $p \in \mathcal{E}(r)$, the coordinator maps raw physical and economic metrics—which have incompatible units and unbounded ranges—onto the unit interval $[0, 1]$ via four sub-score functions:

* **Price Sub-Score ($s_{\text{price}}$):** Mapped via an inverse rational decay so that zero-cost spot compute achieves $1.0$, \$1.00/Mtok achieves $0.5$, and higher prices decay smoothly toward $0$:
  $$s_{\text{price}}(p) = \frac{1.0}{1.0 + P_p}$$
* **Speed Sub-Score ($s_{\text{speed}}$):** Mapped via a Michaelis-Menten saturation curve with a half-saturation constant of $10.0$ tokens/sec, rewarding rapid throughput improvements across interactive decoding speeds (10 to 100+ tok/s) while preventing extreme batch numbers from dominating all other terms:
  $$s_{\text{speed}}(p) = \frac{T_p}{10.0 + T_p}$$
* **Trust Sub-Score ($s_{\text{trust}}$):** Normalized linearly across the confidence tier scale:
  $$s_{\text{trust}}(p) = \frac{c_p}{4.0}$$
* **Load Sub-Score ($s_{\text{load}}$):** Rewards providers with greater headroom to minimize queuing jitter:
  $$s_{\text{load}}(p) = 1.0 - L_p$$

#### 3.2 Preference Weight Profiles

The consumer's routing preference $\pi_r$ selects a convex weight vector $\mathbf{w}(\pi_r) = \left(w_{\text{price}}, w_{\text{speed}}, w_{\text{trust}}, w_{\text{load}}\right)$ satisfying $\sum_k w_k = 1.0$:

| Preference Mode ($\pi_r$) | Price Weight ($w_{\text{price}}$) | Speed Weight ($w_{\text{speed}}$) | Trust Weight ($w_{\text{trust}}$) | Load Weight ($w_{\text{load}}$) | Target Workload Profile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`balanced`** *(Default)* | `0.35` | `0.25` | `0.20` | `0.20` | General application traffic and default SDK calls |
| **`cheapest`** | `0.60` | `0.15` | `0.10` | `0.15` | Bulk evaluation, synthetic data generation, offline batch jobs |
| **`fastest`** | `0.10` | `0.60` | `0.10` | `0.20` | Interactive coding agents, low-latency chat, real-time voice |
| **`most_secure`** | `0.10` | `0.10` | `0.60` | `0.20` | Regulated enterprise workflows, private codebases, sensitive data |

The weighted linear combination yields the **base score** $S_{\text{base}}(p, r) \in [0, 1]$:

$$S_{\text{base}}(p, r) = w_{\text{price}} s_{\text{price}}(p) + w_{\text{speed}} s_{\text{speed}}(p) + w_{\text{trust}} s_{\text{trust}}(p) + w_{\text{load}} s_{\text{load}}(p)$$

#### 3.3 Reputation Scaling & KV-Cache Session Affinity

Two multiplicative modifiers adjust $S_{\text{base}}(p, r)$ to account for historical reliability and multi-turn state locality:

1. **Reputation Discount Factor:** Rather than allowing a brand-new or flaky node to win purely on a low ask price, the base score is scaled by $(0.5 + 0.5 R_p)$, bounding the penalty of a zero-reputation node to $50\%$ of its raw score while a proven node ($R_p = 1.0$) retains $100\%$:
   $$S_{\text{rep}}(p, r) = S_{\text{base}}(p, r) \cdot \left(0.5 + 0.5 R_p\right)$$
2. **Session Affinity Bonus:** If the consumer request carries a session identifier whose prior turn was served by provider $p$ ($a_r = \text{id}(p)$), the coordinator applies a $1.2\times$ ($+20\%$) affinity multiplier:
   $$S_{\text{final}}(p, r) = S_{\text{rep}}(p, r) \cdot \begin{cases} 1.2 & \text{if } a_r = \text{id}(p) \\ 1.0 & \text{otherwise} \end{cases}$$

Notice that session affinity is intentionally modeled as a **soft $20\%$ bonus** rather than a hard pin: if the previously used provider becomes heavily congested ($L_p \to 1$) or significantly underperforms an newly available node, another eligible provider can still outscore it.

### 4. Clearing Strategies & Hardware Specialization

#### 4.1 Continuous Greedy Clearing vs. Batch Auctions

The matching engine in `inference_exchange/coordinator/matching/strategy.py` supports two clearing mechanisms over $S_{\text{final}}(p, r)$:

* **Continuous Greedy Strategy (`GreedyStrategy`):** Incoming orders are sorted in first-in, first-out (FIFO) order by `submitted_at` timestamp $t_r$. Each order $r$ is immediately assigned to the highest-scoring eligible provider:
  $$p^*(r) = \arg\max_{p \in \mathcal{E}(r)} S_{\text{final}}(p, r)$$
  Upon assignment, the winning provider's available capacity $K_{p^*}$ is decremented and its load factor $L_{p^*}$ updates before the next order is evaluated. This achieves sub-50 ms routing latency for interactive streams.
* **Windowed Batch Auction (`BatchAuctionStrategy`):** Rather than clearing one request at a time, the coordinator collects orders over a short time window and solves for a joint assignment across the batch, preventing early low-priority requests from exhausting scarce high-trust or high-speed slots needed by concurrent orders.

#### 4.2 Prefill vs. Decode Microstructure

When heterogeneous hardware connects to the same order book, the scoring equations naturally induce **hardware specialization** across the two phases of LLM execution:

| Workload Phase | Physical Bottleneck | Optimal Hardware Class | Representative Throughput | Microstructure Routing Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Cold Long-Context Prefill** (`16k–64k` RAG / repo ingest) | Compute TFLOPS (dense matrix-matrix multiply) | NVIDIA DGX Spark `128 GB` (`FP4` Tensor Cores, `vLLM`) | `2,053–2,442 tok/s` prefill | High FP4 compute crushes time-to-first-token (TTFT) by 2.5x–3x over consumer unified memory |
| **Warm Prefix-Cached Agent Loop** | Memory bandwidth + prefix trie hit rate | Apple M-series Max `128 GB` (`614 GB/s` unified memory, `vllm-mlx`) | `1,450 tok/s` warm / `33–135 tok/s` decode | Zero-copy unified memory holds deep KV prefix trees at ~105 W wall power; $1.2\times$ session affinity keeps agent loops pinned |
| **Frontier MoE Interactive Decode** (`120B–320B` models) | Monolithic RAM capacity + memory bandwidth | Apple M-series Ultra `256 GB` (`1,200 GB/s` unified memory) | `88–195 tok/s` decode | Fits 180 GB+ quantized MoE weights in a single address space without multi-node network tensor-parallel latency |
| **High-Concurrency Batch Clearing** (`c=8` to `c=32`) | Continuous batching & PagedAttention | NVIDIA DGX Spark `128 GB` (`vLLM` + `CUDAGraph`) | `198.4 tok/s` aggregate decode | Amortizes hardware TCO across concurrent streams, driving ask price $P_p$ down for `cheapest` preference orders |
