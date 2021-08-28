macOSマシン上で実行してください。

**Yarnを使用してください。npmは使用しないでください。**

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build --unnotarize
```

### Apple Silicon向けビルド(beta)

Apple Silicon搭載デバイスであれば、自動的に作成されます。

Intel x64 CPU搭載デバイスでは、`--withArm64`を使用してください。(`yarn build:all`でもビルドします)

Apple Silicon搭載デバイスであっても、Intel x64向けのビルドを作成します。これをスキップするためには`--skipX64`を使用してください。

**現時点では、Apple Silicon向けビルドでNotarizeは行われません。**

### 制限

完全なビルドにはXCode(XCode Command Line Tools)が必要です。無いままビルドした場合でもおそらくビルドは完了しますが、iTunesのNowPlayingが利用できません。

Notarizeが入ります。つまり、認証された(課金したとも言う)デベロッパによるキーチェーンが必要で一般環境からビルドすることができません。配布版はCutlsが行っています。
これを解除する場合`--unnotarize`を付与してください。**なお、試験実装なのでちゃんとNotarizeできているかどうかを保証しません。**

フォークを世に出す場合や、Cutlsが信用できない場合、自分でMac AppStoreに出す場合など、[自分でNotarizeする必要があるとき](https://kilianvalkhof.com/2019/electron/notarizing-your-electron-application/)、[それをCI等で自動化するとき](https://qiita.com/ktmouk/items/7fc27c9ad0e3caf7899d)。

## オプション

### 使い方

`someOption`を付与するには...

`yarn build --someOption`

### 一覧

* `unnotarize`  
Notarizeしません。

