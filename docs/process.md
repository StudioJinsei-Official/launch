# 作業履歴・プロセス

## 2026-01-10: フェーズ1・フェーズ2ブランチ作成・コーポレートサイト実装

### 実施内容

#### 1. ブランチ構成の整理

**目的**: 開発フェーズごとにブランチを分けて管理

**作成したブランチ**:
- `phase1`: フェーズ1用ブランチ（Google Analytics追加）
- `dev`: 開発用ブランチ（事業概要保存）
- `phase2`: フェーズ2用ブランチ（コーポレートサイト実装）

**現在のブランチ構成**:
- `main`: メインブランチ
- `phase1`: フェーズ1のブランチ
- `dev`: 開発ブランチ
- `phase2`: フェーズ2のブランチ（現在作業中）

#### 2. フェーズ1: Google Analytics追加

**ブランチ**: `phase1`

**実施内容**:
- Google Analytics（G-J1Z2QS2LFG）のスクリプトをindex.htmlに追加
- 非同期読み込みでパフォーマンスを最適化

**コミット**: `f154a62` - フェーズ1: Google Analytics追加

#### 3. 事業概要の保存

**ブランチ**: `dev`

**実施内容**:
- 事業概要（確定版）を `docs/business.md` に保存
- 事業コンセプト、4本柱、デザイン方針、スタンスを記載

**コミット**: `2169624` - 事業概要（確定版）を追加

#### 4. フェーズ2: コーポレートサイト実装

**ブランチ**: `phase2`

**実施内容**:

**HTML構造の更新**:
- 事業コンセプト（ヒーローセクション）を追加
- 事業構成：4本柱（Web事業、プロダクト販売、コンサルティング、事業経営）を実装
- スタンスセクションを追加
- お問い合わせセクションを追加
- SEOメタタグを事業内容に合わせて更新

**CSSデザイン実装**:
- デザイン方針に基づいたAppleライクなデザイン
- カラーパレット:
  - ベース: オフホワイト（`#faf9f6`）
  - メイン文字: ブラック/ダークグレー（`#1d1d1f`）
  - サブ: グレー階調（`#6e6e73`, `#86868b`, `#424245`）
- 余白を重視したレイアウト
- 線と余白で区切る構成
- グリッドを揃えたデザイン
- 1画面1メッセージの原則

**レスポンシブ対応**:
- タブレット（768px以下）対応
- モバイル（480px以下）対応
- フォントサイズと余白を調整

**コミット**:
- `b845b09` - フェーズ2: 事業概要に基づくコーポレートサイト実装
- `a109fc5` - docs: 空白のフォーマット調整

### 実装したデザイン方針

- Appleライクな洗練さ
- 余白を活かした構成
- クリーンで落ち着いた印象
- 説明しすぎないデザイン
- 信頼感のあるコーポレートデザイン
- デザイン会社らしい静かな強さ

### 次のアクション

- [ ] ブラウザで表示確認
- [ ] 必要に応じてデザイン調整
- [ ] お問い合わせフォームの実装（準備中）
- [ ] プロダクト紹介ページの追加検討

---

## 2025-12-15: Vercelドメイン移行完了・Google Search Console再登録

### 実施内容

#### 1. Vercelドメイン移行問題の解決

**発生した問題**: 会社アカウントでドメイン追加時に「別のVercelアカウントにリンクされている」エラー

**解決手順**:
1. Xserverドメインでネームサーバーを一時的に「XServer Domain」に変更
2. rin5uronのVercel → Domains → `studiojinsei.com` を削除
3. 会社のVercel → Domains で `studiojinsei.com` を追加
4. Xserverドメインでネームサーバーをvercelに戻す
   - NS1.VERCEL-DNS.COM
   - NS2.VERCEL-DNS.COM

**結果**: ✅ ドメイン移行完了、Valid Configuration

