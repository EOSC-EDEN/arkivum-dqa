# Arkivum Data Quality Assessment Service

The Arkivum File Data Quality service supports technical assessment of files for EOSC EDEN [CPP-019 (Data Quality Assessment)](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-019.html). It runs through the Arkivum EDEN Wrapper, combines file attributes, checksums, virus scan results and available metadata (including file format identification and its provenance), and produces a per-file JSON or CSV report. This is an implementation of the technical file-level portion of CPP-019, not a complete assessment of all its quality dimensions. See [Specification](specification.md) for scope and status.

## Getting access

Use the [Arkivum EDEN Wrapper repository](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper) for common service access, registration, authentication and data-staging instructions. The service endpoint and credentials are supplied through the Wrapper access process.

## Start here

- [First assessment with curl](tutorials/first-request-curl.md)
- [First assessment in the web UI](tutorials/first-request-web-ui.md)
- [REST API reference](reference/rest-api.md)
- [Result format and statuses](reference/result-container.md)

For file format identification only, use the Wrapper's separate FFIS service. DQA continues to include the same file format information alongside its other checks.
