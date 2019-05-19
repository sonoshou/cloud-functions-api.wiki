## 概要

- firebase を コンソール上から操作するための npm モジュール

## Firebase-tools の準備

### Firebase-tools のインストール

```shell
# npmの場合
npm install -g firebase-tools

# yarnの場合
yarn add global firebase-tools
```

### Firebaseにログイン

```shell
firebase login

# 環境上難しい場合はこちら
firebase login --no-localhost
```

### Firebaseのプロジェクトを表示

```shell
firebase list
```

