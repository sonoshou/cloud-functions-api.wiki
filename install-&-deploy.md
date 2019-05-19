## 0. 初期準備

### リポジトリのクローン

```shell
git clone https://github.com/sonoshou/cloud-functions-api.git
```



### その他

- Firebase-toolsのインストールがされていない場合
  - <https://github.com/sonoshou/cloud-functions-api/wiki/Firebase-tools>
- nvmについて知りたい場合
  - <https://github.com/sonoshou/cloud-functions-api/wiki/About-NVM>



## 1. Firebaseプロジェクトの作成

### 1-1. firebaseプロジェクトを追加

- **プロジェクト名**を記入
- アナリティクスの地域は、**日本**
- Cloud firestore のロケーションは、**マルチリージョン**



### 2-1. 使用するプロジェクトを指定

```shell
firebase use --add [project_id]
```

- コンソール上で作成したプロジェクトのIDを指定する。
- ログインできていない場合
  - <https://github.com/sonoshou/cloud-functions-api/wiki/Firebase-tools>



## 2. Google スプレッドシートのURLを指定

### 2-1. スプレッドシートの作成

- <https://github.com/sonoshou/cloud-functions-api/wiki/Google-Spread-Sheet>



### 2-2. ファイルの編集

- `functions/index.js` のファイルを編集する。

```javascript
# functions/index.js

gasUrl = ''
```



## 3. ローカルの立ち上げ



### 3-1. パッケージのインストール

```shell
# npm の場合
$ npm install

# yarn の場合
$ yarn install
```



### 3-2. ローカルで立ち上げる

```shell
firebase serve --only functions -o 0.0.0.0 -p 50000
```

- ホストとポートを指定する場合



## 4. firebase上にデプロイ

```shell
firebase deploy --only functions
```



## 5. （番外編）Batch処理

- <https://github.com/sonoshou/cloud-functions-api/wiki/Google-Cloud-Scheduler>