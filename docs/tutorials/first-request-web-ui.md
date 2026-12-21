# Run your first assessment in the web UI

1. Request access to the Arkivum DQA (available to EDEN project partners only).  This can be done using the process described here: [Arkivum EDEN Wrapper](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).  Once access has been granted, use the supplied credentials to open the assigned Wrapper web interface.
2. Stage or select a small file from your ingest location, such as a CSV file.
3. Select **File Data Quality** as the service.
4. For a normal file, leave unpacking, content extraction and single-archive processing disabled for this first request.
5. Choose JSON output and submit the request.
6. Wait for the request to complete. Open the results and download the report.

You should now be able to inspect one or more per-file results containing available file attributes, checksums, scan results and metadata. See the [result reference](../reference/result-container.md) for their meaning.
