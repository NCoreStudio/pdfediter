# PDF Crop Tool ✂️

iPhone風の直感的な操作でPDFをトリミングできるWebアプリケーションです。  
PWA対応により、デスクトップアプリとしてインストールして使用できます。

![Screenshot](icon-512.png)

## 特徴

- 📱 **iPhone風のトリミング操作** — 角・辺のハンドルをドラッグするだけの直感的な操作
- 🖥️ **PWA対応** — Chrome/Edgeから「アプリとしてインストール」でデスクトップアプリ化
- 📄 **複数ページ対応** — サイドバーからページを選択、全ページ一括トリミングも可能
- 🔢 **数値入力対応** — サイドバーからPDFポイント単位で精密に指定可能
- ⌨️ **キーボードショートカット** — ←→でページ移動、Escでリセット
- 📲 **タッチ対応** — モバイルデバイスでも操作可能
- 🔒 **プライバシー** — すべてブラウザ内で処理、ファイルはサーバーに送信されません

## 使い方

1. PDFファイルをドラッグ＆ドロップまたは「開く」ボタンから選択
2. 表示されたトリミング枠の **角** または **辺** をドラッグしてサイズ調整
3. 枠の **中央部分** をドラッグして位置を移動
4. 「💾 保存」ボタンでトリミング済みPDFをダウンロード

## デスクトップアプリとして使う

### GitHub Pages でホスティング

1. このリポジトリをforkまたはclone
2. GitHub Pages を有効化（Settings → Pages → Source: main branch）
3. `https://<username>.github.io/<repo-name>/` にアクセス
4. ブラウザの「インストール」ボタンからPWAとしてインストール

### ローカルで実行

```bash
# 任意のHTTPサーバーで起動（PWAにはHTTPSまたはlocalhostが必要）
npx serve .
# または
python3 -m http.server 8000
```

`http://localhost:8000` にアクセスしてください。

## 技術スタック

- **PDF.js** — PDFレンダリング
- **pdf-lib** — PDFトリミング（CropBox/MediaBox編集）
- **PWA** — Service Worker + Web App Manifest
- **Vanilla JS** — フレームワーク不使用、軽量

## ファイル構成

```
pdf-crop-tool/
├── index.html      # メインアプリケーション
├── manifest.json   # PWAマニフェスト
├── sw.js           # Service Worker
├── icon-192.png    # アプリアイコン (192x192)
├── icon-512.png    # アプリアイコン (512x512)
└── README.md
```

## ライセンス

MIT
