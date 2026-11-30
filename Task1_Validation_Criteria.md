# Task 1: Software Quality Validation Criteria

## Digital Oral History Archive

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Verify that an interview cannot be published without interviewee permission. | The system must prevent publication if permission is not granted. |
| Security | Verify that private interviews are not visible in public search results. | Private interviews must not appear in public search results. |
| Reliability | Verify that the system rejects incomplete interview information, such as missing title or interviewee name. | The system must reject incomplete records and display validation messages. |
| Performance | Verify that searching 10,000 interviews returns results within 2 seconds. | Search results must be returned within 2 seconds. |
| Maintainability | Verify that automated tests execute successfully after code changes without requiring manual modifications to test cases. | Automated tests must execute successfully and existing test cases should remain maintainable. |
| Usability | Verify that users receive clear error messages when required information is missing. | The system must display understandable messages indicating the missing information. |
