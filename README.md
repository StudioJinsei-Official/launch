# StudioJinsei / スタジオジンセイ

Coming Soon サイト

## URLs

- **Production**: https://www.studiojinsei.com/
- **Vercel**: https://studio-jinsei.vercel.app/
- **Google Search Console**: [process.md](./process.md#参考リンク) を参照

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
├── robots.txt      # 検索エンジンクローラー設定
├── sitemap.xml     # サイトマップ
├── process.md      # 作業履歴・プロセス
├── error.md        # エラー・トラブルシューティング記録
├── .gitignore      # Git除外設定
└── README.md       # このファイル
```

## SEO対策

実装済みのSEO対策：
- HTMLメタタグ（キーワード、Open Graph、Twitter Card）
- robots.txt（検索エンジンクローラー許可）
- sitemap.xml（サイト構造マップ）
- Google Search Console登録・設定

**詳細**: [process.md](./process.md) を参照
**トラブルシューティング**: [error.md](./error.md) を参照

## 今後の拡張性

現在はHTML + CSSのみのシンプルな構成。将来的に以下の拡張が可能：
- React/Next.jsへの移行
- お問い合わせフォームの追加
- ポートフォリオページの追加
- ブログ機能の追加
