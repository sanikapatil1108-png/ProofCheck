# ProofCheck
ProofCheck is a zero-trust cryptographic verification and document integrity platform designed to make digital records tamper-evident, independently verifiable, and mathematically defensible.

The platform provides a single unified cryptographic engine supporting two enterprise domains:

Side 1 — Institutional ProofCheck: Official document registration for universities, government agencies, and enterprises (degrees, certificates, titles, contracts). Every registered file is fingerprinted via SHA-256, batched into RFC 6962 domain-separated Merkle trees, and pinned to both an append-only Ed25519-signed ledger and an Ethereum EVM smart contract.
Side 2 — CreatorProof: Provenance and attribution infrastructure for digital artists, writers, and creators. Creators sign cryptographic manifests using browser-managed Ed25519 keypairs, link derivative versions into immutable version graphs, and share public verifiable certificate pages.
