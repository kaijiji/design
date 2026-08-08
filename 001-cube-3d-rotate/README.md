# 001 — Cube 3D Rotate (立体キューブ)

CSSの `transform-style: preserve-3d` だけで作った立体キューブ。要素が画面内に入ると
フェード＋せり上がりで出現し、同時に自動回転が始まる。ライブラリ不要。

- デモ: `index.html` をブラウザで開く（GitHub Pages公開後は一覧のURLから確認可）
- プレビュー画像: `preview.svg`（OGP・サムネイル用の静止画）

## ホームページへの組み込み方

1. `index.html` 内の `.cube-wrap` 〜 `.cube` の HTML/CSS/JS 一式をコピー
2. `IntersectionObserver` の部分はそのまま流用可能（`threshold` で発火位置を調整）
3. 色は `:root` の `--accent` / `--accent2` / `--face` を変更するだけでテーマに合わせられる

## カスタマイズポイント

| 変数 | 内容 |
|---|---|
| `.cube-wrap` の `width/height` | キューブのサイズ |
| `animation: spin 9s` | 回転速度 |
| `threshold:0.35` | 何%見えたら発火するか |
