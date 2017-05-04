WebAssembly backend

Chrome, Firefox等でそれなりに動くバックエンド。emscriptenを使うならば同じCのソースでasm.jsも吐けるので、IEにも一応対応可能。

計算部分はCで記述するので、仕組みの多くはWebGPUバックエンドと共有できる。関数の宣言部分などは異なる。CPU側からカーネルを叩くわけではなく、すべてCPU上で動くためCのソース上で計算関数を順に呼び出す記述を行う。

計算中に画面のフリーズを避けたいので、WebWorker上で走らせる。

# 環境構築

Emscriptenを活用する。

http://webassembly.org/getting-started/developers-guide/

適当なディレクトリにインストール
```
git clone https://github.com/juj/emsdk.git
cd emsdk
./emsdk install sdk-incoming-64bit binaryen-master-64bit
./emsdk activate sdk-incoming-64bit binaryen-master-64bit
```

pythonコマンドで立ち上がるpythonが2.7系である必要があるようだ。

シェルに環境変数を設定
```
source ./emsdk_env.sh
```

この状態だとemccコマンドが使える。

# MNISTサンプル

```
../../src/graph_builder/scripts/compile_webassembly.sh output/kernels_webassembly.c
```

# コンパイル処理
graph_builderはpython3系で動く一方、emccはpython2系が必要で、graph_builderからemccを呼び出すのに支障がある。
