# 更新日志

本项目的所有重要变更都记录在此文件。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

暂无计划中的变更。

## [1.1.0] - 2026-12-03

### 新增

- `USAGE.md`：使用说明。三种入口（从零写作 / 体检旧稿 / 只要题目）、
  十个核心概念速查表、三条底线详解、五个常见问题。
- `assets/reward-qr.jpg`：作者赞赏码。
- `LICENSE`：MIT 许可证。
- `CHANGELOG.md`：本文件。

### 变更

- `README.md`：增加使用说明入口与赞赏入口；用法一节补充三种入口说明。
- `SKILL.md`：开头增加 `USAGE.md` 指引；文末增加支持作者一节。

### 说明

- 内容层面无改动，仅完善文档导引与项目元信息。

## [1.0.0] - 2026-12-03

### 新增

首个版本。把一次课程论文辅导过程抽象为可复用的写作方法论，
只含写作原理，不含任何具体论文的论断、引文或结论。

七个阶段：

- `references/01-constraint-extraction.md` —— 把作业要求翻译成硬约束清单
  （数量 / 体例 / 材料 / 形式四类）
- `references/02-topic-selection.md` —— 用材料内部矛盾立论，
  不用"研究不足"立论；切口的三个标准：可定位、可辩驳、可收束
- `references/03-launch-principle.md` —— 发布会原则九条：
  只强化优势、不写过程、禁止自我削弱、换赛道而非硬碰
- `references/04-evidence-discipline.md` —— 引证可核验或删除；
  定位方式按材料类型选择（古典文献用卷章节号，现代著作用页码）
- `references/05-argument-architecture.md` —— 每段承担明确论证职责，
  必含"排除替代解释"一节
- `references/06-defensive-writing-audit.md` —— 防御性写作逐处指出，
  最小改动，保留作者用词习惯
- `references/07-deliverable-engineering.md` —— 在不改动模板抬头的前提下
  安全落笔，含字节级验证与尾注完整性检查

三条底线：抬头零改动、引证可核验、不替代作者。

---

## 版本号说明

- **主版本号**：方法论结构发生不兼容调整（如七步流程增减、底线变更）
- **次版本号**：新增文档、新增章节、扩充说明
- **修订号**：措辞修正、错别字、链接修复、示例通用化
