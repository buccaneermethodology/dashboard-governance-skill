# Advanced Governance

Use this reference only when a project has outgrown the minimal Big Ideas / Sessions / Decisions Dashboard, or when the user explicitly asks for advanced governed execution.

The advanced layer is optional. Do not make ordinary projects create these files before they need them.

## Session, Milestone, And Lane Contract

Advanced v2 separates three work-unit kinds:

- a Session is one end-to-end delivery unit with one completion rule;
- a Milestone is an ordered, verifiable checkpoint owned by exactly one Session;
- a Lane is a responsibility-bearing execution or review node, not a progress phase.

Keep checkpoints that share one delivery completion rule as Milestones of one Session. Do not split them into multiple Sessions merely because their names contain phase or stage labels. Names can support warnings, but only explicit relationships and completion semantics determine validity.

Use `Work_Breakdown.json` and validate it with `scripts/validate_work_breakdown.py`. Existing advanced v1 Dashboards without those relationships need migration and must not be described as advanced v2 compliant. The minimal profile does not require this file.

## Optional Files

Add these files only when they reduce hidden coordination cost:

- `Stage_Plans.md`: bounded multi-session plans, release gates, or phase slices.
- `Risks.md`: known risks, triggers, mitigations, and next reviews.
- `Exceptions.md`: intentional deviations from normal rules, contracts, or process.
- `Quality_Metrics.md`: evidence targets, quality bars, validation results, and metric history.
- `Automation.md`: recurring checks, reminders, monitors, scripts, or scheduled maintenance.
- `External_Artifacts.md`: durable artifacts outside the Dashboard, including reports, PRs, issues, datasets, generated files, and release links.
- `Artifacts/`: durable outputs grouped into one batch directory per owning Goal or Stage Plan.
- `Agent_Logs/README.md`: conventions for storing or referencing agent logs when a project requires them.

These files remain indexes. Put durable project truth in the KB, specs, ADRs, or contracts. Put long narrative history in closeout reports, archives, or external artifacts.

## Artifact Batch Convention

Keep the `Artifacts/` root as a locator surface. Do not place artifact files directly under it. Each Goal or Stage Plan gets one directory named with its owner type and exact ID:

```text
Artifacts/
  README.md
  Goal-G-001/
    README.md
    reports/
      closeout.md
  Stage-Plan-SP-001/
    README.md
    validation/
      verdict.md
```

Each batch `README.md` should state the owner ID, scope, provenance, and contained files. Optional subdirectories are allowed inside a batch. Prefer a Stage Plan directory when the output is scoped to one, do not duplicate the same artifact under its parent Goal, and reject symlinks. The batch layout improves findability only; Dashboard rows, KB contracts, and independent validation retain their existing authority boundaries.

## Advanced Lanes

For non-trivial governed batches, split the work conceptually into three lanes:

- Builder: changes the implementation, docs, fixtures, or other primary artifacts.
- Validation: checks the result against acceptance criteria and records a verdict with evidence.
- Closure: reconciles Dashboard rows, scope narrowing, follow-on sessions, decisions, and next recommendation.

Respect project independence requirements. An implementer cannot supply an independent verdict on their own work. Multi-agent execution is an advanced option, not a requirement.

## Validation Gate

When a Stage Plan or governed batch uses a Validation lane, do not mark it `done` until:

1. Builder artifacts exist and are referenced.
2. Validation has a recorded verdict: pass, fail, or conditional.
3. Failures or conditions have either been fixed or converted into explicit follow-on sessions, risks, exceptions, or decisions.
4. Closure has updated affected Big Ideas, Sessions, Stage Plans, and next recommendations.

无法验收时按项目规则记录缺口与恢复条件。项目未设阻塞状态时保留活动值并在备注说明。不得改成取消或完成，也不能以便携状态替代项目允许值。

## Scope Narrowing In Advanced Batches

When a governed batch finishes only part of the original Stage Plan or Session:

1. Preserve the original requirement and record the actual subset, impact and required approvals. Apply project closure rules.
2. Record the reason for narrowing in Notes or a closeout artifact.
3. Add follow-on rows for each remaining concrete part.
4. Keep risk, exception, metric, and external artifact indexes aligned with the narrowed scope.

This prevents a Stage Plan from claiming completion while unfinished work survives only in chat memory.

## Advanced Next Recommendation

Closeout should recommend the next Big Idea, Stage Plan, or Session by naming:

- the row ID and topic
- the intended outcome
- the current signal that makes it timely
- why it outranks other open rows
- whether validation, closure, or human decision is the limiting factor

## Anti-Bloat Rules

- Keep the Dashboard frontier visible with a short `Current Frontier` or `Current Snapshot` in `README.md`.
- Prefer pointers over pasted detail.
- Move long Notes into a closeout report, archive entry, external artifact, or KB document.
- Use P2/P3 memory rows sparingly: only for specific items with high rediscovery cost or hidden debt risk.
- Do not bake project-specific phase codes, readiness routers, evaluator seeds, or private release rituals into the generic Dashboard method.

## Minimal Suggested Schemas

`Stage_Plans.md`:

| ID | Topic | Scope | Purpose | Status | Tracks | Exit Criteria | Validation | Next Step | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

`Risks.md`:

| ID | Topic | Status | Severity | Trigger | Mitigation | Next Review | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

`Exceptions.md`:

| ID | Topic | Status | Related Row | Exception | Resolution | Next Step | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

`Quality_Metrics.md`:

| ID | Metric | Status | Target | Current | Evidence | Next Step | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

`Automation.md`:

| ID | Topic | Status | Trigger | Action | Owner | Last Run | Next Step | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

`External_Artifacts.md`:

| ID | Topic | Status | Location | Artifact Type | Related Rows | Verification | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
