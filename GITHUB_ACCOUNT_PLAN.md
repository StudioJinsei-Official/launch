# GitHub アカウント構成計画

## 目標構成

```
【個人】rin5uron
  └── 個人プロジェクト・プライベート開発
  └── プロフィールに「ビジネス: @StudioJinsei」とリンク

【会社管理】studiojinsei-admin（新規作成）
  └── Organization「StudioJinsei」のオーナー
       └── 会社のリポジトリ
       └── チーム全体のポートフォリオ
```

**完全に独立、GitHubシステム上は無関係**

---

## Step 1: 会社用メールアドレスの準備

### 選択肢：

1. **独自ドメインのメール（推奨）**
   - 例: `admin@studiojinsei.com`
   - プロフェッショナル
   - 後で設定可能

2. **Gmail等の無料メール**
   - 例: `studiojinsei.official@gmail.com`
   - すぐ作成可能

---

## Step 2: 新しいGitHubアカウント作成

1. **現在のアカウントからログアウト**
   ```
   GitHub右上 → Sign out
   ```

2. **新規アカウント作成**
   - URL: https://github.com/signup
   - Email: 会社用メールアドレス
   - Username: `studiojinsei-admin` または `StudioJinsei-Official`
   - Password: 強力なパスワード（個人用とは別）

3. **プロフィール設定**
   - Name: StudioJinsei Admin
   - Bio: StudioJinsei management account
   - **重要**: Public profileは最小限に（後で隠す）

---

## Step 3: Organization作成

1. **新アカウントでログイン**

2. **Organizationを作成**
   - 右上アイコン → Your organizations → New organization
   - プラン: **Free** を選択
   - Organization name: `StudioJinsei`
   - Contact email: 会社用メールアドレス
   - This organization belongs to: **My personal account**

3. **Organization設定**

   **Settings → Member privileges:**
   - Base permissions: Read（または制限的に）
   - Member visibility: **Private**（メンバーを外部から隠す）

   **Settings → Profile:**
   - Display name: StudioJinsei / スタジオジンセイ
   - Description: 会社の説明
   - Website: https://studiojinsei.com
   - Email: 会社用メールアドレス

---

## Step 4: リポジトリを移行

### 方法A: 既存リポジトリを転送（推奨）

1. **rin5uronアカウントでログイン**

2. **リポジトリ転送**
   - `rin5uron/StudioJinsei` を開く
   - Settings → Danger Zone → Transfer ownership
   - New owner: `StudioJinsei`（Organization名）
   - 確認して転送

### 方法B: 新規作成してプッシュ

1. **新Organizationでリポジトリ作成**
   - Organization「StudioJinsei」で New repository
   - 名前: `studiojinsei.com` または `website`

2. **ローカルからプッシュ**
   ```bash
   cd /Users/rin5uron/Desktop/StudioJinsei/studiojinsei.com
   git remote set-url origin https://github.com/StudioJinsei/studiojinsei.com.git
   git push -u origin main
   ```

---

## Step 5: 1台のPCから2つのアカウントを使い分ける設定

### SSH鍵を2つ作成して自動切り替え

#### 5-1. SSH鍵を生成

```bash
# 個人用SSH鍵（既存の場合はスキップ）
ssh-keygen -t ed25519 -C "rin5uron@example.com" -f ~/.ssh/id_ed25519_personal

# 会社用SSH鍵（新規作成）
ssh-keygen -t ed25519 -C "admin@studiojinsei.com" -f ~/.ssh/id_ed25519_studiojinsei
```

#### 5-2. GitHubに公開鍵を登録

**個人アカウント（rin5uron）:**
```bash
# 公開鍵をコピー
cat ~/.ssh/id_ed25519_personal.pub | pbcopy

# GitHub → Settings → SSH and GPG keys → New SSH key
# Title: Personal Mac
# Key: ペースト
```

**会社アカウント（studiojinsei-admin）:**
```bash
# 公開鍵をコピー
cat ~/.ssh/id_ed25519_studiojinsei.pub | pbcopy

# GitHub → Settings → SSH and GPG keys → New SSH key
# Title: StudioJinsei Mac
# Key: ペースト
```

#### 5-3. SSH config設定

