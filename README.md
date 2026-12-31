# factory-distribution

The distribution loop of the software factory, packaged as GitHub Actions that any product repo can call. First
product: Pilar Pintar (`hafielyr/akusiap`).

```
Measure ──▶ Learn ──▶ Plan + draft ──▶ Owner approves ──▶ Owner posts ──▶ Measure
(product's     (what ran, what     (≤3 experiments,   (ticks boxes in    (ads, groups,
 numbers)       worked, verdict)    ads, videos,       the weekly issue)  short video)
                                    community posts)
```

Nothing here posts, spends money or touches a product's data. The product repo owns its data, secrets and schedule;
this repo owns the generic steps and the agent's instructions.

## What's in it

| Path | Kind | What it does |
| --- | --- | --- |
| `growth/week-start` | Composite action | Names the week's issue (`Growth week 2027-W02 (…)`), skips when it exists, writes `out/run.json` |
| `growth/week-plan` | Composite action | Copies the product's `context.md` and `ideas.md`, collects the last weekly issues, runs Claude Code on `growth/prompts/weekly.md`, opens the new issue, closes the old one |
| `growth/pulse` | Composite action | Comments the product's daily numbers on the open weekly issue. No AI |
| `growth/prompts/weekly.md` | Agent instructions | What the weekly issue contains and the rules the agent follows |
| `examples/` | Templates | Caller workflows and a `context.md` to copy into a new product repo |

## Contract with a product repo

The product repo provides:

| File or step | Required | Notes |
| --- | --- | --- |
| A metrics step that writes `out/metrics.md` and `out/metrics.json` | Yes | Aggregates only: counts and sums, never personal data. Runs after `week-start`, which gives it `today` |
| `out/catalog.json` | No | What the product sells, with real prices from its database |
| `out/content-seed.json` | No | Free material the agent may show in content (for example sample questions) |
| `<context-dir>/context.md` | Yes | Offer, calendar, channels, link pattern, funnel, asset mix, judging thresholds, voice and hard rules |
| `<context-dir>/ideas.md` | No | Experiment queue |
| Secret `CLAUDE_CODE_OAUTH_TOKEN` | Yes | From `claude setup-token`; uses the owner's Claude subscription |
| Workflow permissions `contents: read`, `issues: write`, `id-token: write` | Yes | `id-token` is for the Claude Code action |

## Adopting it in a product repo

1. Copy `examples/growth-week.yml` and `examples/growth-pulse.yml` into the product's `.github/workflows/`, and replace
   the metrics step with the product's own.
2. Copy `examples/context.md` to `growth/context.md` and fill it in.
3. Add the secrets (in an environment such as `growth`), then run "Growth week" once by hand.

## Versioning

Product repos pin the `v1` branch: `uses: hafielyr/factory-distribution/growth/week-plan@v1`. Change the instructions
or actions on `main`, try them from a product with `@main`, then move `v1` forward for a compatible change
(`git push origin main:v1`), or start `v2` for a breaking one (a renamed input or output file). That way a factory
change can't break a product in the middle of a campaign. (`v1` is a branch rather than a tag only because the tool
that set this repo up could not push tags; replacing it with a tag later works the same for callers once the branch is
deleted.)

This repo is public, so product repos can use these actions with no access settings. Keep secrets, data and anything
product-specific out of it.
