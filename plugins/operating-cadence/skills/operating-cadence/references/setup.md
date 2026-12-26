# Set up an operating cadence

Construct a small, local project profile from the user's instructions and authorized project documents. Ask only for unresolved fields that affect safety or usefulness. Do not silently treat a template as permission. Keep credentials and private data out of profiles, prompts and published plugin source.

## Project profile template

```yaml
project: <display name>
canonical_source: <repository or managed source; exactly one>
branch: <default branch or managed revision>
production_url: <public or authorized URL>
test_environment: <approved isolated environment or none>
timezone: <IANA timezone>
owner: <role or person>
instructions: [AGENTS.md, HANDOFF.md, OBJECTIVES.md, EXPERIMENTS.md]
release_workflow: <documented path and required gates>
check_commands: <repo-maintained test/build commands>
critical_flows: [<public entry>, <critical journey>, <data integrity check>]
reliability_signals: [<CI>, <deployment>, <health>, <scheduled jobs>]
scheduled_jobs: [<job, expected time/timezone, read-only evidence source>]
product_rotation: <weekday to journey mapping>
metrics: [<metric, denominator, authorized aggregate source, definition>]
competitors: [<public competitors or alternatives>]
invariants: [<project-specific safety, quality, attribution rules>]
experiment_ledger: <existing tracker or file>
prior_run_state: <existing authorized tracker or scheduler history>
permission:
  reliability: read-only
  product_growth: read-only
  weekly: read-only
  permitted_actions: []
  forbidden_actions: [<project-specific restrictions>]
  existing_access_only: true
  max_daily_fixes: 1
  spend_budget: 0
  run_budget: <time/token limits, if authorized>
reporting: {daily: exceptions-only, weekly: always}
```

Possible policies: read-only (default), PR-only (explicit code and tracker authority, no merge/deploy), or verified low-risk release (explicit tracker/code/merge/release authority under all existing approval gates). Weekly is always read-only. Specify individually whether issue writes, merges, auto-deploys and rollback are allowed. Do not change the profile during a routine run to grant authority.

If asked to save the profile, store it only in a user-approved private project location; otherwise return the profile for review. Never commit a private profile to a public plugin.

## Schedule proposal

Use the user's project timezone and choose non-overlapping times around job completion, CI/release windows and owner's reporting preferences. As an example, suggest morning reliability, later product and growth, Monday weekly briefing; an optional evening reliability run is useful for higher-criticality products. Choose a single combined daily task if the product is small or concurrency cannot be controlled.

Provide task templates (replace every placeholder with confirmed values or flag missing inputs):

- **Daily reliability:** Use the operating-cadence skill in Reliability mode for [project], restricted to [source and URL]. Read [profile], current instructions and handoff. Check CI/deployments/jobs and live flows using approved read-only probes and synthetic fixtures. Reproduce failures independently; respect [policy] and one-fix cap. Reconcile prior alerts and report exceptions only.
- **Daily product & growth:** Use the operating-cadence skill in Product & growth mode for [project]. Read [profile], current instructions/handoff, open work and experiments. Rotate [journeys] by [timezone] weekday, review only authorized aggregate metrics, and propose or ship at most one evidenced reversible improvement per [policy]. Record outcomes and alert only on material changes/blockers.
- **Weekly CEO briefing:** Use the operating-cadence skill in Weekly CEO briefing mode for [project]. Read only [profile and sources]. Compare the last seven complete days in [timezone] with the previous seven, reconcile shipped/live changes and experiments, compare a rotating public competitor, rank three next moves, and identify owner decisions. No writes, outreach or release actions.

A skill is not a scheduler. Use a supported host scheduler only when the user explicitly requests recurring jobs. Confirm scope, cadence, timezone, permissions, budget and existing tasks; reuse/update matching tasks only if requested, never create duplicates. Verify actual creation and next run with host evidence. If the host cannot execute scheduled jobs or load the skill, give the resolved prompts and scheduling instructions, not a false claim of automation. Never install a background process or modify existing schedules merely because this skill was invoked.

## Example project rotation (adapt, don't blindly copy)

Monday: discovery/technical metadata. Tuesday: mobile onboarding. Wednesday: catalog/links/content. Thursday: sharing/permissions with isolated fixtures. Friday: conversion or upgrade journey. Saturday: search/filters/accessibility. Sunday: first-run and return experience. Rotate reliability probes separately (critical path daily, secondary paths on rotation). Avoid simultaneous write lanes with the same ownership scope.
