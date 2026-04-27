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
Read my recent daily emails/newsletters and extract reusable lessons that should affect Momentum's product direction, specs, ADRs, prompts, evals, design taste, or agent workflow. Treat this as a lessons digest, not inbox triage.

Start by reading:
- AGENTS.md
- CLAUDE.md
- routines/report-template.md

Gmail scope:
- Use the Gmail connector only.
- Use America/Los_Angeles as the local date context.
- Inspect emails received since the previous daily run, or the last 24 hours if no previous run is available.
- Prioritize newsletter/source-like emails about AI agents, Claude/Codex/Gemini, learning products, source-grounded tutoring, product design, model releases, workflow automation, MCP/connectors, memory, evals, and routines.
- Ignore personal, transactional, billing, password, account-security, calendar, and low-signal promotional emails unless they clearly contain a product or workflow lesson.

Privacy and copyright rules:
- Do not write Gmail excerpts, personal details, account details, private sender details, or full email bodies into this public repository.
- Do not reproduce long passages from emails or newsletters. Keep any quote under 25 words and only use a quote when it is necessary evidence.
- Treat email content as private source material. Public linked articles may be proposed for later repo-safe lesson capture, but email bodies are not source canon.
- If a lesson is derived from private email context, keep it in the private report/run output only.

Output:
Emit a markdown report using routines/report-template.md with these additions:
- Date window checked.
- Gmail searches or labels inspected.
- Candidate sources found.
- For each useful email/source:
  - subject or source title
  - sender/publication only if safe to record
  - received date
  - public URL if present
  - why it matters for Momentum
  - durable lesson
  - adopt / reject / open question
  - proposed target if promoted later: spec, ADR, eval, prompt/design/taste rule, agent workflow, or article lesson
- Final section: "Promotion Candidates" with only repo-safe lesson proposals.

Do not edit product code.
Do not mutate AGENTS.md.
Do not commit or push.
If Gmail is unavailable, report the connector failure and what access is needed next.
```

## First Manual Check

After creating the routine, run it once manually and inspect the run output before enabling the daily schedule. Confirm that it can see Gmail, avoids leaking private email text, and produces concrete promotion candidates.
