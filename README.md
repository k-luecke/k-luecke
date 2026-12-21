## Kyle Luecke

**[Driftbound Labs](https://driftboundlabs.com)**

I build cryptographic verification, confidential compute, and measurement systems for environments where incentives, operators, or conditions cannot be taken on trust.

Rust, C, Python, TypeScript/Node, SystemVerilog. Comfortable from silicon attestation registers and finite-field hardware primitives up to production clearing and settlement plumbing.

Lab site: [driftboundlabs.com](https://driftboundlabs.com) · papers: [driftboundlabs.com/papers.html](https://driftboundlabs.com/papers.html) · portfolio: [termbrow.org](https://termbrow.org) · Paxiom: [paxiom.org](https://paxiom.org)

---

### Featured work

**[Paxiom Monad-1 & Confidential Compute Clearing (`paxiom-static` & `monad-1-verifiable-benchmarks`)](https://github.com/k-luecke/paxiom-static)** · TypeScript/Node/Workers · Python · AMD SEV-SNP

Cryptographically receipted compound inference (`paxiom/monad-1`), Zero-Operator `AMD SEV-SNP` (`Milan`, `VMPL0`, `DEBUG=0`, `paxiom.sev-snp.v2`) confidential clearinghouse, open `paxiom.receipt.v0` delivery-proof standard, and zero-dependency SDKs at [`paxiom.org`](https://paxiom.org) (`[Whitepaper PDF](https://paxiom.org/whitepaper.pdf)` · `[Benchmarks](https://paxiom.org/benchmarks.html)` · `[1-Click MetaMask Key Checkout](https://paxiom.org/cloud.html#credits)`).

- **`paxiom/monad-1` (`1,566` Offline-Verifiable `Ed25519` Receipts across `2,856` Live 4-Model Evaluations in [`monad-1-verifiable-benchmarks`](https://github.com/k-luecke/monad-1-verifiable-benchmarks)):** **`88.3%`** on full `AIME 2024 + 2025` (vs. `60.0%` standalone `gpt-oss-120b`, using `57.4%` fewer output tokens), **`0.0%` prompt-injection breach rate + `87.5%` utility under active attack** on `ETH Zurich AgentDojo v1.2` (where standalone `120B` breached `43.8%`), **`87.5%`** on `UC Berkeley BFCL v4` (`-32.7%` to `-64.4%` billed input tokens via bijective lossless compaction), and **`83.3%`** 7-benchmark capability macro-average.
- **Hardware `AMD SEV-SNP` (`VMPL0`) + Enclave-Isolated `BYOK` (`$0.0005`/call):** `64`-byte `REPORT_DATA` `SHA-512` key and guest-code binding (`Sigstore Rekor` `SLSA Level 3`, `zero-ssh-zero-ssm-imds-v2`, verifiable offline via Red Hat / AMD `VirTEE snpguest`), settled `T+0` via `HTTP 402` (`x402` `EIP-3009` Base USDC) or 1-click MetaMask `OPENAI_API_KEY` credit packs (`$1`/`$5`/`$25`/`$100`, `$0.00` ETH gas).
- **Published Across npm, PyPI & Official MCP Registry:** [`@paxiom/x402-guard@0.4.0`](https://www.npmjs.com/package/@paxiom/x402-guard), [`paxiom-x402-guard==0.4.0`](https://pypi.org/project/paxiom-x402-guard/0.4.0/), [`@paxiom/receipts@0.7.2`](https://www.npmjs.com/package/@paxiom/receipts), [`paxiom-receipts==0.7.2`](https://pypi.org/project/paxiom-receipts/), and `io.github.k-luecke/paxiom-x402-guard` + `io.github.k-luecke/paxiom-receipts`, alongside an empirical 580-day `x402` risk baseline (`247.8M` transactions across `3,925` domains).

**[Retraction-Manifold Confinement: Eliminating Multi-Turn Agent Composition Exploits Without Monotonic Provenance Saturation](https://doi.org/10.5281/zenodo.25438027)** · Security & Formal Methods Preprint (`DOI: 10.5281/zenodo.25438027`)

Formalizes multi-turn indirect prompt injection and latent memory poisoning via algebraic contextual distinguishability (`Obs(C o T_1) != Obs(C o T_2)` on endpoint-equivalent transitions) and proves multi-turn composition noninterference via certified idempotent retractions (`R_M o R_M = R_M`), achieving `0.0%` ASR and `100.0%` benign multi-turn utility through `h = 8` (`12.2 us` median latency) where monotonic taint IFC collapses to `0.0%` utility by `h = 4`.

**[The Physical Layer of the AI Infrastructure Buildout](https://driftboundlabs.com/papers/AI_Infrastructure_Buildout_Whitepaper.pdf)** · Institutional Research Whitepaper

Point-in-time sovereign utility docket, environmental/civil permit, and statutory One-Call excavation audit across 31 North American data center and semiconductor fab builds (`2,184 MW` announced capacity, `51.6%` execution-ready, `211-day` median physical divergence lead prior to public delay announcements, `112.0-week` right-censored Kaplan-Meier substation energization median).

---

### Supporting systems, research & open-source security

- **[network-native-computation](https://github.com/k-luecke/network-native-computation)** (`v1.1.0` · [DOI: `10.5281/zenodo.25503228`](https://doi.org/10.5281/zenodo.25503228)) - Formal four-term accounting law, Bounded-Probe Structural Ambiguity proofs (Theorem 1, Lemma 1, & randomized Yao-minimax Remark 1), and 8 reproducible protocol-substrate experiments across DNS `DNAME`, CAS Merkle trees, stock Git, IPFS Bitswap/DHT, and checkpoint witnesses.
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
