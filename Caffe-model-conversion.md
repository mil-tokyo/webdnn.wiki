Caffeのモデルを使えるようにするシステム

すでにChainerモデルが使えるので、ChainerのCaffeモデルロード機構を活用するのが効率的。

参考資料
http://docs.chainer.org/en/stable/reference/caffe.html

動くモデル
* caffenet (CaffeのサンプルとしてDL可能)
* VGG16 https://gist.github.com/ksimonyan/211839e770f7b538e2d8#file-readme-md

CaffeFunctionクラスをベースに、webdnn用に必要な機能を実装していく。

CaffeNet (AlexNet)ぐらいは変換できて欲しいので、単純でいいからLocalResponseNormalization layerは実装する。実はChainerにはグループありのconvolutionがないのだが、これはchainer内の変換機能で結合がない部分を0で埋められてdenseなconvolutionに置換されている。

様々なプロジェクトで、Caffeに独自のレイヤーを付け足してコードを公開している。これらは対応するChainerのレイヤーがなく変換できないという問題が生じている。Chainerとしての計算処理は本来不要で、パラメータ抽出と計算グラフ生成ができればよいので、簡易的な対応策を設けたい。
