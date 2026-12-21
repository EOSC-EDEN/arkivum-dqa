# Arkivum Data Quality Assessment Service (DQA)

The Arkivum Data Quality Assessment Service (DQA) provides
technical assessment of files and datasets through the Arkivum
EOSC EDEN Wrapper.

The service combines multiple digital preservation checks to
help users understand the characteristics, integrity and
condition of their digital content and inform subsequent
preservation decisions.

## Documentation

A more comprehensive variant of this documentation can be found below:

- [Full service documentation](https://eosc-eden.github.io/arkivum-ffis/)

You may register for the Arkivum EDEN Wrapper via the following:
- [Arkivum EDEN Wrapper and service registration](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

More on this below.

## Capabilities

The service provides:

- File attributes, including file size.
- Checksum generation using SHA-256, SHA-512, MD5 and Adler-32.
- Virus scanning and associated scan results.
- File format identification using multiple identification tools
  and signature libraries.
- File format identification provenance.
- Technical metadata extraction.
- Structured JSON reports for individual files and datasets.
- Etc.

## Assessment components

| Component | Purpose |
| --- | --- |
| Integrity checking | Generate checksums to support subsequent verification of file integrity |
| Virus scanning | Identify potential threats and report available scan results |
| File format identification | Identify file formats using Siegfried, Magika, Libmagic and Apache Tika |
| Provenance | Retain evidence of how file format identifications were obtained |
| Metadata extraction | Retrieve available technical and descriptive metadata |
| File attributes | Report basic characteristics of submitted files |

These results provide technical evidence to support data quality
assessment and digital preservation activities. They do not
constitute a comprehensive assessment of scientific quality,
authenticity, completeness or suitability for preservation.

## File format identification

DQA incorporates file format identification capabilities from
the [Arkivum File Format Identification Service (FFIS)](https://eosc-eden.github.io/arkivum-ffis/).

Identification results include PRONOM, MIME, Library of Congress
and Wikidata candidates, together with available tool versions,
signature information, match evidence and confidence scores.

Users requiring only file format identification can access
FFIS as a separate service through the Arkivum EDEN Wrapper.

## Accessing the service

DQA is available through the Arkivum EDEN Wrapper, which
provides a common interface for accessing Arkivum's digital
preservation and file analysis services.

For registration, authentication and service access, consult
the [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

## EDEN specification

The service supports the technical file-level aspects of
[EOSC EDEN CPP-019: Data Quality Assessment](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-019.html).

It also incorporates capabilities associated with the following
Common Preservation Processes:

- CPP-003 — Integrity Checking
- CPP-007 — Virus Scanning
- CPP-008 — File Format Identification
- CPP-009 — Metadata Extraction

See the [EDEN CPP catalogue](https://eosc-eden.github.io/wp1-cpp-descriptions/)
for further information.

## About this repository

This repository contains documentation for Arkivum's
implementation of the EDEN Data Quality Assessment Service,
rather than a standalone distribution of the Arkivum platform.