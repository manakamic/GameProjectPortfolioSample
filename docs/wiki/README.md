# 📂 Wiki テンプレートの使い方

このフォルダ(`docs/wiki/`)には GitHub Wiki に展開するための **テンプレ草稿** が入っています。
GitHub Wiki は本体リポジトリとは別の `<repo>.wiki.git` で管理されるため、
学生のみなさんは以下の手順で自分の作品の Wiki にテンプレを展開してください。

> ⚠ **URL のアカウント名について**
> README.md / Home.md / _Sidebar.md / _Footer.md 内の URL は、現在サンプルとして
> アカウント名 `manakamic` で固定値が入っています(`https://github.com/manakamic/...`)。
> ご自身のリポジトリで使う際は、これら 4 ファイル内の `manakamic` を
> **自分の GitHub アカウント名に一括置換** してください。
>
> ```powershell
> # 例: VSCode / 任意のエディタで4ファイルの「manakamic」を grep & 置換
> ```

---

## 🚀 セットアップ手順

### 1. GitHub 上で Wiki を有効化

1. リポジトリの **Settings** タブを開く
2. **Features** 欄の **Wikis** にチェックを入れる
3. リポジトリの **Wiki** タブに移動し、最初のページを 1 枚だけ作成
   (適当に `Home` という名前で保存するだけで OK)
   - これをしないと Wiki リポジトリが clone できません

### 2. Wiki リポジトリを clone

Wiki の URL は本体リポジトリの URL に `.wiki.git` を付けたものです。

```powershell
git clone https://github.com/{user}/{あなたのリポ}.wiki.git
```

### 3. テンプレをコピー

このフォルダ(`docs/wiki/`)の中身を、clone した `.wiki` フォルダにコピー:

```powershell
# このリポジトリのルートで
Copy-Item -Recurse -Force docs\wiki\* ..\{あなたのリポ}.wiki\
```

`README.md`(このファイル)は Wiki 側にコピーする必要はありません。
コピー対象は `Home.md` / `_Sidebar.md` / `_Footer.md` および各ページのみ。

### 4. 画像を Wiki にアップロード

画像は **Wiki にだけ置く方針** です(リポ本体には置きません)。
方法は 2 つあります:

#### 方法 A: ローカルから push
clone した `.wiki` フォルダに `images/` を作って画像を入れ、push:

```powershell
cd ..\{あなたのリポ}.wiki
mkdir images
# 画像をコピー
git add .
git commit -m "Add wiki images"
git push
```

#### 方法 B: GitHub の Wiki 編集画面で直接アップロード
Wiki のページ編集画面で画像をドラッグ&ドロップすると自動アップロードされます。
お手軽ですが、ファイル名と配置の管理がしにくくなるため、本格運用には A をおすすめ。

### 5. README から Wiki 画像を参照する形式

メインリポの `README.md` から Wiki の画像を参照するには、Raw URL を使います:

```
https://raw.githubusercontent.com/wiki/{user}/{repo}/images/xxx.png
```

例:
```markdown
![hero](https://raw.githubusercontent.com/wiki/your-account/MyGame/images/hero.png)
```

---

## 📂 ファイル一覧

| ファイル | 役割 | 状態 |
|---|---|---|
| `Home.md` | Wiki トップページ(二列ハブ構成) | ✅ 完成 |
| `_Sidebar.md` | 全ページに常設表示される目次 | ✅ 完成 |
| `_Footer.md` | 全ページ下部の共通フッター | ✅ 完成 |
| `AppFrame-Overview.md` | AppFrame 概要 | ✅ 完成 |
| `AppFrame-Architecture.md` | AppFrame アーキテクチャ図 | ✅ 完成 |
| `AppFrame-Modules.md` | AppFrame モジュール詳細 | ✅ 完成 |
| `AppFrame-Productivity.md` | 量産性への工夫 | ✅ 完成 |
| `Game-Overview.md` | ゲーム概要 / 売り | ✅ 完成 |
| `Game-Scenes.md` | シーン遷移図 | ✅ 完成 |
| `Game-Systems.md` | 主要システム / 実装の売り | ✅ 完成 |
| `Game-DataFlow.md` | データフロー | ✅ 完成 |
| `Game-Challenges.md` | 苦労した点と解決策 | ✅ 完成 |
| `Tech-Highlights.md` | 技術アピール | 🚧 これから |
| `Team-Collab.md` | チーム制作 | 🚧 これから |
| `Build-And-Run.md` | ビルド方法 | 🚧 これから |
| `Media-Gallery.md` | スクショ集 | 🚧 これから |
| `Credits.md` | クレジット | 🚧 これから |

---

## 🔄 メインリポと Wiki を同期する運用

- このフォルダ(`docs/wiki/`)は **草稿(下書き)** の置き場所
- 完成した内容は `.wiki` リポジトリへコピー & push
- 草稿側は **将来のリビルド・他作品流用用** に残しておく

> ⚠ **Wiki ページ名と本リポのファイル名は同じ** にしてください
> (URL 解決の都合上、ハイフン区切りの英字を厳守)

---

## 🧭 命名ルール

| 種別 | ルール | 例 |
|---|---|---|
| ファイル名 | アスキー / 英字ハイフン区切り | `AppFrame-Architecture.md` |
| 本文 / 見出し | 日本語 | `# 全体アーキテクチャ` |
| リンク表記 | 表示は日本語、URL は英字 | `[アーキテクチャ](AppFrame-Architecture)` |
