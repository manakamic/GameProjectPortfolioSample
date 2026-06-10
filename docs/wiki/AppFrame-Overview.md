[Home](Home) > AppFrame > **概要**

# 🛠 AppFrame とは

> ゲームプロジェクトを量産するための自作フレームワーク。
> Application 起動からメインループ・シーン管理までの骨格を提供し、
> ゲーム本体プロジェクトはこの骨格の上にシーンとゲーム固有のロジックを実装します。

---

## 🎯 目的

**「同じチームで複数のゲームを作るときに、毎回ゼロから組み直す部分を共通化したい」**
これが AppFrame の目的です。

AppFrame はライブラリ(便利関数集)ではなく **フレームワーク** として設計されています。
ゲーム本体プロジェクトは AppFrame が用意した骨格に乗る形で実装します。

骨格として提供しているもの:
- Application のエントリポイントと初期化フロー
- メインループ(入力 → 更新 → 描画 → VSync)
- シーンの登録・切替・ライフサイクル管理
- リソース / 入力 / サウンド / UI / データ読み込みの共通機構

---

## 🧱 立ち位置

このリポジトリは Visual Studio ソリューション形式で、
sln 内に **AppFrame プロジェクト** と **ゲームプロジェクト** が同居しています。

```mermaid
flowchart LR
    subgraph SLN["Phoenix.sln"]
        AF["🛠 AppFrame.vcxproj<br/>(static lib)"]
        Game["🎮 Phoenix.vcxproj<br/>(exe)"]
        Game -- 依存 --> AF
    end
    AF --> DXLib[("DXライブラリ")]
    AF --> Json[("nlohmann/json")]
```

- **AppFrame は static lib として独立ビルド**
- ゲーム本体は AppFrame のヘッダ / lib を参照
- ゲーム本体プロジェクトは `AppFrame::Application` を起点に起動

---

## 🧩 主要モジュール(概略)

| モジュール | 役割 |
|---|---|
| 🎬 SceneManager | シーンの登録・切替・ライフサイクル管理 |
| 📦 ResourceManager | テクスチャ / サウンドのロードとキャッシュ |
| 🎮 InputManager | キーボード / マウス / パッドの状態を統一 API で扱う |
| 🔊 SoundManager | BGM / SE の再生制御 |
| 🖥 Renderer | スプライト / テキスト / 図形 / 3D モデルの描画 |
| 🎨 UI | Widget / Label / Button などの UI 部品 |
| 📄 DataLoader | JSON データの読み込み(nlohmann/json 経由) |

詳細は [モジュール構成](AppFrame-Modules) を参照。

---

### 関連ページ
- 🏗 同じ AppFrame: [全体アーキテクチャ](AppFrame-Architecture) / [モジュール構成](AppFrame-Modules) / [量産性](AppFrame-Productivity)
- 🎮 ゲーム側でどう使われるか: [ゲーム概要](Game-Overview) / [主要システム](Game-Systems)
- 💡 採用担当向け: [技術ハイライト](Tech-Highlights)
