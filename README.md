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

### 2. Predicting Student Health Risk

Kaggle Playground Seriesの「Predicting Student Health Risk」に参加し、学生の健康状態（`health_condition`）を予測するモデルを構築しました。

**主な取り組み**

* 探索的データ分析（EDA）
* 欠損値の確認・補完
* 特徴量エンジニアリング
* XGBoost / LightGBMによるモデル構築
* Optunaを用いたハイパーパラメータ最適化
* Cross Validationによるモデル評価
* Out-of-Fold（OOF）予測の作成
* XGBoostとLightGBMのblend / Stacking
* CVスコアとLeaderboardの比較

Feature Engineeringでは、Leaderboardを基準として特徴量を選択する方法に加え、Cross Validationを基準として特徴量を選択する方法も試しました。

最終的には、異なる特徴量セットを使用したXGBoostとLightGBMの予測をStackingし、単一モデルや単純なblendとの性能を比較しました。

**使用技術**

Python / pandas / scikit-learn / XGBoost / LightGBM / Optuna

👉 [Kaggle Notebook（EDA）を見る](https://www.kaggle.com/code/marikof/eda-predicting-student-health-risk)

👉 [Kaggle Notebook（モデル構築・提出）を見る](https://www.kaggle.com/code/marikof/portfolio-17-predicting-student-health-risk)


---

## About

データを用いて課題を整理し、探索・仮説検証・モデル構築・評価まで一連の流れで取り組むことを目標に学習しています。

今後も、統計・機械学習の知識を深めながら、実務で活用できるデータ分析スキルの向上に取り組んでいきます。
