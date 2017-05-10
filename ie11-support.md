Windows7,8だとデフォルトブラウザがIE11 (Edgeはインストール不可)なので、デモページとしては一応これにも対応したい場合がある。他のモダンブラウザはモバイル含め必要な機能を備えている(await, Promise, fetch, WebAssembly (Safari除く))。

backendはasm.jsが使える(WebWorkersは存在している)。

# 対応手順
## typescriptのコンパイルを`tsconfig.es5.json`に従って行わせる

```
tsc -p tsconfig.es5.json
```

## ページのHTMLファイル
ES5対応のwebdnn, polyfillを読み込ませる
```html
<script src="https://cdn.polyfill.io/v2/polyfill.min.js?features=es6,fetch"></script>
<script src="../../build/array_prototype/webdnn.es5.js"></script>
```
