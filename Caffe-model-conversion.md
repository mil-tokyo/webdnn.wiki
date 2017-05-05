Caffeのモデルを使えるようにするシステム

すでにChainerモデルが使えるので、ChainerのCaffeモデルロード機構を活用するのが効率的。

参考資料
http://docs.chainer.org/en/stable/reference/caffe.html

動くモデル
* caffenet (CaffeのサンプルとしてDL可能)
* VGG16 https://gist.github.com/ksimonyan/211839e770f7b538e2d8#file-readme-md

CaffeFunctionクラスをベースに、webdnn用に必要な機能を実装していく。

CaffeNet (AlexNet)ぐらいは変換できて欲しいので、単純でいいからLocalResponseNormalization layerは実装する。実はChainerにはグループありのconvolutionがないのだが、これはchainer内の変換機能で結合がない部分を0で埋められてdenseなconvolutionに置換されている。

# プロジェクト独自レイヤーの対処
様々なプロジェクトで、Caffeに独自のレイヤーを付け足してコードを公開している。これらは対応するChainerのレイヤーがなく変換できないという問題が生じている。Chainerとしての計算処理は本来不要で、パラメータ抽出と計算グラフ生成ができればよいので、簡易的な対応策を設けたい。

## Chainer上のCaffeFunctionの変換処理
http://docs.chainer.org/en/stable/_modules/chainer/links/caffe/caffe_function.html#CaffeFunction

`__init__()`で、レイヤーを走査し`_type_to_method.get(layer.type)`によってChainerのforwardを行うメソッドを取り出している。これが取り出せないと、そのレイヤーをskipするという処理になる。`_type_to_method`をいじることで、外からレイヤーを足せる。生成メソッドは、prototxtの情報およびblobの形状・データを用いることができる。これを用いて(__call__を呼んだ時に)ダミーの(入力を無視して、適切な形状のVariableを出力する)オブジェクトを生成し、登録すれば良い。

登録すべきレイヤーオブジェクトの仕様: __call__(x)で入力variableを何らかのFunctionに通した結果をreturnする

登録方法
- self.forwards[layer.name]にレイヤーオブジェクトを登録
- self._add_layer(layer) を呼ぶ

ウェイトを持つレイヤー(Convolutionなど)は、linkオブジェクトをfuncとして、 self._add_link(layer.name, func)を呼び、self.forwardsには_CallChildLink(self, layer.name)として生成したレイヤーオブジェクトを格納する。
