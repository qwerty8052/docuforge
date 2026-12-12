# DocuForge 文档熔炉

> 让每一份文档，都能开口回答你的问题。

**DocuForge** 是一个可私有化部署的企业文档知识引擎：把 PDF、Word、Excel、PPT、扫描件等任意格式文档，熔炼成可问答、可溯源的知识库。解析、向量化、推理全程在本地完成，数据不出内网，零 API 调用费。

本项目是「**开源项目产品化方法论**」的完整示范案例——以 [microsoft/markitdown](https://github.com/microsoft/markitdown)（MIT，约 201k stars）为核心引擎，演示如何把一个成熟开源库，升级为可直接交付、可售卖的成品 AI 应用。

## 核心能力

- **20+ 格式摄取** — PDF / Word / Excel / PPT / 图片 / 音频 / 邮件 / ZIP / EPUB / 网页，基于 markitdown 引擎
- **转换质量可视化** — 入库前预览并校对 Markdown，保留标题层级与表格结构
- **语义检索** — 智能切片 + 本地向量化，跨文档语义问答
- **答案可溯源** — 每句答案标注来源文档与页码，点击直达原文
- **私有化部署** — Docker 一条命令启动，全栈 MIT / Apache-2.0，可闭源、可 OEM
- **开放集成** — REST API、角色权限、SSO / 企微 / 飞书（企业版）

## 技术栈（全部宽松许可，商用无忧）

| 组件 | 许可 | 用途 |
|---|---|---|
| [markitdown](https://github.com/microsoft/markitdown) | MIT | 多格式转 Markdown |
| [Ollama](https://github.com/ollama/ollama) | MIT | 本地模型运行时 |
| [llama_index](https://github.com/run-llama/llama_index) | MIT | 切片 / 索引 / RAG 编排 |
| [Chroma](https://github.com/chroma-core/chroma) / [Milvus](https://github.com/milvus-io/milvus) | Apache-2.0 | 向量存储 |
| [Next.js](https://github.com/vercel/next.js) / [Vue](https://github.com/vuejs/core) | MIT | 前端 |

> 为什么不用 Dify / n8n？Dify 的开源许可对多租户运营附加商业授权条件，n8n 采用 Sustainable Use License 限制转售。本方案全栈 MIT / Apache-2.0，授权链条干净。

## 仓库内容

| 文件 | 说明 |
|---|---|
| `产品化方案.md` | 从开源引擎到成品应用的完整商业化方案：定位、用户、场景、功能、流程、卖点、套餐定价、交付清单、部署说明、使用说明、销售页文案、合规清单 |
| `销售页.html` | 可直接部署的落地页（暖黑 + 熔橙编辑式风格，含月付/年付切换、FAQ、响应式） |
| `SKILL.md` | 配套 WorkBuddy 技能元信息（开源项目产品化助手） |

## 商业化速览

| 版本 | 价格 | 定位 |
|---|---|---|
| 免费体验版 | ¥0 | 14 天，100 文档，获客 |
| 专业版 Pro | ¥299/月 | 中小团队主力款 |
| 团队版 Team | ¥899/月 | 含 API、10 席位 |
| 企业私有化版 | ¥19,800 授权 + ¥5,000/年维保 | 数据不出内网 |
| OEM 白牌版 | ¥98,000 起 | 源码授权、品牌替换 |

## 快速开始

```bash
# 1. 配置环境变量
cp .env.example .env

# 2. 一键启动（需 Docker 24+）
bash deploy.sh up

# 3. 拉取本地模型
docker exec -it docuforge-ollama ollama pull qwen2.5:7b
docker exec -it docuforge-ollama ollama pull bge-m3

# 4. 访问 http://localhost:8080
```

> 注：本仓库当前发布的是**产品化方案与商业化物料**（文档 + 销售页 + 技能）。完整应用镜像与部署脚本为商业版交付物，详见 `产品化方案.md` 第六、七节。

## 许可与声明

- 本仓库文档与物料采用 **MIT License**，可自由使用、修改、分发。
- DocuForge 核心引擎基于 Microsoft 开源项目 markitdown 构建；本项目与 Microsoft 无隶属或背书关系。
- 捆绑模型需遵守各自许可：默认推荐 Qwen（Apache-2.0）、DeepSeek 等宽松许可模型；Llama 系列需遵守 Meta 许可条款。
- 正式商用前请完成商标检索与依赖许可证清单（SBOM）核对，详见方案第十节。

## 作者

独立开发者 · qwerty8052 — [GitHub](https://github.com/qwerty8052)
