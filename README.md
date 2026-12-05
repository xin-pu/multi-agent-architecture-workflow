# Multi-agent architecture workflow

一个可跨项目复用的 Codex skill，用于协调架构、设计、开发、质量和知识角色，保持多 agent 软件工程工作的范围、证据和决策可追溯。

## 解决什么问题

- 在实施前明确范围、排除项、依赖和验收条件
- 用决策门处理含糊或冲突需求
- 避免多个 agent 同时修改同一文件或同一条主线
- 区分已验证事实、未验证假设、风险和待决策项
- 要求提交、测试、运行和视觉证据，而不是只报告“完成”
- 把项目适配规则与通用协作规则分开维护

## 目录

```text
SKILL.md                         通用工作流入口
VERSION                          当前 skill 版本
references/decision-gates.md     决策门模板
references/evidence-and-acceptance.md
                                 证据与验收要求
references/project-adapter-template.md
                                 项目适配器模板
references/wpf-xaml-conventions.md
                                 WPF/XAML 项目约定
```

## 接入项目

将仓库安装到 Codex skills 目录：

```powershell
git clone https://github.com/xin-pu/multi-agent-architecture-workflow.git `
  "$env:CODEX_HOME\skills\multi-agent-architecture-workflow"
```

已有安装则更新：

```powershell
git -C "$env:CODEX_HOME\skills\multi-agent-architecture-workflow" pull --ff-only
```

项目特有规则不要直接写进通用 `SKILL.md`，应在项目中维护 adapter，例如：

```text
references/project-adapters/<project>.md
```

适配器可以记录本地角色边界、红线、构建/测试命令、业务契约和发布门禁，但不要记录临时提交号、worker 状态或 secrets。

## 版本策略

当前版本为 `v0.1.0`。稳定规则变更通过 Git 提交并打 tag：

```text
v0.1.x 规则措辞、模板或非破坏性补充
v0.x.0 新增协作模式或明显扩展
v1.0.0 角色职责、门禁或使用方式发生不兼容变化
```

项目更新时使用快进拉取，并在升级后复核自己的 project adapter：

```powershell
git -C "$env:CODEX_HOME\skills\multi-agent-architecture-workflow" pull --ff-only
```

## 设计原则

审美和产品判断来自经过确认的参考物；skill 负责把已确认的规范转成一致工作方式。skill 不替项目做产品决策，也不扩大用户授权范围。
