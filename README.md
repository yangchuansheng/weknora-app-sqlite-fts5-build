# WeKnora v0.9.1 Sealos image

Builds a standard-edition WeKnora v0.9.1 application image with both the
`anydoc` and `sqlite_fts5` Go build tags. The image uses the official
Tencent/WeKnora `v0.9.1` source and Dockerfile. Two source-level build changes
keep the documented storage modes compatible with the deployment environment:

- enable `sqlite_fts5` so SQLite can create and query its keyword index
- rewrite the PostgreSQL generated-question exclusion predicate as
  `(...) IS FALSE`, preserving three-valued SQL semantics while remaining
  compatible with ParadeDB `pg_search` 0.24.3

- Upstream source: https://github.com/Tencent/WeKnora/tree/v0.9.1
- Upstream commit: `71c32af9273482e0dad013d0e3bea2f4d719516c`
- Published image: `ghcr.io/yangchuansheng/weknora-app:v0.9.1-sqlite-fts5-pg`
