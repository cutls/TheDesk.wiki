macOSマシン上で実行してください。

**Yarnを使用してください。npmは使用しないでください。**

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build --unnotarize
```

universalパッケージとしてビルドされるため、x64(Intel Mac)でもarm64(M1 Mac)でもネイティブに動作します。(`--skipUniversal`で作成しません)

`--withX64`や`--withArm64`でそれぞれ専用のパッケージを作成できます。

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

