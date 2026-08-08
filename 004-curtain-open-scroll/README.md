# 004 — Curtain Open Scroll (開店シャッター演出)

左右のパネルが閉じた状態からスタートし、スクロールして画面に入ると
シャッター/カーテンが開くように左右へスライドし、背後のコンテンツが現れる。
「お店が開店する」ような定番のスクロール演出。

- デモ: `index.html`
- プレビュー画像: `preview.svg`

## ホームページへの組み込み方

1. `.stage` / `.content` / `.panel.left` / `.panel.right` の HTML+CSS をコピー
2. `.content` の中身を実際に見せたい画像やテキストに差し替え
3. `IntersectionObserver` の `threshold:0.4` で開くタイミングを調整
4. `transition:transform 1.1s` の秒数でスピード調整

## カスタマイズポイント

| 変数 | 内容 |
|---|---|
| `.panel` の `background` | シャッターの色・素材感 |
| `transform:translateX(-100%/100%)` | 開き切る位置（%を下げると半開きにできる） |
| `cubic-bezier(.76,0,.24,1)` | 開閉のイージング |
