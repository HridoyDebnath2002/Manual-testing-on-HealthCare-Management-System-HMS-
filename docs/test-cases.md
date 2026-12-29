# Proposed supplementary test cases

These are design examples, not executed results. Expected behavior must be confirmed against requirements.

| ID | Scenario | Steps | Expected | Status |
|---|---|---|---|---|
| HMS-001 | Valid login | Enter valid demo credentials; submit | Authorized dashboard opens | Not run |
| HMS-002 | Invalid login | Enter incorrect password; submit | Access denied without exposing credentials | Not run |
| HMS-003 | Required patient field | Leave a required field blank; save | Validation prevents incomplete record | Not run |
| HMS-004 | Patient registration | Enter valid synthetic patient details; save | Record created once with correct details | Not run |
| HMS-005 | Appointment booking | Select available doctor and slot; confirm | Appointment saved with selected details | Not run |
| HMS-006 | Conflicting appointment | Attempt duplicate slot booking | Behavior follows confirmed scheduling policy | Not run |
| HMS-007 | Restricted role | Sign in as limited demo user; open restricted feature | Access denied according to role matrix | Not run |
| HMS-008 | Logout | Log out; revisit protected page | Authentication required | Not run |
