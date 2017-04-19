Chainerのモデルを本フレームワークで使えるよう変換する機構

# Chainer自体の計算グラフ生成機構
Chainerでは、あるVariableが関与している計算グラフをgraphvizの形式に出力する機能があり、これを改造することで取り出すのが合理的と思われる。

http://docs.chainer.org/en/latest/reference/graph.html

Chainer 1.23準拠での計算グラフ取り出し例

```python
import chainer
import chainer.computational_graph
link=chainer.links.model.vision.resnet.ResNet50Layers()
data=np.random.rand(1, 3, 224, 224).astype(np.float32)#dummy image
prob=link(data)["prob"]#Variable (1, 1000)
graph=chainer.computational_graph.build_computational_graph([prob])
graph.nodes
# [ <variable at 0x7efcb43efda0>,
#  <chainer.functions.activation.relu.ReLU at 0x7efcb43efdd8>,
#  <variable at 0x7efcb43efe10> ...
graph.edges
# [ (<variable at 0x7efcb43cd710>,
#  <chainer.functions.normalization.batch_normalization.BatchNormalizationFunction at 0x7efcb43cd940>),
# (<variable W>,
#  <chainer.functions.connection.convolution_2d.Convolution2DFunction at 0x7efc73622550>),
graph.dump()
# dot-format text
```

nodes, edgesがグラフに関与するVariable, Functionインスタンスへの参照を持っている。これらをたどることで、計算グラフを操作できる。固定のウェイトもVariable型で与えられる。VariableのnameがNoneでなければウェイトであると考えてよい(公式マニュアルに書いてあるかは不明)。名前がなくて、どこからも生成されないVariableは入力変数ということになる。

# グラフ変換
グラフのノード・エッジをたどって自前の内部表現への変換を行う。

ノードはVariableまたはFunction。 isinstance(n, chainer.functions.math.basic_math.Add) のようにして型を識別し、固有のプロパティを読んで(Convolution2Dならカーネルサイズなど)、変数オブジェクトまたはレイヤーオブジェクトを生成する。変数はChainerでは(n,c,h,w)の形のはずなのでそれに従ってAttributeを付加する。ウェイトだとAttributeが違う。

4次元variableを受け取るlinear layerは、h,w,cのどちらがmajorなのかを明示するためweightを同様に4次元に変換する。

# データオーダーの変更
計算速度の最適化の都合上、chainerのvariableのオーダーからは変更したい。他のフレームワークからのモデル移植でも同じ問題が生じるので、グラフの機構としてデータオーダー変更機構を設けたい。

Variableのオーダーを変える場合は、ConstantVariableなら中身も転置する。レイヤーは、Channelwiseといったときにどの軸なのかをaxisインスタンス変数で意味的に指定することとした。

# レイヤー変換
Chainerのレイヤー(Function)をGraphのNode(Operator)に変換する。1つのレイヤーが複雑な機能を持つ場合、後で最適化する前提で分解する場合もある。
普段明示的にかかないレイヤーも存在するので注意。x+yがchainer.functions.math.basic_math.Addというfunctionになっているなどの事例がある。

|Chainer (chainer.functions.*)|パラメータ|Graph|備考|
|---|---|---|---|
|math.basic_math.Add||ElementwiseSum||
|normalization.batch_normalization.BatchNormalizationFunction||Scale, Bias|Chainerでは5入力(input, gamma, beta, mean, var)、最後の2つは名無しではあるもののウェイトとして扱う必要あり|
|connection.convolution_2d.Convolution2DFunction|Convolution2D, Bias|Biasがない場合あり|
|connection.linear.LinearFunction|Linear, Bias|Biasがない場合あり|
|array.reshape.Reshape|shape|Reshape|実際のデータへの操作がないパターンのみ対応|

Reshapeレイヤーが存在する。これは特定のデータオーダーを想定して形を定義しているので、要注意。
chainer.links.model.vision.resnet では、(n, 2048, 1, 1)を(n, 2048)に書き換えているだけなので、あまり問題にはならない。任意の入出力データで一般化するのは少し難しい。「入力を(n,c,h,w)オーダーだとみなしたときに(1, 2048)に変換」というようなパラメータを保持する必要がある。backendでは実際にサンプルとして利用する組み合わせのみ対応すれば良い。
input: (x, 1, 1, y) of OrderNHWC, parameters: [assume input=OrderNCHW, output=OrderNC, reshape=(x, y)], output: (x, y)
という状況においてNOPを出力するという実装にだけなっていればよい。メモリ上のtransposeが発生するパターンは当面起きないと想定する。
