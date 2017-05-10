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
python2コマンドで2系、python3コマンドで3系が動く環境が必要。

```
python3 convert.py fc --backend webassembly
```

内部でem++を呼び出してwebassemblyのコンパイルまでされる。(`output/kernels_webassembly.wasm`が出力)

`emsdk.sh`を実行すると、環境変数に`/usr/bin`が入ることによりシステムのpythonコマンド(2.7)が動くようになっている。`python2`コマンドで2系のpythonが起動する環境での実行が必要。

pyenvを使うなら
```
PATH=$HOME/.pyenv/shims
```
としてpyenvのpythonを有効にして、
```
pyenv local 3.6.0 2.7.6
```
でpython2コマンドで2系、python3コマンドで3系が動くようにする。

# asm.jsとの共用
WebAssemblyが使えない環境(IE)で、同じソースからコンパイルしたasm.jsコードにfallbackすることが可能。

コンパイルオプションを変えて2種類出しておき、WebAssemblyサポートがあるかどうかでロードするファイルを分岐するようにした。
適切なpolyfillのもとで、IE11がサポートできた。(typescriptをes3で出力、Promise,fetchのpolyfill)
