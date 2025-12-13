# StudioJinsei / スタジオジンセイ

Coming Soon サイト

## URLs

- **Production**: https://www.studiojinsei.com/
- **Vercel**: https://studio-jinsei.vercel.app/
- **Google Search Console (個人)**: https://search.google.com/search-console/users?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F
- **Google Search Console (会社)**: https://search.google.com/search-console/sitemaps?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F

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

## エックスサーバーでのドメイン設定

### Vercel側の設定

1. プロジェクトの「Settings」→「Domains」へ
2. あなたのドメイン（例：`studiojinsei.com`）を入力
3. Vercelが表示するDNS設定情報をメモ：
   ```
   Type: A
   Name: @
   Value: 76.76.21.21

   Type: CNAME
   Name: www
   Value: cname.vercel-dns.com
   ```

### エックスサーバー側の設定

1. エックスサーバーのサーバーパネルにログイン
2. 「DNSレコード設定」→対象ドメインを選択
3. 「DNSレコード追加」で以下を追加：

   **Aレコード**
   - ホスト名: 空欄（@の代わり）
   - 種別: A
   - 内容: `76.76.21.21`
   - 優先度: 0

   **CNAMEレコード（wwwサブドメイン用）**
   - ホスト名: `www`
   - 種別: CNAME
   - 内容: `cname.vercel-dns.com`
   - 優先度: 0

4. 「確認画面へ進む」→「追加する」

### DNS反映時間

DNS設定の反映には**最大48時間**かかる場合がありますが、通常は**数時間〜1日**で完了します。

Vercelのダッシュボードで、ドメインのステータスが「Valid Configuration」になれば成功です。

## ファイル構成

```
.
├── index.html      # メインHTML
├── style.css       # スタイルシート
├── .gitignore      # Git除外設定
└── README.md       # このファイル
```

## SEO対策

### 実装済みの対策

#### 1. HTMLメタタグ
- **タイトル**: StudioJinsei / スタジオジンセイ - Coming Soon
- **メタキーワード**: StudioJinsei, スタジオジンセイ, Studio Jinsei, studiojinsei, スタジオ ジンセイ, studioJinsei, STUDIOJINSEI
- **説明文**: StudioJinsei（スタジオジンセイ）の公式サイト。新しいクリエイティブスタジオとして近日公開予定です。
- **H1タグ**: StudioJinsei
- **H2タグ**: スタジオジンセイ
- **Open Graph タグ**: Facebook/SNS共有用
- **Twitter Card タグ**: Twitter共有用
- **robots メタタグ**: 検索エンジンにインデックス許可

#### 2. robots.txt
検索エンジンクローラーに全ページのクロールを許可

#### 3. sitemap.xml
検索エンジンがサイト構造を理解しやすくするためのサイトマップ

### 検索エンジンへの登録（推奨）

デプロイ後、以下の作業を行うことで検索結果に早く表示されるようになります：

#### Google Search Console
1. https://search.google.com/search-console にアクセス
2. プロパティを追加：`studiojinsei.com` を登録
3. 所有権の確認（DNS認証またはHTMLファイル認証）
4. サイトマップを送信：`https://studiojinsei.com/sitemap.xml`
5. 「URL検査」から手動でインデックスをリクエスト

#### Bing Webmaster Tools
1. https://www.bing.com/webmasters にアクセス
2. サイトを追加：`studiojinsei.com`
3. 所有権の確認
4. サイトマップを送信：`https://studiojinsei.com/sitemap.xml`

**注意**: 検索エンジンにインデックスされるまで通常数日〜数週間かかります。Google Search Consoleから手動リクエストすると数時間〜数日に短縮できます。

## 今後の拡張性

現在はHTML + CSSのみのシンプルな構成。将来的に以下の拡張が可能：
- React/Next.jsへの移行
- お問い合わせフォームの追加
- ポートフォリオページの追加
- ブログ機能の追加
