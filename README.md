# Idea2PRD - 从想法到产品蓝图

> 使用 AI 将自然语言想法转化为用户故事和可视化产品蓝图，支持优先级管理、多格式导出和中英双语

## ✨ 核心功能

### 💡 Idea → Story → Blueprint 工作流
三步将模糊的想法转化为可执行的产品蓝图：
1. **Idea（想法输入）** — 用自然语言描述你的产品想法
2. **Story（用户故事）** — AI 自动分析需求，提取角色和功能，生成用户故事
3. **Blueprint（产品蓝图）** — 生成可视化蓝图，包含优先级、模块分组和技术说明

### 🔍 AI 需求澄清
AI 分析你的需求描述，自动提取：
- 关键角色（标注置信度：高/中/低）
- 核心功能点
- 标准格式的用户故事（As a... I want... So that...）

### 🎨 产品蓝图编辑器
基于 React Flow 的可视化蓝图编辑器：
- 🟢 P0（MVP 核心功能）
- 🟡 P1（重要功能）
- 🔵 P2（增强功能）
- ⚪ P3（未来规划）
- 📝 便签注释支持
- 📦 模块/阶段/层级分组
- 🔗 用户故事 ↔ 蓝图节点双向关联

### 📥 多格式导出
- **n8n 工作流** — 直接导入 n8n 运行
- **JSON** — 完整蓝图数据
- **Markdown** — 产品文档
- 支持按优先级筛选导出

### 🔄 版本管理
- 自动保存每个版本（v1, v2, v3...）
- 选择任意两个版本进行对比
- 高亮显示新增、修改、删除的节点

### 📋 行业模板
6 个预置模板，一键填充到工作台：
- 🛒 电商系统
- 🎓 在线教育
- 💬 社交应用
- 🏢 SaaS 工具
- 💳 支付订阅
- 🤖 AI 助手

### 🌍 中英双语
完整的中英文界面和 AI 生成支持，自动检测输入语言

## 🏗️ 技术栈

