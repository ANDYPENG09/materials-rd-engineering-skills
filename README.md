# Materials R&D Engineering Skills · 材料研发与工程验证

A practical question often comes before another synthesis. Did a property change, did the test change, or are two reports describing different things? These four independent Agent Skills turn existing observations into a decision and a specific check that could change it.

材料研发中，先找出哪些证据足以改变决定。四个技能分别处理实验取舍、表征互证、制备放大和批次评价。每个都能单独使用，示例数据全部虚构。

## Pick by decision · 按问题选用

| Question / 问题 | Skill | Result / 产出 |
| --- | --- | --- |
| Which test should use the last sample? 最后一份样品测什么？ | [materials-next-experiment](skills/materials-next-experiment/SKILL.md) | A matched contrast, competing predictions and a stop rule · [薄膜雾度](skills/materials-next-experiment/references/example.md) |
| Can these reports support the same claim? 不同表征能否互证？ | [materials-characterization-review](skills/materials-characterization-review/SKILL.md) | Specimen links, method limits and a check for the conflict · [陶瓷粉末粒径](skills/materials-characterization-review/references/example.md) |
| Does the pilot meet the output requirement? 中试能否验收？ | [materials-pilot-transfer](skills/materials-pilot-transfer/SKILL.md) | Unit operations, mass and time reconciliation, deviations and owners · [涂层合格产能](skills/materials-pilot-transfer/references/example.md) |
| Do these results show consistency across independent runs? 几批真正合格？ | [materials-batch-evidence](skills/materials-batch-evidence/SKILL.md) | Lineage, eligible counts and separate lot and process decisions · [十二次读数](skills/materials-batch-evidence/references/example.md) |

## Local use · 本地使用

1. From a local copy, choose one directory under `skills/`. Copy the **whole named folder**, including `references/`, into a skills directory supported by your agent. The result should look like `<skills-directory>/materials-batch-evidence/SKILL.md`. Check for an existing copy before replacing it.
2. Refresh discovery as required by your host. Invoke by name where supported, or provide the selected Markdown instructions and the case directly. No installer, account, network, executable or other skill is required by these workflows. Discovery varies by host.

从本地副本的 `skills/` 里选一个目录，保留目录名和 `references/`，整目录复制到所用工具支持的技能位置。检查是否已有同名版本，按工具说明重新加载。也可直接提供该目录的 Markdown 指令与案例。无需安装脚本，无平台兼容承诺。

## Try one · 可直接复制的虚构请求

- **Next experiment** — “Old film haze was 2.4% on I, new film 3.6% on II. Same nominal thickness, one retained coupon each, one slot on I. Haze limit 3.0%. Choose the comparison and state what still prevents a formulation decision.”
- **表征互证** — “同一母批分样，XRD 拟合相干长度 18 nm，TEM 两人用同一套图片报出粒径中位数 52 和 35 nm。哪些差异能解释，先复查哪里？给一条可以对外使用的限定结论。”
- **Pilot transfer** — “100 kg wet feed at 40% solids, 32 kg dry accepted, 3 kg pending, 2 kg rejected, 1 kg sampled, 2 kg inventory increase. Active time 2.5 h, elapsed 4 h. Does 10 kg accepted dry per elapsed hour remain possible? Show the best case.”
- **批次稳定性** — “按示例 R4 和原始记录逐批判定，区分混料、试片和复测。再假设三批改为同一母批分装。哪些结论必须撤回？”

For a handoff, paste the decision, source and sample IDs, method and units, original readings, derived values, rule revision, unresolved alternatives and next check. For example, carry an unresolved TEM segmentation issue into experiment selection. Preserve evidence links and uncertainty. No automated handoff occurs.

跨技能时只需传递决策问题、记录及样品编号、方法与单位、原始读数、推导值、判据版本、未解分歧和下一步验证。催化文献检索与学术设计可另用 `catalyst-search` 和 `catalyst-design`，两者均为可选。Literature retrieval and academic catalyst design remain separate, optional tasks.

## Limits · 使用边界

These are review aids. Use appropriately shareable inputs and verify in the lab. Qualified people retain authority over safety, site operations, acceptance and release. No workflow publishes data, changes records or operates equipment.

仅用于证据审查和验证规划。请使用可共享的输入，实验结论须由实测支持。安全、现场操作、验收与放行由有权限的专业人员负责。
