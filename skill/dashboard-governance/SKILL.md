---
name: dashboard-governance
description: 项目有 Dashboard 或要求跟踪执行时，在非平凡实施、实验、修复、恢复和收尾主动核实任务归属。按项目规则与校验器维护 Big Idea、Session、Decision、登记索引和归档，核对状态、证据、遗留项及下一步。只读咨询不强制登记。
---

# Dashboard Governance

## 开工先找任务

1. 从项目工作规则、总看板和项目指定入口查清状态、字段、登记位置、校验器与收尾要求。项目显式规则和工具优先，按[看板方法](references/dashboard-method.md)核实路径和命令。不能因为某个约定路径缺文件就套用便携样例。依据缺失、冲突或指定工具不可用时记录缺口，不猜状态、不宣称校验通过，继续不依赖该决定的工作。
2. 从总入口查父主线、阶段计划（如有）、当前登记及索引指向的原行，按目标、范围、完成条件与身份核实归属。区分三类。已有任务在原行跟踪，子项共用同一完成条件时不重复建行。应登记的新任务在授权内按项目规则登记、连接父项并回读，无权时明确缺口和接手人。只读咨询不强制登记。记录采用的依据和任务位置，不能用一份报告代替登记。
3. 核实状态后再写。Big Idea 与 Session 分别保留主题、范围、目的（TSP）。生命周期 Status 与交付事实、证据上限（Claim Ceiling）、权限或阻塞、证据和下一步分别记录。已获授权并启动的任务，在允许写入时设置项目定义的活动值并回读。若项目没有阻塞状态，已启动的任务受阻时保留活动值，在备注记原因、影响、责任和恢复条件。不得自造状态或用取消代替受阻。跨任务的待决事项单列 Decision。

## 收尾从总看板反查

- 按原完成条件和项目验收门核对。保留原范围、变化、差距和批准依据，未满足时不能把范围改小后报完成。获得授权后更新任务、父主线下一步及必要的后继，任务完成不自动关闭父项。
- 从项目总入口实际重新进入主线或计划、索引（如有）和权威任务记录，打开结果与证据，再确认未完事项、下一步和接手人。无遗留时写明依据。只有孤立报告、断链、归属不明或缺必需验收时，注明具体缺口与修复位置，不能声称收尾完成。没有写权限时将待补路径交给有权维护者。
- 识别具体的 P0/P1 候选，P2/P3 仅保留明确且重找代价高的事项。按项目允许的候选状态和登记权限处理，候选不授予执行权。检查是否需要更新稳定知识。

## 便携样例

项目没有自己的约束且明确采用便携默认值时，将 DASH_ROOT 设为本文件所在目录的绝对路径，从目标项目根运行。最后一个参数可换为项目明确指定的兼容 JSON。项目自己的校验器按其说明单独运行。

```sh
python3 "$DASH_ROOT/scripts/validate_dashboard.py" Dashboard --contract "$DASH_ROOT/examples/contracts/dashboard_governance_contract.json"
```

随附检查只覆盖便携表格和指定合同，不能证明项目登记一致、路径可达或独立验收。高级工具与模板按项目或维护仓实际安装使用。

## Work Breakdown Profiles

- The minimal profile remains compatible with Dashboards that only use Big Ideas, Sessions, and Decisions. Absence of advanced work-breakdown data is not an error and does not imply advanced v2 compliance.
- Under advanced v2, one Session covers one end-to-end completion rule, with ordered Milestones and responsibility-bearing Lanes.
- The advanced v2 profile requires an explicit `Work_Breakdown.json` using `dashboard_work_breakdown_v2`. Validate it with the repository's `validate_work_breakdown.py` helper.
- Advanced v1 data without explicit Session/Milestone/Lane relationships is `migration_required`. Preserve the missing information; do not silently fill relationships or claim v2 compliance.
- Determine granularity from completion rules and explicit parent/child edges. Words such as `phase`, `stage`, or `step` may produce a warning, but names never determine whether a unit is a Session, Milestone, or Lane.
- A satisfied Milestone never makes its Session terminal by itself. Terminal aggregation requires all required Milestones satisfied and all required Lanes validated.

