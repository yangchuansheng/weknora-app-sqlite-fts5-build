# WeKnora v0.9.1 SQLite FTS5 image

Builds a standard-edition WeKnora v0.9.1 application image with both the
`anydoc` and `sqlite_fts5` Go build tags. The image uses the official
Tencent/WeKnora `v0.9.1` source and Dockerfile; the only build change is
enabling `sqlite_fts5` so the documented SQLite deployment mode can create and
query its keyword index.

- Upstream source: https://github.com/Tencent/WeKnora/tree/v0.9.1
- Upstream commit: `71c32af9273482e0dad013d0e3bea2f4d719516c`
- Published image: `ghcr.io/yangchuansheng/weknora-app:v0.9.1-sqlite-fts5`
