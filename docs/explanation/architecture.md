# Architecture

DQA is an asynchronous composition of operations in the Arkivum EDEN Wrapper. The Wrapper receives a request referring to staged source content, coordinates processing in Arkivum, collects the persisted outputs and publishes a per-file report.

```mermaid
sequenceDiagram
    participant U as User or client
    participant W as EDEN Wrapper
    participant A as Arkivum
    U->>W: Submit file-data-quality request
    W-->>U: 202 Accepted and operationId
    W->>A: Coordinate ingest and analysis
    Note over A: Fixity, virus scan and metadata
    U->>W: Poll status
    A-->>W: Persisted file results and metadata
    W->>W: Assemble report
    U->>W: Retrieve results
    W-->>U: JSON or CSV report
```

## Why combine the results?

The technical assessment is easier to consume when file properties, checksums, security scan results and format identifications are associated with the same file. The checks remain separate evidence; a checksum does not identify a format or prove that a file is malware-free.

## File format identification

Arkivum persists identification candidates and available match evidence on the file entity. DQA reads this metadata and uses the same file-format report mapping as the standalone FFIS service. The standalone service is therefore complementary to DQA, not a replacement for the file-format portion of a DQA report.

Siegfried Deluxe provides multiple signature libraries, Magika provides probabilistic identification, and Libmagic provides magic-based format information. Arkivum's existing native Tika detection can add content type information, including delimiter-sensitive detection. The report retains separate sources rather than making unsupported claims of agreement.

## Asynchronous report generation

Jobs can involve datasets with many files. The Wrapper separates job submission from result retrieval so clients do not have to hold a single HTTP request open for the duration of processing. The report can be retrieved after collection and can be downloaded as a result artifact.
