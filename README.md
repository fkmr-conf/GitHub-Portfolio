# データ分析・データサイエンス ポートフォリオ

Pythonを中心としたデータ分析・機械学習の学習成果をまとめています。  
公開データの探索的データ分析（EDA）から、Kaggleのコンペティションにおける機械学習モデルの構築・評価・アンサンブルまで、実際にデータを扱いながら取り組んできました。  

## 使用技術

* Python
* pandas
* NumPy
* matplotlib / seaborn
* scikit-learn
* XGBoost
* LightGBM
* CatBoost
* Optuna
* BigQuery SQL

## Projects

### 1. 健康・生活習慣と睡眠に関するデータ分析

公開データセットを用いて、睡眠時間・不眠症・睡眠時無呼吸症候群と、年齢・BMI・身体活動量・ストレスレベル・血圧などの関係を探索的に分析しました。

**主な分析**

* データの確認・前処理
* 相関分析
* Mutual Information（相互情報量）による特徴量の関連性分析
* BMIによる層別化
* 特徴的なデータ集団の探索
* K-meansによるクラスタリング
* Cramér's Vによるカテゴリ変数間の関連性の確認
* 部分相関による共変量を統制した関連性の確認

**使用技術**

Python / pandas / scikit-learn / seaborn / pingouin

👉 [Notebookを見る](https://www.kaggle.com/code/marikof/eda-lifestyle-and-sleep-patterns)

---

### 2. スマートフォン依存の予測（Predicting Smartphone Addiction）

Kaggle Playground Series - Season 6, Episode 8（2026年8月）

スマートフォンの利用時間や生活習慣などのデータを用いて、スマートフォン依存の有無を予測する二値分類モデルを構築しました。

評価指標：ROC-AUC

**主な分析（Notebook①：探索的データ分析）**

* 目的変数および各特徴量の分布の確認
* Train / Test間の分布の比較
* 欠損率および特徴量間の相関関係の確認
* 数値・カテゴリ特徴量の組み合わせによる交互作用の探索
* 分析結果に基づく特徴量候補の検討

**主な取り組み（Notebook②：モデル構築・評価）**

* XGBoost・LightGBM・CatBoostのBaseline比較
* 特徴量の単体追加・累積追加・除外による有効性の検証
* データリークを防ぐためのfold内でのTarget Encoding
* Optunaを用いた段階的なハイパーパラメータ調整
* OOF予測を用いたBlend比率の探索およびStackingの検証

**主な結果**

| モデル | Baseline CV | 調整後CV |
|---|---:|---:|
| XGBoost | 0.963042 | 0.967785 |
| LightGBM | 0.962328 | 0.967665 |

※ CVは5foldのROC-AUC平均。

| アンサンブル手法 | Public LB | Private LB |
|---|---:|---:|
| Blend | 0.96925 | 0.96901 |
| LR Stacking | 0.96926 | 0.96901 |

BlendとStackingはいずれも単体モデルを上回りましたが、両者の間に明確な性能差は確認できませんでした。

※ コンペ終了後の評価手順の見直し・追加検証およびLate Submissionの結果を含みます。

**使用技術**

Python / pandas / NumPy / matplotlib / seaborn / scikit-learn / XGBoost / LightGBM / CatBoost / Optuna

👉 [Notebook①：探索的データ分析（EDA）を見る](https://www.kaggle.com/code/marikof/portfolio-eda-predicting-smartphone-addiction)

👉 [Notebook②：モデル構築・評価を見る](https://www.kaggle.com/code/marikof/portfolio-cmp-predicting-smartphone-addiction)


---

### 3. 従業員の離職予測（Predicting Employee Attrition）

[Kaggle Playground Series - Season 6, Episode 12（2026年12月）](https://www.kaggle.com/competitions/playground-series-s6e12)

従業員の属性・勤務状況・人事評価などのデータを用いて、離職の有無を予測する二値分類モデルを構築しました。

評価指標：ROC-AUC

**主な取り組み**

* XGBoost・LightGBM・CatBoost・TabM・GLMによるモデル構築
* Cross-fittingによるGLM-offsetを用いたモデルの学習
* モデル間の予測差を特徴量としたResidual Stacking
* Dynamic Weightingによる動的な重み付けの検証
* Pairwise Rankingおよび非線形メタモデルによるStackingの比較
* OOF予測の相関分析によるアンサンブルの改善余地の評価

**モデル構成（最高CVを達成したResidual Stacking）**

```mermaid
flowchart TD
    A[学習データ] --> B[GLM]
    A --> C["通常学習<br/>XGBoost / LightGBM / CatBoost / TabM"]
    A --> D["GLM-offset学習<br/>XGBoost / LightGBM / CatBoost / TabM"]
    B -->|初期logit| D

    B --> E["GLMのOOF予測"]
    C --> F["通常版のOOF予測"]
    D --> G["Offset版のOOF予測"]

    E --> H["メタ特徴量の構築<br/>GLMを基準とした予測差<br/>通常版とOffset版の予測差"]
    F --> H
    G --> H

    H --> I["Residual Stacking<br/>正則化ロジスティック回帰"]
    I --> J["最終予測"]

    classDef glm fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef boost fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef meta fill:#f3e8ff,stroke:#9333ea,color:#581c87
    class B,E glm
    class C,D,F,G boost
    class H,I,J meta
```
