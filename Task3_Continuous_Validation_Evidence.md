# Task 3: Continuous Validation Evidence

## Digital Oral History Archive

| Evidence Required | Information to Be Recorded |
|---|---|
| Validation Test Results | Total number of tests executed, passed, failed and skipped. |
| Quality Check Outcomes | Each quality criterion and whether it was satisfied or not satisfied. |
| Failed Validation Conditions | Failed test name, error details, expected result and actual result. |
| Software Version | Git commit hash identifying the exact software version tested. |
| Pipeline Execution Status | Whether the CI pipeline completed successfully or failed. |
| Validation Report | Overall validation summary, test results, quality checks and execution details. |

## Evidence Preservation

Validation evidence should be generated automatically during every GitHub Actions pipeline execution. Test reports and execution logs should be preserved as pipeline artifacts for review and future reference.
