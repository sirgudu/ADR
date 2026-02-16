# ADR

```mermaid
graph TD
    A[Source S3] -->|Audit| B(Lambda Validation)
    B --> C{Conforme ?}
    C -->|Oui| D[Snowflake Stage]
    C -->|Non| E[Quarantaine S3]
```
