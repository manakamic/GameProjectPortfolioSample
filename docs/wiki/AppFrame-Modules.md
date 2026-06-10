[Home](Home) > AppFrame > **モジュール構成**

# 🧩 モジュール構成

> AppFrame の主要モジュールごとの責務と、ゲーム側からの使用例。

---

## 📋 モジュール一覧

| モジュール | 責務 | 主要クラス |
|---|---|---|
| 🎬 SceneManager | シーンの登録・切替・ライフサイクル管理 | `SceneManager` / `IScene` |
| 📦 ResourceManager | テクスチャ / サウンドのロードとキャッシュ | `ResourceManager` / `Texture` / `Sound` |
| 🎮 InputManager | 入力の状態取得を統一 API に | `InputManager` / `KeyConfig` |
| 🔊 SoundManager | BGM / SE 再生制御 | `SoundManager` |
| 🖥 Renderer | スプライト / テキスト / 図形 / 3D モデルの描画 | `Renderer` / `Camera` |
| 🎨 UIManager | Widget / Label / Button などの UI 部品 | `Widget` / `Label` / `Button` |
| 📄 DataLoader | JSON データの読み込み | `DataLoader` / `JsonLoader` |

---

## 🎬 SceneManager

**責務**
- 現在シーンの保持と切替
- シーンスタック(ポーズ画面の上に重ねる等)
- ライフサイクル管理(`OnEnter` / `OnExit`)

**ゲーム側からの使い方**

```cpp
// ゲーム側で IScene を実装
class TitleScene : public AppFrame::IScene {
public:
    void OnEnter() override     { /* ロゴ表示 */ }
    void Update(float dt) override {
        if (Input::Pressed(Key::Start)) {
            SceneManager::Change<GameScene>();
        }
    }
    void Draw() override        { /* タイトル描画 */ }
    void OnExit() override      { /* リソース解放 */ }
};
```

詳細クラス図は [アーキテクチャ](AppFrame-Architecture) を参照。

---

## 📦 ResourceManager

**責務**
- テクスチャ / サウンドの読み込みとキャッシュ
- 同じファイルを複数回 Load しても二重ロードしない
- シーン切替時の解放管理(参照カウント)

**使用例**

```cpp
auto handle = ResourceManager::Instance().LoadTexture("player.png");
Renderer::DrawSprite(handle, x, y);
```

---

## 🎮 InputManager

**責務**
- キーボード / マウス / ゲームパッドの状態を統一 API で取得
- `Pressed`(押下瞬間) / `Held`(押下中) / `Released`(離した瞬間)を区別
- 論理キー(`Key::Jump`)で扱える

**使用例**

```cpp
if (Input::Pressed(Key::Jump)) {
    player.Jump();
}
```

キーコンフィグ画面は `KeyConfig` を差し替えるだけで実現可能。

---

## 🔊 SoundManager

**責務**
- BGM のフェードイン / アウト
- SE のチャンネル管理
- 音量設定の保持と永続化

---

## 🖥 Renderer

**責務**
- スプライト / テキスト / 図形 / 3D モデルの描画
- カメラ管理

---

## 🎨 UIManager

**責務**
- Widget 基底クラスとレイアウト
- Label / Button / Image などの基本部品
- イベント(クリック / ホバー)の伝搬

レイアウト情報は JSON で外出し可能 → DataLoader と連携。

---

## 📄 DataLoader

**責務**
- JSON ファイルの読み込み([nlohmann/json](https://github.com/nlohmann/json) を使用)
- データ駆動の中核モジュール

**使用例**

```cpp
struct EnemyParams {
    float hp;
    float speed;
    int   score;
};

auto enemies = DataLoader::LoadList<EnemyParams>("data/enemies.json");
```

```json
// data/enemies.json
[
  { "hp": 100, "speed": 2.0, "score":  50 },
  { "hp": 200, "speed": 1.5, "score": 100 }
]
```

---

### 関連ページ
- 🛠 同じ AppFrame: [概要](AppFrame-Overview) / [アーキテクチャ](AppFrame-Architecture) / [量産性](AppFrame-Productivity)
- 🎮 ゲーム側での利用例: [主要システム](Game-Systems) / [データフロー](Game-DataFlow)