- **Next.js 16** — 全栈框架
- **TypeScript** — 类型安全
- **Supabase** — 数据库 + 认证
- **OpenRouter** — AI API（Claude 3.5 Sonnet）
- **React Flow** — 蓝图可视化
- **shadcn/ui** — UI 组件库
- **jsondiffpatch** — 版本对比

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/yourusername/idea2prd.git
cd idea2prd
```

### 2. 安装依赖
```bash
pnpm install
```

### 3. 配置环境变量
复制 `.env.local.example` 为 `.env.local`：

```env
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
NEXT_PUBLIC_OPENROUTER_API_KEY=your-openrouter-key
```

### 4. 设置 Supabase
在 Supabase SQL Editor 执行 `docs/supabase-setup.sql`

### 5. 启动开发服务器
```bash
pnpm dev
```

访问 http://localhost:3000

详细部署指南请查看 [DEPLOYMENT.md](./docs/DEPLOYMENT.md)

## 📖 使用指南

### 从想法到蓝图

1. **注册/登录**
   - 访问 `/login`，使用邮箱注册并验证

2. **输入想法**
   - 进入 `/workspace`（或从首页选择行业模板）
   - 在左侧输入产品需求描述

3. **需求澄清**
   - AI 自动分析需求，提取角色和功能
   - 选择相关角色和功能，生成用户故事

4. **生成蓝图**
   - 基于用户故事生成可视化产品蓝图
   - 自动分配优先级（P0-P3）和模块分组

5. **编辑和导出**
   - 在蓝图编辑器中调整节点、优先级和分组
   - 导出为 n8n 工作流、JSON 或 Markdown

6. **版本管理**
   - 保存版本，对比不同迭代的变化

## 🎯 应用场景

### ✅ 适合的场景
- **产品需求分析**：将模糊想法转化为结构化的用户故事和蓝图
- **MVP 规划**：通过优先级系统（P0-P3）确定 MVP 范围
- **流程化需求**：订单处理、用户注册、数据同步等工作流
- **跨语言团队**：中英双语支持，方便国际化团队协作

### ❌ 不适合的场景
- UI/UX 视觉设计
- 纯前端交互原型
- 已有详细 PRD 的项目

## 📁 项目结构

```
idea2prd/
├── app/
│   ├── page.tsx                # 首页（Hero + 模板展示）
│   ├── workspace/page.tsx      # 主工作台（蓝图编辑）
│   ├── login/page.tsx          # 登录页面
│   ├── pricing/page.tsx        # 定价页面
│   └── faq/page.tsx            # 常见问题
├── components/
│   ├── blueprint-editor.tsx    # 蓝图可视化编辑器
│   ├── workspace-container.tsx # 工作台容器（故事+蓝图双视图）
│   ├── requirement-clarification.tsx # AI 需求澄清
│   ├── user-story-board.tsx    # 用户故事看板
│   ├── export-dialog.tsx       # 多格式导出对话框
│   ├── three-step-flow.tsx     # 首页三步流程展示
│   ├── animated-background.tsx # 粒子动画背景
│   ├── hero-cta-button.tsx     # 首页 CTA 按钮
│   ├── navbar.tsx              # 导航栏
│   └── ui/                     # shadcn/ui 组件
├── lib/
│   ├── openrouter.ts           # AI API（需求分析+蓝图生成）
│   ├── blueprint-export.ts     # 蓝图导出（n8n/JSON/Markdown）
│   ├── examples.ts             # 行业模板数据
│   ├── i18n.ts                 # 中英文国际化
│   ├── supabase.ts             # Supabase 客户端
│   ├── workflow-diff.ts        # 版本对比逻辑
│   └── db/                     # 数据库操作
├── types/
│   └── workspace.ts            # 类型定义（蓝图、用户故事等）
└── docs/
    ├── supabase-setup.sql      # 数据库初始化脚本
    ├── DEPLOYMENT.md           # 部署指南
    └── GIT_WORKFLOW.md         # Git 工作流程
```

## 🔧 核心概念

### 产品蓝图（Blueprint）

蓝图扩展了 n8n 工作流格式，增加了产品规划所需的元数据：

```typescript
interface BlueprintNode extends N8nNode {
  priority?: 'P0' | 'P1' | 'P2' | 'P3'  // MVP 优先级
  groupId?: string                        // 所属模块分组
  userStoryIds?: string[]                 // 关联的用户故事
  technicalNotes?: string                 // 技术说明
}
```

### 完整工作流

```
想法输入 → AI 需求澄清 → 角色/功能提取 → 用户故事生成 → 产品蓝图 → 导出
```

## 🌟 亮点

- **零学习成本**：用自然语言描述想法，AI 完成需求分析
- **结构化输出**：从模糊想法到用户故事再到可视化蓝图
- **MVP 聚焦**：P0-P3 优先级系统帮助确定 MVP 范围
- **可执行原型**：蓝图可导出为 n8n 工作流直接运行
- **中英双语**：界面和 AI 生成均支持中英文
- **行业模板**：6 个预置模板快速启动

## 🛣️ Roadmap

- [x] ~~支持导出为 n8n 可导入文件~~ ✅
- [x] ~~工作流模板库~~ ✅（6 个行业模板）
- [ ] 集成真实 n8n 执行引擎
- [ ] 团队协作编辑
- [ ] 工作流执行历史
- [ ] 性能监控面板
- [ ] 更多行业模板

## 🤝 贡献

欢迎贡献！请查看 [Contributing Guide](./CONTRIBUTING.md)

## 📄 许可

MIT License

## 🙏 致谢

- [n8n](https://n8n.io/) - 工作流自动化平台
- [OpenRouter](https://openrouter.ai/) - AI API 聚合服务
- [Supabase](https://supabase.com/) - 开源 Firebase 替代品
- [React Flow](https://reactflow.dev/) - 流程图可视化库

---

**Made with ❤️ by [Your Name]**
