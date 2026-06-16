# ZipSlide

zip / cbz 内の画像を **iPhone(iOS) で全画面・自動スライドショー再生**するための個人用 PWA（Web アプリ）。
Mac を持たないため、ネイティブ(Swift)ではなく **Windows だけで開発・配布できる Web アプリ**として実装している。

## 構成（最小版）
- `index.html` … 本体1ファイル。HTML + CSS + JS をすべて内包。
- `manifest.webmanifest` … ホーム画面追加(PWA)用。`display: standalone` で全画面起動。
- `icon.svg` … アプリアイコン。
- zip.js(@zip.js/zip.js) を CDN(jsDelivr)から読み込み → **初回アクセス時はネット接続が必要**。

## 仕組み / 制約
- iOS Safari はフォルダ常駐監視ができないため、**起動ごとに zip をファイルピッカーで選ぶ**運用（実運用は iOS「ファイル」アプリ経由で SMB 共有上の zip を選択）。
- **zip 全体を一括ロードしない**: `zip.BlobReader` で目次(末尾)だけ読み、表示時に該当画像のバイト範囲だけ `entry.getData(BlobWriter)` で取り出す。大きいzip(200MB級)/SMB の初期読み込み対策。
- 表示は現在地の前後だけ `URL.createObjectURL` 保持し、離れた画像は `revokeObjectURL` で解放（urlCache, 省メモリ）。非同期表示の競合は showToken でガード。
- 画像判定: `jpg/jpeg/png/gif/webp/bmp/avif`。`__MACOSX/` は除外。ファイル名は自然順ソート。
- 複数 zip 選択可（zip 名の自然順 → 各 zip 内も自然順で連結）。各 ZipReader は閉じず保持（遅延読みのため）。
- 注: SMB プロバイダが範囲読みに非対応だと初回アクセスで全体取得することがある。不安定なら zip を端末内にコピーして開く。

## 操作
- 画面: 左タップ=前 / 中央タップ=コントロール表示切替 / 右タップ=次。左右スワイプでも移動。
- メインバー: シークバー(位置スクラブ)＋⏮ ⏯ ⏭ ⚙ 📂。初期は**自動再生オフ**(▶で開始)。
- ⚙設定パネル(下からのシート): 🔁ループ / 🔀シャッフル / 自動切り替え秒数(0.5〜15秒)。
- 再生中は `navigator.wakeLock` で画面スリープ防止（非対応端末は無視）。

## iPhone への載せ方
- 推奨: GitHub Pages 等に置き、Safari で開いて「ホーム画面に追加」→ 全画面アプリ化。
- PC 確認: ブラウザで `index.html` を開けば動作確認可能（file:// でも可、CDN のためネット必要）。

## TODO / 拡張余地
- JSZip をローカル同梱してオフライン完全対応（Service Worker でキャッシュ）。
- apple-touch-icon(PNG) を用意（現状 SVG のみ）。
- 直近 zip の記憶、再生位置の保存、フィット/塗りつぶし切替、BGM など。
