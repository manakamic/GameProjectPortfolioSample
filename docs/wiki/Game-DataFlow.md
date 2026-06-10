[Home](Home) > Game > **データフロー**

# 📄 データフロー

> プランナー / デザイナーの成果物が、ゲーム本体にどう取り込まれるかを示します。

---

## 🔄 全体のフロー

```mermaid
flowchart LR
    Planner["📝 プランナー"] -- 編集 --> DataJson["data/*.json"]
    Designer["🎨 デザイナー"] -- 出力 --> Asset["assets/*.png<br/>assets/*.wav"]

    DataJson --> Loader[DataLoader]
    Asset --> ResMgr[ResourceManager]

    Loader --> GameSys["ゲームシステム"]
    ResMgr --> GameSys

    GameSys --> Frame["フレーム描画"]
```

---

## 📁 データの内訳

| データ種別 | ファイル例 | 編集者 | 内容 |
|---|---|---|---|
| 敵パラメータ | `data/enemies.json` | プランナー | HP / 移動速度 / ダメージ / スコア |
| ステージ | `data/stages/stage01.json` | プランナー | 敵配置 / 地形 / ギミック / BGM |
| UI レイアウト | `data/ui/hud.json` | デザイナー / プランナー | パーツ位置 / サイズ / テキスト |
| 会話 | `data/dialogs/boss01.json` | プランナー | 台詞 / タイミング |
| プレイヤー挙動 | `data/player.json` | プランナー | 速度 / ジャンプ力 / 慣性 |

---

## 💡 データ駆動の売り

(架空例として記載)

- **プランナー / デザイナーが C++ ビルドなしで調整可能**
- ビルド時間がかかる C++ プロジェクトで、**試行錯誤の速度を上げる** ことを意識
- JSON スキーマを社内で共有しておくと、編集時のミスが減る

---

### 関連ページ
- 🎮 同じゲーム軸: [概要](Game-Overview) / [シーン遷移](Game-Scenes) / [主要システム](Game-Systems) / [苦労と解決策](Game-Challenges)
- 🛠 AppFrame の DataLoader: [モジュール構成](AppFrame-Modules) / [量産性](AppFrame-Productivity)
