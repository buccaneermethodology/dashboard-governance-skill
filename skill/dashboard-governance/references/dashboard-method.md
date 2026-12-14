# Dashboard Method

## Row Types

Use these row types:

- Big Idea: a long-lived semantic track or implementation direction.
- Session: a bounded execution or exploration time-slice.
- Decision: a choice that blocks or shapes multiple sessions.

Keep these as the minimal core. Advanced projects may add optional files for stage plans, risks, exceptions, quality metrics, automation, external artifacts, and agent logs. See `advanced-governance.md` only when that extra layer is present or requested.

## TSP

Every Big Idea and Session should expose:

- Topic: the central subject.
- Scope: what is inside and outside the item.
- Purpose: why the item matters now.

## Contract And Status Authority

1. 先读项目指令、总看板、规则页和项目明确指定的合同与校验器。以实际路径、参数、允许值和大小写为准，记下来源。文件名可以不同。即便没有 JSON，明确的项目状态和登记校验仍然有效。规则和校验器不一致、声明的合同缺失或工具不可用时，报告具体冲突及受影响动作，禁止以样例覆盖。
2. 随附表格工具接受项目指定的 `--contract`。未指定时只查项目内的 `Dashboard/dashboard_governance_contract.json` 和 `kb/data/strategy/dashboard_governance_contract.json`，两处并存时须显式消歧。无对应 JSON 时按项目实际工具检查，不自动运行发现的脚本。无项目专约且明确采用默认样例时，才用 `--contract` 指定安装根目录下的 `examples/contracts/dashboard_governance_contract.json`。
3. 仅便携样例定义 `todo`、`doing`、`blocked`、`decision-needed`、`done`、`archived`、`cancelled` 这组值。全小写的便携默认合同保留历史大小写兼容。项目合同按原样比对，改用自定义状态时也要将 contract_role 改为项目角色。示例中的状态名不约束其他项目。例如项目仅允许“排队、进行中、已交付、取消”，进行中的导出核对缺少样本时，保留“进行中”，在备注写清缺少的样本、谁补、补齐后重测哪一项。

Project these axes independently:

- lifecycle `Status`: where the row is in its execution lifecycle
- Delivery State: what was materially produced
- Claim Ceiling: the strongest conclusion supported by evidence
- Authority / Blocker: who may decide or what prevents progress
- Evidence: durable proof and its provenance
- Next: the next bounded action

Words such as `partial`, `proposed`, `candidate`, `bounded-*`, approval state, and reviewer verdict do not become lifecycle Status merely because they describe work. Put them on the appropriate axis.

## Session Registry Operator Runbook

A registry-capable Dashboard exposes four surfaces:

1. `Sessions.md`: current authoritative Session records.
2. `Session_Index.md`: derived locator projection.
3. `Archives/Sessions/*.md`: authoritative historical Session records.
4. `Archives/Sessions/archive_manifest.json`: archive inventory and counts.

只在实际变更登记面或项目明确要求时运行登记门。读记录和写普通报告本身不触发修复。先核对项目自带工具及其调用约定。下列维护仓高级样例展示顺序，只有预检无错误且明确报告可重建的派生漂移时才执行 apply。

```bash
python3 Dashboard/tools/session_registry.py reconcile --repo . --check
python3 Dashboard/tools/session_registry.py validate --repo .
# edit an authoritative Markdown record
python3 Dashboard/tools/session_registry.py reconcile --repo . --check
python3 Dashboard/tools/session_registry.py validate --repo .
# only for confirmed repairable drift
python3 Dashboard/tools/session_registry.py reconcile --repo . --apply  # derived drift only
python3 Dashboard/tools/session_registry.py reconcile --repo . --check
python3 Dashboard/tools/session_registry.py validate --repo .
```

`reconcile --apply` may rebuild only the index and derived manifest counts. It must fail closed on duplicate IDs, malformed rows, unknown lifecycle values, manifest/file disagreement, symlinks, or unexpected archive files. Handle those inputs manually; never guess identity, pick the first duplicate, or delete an unknown file.

The portable v0.4.1 example also distinguishes a caught apply failure that rolled back cleanly from one that requires explicit recovery. On `APPLY_FAILED_ROLLED_BACK`, the original drift still exists and validation may continue to fail. On `RECOVERY_REQUIRED`, preserve the reported transaction directory, do not rerun apply, and run the exact `recover --repo ... --transaction ...` command before check or validate. A recovery command must reject escaping paths and symlinks, must not depend on parsing a possibly damaged manifest, and may report success only after restoring ordinary files and rereading their bytes. `write_performed=true` means a managed target replacement occurred during the invocation; it remains true even when rollback later restores the invocation-time bytes.

Projects without equivalent tooling do not have executable reconciliation capability. They may adopt the sample or keep a simpler Dashboard, but must not claim that the four surfaces were reconciled.

## DKG Post-Gate

A Dashboard Knowledge Graph is a read model, not authority. Generate it only after registry `reconcile --check` and `validate` pass, and only when graph-affecting inputs changed:

