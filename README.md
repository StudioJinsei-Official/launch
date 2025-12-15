# StudioJinsei / スタジオジンセイ

Coming Soon サイト

## URL

- **Production**: https://studiojinsei.com/
- **Vercel**: https://launch-blond.vercel.app/
- **Google Search Console**: https://search.google.com/search-console?resource_id=https%3A%2F%2Fstudiojinsei.com%2F

## プロジェクト概要

StudioJinsei（スタジオジンセイ）の屋号確保とSEO対策を目的としたシンプルなComing Soonサイト。

### 技術スタック

- HTML
- CSS
- Vercel (ホスティング)

## Vercel連携手順

### 1. Vercelにサインイン
https://vercel.com にアクセスして「Sign Up」または「Log In」
- 「Continue with GitHub」を選択

### 2. プロジェクトをインポート
1. ダッシュボードで「Add New...」→「Project」をクリック
2. 「Import Git Repository」から `StudioJinsei` を選択
3. 「Import」をクリック

### 3. デプロイ設定
- **Framework Preset**: Other（自動検出される）
- **Root Directory**: `./`（デフォルトのまま）
- **Build Command**: 空欄でOK
- **Output Directory**: 空欄でOK

「Deploy」をクリックすると自動でデプロイされます。

## 独自ドメイン設定

Vercelでの独自ドメイン設定手順とDNS設定については [docs/process.md](./docs/process.md#4-vercel独自ドメイン設定) を参照してください。

## ファイル構成

```
.
├── index.html      # メインHTML
├── style.css       # スタイルシート
├── robots.txt      # 検索エンジンクローラー設定
├── sitemap.xml     # サイトマップ
├── docs/
│   ├── process.md  # 作業履歴・プロセス
│   └── error.md    # エラー・トラブルシューティング記録
├── .gitignore      # Git除外設定
└── README.md       # このファイル
```

## SEO対策

実装済みのSEO対策：
- HTMLメタタグ（キーワード、Open Graph、Twitter Card）
- robots.txt（検索エンジンクローラー許可）
- sitemap.xml（サイト構造マップ）
- Google Search Console登録・設定

**詳細**: [docs/process.md](./docs/process.md) を参照
**トラブルシューティング**: [docs/error.md](./docs/error.md) を参照

## 今後の拡張性

現在はHTML + CSSのみのシンプルな構成。将来的に以下の拡張が可能：
- React/Next.jsへの移行
- お問い合わせフォームの追加
- ポートフォリオページの追加
- ブログ機能の追加
