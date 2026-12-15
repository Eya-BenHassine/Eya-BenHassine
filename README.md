# Eya Ben Hassine

Computer science graduate focused on security, based in Msaken, Tunisia. I build systems that check their
own integrity: hybrid signatures, hash-chained logs, and actions that wait for a person's approval.

Bachelor's in Computer Science (Horizon School of Digital Technologies, 2026), highest honours,
ranked 1st of 53. Applying for a Master's in cyber security.

## Projects

| Project | What it is |
| --- | --- |
| [luminol](https://github.com/Eya-BenHassine/luminol) | A SIEM pipeline in Rust. Today it reads captures offline, runs three detection rules, reports the post-quantum readiness of each TLS server, and keeps events in a hash-chained store checked against an off-host checkpoint. Signing the store and an MCP server hardened against log poisoning come next. |
| [hybridsig](https://github.com/Eya-BenHassine/hybridsig) | Hybrid signatures in TypeScript: every signature carries ECDSA secp256k1 and ML-DSA-65 (FIPS 204), and it verifies only when both do. v0.1.0 [on npm](https://www.npmjs.com/package/hybridsig) with build provenance; 212 tests. Not audited. |
| Sealbreak | A party game about what happens to signatures when quantum computers arrive. The classic seal is real ECDSA on a toy curve a phone can break; the double seal adds ML-DSA-65 and holds. 358 tests. Repository opening soon. |
| [Cyberg MCP server](https://github.com/ndi-2026-khaliha-ala-claude/ndi-2026/tree/d684b2dffbe4fc7588aef5efff7b1f9dd0044c9f/backend/app) | Nuit de l'Info 2026, team of 10+. I built the team's MCP server: seven controls on every request, a person's approval before any write, a SHA-256 hash-chained audit log. Its built-in audit repels 13 of 13 attacks. |
| [cloud-activity-risk-checker](https://github.com/Eya-BenHassine/cloud-activity-risk-checker) | Reads AWS CloudTrail logs and flags risky activity. Every rule maps to a MITRE ATT&CK technique. |
| LuxSystem | Final-year internship at Carthagos Systems, graded 19/20: transaction signing isolated from the network, classical and post-quantum signatures, on a Raspberry Pi 5. The code is confidential. |

## Contact

Portfolio: [eya-benhassine.vercel.app](https://eya-benhassine.vercel.app) · [benhassineeya97@gmail.com](mailto:benhassineeya97@gmail.com) · [LinkedIn](https://www.linkedin.com/in/eya-ben-hassine-165678386)

Arabic, English, French, Spanish, Italian.
