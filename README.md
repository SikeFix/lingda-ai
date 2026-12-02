<div align="center">
  <img src="./assets/logo.png" alt="灵答 LingDa Logo" width="88" height="88" />
  <h1>灵答 · LingDa</h1>
  <p><strong>面向成长型与中大型企业的 AI 智能客服与业务 Agent 平台</strong></p>
  <p>
    一行接入多语言可放大网页浮窗 · 知识库混合检索（RAG） · MCP / OpenAPI 业务直连 · 人工坐席全端协同 · 支持 BYOK 与私有化部署
  </p>

  <p>
    <a href="https://kf.keorigin.com/"><img src="https://img.shields.io/badge/在线体验-kf.keorigin.com-2563EB?style=for-the-badge" alt="官网体验" /></a>
    <a href="https://kf.keorigin.com/docs"><img src="https://img.shields.io/badge/开发者文档-Docs-0F172A?style=for-the-badge" alt="接入文档" /></a>
    <a href="#官方用户交流群keo软件-qq群-1062413317"><img src="https://img.shields.io/badge/QQ用户群-1062413317-0EA5E9?style=for-the-badge" alt="QQ用户群 1062413317" /></a>
    <a href="https://github.com/SikeFix/lingda-ai/issues"><img src="https://img.shields.io/badge/反馈与建议-Issues-10B981?style=for-the-badge" alt="建议与反馈" /></a>
  </p>

  <p>
    <strong>简体中文</strong> · <a href="./README.en.md">English</a>
  </p>
</div>

---

> **欢迎使用灵答 LingDa！**
> 本仓库为 **灵答 LingDa 官方产品介绍与用户交流主页**（**不提供产品源码**），用于展示平台核心功能、版本方案、快速接入方式，并欢迎广大个人开发者、独立站站长与企业团队免费注册试用或提交产品建议。

<div align="center">
  <img src="./assets/home-hero.png" alt="灵答 LingDa 官网与企业级智能客服交互演示" width="100%" />
</div>

## ✨ 为什么选择灵答 LingDa？

传统客服系统往往只是“静态问答机器人”，无法读取订单、会员或工单等真实业务数据。**灵答 LingDa** 将大模型能力与标准开放协议结合，打造真正能理解知识、调用业务接口并与人工坐席默契协作的企业级 AI 客服中台：

- **🌐 5 语言全端自适应浮窗 SDK**：极简引入一行异步脚本即可上线，支持 **简体中文 / 繁體中文 / English / 日本語 / 한국어** 自动识别与切换；支持 **440px / 780px 宽屏放大**、**PC/移动端长按自由拖拽停靠**、图片/截图粘贴发送与访客服务满意度评价（CSAT）。
- **📚 混合检索企业知识库（RAG）**：支持 PDF、Word、Markdown 批量解析、官网网页自动抓取与 FAQ 录入；结合向量语义检索（pgvector）与关键词双路召回，输出附带来源依据、严谨可控的专业回答。
- **🔌 业务接口直连（MCP & OpenAPI 3.0）**：支持远程 MCP Server（Streamable HTTP）与 OpenAPI 3.0 文档自动解析，让 AI 客服直接查询订单、核验会员权益、登记客户档案或创建售后工单。
- **🧩 Agent Skills 标准化流程编排**：按照规范沉淀退换货、报价审批、线索留资等服务 SOP，按需加载上下文，既保证执行合规又显著节省推理成本。
- **🤝 人机协同工作台与移动端适配**：当遇疑难咨询或访客要求人工时无缝流转至人工队列，支持桌面端与 **手机竖屏原生卡片适配** 的客服工作台、AI 回复草稿辅助、AI 对话摘要、SLA 工单追踪、CRM 名录导出与定期智能归档清理。
- **🛡️ 企业级安全与多租户架构**：团队级全链路数据隔离、API Key 与凭据 `AES-256-GCM` 密文存储、内网 SSRF 拦截、服务端 `HMAC-SHA256` 访客身份验签、IP/会话防滥用保护，以及完整飞书 / 钉钉 / 企业微信 / Webhook 实时告警。
- **🔑 开放模型生态（BYOK）与私有化交付**：开箱即用主流大模型（DeepSeek、通义千问、智谱 GLM、Kimi、OpenAI、Claude、Gemini 等），更支持绑定企业自有 API Key（对话 **不扣减** 平台套餐额度）及 Docker / Kubernetes 整套私有化部署。

<div align="center">
  <img src="./assets/widget-demo.png" alt="灵答 LingDa 多语言网页客服浮窗实际效果" width="100%" />
</div>

---

## 🚀 三步快速上手试用

1. **创建免费团队**：访问 [**灵答官方网站 kf.keorigin.com**](https://kf.keorigin.com/) 登录注册，几秒即可免费创建您的团队与客服项目（个人及中小团队 **免费版开箱可用**）。
2. **配置知识与能力**：上传产品文档、录入 FAQ，或绑定您的远程 MCP / OpenAPI 接口与企业微信 / 飞书群告警通知，还可通过平台内置的 **AI 配置助手** 快速生成人设与接入方案。
3. **上线浮窗或独立聊天页**：在控制台「渠道」复制一行接入代码粘贴到官网页面即可立即对外提供 7×24 智能客服接待。

---

## 📦 版本方案一览

| 方案 | 适用场景 | 核心亮点 | 入口 |
| :--- | :--- | :--- | :--- |
| **免费版** | 个人开发者 / 独立站点 | 1 个独立项目 · 每月 30 万平台 Token · 支持 5 语言浮窗 · 混合知识库 · CRM 线索 · 支持 BYOK 自有 Key | [立即免费体验](https://kf.keorigin.com/) |
| **专业版** | 成长型产品与 SaaS 团队 | 10 个项目 · 每月 500 万 Token · 远程 MCP & OpenAPI · Agent Skills · 人工协同工作台 · 飞书/钉钉/企微告警 | [查看详情](https://kf.keorigin.com/#pricing) |
| **企业版** | 多业务线中大型团队 | 100 个项目 · 每月 3,000 万 Token · 高级多租户协同与专票支持 · 优先工单响应 | [查看详情](https://kf.keorigin.com/#pricing) |
| **企业定制版** | 金融 / 政企 / 高安全需求 | Docker / K8s 私有化整套交付 · 内网 vLLM / Ollama 模型接入 · 深度 ERP/CRM 集成 · 专属架构师 SLA | [预约演示](https://kf.keorigin.com/) |

> **说明**：当您在团队设置中绑定自有大模型 API Key（BYOK）并切换客服模型后，日常对话产生的消耗直接由您的模型账户结算，**不会扣除灵答平台套餐额度**。

---

## 🔗 官方入口与反馈

- **产品官网 & 在线工作台**：[https://kf.keorigin.com/](https://kf.keorigin.com/)
- **接入指南与协议文档**：[https://kf.keorigin.com/docs](https://kf.keorigin.com/docs)
- **功能需求与问题反馈**：欢迎在本仓库提交 [GitHub Issue](https://github.com/SikeFix/lingda-ai/issues)，或直接点击官网右下角「灵答官方智能客服」实时联系我们！

## 官方用户交流群（Keo软件 · QQ群 1062413317）

欢迎加入科原基算官方 QQ 用户交流群 **1062413317**（群名：**Keo软件**，科原旗下全部软件与服务通用）：

<div align="center">
  <img src="./assets/keo-qq-group.jpg" alt="Keo软件 官方 QQ 用户群 1062413317 二维码" width="240" />
</div>

---

<p align="center">
  © 2026 重庆科原基算信息科技有限公司 · 灵答 LingDa. All rights reserved.
</p>
