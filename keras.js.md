WebDNNの先行事例であるkeras.js情報

https://github.com/transcranial/keras-js

# モデル変換

オフラインで行う処理は、hdf5フォーマットのウェイトファイルを読み取ってフォーマット変換することだけ。出力される"*_metadata.json"を見ると、次のようなレコードの羅列になっている。

```javascript
{"layer_name": "conv1", "weight_name": "conv1_W:0", "offset": 0, "length": 9408, "shape": [7, 7, 3, 64], "type": "float32"}
```

すなわち、ウェイトファイル内の行列を生でconcatしたあと、その形状などを別ファイルに書き出しているだけと思われる。ファイルサイズもほとんど変わらない。

実行時には、モデル定義ファイル(json)および上記のウェイト関連の2ファイルを読み込むことでモデルを構成している。オフラインではモデル構造を見ないので、最適化はできない。kerasのレイヤーとjavascriptで実装されたレイヤーが1対1対応して計算処理を進めているようだ。

keras.jsにとって既知のレイヤーのみで構成されたkerasモデルの変換は容易。python上でモデルオブジェクトに対し`model.to_json()`を呼んでグラフをjsonとして吐き、`model.save_weights('resnet50.hdf5')`でウェイトファイルを書き出し、これを単純なコマンドで変換するだけ。

なお、モデル実行のコールバックにPromiseを使っているが、Polyfillが内蔵されておりIE11でも動く。
