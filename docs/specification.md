# Specification and implementation scope

The Arkivum Data Quality Assessment (DQA) service is designed to support [CPP-019: Data Quality Assessment](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-019.html).  CPP-019 describes a broad data quality assessment process. Arkivum's current DQA service only implements technical file-level indicators and not everything that may be required by CPP-019.

| Related process | Evidence returned by the current implementation |
| --- | --- |
| CPP-003 — Integrity checking | File checksums |
| CPP-007 — Virus scanning | Virus status, including reason and timestamp when available |
| CPP-008 — File format identification | File format identifiers and provenance |
| CPP-009 — Metadata extraction | Available metadata that has been extracted from a file |

See the [EDEN CPP catalogue](https://eosc-eden.github.io/wp1-cpp-descriptions/) for more details of each preservation process. For the identification component, consult the [EDEN FFIS specification](https://github.com/EOSC-EDEN/eden-ffis/blob/main/docs/specification.md).

This page describes implementation scope, not a new EDEN normative specification or a claim of full CPP conformance. See [Scope and limitations](explanation/limitations.md) for gaps and boundaries.
