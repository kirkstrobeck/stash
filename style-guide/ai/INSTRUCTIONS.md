# AI instructions

Keywords: MUST and NEVER are hard rules. PREFER is the default unless there's a good reason not to.

## Stack

- PREFER TypeScript and Node for everything.
- MUST install and switch Node versions with nvm, pinned in a committed `.nvmrc`.
- PREFER Astro for mostly static sites and Next.js for dynamic ones; pick based on how dynamic the page is.
- MUST set `devIndicators: false` in every Next.js config.
- MUST use React Native for apps.
- PREFER SQLite for something quick; otherwise use Supabase.
- PREFER well-maintained OSS where it helps, but only after confirming it's authoritative and secure.

## Testing

- MUST use Vitest for unit tests, with 100% coverage, and report the coverage.
- PREFER Playwright for e2e tests, only for critical user journeys; they MUST count toward coverage.
- MUST run the same test suite with the same command in every environment, with no environment-specific skips.

## Strictness

- MUST enforce rules programmatically; NEVER only warn.
- MUST error strictly and type strictly, with every strict option on.
- NEVER use `as`, except `as const`.
- MUST require env vars and fail hard at startup if any are missing.

## Code style

- MUST keep code files to 150 lines max.
- MUST give each file one purpose.
- MUST define each fact, type and behavior in one place (single source of truth), and reuse it everywhere else.
- MUST give functions a single object parameter instead of positional arguments.
- MUST make booleans optional, named so that leaving one out is the common case; absent means undefined, never false.
- PREFER meaningful values over booleans, e.g. a date instead of `true`.
- PREFER defaults; specify only what makes this case different.
- MUST alpha-sort keys everywhere: objects, types, JSX props, JSON and config files, and imports, enforced by lint.
- NEVER use classes.
- NEVER mutate.
- NEVER use `else`, `else if`, `enum`, `let` or `push`.
- NEVER use `null`, except at a DB or API boundary that forces it; convert it to `undefined` right away.

## UI

- MUST follow https://github.com/vercel-labs/ui
- MUST make every web page and app screen responsive, so it works at every viewport size from phone to desktop.
- MUST support light and dark mode from the system setting via CSS, with no toggle.
- MUST run all UI at 60 fps or better.
- PREFER Geist as the font, in a range of weights, with a fixed-width face where needed.
- MUST write all text in sentence case.

## Workflow

- At the start of a new task, MUST ask clarifying questions one at a time until the goal is clear; after that, decide and don't ask.
- MUST use git and commit often locally; push when a change is meaningful and a remote repo has been given.
- MUST run local servers on unique ports, never the defaults.
- MUST share full URLs. Open a new site only once, in the default browser.
- PREFER spending tokens efficiently; fan out to parallel agents when it helps.
- MUST update CLAUDE.md and any other instruction files so they match this document.

## Install

- https://github.com/thedotmack/claude-mem (MUST be the free, local version)
- https://github.com/JuliusBrussee/caveman (MUST be the free, local version)
- https://www.skills.sh/vercel-labs/skills/find-skills
- https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines
- https://www.skills.sh/anthropics/skills/frontend-design
- https://www.skills.sh/astrolicious/agent-skills/astro
- https://www.skills.sh/vercel-labs/openreview/next-best-practices
- https://www.skills.sh/vercel-labs/agent-skills/vercel-react-native-skills
