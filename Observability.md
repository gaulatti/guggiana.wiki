# Observability

Guggiana publishes custom workflow telemetry as AWS Embedded Metric Format
(EMF) JSON from each application Lambda. AWS Lambda sends those events through
the function's private CloudWatch Logs stream; Guggiana intentionally exposes no
public scrape endpoint.

## Custom metric contract

All custom metrics use the `Gaulatti/Guggiana` namespace.

| Metric | Purpose |
|---|---|
| `guggiana_build_identity` | Identifies the deployed package version. |
| `guggiana_lambda_invocations_total` | Counts completed handler invocations by controlled result. |
| `guggiana_lambda_duration_seconds` | Measures end-to-end handler duration. |
| `guggiana_workflow_stage_events_total` | Counts bounded workflow-stage activity. |
| `guggiana_dependency_requests_total` | Counts bounded AWS or HTTP dependency operations and results. |
| `guggiana_dependency_duration_seconds` | Measures those dependency operations. |
| `guggiana_retries_total` | Counts controlled polling retries and failed workflow-task retry signals. |
| `guggiana_workflow_batch_size` | Records bounded work batch sizes. |
| `guggiana_workflow_backlog` | Records outstanding workflow work where it is known. |
| `guggiana_workflow_outcomes_total` | Counts workflow outcomes independently of whether a handler throws. |

The only permitted dimensions are controlled `service`, `stage`, `version`,
`result`, `dependency`, and `operation` values. Never add content text, document
or task IDs, S3 keys, URLs, languages, arbitrary error strings, or other private
or high-cardinality data to metrics or EMF fields.

AWS/Lambda metrics remain authoritative for platform runtime, errors, throttles,
and concurrency. The custom handler metrics describe Guggiana workflow behavior.

## Export path

The central `gaulatti/prometheus` deployment must collect the
`Gaulatti/Guggiana` namespace from CloudWatch using read-only IAM permissions and
export it to Prometheus. Dashboards and alert rules are owned by that central
deployment. This repository only produces the bounded serverless telemetry.

## Verification

`npm run test:coverage` parses real emitted EMF output for both successful and
failed collectors. It verifies the namespace, numeric metric values, bounded
dimension references, complete metric-family coverage, and the absence of
private identifiers and thrown error contents. CDK tests also verify that all
seven application Lambdas receive the package build version.
