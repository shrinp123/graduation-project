# 🛡️ 基于大语言模型的信创软件漏洞挖掘系统

> **Graduation Project: Vulnerability Mining System for Information Technology Application Innovation Software Based on Large Language Models**

本系统是一个智能化的代码安全分析平台，结合 **代码属性图 (CPG)** 与 **多模型 LLM 并发审计** 技术，实现对多语言源代码的自动化漏洞检测与可视化分析。

---

##  目录结构

```
graduation-project/
├── grad-backend/          # 后端 API 服务 (FastAPI)
│   ├── routers/           # API 路由定义
│   ├── services/          # 核心业务逻辑 (CPG, LLM, 数据流)
│   ├── models/            # 数据库模型
│   ├── llm_module/        # 大模型客户端集成
│   └── requirements.txt   # Python 依赖
│
├── grad-ui/               # 前端可视化界面 (Vue 3)
│   ├── src/pages/         # 页面视图
│   ├── src/components/    # 复用组件 (图谱渲染等)
│   ├── src/api/           # Axios 请求封装
│   └── package.json       # Node.js 依赖
│
└── README.md              # 项目说明文档
```

---

##  快速开始

### 后端启动 (grad-backend)

1. **环境要求**
   - Python 3.10+
   - MySQL 8.0+ (或 SQLite)
   - Joern CLI (用于 CPG 生成)

2. **安装依赖**
   ```bash
   cd grad-backend
   pip install -r requirements.txt
   ```

3. **配置环境变量**
   复制 `.env.example` 为 `.env` 并填写数据库及 LLM API Key。

4. **启动服务**
   ```bash
   python main.py
   ```
   服务默认运行在 `http://localhost:8000`，API 文档：`http://localhost:8000/docs`

---

### 前端启动 (grad-ui)

1. **环境要求**
   - Node.js 16+
   - npm / yarn

2. **安装依赖**
   ```bash
   cd grad-ui
   npm install
   ```

3. **启动开发服务器**
   ```bash
   npm run dev
   ```
   页面默认运行在 `http://localhost:5173`

4. **构建生产版本**
   ```bash
   npm run build
   ```

---

## ️ 技术栈

| 模块 | 技术选型 |
| :--- | :--- |
| **后端** | FastAPI + Uvicorn, SQLAlchemy, PyMySQL, Joern (CPG) |
| **前端** | Vue 3 (Composition API), TypeScript, Vite, Element Plus |
| **AI 集成** | httpx (Async), OpenAI/GLM/DeepSeek API, 多模型投票机制 |
| **可视化** | Cytoscape.js (代码属性图与数据流图谱渲染) |
| **状态管理** | Pinia (前端), JWT + Passlib (后端认证) |

---

## 📸 核心功能

- **智能分析中心**: 支持多语言代码上传与自动化审计流水线
- **CPG 图谱生成**: 基于 Joern 引擎构建代码属性图，精准识别关键点
- **多模型并发审计**: 集成多个 LLM 模型进行漏洞分析，采用多数决投票机制
- **数据流追踪**: 动态展示 Source 到 Sink 的污点传播路径
- **报告管理**: 在线查看与导出 Markdown/PDF 格式的漏洞审计报告
- **可视化仪表盘**: 直观的漏洞统计、风险等级分布与历史趋势分析

---

## 📝 项目说明

本系统旨在解决传统静态分析工具误报率高、语义理解能力弱的问题。通过结合代码属性图的精准结构表达与大语言模型的深层语义理解，实现对信创软件源代码的高效、准确漏洞挖掘。

**指导教师**: 白杨

---

##  许可证

本项目仅供学术研究与毕业设计使用。
