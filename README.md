## Kyle Luecke

**[Driftbound Labs](https://driftboundlabs.com)**

I build cryptographic verification, confidential compute, and measurement systems for environments where incentives, operators, or conditions cannot be taken on trust.

Rust, C, Python, TypeScript/Node, SystemVerilog. Comfortable from silicon attestation registers and finite-field hardware primitives up to production clearing and settlement plumbing.

Lab site: [driftboundlabs.com](https://driftboundlabs.com) · papers: [driftboundlabs.com/papers.html](https://driftboundlabs.com/papers.html) · portfolio: [termbrow.org](https://termbrow.org) · Paxiom: [paxiom.org](https://paxiom.org)

---

### Featured work

**[Paxiom: Cryptographic Delivery Receipts & Hardware-Verified Confidential Compute (`paxiom-static`)](https://github.com/k-luecke/paxiom-static)** · TypeScript/Node/Workers · Python · AMD SEV-SNP

Open proof-of-delivery specification (`paxiom.receipt.v0`), offline `AMD SEV-SNP` (`VMPL0`) silicon enclave verifier and `X25519 + AES-256-GCM` confidential prompt sealer (`@paxiom/x402-guard` & `paxiom-x402-guard`), zero-dependency SDKs, MCP servers, and OpenAI-compatible verified compute gateway at [`paxiom.org`](https://paxiom.org) and [`api.paxiom.org`](https://api.paxiom.org).

- Hardware `AMD SEV-SNP` (`Milan`, `VMPL0`, `DEBUG=0`, `ARK -> ASK -> VLEK`, Zero-SSH/Zero-SSM guest attested via GitHub `SLSA Level 3` and Linux Foundation `Sigstore Rekor`) paired with verified US KYB bare-metal open-weight inference (`GET /v1/models`, `POST /v1/chat/completions`, `32k` context, SSE `stream: true`, universal prepaid `OPENAI_API_KEY` at [`paxiom.org/cloud.html`](https://paxiom.org/cloud.html#mpp) or gasless Base Mainnet `x402` USDC) returning signed `paxiom.receipt.v0` delivery proofs.
- Published across npm ([`@paxiom/receipts@0.7.2`](https://www.npmjs.com/package/@paxiom/receipts) and `@paxiom/x402-guard`), PyPI ([`paxiom-receipts==0.7.2`](https://pypi.org/project/paxiom-receipts/) and `paxiom-x402-guard`), and the Official MCP Registry (`io.github.k-luecke/paxiom-receipts`).
- Empirical 580-day `x402` risk benchmark (`247.8M` transactions across `3,925` domains at `GET /v1/ratings/summary`), free offline verification (`POST /v1/receipt/verify`), Base USDC `Transfer`-log counter-attestation (`POST /v1/receipt/verify-live`), and SSRF-hardened seller preflight scanning (`POST /v1/x402/preflight`), with explicit non-custodial claim boundaries.

**[The Physical Layer of the AI Infrastructure Buildout](https://driftboundlabs.com/papers/AI_Infrastructure_Buildout_Whitepaper.pdf)** · Institutional Research Whitepaper

Point-in-time sovereign utility docket, environmental/civil permit, and statutory One-Call excavation audit across 31 North American data center and semiconductor fab builds (`2,184 MW` announced capacity, `51.6%` execution-ready, `211-day` median physical divergence lead prior to public delay announcements, `112.0-week` right-censored Kaplan-Meier substation energization median).

---

### Supporting systems, research & open-source security

- **[network-native-computation](https://github.com/k-luecke/network-native-computation)** (`v1.0.0`) - Formal four-term accounting law, Bounded-Probe Structural Ambiguity proof, and 8 reproducible protocol-substrate experiments across DNS `DNAME`, CAS Merkle trees, stock Git, IPFS Bitswap/DHT, and checkpoint witnesses.
- **[time-integrity](https://github.com/k-luecke/time-integrity)** (`v2.0`) - Preregistered cross-observatory spectral timing integrity analysis on public LIGO/Virgo O3 vault magnetometer and strain channels.
- **[research-method](https://github.com/k-luecke/research-method)** - Executable eleven-stage research protocol, preregistration templates, SHA-256 artifact verification CLI, and verified IBM Heron (`ibm_marrakesh`) QET hardware case study.
- **[custos](https://github.com/k-luecke/custos)** - ESP32/ESP32-S3 SX1262 LoRa `ChaCha20-Poly1305` sensor telemetry, 24-bit `PCM1808` I2S Goertzel DSP, and Python TDOA localization / hash-chained incident engine.
- **[medals](https://github.com/k-luecke/medals)** - Verified SystemVerilog RTL for Selkov oscillatory gating and Goldilocks finite-field arithmetic (Icarus Verilog, cocotb, Yosys).
- **[secp256k1-kangaroo-lab](https://github.com/k-luecke/secp256k1-kangaroo-lab)** - OpenCL decoupled Pollard Kangaroo benchmark (Puzzles `#40` to `#44`), modular ECDLP representation tournament, and BIP34 regtest verifier.
- **[rc4-causal-cones](https://github.com/k-luecke/rc4-causal-cones)** - Reduced-modulus RC4 Z3/DFS equivalence, lazy address revelation, and causal-cone frontier experiments.
- **[google/osv-scanner](https://github.com/k-luecke/osv-scanner)** - Upstream vulnerability scanner security contribution.
- **[TermBrow](https://github.com/k-luecke/TermBrow)** / **[term-brow-static](https://github.com/k-luecke/term-brow-static)** - Terminal reader and technical engineering archive at [termbrow.org](https://termbrow.org).

---

### Engineering principles

I document what a system **cannot** guarantee as carefully as what it can. Explicit claim boundaries, falsification criteria, and reproducible verification harnesses ship alongside every specification.

[driftboundlabs.com](https://driftboundlabs.com) · [driftboundlabs.com/papers.html](https://driftboundlabs.com/papers.html) · [paxiom.org](https://paxiom.org) · [termbrow.org](https://termbrow.org) · [ORCID 0009-0008-0202-7852](https://orcid.org/0009-0008-0202-7852)
