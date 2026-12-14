# HTTPulse — v1.2.0

**Python-based HTTP evidence analysis and diagnostics**

HTTPulse is a command-line application for preserving, normalizing, comparing and reporting on HTTP evidence from authorized laboratory and security assessments.

## Project materials

- [Download the complete v1.2.0 source archive](./HTTPulse-v1.2.0-source.zip) — contains the original application source, README, architecture documentation, tests, synthetic examples, license and validation records.
- [License](./LICENSE)

Extract the archive to inspect the complete source tree and original documentation.

## Key features

- Offline processing of raw HTTP, HAR, Burp XML, JSON and JSONL evidence.
- Structured HTTP request and response comparison.
- Local SQLite evidence storage, SHA-256 fingerprints and provenance history.
- Output redaction and reports in Markdown, JSON and CSV.
- Contextual, passive observations of HTTP security configuration.
- Explicitly scoped, bounded HTTP diagnostics with no automatic discovery, credential testing or exploitation.
- Offline PCAP import and laboratory-focused diagnostic capabilities.

## Technology

Python 3.11+, Typer, Rich, Pydantic, SQLite, optional HTTPX and HTTP/2 support.

The source archive separates parsing, models, storage, analysis, comparison, reporting, and redaction into distinct modules.

## Validation

The distribution's own validation documentation reports:

| Metric | Reported result |
|---|---|
| Regression tests | 169 passing on each tested Python 3.11–3.14 environment |
| Offline base-only regression tests | 136 passing |
| Combined line and branch coverage | 92.48% |
| Packaging | Source and wheel builds validated |

These are the supplied project's recorded local results, not a new independent test run by this portfolio upload. See `VALIDATION.md` inside the archive for methodology, scope and limitations.

## Responsible use and limitations

HTTPulse is intended for authorized evidence analysis and bounded diagnostics. Offline analysis does not contact imported destinations. Configuration observations are informational or potential issues rather than proof of exploitability. Original evidence can contain sensitive information and must be protected; never publish live captures, tokens or local assessment databases.

## License

MIT, copyright 2026 HTTPulse contributors. The original attribution and license are preserved.
