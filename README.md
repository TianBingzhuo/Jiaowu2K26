# University2K26 · 如果只剩一张课表

一门必修课换了时间。你只剩一张排得开的课表。此时，你想先知道自己还能上哪节课，还是先看到一句「无法比较」？

University2K26 探索学生选课、课程冲突和决策解释。项目把学期想成一个赛季。选课时要考虑眼前的时间冲突，也要看一项选择会怎样影响接下来的安排。

**[查看原型与开发记录](https://github.com/TianBingzhuo/Jiaowu2K26/pull/2)** · [课程计划逻辑](https://github.com/TianBingzhuo/Jiaowu2K26/blob/bdb37764b2ddadc628238bb8a68e111b133fad44/app/crates/domain/src/lib.rs#L807-L811) · [早期设计与任务档案](https://github.com/TianBingzhuo/Jiaowu2K26/blob/d4e0f82309618918efb6e7e253c651a9c081dea9/README.md)

## 从一道选课题开始

假设周二下午有光学必修课。实验课有三个班，分别在周二、周三和周四的同一时段。选一个实验班就够了。

| 你还需要留出的时间 | 可选实验班 | 界面可以怎样解释 |
|---|---|---|
| 无 | 周三、周四 | 比较两个班，周二与光学课冲突 |
| 周四 | 周三 | 给出唯一可行方案 |
| 周三和周四 | 无 | 说明每个班被排除的理由，标出放开一个时段的影响 |

这是为本文设计的虚构例子。上面链接的 Rust 版本在可比较方案少于两个时返回错误。把无解、唯一解和多个解分开呈现，是值得检验的设计建议。这个片段无法单独说明其他界面和求解路径的实际表现。

## 现在可以看什么

- **早期设计**　7 月留下的 GATE-1、P0-00 和分工清单是历史计划。沿上面的档案链接可以看到当时的完整说明。
- **开发原型**　[草稿 PR #2](https://github.com/TianBingzhuo/Jiaowu2K26/pull/2) 提供不同角色的工作区、课程探索和学业记录核对等实现材料。阅读依据是提交 `bdb3776`。开发分支与默认分支分开，仍处于原型阶段。
- **使用范围**　本文展示设计思路和代码阅读入口。这里没有学校正式教务服务或实际选课操作。讨论课表时，请使用虚构课程与身份。

## 维护与贡献

维护者个人可投入的时间有限，会借助 AI 工具按需维护和重构。欢迎提交有助于项目的建议、测试和小范围改进。请遵循目标分支的 [贡献指南](CONTRIBUTING.md)，使用虚构数据。PR 的审阅和合并按现行协作流程进行，安全问题请按 [安全说明](SECURITY.md) 私下报告。回复和发布没有固定时间，也无法保证每个 PR 都会合并。

## What if only one timetable works?

University2K26 explores how students can understand the consequences of a course choice. Imagine a required optics class on Tuesday and three lab sections scheduled at the same hour on Tuesday, Wednesday and Thursday. Keep Thursday free and only Wednesday works. Keep Wednesday free as well and the reason for each conflict becomes the most useful thing to show.

The [comparison code at the reviewed revision](https://github.com/TianBingzhuo/Jiaowu2K26/blob/bdb37764b2ddadc628238bb8a68e111b133fad44/app/crates/domain/src/lib.rs#L807-L811) requires at least two plans. Distinguishing zero, one and multiple solutions is a design question illustrated here with fictional classes.

The [draft implementation](https://github.com/TianBingzhuo/Jiaowu2K26/pull/2) includes role-specific views, course exploration and academic record review. The [July plan](https://github.com/TianBingzhuo/Jiaowu2K26/blob/d4e0f82309618918efb6e7e253c651a9c081dea9/README.md) preserves the original design context. This documentation update leaves the application, website and draft pull request unchanged.

## Maintenance and contributions

The maintainer has limited time and uses AI tools for maintenance and occasional refactoring. Suggestions, tests and focused improvements are welcome. Follow the target branch’s [contribution guide](CONTRIBUTING.md) and use fictional data. Review and merge decisions follow that branch’s process. Report security concerns privately as described in the [security policy](SECURITY.md). There is no fixed review or release schedule, and not every pull request can be merged.
