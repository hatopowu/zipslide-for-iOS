# ZipSlide

zip / cbz 内の画像を **iPhone(iOS) で全画面・自動スライドショー再生**するための個人用 PWA（Web アプリ）。
Mac を持たないため、ネイティブ(Swift)ではなく **Windows だけで開発・配布できる Web アプリ**として実装している。

## 構成（最小版）
- `index.html` … 本体1ファイル。HTML + CSS + JS をすべて内包。
- `manifest.webmanifest` … ホーム画面追加(PWA)用。`display: standalone` で全画面起動。
- `icon.svg` … アプリアイコン。
- JSZip は CDN(cdnjs)から読み込み → **初回アクセス時はネット接続が必要**。

## 仕組み / 制約
- iOS Safari はフォルダ常駐監視ができないため、**起動ごとに zip をファイルピッカーで選ぶ**運用。
- 選んだ zip は `JSZip` でメモリ展開 → 画像を `URL.createObjectURL` で表示。
- 画像判定: `jpg/jpeg/png/gif/webp/bmp/avif`。`__MACOSX/` は除外。ファイル名は自然順ソート。
- 複数 zip 選択可（zip 名の自然順 → 各 zip 内も自然順で連結）。

## 操作
- 画面: 左タップ=前 / 中央タップ=コントロール表示切替 / 右タップ=次。左右スワイプでも移動。
- コントロール: ⏮再生/一時停止⏭、🔁ループ、🔀シャッフル、秒数スライダー(0.5〜15秒)、📂別zipを開く。
- 再生中は `navigator.wakeLock` で画面スリープ防止（非対応端末は無視）。

## iPhone への載せ方
- 推奨: GitHub Pages 等に置き、Safari で開いて「ホーム画面に追加」→ 全画面アプリ化。
- PC 確認: ブラウザで `index.html` を開けば動作確認可能（file:// でも可、CDN のためネット必要）。

## TODO / 拡張余地
- JSZip をローカル同梱してオフライン完全対応（Service Worker でキャッシュ）。
- apple-touch-icon(PNG) を用意（現状 SVG のみ）。
- 直近 zip の記憶、再生位置の保存、フィット/塗りつぶし切替、BGM など。
