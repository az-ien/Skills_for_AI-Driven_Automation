# Skills for AI-Driven Automation

A collection of reusable AI-agent skills for automated browser testing and file distribution.

This repository contains Markdown instruction sets designed for AI coding environments such as Cursor. These skills guide an AI agent through setting up Playwright tests, checking websites and APIs, producing reports, packaging files, and sharing downloadable archives.

## Repository contents

```text
Cursor-Skills/
├── downloadable-zips/
│   └── SKILL.md
└── playwright-tests/
    ├── SKILL.md
    ├── api.md
    └── content-heavy.md
```

### Downloadable ZIP files

`Cursor-Skills/downloadable-zips/SKILL.md` defines a workflow for:

- Creating ZIP archives from workspace files
- Validating archive contents
- Serving files through a local HTTP server
- Publishing an HTTPS download link
- Returning a direct download link to the user

### Playwright testing

`Cursor-Skills/playwright-tests/SKILL.md` is the parent skill for automated testing. It instructs an AI agent to:

- Use Playwright Test with TypeScript
- Create test setup when it is missing
- Install Playwright and Chromium
- Check live websites or API endpoints
- Record complete pass, fail, and not-checked results
- Generate a Playwright HTML report
- Perform a separate reverification after the full-coverage pass

The folder’s additional Markdown files provide child workflows:

- `api.md` — Coverage for API contracts, endpoints, authentication, responses, errors, pagination, filtering, and sorting
- `content-heavy.md` — Coverage for text-heavy pages, including copy, typography, layout, tables, images, captions, exports, navigation, and interaction behavior

## Typical testing workflow

The testing skill expects Playwright Test to be set up with TypeScript and Chromium:

```bash
npm install
npx playwright install chromium
npx playwright test
```

A generated HTML report can be found at:

```text
playwright-report/index.html
```

## Notes

This repository provides AI-agent instructions rather than a ready-to-run application or a pre-built test suite. The skills can be adapted for projects that require Playwright-based browser or API verification and downloadable test artifacts.
