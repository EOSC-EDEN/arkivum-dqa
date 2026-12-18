# Scope and limitations

- DQA covers technical file-level evidence. It does not itself establish scientific quality, authenticity, completeness, relevance or suitability for long-term preservation.
- Checksums provide a baseline for integrity verification; returning a checksum is not the same as comparing it against an independently supplied reference checksum.
- File format candidates may disagree; neither an extension match nor a high confidence score guarantees correctness. The current report does not designate a primary identification or expose a comprehensive file-level conflict assessment.
- Provenance reflects available persisted fields, not a complete copy of every raw tool output. Unknown or failed identifications can be absent. For example, native Tika's version and some engine details may be unavailable.
- A missing virus scan result does not mean the file is safe. A clear result is limited to the scan performed.
- The tested FFIS configuration limits its uploads to 100 MiB per file. Larger files may lack FFIS results even when other DQA checks are available.
- Optional metadata extraction and archive unpacking depend on supported formats and the configured ingest pipeline.
- The service is accessed through a hosted Arkivum deployment. A standalone local DQA distribution is not provided by this documentation repository.

Review individual findings and apply the relevant preservation or collection policy separately.
