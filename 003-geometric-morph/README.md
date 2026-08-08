# 003 — Geometric Morph (幾何学模様)

六角形・三角形・円・ダイヤ・十字の5種類のSVG図形を5x5グリッドに並べ、
スクロールで画面に入ると1つずつ時間差（スタガー）で回転しながら出現する。

- デモ: `index.html`
- プレビュー画像: `preview.svg`

## ホームページへの組み込み方

1. `.grid` の CSS と `<script>` 部分をコピー
2. `shapesSVG` 配列に任意のSVG図形を追加・入れ替え可能
3. `transition-delay:calc(var(--i) * 45ms)` の `45ms` でスタガー間隔を調整
4. グリッドの列数・行数は `.grid` の `grid-template-columns/rows` と `for(let i=0;i<25;i++)` の数値を揃えて変更

## カスタマイズポイント

| 変数 | 内容 |
|---|---|
| `--i` × `45ms` | 各図形の出現遅延 |
| `rotateSlow 12s` | 出現後の自動回転速度 |
| `shapesSVG` | 使用する図形の種類 |
