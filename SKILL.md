---
name: docuforge-commercializer
version: 1.0.0
display_name: 开源项目产品化助手
display_name_en: DocuForge Commercializer
description: "This skill should be used when the user wants to turn a high-star, permissively-licensed open-source project into a productized, commercially sellable AI application. It provides a reusable productization methodology plus a complete worked example, DocuForge built on microsoft/markitdown, covering product definition, positioning, packaging, pricing, delivery checklist, deployment, user guide, sales-page copy, and a ready-to-deploy HTML landing page. Trigger scenarios include productize this open-source repo, make a commercial product from X, how to package and sell an AI app, find commercially usable projects and turn them into a product, and requests for SaaS pricing, packaging, or landing pages for an open-source-based tool."
description_zh: "把高星宽松许可证的开源项目升级为可直接交付和售卖的成品 AI 应用。提供可复用的产品化方法论，以及基于 microsoft/markitdown 的完整案例 DocuForge，涵盖产品定义、定位、套餐定价、交付清单、部署说明、使用说明、销售页文案与可上线落地页模板。"
description_en: "Turn high-star permissively-licensed open-source projects into productized, sellable AI applications. Provides a reusable productization methodology and a complete worked example, DocuForge built on microsoft/markitdown, with product definition, pricing, delivery, deployment, sales copy, and a deployable landing page template."
agent_created: true
---

# 开源项目产品化 / DocuForge 商业化模板

## Overview

把「高星、宽松许可证的开源项目」升级为「可直接交付和售卖的成品 AI 应用」的方法论与工作模板。内置一个完整范例：以 microsoft/markitdown（MIT，约 201k stars）为核心引擎打造的私有化企业文档知识引擎 DocuForge，含全套商业化文档与可上线销售页。

适用场景：
- 用户想把某个开源项目包装成可售卖产品
- 需要功能套餐、定价、交付清单、部署与使用说明
- 需要一份可上线的 SaaS/AI 产品落地页
- 需要判断某开源许可证能否闭源商用

## 产品化工作流（按顺序执行）

### Step 1 — 选底座项目
用 GitHub 公开 API 拉取候选仓库的实时 stars 与许可证字段；用宽松许可证（MIT / Apache-2.0 / BSD / ISC / MPL / CC0）作为可商用硬门槛。
- 注意：API 的 `license` 为 null 时，务必再读 README / 子目录 LICENSE.txt 核实（anthropics/skills、openai/skills 等即属此类）。
- 警惕伪开源：Dify 为修改版 Apache-2.0（多租户需商授、不得去 LOGO）；n8n 为 Sustainable Use License（禁止转售）。此类不可直接闭源商用。
- 口径与历史结论见 `references/产品化方案.md` 第一节与第十节。

### Step 2 — 定义产品
明确六要素：应用名称、核心定位、目标用户、使用场景、关键功能、交互流程。再补差异化卖点。
- 命名要可检索商标与域名；对外宣传写「基于 X 开源项目构建」，避免暗示官方背书。

### Step 3 — 设计商业化
- 功能套餐：按「能力 + 文档量 + 席位 + 支持」分档，常见为 免费体验 / 专业 / 团队 / 企业私有化 / OEM 白牌。
- 定价：SaaS 版按月/年订阅，私有化版一次性授权 + 年维保，OEM 版高客单 + 渠道。
- 交付清单：镜像/源码、部署编排、API 文档、部署运维手册、用户手册、授权证书、销售工具包。

### Step 4 — 落地物料
- 完整方案文档：参考 `references/产品化方案.md` 的章节结构（定位→用户→场景→功能→流程→卖点→套餐→定价→交付→部署→使用→销售文案→合规）。
- 销售页：以 `assets/销售页模板.html` 为骨架，替换品牌名、文案、价格、CTA 邮箱与配色。该模板含：Hero、痛点、能力、流程、竞品对比、定价（月付/年付切换）、FAQ、CTA、响应式与滚动动效。
- 上线前必须替换模板中的 `@docuforge.example` 占位邮箱为真实邮箱。

### Step 5 — 合规校验
逐项确认：模型权重许可（默认捆绑 Qwen Apache-2.0 / DeepSeek，捆绑 Llama 需遵守 Meta 条款）、OCR/图片描述/语音转录的在线服务依赖、依赖组件 SBOM、商标检索、授权证书范围。详见 `references/产品化方案.md` 第十节。

## Resources

### references/
- `产品化方案.md` — DocuForge 完整商业化方案（十节），含 GitHub 筛选结论、许可证避坑、套餐定价、部署命令、使用说明、销售文案与合规清单。在需要方法论细节或范例时加载。

### assets/
- `销售页模板.html` — 可直接部署的落地页模板（暖黑 + 熔橙编辑式风格）。制作新销售页时复制并改写，勿从零开始。
