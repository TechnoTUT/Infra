# TechnoTUT Network Docs

React + [Vite](https://vite.dev/) + [MDX](https://mdxjs.com/) による独自実装の静的ドキュメントサイトです。
ビルド時に全ページを静的 HTML としてプリレンダリングし、ブラウザ側で hydrate します。
文章は TechnoTUT/skills の writing-style スキルに従って記述します。

## 構成

| パス | 内容 |
| --- | --- |
| `content/` | `.mdx` のドキュメント本文。フォルダ名がセクション、frontmatter の `sidebar_position` が並び順 |
| `src/site.config.js` | サイト名・セクションのナビ・フッター・編集リンクの設定 |
| `src/content.js` | `content/` からページ一覧・ルーティング・サイドバーを生成 |
| `src/components/` | Layout、検索、コードブロック・Mermaid・Admonition などの MDX 用コンポーネント |
| `scripts/prerender.mjs` | 全ルートの静的 HTML・`404.html`・`sitemap.xml` を `build/` に出力 |
| `worker/index.js` | `/mcp` の MCP サーバの Worker。`worker/docs.json` はビルド時に生成 |
| `static/` | 画像などの静的ファイル |

### ドキュメントの書き方

```mdx
---
title: ページタイトル
sidebar_position: 1
slug: /custom-path   # 省略時は content/ 配下のパス
---

本文。 ```mermaid のコードブロックは図として描画されます。

<Admonition type="info">注意書き</Admonition>
```

## 開発

```
$ cd docs
$ npm install
$ npm run dev      # 開発サーバ
$ npm run build    # build/ にプリレンダリング済みサイトを出力
$ npm run serve    # build/ をローカル配信 (-- --port 3000)
```

## Deployment
Cloudflare Workers の Static Assets でホストしており、`main` への push 時に自動でビルド・デプロイされます。

## MCP
`https://network.technotut.net/mcp` で、このドキュメントを MCP サーバとして公開しています。Streamable HTTP・認証なし・読み取り専用です。

| ツール | 内容 |
| --- | --- |
| `list_docs` | 全ページの path とタイトル |
| `search_docs` | 日本語・英語に対応した全文検索 |
| `read_doc` | ページ本文を Markdown で取得 |

```
$ claude mcp add --transport http technotut-docs https://network.technotut.net/mcp
```

`/mcp` のみ Worker が処理し、それ以外のパスは従来どおり静的アセットとして配信されます。ローカルでは `npm run build && npx wrangler dev` で確認できます。