## Managed Authority Provisioning

Advanced v2 authority is provisioned before a governed task starts. The owner or platform exact-copies a frozen bundle from `fixtures/authority-v2/` into the installed skill's fixed `.managed-authority/` directory and verifies `digest-manifest.json`. Task payloads, task CLI arguments, and task environment variables must not select or replace the boundary, root, digest, issuer, or verification key. Missing, tampered, incomplete, or ambiguous managed content fails closed.

The bundled fixture is a portable owner-provisioned example and forward-test input. It does not authorize an unrelated project automatically; project-specific roots remain owner-provisioned authority.

## Artifact Batches

When a Dashboard has an `Artifacts/` directory, group durable outputs by their owning Goal or Stage Plan instead of placing files directly in the root:

- use `Artifacts/Goal-<GOAL-ID>/` for outputs owned by a Goal;
- use `Artifacts/Stage-Plan-<STAGE-PLAN-ID>/` for outputs owned by a Stage Plan;
- when a Stage Plan exists under a Goal, prefer the narrower Stage Plan batch and do not duplicate the same artifact in both directories;
- keep a `README.md` in every batch directory with the owner ID, scope, provenance, and a short artifact index; optional type subdirectories may organize that batch's files;
- keep the `Artifacts/` root free of direct artifact files and do not use symlinks.

Run the project's artifact validator when available. The portable advanced example provides `scripts/validate_artifacts.py` and a matching test; this layout is an organizational convention and does not make generated files canonical truth or release evidence.

## Session Registry

For a project with a designated registry or any of `Dashboard/Session_Index.md`, `Dashboard/Archives/Sessions/`, or `Dashboard/Archives/Sessions/archive_manifest.json`, read `references/dashboard-method.md` before editing Session records. Registry gates below apply to registry changes or explicit project requirements. Reading a record or writing an unrelated report does not trigger repairs.

1. Use the project’s actual registry commands and timing. Where provided, run `session_registry.py reconcile --check` and `validate` before editing.
2. Edit the authoritative current or archive Markdown record, not the derived index.
3. After editing, run both `reconcile --check` and `validate`. Do not claim closure if either fails. Use `reconcile --apply` only for derived drift that the tool explicitly identifies as repairable, then rerun `--check` and `validate`.
4. If apply reports `RECOVERY_REQUIRED`, do not rerun apply or edit a damaged derived surface. Preserve the reported transaction material and use the project tool's exact recovery command. Treat `write_performed` as whether a managed replacement occurred, even if rollback restored the original bytes.
5. Stop on duplicate identity, malformed row, unknown Status, unknown archive surface, unsafe recovery path, or symlink. Do not guess, delete, or use first-wins behavior.
6. Generate DKG only after both registry gates pass, only when graph-affecting inputs changed, and only through an explicit generator command. Reconciliation must not generate DKG as a side effect, and DKG is never Session authority.

If the project has no registry tooling, report that the capability is unavailable. Do not claim reconciliation from prose inspection. The maintenance repository’s `examples/Dashboard-advanced/tools/` provides portable sample tooling that projects may adopt explicitly.

## KB Boundary

- Put stable architecture, contracts, rollout policy, terminology, and durable decisions in the KB.
- Put status, priorities, blockers, active work, and candidate next sessions in the Dashboard.
- If a Dashboard row changes canonical truth, update the KB or create a decision artifact.

## References

Read `references/dashboard-method.md` for contract discovery, row semantics, TSP guidance, registry operation, DKG ordering, and end-of-task review prompts.

Read `references/advanced-governance.md` only when the repository already has advanced Dashboard files, the user asks for advanced governed execution, or a non-trivial governed batch needs stage plans, risks, exceptions, quality metrics, automation, external artifact tracking, validation, or closure lanes.
