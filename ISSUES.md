# HEDI-ONE-ONE Contracts — Open Issues

This file documents high-priority, high-difficulty engineering issues for the contracts repository.

---

## Issue #1 — Implement Formal Verification of Registry Contract Invariants Using Kani

**Labels:** `enhancement` `high-difficulty` `security` `formal-verification`

**Difficulty:** ⭐⭐⭐⭐⭐

### Background

The Registry contract (`contracts/registry`) stores worker listings on-chain and enforces curator-only write access. While the existing fuzz tests (`contracts/fuzz`) provide good coverage of edge-case inputs, they cannot prove the absence of certain classes of bugs — they can only find them. Critical invariants like "a non-curator can never register a worker" or "a revoked worker listing can never be re-activated without a curator" require formal verification to prove unconditionally.

### Problem

- Fuzz tests are probabilistic — they may miss low-probability invariant violations.
- The existing `cargo-fuzz` setup targets `libfuzzer` input generation but does not assert algebraic invariants over the state machine.
- There is no proof that the access control matrix (admin → curator → worker → read-only) is exhaustive — an unexpected permission path could exist.
- Soroban's `testutils` library allows arbitrary state manipulation in tests, which is not equivalent to formal verification of the contract's execution model.

### Proposed Solution

1. Add **Kani** (AWS's Rust formal verifier) to the workspace as a development tool. Add a `kani` feature flag to the registry crate's `Cargo.toml` that enables Kani harnesses without affecting production builds.
2. Write Kani proof harnesses for the following invariants:
   - **Invariant 1 (Access Control):** For all inputs, `register_worker` called by a non-curator address always returns `ContractError::Unauthorized`.
   - **Invariant 2 (Idempotency):** Calling `update_worker` on an already-up-to-date worker record produces a state that is byte-for-byte equal to the pre-call state.
   - **Invariant 3 (Revocation Finality):** Once `revoke_worker` has been called for a `worker_id`, no sequence of subsequent calls to any public function can return that worker to an `Active` status without first calling `reinstate_worker` as an admin.
3. Integrate Kani into the CI pipeline as a separate job that runs on a schedule (daily) rather than on every PR push (due to runtime cost).
4. Document each harness with the invariant it proves and the bound used (`kani::unwind`).

### Acceptance Criteria

- [ ] All three Kani harnesses pass with unwind bound of 5 or higher.
- [ ] The Kani harnesses are gated behind a `#[cfg(kani)]` attribute — normal `cargo test` builds are not affected.
- [ ] The CI job reports proof success or failure as a check on the PR.
- [ ] Each harness has a comment explaining the invariant in plain language.
- [ ] A `FORMAL_VERIFICATION.md` document explains how to run the harnesses locally and interpret results.

### Technical Considerations

- Kani currently requires Rust nightly — pin the nightly version in `rust-toolchain.toml` for the Kani CI job only (separate from the stable build).
- Soroban host types (like `Address`, `Symbol`) need stubs for Kani — use `kani::any::<u64>()` to represent opaque values where necessary.
- Kani's memory model does not support full Soroban host execution — restrict harnesses to pure logic functions extracted from the contract entry points.

---

## Issue #2 — Implement Upgradeable Contract Architecture with Migration Safety Guards

**Labels:** `enhancement` `high-difficulty` `architecture` `security`

**Difficulty:** ⭐⭐⭐⭐⭐

### Background

The Registry and Market contracts are deployed as immutable Wasm binaries. When a bug is found or a feature needs to be added, a new contract must be deployed and all state must be manually migrated. Soroban supports contract upgrades via `env.update_current_contract_wasm()`, but the current contracts have no upgrade mechanism, no storage schema versioning, and no migration safety guards — an accidental upgrade to a broken Wasm binary would leave the contract in an inconsistent state with no rollback path.

### Problem

- There is no `upgrade(new_wasm_hash)` function on any contract — upgrades require deploying a new contract ID and migrating all data.
- Storage keys are not versioned — if an upgrade changes the layout of a stored struct, old storage data will be deserialized incorrectly, causing silent data corruption.
- There is no admin multi-sig requirement for upgrades — a single compromised admin key can upgrade the contract to malicious code.
- There is no dry-run upgrade mechanism — it is impossible to verify a new Wasm binary is compatible with existing storage before applying the upgrade.

### Proposed Solution

1. Add an `upgrade(new_wasm_hash: BytesN<32>)` admin function to each contract that calls `env.update_current_contract_wasm(new_wasm_hash)`. The function must only be callable by the `upgrade_admin` address (separate from the regular `admin` to enforce least privilege).
2. Implement **storage schema versioning**: add a `SCHEMA_VERSION` constant to each contract. On every state-reading function, assert that the stored schema version matches the current contract's expected version — if not, return a `ContractError::SchemaMismatch` error that signals a migration is needed.
3. Add a `migrate(from_version: u32)` function that transforms storage from `from_version` to the current version. The function is callable only once after an upgrade (guarded by a `MIGRATION_COMPLETE` storage flag).
4. Implement a **timelock** on upgrades: when `upgrade` is called, the new Wasm hash is stored with a `scheduled_at` timestamp. The upgrade is only applied if `env.ledger().timestamp()` is at least 24 hours after `scheduled_at`. An `cancel_upgrade()` function allows the admin to abort within the timelock window.

### Acceptance Criteria

- [ ] `upgrade` can only be called by `upgrade_admin`, not the regular `admin`.
- [ ] Calling any state-reading function after an upgrade with mismatched schema version returns `ContractError::SchemaMismatch`.
- [ ] `migrate` is callable exactly once per upgrade — a second call returns `ContractError::AlreadyMigrated`.
- [ ] The timelock correctly prevents immediate upgrades — calling `upgrade` followed immediately by any mutation fails with `ContractError::UpgradePending`.
- [ ] Integration tests cover: upgrade flow, timelock enforcement, migration, and schema mismatch detection.
- [ ] The upgrade architecture is documented in `UPGRADE_GUIDE.md` with step-by-step runbook.

### Technical Considerations

- `env.update_current_contract_wasm()` is a Soroban host function — it can only be called from within the contract, not from tests directly. Use the `testutils` `Ledger::set_wasm_hash` approach in tests.
- The schema version should be stored under a dedicated storage key (e.g., `Symbol::new(&env, "SCHEMA_V")`) that is never overwritten by application logic.

---

## Issue #3 — Implement On-Chain Dispute Resolution with Arbitrator Stake and Slashing

**Labels:** `enhancement` `high-difficulty` `economics` `dispute`

**Difficulty:** ⭐⭐⭐⭐⭐

### Background

The Dispute contract (`contracts/dispute`) provides a mechanism for resolving payment disputes between job posters and workers. The current implementation requires a designated admin to resolve disputes — a centralized failure point. For the platform to be credibly decentralised, dispute resolution must be trustless, with economic incentives (stakes and slashing) to ensure honest arbitration.

### Problem

- All dispute resolution is gated on a single `dispute_admin` address — if this key is compromised or the admin is unresponsive, disputes are permanently stuck.
- There is no economic cost to filing frivolous disputes — any party can open a dispute with no stake.
- Arbitrators have no skin in the game — they can vote arbitrarily without penalty.
- There is no appeal mechanism — a single arbitrator decision is final.

### Proposed Solution

1. Replace the single admin resolver with a **3-of-5 arbitrator committee**. Arbitrators are registered by staking a minimum of 100 XLM into the `InsurancePool` contract (`contracts/insurance_pool`). Their stake is slashed if they vote against the consensus outcome on a resolved dispute (minority opinion).
2. Implement a **dispute bond**: both disputing parties must deposit a `dispute_bond_amount` (configured by the admin as a percentage of the escrow value, minimum 5 XLM) to open a dispute. The losing party forfeits their bond — it is split between the winning party and the arbitrator pool.
3. Add a **voting window** (72 hours default): arbitrators cast votes during the window. At window close, the majority vote wins. If fewer than 3 of 5 arbitrators vote, the dispute auto-resolves in favour of the worker (anti-griefing protection for unresponsive arbitrators).
4. Implement a one-time **appeal** mechanism: the losing party can appeal within 24 hours by depositing 3× the original dispute bond. A new 5-of-7 committee is selected from the registered arbitrator pool (excluding the original committee).
5. Slashing: arbitrators in the minority of a resolved dispute have 10% of their stake slashed. The slashed amount is added to the insurance pool.

### Acceptance Criteria

- [ ] A dispute with fewer than 3 arbitrator votes after 72 hours auto-resolves in favour of the worker.
- [ ] A slashed arbitrator's stake in `InsurancePool` decreases by exactly 10% of their staked amount.
- [ ] The appeal requires a bond of 3× the original — insufficient bond returns `ContractError::InsufficientBond`.
- [ ] An original committee arbitrator cannot participate in the appeal committee for the same dispute.
- [ ] All economic flows (bond deposit, bond forfeiture, stake slashing) are verified by integration tests with real token transfers.
- [ ] The slashing mechanism is covered by property-based tests asserting: total XLM in the system before and after a dispute resolution is conserved (no XLM is created or destroyed).

### Technical Considerations

- Soroban's token interface (`soroban_sdk::token::Client`) must be used for all XLM transfers — direct storage manipulation is not sufficient.
- Arbitrator committee selection must be deterministic and verifiable — use the dispute ID and ledger sequence number as a seed for pseudo-random selection from the registered arbitrator set.
- The 72-hour window must use `env.ledger().timestamp()`, not ledger sequence numbers, for wall-clock accuracy.

---

## Issue #4 — Implement Cross-Contract Reentrancy Protection and Call Depth Limiting

**Labels:** `security` `high-difficulty` `smart-contracts`

**Difficulty:** ⭐⭐⭐⭐⭐

### Background

The Market contract (`contracts/market`) calls the Registry contract to verify worker existence before processing payments, and calls the InsurancePool contract to credit fees. This cross-contract call pattern introduces a potential reentrancy attack surface — if the Registry or InsurancePool contracts are compromised or replaced with malicious code, they could call back into the Market contract during execution, exploiting state that has been partially updated.

### Problem

- Soroban's execution model prevents direct reentrancy at the host level, but cross-contract calls using `invoke_contract` can create logical reentrancy where state invariants are violated across a call sequence.
- The Market contract does not track call depth — a crafted sequence of cross-contract calls could exhaust the call stack limit (currently 10 in Soroban) causing a panic rather than a graceful error.
- There is no check-effects-interactions pattern enforcement — state is mutated before and after cross-contract calls, creating windows where inconsistent state could be observed.
- The contract address used for cross-contract calls is stored in mutable storage — an admin could theoretically replace the Registry contract address with a malicious one mid-execution.

### Proposed Solution

1. Implement a **reentrancy guard** in the Market contract: store a `LOCKED` boolean in temporary storage at the start of every entry point function, and clear it at the end. If an entry point is called while `LOCKED` is true, return `ContractError::Reentrancy`.
2. Implement the **checks-effects-interactions** pattern strictly: all storage writes must occur before any cross-contract `invoke_contract` call. Move payment calls to the end of every function body.
3. Add **immutable contract address binding**: the Registry, InsurancePool, and FeeDistribution contract addresses are stored as `instance` storage during `initialize()` and cannot be changed afterward. Any attempt to call `set_registry_contract` after initialization returns `ContractError::AlreadyInitialized`.
4. Add a **call depth counter** in temporary storage: each entry point increments the counter at entry and decrements at exit. If the counter exceeds 5, return `ContractError::CallDepthExceeded` to prevent hitting Soroban's hard limit with a graceful error.
5. Write a formal **security invariant document** (`SECURITY_INVARIANTS.md`) listing each invariant with a reference to the code that enforces it.

### Acceptance Criteria

- [ ] Calling a Market entry point from within a cross-contract call to Market returns `ContractError::Reentrancy`.
- [ ] All storage mutations in Market entry points occur before any `invoke_contract` call (verified by a custom Clippy lint or a documentation checklist).
- [ ] Calling `set_registry_contract` after initialization returns `ContractError::AlreadyInitialized`.
- [ ] A call chain of depth 6 returns `ContractError::CallDepthExceeded` before hitting the Soroban hard limit.
- [ ] Property-based tests assert that the `LOCKED` flag is always cleared after every entry point returns (including on error paths).
- [ ] `SECURITY_INVARIANTS.md` is complete and reviewed as part of the PR.

### Technical Considerations

- Soroban temporary storage is reset at the end of each transaction — use it for the `LOCKED` flag and call depth counter (not instance or persistent storage).
- The reentrancy guard must be panic-safe: use Rust's `Drop` trait to implement a guard struct that clears `LOCKED` even if the function panics.
- Clippy cannot detect cross-contract call ordering automatically — add a `# Safety` documentation comment to every function that makes cross-contract calls explaining the ordering rationale.

---

## Issue #5 — Implement Verifiable On-Chain Worker Certification with zk-SNARK Proof Verification

**Labels:** `enhancement` `high-difficulty` `cryptography` `zero-knowledge`

**Difficulty:** ⭐⭐⭐⭐⭐

### Background

Workers on the HEDI-ONE-ONE platform are curated by community members. However, professional certifications (e.g., licensed electrician, certified plumber) are currently stored as plain text fields that any curator can write without verification. A worker could falsely claim a certification, and there is no on-chain proof of authenticity. Zero-knowledge proofs would allow workers to prove they hold a valid certification issued by a trusted authority, without revealing the raw credential data on-chain.

### Problem

- Certification claims in the Registry contract are unverified text fields — any curator can write any value.
- There is no cryptographic link between an on-chain certification claim and an off-chain credential issuer.
- Storing raw credential data on-chain would violate privacy (GDPR) — the credential itself cannot be published.
- There is no revocation mechanism for certificates — a certificate that has expired or been revoked remains valid on-chain indefinitely.

### Proposed Solution

1. Implement a **ZK certification verifier** in the Registry contract. The verifier accepts a Groth16 zk-SNARK proof, a public input (the credential hash), and a verification key hash. It calls `env.crypto().verify_sig_ed25519()` (or equivalent) to verify the proof against the stored verification key.
2. Define a circuit (using `bellman` or `arkworks-rs`) that proves: "I know a pre-image `credential` such that `SHA256(credential) = public_input` and `credential.issuer = TRUSTED_ISSUER_PUBKEY` and `credential.expiry > current_timestamp`". The proof is generated off-chain by the worker and submitted to the contract.
3. Store verification keys for each certification type (e.g., `ELECTRICIAN_LICENSE`, `PLUMBER_CERT`) in the Registry contract's instance storage, configurable by the admin.
4. Add a `certifications: Map<Symbol, CertificationProof>` field to the worker record. `CertificationProof` contains `proof_hash`, `verified_at_ledger`, and `expires_at_ledger`.
5. Implement on-chain revocation: trusted issuers can call `revoke_certification(worker_id, cert_type)` which removes the certification from the worker's record and emits a `CertificationRevoked` event.

### Acceptance Criteria

- [ ] A valid Groth16 proof for a non-expired, issuer-signed credential is accepted and stored.
- [ ] An invalid proof (tampered proof bytes) returns `ContractError::InvalidProof`.
- [ ] A proof for an expired credential (expiry timestamp < current ledger timestamp) returns `ContractError::CertificationExpired`.
- [ ] `revoke_certification` called by a non-trusted-issuer returns `ContractError::Unauthorized`.
- [ ] The end-to-end flow (proof generation → contract submission → on-chain verification) is documented in a `ZK_CERTIFICATION_GUIDE.md` with working code examples.
- [ ] Property-based tests assert: for all valid proofs, verification succeeds; for all randomly mutated proof bytes, verification fails.

### Technical Considerations

- Soroban's compute budget limits are strict — Groth16 pairing operations may exceed the instruction budget. Investigate using a lighter proof system (Plonk or STARK) if Groth16 is too compute-intensive on testnet.
- The circuit must be compiled to a fixed verification key that is embedded in the contract at deploy time — the key cannot be dynamically loaded from storage without exceeding memory limits.
- Off-chain proof generation tooling should be provided as a CLI script in the `scripts/` directory to allow workers (or their wallets) to generate proofs locally.
