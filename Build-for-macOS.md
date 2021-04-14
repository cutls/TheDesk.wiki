# Build

You must run on macOS machine.

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build --unnotarize
```

### Restriction with macOS build

Requires XCode(XCode Command Line Tools) to use iTunes NowPlaying

Built assets should be notarized after building by expensive Apple Developer user. To disable it, run with `--unnotarize`

## Options

### Usage

you add option `someOption`...

Run `yarn build --someOption`

### List

* `unnotarize`  
Without notarize