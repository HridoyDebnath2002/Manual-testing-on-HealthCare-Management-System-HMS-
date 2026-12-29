# Functional test design

Proposed cases for a fictional HMS. Confirm each requirement against the actual application before execution. All cases are Not run. Optional modules may be out of scope. These supplement, not replace, the original workbook.

## Authentication

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| AUTH-001 | Empty username | Leave username empty and submit | Required field validation | Not run |
| AUTH-002 | Empty password | Leave password empty and submit | Required field validation | Not run |
| AUTH-003 | Invalid credentials | Submit incorrect demo credentials | No authenticated session | Not run |
| AUTH-004 | Valid credentials | Submit valid demo credentials | Dashboard opens | Not run |
| AUTH-005 | Logout | Log out and revisit protected page | Authentication required | Not run |

## Patient records

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| PAT-001 | Required name | Omit required name and save | Record not saved | Not run |
| PAT-002 | Valid registration | Save synthetic patient with valid required fields | One record created | Not run |
| PAT-003 | Invalid date | Enter impossible birth date | Invalid date rejected | Not run |
| PAT-004 | Future birth date | Enter future birth date | Rejected if birth date policy prohibits it | Not run |
| PAT-005 | Edit patient | Change permitted field and reload | Updated value persists | Not run |
| PAT-006 | Cancel edit | Change field then cancel | Original value remains | Not run |
| PAT-007 | Search patient | Search using known synthetic identifier | Matching record returned | Not run |

## Appointments

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| APT-001 | Available slot | Book available slot | Appointment recorded | Not run |
| APT-002 | Missing patient | Submit without patient | Required validation | Not run |
| APT-003 | Missing doctor | Submit without doctor | Required validation | Not run |
| APT-004 | Conflicting slot | Attempt booking occupied slot | Confirmed scheduling policy enforced | Not run |
| APT-005 | Reschedule | Change appointment to available slot | New slot persisted | Not run |
| APT-006 | Cancel appointment | Cancel synthetic booking | Status and availability follow policy | Not run |

## Permissions

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| ROLE-001 | Restricted page | Open restricted page as limited user | Access denied | Not run |
| ROLE-002 | Permitted page | Open permitted page as limited user | Access granted | Not run |
| ROLE-003 | Restricted edit | Attempt edit without permission | No unauthorized change | Not run |
| ROLE-004 | Session expiry | Revisit protected page after configured expiry | Reauthentication required | Not run |

## Billing (optional)

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| BILL-001 | Invoice calculation | Create invoice with known quantities and prices | Total matches configured rules | Not run |
| BILL-002 | Partial payment | Record permitted partial payment | Balance matches invoice less payment | Not run |
| BILL-003 | Invalid amount | Enter negative payment | Rejected according to policy | Not run |
| BILL-004 | Duplicate submission | Repeat payment submission | No unintended duplicate payment | Not run |

## Reports (optional)

| ID | Scenario | Steps | Expected result (proposed) | Status |
|---|---|---|---|---|
| REP-001 | Date range | Filter report to known date range | Only matching records included | Not run |
| REP-002 | Empty result | Filter to range with no records | Empty state displayed | Not run |
| REP-003 | Invalid range | Set start date after end date | Validation prevents invalid query | Not run |

