# reel-editor（リール文字エディタ）

## 技術仕様

- `index.html` 1枚だけ（HTML＋CSS＋素のJS、ビルドなし・外部ライブラリなし）。Google Fontsだけ読み込む
- ローカルで `file://` で開いても、Webに置いても動く（サーバー処理なし・動画は端末の外に出ない）
- スマホ対応：幅820px以下は縦1列（プレビューを上に固定）。書き出し後は Web Share API で共有メニュー →「ビデオを保存」で写真アプリへ。iPhoneはタップ直後でないと再生・音声が許可されないため、`exportVideo()` の先頭（awaitより前）で解除している。動画要素を `display:none` にしない（iPhoneでcanvasに描けなくなる）

## デプロイ

Cloudflare Workers の静的アセット配信（`wrangler.jsonc`、配信対象から外すものは `.assetsignore`）。

```bash
npx wrangler deploy
```

- 作者の環境では `https://reel.miraistarforce.com/` に置いている（Cloudflare Zero Trust Access で本人だけ閲覧可）。フォークして使う場合は `wrangler.jsonc` の `routes` を自分のドメインに変えるか削除する（削除すると `*.workers.dev` で公開される）
- GitHubにpushしても反映されない。変更したら上のコマンドで手動デプロイする
- プレビュー：1080×1920 の canvas に動画（cover表示）と文字レイヤーを毎フレーム描画
- 書き出し：`canvas.captureStream(30)` ＋ 動画の音声（WebAudio経由）を `MediaRecorder` で実時間録画。Chromeは `video/mp4`（H.264＋AAC）、非対応時はWebM
- 自動保存：localStorage（キー `reelEditor.project.v1`）
- 動作確認：Chromium で読込・ドラッグ・書式変更・undo/redo・MP4書き出しを確認済み。WebKit（iPhone幅390px）で表示とMP4書き出し（H.264＋AAC、音声入り）を確認済み。iPhone実機は未確認

## Claudeが動画を作るときのルール（重要）

ユーザーから「リール動画を編集して」と頼まれたら、次の2つを出力する。

1. **文字なしの動画**（カット・BGM・色調整などはffmpeg等で済ませてよい）。縦 1080×1920 推奨
2. **`project.json`**（文字はすべてここに書く。**動画に焼き付けない**）

両方を同じフォルダに置き、「index.html をChromeで開いて2つをドロップ」と案内する。

## project.json の書式

```json
{
  "version": 1,
  "width": 1080,
  "height": 1920,
  "video": "動画ファイル名.mp4",
  "layers": [
    {
      "id": "title",
      "text": "1行目\n2行目",
      "start": 0, "end": 2.5,
      "x": 0.5, "y": 0.3,
      "fontFamily": "Dela Gothic One", "fontWeight": 400, "fontSize": 120,
      "lineHeight": 1.25, "letterSpacing": 0, "align": "center", "maxWidth": 0.9,
      "color": "#ffffff", "strokeColor": "#000000", "strokeWidth": 10,
      "bgColor": "#000000", "bgOpacity": 0, "shadow": true,
      "animation": "pop"
    }
  ]
}
```

| 項目 | 意味 |
|------|------|
| `start` / `end` | 表示する秒（動画の先頭が0） |
| `x` / `y` | 文字の中心位置。画面の幅・高さに対する割合（0〜1）。リールのUIを避けるため **y は 0.12〜0.78 に収める**、右端160pxも避ける |
| `fontSize` | 1080×1920上のpx。目安：見出し 100〜140、本文 64〜84、補足 48 |
| `maxWidth` | 折り返し幅（画面幅の割合）。`\n` で手動改行も可 |
| `strokeWidth` | フチの太さpx（0で無し） |
| `bgOpacity` | 背景帯の濃さ 0〜1（0で無し） |
| `animation` | `none` / `fade` / `pop` / `slideUp` / `typewriter` |
| `fontWeight` | 400 / 500 / 700 / 800 / 900 |

省略した項目は既定値（`index.html` の `DEFAULT_LAYER`）になる。

使えるフォント（`fontFamily` にそのまま書く）：
`Noto Sans JP` / `Hiragino Sans` / `Zen Kaku Gothic New` / `M PLUS Rounded 1c` / `Zen Maru Gothic` / `Dela Gothic One` / `Mochiy Pop One` / `RocknRoll One` / `Reggae One` / `DotGothic16` / `Yusei Magic` / `Hachi Maru Pop` / `Kaisei Decol` / `Shippori Mincho`

フォントを増やすときは、`index.html` の Google Fonts の `<link>` と `FONTS` 配列の両方に足す。

## 改修時の注意

- 文字の描画は `drawLayer()`、出方の計算は `animState()`。新しい効果を足すときは `animState()` に case を足し、`<select data-k="animation">` に選択肢を足す
- プロパティ欄は `data-k` 属性で自動的に紐づく。%表示の項目は `VIEW` で変換している
