# 今晚喝什么 · Tonight Drink AI

[English](README.md)  ·  [日本語](README.ja.md)  ·  **简体中文**

按风味、酒精度或手边的材料找一杯饮品。可以浏览经典鸡尾酒和无酒精配方，收藏喜欢的做法，也可以用现有材料生成新配方。Next.js 网页端和微信小程序共用一套接口。

**[在线体验](https://what-should-i-drink-tonight.vercel.app)**　·　Next.js 14 · TypeScript · Prisma · NextAuth · Taro

## 不登录也能试

在酒单里选择**无酒精**，搜索 `Virgin Mojito`，打开配方查看材料和步骤。也可以直接访问[公开 JSON 接口](https://what-should-i-drink-tonight.vercel.app/api/drinks?category=mocktail)，看看这个分类返回哪些数据。

## 两个客户端怎样共用后端

- **搜索。**[酒单页面](src/app/drinks/page.tsx)和[饮品接口](src/app/api/drinks/route.ts)读取同一份[配方库](src/lib/drinks-data.ts)，浏览时无需请求模型。
- **个人记录。**[Prisma 数据模型](prisma/schema.prisma)将库存、收藏和饮用记录关联到用户。[推荐接口](src/app/api/ai/recommend/route.ts)先验证登录状态，再接收用户偏好。
- **生成配方。**[模型客户端](src/lib/ai.ts)要求模型返回结构化的材料、用量和步骤。请求或 JSON 解析失败时，程序会返回内置建议。

## 启动网页端

准备 Node.js 和 npm。克隆仓库后，把 [.env.example](.env.example) 复制为 `.env`。

```sh
git clone https://github.com/notyourtei-tech/what-should-i-drink-tonight.git
cd what-should-i-drink-tonight
```

设置 `DATABASE_URL="file:./local.db"` 以使用新的 SQLite 文件，另设 `NEXTAUTH_URL=http://localhost:3000` 和独立的 `NEXTAUTH_SECRET`。使用 AI 接口时在服务端配置 `OPENAI_API_KEY`。请勿把密钥提交到仓库。

```sh
npm install
npm run db:push
npm run dev
```

打开[本地酒单](http://localhost:3000/drinks)。如需添加[示例数据](prisma/seed.js)，请仅在可丢弃的开发数据库中运行 `npm run db:seed`。

## 微信小程序

在 [project.config.json](miniapp/project.config.json) 填写 AppID，把 [Taro 客户端](miniapp/src/services/api.ts)的 `API_BASE` 改为以 `/api` 结尾的 HTTPS 后端地址。在微信后台登记域名，并在服务端配置 `WECHAT_APPID` 和 `WECHAT_APPSECRET`。从仓库根目录执行以下命令，再将 `miniapp/dist` 导入微信开发者工具。

```sh
cd miniapp
npm install
npm run dev:weapp
```

MIT License · 含酒精配方仅供达到法定饮酒年龄的成年人使用。酒精度为估算值。
