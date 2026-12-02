# API tests

This child uses the parent skill, SKILL.md. Use this when the request is to test an API. Run every item through the parent’s Playwright Test run. This file says what full coverage includes.

Cover every one of these:

- Every endpoint in the contract: method and path
- Status code for the success case
- Request parameters, headers, and body against the contract
- Response body against the contract, including required fields
- Error responses for invalid input
- Auth failures when the contract requires auth
- Empty results and missing records when the contract defines them
- Pagination, filtering, and sorting when the contract defines them
