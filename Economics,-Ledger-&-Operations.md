# Economics, Ledger & Operations

**Repository:** [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) | **Wiki Home:** [inference-exchange/wiki](https://github.com/qzyu999/inference-exchange/wiki/) | **Modules:** `inference_exchange/coordinator/`, `infra/`, `deploy/`

## Abstract

A decentralized compute marketplace is only sustainable if its unit economics work for both sides of the book: token consumers must achieve meaningful savings relative to centralized cloud APIs, and hardware providers must cover their amortized capital and electricity costs while earning positive yield. **Inference Exchange** ([qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange)) unlocks this surplus by resolving the **utilization paradox** of local AI hardware. While an individual prosumer machine running at an 8% solo duty cycle suffers from high amortized cost per token, pooling that same machine onto an exchange order book at 65% utilization—combined with continuous batching and sticky prefix caching—reduces unit token costs by over 90%. This page derives the formal hardware Total Cost of Ownership (TCO) and consumer cross-subsidy models, details the per-token streaming ledger backed by SQLite and Litestream, and documents the production deployment stack alongside current alpha limitations.

## Table of Contents

* **Abstract**
* **Theory Piece**
  * **1. Introduction: The Utilization Paradox of Local Silicon** *(Drafted Below)*
  * **2. Hardware TCO & Unified Memory Arbitrage Formulation** *(Drafted Below)*
    * **2.1 Amortized Hourly Cost Model**
    * **2.2 Unit Token Cost & Continuous Batching Scaling**
    * **2.3 Empirical Hardware vs. Cloud Arbitrage Matrix**
  * **3. Consumer Pricing Economics: Flat-Rate Breakage vs. Liquid Clearing** *(Drafted Below)*
    * **3.1 The Cross-Subsidy Trap in Flat-Rate SaaS**
    * **3.2 Multi-Turn Prefix Cache Economics**
  * **4. Streaming Settlement, Durable Ledger & Operational Boundaries** *(Drafted Below)*
    * **4.1 Per-Token Metering & Marketplace Take-Rate Split**
    * **4.2 Durable State Replication (`SQLite` + `Litestream`)**
    * **4.3 Known Alpha Limitations & Security Boundaries**
* **Computational Piece** *(Up Next — Piece 2)*
  * **1. Ledger & Billing Pipeline (`billing.py`, `exchange.db`, & `Litestream`)**
  * **2. Production Deployment Walkthrough (`Caddy`, `OpenTofu`, & `systemd`)**

## Theory Piece

### 1. Introduction: The Utilization Paradox of Local Silicon

A common objection to running large language models on local workstation hardware is that buying a \$5,000 to \$10,000 machine for a single developer is harder to justify than paying a cloud API per token. Taken in isolation, that objection is mathematically sound: a solo developer actively prompting a local coding agent for roughly 1.9 hours per day operates at an **8% duty cycle** ($U_{\text{solo}} = 0.08$). Because hardware depreciation is a fixed cost over time, leaving an accelerator idle for 92% of the day inflates the effective cost of every locally generated token.

At the same time, centralized cloud providers face the opposite constraint: datacenter GPUs (such as NVIDIA H100/B200 clusters) carry high capital acquisition costs (\$35,000 to \$40,000 per accelerator), strict datacenter thermal and power overhead (700 W TDP), and 70%–80% gross margin targets required to subsidize frontier training runs.

**Inference Exchange** ([qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange)) bridges this gap by pooling idle prosumer and workstation nodes—such as Apple Silicon M-series Macs with unified memory and desktop NVIDIA DGX Spark systems—into a shared liquidity pool. When an exchange coordinator raises a node's effective utilization from $U_{\text{solo}} = 8\%$ to a pooled duty cycle of $U_{\text{ex}} = 65\%$ and pairs it with continuous batching, the fixed capital cost is amortized across nearly an order of magnitude more tokens, dropping unit generation cost well below centralized cloud API rates.

### 2. Hardware TCO & Unified Memory Arbitrage Formulation

#### 2.1 Amortized Hourly Cost Model

Consider a hardware node with upfront acquisition cost $C_{\text{sys}}$ (in USD), depreciated linearly over an amortization horizon of $H$ years ($8760 \cdot H$ total clock hours) with a secondary-market residual resale fraction $r_{\text{res}} \in [0, 1)$.

If the machine serves active inference for a fraction $U \in (0, 1]$ of total clock hours, the amortized capital cost per **active operating hour** is:

$$C_{\text{capex}}(U) = \frac{C_{\text{sys}} \cdot \left(1 - r_{\text{res}}\right)}{8760 \cdot H \cdot U}$$

During active inference, the system draws average wall power $W_{\text{typ}}$ (in watts) billed at a local electricity tariff $P_{\text{elec}}$ (in USD per kWh). The hourly electrical operating cost is:

$$C_{\text{power}} = \frac{W_{\text{typ}}}{1000} \cdot P_{\text{elec}}$$

Combining capital depreciation and active power yields the total hourly operating cost $\text{TCO}_{\text{hr}}(U)$:

$$\text{TCO}_{\text{hr}}(U) = \frac{C_{\text{sys}} \cdot \left(1 - r_{\text{res}}\right)}{8760 \cdot H \cdot U} + \frac{W_{\text{typ}}}{1000} \cdot P_{\text{elec}}$$

Using standard benchmark parameters ($H = 3.0\text{ years}$, $r_{\text{res}} = 30\%$, and $P_{\text{elec}} = \$0.35/\text{kWh}$), an Apple M-series Max `128 GB` system ($C_{\text{sys}} = \$5,399$, $W_{\text{typ}} = 110\text{ W}$) incurs an effective hourly cost of **\$1.84/hr** at solo utilization ($U = 8\%$), which falls to **\$0.26/hr** when pooled on the exchange at $U = 65\%$.

#### 2.2 Unit Token Cost & Continuous Batching Scaling

Let $T_{\text{eff}}(c)$ denote a provider node's aggregate output throughput in tokens per second at concurrency level $c \ge 1$. Over one active hour ($3600\text{ seconds}$), the node generates $3600 \cdot T_{\text{eff}}(c)$ tokens. The marginal break-even cost per million output tokens ($\text{Cost}_{\text{1M}}$) is therefore:

$$\text{Cost}_{\text{1M}}\left(U, c\right) = \frac{\text{TCO}_{\text{hr}}(U)}{3600 \cdot T_{\text{eff}}(c)} \times 10^6$$

Because the exchange aggregates concurrent requests from multiple consumers ($c > 1$), the provider runtime (`vllm-mlx` or `vLLM` with PagedAttention) batches weight reads across simultaneous token streams. Increasing both utilization ($U_{\text{solo}} \to U_{\text{ex}}$) and batch concurrency ($c = 1 \to c_{\text{batch}}$) reduces unit token cost by the compound factor:

$$\frac{\text{Cost}_{\text{1M}}\left(U_{\text{ex}}, c_{\text{batch}}\right)}{\text{Cost}_{\text{1M}}\left(U_{\text{solo}}, 1\right)} = \frac{\text{TCO}_{\text{hr}}\left(U_{\text{ex}}\right)}{\text{TCO}_{\text{hr}}\left(U_{\text{solo}}\right)} \cdot \frac{T_{\text{eff}}(1)}{T_{\text{eff}}\left(c_{\text{batch}}\right)}$$

#### 2.3 Empirical Hardware vs. Cloud Arbitrage Matrix

Applying the TCO equations above across representative prosumer hardware configurations ($H = 3.0\text{ yr}$, $r_{\text{res}} = 30\%$, $P_{\text{elec}} = \$0.35/\text{kWh}$) illustrates where pooled local hardware undercuts commercial cloud APIs and where multi-node interconnect overhead creates a boundary:

| Scenario | Hardware System | Model & Quant Recipe | Single / Batched Decode (`tok/s`) | Solo Cost (`@ 8% Util`) | Exchange Cost (`@ 65% Util`) | Cloud API Output Price | Exchange Savings vs. Cloud |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`ARB-01`** | Apple M-series Max `128 GB` (`614 GB/s`, `110 W`) | `Qwen3.8-27B` (`Q4/Q6`) | `33.5` / `78.0` | \$15.22 / 1M | **\$0.93 / 1M** | \$3.00 / 1M | **+69.2%** |
| **`ARB-02`** | Apple M-series Ultra `256 GB` (`1,200 GB/s`, `185 W`) | `Qwen3.8-27B` (`Q8 Lossless`) | `36.2` / `96.0` | \$24.69 / 1M | **\$1.28 / 1M** | \$3.00 / 1M | **+57.2%** |
| **`ARB-03`** | NVIDIA DGX Spark `128 GB` (Single Node) | `Qwen3.8-27B` (`FP4/FP8`) | `15.8` / `64.0` | \$28.28 / 1M | **\$1.03 / 1M** | \$3.00 / 1M | **+65.8%** |
| **`ARB-04`** | NVIDIA DGX Spark `128 GB` (Single Node) | `gpt-oss-120b` (MoE) | `24.8` / `198.4` | \$18.07 / 1M | **\$0.34 / 1M** | \$0.40 / 1M | **+15.7%** |
| **`ARB-05`** | Apple M-series Ultra `256 GB` (`1,200 GB/s`, `185 W`) | `GLM-5.3-Flash` (`320B` MoE) | `88.0` / `195.0` | \$10.19 / 1M | **\$0.65 / 1M** | \$0.50 / 1M | -29.8% *(Privacy / Low-Latency Premium)* |

### 3. Consumer Pricing Economics: Flat-Rate Breakage vs. Liquid Clearing

#### 3.1 The Cross-Subsidy Trap in Flat-Rate SaaS

On the demand side, retail AI subscriptions are predominantly sold in stepped flat-rate tiers (\$20/month standard plans up to \$100–\$200/month power tiers). Because language model inference has a non-zero marginal compute cost per token, bundling all users into flat monthly pricing creates a **gym-membership cross-subsidy**:

* **Everyday Consumers (Bottom 90% of Users):** Generate `0.45M to 1.9M tokens/month` across daily chat, summarization, and drafting. At wholesale exchange clearing rates, this workload costs **\$0.65 to \$2.80/month**, meaning a \$20 to \$60 subscription represents an 85%+ overpayment in unused quota breakage.
* **Heavy Agentic Programmers (Top 10% of Users):** Run continuous automated repository loops consuming `51M to 380M+ tokens/month` (\$52 to \$691/month in wholesale compute), extracting surplus subsidized by light users until rate-limit ceilings throttle their throughput.

Furthermore, whereas businesses deduct API token expenditures as pre-tax operating expenses, individual consumers pay for flat-rate subscriptions out of post-tax personal income—requiring $\frac{1}{1 - \tau_{\text{marginal}}}$ in pre-tax earnings (nearly \$2.00 of gross salary per \$1.00 of subscription fee in high-tax jurisdictions) to fund unused monthly quota. Clearing tokens directly at wholesale spot prices eliminates subscription breakage and allows prosumers who contribute idle hardware to offset their own consumption.

#### 3.2 Multi-Turn Prefix Cache Economics

In multi-turn agentic coding and tool-use loops, the input prompt grows linearly with conversation depth, producing high input-to-output token ratios ($8:1$ to $32:1$). When the coordinator's $1.2\times$ session-affinity bonus (`strategy.py`) routes consecutive turns of a session back to the same provider node, the provider's local KV prefix trie achieves an average warm cache hit rate of $\eta_{\text{cache}} \approx 80\%$:

$$C_{\text{turn}}\left(\eta_{\text{cache}}\right) = N_{\text{in}} \cdot \left[\left(1 - \eta_{\text{cache}}\right) P_{\text{in,cold}} + \eta_{\text{cache}} P_{\text{in,cached}}\right] + N_{\text{out}} \cdot P_{\text{out}}$$

By avoiding repeated cold prefill across `16k` to `32k` token contexts, session-affine routing reduces total multi-turn session cost by 70%–90% compared to stateless API calls.

### 4. Streaming Settlement, Durable Ledger & Operational Boundaries

#### 4.1 Per-Token Metering & Marketplace Take-Rate Split

Every request routed through the coordinator is metered at the token level and settled in the exchange ledger (`inference_exchange/coordinator/`):

* **Gross Request Charge:** For a completed request $r$ consuming $N_{\text{in}}$ input tokens and $N_{\text{out}}$ streamed output tokens on provider $p$, the consumer account is debited:
  $$\Delta B_{\text{consumer}}(r) = -\left(\frac{N_{\text{in}}}{10^6} P_{p,\text{in}} + \frac{N_{\text{out}}}{10^6} P_{p,\text{out}}\right)$$
* **Provider Payout & Protocol Fee:** The exchange operates as a zero-CapEx marketplace with a take rate $\phi = 0.10$ (10%). The matched provider is credited 90% of the gross settlement value, while the exchange retains 10%:
  $$\Delta B_{\text{provider}}(r) = (1 - \phi) \cdot \left|\Delta B_{\text{consumer}}(r)\right| = 0.90 \cdot \left|\Delta B_{\text{consumer}}(r)\right|$$

#### 4.2 Durable State Replication (`SQLite` + `Litestream`)

To keep operational complexity low while preserving transactional integrity for balances, API keys (`sk-ie-...`), and provider settlement records, the coordinator persists state in an embedded **SQLite** database (`~/.inference-exchange/exchange.db`) running in Write-Ahead Logging (`WAL`) mode:

* **Single-Node ACID Transactions:** Account quota checks and post-stream token debits execute as atomic local SQLite transactions without external database network hops, keeping coordinator overhead well within the sub-50 ms routing budget.
* **Continuous Replication via `Litestream`:** In production deployments (`infra/`, `deploy/`), `Litestream` hooks into the SQLite WAL stream and continuously replicates incremental WAL frames to S3-compatible object storage, enabling point-in-time recovery across coordinator restarts or VM migrations.
* **Edge Ingress & Provisioning:** Public traffic is terminated via `Caddy` (automated TLS and WebSocket reverse proxying), while coordinator VM instances and systemd units are provisioned declaratively via `OpenTofu` (`infra/`).

#### 4.3 Known Alpha Limitations & Security Boundaries

In accordance with **Principle P2 (*Make the system transparent*)** and **Principle P3 (*A claim is not evidence*)**, the current alpha implementation (`docs/known-limitations.md`) documents several operational and security boundaries that operators and developers should account for:

1. **Unweighted Network Latency:** The coordinator's scoring function evaluates provider generation speed ($T_p$) and load factor ($L_p$), but does not yet measure round-trip network latency (geographic distance) between the consumer and provider.
2. **Unenforced Context Window Ceilings (`n_ctx`):** The coordinator does not currently validate whether a consumer's prompt token length fits within a specific provider's configured `n_ctx` window prior to dispatch; oversized prompts may be truncated by the downstream runner.
3. **Soft Session Affinity:** The $1.2\times$ session-affinity multiplier in `strategy.py` is a soft scoring preference rather than a hard pin. On the standard `/v1/chat/completions` path, a cheaper or less loaded provider can outscore the prior session host, losing KV-cache locality. On the `/v1/confidential/infer` path, encrypted envelopes are cryptographically bound to a specific target provider's `encryption_public_key`, requiring strict provider pinning so the selected node holds the matching private key.
4. **Platform Admission & Hardened Binary Packaging:** While the `L2 Hardened` profile (`PT_DENY_ATTACH`, Hardened Runtime, SIP, and `RLIMIT_CORE = 0`) is implemented in the native `ocip-llama-server` binary (`provider-hardened/build.sh`) for macOS on Apple Silicon, running the raw Python server (`python -m ocip_server.server`) does not invoke native process hardening, and the alpha coordinator hub does not yet cryptographically reject self-reported `--trust hardened` flags from non-macOS hosts. Additionally, on the `/v1/confidential/infer` path, input token billing currently relies on client-supplied `estimated_input_tokens` unless bounded by server-side ciphertext size checks.
