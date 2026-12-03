# API tests

This child uses the parent skill, SKILL.md. Use this when the request is to test an API. Run every item through the parent’s Playwright Test run. This file says what full coverage includes.

## When the request is complete

Use the method, URL, path, headers, query, and body the user gives. Send that call with Playwright’s `request` fixture. Then run the status and body checks below on that response, and run the error, auth, repeat, and cleanup cases for every method the user included.

## When only a URL and an endpoint are given

Build the calls from `{base}{path}`.

1. Send `OPTIONS {path}`, `HEAD {path}`, and `GET {path}`.
2. Read `Allow`, the status, `Content-Type`, and the body.
3. Test the methods named in `Allow`. When `Allow` is absent, a `405` limits the methods.
4. From a `200` JSON list, take an id and call `GET {path}/{id}`.
5. From a `200` JSON object, or from the fields named in a `400` or `422` body, build the write body.
6. Send `POST {path}` when `POST` is allowed and expect `201`.
7. Send `PUT {path}/{id}` with the full object when `PUT` is allowed and expect `200`. Send it a second time and assert the same status.
8. Send `PATCH {path}/{id}` with one field when `PATCH` is allowed and expect `200`.
9. Send `DELETE {path}/{id}` for an id created by `POST` when `DELETE` is allowed. Expect `200` when a body is returned and `204` when the body is empty. Send it a second time and assert the same status.
10. A `401` is the no-credential case. A `404` on a path with an id is the missing-resource case. Call the collection path next and replace that id with one from the list.

Then run the status and body checks below on every call that was sent.

## Methods

- GET retrieves a resource. It is safe to repeat.
- POST creates a resource.
- PUT replaces the whole resource. Repeating it yields the same result.
- PATCH updates part of the resource. Repeating it yields the same result.
- DELETE removes the resource. Repeating it yields the same result.
- HEAD matches GET and returns no body.
- OPTIONS returns the methods the endpoint allows.

## Status codes

Assert the exact code on `response.status()`.

- 200 for a successful GET, PUT, PATCH, or DELETE that returns a body.
- 201 for a successful POST.
- 204 for a successful DELETE that returns no body.
- 400 for an invalid body or parameters.
- 401 for a missing or invalid credential.
- 403 for a valid credential that lacks permission.
- 404 for a resource that does not exist.
- 409 for a conflict, such as a duplicate value.
- 422 for a validation error.
- 500 for an internal failure.
- 503 for a service that is down or overloaded.

A 204 response has an empty body. HEAD has an empty body and the same status as GET. Every other code asserts the body that belongs to that code.

## Response body

Parse a JSON body and check its shape. Name each test with the method, path, and expected status.

- Each required field is present and has its JSON type: string, number, integer, boolean, object, or array.
- A date matches its format. A number stays within its minimum and maximum. An enum value is one of the allowed values. A nullable field is either its type or null.
- Check a nested field by its path, `{parent}.{child}`. Check each item in an array against the item shape.
- When an example value is given, assert that exact value.
- An error body for 400, 401, 403, 404, 409, or 422 includes its error fields. The success record’s fields are absent.
- Assert `Content-Type`. Include `Cache-Control` when the response sends it.

## Cases for every endpoint

- Create, read, update, and delete where that method was given or discovered.
- A protected endpoint with no credential, a bad credential, and a credential without permission.
- An empty list, a large body, and values that contain special characters.
- Pagination and filtering for each query parameter that was given or returned.
- Create the records inside the test and remove them before the test ends.
- Use ids returned by the test. Keep each test able to run alone.
- Record the response time for the call.

## Security testing

Run this section only when the user explicitly asks for security testing. A request to test, check, or verify an API does not run this section. The status and body checks above still run.

Record each item as pass, fail, or not checked. A case the user did not name, and a call the user did not supply, stays not checked.

### Authentication

- API key. Send the endpoint with no key, an empty key, and a wrong key. Each returns 401, and the success record is absent.
- JWT. Send a missing token, a malformed token, and an expired token when the user supplies that token. Each returns 401, and the success record is absent.
- OAuth2. Send the endpoint with no bearer token and expect 401. Send the refresh request only when the user supplies it, and assert that response’s status and body.
- Authorization. Send a valid credential that lacks permission and expect 403.

### Input validation

- Send a missing parameter and an invalid parameter. Expect 400 or 422, and the error body names that parameter.
- SQL injection, NoSQL injection, command injection, and XXE run only when the user supplies that input. Assert a 4xx status, the sanitized error body, and that the success record is absent.

### Rate limiting

- Assert the rate-limit headers when the response sends them.
- Brute-force protection, resource exhaustion, and bypass checks run only when the user names that case and supplies the calls. Record the limit the server reports and the result of those calls.

### Checklist

- Authentication working
- Authorization enforced
- Input validated
- Rate limiting active
- Errors sanitized, with no internal detail in the body
- Logging enabled, checked only when the user shows the log
- CORS headers match the origin the user gives
- The URL uses HTTPS

### Quality gates

In the report, include these four lines:

- All endpoints tested
- Vulnerabilities documented
- Remediation provided for each failed item
- Report generated
