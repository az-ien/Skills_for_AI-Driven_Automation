---
name: playwright-tests
description: "Create and run tests in Playwright with TypeScript. Use whenever the user asks to test, check, recheck, or verify a live site or an API. Every test is a TypeScript Playwright Test. Create the Playwright TypeScript setup when the project does not have one, then run the tests. Full coverage comes before any reverify. After every run, pack playwright-report/index.html so a saved copy still shows the tests and its attachment links download, then show that file. Do this without waiting for the user to ask for TypeScript, the setup, or the HTML report. Read every child markdown file in this folder whose opening matches the request. A child inherits this skill."
---

# Tests

On every test request, create the TypeScript Playwright setup when it is missing, write the tests, run them, and show the HTML report. Do this without waiting for the user to ask for TypeScript, the setup, or the report.

Run every test with Playwright Test in TypeScript. Write each test as a `.ts` file. A live-site result counts only after Playwright has displayed the page. An API result counts only after Playwright has called the endpoint.

## How to create the tests

1. Read the source for the request. A live site uses the live pages and its source of truth: the reference design, the specification, or the source document. An API test uses the endpoints and their contract.
2. List every item in scope before running anything. Record each item as pass, fail, or not checked, with the exact page or endpoint.
3. Read the child skills in this folder, as described under Child skills. Include every item each matching child names.
4. Run the whole list with Playwright. A later reverify does not replace this pass.

## Child skills

Every other markdown file in this folder is a child skill. A child says when it applies and what full coverage includes.

Every time this skill runs:

1. Read the child files in this folder.
2. Use each child whose opening matches the request.
3. Cover every item that child names.
4. Create and run those checks with Playwright in TypeScript. The child inherits how to create the tests, how to run them in Playwright with TypeScript, full coverage before any reverify, and what the reply must say.

A child inherits by living in this folder and starting with: "This child uses the parent skill, SKILL.md."

## Playwright setup, before the run

1. Before writing the checks, look for `package.json`, `playwright.config.ts`, and `@playwright/test`.
2. When any of those is missing, create the TypeScript Playwright setup first. Add a `package.json` with `@playwright/test` and a test script that runs `playwright test` and then `node scripts/embed-report.mjs`, even when tests fail. Keep Playwright's exit code when the pack step succeeds. Add `playwright.config.ts` with the built-in HTML reporter, `outputFolder` set to `playwright-report`, `retries` set to `2`, Chromium, headless, and `--no-sandbox`. Add the TypeScript config the tests need. Add `scripts/embed-report.mjs` as described under The report file.
3. Install the dependencies and Chromium with `npm install` and `npx playwright install chromium`.
4. When the setup is already there, keep it. Make sure the HTML reporter still writes `playwright-report` and `retries` is `2`. When `scripts/embed-report.mjs` or the pack step in the test script is missing, add it.
5. Write every check as a `.ts` file, then run the tests and pack the report, as described under The report file.

## How to run a test

1. Write every check in TypeScript and run it with Playwright Test (`npx playwright test`) and the built-in HTML reporter. Set `reporter` to `html` and `outputFolder` to `playwright-report`. Use Chromium, headless, with `--no-sandbox`. Then pack the report, as described under The report file, before showing it.
2. For a live site, open the page, click through to the screen under test, and wait until that content is visible. Measure what the browser rendered: element size, position, computed style, and visible text. A gap, width, color, or tooltip counts only after Playwright has displayed the page. For an export or download, click that button in Playwright, then read the file that click returns. Hover a photo or control and read the tooltip that appears. Compare the page and the exported file for the same item. Take screenshots from the same test.
3. For an API, call each endpoint from the Playwright test with Playwright’s `request` fixture, using the method, path, and parameters from the contract. Check the status code and the response body against the contract.

## The report file

Playwright writes its own report at `playwright-report/index.html`. Do not write a second HTML results page.

After every run, including a run where tests fail, pack that file before showing it. Run `node scripts/embed-report.mjs`. When that script is missing, add it. Point the `npm test` script at `playwright test` followed by that command, and keep Playwright's exit code when the pack step succeeds.

The pack step rewrites `playwright-report/index.html` and does three things:

1. Remove the statement that deletes the element `playwrightReportBase64`. The open page reads the results from that element and then deletes it, so a browser save of the open page would open with no tests.
2. Read every file in `playwright-report/data` and store those bytes inside `index.html`.
3. Point each screenshot and attachment link at those stored bytes. A click builds the file in the browser and downloads it. This works when `index.html` is opened directly, and a saved copy of that page still shows the tests and downloads the files without the `data` folder.

## Flaky tests and healing

Set `retries` to `2` in `playwright.config.ts`. Playwright marks a test flaky in `playwright-report/index.html` when one attempt fails and a later attempt passes. Do not write a second report.

A test is flaky only when the attempts disagree and the page or API did not change.

- The page, image, or export file is still loading on the first attempt.
- A tooltip, menu, or section appears only after the click or hover finishes.
- A locator matches a hidden or off-screen copy, then matches the visible one on the retry.
- An API call returns a timeout or a connection error once, then the contract response.

A result that is wrong on every attempt is a product bug. Leave that test failed.

Heal a flaky test by changing how it finds and waits. Keep the same requirement.

- Wait until the page, image, tooltip, or export control is visible before reading it.
- Find a heading, button, link, or image with `getByRole` and the visible name. Find a caption with `getByText` for the full caption. Replace a CSS class or an XPath when the role and name already identify the element.
- Start the locator at the open tab or section, then find the element inside it.
- When Playwright finds two elements, narrow the locator with the section name or `filter({ visible: true })` until one element remains. Use `nth()` only when the check is about a specific position.
- Hover the image inside the tooltip wrapper. Click the button that returns the export file.
- After a click, a tab change, or a hover, query the locator again.
- For an API timeout or connection error, call the endpoint again with Playwright’s `request` fixture and check the same status code and body.

In the reply, name each flaky test, the old locator, the new locator, and whether it was healed or left failed as a product bug.

## Reverify, after coverage

Run a reverify only after the full-coverage pass exists. Sample items already re-verified as fixed, a few from each group, and leave known open bugs out of that sample. Put that sample in its own `describe` or project so Playwright lists it separately in the same `playwright-report/index.html`.

When asked to say the plan first, list the pages or endpoints and the checks, and stop.

## What the reply must say

Show this on every test request.

- That Playwright ran the TypeScript checks
- The full-coverage result
- Open `playwright-report/index.html` in the chat and attach that file so the user can open the report from the message. The results and the attachment files are inside that file. Do not stop at naming the path.
- Each flaky test, the old locator, the new locator, and whether it was healed or left failed as a product bug
- If a reverify was requested, the sample and its result, kept separate from the full-coverage result in that same report
