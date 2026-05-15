# 个人博客项目操作手册

## 项目概览

这是一个基于 **Astro** 静态站点生成器的个人主页/博客项目。

### 技术栈
- **框架**: Astro 4.5.0
- **部署**: GitHub Pages (通过 GitHub Actions 自动部署)
- **域名**: brosnan2800.github.io

### 项目结构
```
brosnan2800.github.io/
├── src/
│   ├── components/       # 页面组件
│   │   ├── Header.astro    # 导航栏
│   │   ├── Hero.astro      # 首屏区域
│   │   ├── About.astro     # 关于我
│   │   ├── Projects.astro  # 项目展示
│   │   ├── Contact.astro   # 联系方式
│   │   └── Footer.astro    # 页脚
│   ├── pages/
│   │   └── index.astro     # 首页
│   └── styles/
│       └── global.css       # 全局样式
├── public/
│   └── styles/
│       └── global.css       # 公共样式
├── .github/
│   └── workflows/
│       └── deploy.yml       # 自动部署配置
└── astro.config.mjs        # Astro配置
```

---

## 日常操作指南

### 1. 本地开发调试

```bash
# 进入项目目录
cd /Users/yanglei/develop/Tare/blog/brosnan2800.github.io

# 安装依赖（如首次运行或依赖更新后）
npm install

# 启动开发服务器
npm run dev
```

访问 `http://localhost:4321` 查看效果，修改代码后会自动热更新。

### 2. 构建生产版本

```bash
npm run build
```

构建产物会生成在 `dist/` 目录。

### 3. 预览生产版本

```bash
npm run preview
```

### 4. 部署到 GitHub Pages

推送代码到 GitHub 仓库的 `main` 分支后，GitHub Actions 会自动构建并部署。

```bash
git add .
git commit -m "更新内容"
git push origin main
```

---

## 内容更新指南

### 修改"关于我"内容

**文件**: `src/components/About.astro`

修改自我介绍文本：
```astro
<p>我是一名资深全栈开发者...</p>
<p>在工作中，我主要负责...</p>
```

### 修改"项目展示"

**文件**: `src/components/Projects.astro`

一个项目卡片示例：
```astro
<div class="project-card">
  <div class="project-icon">
    <!-- SVG图标 -->
  </div>
  <h3>项目名称</h3>
  <p>项目描述</p>
  <a href="https://github.com/你的用户名/仓库名" target="_blank" class="project-link">查看详情</a>
</div>
```

添加新项目：复制整个 `<div class="project-card">...</div>` 块。

### 修改联系方式

**文件**: `src/components/Contact.astro`

- **邮箱**: 修改第8行的 `mailto:brosnan@163.com`
- **GitHub**: 修改第15行的链接

### 修改首屏标题/标语

**文件**: `src/components/Hero.astro`

### 修改页脚

**文件**: `src/components/Footer.astro`

---

## 新增页面/博客文章

### 创建新页面

在 `src/pages/` 目录下创建新的 `.astro` 文件：

```astro
---
layout: ../layouts/MainLayout.astro  # 如有需要
title: 我的新页面
---

<h1>页面标题</h1>
<p>页面内容...</p>
```

### 创建博客文章（可选功能）

如需博客功能，可添加 Astro 内容集合：

1. 安装 `@astrojs/mdx` 或使用 Markdown
2. 创建 `src/content/blog/` 目录
3. 编写 Markdown 文件
4. 创建博客列表页面

---

## 常见问题

### Q: 如何修改网站标题？

**文件**: `src/pages/index.astro` 第15行
```html
<title>Brosnan - Personal Homepage</title>
```

### Q: 如何修改网站图标？

将图片放入 `public/` 目录，然后在 `index.astro` 的 `<head>` 中添加：
```html
<link rel="icon" href="/你的图标文件.ico">
```

### Q: 如何修改域名？

1. **Astro配置**: `astro.config.mjs`
   ```js
   site: 'https://你的域名.com',
   ```

2. **GitHub仓库设置**: Settings → Pages → Custom domain

### Q: 如何禁用自动部署？

编辑 `.github/workflows/deploy.yml`，注释掉或删除触发条件。

---

## 样式修改

### 全局样式

**文件**: `src/styles/global.css` 或 `public/styles/global.css`

主要样式变量：
- 主题色
- 字体设置
- 响应式断点

### 组件样式

每个组件的样式可通过添加 `<style>` 标签在 `.astro` 文件内部定义，或在全局CSS中定义对应的类名。

---

## GitHub Actions 部署流程

自动部署配置位于 `.github/workflows/deploy.yml`：

1. 监听 `main` 分支的 push 事件
2. 检出代码
3. 安装 Node.js 环境
4. 安装依赖
5. 执行 `npm run build`
6. 部署到 GitHub Pages

---

## 备份与恢复

### 备份
```bash
# 整个项目目录
cp -r brosnan2800.github.io/ ../backup/
```

### 恢复
```bash
cp -r ../backup/brosnan2800.github.io/* ./
```

---

## 联系方式

如需帮助，请联系：brosnan@163.com
