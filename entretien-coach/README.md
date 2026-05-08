# Entretien Coach — デプロイ手順

## フォルダ構成
```
entretien-coach/
├── api/
│   └── chat.js        ← APIキーを隠すサーバーレス関数
├── public/
│   ├── index.html     ← メインアプリ
│   ├── manifest.json  ← PWA設定
│   └── sw.js          ← Service Worker（オフライン対応）
└── vercel.json        ← Vercel設定
```

## デプロイ手順

### 1. GitHubにアップロード
1. https://github.com にアクセスしてアカウント作成（無料）
2. 「New repository」→ リポジトリ名を `entretien-coach` に
3. このフォルダの中身を全てアップロード

### 2. Vercelにデプロイ
1. https://vercel.com にアクセス（GitHubアカウントでログイン）
2. 「Add New Project」→ GitHubのリポジトリを選択
3. 「Deploy」をクリック

### 3. Anthropic APIキーを設定（重要！）
1. Vercelのプロジェクトページ → Settings → Environment Variables
2. 以下を追加：
   - Name: `ANTHROPIC_API_KEY`
   - Value: `sk-ant-...`（Anthropicのダッシュボードから取得）
3. 「Save」→ 「Redeploy」

### 4. iPhoneでホーム画面に追加
1. SafariでVercelのURL（例：`https://entretien-coach.vercel.app`）を開く
2. 画面下の「共有」ボタン（□↑）をタップ
3. 「ホーム画面に追加」→「追加」
4. ホーム画面にアプリアイコンが追加される！

## 友達への共有
Vercelのデプロイ後、URLをLINEやメールで送るだけです。
パスワード保護が必要な場合はVercelの「Password Protection」機能（有料プラン）を使うか、
コード内で簡単なパスワード認証を追加できます。

## APIキーについて
- Anthropicのダッシュボード: https://console.anthropic.com
- 使った分だけ課金（従量制）
- 目安：1回の面接セッション ≒ 0.01〜0.05ドル程度
