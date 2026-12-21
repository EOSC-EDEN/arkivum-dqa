# Scope and limitations

- The Arkivum DQA supports technical data quality indicators at the file-level. It does not itself establish scientific quality, authenticity, completeness, relevance or suitability for long-term preservation.
- Checksums provide a baseline for integrity verification.  The current DQA implementation does not accept user-supplied checksums and therefore does not verify integrity.
- File format candidates may disagree; neither an extension match nor a high confidence score guarantees correctness. The current report does not designate a primary identification or expose a comprehensive file-level conflict assessment.
- Provenance reflects available persisted fields, not a complete copy of every raw tool output. Unknown or failed identifications can be absent. For example, native Tika's version and some engine details may be unavailable.
- A missing virus scan result does not mean the file is safe. A result that indicates a file is virus-free is not a guarantee.
- The file format identification part of the DQA is limited to 100 MiB per file. Larger files may lack FFIS results even when other DQA checks are available.
- Metadata extraction and archive unpacking (e.g. extracting the content of zip and tar files) depend on the specific file formats being supported by the Arkivum system.
- The service is accessed through a Arkivum hosted cloud SaaS deployment. A standalone local DQA distribution is not provided by Arkivum.


