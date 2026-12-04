---
name: quantum-shield
description: Check websites, servers, code and dependencies for cryptography that quantum computers can break (RSA, ECC, classical TLS key exchange) or that is already weak (SHA-1, MD5, 3DES, TLS 1.0/1.1), and plan or apply post-quantum fixes (hybrid X25519MLKEM768 TLS, ML-KEM, ML-DSA, SLH-DSA). Use for "is my site quantum-safe", PQC migration, CBOM, NIST 2030/2035 deadlines.
when-to-use: The user asks about post-quantum / quantum-safe readiness, PQC migration, harvest-now-decrypt-later risk, TLS key exchange, RSA/ECDSA/Ed25519 usage, a cryptographic bill of materials (CBOM), or CNSA 2.0 / NIST IR 8547 timelines.
user-invocable: true
argument-hint: "[website or project folder]"
---

# Quantum Shield — SCAN → FIX → VERIFY

Tools come from the `quantum-shield` MCP server bundled with this plugin.

## Hosted tools (enabled by default)

- `scan_website` — read-only TLS check of a **public** website: is hybrid post-quantum key exchange (X25519MLKEM768) negotiated, certificate algorithms, TLS versions, legacy ciphers, HSTS, grade 0–100.
- `check_packages` — look up exact package versions on OSV.dev (only ecosystem/name/version are sent).
- `explain_algorithm` — quantum status and replacement for an algorithm (RSA, secp256k1, Ed25519, AES-128, ML-KEM-768…).

## Workflow

1. **Scan.** Run the matching tool. Explain the result in plain language: what is quantum-vulnerable, what is already weak today, and why it matters (harvest-now-decrypt-later for key exchange; forged signatures later for RSA/ECDSA).
2. **Fix.** For a website, give the concrete server change (e.g. enable `X25519MLKEM768` in nginx/Caddy/HAProxy/OpenSSL 3.5, disable TLS 1.0/1.1) using the recommendations the tool returned. When editing the user's config files yourself, show the diff and get approval first.
3. **Verify.** After the change is deployed, run `scan_website` again and compare the grade and findings.

## Rules

- Report only what the tools return. Never invent findings, grades, or claims such as "quantum-proof" or "protected". A good grade means these checks found no known issues.
- `scan_website` refuses private, loopback and internal addresses. Do not try to work around it.
- Do not paste private keys or secrets into any tool.

## Local mode (optional)

Scanning and fixing local code, server configs and key files is done by a separate local MCP server that the user installs themselves (instructions: https://project486.org/shield/developers#mcp). It adds scan_project, propose_fixes, apply_fixes (backup, validation and automatic rollback), rollback, verify_project, generate_cbom, check_dependencies and pqc_status. If those tools are available, always show propose_fixes diffs to the user and apply only the fix ids they approve. Do not download or install anything on the user's behalf.

More: https://project486.org/shield · Paper: https://doi.org/10.5281/zenodo.24811691
