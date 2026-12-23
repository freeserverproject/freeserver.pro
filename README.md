# official-site

FREESERVERの公式サイトになる予定です

master への push で GitHub Actions がビルドし、GitHub Pages に公開します。

## 開発

Node.js 24.24.0 と pnpm 12.9.0 を使用します。

```sh
pnpm install --frozen-lockfile
pnpm run check
pnpm dev
```

本番用のビルドは `pnpm build`、生成した dist の確認は `pnpm preview` で行います。
Vite+ CLI をインストール済みの場合は `vp install`、`vp dev`、`vp build`、`vp preview` も使えます。

推奨の VS Code 拡張は [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) です。

## 担当

Design: Alpha9n, tererun, tsutoringo

Coding: tsutoringo and Contributors
