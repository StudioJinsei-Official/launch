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
