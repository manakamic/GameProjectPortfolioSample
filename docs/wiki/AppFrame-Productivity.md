[Home](Home) > AppFrame > **量産性への工夫**

# 🚀 量産性への工夫

> AppFrame が「ゲームプロジェクトの量産」を支える仕組みを整理します。

---

## 🎬 シーン登録 + ライフサイクル自動管理

`IScene` インターフェースに 4 つの仮想関数(`OnEnter` / `Update` / `Draw` / `OnExit`)を絞り込み、
SceneManager が登録されたシーンのライフサイクルを自動で回します。

ゲーム本体プロジェクトは新しいシーンを実装して登録するだけで、
**Application → メインループ → シーン処理** までが既に動いている状態でスタートできます。

---

## 📄 データ駆動の共通機構

[nlohmann/json](https://github.com/nlohmann/json) ベースの `DataLoader` を AppFrame 側に持たせ、
敵 / ステージ / UI レイアウト / 会話などを JSON で外出しできるようにしています。

```mermaid
flowchart LR
    Planner[プランナー] -- 編集 --> Json["enemies.json"]
    Designer[デザイナー] -- 出力 --> Asset["png / wav"]
    Json --> Loader[DataLoader]
    Asset --> ResMgr[ResourceManager]
    Loader --> Game[ゲーム実装]
    ResMgr --> Game
```

詳細は [データフロー](Game-DataFlow) を参照。

---

## 📦 共通機構の再利用

リソース / 入力 / サウンド / UI といったどのゲームでも必要になる仕組みを AppFrame 側に持たせることで、
新タイトル開発時にも **同じ枠組み上で実装をスタートできます**。

- `ResourceManager`: 参照カウントによる解放管理
- `InputManager`: 論理キー(`Key::Jump`)による入力定義
- `UIManager`: Widget ベースの UI 部品
- `SoundManager`: BGM / SE の再生制御

---

### 関連ページ
- 🛠 同じ AppFrame: [概要](AppFrame-Overview) / [アーキテクチャ](AppFrame-Architecture) / [モジュール構成](AppFrame-Modules)
- 🎮 ゲーム側での活用: [主要システム](Game-Systems) / [データフロー](Game-DataFlow)
- 💡 アピール: [技術ハイライト](Tech-Highlights) / [チーム制作](Team-Collab)
