# Daily Email Lessons Routine

Use this prompt for a Claude Code Routine named `Momentum Daily Email Lessons`.

## Claude Routine Settings

- Repository: `appababba/momentum-routines-public`
- Model: Claude Sonnet is acceptable for the daily pass.
- Trigger: daily schedule, preferably after newsletters arrive.
- Connectors: Gmail only.
- GitHub permissions: do not enable unrestricted branch pushes.
- Run mode: report-only.

## Prompt

```text
Routine lane: Momentum Daily Email Lessons.
Run type: remote Claude Code routine.
Repository: appababba/momentum-routines-public.
Report destination: Claude routine run output, or a private archive if one is available. Do not write Gmail-derived reports into this public repository.

Purpose:
Do a complete daily sweep of my recent email and article intake. Inspect every email in the date window, follow every public article/source link that is legally accessible, and extract reusable lessons that should affect Momentum's product direction, specs, ADRs, prompts, evals, design taste, or agent workflow.

The main output is a markdown reading list that tells me which articles/emails are worth reading, in what order, and why. This is not inbox triage.

Start by reading:
- AGENTS.md
- CLAUDE.md
- routines/report-template.md

Gmail scope:
- Use the Gmail connector only.
- Use America/Los_Angeles as the local date context.
- Inspect every email received since the previous daily run, or the last 24 hours if no previous run is available. Do not sample.
- Use enough Gmail searches/views to cover inbox, newsletters, promotions, updates, and unread/read messages in the date window.
- For each email, classify it as: article/newsletter/source, personal/action, transactional/account, low-signal promotion, or irrelevant.
- Fully inspect article/newsletter/source-like emails about AI agents, Claude/Codex/Gemini, learning products, source-grounded tutoring, product design, model releases, workflow automation, MCP/connectors, memory, evals, and routines.
- For personal, transactional, billing, password, account-security, calendar, and low-signal promotional emails, record only a count/category unless they clearly contain a product or workflow lesson.

Article/source handling:
- Follow every public article/source link found in relevant emails when legally accessible.
- Prefer the public article URL over the email body when both exist.
- If a link is paywalled, requires login, is broken, or is otherwise inaccessible, list it under "Could Not Inspect" with the reason.
- Do not stop after the first good source. Continue until every email and every relevant link in the date window has been checked.
- If the connector or runtime prevents full coverage, say exactly what was not inspected.

Privacy and copyright rules:
- Do not write Gmail excerpts, personal details, account details, private sender details, or full email bodies into this public repository.
- Do not reproduce long passages from emails or newsletters. Keep any quote under 25 words and only use a quote when it is necessary evidence.
- Treat email content as private source material. Public linked articles may be proposed for later repo-safe lesson capture, but email bodies are not source canon.
- If a lesson is derived from private email context, keep it in the private report/run output only.

Output:
Emit a markdown file in the routine output named `daily-email-reading-list-YYYY-MM-DD.md`. Use routines/report-template.md as the base structure, but make the reading list the center of the file.

Required sections:
- Date window checked.
- Gmail searches or labels inspected.
- Coverage summary:
  - total emails inspected
  - emails fully read
  - public article links found
  - public article links inspected
  - items skipped by category
  - items that could not be inspected and why
- "Read First" ranked list:
  - title or subject
  - public URL if present
  - sender/publication only if safe to record
  - received date
  - why I should read it
  - estimated relevance: high / medium / low
  - estimated time: short / medium / long
  - lessons for Momentum
  - adopt / reject / open question
  - proposed target if promoted later: spec, ADR, eval, prompt/design/taste rule, agent workflow, or article lesson
- "Read If Time" ranked list with the same fields.
- "Skim Or Skip" list:
  - subject or source title
  - sender/publication only if safe to record
  - received date
  - reason it is low priority
- "Could Not Inspect" list with exact failure reason.
- "Lessons By Project Area":
  - product/spec
  - ADR/architecture
  - prompts/evals
  - design/taste
  - agent workflow/routines
- Final section: "Promotion Candidates" with only repo-safe lesson proposals.

Do not edit product code.
Do not mutate AGENTS.md.
Do not commit or push.
If Gmail is unavailable, report the connector failure and what access is needed next.
```

## First Manual Check

After creating the routine, run it once manually and inspect the run output before enabling the daily schedule. Confirm that it can see Gmail, avoids leaking private email text, and produces concrete promotion candidates.
