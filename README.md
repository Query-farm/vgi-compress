<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Compress, Decompress & Detect zstd, gzip, brotli, lz4 and More in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-compress/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-compress/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-compress/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-compress?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/compress/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-compress</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

**Multi-codec compress / decompress over a DuckDB `BLOB` column** — `zstd`,
`gzip`, `zlib`, `deflate`, `brotli`, `lz4` (frame + block), `snappy` (framed +
raw), `xz`, `lzma`, and `bzip2` — plus **codec auto-detection by magic bytes**,
level control, and size/ratio introspection.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/compress/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'compress' AS compress (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-compress'
);

-- Decode a gzip'd HTTP body column to text at scan time.
SELECT compress.main.decompress(body_gz, 'gzip')::VARCHAR AS body
FROM http_logs;

-- Identify the codec of each message in a mixed-codec column.
SELECT id, compress.main.detect_codec(value) AS codec FROM kafka_messages;

-- Auto-detect and decode a mixed-codec column with a 64 MiB/row cap.
SELECT compress.main.decompress_auto(value, 67108864) AS payload
FROM kafka_messages;
```

## Documentation

- **[Orchard: Compress, Decompress & Detect zstd, gzip, brotli, lz4 and More](https://query.farm/products/orchard/connectors/compress/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/compress/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make build   # build the worker (release)
make test    # unit + SQL tests
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
