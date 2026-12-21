# Arkivum Data Quality Assessment Service

The Arkivum Data Quality Assessment (DQA) service supports technical data quality assessment of files.  The DQA supports EOSC EDEN [CPP-019 (Data Quality Assessment)](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-019.html).  The Arkivum DQA is accessible through the Arkivum EDEN Wrapper.  The Arkivum DQA combines a range of information about each file it processes including: file attributes, checksums, virus scan results and available metadata (including file format identification and its provenance).  The DQA produces a JSON report per file. This is an implementation of the technical file-level portion of CPP-019, not a complete assessment of all data quality dimensions. See [Specification](specification.md) for scope and status.

## Getting access

Use the [Arkivum EDEN Wrapper repository](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper) for details of how to request access to the service including authentication and data-staging instructions. 

## Start here

- [First assessment with curl](tutorials/first-request-curl.md)
- [First assessment in the web UI](tutorials/first-request-web-ui.md)
- [REST API reference](reference/rest-api.md)
- [Result format and statuses](reference/result-container.md)

For file format identification only, use the Wrapper's separate FFIS service.  
