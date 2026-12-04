# Quantum Shield plugin for Grok Build

Post-quantum readiness inside your coding agent: **SCAN → FIX → VERIFY**.

Quantum Shield finds cryptography that a future quantum computer can break (RSA, elliptic-curve keys and signatures, classical TLS key exchange). It also finds crypto that is already weak today (SHA-1, MD5, 3DES, TLS 1.0/1.1). It then helps you move to the NIST post-quantum standards: ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205) and hybrid X25519MLKEM768 TLS.

By [PROJECT486 Labs](https://project486.org/shield). Technical note: [doi:10.5281/zenodo.24811691](https://doi.org/10.5281/zenodo.24811691). License: Apache-2.0.

## Install

**Grok Build plugin.** Install from this repository:

```
grok plugin marketplace add project486-labs/quantum-shield-plugin
grok plugin install quantum-shield --trust
```

Once the plugin is listed in the official catalog, you can also install it in a session: `/marketplace` → **quantum-shield** → `i`.

**MCP server only (no plugin).** Add this to `~/.grok/config.toml`:

```toml
[mcp_servers.quantum-shield]
url = "https://project486.org/shield/mcp"
```

**Grok on the web.** Go to grok.com → Connectors → New connector → Custom, and enter the URL `https://project486.org/shield/mcp`. No authentication is needed.

**Other agents** (Claude Code, Cursor and others): add a remote / Streamable HTTP MCP server with the same URL.

Then type `/quantum-shield example.com` in a Grok Build session, or just ask "Is example.com quantum-safe?"

## What's included

| Component | Contents |
|---|---|
| MCP server (`.mcp.json`) | Hosted server at `https://project486.org/shield/mcp` (Streamable HTTP) |
| Skill (`skills/quantum-shield`) | The SCAN → FIX → VERIFY workflow and safety rules for the agent |

### Hosted tools

| Tool | What it does | Read-only |
|---|---|---|
| `scan_website` | TLS check of a public website: hybrid PQ key exchange, certificate algorithms, TLS versions, legacy ciphers, HSTS; grade 0–100 with fixes | yes |
| `check_packages` | Known vulnerabilities for exact package versions (OSV.dev) | yes |
| `explain_algorithm` | Quantum status and recommended replacement for an algorithm | yes |

### Optional local server (code, configs, keys)

This plugin does not install or run anything on your machine. If you also want your agent to scan and fix local code, server configs and key files, install the separate local MCP server yourself. See the instructions and the published checksum at [project486.org/shield/developers](https://project486.org/shield/developers#mcp).

The local server runs entirely on your machine and adds these tools:

- `scan_project`
- `propose_fixes`, which shows diffs and never writes anything.
- `apply_fixes`, which writes only the fix ids you approve. Each file is checked by hash and backed up first, then validated (`nginx -t`, `sshd -t`, `haproxy -c` and others), and rolled back automatically if validation fails.
- `rollback`, `list_backups`, `verify_project`
- `generate_cbom` (CycloneDX 1.6)
- `check_dependencies`
- `pqc_status`

## Network endpoints and data

| Endpoint | When | Data sent |
|---|---|---|
| `https://project486.org/shield/mcp` | Hosted tools | Tool arguments: the website name, or package name/version. Nothing is stored. Rate limit: 6 scans/min, 40/h per IP. |
| The website you ask to scan | `scan_website` | A standard TLS handshake and one HTTPS `HEAD` request (for HSTS). Public addresses only; private and internal ranges are refused. |
| `https://api.osv.dev` | `check_packages`, `check_dependencies` | Ecosystem, package name and version only |

**Credentials:** none. No account, API key or OAuth is needed.

**Local server (optional, installed separately):** it makes no network calls except the rows above. Your source code, configs and keys are never uploaded.

## Limits

- A good grade means these checks found no known issues. It does not mean a system is "quantum-proof".
- Quantum Shield does not reload or restart services. Test changed server configs before reloading.
- CNSA 2.0 mode is a reference check, not a certification.

## Privacy

[project486.org/shield/privacy](https://project486.org/shield/privacy)

## Support

- [project486.org/shield](https://project486.org/shield)
- [project486.org/shield/developers](https://project486.org/shield/developers#mcp)
- Issues: GitHub issues on this repository