```bash
# SSH設定ファイルを編集
nano ~/.ssh/config
```

以下を追加：

```
# 個人アカウント用
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes

# 会社アカウント用
Host github.com-studiojinsei
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_studiojinsei
  IdentitiesOnly yes
```

保存: `Ctrl + O` → `Enter` → `Ctrl + X`

#### 5-4. リポジトリごとにアカウントを指定

**個人リポジトリの場合:**
```bash
cd /path/to/personal/repo
git remote set-url origin git@github.com-personal:rin5uron/repo-name.git
```

**会社リポジトリの場合:**
```bash
cd /Users/rin5uron/Desktop/StudioJinsei/studiojinsei.com
git remote set-url origin git@github.com-studiojinsei:StudioJinsei/studiojinsei.com.git
```

#### 5-5. ユーザー名・メールをリポジトリごとに設定

**会社リポジトリで:**
```bash
cd /Users/rin5uron/Desktop/StudioJinsei/studiojinsei.com
git config user.name "StudioJinsei"
git config user.email "admin@studiojinsei.com"
```

**個人リポジトリでは個人設定のまま**

#### 5-6. 動作確認

```bash
# 個人アカウント接続テスト
ssh -T git@github.com-personal
# → Hi rin5uron! と表示されればOK

# 会社アカウント接続テスト
ssh -T git@github.com-studiojinsei
# → Hi studiojinsei-admin! と表示されればOK
```

---

## Step 6: Vercel再接続

### 6-1. 現在の接続を確認

Vercelダッシュボード → StudioJinsei プロジェクト → Settings → Git

### 6-2. 新しいリポジトリに接続し直す

**方法A: プロジェクトを削除して再作成**
1. 既存プロジェクト削除（ドメイン設定はメモしておく）
2. 会社アカウント（studiojinsei-admin）でGitHub認証
3. `StudioJinsei/studiojinsei.com` をインポート
4. ドメイン設定を再度追加

**方法B: Git連携を変更**
1. Settings → Git → Disconnect
2. 会社アカウントでGitHub再認証
3. 新しいリポジトリを選択

### 6-3. ドメイン設定を確認

- `studiojinsei.com` が設定されているか確認
- DNS設定は変更不要（すでに設定済み）

---

## Step 7: rin5uronのプロフィール更新

個人アカウント（rin5uron）のプロフィールに追記：

```
Bio:
個人開発者
Business: @StudioJinsei

Website/Links:
https://github.com/StudioJinsei
```

---

## まとめ：日常の使い分け

### 自動で切り替わる仕組み

**会社のリポジトリで作業:**
```bash
cd /Users/rin5uron/Desktop/StudioJinsei/studiojinsei.com
git add .
git commit -m "update"
git push
# → 自動的にstudiojinsei-adminアカウントでpush
```

**個人のリポジトリで作業:**
```bash
cd /path/to/personal/project
git add .
git commit -m "update"
git push
# → 自動的にrin5uronアカウントでpush
```

**意識せず使い分けられます！**

---

## チェックリスト

- [ ] 会社用メールアドレス作成
- [ ] 新GitHubアカウント作成（studiojinsei-admin）
- [ ] Organization作成（StudioJinsei）
- [ ] Organization設定（メンバー非公開化）
- [ ] リポジトリ転送
- [ ] SSH鍵生成（会社用）
- [ ] GitHubにSSH鍵登録
- [ ] SSH config設定
- [ ] リポジトリのremote URL変更
- [ ] Git user設定（会社リポジトリ）
- [ ] SSH接続テスト
- [ ] Vercel再接続
- [ ] rin5uronプロフィール更新

---

## トラブルシューティング

### SSH接続エラー
```bash
# 詳細ログで確認
ssh -vT git@github.com-studiojinsei
```

### 間違ったアカウントでpushしてしまった
```bash
# リモートURL確認
git remote -v

# 正しいURLに変更
git remote set-url origin git@github.com-studiojinsei:StudioJinsei/repo-name.git
```

### コミッターが間違っている
```bash
# リポジトリ設定確認
git config user.name
git config user.email

# 修正
git config user.name "StudioJinsei"
git config user.email "admin@studiojinsei.com"
```
