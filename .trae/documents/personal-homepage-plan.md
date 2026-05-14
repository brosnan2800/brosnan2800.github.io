# 个人首页改版计划

## 项目现状分析

当前项目是一个基于 GitHub Pages Dinky 主题的简单静态 HTML 页面，包含：
- `index.html` - 主页面（展示持久组件项目介绍）
- `stylesheets/styles.css` - 样式文件
- `javascripts/scale.fix.js` - 缩放适配脚本
- `params.json` - GitHub Pages 配置文件

## 推荐框架方案

针对 GitHub Pages 个人首页，以下是推荐的框架方案：

### 方案一：Jekyll（推荐）
- **优势**：GitHub Pages 原生支持，无需额外配置
- **特点**：Ruby 生态，Markdown 支持，主题丰富
- **适用场景**：简单博客、个人介绍页面

### 方案二：Hugo
- **优势**：极快的构建速度，Go 语言编写
- **特点**：配置灵活，主题丰富，社区活跃
- **适用场景**：内容较多的个人站点

### 方案三：Astro（现代推荐）
- **优势**：现代化架构，支持多种前端框架
- **特点**：零 JS 运行时，组件化开发，性能优秀
- **适用场景**：追求现代化开发体验的开发者

### 方案四：Next.js
- **优势**：React 生态，功能强大，支持 SSR/SSG
- **特点**：完整的 React 开发体验，Vercel 深度集成
- **适用场景**：需要复杂交互的个人站点

## 推荐选择

**推荐选择：Astro**

理由：
1. 现代化开发体验，支持组件化
2. 构建产物为纯静态 HTML，适合 GitHub Pages
3. 学习曲线相对平缓
4. 支持多种 UI 框架（React、Vue、Svelte 等）

## 改版计划

### 步骤 1：初始化 Astro 项目
```bash
npm create astro@6.5.0 . -- --template minimal
```

### 步骤 2：安装依赖和主题
```bash
npm install
npm install @astrojs/github-pages
```

### 步骤 3：创建页面结构
- `src/pages/index.astro` - 首页
- `src/components/Header.astro` - 头部组件
- `src/components/Hero.astro` - 主视觉区域
- `src/components/Projects.astro` - 项目展示
- `src/components/About.astro` - 关于我
- `src/components/Footer.astro` - 页脚

### 步骤 4：配置 GitHub Pages
修改 `astro.config.mjs` 添加 GitHub Pages 集成

### 步骤 5：构建部署
```bash
npm run build
npm run preview
```

## 文件变更清单

| 原文件 | 新文件 | 说明 |
|--------|--------|------|
| `index.html` | `src/pages/index.astro` | 主页面迁移 |
| `stylesheets/styles.css` | `src/styles/global.css` | 样式迁移 |
| - | `src/components/*` | 新增组件 |
| - | `astro.config.mjs` | Astro 配置 |
| - | `package.json` | 项目依赖 |

## 风险提示

1. 需要安装 Node.js 环境
2. 需要学习 Astro 基本语法
3. 首次构建可能遇到配置问题

---

**请确认是否同意此方案，或选择其他框架？**