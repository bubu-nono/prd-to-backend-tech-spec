# prd-to-backend-tech-spec

把 PRD / 需求文档转成**可评审、可联调、可复制到 Lark** 的后端技术方案 Markdown。

## 是什么

一个 Claude / Cursor Agent Skill，本质是 `SKILL.md`。Agent 加载后，遇到「写技术方案 / 优化技术方案 / 加索引吗 / 接口要列 URI 入参返回 / ER 图 / 复制到 Lark」等场景会自动按本 skill 的规范产出。

产出物特征：

- 章节 ≤ 6（需求概述 / 数据库改动 / 流程图 / 接口改动 / 接口汇总 / 决策记录）
- 接口必含 URI / HTTP 方法 / 入参字段表 / 返回字段表 / JSON 示例
- 多张新表必给 ER 图（PlantUML class 语法）
- DDL 含索引一览 + 增量 ALTER 段
- 关键决策走 G1–G8 八个 Gate，每条结论留行
- JSON 多行缩进、字段表与示例不重复、不放实现代码

## 快速上手

### 一、安装到本地（让你的 Claude / Cursor Agent 可用）

```bash
# Claude Code / Cursor Agent（macOS / Linux）
mkdir -p ~/.agents/skills
git clone <your-repo-url>/prd2tech.git ~/.agents/skills/prd-to-backend-tech-spec

# 可选：Claude Code 兼容路径
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/prd-to-backend-tech-spec ~/.claude/skills/prd-to-backend-tech-spec
```

> 注：目录名**必须**是 `prd-to-backend-tech-spec`（与 frontmatter `name` 一致），客户端按目录名加载。

### 二、在对话里使用

下面任何一句话都会触发本 skill：


| 场景       | 示例话术                                |
| -------- | ----------------------------------- |
| 从 PRD 开始 | 「根据 `agent/xxx/PRD.pdf` 写后端技术方案 md」 |
| 重构旧方案    | 「优化已有的 XX 技术方案，按 skill 标准重新组织」      |
| 索引补齐     | 「需要加索引吗？需要的话同步技术方案和 DDL」            |
| 接口规范化    | 「接口要列 URI、type、入参、返回值、及示例」          |
| 多服务      | 「需求涉及 user-service 和 order-service，按服务分节」  |
| 分类汇总     | 「接口分管理端/C 端/定时任务，给汇总表」              |
| Lark 友好  | 「要可复制到 Lark」                        |


skill 会按以下流程执行：

1. 读 PRD / 需求 + 在代码库 grep 现网现状
2. 不确定的地方用 AskQuestion 一次性问 1–2 点（不超过 3 个选项）
3. 触发任一 G1–G8 Gate 时强制让产品 / DBA / 调用方拍板
4. 产出 6 章节 Markdown，自检清单 14 项全过

### 三、ER 图渲染提示（重要）

skill 生成的 ER 图用 PlantUML `class` 语法。粘贴到 **Lark / 飞书文档** 时：

> 在 PlantUML 图块右上角的「样式」中选择「**经典样式**」，否则可能渲染为字段散框。

这是 skill 强制要求的「图块上方备注」，不要删。其它平台（Confluence / GitLab / GitHub）默认就能正确渲染。

## 文件结构

```
prd-to-backend-tech-spec/
├── SKILL.md          # 唯一的 skill 主文件（~18KB）
├── README.md         # 本文件
└── (test-prompts.json)  # darwin-skill 优化时的本地测试集，不入库（见 .gitignore）
```

## 与其它 skill 的关系


| 关系                        | 说明                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------- |
| `superpowers`             | 编排上游：先 `using-superpowers` → 设计未定时 `brainstorming` → 本 skill → 实现清单交给 `writing-plans` |
| `darwin-skill`            | 持续优化本 skill 的 8 维度评分体系；本仓库的 `test-prompts.json`（本地）即 darwin 评估用的测试集                   |
| `java-backend-agent-flow` | 实现/单测/MCP 造数阶段对接                                                                      |


## 维护与贡献

- **改 SKILL.md**：在本地修改后 `git commit && git push`，推送的同时本机 `~/.agents/skills/prd-to-backend-tech-spec` 会即时生效（同一目录）。
- **优化反馈**：发现新场景未覆盖、规则有冲突、ER/DDL 模板不工作，欢迎提 MR。
- **darwin-skill 优化**：本地保留 `test-prompts.json`（已 gitignore），运行 darwin 时配套使用；新增测试场景时同步追加。

## 版本与回滚

- 历史 SKILL.md 通过 git 历史追溯，**不再保留** 形如 `SKILL.md.bak.YYYYMMDD-HHMM` 的备份文件。
- 回滚到上一版：`git checkout HEAD~1 -- SKILL.md`
- 回滚到指定 commit：`git checkout <sha> -- SKILL.md`

## License

内部使用。
