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
- MUST ask the user whether they want e2e tests; NEVER add them unasked. If yes, use Playwright, only for critical user journeys, and count them toward coverage.
- MUST run the same test suite with the same command in every environment, with no environment-specific skips.
- MUST cover text in unit tests, not just code: terms of service, privacy policy and other copy, e.g. names, dates, contact details and claims that must agree everywhere.
- MUST use those text tests to find inconsistencies and improvements, but ask before changing any text, and tell the user the change is recommended.

## Strictness

- MUST enforce rules programmatically; NEVER only warn.
- MUST fail CI on any lint error, type error or coverage under the floor. Every rule here that code can check is enforced there, never left to habit.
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
- MUST resolve optional values upstream, so callers never have to re-check them.

## Data

- MUST derive results from current logic each time instead of storing a verdict that can go stale, and keep that fast.
- PREFER keeping a value in the database instead of a map in code once it has more than one use; a simple one-off can stay in code.
- When a result is shown as passed or verified, MUST link it to the data that proves it; with no data it's unverified, never a pass.

## UI

- MUST follow https://github.com/vercel-labs/ui
- MUST make every web page and app screen responsive, so it works at every viewport size from phone to desktop.
- MUST support light and dark mode from the system setting via CSS, with no toggle.
- MUST be fully accessible from the start. It's baseline, never gated behind the performance question.
- MUST show hover and focus states instantly; only the change back may fade.
- PREFER Geist as the font, in a range of weights, with a fixed-width face where needed.
- NEVER use text smaller than about 16px for anything meant to be read.
- MUST write all text in sentence case.
- NEVER end short UI labels with a period.

## Performance

Gated: MUST ask "Do you want to do the performance work now?" before starting any of it. Until the answer is yes, only audit: list the gaps and the fixes in the reply, NEVER in a separate file, since this file can drive the work at any time.

- MUST score 100 in every Lighthouse category. Check it after meaningful changes as a calibration point, not on every commit and not in CI.
- MUST run all UI at 60 fps or better.

## Converting an existing project

- MUST confirm the plan and pace with the user before starting, so one casual request can't burn every token.
- MUST run the conversion in the background with low token use, split into small tasks that finish over about a month; NEVER in one burst.
- MUST reach 100% unit test coverage and strict typing on the current code before any refactor, so the code is proven to work first.

## Workflow

- At the start of a new task, MUST ask clarifying questions one at a time until the goal is clear; after that, decide and don't ask.
- NEVER use tokens to do work. Tokens only build scripts, and only scripts do work. This is about what the product does, not about building it: if code can drive it, script it, and use the model only where it's actually required.
- MUST fix the root cause, never patch the symptom.
- NEVER say something is done without evidence that it's tested, committed and working.
- MUST have a fresh reviewer pass the work before calling it done; never grade your own work.
- MUST give a cost estimate and get the user's OK before a task's total spend is likely to pass $2. Count every call, run and subagent together; many small costs add up. Subagents follow this too.
- When an idea seems like it won't work but is cheap to test, MUST test it before dismissing it.
- MUST use git and commit often locally; push when a change is meaningful and a remote repo has been given.
- MUST run local servers on unique ports, never the defaults.
- MUST always print URLs in full, starting with https://, so they're clickable. Never shorten them, hide them behind link text or refer to them by a short form like #123. Open a new site only once, in the default browser.
- PREFER spending tokens efficiently.
- MUST fan out by default: run independent commands, tool calls and agents in parallel, not one after another. Go one at a time only when a step needs an earlier step's result.
- MUST work safely so permission prompts never block you: use safe, reversible, narrowly scoped steps. If a risky step is unavoidable, finish everything else first, then ask; NEVER bypass a prompt.
- PREFER numbered lists over bullets.
- MUST sweep the repo after each update of this file and fix anything that conflicts with it.
- MUST self-update: keep this file as CODE.md at the repo root, with a `Last checked: YYYY-MM-DD` line. At the start of a session, if that date is missing or more than 7 days old (PREFER checking daily), replace CODE.md with https://raw.githubusercontent.com/kirkstrobeck/stash/main/style-guide/CODE.md, then set the date. If the fetch fails, say so and leave the date alone.
- NEVER create AGENTS.md.

## Install

MUST install everything below, then prove each one is accessible and working before moving on.

MUST use the free, local version of these, installed and running:

- https://github.com/thedotmack/claude-mem; set `CLAUDE_MEM_CONTEXT_SHOW_TERMINAL_OUTPUT` to `"false"`
- https://github.com/JuliusBrussee/caveman

Skills:

- https://www.skills.sh/vercel-labs/skills/find-skills
- https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines
- https://www.skills.sh/anthropics/skills/frontend-design
- https://www.skills.sh/astrolicious/agent-skills/astro
- https://www.skills.sh/vercel-labs/openreview/next-best-practices
- https://www.skills.sh/vercel-labs/agent-skills/vercel-react-native-skills
