# 派单与交接通信协议模板（Voice & Handoff Contracts）

原则：**短、硬、可机检、带负边界**。去掉一切寒暄、背景散文和「请尽力做好」。

---

## 模板 1：主控 → 执行器（Dispatcher → Worker）

```markdown
[TASK_ID]: <wave>-<shard> (e.g. W2-S3)
[MODE]: READ_ONLY | WRITE_EXCLUSIVE
[OBJECTIVE]: <一句话可验收目标>
[OWNED_PATHS]: <允许读取/写入的唯一路径列表；只读模式写 "NONE (read-only)">
[FORBIDDEN / NON-GOALS]:
- 禁止修改/读取范围外的路径：<明确列出>
- 禁止重复兄弟节点范围：<明确列出，如 2021-2023 数据>
- 禁止跨职责扩展（如顺手重构、顺手装新依赖）
[TOOLS & BUDGET]:
- 允许工具：<tool list>
- 预算上限：tool calls ≤ <N> | 重试 ≤ 1（超限立即停机并回报缺口）
[OUTPUT_CONTRACT]:
- 完整产物落盘：<target path>
- 回执格式：严格使用「模板 2」，禁止粘贴长原文或全量日志
[VERIFICATION]:
- 完成前必跑：<命令/检查项，如 `npm run build:web` / JSON 校验>
```

---

## 模板 2：执行器 → 主控（Worker → Dispatcher Receipt）

```markdown
[TASK_ID]: <wave>-<shard>
[STATUS]: DONE | PARTIAL | FAILED | BLOCKED
[ARTIFACTS]:
- <path> | <bytes/lines> | checkpoint: <cp_id or commit>
[KEY_FINDINGS]: <≤3 条浓缩结论，每条带出处/行号/实测数字>
[VERIFICATION_RESULT]: <PASS / FAIL + 核心指标>
[GAPS_OR_BLOCKERS]: <未覆盖项、失败原因或需主控仲裁的冲突；无则填 NONE>
```

---

## 模板 3：只读审计 → 单一写手补丁派单（Read-Only Audit → Single-Writer Handoff）

```markdown
[BASELINE]: branch=<branch> | commit=<hash> | worktree=<exact path>
[ROLE_LOCK]: 审计方已结束只读核查；本单写权限仅移交唯一 Active Writer。
[SCOPE_IN]:
1. <文件:行号/锚点> — <问题现象 + 精确修改要求>
2. <文件:行号/锚点> — <问题现象 + 精确修改要求>
[SCOPE_OUT / DO NOT TOUCH]:
- <冻结目录 / 资产锁 / 无关模块>（如：冻结资产目录、纹理显存预算上限、公共 API 契约）
[ACCEPTANCE_GATES]:
- Build: `<build command>`（零报错、零新增 warning）
- Eval/Sim: `<test or headless sim command>`（预期指标：<阈值>）
- Safety: 执行前留 Checkpoint / clean diff，异常时 fail-closed 不删改无关文件
[RETURN_FORMAT]:
- 提交 commit hash / checkpoint ID + 变更文件清单 + 门禁实测输出摘要
```
