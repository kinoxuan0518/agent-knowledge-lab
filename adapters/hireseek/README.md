# adapter: hireseek

HireSeek 是 `agent-knowledge-lab` 这个 canonical 知识/契约层的**第一个消费方**。

## 它怎么消费

HireSeek 不持有契约的副本。它通过一个**薄读取器**按需读这里的契约：

```
环境变量：AGENT_KNOWLEDGE_HOME=$HOME/agent-knowledge-lab

HireSeek 侧：
  src/contracts.ts  →  loadContract('boss-greeting.v1')
                       loadSchema('contacted-candidate.v1')
```

- `loadContract(name)` 读 `${AGENT_KNOWLEDGE_HOME}/contracts/${name}.yaml`
- 若 `AGENT_KNOWLEDGE_HOME` 未配置或文件缺失 → **fallback 到 HireSeek 内置的默认契约**，运行时绝不因此断掉（sandbox 是试验田，不是单点依赖）

## 第一刀只验一件事

```
外部 canonical 契约（这里）
        ↓ AGENT_KNOWLEDGE_HOME
HireSeek 薄 adapter 读取（loadContract）
        ↓
一轮 BOSS run 产出【结构化】候选人 + 轨迹
        ↓
goal / verifyRun(runId) / complianceCheck(runId) 本轮可用
```

不迁移公司/岗位/话术，不动 Claude Code 的 12 个 skill，不建大 Kernel。

## 边界

- **Claude Code 不受影响**：它继续用 `~/.claude/skills/` 里现有的 bosszhipin skill，本阶段不改它。
- 这里只放：契约（contracts/）、schema（schemas/）、adapter 说明（adapters/）。私有事实（公司/岗位/账号）不进这里——它们留在各消费方的私有配置里（HireSeek 的 `.env` / `workspace/jobs/active.yaml`，均已 gitignore）。
- 跑通后再决定升级形态：独立 git repo / 私有 repo / submodule / npm 包 / 继续本地 folder。
