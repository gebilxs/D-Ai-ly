---
title: "PyTorch陈年Bug被揪出！六所高校狂测850万组输入，开源修复方案"
date: 2026-12-26
source: "智源社区"
source_id: baai
url: "https://hub.baai.ac.cn/view/61102"
summary: "耶鲁大学杨禛等多校研究团队发现，PyTorch中KL散度计算存在严重数值不稳定性：不仅可出现负值（理论上非负），且GPU结果比真实值大出约11倍，CPU与GPU结果不一致。此前社区普遍归因为浮点误差并建议截断至0，但该研究指出问题远超简单误差——涉及底层实现缺陷与硬件相关偏差，负值仅为表象，实际存在系统性数值失真，亟需框架层修复。"
tags:
  - AI
article_id: b06aeaa22d7e3ee1
---

本页为资讯索引，完整报道请阅读原文。
