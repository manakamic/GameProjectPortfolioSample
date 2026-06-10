# 🎮 Project Phoenix - Wiki

> 3D ハイスピードアクション / Visual Studio 2026 × C/C++ × DXライブラリ
> 自作 Framework「AppFrame」を中核とした、**ゲーム量産基盤 + ゲーム本体** のセット

![hero](images/hero.png)

---

## 🗺 このページから全体に飛べます

このプロジェクトは **2 つの主役** で構成されています。
お好きな順番で読み進めてください 👇

### 🛠 まずは AppFrame から(推奨ルート ★)

自作 Framework がどのように設計され、なぜゲーム量産を可能にしたのかを順に解説します。

| # | ページ | 概要 |
|---|---|---|
| 1 | [AppFrame とは](AppFrame-Overview) | Framework の誕生と目的 |
| 2 | [全体アーキテクチャ](AppFrame-Architecture) | レイヤー構造と依存関係(Mermaid 図) |
| 3 | [モジュール構成](AppFrame-Modules) | Scene / Resource / Input / Sound / UI |
| 4 | [量産性への工夫](AppFrame-Productivity) | テンプレ・データ駆動・抽象化 |

### 🎮 ゲーム本体から見る

Framework の上に乗ったゲーム本作「Project Phoenix」の解説です。

| # | ページ | 概要 |
|---|---|---|
| 1 | [ゲーム概要](Game-Overview) | ゲームの売り(プログラミング起点も含む) |
| 2 | [シーン遷移](Game-Scenes) | タイトル ～ リザルト(Mermaid 図) |
| 3 | [主要システム](Game-Systems) | プレイヤー / 敵 / ステージ / UI + 実装の売り |
| 4 | [データフロー](Game-DataFlow) | プランナー JSON → 実装 |
| 5 | [苦労と解決策](Game-Challenges) | 実装中の問題とどう向き合ったか |

---

## 📊 横断テーマ

両方を読んだあと、あるいは時間が無い方はこちらだけでも:

- 💡 **[技術ハイライト](Tech-Highlights)** — 採用担当への技術アピール
- 🤝 **[チーム制作の工夫](Team-Collab)** — 役割分担、Git 運用、苦労と解決策

---

## 📁 リソース

- 🔧 [ビルド方法](Build-And-Run)
- 🖼 [スクリーンショット集](Media-Gallery)
- 👥 [クレジット](Credits)

---

## 🧭 サイトマップ

```mermaid
flowchart TD
    Home["🏠 Home<br/>(二列ハブ)"]

    subgraph AF["🛠 AppFrame 軸"]
        AF1[概要]
        AF2[アーキテクチャ]
        AF3[モジュール]
        AF4[量産性]
    end

    subgraph GM["🎮 ゲーム本体軸"]
        G1[概要]
        G2[シーン遷移]
        G3[主要システム]
        G4[データフロー]
        G5[苦労と解決策]
    end

    subgraph CR["📊 横断"]
        T1[技術ハイライト]
        T2[チーム制作]
    end

    subgraph RS["📁 リソース"]
        R1[ビルド方法]
        R2[スクショ集]
        R3[クレジット]
    end

    Home --> AF
    Home --> GM
    Home --> CR
    Home --> RS

    AF2 <-.相互リンク.-> G2
    AF3 <-.相互リンク.-> G3
    AF4 -.活用例.-> T1
```

---

## 🔗 メインリポジトリへ

- 📘 [README に戻る](https://github.com/manakamic/GameProjectPortfolioSample)
- 🐛 [Issues](https://github.com/manakamic/GameProjectPortfolioSample/issues)
