# Reporting contracts

## Daily exception record

- Project / lane / run time / status: no material update, confirmed issue, verified fix, recovered, or blocked.
- Impact: affected journey or signal and confirmed scope; state unknown when not established.
- Evidence: source, observed time, two confirmation methods for failure, relevant CI/test/commit or deploy links, sanitized observations.
- Action: report-only recommendation, scoped PR, or verified release; exact status and checks. Do not claim release without final deployment evidence and a live targeted probe.
- Remaining risk and next step: owner, decision, rollback path and follow-up date when relevant.
- Experiment: hypothesis, baseline, measure/denominator, guardrail, follow-up, result or inconclusive.
- Dedupe key: stable project/lane/issue fingerprint, compare with prior state only if authorized. Never use personal data as a key.

Keep it short; a clean run should be silent where supported, or produce a minimal clean status. Don't suppress new security, integrity or materially worsened failures. If prior state is inaccessible, disclose that uncertainty; don't claim deduplication.

## Weekly executive brief

- **Executive readout:** what materially improved, degraded, or remains unknown.
- **Scorecard:** comparable local date windows. Metric | current 7 days | prior 7 days | delta | source/denominator/uncertainty.
- **Engineering & production:** actually shipped vs merged-only, incidents, active risks, blocked access.
- **Product & growth:** observed outcomes, critical flows, discovery, data quality; separate synthetic QA from adoption and technical readiness from observed citations.
- **Experiments & market:** results, due next checks, one current competitor observation with public evidence, or unknown.
- **Top three next moves:** ranked, evidence, owner, success measure, effort/risk and next step.
- **Decisions needed:** only owner-level choices and why; otherwise none.

Never expose user records, private lists, addresses, credentials, raw sensitive logs, private source content or internal provider tokens. If authorized project evidence is private, keep reports in the approved private destination and redact details as needed.
