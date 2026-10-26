**Repository:** [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) | **Issue Tracker:** [inference-exchange/issues](https://github.com/qzyu999/inference-exchange/issues) | **Wiki Home:** [inference-exchange/wiki](https://github.com/qzyu999/inference-exchange/wiki/) | **Modules:** `web/`, `inference_exchange/cli/`, `inference_exchange/client/`, `notebooks/`

## Abstract

Building an open marketplace for confidential AI inference requires evolving across three distinct engineering horizons: establishing a working end-to-end clearinghouse (**Public Alpha**), hardening every cryptographic and admission boundary against adversarial operators (**Public Beta**), and scaling to global liquidity, custom hardware kernels, and cross-provider state (**Future Protocol Vision**). In accordance with **Principle P2 (*Make the system transparent*)** and **Principle P3 (*A claim is not evidence*)**, **Inference Exchange** ([qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange)) tracks its architectural gap between protocol specification and current code openly in its public issue tracker. This page documents the complete end-to-end product surface as it exists in the repository today—spanning the Next.js web console (`web/`), the `ie` and `ie-agent` CLIs, the OpenAI SDK transport plugin, hybrid cloud-and-local supply adapters, and empirical evaluation notebooks—and formalizes the mathematical and systems roadmap driving the next stages of the protocol.

## Table of Contents

* **Abstract**
* **Theory Piece**
  * **1. Introduction: Universal Router Meets Decentralized Compute Exchange**
  * **2. Stage I — Public Alpha: End-to-End Clearing & Current Stabilization (`#1`)**
    * **2.1 Shipped Foundation**
    * **2.2 Active Alpha Blocker Matrix (`ROUTE`, `PROV`, `TRANS`, `BILL`)**
  * **3. Stage II — Public Beta: Adversarial Hardening & Verified Admission**
    * **3.1 Cryptographic Attestation & Session Pinning (`PROV-006`)**
    * **3.2 Automated Exploit Simulation & Resilient Fallback Routing**
  * **4. Stage III — Future Protocol Vision: Global Clearing, Custom Kernels & Distributed State**
    * **4.1 Purchasing-Power Regional Clearing Floors (`#102`) & Latency-Aware Routing (`#103`)**
    * **4.2 Encrypted Cross-Node KV-Cache Migration (`#100`) & Distributed Apple Silicon (`#79`)**
    * **4.3 `IE-Kernel` Hardware-Specialized Runtime (`#45`), System 1 Routing (`#72`), & Stablecoin Settlement (`#44`)**
* **Computational Piece**
  * **1. End-to-End Product Surface (`web/`, `cli/`, `client/`, `providers/`)**
    * **1.1 Next.js Web Console & Three-Tier Price Sliders (`web/`)**
    * **1.2 Consumer CLI (`ie`), SDK Transport Plugin (`ExchangeClient`), & Agent Integrations**
    * **1.3 Hybrid Supply Pipeline: Hosted API Adapters + Local Hardware (`ie-agent`)**
  * **2. Empirical Evaluation Suite (`notebooks/01`–`04`)**

## Theory Piece

### 1. Introduction: Universal Router Meets Decentralized Compute Exchange

A central design insight of [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) ([Issue #46](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/46)) is that a peer-to-peer hardware marketplace cannot succeed if it suffers from a cold-start liquidity problem when local machines go offline. Conversely, a purely centralized API aggregator (such as OpenRouter or LiteLLM) cannot access low-cost idle unified memory or offer hardware-attested blind routing.

Inference Exchange unifies both models into a single **hybrid order book**:

* **Commercial Hosted Liquidity (Baseline Depth):** Built-in provider adapters continuously poll live pricing, latency, and capability metadata (`context_length`, tool calling, vision support) from commercial endpoints including `Fireworks`, `Together AI`, `OpenRouter`, and `DeepInfra`, enriched with model card specifications from HuggingFace ([Issue #40](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/40), [Issue #42](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/42), [Issue #43](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/43), [Issue #66](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/66)). Consumers can also supply their own upstream credentials (`BYOK` in [Issue #67](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/67)) while respecting **Principle P5 (*Users keep their own keys*)**.
* **Decentralized Hardware Liquidity (Price & Privacy Arbitrage):** Independent operators running Apple Silicon M-series workstations (`llama-server`, `vllm-mlx`, or the native `ocip-llama-server` binary) and NVIDIA DGX Spark systems (`vLLM`) connect via WebSocket (`ie-agent`) and undercut cloud ask prices while offering `L2 Hardened` and `L3 Confidential` execution tiers.

Because every provider—hosted or local—is normalized into the same `ProviderOffer` schema, the coordinator clears requests across both pools seamlessly.

### 2. Stage I — Public Alpha: End-to-End Clearing & Current Stabilization (`#1`)

The **Public Alpha** milestone (tracked under meta-issue [Issue #1](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/1)) establishes the complete request-to-settlement lifecycle while isolating the remaining P0 gaps required before untrusted public traffic is admitted.

#### 2.1 Shipped Foundation

The following subsystems are implemented and verified in the repository today:

* **Normative Threat Model & Documentation:** Formal L2 hardened host security boundaries ([Issue #2](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/2)), pentest and verification guide ([PR #37](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/pull/37)), and requirement trace IDs (`ROUTE-*`, `PROV-*`, `TRANS-*`, `BILL-*`).
* **Blind Confidential Relay & Transport Plugin:** Ciphertext-only coordinator relay on `/v1/confidential/infer` ([Issue #21](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/21), [Issue #28](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/28)) paired with the client-side OpenAI SDK transport plugin ([Issue #29](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/29)) that performs `X25519` encryption and `ocip_encrypted_token` SSE stream decryption transparently.
* **Three-Tier Reference Pricing & Cache Telemetry:** Live multi-provider ingestion of **Input**, **Output**, and **Cached Input** token prices ([Issue #40](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/40), [Issue #42](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/42)), enriched transaction records ([Issue #39](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/39)), and real KV-cache hit reporting from `llama-server` backends (`cached_tokens` in [Issue #47](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/47), [Issue #48](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/48)).

#### 2.2 Active Alpha Blocker Matrix (`ROUTE`, `PROV`, `TRANS`, `BILL`)

In keeping with **Principle P3 (*A claim is not evidence*)**, the table below lists the active engineering issues closing the gap between self-asserted alpha behavior and enforced production guarantees:

| Subsystem | Requirement / Issue | Current Alpha Behavior | Target Alpha-Complete Enforcement |
| :--- | :--- | :--- | :--- |
| **Provider Admission** | `PROV-004` / `PROV-005` ([#85](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/85), [#98](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/98)) | `ie-agent` defaults to `--trust hardened` and spawns `python -m ocip_server.server` without coordinator verification | Launch code-signed/notarized `ocip-llama-server` (`ocip_harden`) and enforce verified `admitted` floor in `ProviderHub` |
| **Dynamic Throughput Scoring** | `ROUTE-005` ([#95](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/95)) | `TPSTracker` records rolling EMA throughput, but `ProviderHub` scores offers using static registration TPS | Wire live `TPSTracker.get_effective_tps()` directly into `ProviderOffer.measured_throughput_tps` |
| **Three-Tier Price Ceilings** | `ROUTE-002` ([#52](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/52), [#92](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/92)) | Matching filters on `max_price_per_mtok` (output tokens), while UI exposes Input, Output, and Cached sliders | Enforce joint admission filter across $P_{\text{in}} \le P_{\max,\text{in}}$, $P_{\text{out}} \le P_{\max,\text{out}}$, and $P_{\text{cache}} \le P_{\max,\text{cache}}$ |
| **Quota & Stream Cancellation** | `BILL-001` / `BILL-002` ([#90](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/90), [#91](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/91)) | Concurrent requests can pass initial balance check before debit; client disconnects do not halt provider generation | Pre-reserve estimated token cost before dispatch and emit `CancelRequest` over WebSocket on client disconnect |
| **Storage Concurrency** | `BILL-003` ([#84](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/84)) | Shared SQLite connection in `Store` accessed across async coroutines without a mutex | Synchronize write transactions with an `asyncio.Lock` and per-thread connection pooling |
| **Browser Chat Confidentiality** | `TRANS-002` ([#87](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/87)) | Browser chat UI routes through `/v1/chat/completions` while displaying confidential badges | Implement WebCrypto `X25519` client-side encryption in `web/` (`ocip.ts`) or scope badge strictly to E2E SDK requests |

### 3. Stage II — Public Beta: Adversarial Hardening & Verified Admission

While Public Alpha focuses on functional correctness, **Public Beta** assumes an adversarial environment in which malicious providers attempt to spoof trust tiers, replay attestation tokens, or under-deliver throughput.

#### 3.1 Cryptographic Attestation & Session Pinning (`PROV-006`)

To graduate `L3 Confidential` from developer preview to production enforcement, Public Beta wires four cryptographic gates into the coordinator admission pipeline:

1. **Live Apple `DCAppAttestService` Verification (`PROV-006`):** `ProviderHub` validates the Apple Secure Enclave certificate chain and fresh `attestation_nonce` signature before marking `admitted = True` ([Issue #19](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/19), [Issue #22](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/22), [Issue #86](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/86)).
2. **Linux / NVIDIA DGX Spark (`GB10`) Attestation:** Extends `L2`/`L3` runtime hardening and hardware attestation to ARM64 Linux and NVIDIA Grace Blackwell desktop nodes via `PR_SET_DUMPABLE`, Yama `ptrace_scope`, Landlock/seccomp profiles, and GPU/TPM attestation ([Issue #65](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/65)).
3. **Authenticated Handshake & Strict Confidential Session Pinning:** Binds each `/v1/confidential/infer` session handshake (`SessionInit` / `SessionAccept` in [Issue #25](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/25)) to the exact admitted provider whose `encryption_public_key` sealed the request, enforcing monotonic sequence numbers (`seq_num`) to prevent packet replay ([Issue #88](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/88)).
4. **Ciphertext-Bound Input Metering:** Prevents malicious clients from passing `estimated_input_tokens = 0` on confidential requests by enforcing a server-side lower bound derived from authenticated provider usage or UTF-8 byte length of the AEAD payload ([Issue #34](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/34), [PR #35](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/pull/35)).

#### 3.2 Automated Exploit Simulation & Resilient Fallback Routing

* **Continuous Security Self-Tests (`#3`–`#6`, `#99`):** Automated CI and runtime test harnesses that actively attempt `ptrace` debugger attachment ([Issue #5](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/5)), `/proc` and environment variable scraping ([Issue #4](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/4)), core-dump extraction ([Issue #6](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/6)), and post-request memory residue scanning ([Issue #99](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/99)) against `ocip-llama-server`, verifying that every attack vector fails closed.
* **Pre-Admission Hardware Benchmarks (`#36`) & Context Guardrails (`#32`, `#93`):** Before a provider's ask enters the order book, the coordinator runs a short synthetic token benchmark to verify its advertised model and throughput ([Issue #36](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/36)), and enforces pre-dispatch context window checks ($N_{\text{prompt}} + N_{\text{max\_out}} \le n_{\text{ctx}}(p)$, `ROUTE-007` in [Issue #32](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/32), [Issue #93](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/93)).
* **Constraint-Preserving Fallback Routing (`#13`, `#26`, `#94`):** If a matched provider disconnects or times out prior to streaming the first token, the coordinator automatically re-runs `select_provider()` excluding the failed node while strictly preserving the consumer's original `min_confidence` ($c_{\min}$) and price ceiling ($P_{\max}$) constraints—never downgrading trust silently (`Principle P1`).

### 4. Stage III — Future Protocol Vision: Global Clearing, Custom Kernels & Distributed State

Beyond single-node routing, the long-term research and engineering issues in [qzyu999/inference-exchange/issues](https://github.com/qzyu999/inference-exchange/issues) define a roadmap toward a global, hardware-optimized compute grid.

#### 4.1 Purchasing-Power Regional Clearing Floors (`#102`) & Latency-Aware Routing (`#103`)

Standard USD-denominated cloud APIs price out developers in emerging markets while leaving secondary-market GPUs (such as depreciated mining cards, older RTX 3090/4090 rigs, and M1/M2 Macs) in low-electricity regions underutilized ([Issue #102](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/102)).

To clear global supply and demand efficiently, Stage III extends the scoring function in two ways:

1. **Network RTT & Regional Sovereignty (`#103`, `#74`):** Incorporates measured consumer-to-coordinator-to-provider round-trip time ($\text{RTT}_{c,p}$) into time-to-first-token (TTFT) scoring ([Issue #103](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/103)) and introduces cryptographic data-residency tags (such as `region: eu-strict` in [Issue #74](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/74)) as a hard admission filter alongside $c_{\min}$.
2. **Tiered Hardware Clearing Floors (`#102`):** Allows older or lower-bandwidth hardware in low-tariff regions ($P_{\text{elec}} \le \$0.08/\text{kWh}$) to clear asynchronous batch, translation, and educational workloads at sub-\$0.10/Mtok micro-pricing tiers without competing head-to-head against interactive M5 Ultra nodes.

#### 4.2 Encrypted Cross-Node KV-Cache Migration (`#100`) & Distributed Apple Silicon (`#79`)

Two structural limits of single-node local inference are **session mobility** (what happens to a 32k-token KV cache when a local provider goes offline) and **memory ceiling** (running 400B–671B parameter models that exceed a single machine's RAM):

* **Encrypted KV-Cache Persistence (`#100`):** When an `L2`/`L3` provider evicts or checkpoints a multi-turn session, it serializes the quantized KV-cache state $\mathbf{K}_{1:t}, \mathbf{V}_{1:t}$ and encrypts it under a consumer-held session key $K_{\text{kv}}$:
  $$\mathcal{C}_{\text{kv}} = \text{AEAD-Encrypt}_{K_{\text{kv}}}\left(N_{\text{kv}}, \text{Quantize}\left(\mathbf{K}_{1:t}, \mathbf{V}_{1:t}\right)\right)$$
  If the original provider disconnects, the consumer (or coordinator) transfers $\mathcal{C}_{\text{kv}}$ to a newly matched provider running the identical model checkpoint, restoring warm multi-turn state without recomputing cold prefill ([Issue #100](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/100)).
* **Distributed Multi-Node Inference (`#79`):** Integrates `exo`-style pipeline and tensor parallelism across clustered Apple Silicon nodes over Thunderbolt 5 RDMA (`80–120 Gbps`) or local 10GbE ([Issue #79](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/79)). A multi-Mac cluster registers with the coordinator as a single composite `ProviderOffer` whose effective memory capacity is $\sum_i M_i$, enabling `405B` to `671B` DeepSeek/Llama models to clear on consumer hardware.

#### 4.3 `IE-Kernel` Hardware-Specialized Runtime (`#45`), System 1 Routing (`#72`), & Stablecoin Settlement (`#44`)

* **`IE-Kernel` Model-by-Hardware Specialization (`#45`):** Rather than treating the local inference runner as a black box, `IE-Kernel` ([Issue #45](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/45)) compiles model-and-silicon-specific execution graphs (custom Metal / MLX / CUDA FlashDecoding and fused dequantization kernels tuned to the exact cache hierarchy of M-series Max/Ultra and GB10 chips), feeding verified speedup profiles directly into provider ask pricing.
* **System 1 Sub-Millisecond Routing (`/v1/systemone` in `#72`):** Introduces a dedicated endpoint for ultra-low-latency, small-model classification, routing, and speculative-decoding draft turns ([Issue #72](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/72)), allowing an agent to pair cheap local "System 1" triage with frontier "System 2" reasoning calls.
* **Programmable USDC & Stablecoin Settlement (`#44`):** Replaces manual balance top-ups with non-custodial `USDC` deposits and automated on-chain provider payouts ([Issue #44](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/44)), alongside time-bounded enterprise quote offers ([Issue #73](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/73)) and scheduled provider availability windows ([Issue #75](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/75)).

## Computational Piece

### 1. End-to-End Product Surface (`web/`, `cli/`, `client/`, `providers/`)

To see how the theoretical modules across Pages 1–4 come together as a cohesive product, we trace the four user-facing surfaces in [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange).

#### 1.1 Next.js Web Console & Three-Tier Price Sliders (`web/`)

The `web/` directory implements a full Next.js 14 application (`web/src/app/`) backed by the coordinator's REST and WebSocket endpoints:

| Web Route (`web/src/app/`) | Core Component & Data Source | User / Operator Capabilities |
| :--- | :--- | :--- |
| **`/exchange`** *(Live Order Book)* | Polls `/v1/market` & `/v1/offers` ([#41](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/41), [#54](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/54), [#64](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/64)) | Displays live bid/ask spread, active local vs. hosted providers, trust badges (`L0`–`L3`), measured tok/s, and HuggingFace model capability tags (`ctx`, `tools`, `vision`). |
| **`/chat`** *(Interactive Playground)* | Streams via `/v1/chat/completions` ([#52](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/52), [#92](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/92)) | Interactive multi-turn chat featuring routing preference toggles (`balanced`, `cheapest`, `fastest`, `most_secure`) and three independent price-ceiling sliders (**Input**, **Output**, and **Cached** \$/1M tok). |
| **`/estimator`** *(Cost & Benchmark Advisor)* | Queries reference pricing & benchmarks ([#40](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/40), [#63](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/63)) | Compares projected monthly spend across hosted APIs vs. exchange clearing, and recommends the highest-benchmark model (`SWE-bench`, `AIME`, `LiveCodeBench`) under a target dollar budget. |
| **`/console`** *(API Snippet Generator)* | Generates live SDK configs ([#50](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/50)) | Produces copy-pasteable Python `openai`, `ExchangeClient` (`L3`), `curl`, and agent config snippets pre-populated with the user's selected model and constraints. |
| **`/provide`** *(Provider Onboarding)* | Connects to `/v1/providers` ([#53](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/53)) | Guides Mac and Linux GPU owners through installing `ie-agent`, benchmarking local tok/s, setting ask prices, and monitoring earned token volume. |

#### 1.2 Consumer CLI (`ie`), SDK Transport Plugin (`ExchangeClient`), & Agent Integrations

Developers and personal AI agents (`OpenClaw`, `Hermes`, `Muse` in [Issue #60](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/60)) interact with the exchange through three drop-in interfaces in `inference_exchange/cli/` and `inference_exchange/client/`:

```bash
# 1. Inspect live market depth and 3-tier pricing (Input / Output / Cached) from the CLI
ie market --model qwen3.8-27b

# 2. Run a one-shot or interactive chat with explicit routing and price constraints
ie chat --model qwen3.8-27b --preference cheapest --max-price 1.20 --min-trust hardened
```

For programmatic pipelines, `ExchangeClient` ([Issue #29](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/29)) wraps the official `openai.OpenAI` client with a custom `httpx.BaseTransport` (`OCIPConfidentialTransport`). When `trust_level="confidential"` is selected, the transport intercepts outgoing `/v1/chat/completions` calls, performs the `X25519` handshake and AEAD envelope sealing in memory, rewrites the target URL to `/v1/confidential/infer`, and decrypts incoming `ocip_encrypted_token` SSE chunks before the caller's `for chunk in stream:` loop ever sees them.

#### 1.3 Hybrid Supply Pipeline: Hosted API Adapters + Local Hardware (`ie-agent`)

On the supply side, `inference_exchange/providers/` and `ocip_agent/` unify cloud and local execution:

* **Cloud Reference & Relay Adapters (`inference_exchange/coordinator/price_collector.py`):** Background tasks periodically fetch live model catalogs and 3-tier token pricing (`input_per_mtok`, `output_per_mtok`, `cached_input_per_mtok`) from `Fireworks`, `Together`, `OpenRouter`, and `DeepInfra`, cross-referencing model identifiers with HuggingFace metadata ([Issue #43](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/43)).
* **Local Hardware Agent (`ocip_agent/agent.py`):** When a provider starts `ie-agent`, the agent detects local accelerator capabilities, manages the local inference subprocess (`llama-server` with `--Metrics` and prompt-cache slot tracking in [Issue #47](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/47), or the hardened `ocip-llama-server` binary in `provider-hardened/`), and maintains a persistent WebSocket tunnel to the coordinator. Upon completing each generation, the agent parses `prompt_n` and `prompt_n_cached` from the backend completion timings and reports exact `cached_tokens` in `InferenceComplete` ([Issue #48](https://www.google.com/search?q=https://github.com/qzyu999/inference-exchange/issues/48)).

### 2. Empirical Evaluation Suite (`notebooks/01`–`04`)

In the spirit of pairing theoretical models with reproducible experiments, the `notebooks/` directory in [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) provides four self-contained Jupyter notebooks that benchmark the exchange end to end:

| Notebook Path | Experimental Hypothesis Tested | Key Empirical Metric / Output |
| :--- | :--- | :--- |
| **`notebooks/01_latency_comparison.ipynb`** | Measures routing and E2E encryption overhead added by the coordinator and OCIP transport vs. direct local/API calls | Verifies sub-50 ms coordinator matching latency and <2 ms `X25519` + `ChaCha20-Poly1305` per-request cryptographic overhead. |
| **`notebooks/02_price_comparison.ipynb`** | Simulates realistic developer and agentic token workloads across `Fireworks`, `Together`, `OpenAI`, and pooled Exchange nodes | Reproduces the 57%–69% cost reduction on pooled Apple Silicon (`M5 Max/Ultra`) and `DGX Spark` relative to posted cloud API rates. |
| **`notebooks/03_session_routing_cache.ipynb`** | Evaluates multi-turn agentic coding loops with and without the $1.2\times$ session-affinity bonus (`strategy.py`) | Demonstrates ~80% warm KV-prefix cache hit rates (`cached_tokens`) when session affinity keeps consecutive turns pinned to the same provider. |
| **`notebooks/04_quality_verification.ipynb`** | Compares output token logprobs and benchmark accuracy across quantized local runners (`Q4_K_M`, `Q8_0`, `FP8`) vs. cloud endpoints | Confirms output parity across compliant quantization tiers and establishes the baseline for automated provider spot-checks. |