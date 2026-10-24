# Open Confidential Inference Protocol (OCIP): Security & Attestation

**Repository:** [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) | **Protocol:** [qzyu999/ocip](https://github.com/qzyu999/ocip) | **Wiki Home:** [inference-exchange/wiki](https://github.com/qzyu999/inference-exchange/wiki/) | **Modules:** `ocip_agent/`, `ocip_server/`, `provider-hardened/`

## Abstract

Routing language model prompts to third-party or community-operated hardware requires a clear answer to two security questions: can the routing coordinator read the prompt in transit, and can the provider host inspect the prompt in memory during execution? Traditional API aggregators require blanket trust in both intermediaries, while hardware enclave systems treat confidentiality as a rigid binary that excludes consumer accelerators. **Inference Exchange** ([qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange)) implements the **Open Confidential Inference Protocol (OCIP)** ([qzyu999/ocip](https://github.com/qzyu999/ocip)), which models execution trust as a graduated four-tier hierarchy (**L0 Open**, **L1 Contained**, **L2 Hardened**, and **L3 Confidential**) governed by five foundational security principles (`P1`–`P5`). This page formalizes the OCIP threat model, details the OS-level memory protection boundaries on Apple Silicon (`PT_DENY_ATTACH`, macOS Hardened Runtime, and SIP), and derives the ephemeral `X25519` authenticated encryption and hardware attestation protocols that allow the coordinator to operate as a cryptographically blind relay.

## Table of Contents

* **Abstract**
* **Theory Piece**
  * **1. Introduction: Why Confidentiality Is a Spectrum** *(Drafted Below)*
  * **2. Core Security Principles (`P1`–`P5`)** *(Drafted Below)*
  * **3. The Four-Tier OCIP Trust Hierarchy (`L0`–`L3`)** *(Drafted Below)*
    * **3.1 Tier Definitions & Runtime Isolation Boundaries**
    * **3.2 The L2 Hardened Threat Model: Protected Assets vs. Observable Metadata**
  * **4. Cryptographic Formulation of the Blind Relay** *(Drafted Below)*
    * **4.1 Ephemeral X25519 Key Agreement & AEAD Envelope Construction**
    * **4.2 Bidirectional Token Stream Encryption (`ocip_encrypted_token`)**
    * **4.3 Hardware Attestation Challenge-Response Protocol**
* **Computational Piece** *(Up Next — Piece 2)*
  * **1. Two-Process Provider Architecture (`ocip_agent`, `ocip_server`, & `ocip-llama-server`)**
  * **2. End-to-End Confidential Relay Walkthrough (`/v1/confidential/infer`)**

## Theory Piece

### 1. Introduction: Why Confidentiality Is a Spectrum

In centralized cloud computing, security is implicitly defined by corporate custody: a developer sends plaintext JSON over TLS to an API gateway and relies on the vendor's terms of service not to log or train on the payload. In an open compute marketplace where supply spans enterprise GPU clusters, on-premise workstations, and individual Apple Silicon Macs, contractual trust is insufficient.

At the same time, treating confidential computing as an all-or-nothing requirement is economically wasteful. A developer running a public coding benchmark or generating synthetic training data does not need hardware-attested encryption and prefers the lowest possible spot price. Conversely, an enterprise workflow processing proprietary source code or medical records requires strong guarantees that neither the exchange coordinator nor the host machine operator can extract plaintext prompts or completions.

The **Open Confidential Inference Protocol (OCIP)** ([qzyu999/ocip](https://github.com/qzyu999/ocip)) resolves this tension by making trust an explicit, verifiable dimension of every order book match. Rather than forcing all traffic through a single security posture, OCIP separates **transport confidentiality** (whether the coordinator can see the payload) from **runtime host isolation** (whether the provider operator can inspect process memory), allowing consumers to select the exact trust floor $c_{\min} \in \{\text{L0}, \text{L1}, \text{L2}, \text{L3}\}$ required for each request.

### 2. Core Security Principles (`P1`–`P5`)

The architecture of [qzyu999/inference-exchange](https://github.com/qzyu999/inference-exchange) is governed by five normative security invariants defined in `docs/principles.md`:

| Principle ID | Principle Name | Architectural Enforcement |
| :--- | :--- | :--- |
| **`P1`** | **Do not downgrade trust silently** | The matching engine enforces $c_p \ge c_{\min}$ (`ROUTE-001`). If no online provider satisfies the requested trust floor, the coordinator rejects the request immediately rather than falling back to a lower tier. |
| **`P2`** | **Make the system transparent, not the users** | Code, matching weights, and aggregate order book depth are public; individual user identities and per-request prompt contents are never exposed in public telemetry. |
| **`P3`** | **A claim is not evidence** | A provider's self-reported `--trust` flag is recorded separately from its verified `admitted` status. Unverified claims cannot satisfy high-trust routing gates once admission enforcement is active. |
| **`P4`** | **Do not trust the coordinator** | The system is designed assuming the coordinator may be compromised or subpoenaed. On the confidential relay path (`/v1/confidential/infer`), the coordinator routes opaque ciphertext and never holds provider private keys. |
| **`P5`** | **Users keep their own keys** | External upstream API credentials and client decryption keys remain strictly on the client; the coordinator never stores long-lived user secret keys. |

### 3. The Four-Tier OCIP Trust Hierarchy (`L0`–`L3`)

#### 3.1 Tier Definitions & Runtime Isolation Boundaries

OCIP defines four monotonically increasing confidence levels $c_p \in \{0, 1, 2, 3\}$, represented in the coordinator scoring model as `ConfidenceLevel`:

| OCIP Tier | Enum / Score Value | Runtime Isolation Mechanism | Coordinator Visibility | Target Threat Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **`L0: Open`** | `open` ($c_p = 0$) | Standard unverified Python/llama.cpp process on any host (`ocip_server.server`) | Plaintext on `/v1/chat/completions` | Public benchmarks, synthetic data, non-sensitive prompts |
| **`L1: Contained`** | `contained` ($c_p = 1$) | Sandboxed / containerized process isolation separating inference from co-tenant tasks | Plaintext or hop-encrypted | Accidental cross-process leakage on shared machines |
| **`L2: Hardened`** | `hardened` ($c_p = 2$) | Native hardened binary (`ocip-llama-server` via `provider-hardened/`) with `PT_DENY_ATTACH`, macOS Hardened Runtime, SIP, and `RLIMIT_CORE = 0` | Hop-encrypted or client E2E encrypted | Prevents local host admin from attaching debuggers (`lldb`/`dtrace`) or dumping process memory |
| **`L3: Confidential`** | `confidential` ($c_p = 3$) | Hardware-attested runtime (`DCAppAttestService` / TEE) + mandatory client-to-provider `X25519` E2E encryption via `/v1/confidential/infer` | **Zero visibility** (blind ciphertext relay) | Protects against both untrusted coordinator (`P4`) and malicious host memory inspection |

#### 3.2 The L2 Hardened Threat Model: Protected Assets vs. Observable Metadata

Because consumer Apple Silicon hardware does not expose traditional server-grade VM enclaves (such as AMD SEV-SNP) to third-party processes, OCIP introduces **L2 Hardened** (`provider-hardened/`) as a practical operating-system boundary for macOS nodes.

In the two-process provider architecture, the network-facing agent (`ocip_agent`) is separated from the native inference binary (`ocip-llama-server`). When compiled via `provider-hardened/build.sh`, the native binary invokes `ocip_harden` at startup to enforce four OS-level controls before any model weights or prompts are loaded:

1. **Anti-Debugging (`PT_DENY_ATTACH`):** Invokes `ptrace(PT_DENY_ATTACH, 0, 0, 0)` at process initialization so any attempt by a local user or administrator to attach `lldb`, `gdb`, or `dtrace` immediately terminates the process.
2. **Core Dump Suppression (`RLIMIT_CORE = 0`):** Sets both soft and hard `RLIMIT_CORE` resource limits to zero, preventing crash handlers or forced signals (`SIGQUIT`, `SIGABRT`) from writing in-memory prompt state or KV caches to disk.
3. **macOS Hardened Runtime & Entitlement Stripping:** Signed with Hardened Runtime flags enabled and without the `com.apple.security.get-task-allow` entitlement, blocking dynamic library injection (`DYLD_INSERT_LIBRARIES`) and task-port acquisition when System Integrity Protection (SIP) is active.
4. **Two-Process Memory Boundary:** Ephemeral session decryption occurs inside the hardened boundary so plaintext tokens and intermediate CPU/GPU unified-memory activations exist only transiently during forward passes.

To adhere to **Principle P3 (*A claim is not evidence*)**, the L2 security specification (`SECURITY.md`) explicitly distinguishes between **protected assets** and **non-assets (observable metadata)** that host hardening alone cannot hide:

* **Protected Assets (Inside the L2 Boundary):** Raw consumer prompt strings, generated output tokens (when E2E response encryption is active), intermediate unified-memory activations and KV-cache tensors, and ephemeral session keys held by the provider process.
* **Observable Metadata (Outside the L2 Boundary):** Provider uptime and availability, aggregate CPU/GPU/RAM utilization, approximate request arrival timing and duration, network packet sizes, the identity of the loaded model checkpoint, and total token counts reported for billing.

### 4. Cryptographic Formulation of the Blind Relay

#### 4.1 Ephemeral X25519 Key Agreement & AEAD Envelope Construction

To satisfy **Principle P4 (*Do Not Trust the Coordinator*)**, the confidential inference path (`/v1/confidential/infer`) ensures that prompts and completions are encrypted end-to-end between the consumer client and the selected provider.

Let each admitted provider $p$ hold a long-term (or attested session) Curve25519 keypair:

$$\left(\text{sk}_p, \text{pk}_p\right) \in \mathcal{K}_{\text{X25519}}, \quad \text{pk}_p = \text{X25519}\left(\text{sk}_p, G\right)$$

where $\text{pk}_p$ is published in the provider's offer metadata as `encryption_public_key`.

When a consumer submits a confidential request containing plaintext payload $M$ (the serialized messages array and sampling parameters), the client executes a four-step envelope construction:

1. **Ephemeral Key Generation:** The client samples a fresh, single-use ephemeral keypair for the request:
   $$\left(\text{esk}_c, \text{epk}_c\right) \stackrel{\$}{\leftarrow} \mathcal{K}_{\text{X25519}}$$
2. **Elliptic-Curve Diffie-Hellman (ECDH):** The client computes the raw shared secret $Z$ with the target provider's public key $\text{pk}_p$:
   $$Z = \text{X25519}\left(\text{esk}_c, \text{pk}_p\right) = \text{X25519}\left(\text{sk}_p, \text{epk}_c\right)$$
3. **Symmetric Key Derivation (`HKDF-SHA256`):** The shared secret $Z$ is passed through HKDF-SHA256 with domain separation context to derive a 256-bit symmetric session key $K_{\text{req}}$:
   $$K_{\text{req}} = \text{HKDF-SHA256}\left(\text{ikm} = Z, \text{info} = \texttt{"ocip-v1-request"}\right)$$
4. **Authenticated Encryption (AEAD):** Using a fresh random nonce $N \in \{0, 1\}^{96}$, the client encrypts the plaintext $M$ into ciphertext $C$ with authentication tag $\tau$:
   $$(C, \tau) = \text{AEAD-Encrypt}_{K_{\text{req}}}\left(N, M\right)$$

The client transmits the resulting `EncryptedPayload` envelope to the coordinator:

$$\mathcal{E}_{\text{req}} = \left(\text{epk}_c, N, C, \tau, \text{pk}_c\right)$$

where $\text{pk}_c$ is the consumer's ephemeral response public key (`consumer_public_key`). Because the coordinator possesses neither $\text{esk}_c$ nor $\text{sk}_p$, computing $Z$ requires solving the Computational Diffie-Hellman (CDH) problem on Curve25519. The coordinator verifies only routing metadata (target model, session binding, and estimated token quota) and relays $\mathcal{E}_{\text{req}}$ over the provider's WebSocket tunnel.

#### 4.2 Bidirectional Token Stream Encryption (`ocip_encrypted_token`)

Confidentiality must hold not only for the input prompt $M$, but also for every streamed output token $y_t$ generated by the model. If the provider streamed plaintext tokens back to the coordinator for Server-Sent Events (SSE) framing, the coordinator could reconstruct the assistant's response.

When the consumer includes $\text{pk}_c$ (`consumer_public_key`) in the request envelope, the provider derives a response key $K_{\text{resp}}$ via ECDH against $\text{pk}_c$ and encrypts each generated token chunk $y_t$ before sending it over the WebSocket hub:

$$c_t = \text{AEAD-Encrypt}_{K_{\text{resp}}}\left(N_t, y_t\right)$$

The coordinator packages each encrypted chunk into an SSE event with an empty standard content delta (`delta.content = ""`) and attaches $c_t$ inside the `ocip_encrypted_token` extension field. On the client side, the OCIP SDK transport plugin intercepts the SSE stream, decrypts each `ocip_encrypted_token` using $\text{sk}_c$, and populates `delta.content` transparently before returning the chunk to the caller's OpenAI SDK loop.

#### 4.3 Hardware Attestation Challenge-Response Protocol

Encryption alone only guarantees that the consumer is talking to *Whoever* holds $\text{sk}_p$; **hardware attestation** proves that $\text{sk}_p$ resides inside a genuine, untampered L3 runtime (`DCAppAttestService` on Apple Silicon or a hardware TEE).

To prevent replay of stale attestation certificates, the coordinator runs an asynchronous **attestation challenge loop**:

1. **Nonce Issuance:** At admission and periodic challenge intervals, the coordinator generates a cryptographically random 32-byte challenge $\eta \stackrel{\$}{\leftarrow} \{0, 1\}^{256}$ (`attestation_nonce`) and sends it to the connected provider.
2. **Hardware-Rooted Signing:** The provider hashes the challenge alongside its active X25519 public key $\text{pk}_p$ and runtime binary measurement $H_{\text{bin}}$:
   $$h = \text{SHA-256}\left(\eta \parallel \text{pk}_p \parallel H_{\text{bin}}\right)$$
   The Secure Enclave (`DCAppAttestService`) signs $h$ using a hardware-bound attestation key that cannot be extracted from silicon.
3. **Admission Verification:** The coordinator verifies the certificate chain back to the hardware root of trust, confirms that $\eta$ matches the issued challenge within the freshness window, and marks `ConnectedProvider.admitted = True` for the `confidential` (`L3`) pool.
