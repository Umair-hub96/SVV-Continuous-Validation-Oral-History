# Task 2: Automated Validation Checks

## Digital Oral History Archive

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Automated API test attempts to publish an interview without permission. | Publication must be rejected. | Not Executed | Pending |
| Security | Automated test checks whether private interviews appear in public search results. | Private interviews must not appear in search results. | Not Executed | Pending |
| Reliability | Automated test submits an interview record without a title or interviewee name. | The system must reject incomplete data. | Not Executed | Pending |
| Performance | Automated performance test searches 10,000 interview records. | Search response must be within 2 seconds. | Not Executed | Pending |
| Maintainability | Automated regression test suite runs after code changes. | Tests must execute without errors and identify regressions. | Not Executed | Pending |
| Usability | Automated UI test submits an incomplete interview form. | A clear validation message must be displayed. | Not Executed | Pending |
