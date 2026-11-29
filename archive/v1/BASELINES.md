# 基线核查

| 对照 | 当前状态 |
|---|---|
| 直接随机任务 | 固定条件下相同独立评估目标。当前最强 |
| 自适应直接任务 | 从相同实际任务池重放 Fisher 选题 |
| 静态评分 | 相同自然首答，独立评审不见命题答案，另做提供命题的对照 |
| 随机反事实 | 同首答和同候选，第二轮另有同筛选池随机 |
| 动态面试 | 共享候选的盲选问适配。24 段中 23 个相关回复严格正确 |
| TRACE、FACT-E | 核查原文与算法。当前没有完整复跑原模型过程评价或原因果干预流水线 |
| ATLAS | 386 个公开 HellaSwag 结果的原生指标重新聚合。共同任务轨道是 Fisher 适配 |
| B3IT、BSA | B3IT 作者公开的真实输出变化重新复算；BSA 做了简化二值监测重放。性能不能外推到真实能力退化 |

[TRACE](https://proceedings.mlr.press/v306/kim26bw.html) · [ATLAS](https://proceedings.mlr.press/v306/li26fx.html) · [FACT-E](https://aclanthology.org/2026.findings-acl.1014/) · [LLM-as-an-Interviewer](https://aclanthology.org/2025.findings-acl.1357/) · [B3IT](https://proceedings.mlr.press/v306/chauvin26a.html) · [BSA](https://proceedings.iclr.cc/paper_files/paper/2025/file/7af140f516c9f57050f7359bf53bc8f0-Paper-Conference.pdf)
