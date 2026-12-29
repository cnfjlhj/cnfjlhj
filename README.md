# Haijian Lu · 睡小觉

I'm a PhD student at Xidian University. I study how AI agents learn while searching for solutions to mathematical problems.

**What should an agent keep from a search?** In FormalEvolve we kept several ways to state a theorem. In PAST we started keeping earlier versions of the agent itself.

### Research

**[FormalEvolve](https://github.com/cnfjlhj/formalevolve) · EMNLP 2026**

A theorem prover can get stuck on one Lean statement and find a proof for another that expresses the same mathematics. We search for alternative formulations and give the prover a fixed budget to try them. [Paper](https://aclanthology.org/2026.findings-emnlp.317/) · [Try it with a mock generator](https://github.com/cnfjlhj/formalevolve#offline-smoke-test)

**[PAST](https://github.com/cnfjlhj/PAST) · ICLR 2027**

What would an earlier policy try if it could see the solutions we found after we stopped training it? PAST restores that policy and its optimizer, then lets it learn from fresh attempts. [Two-minute tour](https://cnfjlhj.github.io/PAST/#video-overview) · [Results](https://cnfjlhj.github.io/PAST/#results) · [CPU example](https://github.com/cnfjlhj/PAST#try-the-selector-on-cpu)

### 我自己又学到了什么？

读论文时，AI 可以很快把一张表讲明白。我更在意的是，合上那份解释，下次遇到类似的实验，我能不能自己看出比较哪里不公平。

我把平时怎么读、怎么写、怎么跟 Agent 分工，写进了[《我在日常是如何与 AI 协作的？》](https://github.com/cnfjlhj/ai-collab-playbook/blob/main/docs/phd-ai-collab.md)。几件经常用得上的工具也拆出来了。

- 读论文 → [按方向筛选和精读](https://github.com/cnfjlhj/research-intel) · [用幕布整理笔记](https://github.com/cnfjlhj/cli-anything-mubu)
- 写论文 → [对照原稿改掉套话](https://github.com/cnfjlhj/writing-anti-ai) · [投稿前检查论据](https://github.com/cnfjlhj/paper-review-pipeline)
- 做完一件事 → [回看当天的对话](https://github.com/cnfjlhj/agent-daily-review) · [想想下次会改哪个判断](https://github.com/cnfjlhj/completion-learn)

[个人博客](https://cnfjlhj-blog.pages.dev/) · [随笔《Human Finds a Way》](https://github.com/cnfjlhj/human-finds-a-way) · [AI 协作手册与工具目录](https://github.com/cnfjlhj/ai-collab-playbook)