**詳細**: [error.md](./error.md#2025-12-15-vercelドメイン移行エラー) を参照

#### 2. Google Search Console 再登録

**登録URL**: `https://studiojinsei.com`（wwwなし）

**手順**:
1. Google Search Console にアクセス
2. 会社のGoogleアカウントでログイン
3. 「プロパティを追加」→「URLプレフィックス」
4. `https://studiojinsei.com` を入力
5. HTMLタグで認証
6. 認証メタタグをindex.htmlに追加
7. サイトマップ送信

### 最終的なドメイン設定

| 項目 | 値 |
|------|-----|
| メインドメイン | studiojinsei.com（wwwなし） |
| Vercel URL | launch-blond.vercel.app |
| GitHubアカウント | StudioJinsei-Official |
| ネームサーバー | NS1.VERCEL-DNS.COM, NS2.VERCEL-DNS.COM |

---

## 2025-12-14: Vercel移行（個人→会社アカウント）・ドメイン統一

### 実施内容

#### 1. Vercelアカウント移行

**目的**: 個人アカウント（rin5uron）から会社アカウント（StudioJinsei-Official）へ移行

**手順**:
1. 会社のGitHubアカウント（StudioJinsei-Official）でVercelにログイン
2. リポジトリ `launch` をインポート
3. デプロイ完了 → `launch-blond.vercel.app` が発行される

#### 2. ドメイン設定変更

**変更内容**: wwwありを廃止、wwwなしに統一

| 変更前 | 変更後 |
|--------|--------|
| studiojinsei.com + www.studiojinsei.com | studiojinsei.com のみ |

**手順**:
1. 旧Vercel（rin5uronアカウント）からドメイン削除
2. 新Vercel（会社アカウント）で `studiojinsei.com` のみ設定
3. `www.studiojinsei.com` は追加しない（wwwなしに統一）

**理由**: wwwはバグの温床になりやすく、モダンなサイトはwwwなしが主流

### 次のアクション

- [ ] Google Search Console 再登録（`https://studiojinsei.com`、wwwなし）
  - [ ] 会社アカウントで登録
  - [ ] 認証メタタグをindex.htmlに追加
  - [ ] サイトマップ送信
  - [ ] URL検査・インデックス登録リクエスト

---

## 2025-12-13: SEO対策・Google Search Console設定・ドメイン設定

### 実施内容

#### 1. SEOメタタグの追加
**ファイル**: `index.html`

追加したメタタグ：
- **キーワード**: StudioJinsei, スタジオジンセイ, Studio Jinsei, studiojinsei, スタジオ ジンセイ, studioJinsei, STUDIOJINSEI
- **説明文**: StudioJinsei（スタジオジンセイ）の公式サイト。新しいクリエイティブスタジオとして近日公開予定です。
- **robots**: index, follow（検索エンジンにインデックス許可）
- **googlebot**: index, follow
- **Open Graph タグ**: Facebook/SNS共有用
  - og:type, og:url, og:title, og:description, og:site_name, og:locale
- **Twitter Card タグ**: Twitter共有用
  - twitter:card, twitter:title, twitter:description
- **canonical URL**: 正規URL指定
- **language**: Japanese

#### 2. robots.txt の作成
**ファイル**: `robots.txt`

```txt
User-agent: *
Allow: /

Sitemap: https://studiojinsei.com/sitemap.xml
```

検索エンジンクローラーに全ページのクロールを許可。

#### 3. sitemap.xml の作成
**ファイル**: `sitemap.xml`

検索エンジンがサイト構造を理解しやすくするためのサイトマップ。
- URL: https://studiojinsei.com/
- 更新日: 2025-12-13
- 更新頻度: weekly
- 優先度: 1.0

#### 4. Vercel独自ドメイン設定

**使用ドメイン**: `studiojinsei.com`（エックスサーバーで取得）

**Vercel側の設定**:
1. プロジェクトの「Settings」→「Domains」へ
2. ドメイン `studiojinsei.com` を入力
3. Vercelが自動的に以下のDNS設定情報を表示：
   ```
   Type: A
   Name: @
   Value: 76.76.21.21

   Type: CNAME
   Name: www
   Value: cname.vercel-dns.com
   ```

**エックスサーバー側の設定**:
実際には**DNSレコードの手動追加は不要だった**。
- Vercelが自動的にドメイン設定を処理
- ドメインのステータスが自動的に「Valid Configuration」になった
- 数分で反映完了

**所感**:
- エックスサーバーで取得したドメインの場合、Vercelが自動でDNS設定を処理してくれるため楽だった
- お名前.comなど他のレジストラで取得した場合は、手動でDNSレコード追加が必要になる可能性がある
  - Aレコード: ホスト名 `@`, 内容 `76.76.21.21`
  - CNAMEレコード: ホスト名 `www`, 内容 `cname.vercel-dns.com`

**DNS反映時間**:
- 通常: 数分〜数時間
- 最大: 48時間

#### 5. Google Search Console 設定（初回 - www あり）

**登録方法**: URLプレフィックス（`https://www.studiojinsei.com/`）

**認証方法**: HTMLメタタグ
- 個人アカウント用: `<meta name="google-site-verification" content="5YN7XUxo9SIC95o5N-sv0FKXnCgyles6t1Yj5aQu2pk" />`
- 会社アカウント用: `<meta name="google-site-verification" content="Kd7kuwLQq61qxYUPzdS_UlXFqa76ZKkyTQww4RGp60I" />`

**実施した設定**:
1. プロパティ追加（URLプレフィックス）
2. メタタグ認証
3. サイトマップ送信: `sitemap.xml`
4. URL検査・インデックス登録リクエスト: `https://www.studiojinsei.com/`

**結果**:
- ✅ サイトマップ送信: 成功
- ⏳ URL検査: まだ反映されていない（インデックス待ち）

**問題点**:
- `www` ありで登録したが、モダンなサイトは `www` なしが主流
- `www` はエラーの温床になりやすい
- → `www` なしに統一することを決定

#### 6. URL統一変更（www あり → www なし）

**決定事項**: すべてのURLを `www` なし（`https://studiojinsei.com/`）に統一

**実施内容**:
1. Search Console認証メタタグを削除（両アカウント）
2. すべてのURLを `www` なしに変更：
   - sitemap.xml の `<loc>` タグ: `https://studiojinsei.com/`
   - index.html の canonical URL: `https://studiojinsei.com/`
   - index.html の Open Graph URL: `https://studiojinsei.com/`
   - robots.txt のサイトマップURL: `https://studiojinsei.com/sitemap.xml`

**次のステップ**:
1. Vercelのドメイン設定で `www` → `www` なしへのリダイレクト設定（要対応）
2. Search Console 再登録（`https://studiojinsei.com`、wwwなし）

**詳細**: [error.md](./error.md#2025-12-13-www-ありなし-url統一問題) を参照

#### 7. トラブルシューティング

**発生したエラー**:
サイトマップ送信時に「URLがプロパティ内にありません」エラー

**詳細**: [error.md](./error.md) を参照

**解決方法**:
Search Consoleが `https://www.studiojinsei.com/`（wwwあり）で登録されていたため、すべてのURLを統一：
- sitemap.xml の `<loc>` タグ
- index.html の canonical URL
- index.html の Open Graph URL
- robots.txt のサイトマップURL

→ すべて `https://www.studiojinsei.com/`（wwwあり）に修正

### Git コミット履歴

```
cc39b21 - Add company Google Search Console verification tag
0a48516 - Fix all URLs to use www subdomain for Search Console consistency
cf1a0a7 - Add error tracking document for troubleshooting history
```

### 次のアクション

- [ ] Vercelで `www` → `www` なしへのリダイレクト設定
- [ ] Search Console 再登録（`https://studiojinsei.com`、wwwなし）
  - [ ] 個人アカウントで再登録
  - [ ] 会社アカウントで再登録
  - [ ] サイトマップ送信
  - [ ] URL検査・インデックス登録リクエスト
- [ ] 数時間〜1日後にURL検査で再確認
- [ ] 数日後にGoogle検索で「StudioJinsei」「スタジオジンセイ」で実際に検索
- [ ] （オプション）Bing Webmaster Tools への登録

### 参考リンク

**Search Console（www あり - 旧）**:
- ~~個人: https://search.google.com/search-console/users?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F~~
- ~~会社: https://search.google.com/search-console/sitemaps?resource_id=https%3A%2F%2Fwww.studiojinsei.com%2F~~

**Search Console（www なし - 新）**:
- 個人: 再登録待ち
- 会社: 再登録待ち

---
