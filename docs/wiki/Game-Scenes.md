[Home](Home) > Game > **シーン遷移**

# 🎬 シーン遷移

> AppFrame の `SceneManager` 上で動く、本作のシーン構成。

---

## 🔄 シーン構成と遷移

```mermaid
stateDiagram-v2
    [*] --> Title
    Title --> Tutorial : Start
    Tutorial --> Stage1 : 完了
    Stage1 --> Stage2 : クリア
    Stage2 --> Boss : 突入
    Boss --> Result : 撃破 / 撃墜
    Result --> Title : リトライ / 終了

    Stage1 --> Pause
    Stage2 --> Pause
    Boss --> Pause
    Pause --> Stage1 : 再開
```

---

## 📋 各シーンの役割

| シーン | クラス | 概要 |
|---|---|---|
| 🏠 Title | `TitleScene` | タイトル画面・メニュー選択 |
| 📘 Tutorial | `TutorialScene` | 操作練習用シーン |
| 🚀 Stage1 / Stage2 | `StageScene` | 本編ステージ(ステージ ID で切替) |
| 👹 Boss | `BossScene` | ボス戦専用シーン |
| 🏆 Result | `ResultScene` | リザルト表示 |
| ⏸ Pause | `PauseScene` | ポーズオーバーレイ(`SceneManager::Push` で重ねる) |

---

## 💡 シーン実装で工夫した点

(架空例として記載 — 自作品で工夫した点に置き換える項目)

- **共通ステージシーンの汎用化** — `StageScene` は JSON でステージ ID を受け取り、敵 / 地形 / BGM を切替
- **ポーズはスタックで重ねる** — `SceneManager::Push(PauseScene)` を使い、再開時に元の状態を保持
- **シーン間のデータ引き継ぎ** — 軽量な `SceneParam` 構造体で、リザルトにスコアを渡すなど

---

### 関連ページ
- 🎮 同じゲーム軸: [概要](Game-Overview) / [主要システム](Game-Systems) / [データフロー](Game-DataFlow) / [苦労と解決策](Game-Challenges)
- 🛠 AppFrame の SceneManager: [モジュール構成](AppFrame-Modules) / [アーキテクチャ](AppFrame-Architecture)
