# Result format and statuses

## JSON container

DQA returns an object with `operationId` and, when present, a `results` array of per-file reports. Optional empty or unavailable fields may be omitted.

| Property | Type | Meaning |
| --- | --- | --- |
| `fileName` | string | Reported file name/path, which may include dataset or staging prefixes |
| `fileAttributes.size` | integer | File size in bytes |
| `checksums.sha256` | string | SHA-256 digest |
| `checksums.sha512` | string | SHA-512 digest |
| `checksums.md5` | string | MD5 digest |
| `checksums.adler32` | string | Adler-32 checksum |
| `virusScan.status` | string | Reported scan event status |
| `virusScan.reason` | string | Reported explanatory text |
| `virusScan.timestamp` | string | Scan event timestamp, as recorded by Arkivum |
| `metadata.fileFormat` | object | File format candidates and available provenance |
| `metadata.technical` | array | Additional technical metadata, when available |
| `metadata.dublinCore` | array | Dublin Core metadata, when available |
| `metadata.eSignatures` | array | Electronic-signature metadata, when available |

The following is an abridged illustrative report. The UUID, checksums and timestamps are example values; the identification evidence shows only a subset of a typical full response.

```json
{
  "operationId": "00000000-0000-4000-8000-000000000001",
  "results": [
    {
      "fileName": "example.csv",
      "fileAttributes": {"size": 672},
      "checksums": {
        "sha256": "d9650463f95e36f98319c74cabf0a4a3dc49ca031eb99e1f34251b36dac885a3",
        "sha512": "a15968cba4e84774fc820da64f013b05af436c1b9f9479799769e45f998fa4885177920a64f6e14b584380fc14f1f3c323613a0484e7076e019f8de2a68711df",
        "md5": "0b4cee1ce9cdf13c4c53af459219b90c",
        "adler32": "f64db339"
      },
      "virusScan": {
        "status": "CLEAR",
        "reason": "Virus check passed",
        "timestamp": "2026-12-15 15:16:47.120"
      },
      "metadata": {
        "fileFormat": {
          "identifiers": [
            {
              "value": "x-fmt/18",
              "scheme": "PRONOM",
              "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/18"
            },
            {"value": "text/csv", "scheme": "MIME"}
          ],
          "provenance": {
            "tools": [
              {
                "name": "siegfried",
                "version": "1.11.4",
                "identifiers": [
                  {
                    "value": "x-fmt/18",
                    "scheme": "PRONOM",
                    "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/18"
                  },
                  {"value": "text/csv", "scheme": "MIME"}
                ],
                "matches": [
                  {
                    "identifiers": [
                      {
                        "value": "x-fmt/18",
                        "scheme": "PRONOM",
                        "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/18"
                      },
                      {"value": "text/csv", "scheme": "MIME"}
                    ],
                    "signatureLibrary": "pronom",
                    "sourceIdentifier": "x-fmt/18",
                    "sourceScheme": "PRONOM",
                    "basis": "extension match csv",
                    "formatName": "Comma Separated Values",
                    "warning": "match on extension only"
                  }
                ]
              }
            ]
          }
        }
      }
    }
  ]
}
```

## File format identification and provenance

`metadata.fileFormat.identifiers` is a deduplicated list of candidate scheme/value pairs. An identifier contains `value`, `scheme` and, where available, `uri`. Candidates can include PRONOM, MIME, IANA, Library of Congress (LOC) and Wikidata identifiers.

`metadata.fileFormat.provenance.tools` groups the persisted evidence by identification tool. Each tool includes `name`, optional `version` and `source`, and the identifiers and matches available for that tool.

A match can include:

| Field | Meaning |
| --- | --- |
| `identifiers` | Identifier(s) supported by the observation |
| `identificationDate` | Date/time of identification |
| `signatureLibrary`, `signatureLibraryDetails` | Signature source and details/version |
| `signatureFile`, `signatureCreated` | Signature file and creation timestamp |
| `sourceIdentifier`, `sourceScheme` | Identifier and scheme reported by the source |
| `basis` | Identification method or match evidence |
| `formatName`, `formatVersion` | Format description/version when supplied |
| `warning` | Source warning |
| `score`, `modelName` | Magika confidence score and model when available |

Link a top-level candidate to supporting matches by comparing the identifier's scheme and value. The same candidate may have evidence from multiple tools. Ordering does not establish preference.

The tested tool set consists of Siegfried Deluxe, Magika, Libmagic and native Arkivum Apache Tika. Siegfried's Tika signature library is distinct from native Tika; the latter can provide delimiter-specific MIME parameters. Not every tool reports an identification for every file. Missing provenance fields are not fabricated.

## Request statuses

| Status | Meaning |
| --- | --- |
| SUBMITTED | Request recorded |
| DISPATCHING_TO_ARKSYS | Dispatch in progress |
| WAITING_ON_ARKIVUM | Waiting for Arkivum processing |
| COLLECTING_RESULTS | Collecting operation outputs |
| CLEANING_UP | Cleanup in progress |
| COMPLETED | Processing completed |
| FAILED | Request failed |
| CANCELLATION_REQUESTED | Cancellation requested |
| CANCELLED | Request cancelled |

Use `resultAvailable` to determine whether the report can be retrieved. A completed operation does not imply every check succeeded, that every field is available, or that the data meets a preservation policy.

## Virus scan results

The status is derived from the recorded scan event, with the internal `VIRUS_CHECK_` prefix removed. For example, `CLEAR` means that the scan recorded a clear result. A skipped scan is omitted from the report; missing scan information is not a clear verdict. Other scan event statuses may be returned; consult the reason and operator documentation rather than assuming an unfamiliar value is successful.
