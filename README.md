# IgxCategoryChartのサンプル

IgxCategoryChart で、国と地域ごとの再生可能エネルギーによる発電量の推移を、折れ線チャートで表示するサンプルです。
`igx-category-chart` の `chartType` に `Line` を指定し、`includedProperties` で系列にするプロパティを選んでいます。
`igx-legend` を `legend` に渡して、凡例を横並びで表示しています。

詳しい解説は、KB 記事「[IgxCategoryChartのサンプル](https://kb.jp.infragistics.com/?p=9166)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-category-chart` に `chartType="Line"`、`includedProperties`、`yAxisTitle`、`legend` などを指定しています。
- [src/app/home/home.ts](src/app/home/home.ts): チャートに渡すデータを `signal` で保持しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
