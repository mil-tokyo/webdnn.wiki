Windows7,8だとデフォルトブラウザがIE11 (Edgeはインストール不可)なので、デモページとしては一応これにも対応したい場合がある。他のモダンブラウザはモバイル含め必要な機能を備えている(await, Promise, fetch, WebAssembly (Safari除く))。

backendはasm.jsが使える(WebWorkersは存在している)。

# 対応手順
## typescriptのコンパイルを`tsconfig.es5.json`に従って行わせる

```
tsc -p tsconfig.es5.json
```

## ユーザコードがES6+の機能を使用している場合
babelのセットアップ
```
npm install babel-cli babel-preset-env babel-preset-es2015 babel-plugin-transform-regenerator
```

babelでのコードの変換
```
babel descriptor_run_resnet.js --out-file descriptor_run_resnet.es5.js --presets env,es2015 --plugins transform-regenerator
```

ページのHTMLファイルの変更

ES5対応のwebdnn, babelのpolyfillを読み込ませる
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-polyfill/6.23.0/polyfill.min.js"></script>
<script src="https://cdn.polyfill.io/v2/polyfill.min.js?features=es6,fetch"></script>
<script src="../../build/array_prototype/webdnn.es5.js"></script>
```

## ユーザコードがES5対応の場合
ページのHTMLファイルの変更

ES5対応のwebdnn, polyfillを読み込ませる
```html
<script src="https://cdn.polyfill.io/v2/polyfill.min.js?features=fetch"></script>
<script src="../../build/array_prototype/webdnn.es5.js"></script>
```