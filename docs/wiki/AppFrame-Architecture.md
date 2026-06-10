[Home](Home) > AppFrame > **全体アーキテクチャ**

# 🏗 全体アーキテクチャ

> AppFrame の内部構造を **レイヤー / 依存関係 / 1 フレームの処理フロー** の 3 視点から見ます。

---

## 🧱 レイヤー構造

AppFrame は以下の 4 層に分かれています。
**下の層ほど外部ライブラリに近く、上の層ほどゲームロジックに近い** 設計。

```mermaid
flowchart TB
    subgraph L4["🎮 ゲーム層 (Phoenix プロジェクト)"]
        GameScenes["TitleScene / GameScene / ResultScene"]
    end
    subgraph L3["🧩 高レベルサービス層"]
        SceneMgr["SceneManager"]
        UI["UIManager"]
        DataLoader["DataLoader"]
    end
    subgraph L2["⚙ 低レベルサービス層"]
        ResMgr["ResourceManager"]
        InputMgr["InputManager"]
        SoundMgr["SoundManager"]
        Renderer["Renderer"]
    end
    subgraph L1["🔌 外部ライブラリ"]
        DXLib[("DXライブラリ")]
        Json[("nlohmann/json")]
    end

    L4 --> L3
    L3 --> L2
    L2 --> L1
    L4 -. 必要に応じて直接利用 .-> L1
```

**ポイント:**
- ゲーム層は AppFrame の骨格(Application / SceneManager)に乗る形で動く
- L3 / L2 のサービスを活用するのが基本、必要に応じて L1 を直接利用してもよい
- レイヤー境界はインクルードパスでも分離(`AppFrame/*/*.h` の公開ヘッダのみ提供、内部は `.cpp` に封印)

---

## 🔗 依存関係(主要クラス間)

```mermaid
flowchart LR
    App[Application] --> SceneMgr[SceneManager]
    App --> ResMgr[ResourceManager]
    App --> InputMgr[InputManager]
    App --> Renderer
    App --> UI[UIManager]
    SceneMgr --> Scene[IScene]
    Scene --> ResMgr
    Scene --> InputMgr
    Scene --> UI
    Scene --> DataLoader
    UI --> Renderer
    ResMgr --> DXLib[("DXライブラリ")]
    InputMgr --> DXLib
    Renderer --> DXLib
    SoundMgr --> DXLib
    DataLoader --> Json[("nlohmann/json")]
```

---

## ⏱ 1 フレームの処理シーケンス

```mermaid
sequenceDiagram
    participant App as Application
    participant SM as SceneManager
    participant Sc as CurrentScene
    participant IM as InputManager
    participant R as Renderer

    Note over App: フレーム開始
    App->>IM: Update()
    Note over IM: キー / マウス / パッド の状態を更新
    App->>SM: Update(dt)
    SM->>Sc: Update(dt)
    Sc->>IM: Pressed(Key::Jump)
    Sc-->>SM: 次シーンの遷移指示(必要なら)
    App->>R: Begin()
    App->>SM: Draw()
    SM->>Sc: Draw()
    Sc->>R: DrawSprite() / DrawText()
    App->>R: End()
    Note over App: フレーム終了 → VSync
```

---

## 🎬 シーン基底クラス(IScene)

```mermaid
classDiagram
    class IScene {
        <<interface>>
        +OnEnter() void
        +Update(dt float) void
        +Draw() void
        +OnExit() void
    }
    class SceneManager {
        -m_current : IScene
        -m_stack : vector~IScene~
        +Change(scene) void
        +Push(scene) void
        +Pop() void
        +Update(dt) void
        +Draw() void
    }
    class TitleScene
    class GameScene
    class ResultScene

    SceneManager o-- IScene : 保持
    IScene <|.. TitleScene
    IScene <|.. GameScene
    IScene <|.. ResultScene
```

各シーンは `IScene` を実装するだけで、
`SceneManager` が **OnEnter → Update → Draw → OnExit** のライフサイクルを自動で回します。

---

## 💡 設計上のポイント

- **制御の反転(IoC)**
  - SceneManager が `IScene` のライフサイクル(`OnEnter` → `Update` → `Draw` → `OnExit`)を呼ぶ
  - ゲーム側は「呼ぶ側」ではなく「呼ばれる側」に立つ = フレームワークの本質
- **DI 不使用、必要最小限のシングルトン**
  - 学生プロジェクトの規模では DI コンテナは過剰
  - 主要マネージャは `Application` 経由で取得する形に統一
- **インクルード階層を厳格にコントロール**
  - 上位レイヤーの公開ヘッダのみ提供、内部実装は `.cpp` に封印
- **共通機構は AppFrame 側でクラスとして提供**
  - シーン管理 / リソース管理 / 入力 / サウンド / UI / 描画 / データ読み込み

---

### 関連ページ
- 🛠 同じ AppFrame: [概要](AppFrame-Overview) / [モジュール構成](AppFrame-Modules) / [量産性](AppFrame-Productivity)
- 🎮 ゲーム側での実装例: [シーン遷移](Game-Scenes) / [主要システム](Game-Systems)
- 💡 アピール: [技術ハイライト](Tech-Highlights)
