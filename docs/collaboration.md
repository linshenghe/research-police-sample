# Collaboration Guide

本项目用于协作研究“以警察为样本可以做什么研究”，当前重点是大规模文献阅读、问题地图、变量整理和研究设计。

## 基本原则

- 不直接把敏感原始数据、内部资料、个人可识别信息上传到仓库。
- 文献阅读记录要可追溯：写清作者、年份、题名、期刊或来源、DOI/URL。
- 事实、判断和想法分开写；不确定的判断要标明“不确定”或“待核实”。
- 重要改动通过 Pull Request 合并，避免直接改 `main`。

## 分支命名

建议使用：

- `notes/<name>-<topic>`：个人或主题笔记。
- `literature/<topic>`：文献矩阵、检索式、核心文献清单。
- `draft/<topic>`：研究设计或论文草稿。
- `fix/<short-description>`：小修正。

示例：

- `notes-hong-police-stress`
- `literature-digital-policing`
- `draft-organizational-justice`

## 文献阅读流程

1. 先把检索式写入 `literature/search-queries.md`。
2. 核心文献写入 `literature/core-papers.md`。
3. 结构化信息写入 `literature/literature-matrix.csv`。
4. 主题性思考写入 `notes/topic-*.md`。
5. 可发展成论文的问题写入 `docs/research-questions.md`。

每篇文献建议记录：

- 完整引用。
- 研究问题。
- 理论框架。
- 样本和数据。
- 关键变量与量表。
- 方法。
- 主要发现。
- 局限。
- 对本项目的启发。

## Pull Request 约定

PR 标题建议简短说明改动：

- `Add police stress literature notes`
- `Update digital policing search queries`
- `Draft organizational justice research idea`

PR 描述至少写：

- 改了什么。
- 为什么改。
- 是否新增文献、变量、方法或研究问题。
- 是否有待确认内容。

## 文件边界

- `docs/`: 研究范围、协作规则、研究问题和伦理边界。
- `plans/`: 阶段计划和任务安排。
- `literature/`: 检索式、文献清单、文献矩阵和引用文件。
- `notes/`: 主题笔记、方法笔记和读后想法。
- `data/`: 只放数据说明、变量字典、模拟数据或公开数据链接。

不要上传：

- 可识别个人身份的数据。
- 未授权的内部资料。
- 涉密或敏感原始数据。
- 本地账号、token、cookie、密钥或私有连接信息。

## 冲突处理

- 同一主题多人阅读时，优先在不同文件或不同分支中工作。
- 合并前先看 diff，避免覆盖他人笔记。
- 对研究判断有分歧时，把不同解释都保留，并标注证据来源。

