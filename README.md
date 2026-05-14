# Orange Personal Portfolio 🚀

这是一个基于 **Astro** 框架重构的现代化个人作品集网站。它集成了平滑滚动、动态视觉特效和组件化架构，旨在提供卓越的用户体验和极速的加载性能。

## 🛠️ 技术栈

*   **框架**: [Astro 6.x](https://astro.build/) (Island Architecture)
*   **语言**: [TypeScript](https://www.typescriptlang.org/) (严格类型检查)
*   **样式**: [SCSS](https://sass-lang.com/) (模块化与变量管理)
*   **交互与动画**:
    *   **Anime.js**: 核心动画驱动。
    *   **Typed.js**: 首页打字机效果。
    *   **Lenis**: 全局平滑惯性滚动。
    *   **Canvas Fireworks**: 粒子烟花背景。
*   **路由**: Astro View Transitions (原生级别的页面过渡动画)

## ✨ 核心特性

*   **Magical Hover**: 智能鼠标跟随发光效果，为卡片和按钮增添沉浸感。
*   **平滑过渡**: 利用 Astro 的视图过渡功能，实现单页应用 (SPA) 般的流畅导航。
*   **响应式设计**: 完美适配移动端、平板与 PC 端。
*   **组件化**: 逻辑与视图解耦，通过 `Navbar`、`Footer` 和 `Layout` 组件实现高效复用。
*   **SEO 友好**: 自动优化的元数据管理。

## 📂 项目结构

```text
.
├── public/                 # 静态资源 (图片、第三方库脚本)
│   ├── assets/             # 项目图标与展示图
│   └── js/                 # 传统 JS 库 (anime.js, firework.js)
├── src/                    # 源码
│   ├── components/         # 可复用 Astro 组件
│   ├── layouts/            # 页面布局模板
│   ├── pages/              # 页面路由 (Index, Work, Blog, About)
│   └── styles/             # 全局与局部 SCSS 样式
├── astro.config.mjs        # Astro 配置文件
└── package.json            # 依赖管理
```

## 🚀 快速开始

### 1. 安装依赖
```bash
npm install
```

### 2. 启动开发服务器
```bash
npm run dev
```
访问地址: `http://localhost:4321`

### 3. 构建生产版本
```bash
npm run build
```
构建产物将存放在 `dist/` 目录。

## 📜 许可证
[MIT License](LICENSE) (或根据您的实际需求修改)
