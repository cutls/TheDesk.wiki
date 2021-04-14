# Build

You must run on **x64** Linux machine.

If you want to make Linux assets on other platform with electron.build server, use `electron-build` manually.

**Strongly recommend to use yarn, not npm**

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build
```

## Options

### Usage

you add option `someOption`...

Run `yarn build --someOption`

### List

* `onlyStore`  
Snapcraft assets(without update check)  
.deb, .zip assets made with this command also do not check update.
* `withStore`  
Snapcraft assets(without update check) assets and normal version

### Preset
The left side command has the same meaning of the right side.

`yarn build:all`: `yarn build --withStore`