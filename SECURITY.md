# Security Policy / Sicherheitsrichtlinie

## Reporting a Vulnerability / Sicherheitslücke melden

If you discover a security vulnerability or security concern within any repository in the `dev-bricks` organization (or the tools migrated to [`13upto200`](https://github.com/13upto200)), please report it responsibly:

1. **Do NOT open a public issue** or disclose vulnerability details publicly before a fix is available.
2. Use [GitHub Security Advisories](https://docs.github.com/en/code-security/security-advisories) on the affected repository to create a private draft advisory.
3. Or contact the maintainers directly via email:
   - `kontakt@lukas-geiger-ai.de`

---

## Response Timeline / Reaktionszeit

This is a small open-source project. The times below are goals, not commitments.

Dies ist ein kleines Open-Source-Projekt. Die folgenden Zeiten sind Ziele, keine Zusagen.

- **Acknowledgment / Eingangsbestätigung:** within 48 hours / innerhalb von 48 Stunden
- **Initial assessment / Erste Einschätzung:** within 7 to 14 days / innerhalb von 7 bis 14 Tagen
- **Fix / Behebung:** typically within 30 days, depending on severity / meist innerhalb von 30 Tagen, je nach Schwere

---

## Supported Versions / Unterstützte Versionen

| Repository / Package | Supported Release | Security Updates |
|---|---|---|
| Organization redirect profile (`dev-bricks/.github`) | Latest commit on `main` | :white_check_mark: Supported |
| Migrated standalone tools | Maintained in [`13upto200`](https://github.com/13upto200) | See target repository `SECURITY.md` |
| Archived repository (`fable-5-hunter`) | Historical reference / read-only | :x: End of Life / Historical Snapshot |

---

## Security Invariants / Sicherheitsinvarianten

- **Network, telemetry, and data behavior:** Properties vary by migrated repository and are described in each target repository's `SECURITY.md` in [`13upto200`](https://github.com/13upto200).
- **Privilege requirements:** Desktop utilities run unprivileged by default; tools with explicit elevation workflows document those boundaries per repository.
