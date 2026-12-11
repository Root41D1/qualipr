# NOTICE — credits, lineage and modifications

Qualipr is free software released under the **GNU Affero General Public License v3.0**
(see [LICENSE](LICENSE)). It is a **modified version** of earlier open-source work, and the
credits below are kept as the license requires.

## Lineage

| Project | Authors | License |
|---|---|---|
| [ARTEX](https://github.com/Autumn-27/ARTEX) — the original autonomous penetration-testing system | Autumn-27 and contributors | AGPL-3.0 |
| [artex-global](https://github.com/jiwoochris/artex-global) — multilingual (English/Korean/Chinese/Spanish/Japanese) edition of ARTEX | jiwoochris and contributors | AGPL-3.0 |
| **Qualipr** (this repository) — modified version of artex-global | Root41D1 and contributors | AGPL-3.0 |

Copyright in the original work remains with its respective authors. Their contributor lists
and release notes are preserved unchanged in [`docs/history/`](docs/history/)
(`CHANGELOG.zh.md` is the original ARTEX release history and contributor list).

The agent SDK [norma](https://github.com/Autumn-27/norma) and the web UI template
(see [`web/LICENSE`](web/LICENSE)) are third-party components under their own licenses.

## Modifications made in Qualipr (2026-12-11)

These changes were made to artex-global to produce Qualipr:

- Renamed the product, binary, Go module (`github.com/Root41D1/qualipr`), Docker service and
  image (`ghcr.io/root41d1/qualipr`), detection rule files and documentation to **Qualipr**.
- Replaced the logo, favicon and visible UI/README text; the fixed login username is now `Qualipr`.
- Renamed environment variables from `ARTEX_*` to `QUALIPR_*` (for example `ARTEX_PG_DSN` →
  `QUALIPR_PG_DSN`, `ARTEX_LANG` → `QUALIPR_LANG`). Existing deployments must rename the keys in
  their `.env` / environment when upgrading.
- Renamed the browser cookie / localStorage keys (`artex_*` → `qualipr_*`); users are signed out once.
- Pointed the in-app self-update at the Qualipr repository.

All other functionality is as in artex-global. Run `git log` for the complete, per-file history,
which includes the history of the earlier projects.

## Source availability (AGPL-3.0 §13)

If you run a modified Qualipr as a network service, you must offer its users the corresponding
source code. The source of this version is available at <https://github.com/Root41D1/qualipr>.
