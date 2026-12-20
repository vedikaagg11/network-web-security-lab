# Authenticated User Identity Check

## Objective
Verify the response from the Juice Shop identity endpoint after login.

## Endpoint
/rest/user/whoami

## Method
GET

## Authentication
Valid test-account bearer token supplied.

## Observed result
- HTTP status: 200 OK
- User object returned.
- Response included user ID, email, last login IP and profile image fields.

## Assessment
The endpoint returned information associated with the authenticated test account.
No access to another user's information was demonstrated.
This is an expected authenticated response, not a confirmed vulnerability.
