# 个人 LLM Wiki Starter Kit

这是一个面向 Codex + Obsidian 的最小个人知识库骨架。它不把资料堆成摘要，而是通过知识摄入、用户判断检查点、持久 Wiki 和只读 Inquiry，让新来源持续修订旧知识；GrillMe 只在高耦合重大决策中按风险升级。

## 你会得到什么

- 一套四层 Obsidian 目录；
- 一份可直接运行的 `AGENTS.md`；
- `obsidian-ingest`：讨论并编译指定来源；
- `obsidian-inquiry`：从现有 Wiki 分层回答问题；
- `grill-me`：供 Ingest 在高耦合重大决策中按需升级的真实盘问协议；
- `index.md` 与 `log.md` 的初始骨架。

## 前置条件

- Obsidian 桌面版；
- Codex 桌面应用、CLI 或 IDE 扩展；
- Git。

Codex 会读取项目根目录的 `AGENTS.md`，并从仓库的 `.agents/skills` 发现项目级 Skills。参见 OpenAI 官方文档：[AGENTS.md](https://developers.openai.com/codex/guides/agents-md) 与 [Build skills](https://developers.openai.com/codex/skills/)。

## 1. 克隆仓库

```bash
git clone https://github.com/zhukim11/llm-wiki-starter.git llm-wiki-starter
cd llm-wiki-starter
```

## 2. 打开同一个目录

1. 在 Obsidian 中选择“打开本地仓库”，打开 `llm-wiki-starter`。
2. 在 Codex 中打开同一个目录作为工作区。
3. 开启新对话，让 Codex 概括它读取到的 `AGENTS.md` 和可用 Skills。

如果刚更新了 Skill 但没有出现，重新启动 Codex。

## 3. 完成第一次知识摄入

把一篇你有权保存和处理的 Markdown 来源放进 `00_Inbox`，不要在摄入过程中修改原文件。然后明确调用：

```text
使用 $obsidian-ingest 处理 00_Inbox/你的来源.md。
```

Ingest 会先完整阅读、核验并展示来源地图，再只询问真正需要你判断的问题。未知和分歧可以保留；当来源地图和讨论已经明确保留重点，或你要求按当前结果继续后，才会写入 `1_Wiki`、`index.md` 和 `log.md`。只有涉及核心规则或多项相互依赖的重大决策时，才升级为真实 GrillMe。

## 4. 完成第一次知识查询

摄入完成后，提出一个现实问题：

```text
使用 $obsidian-inquiry 回答：这篇来源改变了我原有知识中的哪些判断？
```

Inquiry 默认只读。证据需要时，它会区分已知结论、候选解释和尚缺证据。只有你明确说“把刚才的回答写入 Wiki”，它才进入写入流程。

## 5. 验收是否跑通

一次有效运行应满足：

- `00_Inbox` 原始来源没有变化；
- Agent 展示了来源地图，用户判断与 Agent 分析没有混在一起；
- 如使用 GrillMe，确有高耦合决策触发，而不是每次 Ingest 的固定仪式；
- Agent 有理由地更新旧知识或创建新知识；
- 来源、用户解释和不确定性可以追溯；
- `index.md` 与 `log.md` 已同步；
- Inquiry 能从更新后的 Wiki 回答新问题。

## 目录职责

```text
00_Inbox/    原始资料，只读
1_Wiki/      编译后的持久知识
0_Projects/  个人项目、文章、观点和复盘
30_Library/  模板、Prompt 和可复用资源
index.md     知识地图
log.md       摄入、保存查询与维护记录
.agents/     项目级 Codex Skills
```

`0_Projects` 不参与 Inquiry 的知识检索。用户明确选定的历史文章未来可以用于风格学习，但其内容和观点不能被当作 Wiki 证据。

## 合并到已有 Vault

不要直接覆盖已有文件。先备份 Vault，再逐项处理：

1. 将 `.agents/skills` 中不存在的 Skill 目录复制到现有 Vault；
2. 把本仓库 `AGENTS.md` 的职责与边界合并进现有契约；
3. 将现有目录映射到 Inbox、Wiki、Projects 和 Library 四层；
4. 保留现有 `index.md` 与 `log.md`，不要用空白骨架覆盖；
5. 用一篇脱敏来源完成 Ingest 与 Inquiry 验收后，再处理真实资料。

如果现有目录或规则差异较大，应先让 Codex输出合并计划和冲突清单，确认后再修改。

## 第三方协议

仓库内的 Codex 移植版 GrillMe 基于 Matt Pocock 的 `mattpocock/skills`，采用 MIT License。详见 `THIRD_PARTY_NOTICES.md` 与 `.agents/skills/grill-me/LICENSE`。
