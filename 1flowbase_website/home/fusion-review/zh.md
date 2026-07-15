---
scene: fusion-review
lang: zh
order: 20
eyebrow: 多模型评审
title: 把多个模型组成一个评审团。
description: 将高价值任务分发给能力侧重点不同的模型，保留每个分支的判断，再由综合模型把共识、冲突与盲点整理成一个最终回答。
highlights:
  - 给不同模型分配不同评审角色
  - 分支结果完整保留，不被最终回答掩盖
  - 整个工作流仍发布成一个普通模型端点
detailUrl: https://github.com/taichuy/1flowbase/wiki/Fusion-Style-Workflow-CN
detailLabel: 阅读完整 Fusion 工作流教程
enabled: true
images:
  - src: ./assets/workflow-canvas.png
    alt: 1flowbase 中的 Fusion 风格多模型工作流画布
    caption: 在一张画布中组合分支评审与结果综合
  - src: ./assets/tool-registration.png
    alt: 挂载多个分支模型的 Fusion 工具配置
    caption: 配置多模型评审工具
  - src: ./assets/run-log.png
    alt: 展示 Fusion 评审分支与 Token 的执行日志
    caption: 在一条执行轨迹中比较每个分支
---
