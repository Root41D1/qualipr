# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The history of earlier releases (the original ARTEX project and the artex-global multilingual
edition) is preserved unchanged in [`docs/history/`](docs/history/). Lineage and credits:
[NOTICE.md](NOTICE.md).

## [Unreleased]

### Changed

- **Rebranded to Qualipr.** New name, logo and favicon; renamed the binary (`qualipr`), Go
  module, Docker service/image, detection rule files, docs and READMEs.
- **Environment variables renamed** `ARTEX_*` → `QUALIPR_*`. Rename these keys in your `.env`
  when upgrading (`QUALIPR_PG_DSN`, `QUALIPR_LANG`, `QUALIPR_LLM_*`, `QUALIPR_TAG`, ...).
- **Login username is now `Qualipr`**; cookie / localStorage keys renamed, so users sign in again once.
- In-app self-update now checks the Qualipr repository.
