# design

Webサイトのスクロール演出に使える立体・ドット・幾何学模様のアニメーション素材集。
各フォルダは以下の3点セットになっている。

- `index.html` — 動作するスクロール連動デモ（そのままGitHub Pagesで確認可能。コードはコピーしてホームページに組み込める）
- `preview.svg` — 静止画プレビュー（サムネイル・OGP画像として使える「元画像」）
- `README.md` — 組み込み方とカスタマイズポイントの説明

> 実際のmp4/pngのようなメディアファイル生成は行っていません。ブラウザでそのまま動く
> HTML/CSS/JS(Canvas)のアニメーションコードとして提供しています。動画が必要な場合は
> `index.html` を開いて画面録画するか、ヘッドレスブラウザでのレンダリングを別途行ってください。

## 素材一覧

| # | 名前 | 種類 | ライブデモ (GitHub Pages) | プレビュー画像 |
|---|---|---|---|---|
| 001 | Cube 3D Rotate | 立体物 | [開く](https://kaijiji.github.io/design/001-cube-3d-rotate/) | [preview.svg](https://raw.githubusercontent.com/kaijiji/design/main/001-cube-3d-rotate/preview.svg) |
| 002 | Dot Grid Wave | ドット | [開く](https://kaijiji.github.io/design/002-dot-grid-wave/) | [preview.svg](https://raw.githubusercontent.com/kaijiji/design/main/002-dot-grid-wave/preview.svg) |
| 003 | Geometric Morph | 幾何学模様 | [開く](https://kaijiji.github.io/design/003-geometric-morph/) | [preview.svg](https://raw.githubusercontent.com/kaijiji/design/main/003-geometric-morph/preview.svg) |
| 004 | Curtain Open Scroll | 開店/シャッター演出 | [開く](https://kaijiji.github.io/design/004-curtain-open-scroll/) | [preview.svg](https://raw.githubusercontent.com/kaijiji/design/main/004-curtain-open-scroll/preview.svg) |
| 005 | Sphere Particle Dots | 立体+ドット | [開く](https://kaijiji.github.io/design/005-sphere-particle-dots/) | [preview.svg](https://raw.githubusercontent.com/kaijiji/design/main/005-sphere-particle-dots/preview.svg) |

GitHub Pagesが有効化されていない場合、ライブデモのリンクは反映まで数分かかることがあります。
その場合は各フォルダの `index.html` をローカルで直接開いて確認してください。

## 命名ルール（今後の追加分）

1日1個ペースで追加していく想定で `006-`, `007-`... と連番+内容が分かる名前を付ける。
種類の目安：

- 立体物（3D回転・押し出し・カード反転など）
- ドット / パーティクル（集合・拡散・波）
- 幾何学模様（多角形・ライン・グリッド）
- スクロール開放演出（カーテン・シャッター・マスク解除・ワイプ）

## 共通の技術方針

- 外部ライブラリ不使用（コピペで即使える）
- `IntersectionObserver` でスクロール検知 → `.is-visible` 的なクラス付与がトリガーの基本形
- ダーク背景を前提にした配色（`--accent:#6ee7ff` / `--accent2:#a78bfa`）。サイトのテーマに合わせて置き換え可能
