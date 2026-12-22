# phish-early-warning

Open early-warning toolkit for national CERTs: detecting phishing domains that impersonate local brands.

**Status:** planning. Code will be published here as the toolkit is built.

## Why

Global blocklists and abuse statistics mostly cover phishing against large international brands. Phishing that
targets the banks, payment apps and government services of smaller countries is often missed. In our measurement of
Uzbekistan, only 2 of 39 sampled live phishing domains had any report in ICANN Domain Metrica (22 December 2026).

## Planned scope

- Passive collection from gTLD zone files (ICANN CZDS), Certificate Transparency logs and newly registered domain feeds
- Per-country configuration: brands, official domains, lure words, languages
- Enrichment with DNS, RDAP and open blocklists; a review queue for analysts
- Export to STIX 2.1 / MISP and registrar-grouped abuse reports
- Documentation in English, Russian and Uzbek

The toolkit only reads public or licensed data. It does not visit phishing pages or submit scans. CZDS zone files are
never redistributed; each user works with their own CZDS account.

## Use of generative AI

The research code this project builds on was written with substantial help from AI coding assistants (Anthropic
Claude, OpenAI Codex). This README and the project description were drafted with help from Claude. Any future
contribution policy on generative AI will be published in this repository.

## Licence

MIT, see [LICENSE](LICENSE).

## Contact

Farxod Shaymanov, Department of Information Technologies, Termez State University, Uzbekistan.
ORCID: [0009-0002-8234-9435](https://orcid.org/0009-0002-8234-9435)
