WebAssembly backend

Chrome, Firefox等でそれなりに動くバックエンド。emscriptenを使うならば同じCのソースでasm.jsも吐けるので、IEにも一応対応可能。

計算部分はC++で記述するので、仕組みの多くはWebGPUバックエンドと共有できる。関数の宣言部分などは異なる。CPU側からカーネルを叩くわけではなく、すべてCPU上で動くためC++のソース上で計算関数を順に呼び出す記述を行う。

CではなくC++なのは、行列計算ライブラリEigenの行列積コードを用いるため。x86等を対象に最適化されたものをwebassemblyにコンパイルしているとはいえ、ナイーブに書くより数倍速い。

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

この状態だとem++コマンドが使える。

Eigenのダウンロード

```
wget http://bitbucket.org/eigen/eigen/get/3.3.3.tar.bz2
tar jxf 3.3.3.tar.bz2
```

シェルに環境変数を設定
```
export CPLUS_INCLUDE_PATH=$PWD/eigen-eigen-67e894c6cd8f
```

( CPLUS_INCLUDE_PATH/Eigen にインクルードすべきファイルが存在している状態にする)

# MNISTサンプル
graph_builderはpython3系で動く一方、emccはpython2系が必要で、graph_builderからemccを呼び出すのに支障がある。

python3.6が有効なシェルで
```
python convert.py fc --backend webassembly
```

実行すると、
```
Compile with
../../src/graph_builder/scripts/compile_webassembly.sh output/kernels_webassembly.cpp 17825792
```
というようなメッセージが表示されるので、それに従いem++が有効なシェルで

```
../../src/graph_builder/scripts/compile_webassembly.sh output/kernels_webassembly.cpp 17825792
```

これでコンパイルがなされる。第2引数の数値は、確保するメモリの量を表す。
