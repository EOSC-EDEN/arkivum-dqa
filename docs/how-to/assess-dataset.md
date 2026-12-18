# Assess a dataset or archive

1. Stage the source in the assigned Arkivum ingest location using the common Wrapper workflow.
2. Use the path relative to that location for `source.ingestPath`; do not add the datapool name.
3. Choose processing options appropriate to the source:

    | Source | `isArchive` | `unpack` |
    | --- | --- | --- |
    | Directory containing regular files | `false` | `false` |
    | Directory containing archives to unpack | `false` | `true` |
    | Source is a single archive to unpack | `true` | `true` |

    `isArchive` describes the source; `unpack` requests unpacking of supported archive content. These options are independent. Set `extractContent` to `true` if you also need supported technical metadata/content extraction. Archive support and ingest limits depend on the deployment.

4. Submit the request using the procedure in the [curl tutorial](../tutorials/first-request-curl.md), changing `INGEST_PATH` and the options accordingly.
5. Wait for completion and retrieve the report. The result contains one entry per discovered file, including files discovered by supported unpacking when requested.

For large datasets, download the results to disk instead of printing the entire JSON response in a terminal.
