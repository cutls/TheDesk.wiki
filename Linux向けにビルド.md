# ビルド

Linux x64マシン上で実行してください。

electron.buildサーバを用いて他の環境からLinuxアセットを生成したい場合、`electron-build`コマンドを使用してください。

**Yarnを使用してください。npmは使用しないでください。**

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build
```

## オプション

### 使い方

`someOption`を付与するには...

`yarn build --someOption`

### 一覧

* `onlyStore`  
Snapcraft用のアセットを作ります。アップデートを確認しません。(**このコマンドで生成される.debや.zipも同様にアップデートを確認しません。**)
* `withStore`  
通常版とSnapcraft用のアセットです。Store版はアップデートを確認しません。

### プリセット

以下は同じ意味です。

`yarn build:all`: `yarn build --withStore`