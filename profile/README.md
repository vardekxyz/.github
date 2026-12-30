# Vardek

Independent trading & technology. Quantitative research, market making, and high-performance systems.

[vardek.xyz](https://vardek.xyz) · [solpq.xyz](https://solpq.xyz) · [X (@vardek_xyz)](https://x.com/vardek_xyz)

## Solana TxV2 and post-quantum readiness

Vardek runs a fixed-fee readiness sprint for Solana protocols, wallets, indexers, and SDK teams. The work covers Transaction V2, 8 KiB and 12 KiB packets, and 3,734-byte ML-DSA-44 signatures. Mainnet target: early 2027.

- Sprint: [vardek.xyz/readiness](https://vardek.xyz/readiness)
- Sample diagnostic, Squads v4: [vardek.xyz/readiness/sample-report](https://vardek.xyz/readiness/sample-report)
- Readiness index: [solpq.xyz](https://solpq.xyz)

The sample report is a public-repo diagnostic built only from [solpq.xyz](https://solpq.xyz) data for Squads-Protocol/v4. It is a format preview, not a paid engagement.

## Public repositories

### Index and developer tools

| Repository | Description |
| --- | --- |
| [solana-pq-readiness](https://github.com/vardekxyz/solana-pq-readiness) | Source for [solpq.xyz](https://solpq.xyz): static scanner, SIMD-0759 TxV2 and ML-DSA-44 compatibility tests for validators, wallets, SDKs, and programs, plus Lean 4 proofs. |
| [solwhy](https://github.com/vardekxyz/solwhy) | Rust CLI and library that names the failing program in a Solana transaction, decodes the error, and states the fix. |
| [vardek-liquidity-replay-long-tail](https://github.com/vardekxyz/vardek-liquidity-replay-long-tail) | Replays a Solana pool price move next to LP-removal evidence. CoinGecko and Superteam Long Tail submission. |

### Post-quantum SDKs, programs, and reference implementations

| Repository | Description |
| --- | --- |
| [solana-pq-sdk-stack](https://github.com/vardekxyz/solana-pq-sdk-stack) | TypeScript SDK stack (`@solana/wallet-standard-pq`, `@solana/siws-pq`, `@solana/anchor-pq` for TxV2 and off-curve ATAs) and zero-backend browser demo. |
| [solana-txv2](https://github.com/vardekxyz/solana-txv2) | Zero-dependency TypeScript library to read and write Solana V2 transactions (SIMD-0759) with ML-DSA-44 signers. |
| [solana-pq-migrate](https://github.com/vardekxyz/solana-pq-migrate) | Post-quantum ML-DSA-44 wallet migration CLI, TypeScript SDK, and TxV2 preflight linter for Solana. |
| [solana-pq-recovery-vault](https://github.com/vardekxyz/solana-pq-recovery-vault) | Pinocchio `no_std` sBPF v3 recovery vault using tweaked SHA-256 WOTS+ height-3 Merkle trees, 9 Lean 4 invariants, and live Edgenet receipts. |
| [solana-pq-multisig-treasury](https://github.com/vardekxyz/solana-pq-multisig-treasury) | Pinocchio `no_std` sBPF v3 M-of-N multisig treasury using tweaked SHA-256 WOTS+ height-3 Merkle trees, 12 Lean 4.36.0 proofs, and live Edgenet TxV2 receipts. |
| [solana-pq-oracle-quorum](https://github.com/vardekxyz/solana-pq-oracle-quorum) | Pinocchio `no_std` sBPF v3 oracle and bridge guardian quorum verifier (Pyth 3-of-5 and Wormhole 13-of-19), 8 Lean 4 proofs, and live Edgenet receipts. |
| [fd-mldsa44](https://github.com/vardekxyz/fd-mldsa44) | Zero-heap AVX-512 C11 FIPS 204 ML-DSA-44 verifier and Solana SIMD-0759 SigVerify benchmarks. |
| [simd-0772-verifier](https://github.com/vardekxyz/simd-0772-verifier) | Standalone Rust `fips204` reference verifier, conformance suite, and 3-way interop tests for Solana SIMD-0772 (Post-Quantum Consensus Safety). |
| [simd-0788-ref-impl](https://github.com/vardekxyz/simd-0788-ref-impl) | Reference implementation, NIST FIPS 202 KATs, and Model A CU calibration for Solana SIMD-0788 (`sol_shake256` syscall). |

### Lean 4 formal proofs

| Repository | Description |
| --- | --- |
| [txv2-lean](https://github.com/vardekxyz/txv2-lean) | Formal Lean 4 verification of the Solana Transaction Version 2 (TxV2) wire format and invariants. |
| [simd-0772-lean](https://github.com/vardekxyz/simd-0772-lean) | Lean 4 model of merged SIMD-0772 (Post-Quantum Consensus Safety), differentially checked against two Rust verifiers. |
| [solana-pq-formal-proofs](https://github.com/vardekxyz/solana-pq-formal-proofs) | Machine-checked Lean 4 proofs for Solana post-quantum proposals (SIMD-0781, SIMD-0782, SIMD-0784, and slot-scoped pubkey deduplication). |
| [key-rotation-lean](https://github.com/vardekxyz/key-rotation-lean) | Lean 4 formal model of Solana 2-of-2 atomic key rotation and post-quantum migration byte budgets. |
| [pokos-vector-lean](https://github.com/vardekxyz/pokos-vector-lean) | Lean 4 formal verification of Solana PoKoS-to-Vector post-quantum account reassignment (17 theorems, 0 sorry, 0 custom axioms). |
| [pq-registry-lean](https://github.com/vardekxyz/pq-registry-lean) | Formally verified Solana post-quantum key registry compiled from Lean 4 to certified sBPF v3 (`lean-svm`). |

### Validator, consensus, and wallet benchmarks

| Repository | Description |
| --- | --- |
| [solana-pq-tpu-bench](https://github.com/vardekxyz/solana-pq-tpu-bench) | 4-suite Rust benchmark for Solana post-quantum TPU, QUIC ingress, SigVerify, and Firedancer ring footprint (8 KiB vs 12 KiB). |
| [solana-pq-consensus-bench](https://github.com/vardekxyz/solana-pq-consensus-bench) | Compiled Rust and Lean 4 benchmark of SIMD-0772 3-chunk QUIC votes, Aerie Falcon-512 lattice SNARKs, and Quantumglow Ax W-OTS+ under 200 ms slots. |
| [solana-pq-vote-aggregation-bench](https://github.com/vardekxyz/solana-pq-vote-aggregation-bench) | Compares raw SIMD-0772 ML-DSA-44 consensus vote verification against STARK-folded PQ signature aggregators within Solana's 200 ms slot budget. |
| [quantumglow-stark-bench](https://github.com/vardekxyz/quantumglow-stark-bench) | Quantumglow STARK vote aggregation benchmarks (leanVM vs Plonky3 PR #2533 Flock, AVX-512 vs AVX2) with Lean 4 proofs. |
| [rotor-quic-pq-bench](https://github.com/vardekxyz/rotor-quic-pq-bench) | Solana PQ QUIC handshakes (Firedancer `fd_quic_tls`) and Rotor 32:32 shred fanout benchmarks with Lean 4 proofs. |
| [jito-pq-bundle-bench](https://github.com/vardekxyz/jito-pq-bundle-bench) | Verified Jito MEV bundle and BAM post-quantum ML-DSA-44 (SIMD-0759) benchmark and Lean 4 bounds. |
| [solana-pq-sigverify-cache](https://github.com/vardekxyz/solana-pq-sigverify-cache) | FIPS 204 ML-DSA-44 validator SigVerify ExpandA and expanded-pubkey cache benchmark replayed on Solana mainnet slots. |
| [solana-pq-pubkey-dedup](https://github.com/vardekxyz/solana-pq-pubkey-dedup) | Mainnet 200 ms slot post-quantum pubkey deduplication prototype and benchmarks for Solana. |
| [solana-pq-benchmarks](https://github.com/vardekxyz/solana-pq-benchmarks) | Reproducible FN-DSA-512 (Scheme 0x02) SigVerify and 1,000-tx DeFi replay benchmarks, plus SIMD-0781 witness-separated shredder, FEC, and convex fee curve stress tests. |
| [solana-pq-wallet-bench](https://github.com/vardekxyz/solana-pq-wallet-bench) | Empirical 4-tier Solana post-quantum wallet-signing benchmark (Native Rust, Browser WASM, Pure JS, Cortex-M4 and Ledger SE SRAM/APDU budgets). |
| [ledger-pq-sram-bench](https://github.com/vardekxyz/ledger-pq-sram-bench) | Empirical SRAM stack-watermark benchmark for post-quantum Solana signing on Ledger Secure Elements. |

### Security audits, DoS benchmarks, and simulators

| Repository | Description |
| --- | --- |
| [solana-pq-witness-dos](https://github.com/vardekxyz/solana-pq-witness-dos) | ML-DSA-44 shred starvation benchmark, Agave v5.0 witness separation and byte-weighted fee patch, and SIMD draft. |
| [solana-pq-sigverify-dos](https://github.com/vardekxyz/solana-pq-sigverify-dos) | Adversarial forged ML-DSA-44 SigVerify DoS and cache-thrashing benchmark suite for Solana SIMD-0759. |
| [solana-200ms-sigverify-dos](https://github.com/vardekxyz/solana-200ms-sigverify-dos) | Multi-core C benchmark for Solana 200 ms slot (SIMD-0525) PQ SigVerify DoS saturation and stateless pre-filters (Ed25519, ML-DSA-44, Falcon-512). |
| [quantumglow-stateful-audit](https://github.com/vardekxyz/quantumglow-stateful-audit) | Stateful hash-based signature security audit for Solana Alpenglow (Quantumglow-Ax and Quantumglow-Tx) with Rust failover/retry forgery PoCs and Lean 4 proofs. |
| [falcon512-diff-fuzz](https://github.com/vardekxyz/falcon512-diff-fuzz) | Differential fuzzing of 4 unmodified Falcon-512 / NIST fixed-point FN-DSA verifiers on Solana with a Lean 4 spec. |
| [edgenet-txv2-sig-harness](https://github.com/vardekxyz/edgenet-txv2-sig-harness) | Reproducible Rust, TypeScript, and Lean 4 breakage harness for Solana Edgenet TxV2 5,099-char signatures. |
| [solana-qday-simulator](https://github.com/vardekxyz/solana-qday-simulator) | Compiled Rust simulator and benchmark suite for Solana SIMD-0782 Q-Day cutover, two-stage PQ recovery SigVerify, and stateful DoS verification. |
