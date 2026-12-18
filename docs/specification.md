# Specification and implementation scope

The upstream [CPP-019: Data Quality Assessment](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-019.html) describes a broad data quality assessment process. Arkivum's current File Data Quality service implements a technical file-level reporting subset of that process.

| Related process | Evidence returned by the current implementation |
| --- | --- |
| CPP-003 — Integrity checking | File checksums, available as a verification baseline |
| CPP-007 — Virus scanning | Recorded scan status, reason and timestamp when available |
| CPP-008 — File format identification | Format candidates and persisted provenance |
| CPP-009 — Metadata extraction | Available metadata, including supported technical extraction when requested |

See the [EDEN CPP catalogue](https://eosc-eden.github.io/wp1-cpp-descriptions/) for the normative process descriptions. For the identification component, consult the [EDEN FFIS specification](https://github.com/EOSC-EDEN/eden-ffis/blob/main/docs/specification.md).

This page describes implementation scope, not a new EDEN normative specification or a claim of full CPP conformance. See [Scope and limitations](explanation/limitations.md) for gaps and boundaries.
