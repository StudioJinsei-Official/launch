# エラー・トラブルシューティング記録

## 2025-12-13: Google Search Console サイトマップエラー

### 問題
Search Consoleでサイトマップ送信時に「URLがプロパティ内にありません」エラー

**エラー詳細:**
- サイトマップ: `/sitemap.xml`
- ステータス: 取得できませんでした
- 検出されたページ数: 0

### 原因
Search Consoleのプロパティが `https://www.studiojinsei.com/`（wwwあり）で登録されていたが、sitemap.xmlとその他のURLが `https://studiojinsei.com/`（wwwなし）になっていた。

### 解決方法
すべてのURLを `www` ありに統一：

1. **sitemap.xml**: `<loc>` タグのURLを `https://www.studiojinsei.com/` に変更
2. **index.html**: canonical URLを `https://www.studiojinsei.com/` に変更
3. **index.html**: Open Graph URLを `https://www.studiojinsei.com/` に変更
4. **robots.txt**: サイトマップURLを `https://www.studiojinsei.com/sitemap.xml` に変更

### 結果
- サイトマップ送信: **成功**
- URL検査: まだ反映されていない（インデックス待ち）

### 今後の対応
- 数時間〜1日待ってURL検査で再確認
- インデックス登録をリクエスト実行済み
- 反映まで通常数日かかる見込み

### 参考
- Search Console (個人): https://search.google.com/search-console/users?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F
- Search Console (会社): https://search.google.com/search-console/sitemaps?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F

---

## 2025-12-13: www あり/なし URL統一問題

### 問題
`www` ありでSearch Consoleを登録したが、モダンなサイトは `www` なしが主流。URL統一の方針を変更したい。

**現状の問題:**
- `https://studiojinsei.com/` にアクセス → 自動的に `https://www.studiojinsei.com/` にリダイレクト（Vercelのデフォルト設定）
- sitemap.xml、canonical URL、OG URLは `www` なし
- 実際のアクセスは `www` あり
- → URL不一致でSEO的に問題

### 決定事項
**すべてのURLを `www` なし（`https://studiojinsei.com/`）に統一**

理由：
- モダンなサイトは `www` なしが主流
- URLがシンプル
- `www` はエラーの温床になりやすい

### 解決方法

#### 1. すべてのURLを `www` なしに変更
- Search Console認証メタタグを削除（再登録のため）
- sitemap.xml の `<loc>` タグ: `https://studiojinsei.com/`
- index.html の canonical URL: `https://studiojinsei.com/`
- index.html の Open Graph URL: `https://studiojinsei.com/`
- robots.txt のサイトマップURL: `https://studiojinsei.com/sitemap.xml`

#### 2. Vercel設定変更
**必須**: Vercelのドメイン設定で `www` → `www` なしへのリダイレクトを設定

1. Vercelダッシュボード → プロジェクト → 「Settings」→「Domains」
2. `www.studiojinsei.com` を選択
3. Redirect to: `studiojinsei.com` に設定

これにより：
- `https://www.studiojinsei.com/` にアクセス → 自動的に `https://studiojinsei.com/` にリダイレクト
- 301リダイレクト（恒久的）なのでSEO評価も引き継がれる

#### 3. Search Console 再登録
新しいプロパティを登録：
- URLプレフィックス: `https://studiojinsei.com`（wwwなし）
- 個人・会社アカウントの両方で再登録

### よくある質問

**Q: `www` ありで検索されたり、直接アクセスされたらどうなる？**

A: 問題ありません。
- Vercelが自動的に `www` なし にリダイレクト
- ユーザーは最終的に `https://studiojinsei.com/` にアクセスできる
- 検索エンジンも canonical URL とリダイレクトを理解し、検索結果には `www` なしが表示される

**Q: 検索結果に `www` ありが表示されることはある？**

A: ほぼありません。
- canonical URL が `https://studiojinsei.com/` に設定されている
- 301リダイレクトが設定されている
- → Googleは「正式なURLは www なし」と理解し、検索結果にも `www` なしを表示

**Q: リダイレクトのSEO影響は？**

A: 正しく設定すれば影響なし。
- 301リダイレクト（恒久的リダイレクト）はSEO評価を引き継ぐ
- むしろURL統一でSEO的に有利

### 結果
- ✅ すべてのURLを `www` なしに変更完了
- ⏳ Vercelのリダイレクト設定（要対応）
- ⏳ Search Console 再登録（要対応）

---
