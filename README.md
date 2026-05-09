# 🦏 Face 3D Controller

顔の位置で3Dオブジェクトをリアルタイムに回転操作するインタラクティブWebアプリケーション。

![Face 3D Controller](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ 特徴

- **顔トラッキング操作** — Webカメラ＋MediaPipe で顔の位置を検出し、3Dモデルの回転角にマッピング
- **高品質3Dレンダリング** — Three.js を使用したリアルタイムGLTFモデルレンダリング
- **フォールバック対応** — カメラが使えない環境ではマウス操作モードに自動切替
- **直感的UI** — 位置調整・ズームのコントロールパネル付き
- **パーティクル演出** — アンビエントなパーティクルアニメーション

## 🚀 デモ

**[▶ Live Demo](https://YOUR_GITHUB_USERNAME.github.io/face-3d-controller/)**

> ⚠️ 初回アクセス時にカメラの使用許可が求められます

## 🛠️ 技術スタック

| 技術 | 用途 |
|------|------|
| [Three.js](https://threejs.org/) v0.160 | 3Dレンダリング |
| [MediaPipe](https://developers.google.com/mediapipe) | 顔検出AI |
| HTML / CSS / JavaScript | フロントエンド |
| GitHub Pages | ホスティング |

## 📦 セットアップ

### ローカルで実行

```bash
# リポジトリをクローン
git clone https://github.com/YOUR_GITHUB_USERNAME/face-3d-controller.git
cd face-3d-controller

# ローカルサーバーで起動（以下のどちらかを実行）
npx serve .
# または
python3 -m http.server 8000
```

ブラウザで `http://localhost:3000`（serve）または `http://localhost:8000`（Python）を開いてください。

> ⚠️ `file://` プロトコルでは CORS 制限により動作しません。必ずHTTPサーバー経由でアクセスしてください。

### カスタムモデルの使用

1. GLB/GLTF ファイルを `model/` ディレクトリに配置
2. `index.html` 内の `MODEL_PATH` を変更

```javascript
const MODEL_PATH = './model/your_model.glb';
```

## 🎮 操作方法

| 操作 | 説明 |
|------|------|
| 顔を動かす | 3Dモデルが顔の向きに追従して回転 |
| ▲▼◀▶ ボタン | モデルの位置を調整 |
| ＋/－ ボタン | ズームイン・アウト |
| RST ボタン | 位置・ズームをリセット |

## 📄 ライセンス

MIT License — 自由に使用・改変・再配布できます。

## 🙏 クレジット

- 3Dモデル: [Rhinoceros in Orsay Museum, Paris](https://sketchfab.com/) (Sketchfab)
- 顔検出: [Google MediaPipe](https://developers.google.com/mediapipe)
- 3Dエンジン: [Three.js](https://threejs.org/)