```bash
python3 Dashboard/tools/generate_dashboard_kg.py --repo . --output Dashboard/dashboard-kg.json
```

The generator must rerun or enforce the registry gate. `session_registry.py reconcile` must never generate DKG implicitly.

## Artifact Batch Layout

For advanced Dashboards that keep durable outputs under `Artifacts/`, use one directory per owning Goal or Stage Plan:

```text
Dashboard/Artifacts/
  README.md
  Goal-G-001/
    README.md
    validation/
      verdict.md
  Stage-Plan-SP-002/
    README.md
    decisions/
      decision-record.md
```

The root `Artifacts/` directory is a locator surface, not a drop zone: direct artifact files are not allowed. A batch `README.md` records the exact owner ID, scope, provenance, and contents. Prefer the narrowest owner (Stage Plan over parent Goal) and do not duplicate one artifact across batches. This convention controls discoverability; it does not change the authority or claim ceiling of the artifact.

## Emergent Session Filter

Add a new session when it is concrete, newly visible from work just completed, and worth preserving as execution memory.

Score candidates by:

- necessity
- urgency
- leverage
- value
- freshness
- rediscovery cost
- hidden debt risk

Add P0 or P1 candidates by default. Add P2/P3 candidates only when they are specific, low-noise, and costly to rediscover or likely to become hidden debt. Do not add vague low-priority speculation.

## Scope Narrowing Closeout

If actual work completed only a narrower subset of the original session:

1. Preserve the original requirement or a durable pointer to it.
2. Record what narrowed, why, its impact, and any required approval.
3. Mark the bounded result complete only when the selected contract and evidence allow it.
4. Add one or more follow-on sessions for the remaining concrete work.
5. Keep the follow-on rows specific enough that a later agent does not need to reconstruct the omitted scope from chat history.

Do not mark an overbroad row `done` and leave the uncompleted parts implicit.

## Next Recommendation Quality

When recommending the next step in a closeout, include:

- the ID and topic of the recommended Big Idea, Stage Plan, or Session
- what the item is meant to accomplish
- why it is timely now
- why it outranks other open rows

Do not write only `Next: S-123`. If there is no strong next recommendation, say that and explain what signal is missing.

## Dashboard Bloat Control

The Dashboard is an index, not a second KB.

- Keep rows short enough to scan.
- Put long history in closeout reports, archives, project docs, or KB entries.
- Use Notes for durable pointers and concise rationale, not transcripts.
- Keep a short `Current Frontier` or `Current Snapshot` near the top of the Dashboard README when the project has many open rows.

## 登记与收尾走查

从总看板重新查找一次任务，避免依赖对话里的直达路径。以“库存导出核对”为例，先从库存主线查询是否已有覆盖同一完成条件的登记。若只有一份报告，核实是否需要新登记、缺少父项关联还是仅缺结果链接。只在有权时补齐，再从总入口回读。读者应能找到权威任务行、打开核对结果，并知道剩余仓库由谁在取得哪份样本后复验。任一环节断开时标明断点，表格校验通过不能证明链路完整。只问某个字段含义无需建行。

## End-of-Task Review

Ask:

1. Did any tracked session change status?
2. Did this task advance or reshape a Big Idea?
3. Did the completed scope narrow relative to the original row?
4. Did a new P0/P1 session emerge, or a concrete P2/P3 memory candidate with high rediscovery cost?
5. Should any session be reprioritized, split, merged, archived, or cancelled?
6. Did any recommendation need more detail than a bare ID?
7. Are any Notes too long for a Dashboard row?
8. Does a non-trivial governed batch need validation or closure before being marked complete?
9. Did any choice belong in Decisions instead of Sessions?
10. Did stable truth change, requiring a KB update?

## Forward-Test Prompt

Representative user request:

```text
Use $dashboard-governance after finishing this task. Update Big Ideas, Sessions, and Decisions, decide whether any candidate next sessions emerged, and recommend the next row with rationale.
```

Expected first actions:

1. Read repository-specific dashboard rules before editing rows.
2. Identify the active or completed session.
3. Decide whether stable truth changed and belongs in the KB instead.
4. Preserve the original scope and approvals. Leave unmet requirements visible and respect project closure gates.
5. Update status and durable output paths.
6. Evaluate new sessions with the emergent session filter.
7. Add concrete P0/P1 candidates by default, and P2/P3 only when they preserve specific high-value memory.
8. Recommend the next row with a short why-now and why-this explanation.

Output checklist:

- Big Ideas remain more stable than Sessions.
- Completed sessions do not automatically close parent Big Ideas.
- Decisions are recorded separately from task rows.
- New sessions expose Topic, Scope, and Purpose.
- In the portable default, `todo` means visible candidate, not execution commitment.
- In the portable default, `cancelled` means intentionally stopped, not forgotten.
- Closeout does not overclaim broader work than actually completed.
- Final next recommendations explain what, why now, and why before other open rows.
- Final response states whether KB and Dashboard needed updates.
