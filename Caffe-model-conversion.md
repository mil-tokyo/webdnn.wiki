Caffeのモデルを使えるようにするシステム

すでにChainerモデルが使えるので、ChainerのCaffeモデルロード機構を活用するのが効率的。

参考資料
http://docs.chainer.org/en/stable/reference/caffe.html

CaffeFunctionクラスをベースに、webdnn用に必要な機能を実装していく。
