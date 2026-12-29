# Tonight Drink AI

**English**  ·  [日本語](README.ja.md)  ·  [简体中文](README.zh-CN.md)

Find a drink by flavor, strength or the ingredients on hand. Browse classic cocktails and alcohol-free recipes, keep a list of favorites, or ask for a custom recipe. A Next.js web app and a WeChat Mini Program share the same API.

**[Open the app](https://what-should-i-drink-tonight.vercel.app)**　·　Next.js 14 · TypeScript · Prisma · NextAuth · Taro

## Try the catalog without signing in

Choose **无酒精** (alcohol-free) in the catalog and search for `Virgin Mojito`. Open the recipe to see the ingredients and steps. The [public JSON endpoint](https://what-should-i-drink-tonight.vercel.app/api/drinks?category=mocktail) shows the data behind this category.

## How the two clients fit together

- **Search.** The [catalog page](src/app/drinks/page.tsx) and [drinks API](src/app/api/drinks/route.ts) read the same [recipe collection](src/lib/drinks-data.ts). Browsing it requires no model call.
- **Personal data.** [Prisma models](prisma/schema.prisma) associate inventory, favorites and drink logs with a user. The [recommendation route](src/app/api/ai/recommend/route.ts) checks sign-in before accepting preferences.
- **Generation.** The [model client](src/lib/ai.ts) requests structured ingredients, quantities and instructions. It falls back to built-in suggestions if the request or JSON parsing fails.

## Run the web app

Use Node.js and npm. Clone the repository, then copy [.env.example](.env.example) to `.env`.

```sh
git clone https://github.com/notyourtei-tech/what-should-i-drink-tonight.git
cd what-should-i-drink-tonight
```

Set `DATABASE_URL="file:./local.db"` for a fresh SQLite file, `NEXTAUTH_URL=http://localhost:3000` and a unique `NEXTAUTH_SECRET`. Set `OPENAI_API_KEY` on the server to use the AI routes. Keep secrets out of version control.

```sh
npm install
npm run db:push
npm run dev
```

Open [the local catalog](http://localhost:3000/drinks). Use `npm run db:seed` only in a disposable development database to add [sample data](prisma/seed.js).

## WeChat Mini Program

Configure the AppID in [project.config.json](miniapp/project.config.json) and point `API_BASE` in the [Taro client](miniapp/src/services/api.ts) to your HTTPS backend including `/api`. Allow the backend domain in WeChat and set `WECHAT_APPID` and `WECHAT_APPSECRET` on the server. Run from the repository root and import `miniapp/dist` into WeChat DevTools.

```sh
cd miniapp
npm install
npm run dev:weapp
```

MIT License · Alcoholic recipes are for adults of legal drinking age. Strength values are estimates.
