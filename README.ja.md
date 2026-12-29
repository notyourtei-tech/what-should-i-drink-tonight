# Tonight Drink AI｜今夜は何を飲む？

[English](README.md)  ·  **日本語**  ·  [简体中文](README.zh-CN.md)

味やアルコール度数、手元にある材料から今夜の一杯を探せます。定番カクテルやノンアルコールのレシピを閲覧し、お気に入りに保存したり、オリジナルのレシピを作ったりできます。Next.js の Web アプリと WeChat ミニプログラムが同じ API を使います。

**[アプリを開く](https://what-should-i-drink-tonight.vercel.app)**　·　Next.js 14 · TypeScript · Prisma · NextAuth · Taro

## ログインせずに試す

一覧で **无酒精**（ノンアルコール）を選び、`Virgin Mojito` を検索します。レシピを開くと材料と手順を確認できます。[公開 JSON API](https://what-should-i-drink-tonight.vercel.app/api/drinks?category=mocktail) からこの分類のデータを直接確認できます。

## 二つのクライアントを支える仕組み

- **検索。** [一覧画面](src/app/drinks/page.tsx) と [レシピ API](src/app/api/drinks/route.ts) は同じ [レシピ集](src/lib/drinks-data.ts) を参照します。閲覧時に外部モデルは呼び出しません。
- **個人の記録。** [Prisma のデータモデル](prisma/schema.prisma) で在庫、お気に入り、飲んだ記録をユーザーに紐付けます。[推薦 API](src/app/api/ai/recommend/route.ts) は好みを受け取る前にログイン状態を確認します。
- **レシピ生成。** [モデルクライアント](src/lib/ai.ts) は材料、分量、手順を構造化して受け取ります。通信や JSON の解析に失敗した場合は、あらかじめ用意した候補を返します。

## Web アプリを起動する

Node.js と npm を使います。リポジトリを取得し、[.env.example](.env.example) を `.env` にコピーします。

```sh
git clone https://github.com/notyourtei-tech/what-should-i-drink-tonight.git
cd what-should-i-drink-tonight
```

新しい SQLite ファイルを使うために `DATABASE_URL="file:./local.db"` を指定し、`NEXTAUTH_URL=http://localhost:3000` と固有の `NEXTAUTH_SECRET` を設定します。AI 機能を使う場合はサーバー側に `OPENAI_API_KEY` を設定します。秘密情報はコミットしないでください。

```sh
npm install
npm run db:push
npm run dev
```

[ローカルのレシピ一覧](http://localhost:3000/drinks) を開きます。[サンプルデータ](prisma/seed.js) を追加する `npm run db:seed` は使い捨ての開発用データベースだけで実行してください。

## WeChat ミニプログラム

[project.config.json](miniapp/project.config.json) に AppID を設定します。[Taro クライアント](miniapp/src/services/api.ts) の `API_BASE` は末尾に `/api` を含む HTTPS の接続先に変更します。WeChat 側でドメインを許可し、サーバー側に `WECHAT_APPID` と `WECHAT_APPSECRET` を設定します。リポジトリ直下で次の手順を実行し、WeChat DevTools に `miniapp/dist` を取り込みます。

```sh
cd miniapp
npm install
npm run dev:weapp
```

MIT License · アルコールを含むレシピは飲酒可能な年齢の方が対象です。度数は目安です。
