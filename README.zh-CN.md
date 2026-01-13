# Next.js 项目

这是一个使用 [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) 创建的 [Next.js](https://nextjs.org) 项目。

## 快速开始

### 安装依赖

首先，安装项目所需的依赖包：

```bash
npm install
# 或者
yarn install
# 或者
pnpm install
# 或者
bun install
```

### 运行开发服务器

安装完依赖后，启动开发服务器：

```bash
npm run dev
# 或者
yarn dev
# 或者
pnpm dev
# 或者
bun dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000) 查看运行结果。

你可以通过修改 `app/page.tsx` 文件来编辑页面内容。保存文件后，页面会自动更新。

### 项目结构

```
.
├── app/                # 应用程序目录（App Router）
│   ├── favicon.ico    # 网站图标
│   ├── globals.css    # 全局样式
│   ├── layout.tsx     # 根布局组件
│   └── page.tsx       # 首页组件
├── public/            # 静态资源目录
├── eslint.config.mjs  # ESLint 配置
├── next.config.ts     # Next.js 配置
├── package.json       # 项目依赖和脚本
├── postcss.config.mjs # PostCSS 配置
└── tsconfig.json      # TypeScript 配置
```

### 可用命令

- `npm run dev` - 启动开发服务器（支持热重载）
- `npm run build` - 构建生产版本
- `npm run start` - 启动生产服务器（需要先执行 build）
- `npm run lint` - 运行代码检查

## 技术栈

本项目使用以下技术：

- **Next.js 16** - React 框架
- **React 19** - UI 库
- **TypeScript** - 类型安全的 JavaScript
- **Tailwind CSS 4** - 实用优先的 CSS 框架
- **ESLint** - 代码质量工具

## 字体优化

本项目使用 [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) 自动优化和加载 [Geist](https://vercel.com/font) 字体，这是 Vercel 推出的新字体系列。

## 学习资源

要了解更多关于 Next.js 的信息，可以查看以下资源：

- [Next.js 官方文档](https://nextjs.org/docs) - 学习 Next.js 的功能和 API
- [Next.js 交互式教程](https://nextjs.org/learn) - 通过互动方式学习 Next.js
- [Next.js GitHub 仓库](https://github.com/vercel/next.js) - 欢迎反馈和贡献

## 部署

### 部署到 Vercel

部署 Next.js 应用最简单的方式是使用 Next.js 的创建者提供的 [Vercel 平台](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme)。

### 其他部署选项

Next.js 可以部署到任何支持 Node.js 的平台。详细信息请查看 [Next.js 部署文档](https://nextjs.org/docs/app/building-your-application/deploying)。

#### 部署步骤

1. 构建应用：`npm run build`
2. 启动生产服务器：`npm run start`

确保你的服务器环境已安装 Node.js（推荐版本 18 或更高）。

## 常见问题

### 端口被占用

如果 3000 端口已被占用，可以指定其他端口：

```bash
PORT=3001 npm run dev
```

### 清除缓存

如果遇到构建问题，可以尝试清除 Next.js 缓存：

```bash
rm -rf .next
npm run dev
```

## 开发建议

- 使用 TypeScript 编写类型安全的代码
- 遵循 ESLint 的代码规范
- 利用 Next.js 的服务端渲染（SSR）和静态生成（SSG）功能
- 使用 App Router 的新特性（如服务端组件、流式渲染等）
- 合理使用 Tailwind CSS 的实用类进行样式开发

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

本项目为私有项目。
