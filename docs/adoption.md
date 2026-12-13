# Operating kit adoption

Prepared 13 December 2026 · Adoption date pending approved merge · Public-safe adoption extract · owner review pending

Public-safe Edition 1 for owner review. This repository pins the public guide. The private source mapping is retained in the private registry.

- Pinned guide SHA-256 `8ffa961d6aabdc60499238a38656764ccc6627931ab68adb72664024a09a0b2e`.
- Verify `sha256sum -c docs/operating-standard.sha256`. 3 procedures are pinned in `.agents/skills/pins.json`.
- Baseline [`1b6e494a5118a08b0d12c4212be116d2274b20c0`](https://github.com/mohanoor-ai/uk-retail-online-shift-engineering/tree/1b6e494a5118a08b0d12c4212be116d2274b20c0). Existing product records remain the authority for their own scope.
- Local stack evidence appears in the [change record](../features/operating-standard-adoption/change-record.md). The five-minute PR integrity job excludes drafts and fork heads. It uses no secrets or deployment permissions. Existing project workflows remain in place.

Retain existing infrastructure code and data sources. No connection, provisioning or live ingest is part of this adoption. Review the ingestion code and service configuration without starting containers.
