# GameProjectPortfolioSample

> **【ゲーム専門学校生 就職作品向け】README / Wiki の構成サンプル＆テンプレート**
> 以下は架空のゲーム作品「Project Phoenix」を題材にした README の実例です。
> テンプレートとしての使い方は [docs/wiki/README.md](docs/wiki/README.md) を参照してください。

---

<!-- ▼ ここから下は、学生がご自身の作品 README として真似することを想定した本体 ▼ -->

# 🎮 Project Phoenix

> 銀河の片隅で、忘れられた古代兵器が目覚める ―― 3D ハイスピードアクション

[![Wiki](https://img.shields.io/badge/詳細-Wiki-blue?logo=github)](https://github.com/manakamic/GameProjectPortfolioSample/wiki)
[![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D4?logo=windows)]()
[![IDE](https://img.shields.io/badge/IDE-VS%202026-5C2D91?logo=visualstudio)]()
[![Language](https://img.shields.io/badge/Language-C%2FC%2B%2B-00599C?logo=cplusplus)]()
[![Graphics](https://img.shields.io/badge/Graphics-DXLib-FF6B00)]()

---

## 📖 このゲームについて

プレイヤーは古代兵器「Phoenix」を駆る若き操縦士。
忘れられた遺跡に眠る記憶を辿り、銀河の運命を決める一戦に挑む――
**スタイリッシュな空中戦 × ダイナミックなレベル演出** が魅力の 3D ハイスピードアクション。

| 項目 | 内容 |
|---|---|
| ジャンル | 3D ハイスピードアクション |
| プレイ時間 | 約 15 分(1プレイ) |
| プレイヤー数 | 1 人 |
| 開発期間 | 6 ヶ月(2025/10 ～ 2026/03) |
| 開発人数 | 4 名(プログラマー × 2 / プランナー / デザイナー) |

> 🖼 スクリーンショット / プレイ動画は [Wiki: スクリーンショット集](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Media-Gallery) を参照

---

## ✨ ハイライト

- 🛠 **自作 Framework「AppFrame」を中核に開発** — ゲームプロジェクトを量産するためのひな形として設計
- 📊 **データ駆動設計** — プランナー / デザイナーがコードを触らずパラメータ調整可能([nlohmann/json](https://github.com/nlohmann/json) で JSON データを読み込み)
- 🎬 **シーン管理 / リソース管理 / 入力 / サウンド / UI** を Framework 側に集約 — ゲーム本体はゲームロジックに集中
- 🚀 **就活アピール軸** — 「設計力でゲーム量産を可能にする」を技術ハイライトの中心に

---

## 🔧 動作環境 / ビルド方法

| 項目 | 内容 |
|---|---|
| OS | Windows 11 |
| IDE | Visual Studio 2026 |
| 言語 | C / C++ (C++23) |
| グラフィックス | [DXライブラリ](https://dxlib.xsrv.jp/) |
| JSON ライブラリ | [nlohmann/json](https://github.com/nlohmann/json) |

最短ビルド手順:

1. リポジトリを clone する
2. `Phoenix.sln` を Visual Studio 2026 で開く
3. ソリューション構成を `Release / x64` に設定
4. `Phoenix` プロジェクトをスタートアッププロジェクトに設定して F5

> 🔧 詳細手順とトラブルシュート → [Wiki: ビルド方法](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Build-And-Run)

---

## 📚 詳しくは Wiki へ

採用担当の方も、これから真似する学生の方も、以下からどうぞ。

### 🛠 まずは AppFrame から(推奨ルート ★)
自作 Framework がどう設計され、なぜゲーム量産を可能にしたかを順に解説します。

1. [AppFrame とは](https://github.com/manakamic/GameProjectPortfolioSample/wiki/AppFrame-Overview)
2. [全体アーキテクチャ](https://github.com/manakamic/GameProjectPortfolioSample/wiki/AppFrame-Architecture)
3. [モジュール構成](https://github.com/manakamic/GameProjectPortfolioSample/wiki/AppFrame-Modules)
4. [量産性への工夫](https://github.com/manakamic/GameProjectPortfolioSample/wiki/AppFrame-Productivity)

### 🎮 ゲーム本体から見る
1. [ゲーム概要](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Game-Overview)
2. [シーン遷移](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Game-Scenes)
3. [主要システム](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Game-Systems)
4. [データフロー](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Game-DataFlow)
5. [苦労と解決策](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Game-Challenges)

### 📊 採用担当へのアピール
- 💡 [技術ハイライト](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Tech-Highlights)
- 🤝 [チーム制作の工夫](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Team-Collab)

### 🖼 メディア / クレジット
- 🖼 [スクリーンショット集](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Media-Gallery)
- 👥 [クレジット](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Credits)

---

<details>
<summary>

## 🗂 プロジェクト構成 <sup>▶ クリックで開く / 閉じる</sup>

</summary>

<br>

このリポジトリは **Visual Studio ソリューション形式** で、
**AppFrame(自作 Framework)** と **ゲーム本体** が **同じ sln 内に共存** する構造です。

```
GameProjectPortfolioSample/
├─ Phoenix.sln              ← Visual Studio Solution
├─ AppFrame/                ← 🛠 自作 Framework(ゲーム量産基盤)
│  ├─ src/
│  ├─ include/
│  └─ AppFrame.vcxproj
├─ Phoenix/                 ← 🎮 ゲーム本体
│  ├─ src/
│  ├─ data/                 ← プランナー / デザイナー成果物(CSV / 画像 / 音声)
│  └─ Phoenix.vcxproj
├─ ThirdParty/
│  └─ DxLib/                ← DXライブラリ
├─ docs/
│  └─ wiki/                 ← GitHub Wiki に展開するテンプレ草稿
├─ README.md                ← 👈 このファイル
└─ .gitignore
```

> 📐 詳細なディレクトリ / アーキテクチャ図(Mermaid)は [Wiki: アーキテクチャ](https://github.com/manakamic/GameProjectPortfolioSample/wiki/AppFrame-Architecture) を参照

</details>

---

## 📜 ライセンス

- 本作品は学生制作物のサンプルです
- 使用ライブラリ
  - [DXライブラリ](https://dxlib.xsrv.jp/) — 描画 / 入力 / サウンドの基盤
  - [nlohmann/json](https://github.com/nlohmann/json) — JSON データの読み込み(MIT License)
- そのほか素材については [Wiki: クレジット](https://github.com/manakamic/GameProjectPortfolioSample/wiki/Credits) を参照

---

## 👥 チーム / 担当

| 役割 | メンバー | 主な担当 |
|---|---|---|
| 🛠 プログラマー(自身) | [@your-account](https://github.com/manakamic) | **AppFrame 設計・実装** / プレイヤー操作 / カメラ |
| 🛠 プログラマー | [@member-b](https://github.com/) | 敵 AI / ステージ進行 / リザルト |
| 📝 プランナー | [@member-c](https://github.com/) | ゲームデザイン / レベル設計 / バランス調整 |
| 🎨 デザイナー | [@member-d](https://github.com/) | 3D モデル / UI / エフェクト |

---

<sub>このリポジトリは <a href="docs/wiki/README.md">構成サンプル</a> です。学生のみなさんが自身の作品 README として真似することを想定しています。</sub>
