You must run on macOS machine.

```sh
git clone https://github.com/cutls/TheDesk
cd TheDesk/app
yarn install

yarn build --unnotarize
```

### Apple Silicon support

Build for Apple Silicon is automatically made when your device is Apple Silicon installed.

`--withArm64`(or `yarn build:all`) to build on Intel x64 devices.

Apple Silicon devices also make build for Intel x64. To skip this, use `--skipX64`

**build for Apple Silicon is not notarized**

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