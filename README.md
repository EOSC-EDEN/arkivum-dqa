# Arkivum Data Quality Assessment Service (DQA)

The Arkivum Data Quality Assessment Service (DQA) is a partial implementation of the EOSC EDEN specification for Data Quality Assessment. The Arkivum DQA supports technical quality assessment of files and can be accessed through the [Arkivum EOSC EDEN Wrapper](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

The service combines multiple digital preservation checks to help users understand the characteristics, integrity and condition of their digital content and to inform subsequent preservation decisions.

## Documentation

Full this documentation can be found below:

- [Full service documentation](https://eosc-eden.github.io/arkivum-dqa/)

If you are an EOSC EDEN partner then you can register to use the Arkivum DQA and the Arkivum EDEN Wrapper via the following:

- [Arkivum EDEN Wrapper and service registration](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

The Arkivum DQA is not currently available for use outside of the EOSC EDEN consortium.

## Capabilities

The service provides:

- File attributes, including file size.
- Checksum generation using SHA-256, SHA-512, MD5 and Adler-32.
- Virus scanning and associated scan results.
- File format identification using multiple identification tools and signature libraries.
- File format identification provenance.
- Technical metadata extraction.
- Structured JSON reports for individual files and datasets.


## Assessment components

| Component | Purpose |
| --- | --- |
| Integrity checking | Generate checksums to support subsequent verification of file integrity |
| Virus scanning | Identify potential threats and report available scan results |
| File format identification | Identify file formats using Siegfried, Magika, Libmagic and Apache Tika |
| Provenance | Evidence of how file format identifications were obtained |
| Metadata extraction | Extract technical and descriptive metadata from files where available|
| File attributes | Report basic characteristics of submitted files |

These results provide technical indicators that support data quality
assessment and decisions on digital preservation activities. They do not
constitute a comprehensive assessment of data quality,
authenticity, completeness or suitability for preservation.

## File format identification

DQA incorporates file format identification capabilities from
the [Arkivum File Format Identification Service (FFIS)](https://eosc-eden.github.io/arkivum-ffis/).

Identification results include PRONOM, MIME, Library of Congress
and Wikidata identifiers, together with available tool versions,
signature information, match evidence and confidence scores.

Users requiring only file format identification can access
FFIS as a separate service through the Arkivum EDEN Wrapper.

## Accessing the service

DQA is available through the Arkivum EDEN Wrapper, which
provides a common interface for accessing Arkivum's digital
preservation and file analysis services for EOSC EDEN.

If you are an EOSC EDEN partner, to request access then please see: [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

## EDEN specification

The service supports some of the technical file-level aspects of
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
implementation of the EDEN Data Quality Assessment Service.  The repository does not contain source code for the implementation or for Arkivum's digital preservation solution.
