# Configuration

## Client settings

The service is hosted as part of the Arkivum platform. Users do not need to configure individual identification or scanning engines.

The tutorial uses these shell variables (not service deployment settings):

| Name | Purpose |
| --- | --- |
| `API_BASE_URL` | Assigned Wrapper API base URL |
| `ACCESS_TOKEN` | Authorised bearer token |
| `INGEST_PATH` | Path relative to the configured ingest location |
| `OPERATION_ID` | Identifier returned by request submission |

For access, see the [shared Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

## Per-request settings

| Setting | Normal default | Purpose |
| --- | --- | --- |
| `unpack` | false | Request unpacking of supported archive content |
| `extractContent` | false | Request extraction of supported content/technical metadata |
| `isArchive` | false | Indicate that the submitted source is a single archive |
| `output.format` | JSON | Select JSON or CSV report |

## Deployment

The Arkivum DQA is deployed and managed by Arkivum as part of the Arkivum cloud hosted SaaS solution.  

The FFIS components of the DQA has a per-file upload limit of 104,857,600 bytes (100 MiB). This is an identification limit, not necessarily the DQA upload or dataset limit. Availability and limits may vary by deployment; please contact Arkivum for applicable limits.
