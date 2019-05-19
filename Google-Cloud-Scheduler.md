## Google Cloud Scheduler の設定方法

### 1-1. Google Cloud Scheduler を開く

- Google Cloud 上の Scheduler のページをブラウザで開く。



### 1-2. ジョブを作成する

- `[ジョブを作成]`を押下する。



### 1-3. ジョブの詳細を入力する

- 名前
- 説明（省略化）
- 頻度
- タイムゾーン
- ターゲット
- URL
- HTTPメソッド
- 本文

以上を記載する。

## サンプルの設定

### 設定内容

| 設定         | 内容                                        |
| ------------ | ------------------------------------------- |
| 頻度         | 34 12 * * *                                 |
| タイムゾーン | 日本                                        |
| ターゲット   | HTTP                                        |
| URL          | https://hogefuga.cloudfunctions.net/batch/3 |
| HTTPメソッド | PATCH                                       |
