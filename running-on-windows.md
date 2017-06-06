# Windows環境で、python側ツールを実行するための環境設定

バージョン
- Windows 8
- Anaconda 4.4.0 (python 3.6)
- Emscripten 1.35.0

## Anacondaのセットアップ
https://www.continuum.io/downloads からダウンロード・インストール。パスをシステムに追加するかどうかは任意。

必要に応じて、`chainer`、`keras`等のdeep learningパッケージをインストールする。Anacondaのマニュアルを参照。


## Emscriptenのセットアップ
http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html から、"Emscripten SDK Offline Installer (emsdk-1.35.0-full-64bit.exe)"をダウンロードし、インストール。
インストール時のオプションで、"emcc"コマンドへのパスはシステムに追加するが、"python"コマンドへのパスは追加しない。(Anacondaのpython3と衝突するため)

## Eigenのセットアップ
http://eigen.tuxfamily.org/index.php?title=Main_Page よりEigenをダウンロードして解凍。

## python利用のための設定
`python3`コマンドで、Anacondaでインストールされたpython環境(3.6.x)が起動しなければならない。そのため、カレントディレクトリにファイル`python3.bat`を設置し、内容は以下のようにする。
```
"C:\ProgramData\Anaconda3\python.exe" %*
```

"python"コマンドで、Emscriptenにバンドルされているpython環境(2.7.x)が起動しなければならない。そのため、カレントディレクトリにファイル`python.bat`を設置し、内容は以下のようにする。
```
set CPLUS_INCLUDE_PATH=PATH\TO\EIGEN
"C:\Program Files\Emscripten\python\2.7.5.3_64bit\python.exe" %*
```

具体的なパスは、Emscriptenのバージョンや設定で異なる。`PATH\TO\EIGEN`は、eigenを解凍したディレクトリに置き換える。ファイル`PATH\TO\EIGEN\Eigen\Dense`が存在すべき。


## 動作確認
サンプルファイル`hello.cpp`を以下の内容で作成。

```
#include <Eigen/Dense>
#include <iostream>

int main()
{
  std::cout << "hello world" << std::endl;
  return 0;
}

```

WebAssemblyへのコンパイルができることを確認

```
em++ hello.cpp -O3 -s WASM=1 -o hello.html
```

これで、`hello.wasm`, `hello.html`などが生成されればEmscriptenは正常に動作している。

## graph transpilerのインストール
Anacondaのpython環境に、graph transpilerをインストールする。

webdnnをクローンしたトップディレクトリにおいて

```
python3 setup.py install
```

を実行する。ここで、カレントディレクトリにすでに述べた`python3.bat`が必要。

## サンプルの実行
```
cd example/mnist
python3 train_mnist_chainer.py
```

カレントディレクトリにすでに述べた`python.bat`, `python3.bat`が必要。

各backend用のgraph descriptorが出力される。Emscripten 1.35では、`before.js`, `load-wasm-worker.js`というファイルがカレントディレクトリに追加でできるため、手動で出力ディレクトリに移動する必要がある。
