# HMS manual testing plan

Status: proposed; execution not started.

## Scope
Validate login, patient registration, appointments and role permissions where supported by the authorized demo application. Confirm requirements and available modules before execution. Billing and reports are optional pending scope confirmation.

## Approach
Risk-based functional, negative, boundary and regression testing. Use synthetic patient data only. Record environment, build, tester, date, expected and actual results for every execution.

## Entry criteria
Authorized test environment, confirmed requirements, test accounts and resettable synthetic data.

## Exit criteria
Critical workflows executed; blocking defects resolved or explicitly accepted; remaining risks and unexecuted cases documented.

## Exclusions
Production systems, real patient records, load testing and unauthorized security testing.

## Evidence
Preserve the original workbook. Link sanitized evidence to case IDs. Never mark unexecuted tests as passed.
