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
