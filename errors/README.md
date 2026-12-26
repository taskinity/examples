# Error Catalog — taskinity/examples

Consumer error catalog required by `wellmanifest/logs` for `taskinity/examples`.

## Operational Error Surface

`taskinity/examples` contains standalone Taskinity workflow example scripts and sample Docker setups. It does not emit custom structured error codes; runtime failures surface as standard Python exceptions, HTTP client errors, and non-zero exit statuses.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `taskinity/examples` introduces a custom structured error code `{CODE}`, register it in the table above with a corresponding `errors/{CODE}.md` runbook.
