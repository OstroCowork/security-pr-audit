# Zero-Trust Security & OWASP Audit (`security-pr-audit`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-prompts-7c3aed.svg)](https://marketplace.ostrojs.com/prompts/security-pr-audit)
[![Category](https://img.shields.io/badge/Category-security-f59e0b.svg)](https://marketplace.ostrojs.com/prompts/security-pr-audit)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/prompts/security-pr-audit)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fprompts-1f2937.svg)](https://github.com/OstroCowork/security-pr-audit)

Audits code changes for OWASP vulnerabilities, SQL injection, path traversal, SSRF, secret leaks, and sandbox escapes.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`prompt.json`](./prompt.json) | Canonical prompt manifest, variables schema, governance fields, and repository metadata |
| [`PROMPT.md`](./PROMPT.md) | Prompt template executing zero-trust security audit across target changes |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Variables & Governance

- **Extension Type:** `prompts` (`security`)
- **Publisher Tier:** `official_optional` · **Audience:** `system_only` · **Removable:** `true`
- **Invocation:** `@prompts:security-pr-audit`

| Variable | Required | Purpose |
| :--- | :--- | :--- |
| `target` | Declared in `variables` | Target files, pull request diff, or subsystem to audit |

---

## Structured Prompt Blueprint & Review Criteria (`PROMPT.md`)

1. **Input, Path, URL & SQL Validation**
   - Verify all external inputs, file paths, URLs, and SQL statements are strictly validated and escaped.
2. **Encrypted Secret Isolation**
   - Check that API keys and tokens are stored exclusively in encrypted Vault storage and never logged or exposed.
3. **Privilege & Sandbox Boundaries**
   - Verify privilege boundaries (`audience`, `publisherTier`, workspace path ownership).
4. **Exploit-Backed Findings**
   - List every finding with a concrete exploit scenario and exact surgical fix.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/prompts/security-pr-audit](https://marketplace.ostrojs.com/prompts/security-pr-audit)
- **Repository:** [https://github.com/OstroCowork/security-pr-audit](https://github.com/OstroCowork/security-pr-audit)
- **Issues:** [https://github.com/OstroCowork/security-pr-audit/issues](https://github.com/OstroCowork/security-pr-audit/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
