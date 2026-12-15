# 学术论文写作原理

把一次真实的课程论文辅导过程，抽象成可复用的写作原理。**只有方法，没有具体论文的内容。**

> **新手先看 → [USAGE.md](USAGE.md)**：三种使用入口、概念速查表、常见问题。

## 内容

| 文件 | 讲什么 |
|---|---|
| [USAGE.md](USAGE.md) | 使用说明：三种入口、概念速查、FAQ |
| [SKILL.md](SKILL.md) | 总入口：七步流程 + 三条底线 |
| [01-constraint-extraction](references/01-constraint-extraction.md) | 把作业要求翻译成可检查的硬约束清单 |
| [02-topic-selection](references/02-topic-selection.md) | 用小切口咬住材料内部的矛盾 |
| [03-launch-principle](references/03-launch-principle.md) | 发布会原则九条：只强化优势，不写过程 |
| [04-evidence-discipline](references/04-evidence-discipline.md) | 引证要么可核验，要么删掉 |
| [05-argument-architecture](references/05-argument-architecture.md) | 每段承担明确职责，含"排除替代解释" |
| [06-defensive-writing-audit](references/06-defensive-writing-audit.md) | 逐处指出防御性写作，最小改动 |
| [07-deliverable-engineering](references/07-deliverable-engineering.md) | 在不改动模板抬头的前提下安全落笔 |
| [08-ai-tell-removal](references/08-ai-tell-removal.md) | 去掉 AI 腔：匀称排比、套话、空转，与减字数同向 |
| [09-reading-detection-reports](references/09-reading-detection-reports.md) | 读查重与 AIGC 报告：把总百分比拆回到句子 |
| [10-launch-vs-ai-voice](references/10-launch-vs-ai-voice.md) | 发布会原则与去 AI 腔的分层：03 管立场，08 管节奏 |

## 案例

[`cases/`](cases/) 下是五次真实交付的完整记录，只有动作与判据，不含论文内容。

| 案例 | 改了几处 | 保留了几处 |
|---|---|---|
| [A：以实物为尺子](cases/A-object-as-ruler.md) | 5 | 5 |
| [B：程序史](cases/B-procedure-history.md) | 3（共 24 字） | 4 |
| [C：按发布会原则写完被检测判红](cases/C-launch-then-detected.md) | 全部句法层 | 论证骨架未动 |
| [D：一份正文两份抬头](cases/D-two-headers-one-body.md) | 不涉及改文 | 正文两版完全一致 |
| [E：反着判红区间改](cases/E-reverse-zone-rewrite.md) | 2 处（中后部两段） | 前部 0% 一字未动；复测 51.8% → 0.0% |

前两份案例指向同一件事：**"看着像防御性写作"的句子，有一半其实是论据。** 机械删"只/只能"会把文章拆掉。

案例 C 指向另一件事：**按发布会原则写出来的漂亮短句，正好是去 AI 腔那一节的头号特征。** 两节作用在不同层级，必须分两遍做。

案例 D 处理第三类问题：**"抬头填好"与"抬头不动"同时被要求时，交两个文件。**

案例 E 处理第四类问题：**报告的分区值用来圈定改动边界，不是用来算总分。** 前部 0% 就一字不动，只改中后部被标红的两段。

## 三条底线

1. **抬头零改动** —— 机构模板的固定部分一个字都不动
2. **引证可核验** —— 核不了的删掉，不用"大概""可能"
3. **不替代作者** —— 产出骨架与判据，成稿由作者本人重写并承担

## 适用

- 期末论文、课程论文、小论文、读书报告
- 已有稿件的防御性写作审计
- 引证核验与降级处理
- 在固定模板中交付成稿

## 不适用

- 需要实验设计、数据采集的实证研究（本 skill 只管写作侧）
- 文学创作、散文、抒情文本

## 用法

按 `SKILL.md` 的七步顺序，每步只读对应的一份文件。不要一次全读。

三种入口：
- **从零写** → 七步全走
- **体检旧稿** → 只走第 4 步（证据）和第 6 步（自审）
- **只要题目** → 只走第 2 步
- **跑完检测** → 先读 09 判断报告，再按 08 改，两节冲突时看 10

## 关于作者

把作者当有判断力的合作者：缺材料就直说缺什么，发现自己的错误主动报出并修掉；真实弱点明确告知，但不写进正文。两件事分开做。

> 若作业或机构明令禁止 AI 生成内容，遵守该规定高于本 skill 的任何写作技巧。

---

## 支持作者

如果这些文档帮你省了时间，欢迎请作者吃顿饭。

<img src="assets/reward-qr.jpg" alt="赞赏码" width="280">

赞赏纯属自愿，所有内容可自由使用、修改、分发。

## 许可与版本

- 许可证：[MIT](LICENSE) —— 可自由使用、修改、分发，保留版权声明即可
- 更新日志：[CHANGELOG.md](CHANGELOG.md)
- 当前版本：v1.5.1
