# 我的 Agent Skills

自用并持续维护的 Agent Skills。本仓库只收录原创技能；其他优秀技能只在下方列出所在的上游仓库，不保存副本。

## 自建技能

- **[sar-tfl-review](skills/sar-tfl-review/)**：以最新 TFL 原始输出为基准复核统计分析报告（SAR）正文的数字、指标名、单位、组别、检验结论，并在报告副本上生成精简批注版。
- **[weekly-report](skills/weekly-report/)**：根据当周工时截图与公司周报模板核对内容、展示完整预览，确认后生成保留模板格式的 DOCX。

## 上游仓库（仅链接引用）

以下项目不在本仓库保存副本，请前往各自仓库查看最新内容与安装方式。

- **[mattpocock/skills](https://github.com/mattpocock/skills)**：grill-me、grill-with-docs、tdd、triage 等工程协作技能
- **[obra/superpowers](https://github.com/obra/superpowers)**：brainstorming、writing-skills、test-driven-development 等技能构建与开发方法论
- **[xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager)**：manage-skills，通过 Skills Manager 管理共享技能库与各 Agent 的部署
- **[vercel-labs/skills](https://github.com/vercel-labs/skills)**：find-skills 与开放 Agent Skills 生态的安装 CLI
- **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)**：让 ChatGPT 网页协助 Codex 规划、评审和排查问题

## 安装与使用

每个技能是一个独立目录，入口为 `SKILL.md`，遵循 [Agent Skills](https://agentskills.io/specification) 约定，可按需包含 `references/`、`scripts/`、`assets/` 等资源。`agents/openai.yaml` 是 Codex 界面使用的元数据。

- 手动安装：把 `skills/<技能名>/` 整个目录复制到所用 Agent 的技能目录。
- 通过 CLI 安装（支持 `npx skills` 的环境）：

```bash
npx skills add wtwang1998/skills --skill sar-tfl-review
npx skills add wtwang1998/skills --skill weekly-report
```

使用示例：在支持 `$技能名` 的 Agent 中输入 `Use $sar-tfl-review to review this statistical analysis report against the latest TFL.`，或直接附上报告与 TFL 并说明要核对/生成批注版。`weekly-report` 的完整使用说明见 [`skills/weekly-report/README.md`](skills/weekly-report/README.md)。

## 仓库结构

```text
.
├── LICENSE
├── README.md
└── skills/
    ├── sar-tfl-review/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    └── weekly-report/
        ├── SKILL.md
        ├── README.md
        ├── agents/openai.yaml
        ├── references/
        └── scripts/
```

## 许可证

[MIT](LICENSE)
