# 凡真 Web

探索生命科学的智慧 - 基于 Next.js 14 构建的凡真在线学习平台。

## 技术栈

- **框架**: Next.js 14 (App Router)
- **语言**: TypeScript
- **样式**: Tailwind CSS
- **UI组件**: shadcn/ui
- **数据库ORM**: Prisma
- **数据库**: PostgreSQL

## 项目结构

```
fanzhen-web/
├── app/                    # Next.js App Router
│   ├── (main)/            # 主要功能页面
│   │   ├── page.tsx       # 首页
│   │   ├── system/        # 修炼体系
│   │   ├── gongfa/        # 功法数据库
│   │   └── dianji/        # 典籍
│   ├── api/               # API路由
│   └── globals.css        # 全局样式
├── components/            # React组件
│   ├── ui/               # shadcn/ui组件
│   └── layout/           # 布局组件
├── lib/                  # 工具库
├── prisma/               # Prisma配置
├── types/                # TypeScript类型定义
└── public/              # 静态资源
```

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置数据库连接：

```
DATABASE_URL="postgresql://user:password@localhost:5432/fanzhen?schema=public"
```

### 3. 初始化数据库

```bash
npx prisma generate
npx prisma db push
```

### 4. 启动开发服务器

```bash
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看应用。

## 主要功能

### 修炼体系
- 五阶段修炼体系介绍
- 各阶段详细说明
- 修炼要点和注意事项

### 功法数据库
- 功法列表浏览
- 按阶段筛选
- 功法详情页面

### 典籍阅读
- 经典典籍收录
- 在线阅读体验

### API接口
- RESTful API设计
- 统一响应格式
- 完整的错误处理

## 开发指南

### 添加新组件

使用 shadcn/ui CLI 添加组件：

```bash
npx shadcn-ui@latest add [component-name]
```

### 数据库迁移

创建迁移文件：
```bash
npx prisma migrate dev --name [migration-name]
```

应用迁移：
```bash
npx prisma migrate deploy
```

### 代码规范

项目使用 ESLint 进行代码检查：

```bash
npm run lint
```

## 许可证

本项目为凡真项目的一部分，保留所有权利。

## 联系方式

更多信息请访问 [凡真官网](https://fanzhen.com)
