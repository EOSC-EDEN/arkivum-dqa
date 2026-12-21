# REST API

The Arkivum Data Quality Assessment (DQA) service is implemented by the Arkivum EDEN Wrapper and is available through a REST API. The base URL and credentials are provided when a user requests access to the DQA from Arkivum as described here: [Wrapper access process](../index.md#getting-access).  The REST API uses HTTPS and bearer authentication.

## Endpoints

| Method | Relative path | Purpose |
| --- | --- | --- |
| POST | `/wrapper-requests/upload` | Stage a source file using multipart upload; does not start analysis |
| POST | `/wrapper-requests` | Submit a service request |
| GET | `/wrapper-requests/{operationId}` | Retrieve request status |
| GET | `/wrapper-requests/{operationId}/results` | Retrieve the selected result representation |
| GET | `/wrapper-requests/{operationId}/results/download` | Download the result as an attachment |
| GET | `/wrapper-requests?page=0&size=25` | List requests belonging to the authenticated caller |

The upload endpoint requires the multipart field `file` and the `folder` parameter. It supports optional `overrideExisting` (default false) and `reason` parameters. Use the returned `ingestPath` as the request source. See the shared Wrapper documentation for the full staging and authentication contract.

## Submit a request

```json
{
  "service": "file-data-quality",
  "source": {
    "ingestPath": "example.csv"
  },
  "options": {
    "unpack": false,
    "extractContent": false,
    "isArchive": false
  },
  "output": {
    "format": "JSON"
  }
}
```

| Property | Type | Required | Meaning |
| --- | --- | --- | --- |
| `service` | string | Yes | `file-data-quality` |
| `source.ingestPath` | string | Yes | Relative path to staged content |
| `options.unpack` | boolean | No | Request unpacking of supported archives |
| `options.extractContent` | boolean | No | Request content/technical metadata extraction |
| `options.isArchive` | boolean | No | Source itself is one archive |
| `output.format` | string | No | `JSON` (default) or `CSV` |

The optional processing flags default to false in ordinary requests. Explicitly set them when the intended behaviour matters. See [Configuration](configuration.md).

Success returns HTTP 202 with an `operationId`, `service` and `status`, as well as a Location header pointing to the request status resource.

## Poll and retrieve results

The status response contains `operationId`, `operations`, `status`, `createdAt`, `updatedAt`, `finishedAt`, `resultAvailable`, `errorCode` and `errorMessage`. DQA coordinates the operations `fixity`, `virus-scan` and `metadata`.

Poll with a delay; retrieve results once `resultAvailable` is true. Results return HTTP 200 and use `application/json` or `text/csv` as selected at submission. See [Result format and statuses](result-container.md).

Access is limited to authorised Wrapper users and the owner of an operation within the relevant tenant.

## HTTP status codes

| Code | Meaning |
| --- | --- |
| 200 | Status, upload or report retrieved successfully |
| 202 | Request accepted for asynchronous processing |
| 400 | Invalid input or request |
| 401 | Missing or invalid authentication |
| 403 | Caller is not permitted to perform the action |
| 404 | Source or operation not found, or operation not accessible to the caller |
| 409 | Results not yet available or upload conflict |
| 500 | Unexpected Wrapper error |
| 502 | Downstream service communication failure |
