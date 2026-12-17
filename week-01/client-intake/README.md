# Client Intake System

**Status:** In progress

## Problem
Client requests can arrive incomplete or get lost when they are handled manually. A freelancer needs every valid request saved in one place, with an immediate notification, and invalid requests rejected clearly.

## Solution
An n8n workflow receives a client request from a form, cleans and validates the data, saves valid requests to Google Sheets, and sends a Gmail notification.

## How it works

```text
Form Trigger -> Edit Fields (clean data) -> IF (validate)
                                            |-> valid: Google Sheets + Gmail notification
                                            |-> invalid: clear error path, nothing saved
```

1. **Form Trigger** collects the client request.
2. **Edit Fields** trims and normalizes the submitted values.
3. **IF** checks required fields and basic validity.
4. Valid requests are appended to **Google Sheets** and announced by **Gmail**.
5. Invalid requests stop in an understandable error path.

## Demo
- Screenshots: coming soon
- Video: coming soon

## Test cases
| Case | Input | Expected result |
| --- | --- | --- |
| Valid request | Complete name, email, service, and message | Saved to Google Sheets and Gmail notification sent |
| Missing required field | Empty email or message | Rejected, nothing saved, no notification |
| Messy input | Extra spaces and inconsistent capitalization | Cleaned before validation and saving |

## What I learned
- To be filled in after the first working version.

## Errors hit
| Error | Cause | Fix |
| --- | --- | --- |
| To be documented |  |  |

## Next improvement
- Add duplicate-request detection.
- Add an automatic confirmation email to the client.
- Add error alerts for failed executions.
