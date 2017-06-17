Keras model converter

対象バージョン Keras 2.0.4

Kerasは世界的に普及しているフレームワークであり、モデルコンバータを実装することは重要。

KerasのモデルはHDF5形式で保存することができ、ネットワーク構造と重みパラメータの両方を格納する。
https://keras.io/ja/getting-started/faq/#keras-model

目標は、モデルファイルをパースしてWebDNNのIRに変換すること。
モデルフォーマットに関する網羅的資料がないので、ソースコードを参照しながら変換を行う。

参考資料
- https://github.com/fchollet/keras/issues/91

# Sequentialモデルファイル分析
作成したモデル(kerasのサンプル mnist_mlp.py)
```
model = Sequential()
model.add(Dense(512, activation='relu', input_shape=(784,)))
model.add(Dropout(0.2))
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.2))
model.add(Dense(10, activation='softmax'))
```

モデルを`model.save("mnist_mlp.h5")`という文で保存したとする。

モデルを開く
```
import h5py
f=h5py.File("mnist_mlp.h5","r")
```

モデル構造はattrsにjsonとして入っている
```
list(f.attrs.items())

[('keras_version', b'2.0.4'),
 ('backend', b'tensorflow'),
 ('model_config',
  b'{"class_name": "Sequential", "config": [{"class_name": "Dense", "config": {"name": "dense_1", "trainable": true, "batch_input_shape": [null, 784], "dtype": "float32", "units": 512, "activation": "relu", "use_bias": true, "kernel_initializer": {"class_name": "VarianceScaling", "config": {"scale": 1.0, "mode": "fan_avg", "distribution": "uniform", "seed": null}}, "bias_initializer": {"class_name": "Zeros", "config": {}}, "kernel_regularizer": null, "bias_regularizer": null, "activity_regularizer": null, "kernel_constraint": null, "bias_constraint": null}}, {"class_name": "Dropout", "config": {"name": "dropout_1", "trainable": true, "rate": 0.2}}, {"class_name": "Dense", "config": {"name": "dense_2", "trainable": true, "units": 512, "activation": "relu", "use_bias": true, "kernel_initializer": {"class_name": "VarianceScaling", "config": {"scale": 1.0, "mode": "fan_avg", "distribution": "uniform", "seed": null}}, "bias_initializer": {"class_name": "Zeros", "config": {}}, "kernel_regularizer": null, "bias_regularizer": null, "activity_regularizer": null, "kernel_constraint": null, "bias_constraint": null}}, {"class_name": "Dropout", "config": {"name": "dropout_2", "trainable": true, "rate": 0.2}}, {"class_name": "Dense", "config": {"name": "dense_3", "trainable": true, "units": 10, "activation": "softmax", "use_bias": true, "kernel_initializer": {"class_name": "VarianceScaling", "config": {"scale": 1.0, "mode": "fan_avg", "distribution": "uniform", "seed": null}}, "bias_initializer": {"class_name": "Zeros", "config": {}}, "kernel_regularizer": null, "bias_regularizer": null, "activity_regularizer": null, "kernel_constraint": null, "bias_constraint": null}}]}'),
 ('training_config',
  b'{"optimizer_config": {"class_name": "RMSprop", "config": {"lr": 0.0010000000474974513, "rho": 0.8999999761581421, "decay": 0.0, "epsilon": 1e-08}}, "loss": "categorical_crossentropy", "metrics": ["accuracy"], "sample_weight_mode": null, "loss_weights": null}')]
```

整形結果
```
{'class_name': 'Sequential',
 'config': [{'class_name': 'Dense',
   'config': {'activation': 'relu',
    'activity_regularizer': None,
    'batch_input_shape': [None, 784],
    'bias_constraint': None,
    'bias_initializer': {'class_name': 'Zeros', 'config': {}},
    'bias_regularizer': None,
    'dtype': 'float32',
    'kernel_constraint': None,
    'kernel_initializer': {'class_name': 'VarianceScaling',
     'config': {'distribution': 'uniform',
      'mode': 'fan_avg',
      'scale': 1.0,
      'seed': None}},
    'kernel_regularizer': None,
    'name': 'dense_1',
    'trainable': True,
    'units': 512,
    'use_bias': True}},
  {'class_name': 'Dropout',
   'config': {'name': 'dropout_1', 'rate': 0.2, 'trainable': True}},
  {'class_name': 'Dense',
   'config': {'activation': 'relu',
    'activity_regularizer': None,
    'bias_constraint': None,
    'bias_initializer': {'class_name': 'Zeros', 'config': {}},
    'bias_regularizer': None,
    'kernel_constraint': None,
    'kernel_initializer': {'class_name': 'VarianceScaling',
     'config': {'distribution': 'uniform',
      'mode': 'fan_avg',
      'scale': 1.0,
      'seed': None}},
    'kernel_regularizer': None,
    'name': 'dense_2',
    'trainable': True,
    'units': 512,
    'use_bias': True}},
  {'class_name': 'Dropout',
   'config': {'name': 'dropout_2', 'rate': 0.2, 'trainable': True}},
  {'class_name': 'Dense',
   'config': {'activation': 'softmax',
    'activity_regularizer': None,
    'bias_constraint': None,
    'bias_initializer': {'class_name': 'Zeros', 'config': {}},
    'bias_regularizer': None,
    'kernel_constraint': None,
    'kernel_initializer': {'class_name': 'VarianceScaling',
     'config': {'distribution': 'uniform',
      'mode': 'fan_avg',
      'scale': 1.0,
      'seed': None}},
    'kernel_regularizer': None,
    'name': 'dense_3',
    'trainable': True,
    'units': 10,
    'use_bias': True}}]}
```

重み本体
```
In [37]: f["model_weights/dense_1/dense_1"]["kernel:0"]
Out[37]: <HDF5 dataset "kernel:0": shape (784, 512), type "<f4">

In [38]: f["model_weights/dense_1/dense_1"]["kernel:0"].value
Out[38]: 
array([[-0.00165915, -0.03284929,  0.0653234 , ...,  0.06105062,
        -0.00252765,  0.01550142],
       [-0.01198468, -0.03770566,  0.04177891, ...,  0.04662421,
        -0.03838013,  0.06143744],
       [-0.02810869, -0.04862129,  0.05698186, ..., -0.06797697,
         0.01473498, -0.01160758],
       ..., 
       [-0.05503904,  0.04898625, -0.00567047, ...,  0.00564858,
         0.04974375, -0.03765691],
       [-0.02328125,  0.05317248, -0.04199752, ..., -0.01853127,
        -0.01881871, -0.00592216],
       [-0.03234245,  0.04702947, -0.00465269, ..., -0.06415169,
         0.06091896, -0.05800005]], dtype=float32)

In [39]: f["model_weights/dense_1/dense_1"]["bias:0"]
Out[39]: <HDF5 dataset "bias:0": shape (512,), type "<f4">
```

レイヤーで注目すべき点は、class_name, activation, use_biasぐらいか。

# データオーダー
fcのみの場合は単純で、データはNC(batchsize, channel)、重みはCN(in, out)。

convは環境依存で少し難しい。 `keras.backend.image_data_format() == "channels_first"`の場合、データはNCHWとなる。そうでない場合、データはNHWCとなる。ウェイト自体は常にHWCNになっているようだ。

現状のWebDNNの実装だと、Convolution2Dの実装において入力がどんなオーダーだろうがNHWCで出力するようになっている。しかしKerasにはデータを変えずに次元数を変えるFlattenレイヤーがあり、これが入力をNCHWだと想定していると整合性がなくなる。Flattenでメモリの並び替えを行う版を実装していない限りは、NCHWデータオーダーで学習されたモデルは受け付けられない。

channels_firstで学習すると学習自体がかなり遅いので、このオプションは使われないものと想定してassertで落とすように実装。

https://keras.io/layers/pooling/ などに説明があるが、channels_firstかどうかは設定ファイルにより決まる。
学習したモデルを保存すると、関与するレイヤーには`data_format`列ができる。
```
 'config': [{'class_name': 'Conv2D',
   'config': {'activation': 'relu',
    'activity_regularizer': None,
    'batch_input_shape': [None, 28, 28, 1],
    'bias_constraint': None,
    'bias_initializer': {'class_name': 'Zeros', 'config': {}},
    'bias_regularizer': None,
    'data_format': 'channels_last',
    'dilation_rate': [1, 1],
    'dtype': 'float32',
    'filters': 32,
    'kernel_constraint': None,
    'kernel_initializer': {'class_name': 'VarianceScaling',
     'config': {'distribution': 'uniform',
      'mode': 'fan_avg',
      'scale': 1.0,
      'seed': None}},
    'kernel_regularizer': None,
    'kernel_size': [3, 3],
    'name': 'conv2d_1',
    'padding': 'valid',
    'strides': [1, 1],
    'trainable': True,
    'use_bias': True}},
```

# 分岐のあるモデル対応
Model classにより定義されたDAG状のモデルの処理

```
{'class_name': 'Model',
 'config': {'input_layers': [['input_1', 0, 0]],
  'layers': [{'class_name': 'InputLayer',
    'config': {'batch_input_shape': [None, 28, 28, 1],
     'dtype': 'float32',
     'name': 'input_1',
     'sparse': False},
    'inbound_nodes': [],
    'name': 'input_1'},
   {'class_name': 'Conv2D',
    'config': {'activation': 'relu',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'data_format': 'channels_last',
     'dilation_rate': [1, 1],
     'filters': 8,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'kernel_size': [3, 3],
     'name': 'conv2d_1',
     'padding': 'valid',
     'strides': [1, 1],
     'trainable': True,
     'use_bias': True},
    'inbound_nodes': [[['input_1', 0, 0, {}]]],
    'name': 'conv2d_1'},
   {'class_name': 'MaxPooling2D',
    'config': {'data_format': 'channels_last',
     'name': 'max_pooling2d_1',
     'padding': 'valid',
     'pool_size': [2, 2],
     'strides': [2, 2],
     'trainable': True},
    'inbound_nodes': [[['conv2d_1', 0, 0, {}]]],
    'name': 'max_pooling2d_1'},
   {'class_name': 'Conv2D',
    'config': {'activation': 'relu',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'data_format': 'channels_last',
     'dilation_rate': [1, 1],
     'filters': 16,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'kernel_size': [1, 1],
     'name': 'conv2d_2',
     'padding': 'same',
     'strides': [1, 1],
     'trainable': True,
     'use_bias': True},
    'inbound_nodes': [[['max_pooling2d_1', 0, 0, {}]]],
    'name': 'conv2d_2'},
   {'class_name': 'Conv2D',
    'config': {'activation': 'relu',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'data_format': 'channels_last',
     'dilation_rate': [1, 1],
     'filters': 16,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'kernel_size': [3, 3],
     'name': 'conv2d_3',
     'padding': 'same',
     'strides': [1, 1],
     'trainable': True,
     'use_bias': True},
    'inbound_nodes': [[['max_pooling2d_1', 0, 0, {}]]],
    'name': 'conv2d_3'},
   {'class_name': 'Add',
    'config': {'name': 'add_1', 'trainable': True},
    'inbound_nodes': [[['conv2d_2', 0, 0, {}], ['conv2d_3', 0, 0, {}]]],
    'name': 'add_1'},
   {'class_name': 'Conv2D',
    'config': {'activation': 'relu',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'data_format': 'channels_last',
     'dilation_rate': [1, 1],
     'filters': 16,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'kernel_size': [3, 3],
     'name': 'conv2d_4',
     'padding': 'same',
     'strides': [1, 1],
     'trainable': True,
     'use_bias': True},
    'inbound_nodes': [[['add_1', 0, 0, {}]]],
    'name': 'conv2d_4'},
   {'class_name': 'Add',
    'config': {'name': 'add_2', 'trainable': True},
    'inbound_nodes': [[['add_1', 0, 0, {}], ['conv2d_4', 0, 0, {}]]],
    'name': 'add_2'},
   {'class_name': 'GlobalAveragePooling2D',
    'config': {'data_format': 'channels_last',
     'name': 'global_average_pooling2d_1',
     'trainable': True},
    'inbound_nodes': [[['add_2', 0, 0, {}]]],
    'name': 'global_average_pooling2d_1'},
   {'class_name': 'Dense',
    'config': {'activation': 'softmax',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'name': 'dense_1',
     'trainable': True,
     'units': 10,
     'use_bias': True},
    'inbound_nodes': [[['global_average_pooling2d_1', 0, 0, {}]]],
    'name': 'dense_1'}],
  'name': 'model_1',
  'output_layers': [['dense_1', 0, 0]]}}
```

Sequentialとの違い
- レイヤーの入力が明示される
  - `'inbound_nodes': [[['conv2d_2', 0, 0, {}], ['conv2d_3', 0, 0, {}]]],`
  - `[[入力変数1, 入力変数2,...]]`
  - 0,0,{}でない例は不明(複数出力あるレイヤー？)
  - 予定外のものが来たらassertで落とす
- input layerがある
  - `'input_layers': [['input_1', 0, 0]],`
- output layerが指定される
  - `'output_layers': [['dense_1', 0, 0]]`

input layer自体は`inbound_nodes`が空
```
{'class_name': 'InputLayer',
    'config': {'batch_input_shape': [None, 28, 28, 1],
     'dtype': 'float32',
     'name': 'input_1',
     'sparse': False},
    'inbound_nodes': [],
    'name': 'input_1'}
```

# ResNet-50を変換するのに必要なレイヤー
ResNet-50モデルのシリアライズ
```
from keras.applications import resnet50
model = resnet50.ResNet50(include_top=True, weights='imagenet')
model.save("resnet50.h5")
```

- InputLayer
- Activation
- Add
- AveragePooling2D
- BatchNormalization
- Conv2D
- Dense
- Flatten
- MaxPooling2D
- ZeroPadding2D

ZeroPadding2Dは、Conv2Dの前に置かれてpaddingを行う。特殊パターンとして、プリプロセスを行なってconv2dのpaddingに統合する。

```
 {'class_name': 'ZeroPadding2D',
  'config': {'data_format': 'channels_last',
   'name': 'zero_padding2d_1',
   'padding': [[3, 3], [3, 3]],
   'trainable': True},
  'inbound_nodes': [[['input_1', 0, 0, {}]]],
  'name': 'zero_padding2d_1'},
 {'class_name': 'Conv2D',
  'config': {'activation': 'linear',
   'activity_regularizer': None,
   'bias_constraint': None,
   'bias_initializer': {'class_name': 'Zeros', 'config': {}},
   'bias_regularizer': None,
   'data_format': 'channels_last',
   'dilation_rate': [1, 1],
   'filters': 64,
   'kernel_constraint': None,
   'kernel_initializer': {'class_name': 'VarianceScaling',
    'config': {'distribution': 'uniform',
     'mode': 'fan_avg',
     'scale': 1.0,
     'seed': None}},
   'kernel_regularizer': None,
   'kernel_size': [7, 7],
   'name': 'conv1',
   'padding': 'valid',
   'strides': [2, 2],
   'trainable': True,
   'use_bias': True},
  'inbound_nodes': [[['zero_padding2d_1', 0, 0, {}]]],
  'name': 'conv1'},
```
=>適切なassertをしたうえでConv2Dのinbound_nodes, padding部分を書き換えてZeroPadding2Dレイヤーを消去。
```
 {'class_name': 'Conv2D',
  'config': {'activation': 'linear',
   'activity_regularizer': None,
   'bias_constraint': None,
   'bias_initializer': {'class_name': 'Zeros', 'config': {}},
   'bias_regularizer': None,
   'data_format': 'channels_last',
   'dilation_rate': [1, 1],
   'filters': 64,
   'kernel_constraint': None,
   'kernel_initializer': {'class_name': 'VarianceScaling',
    'config': {'distribution': 'uniform',
     'mode': 'fan_avg',
     'scale': 1.0,
     'seed': None}},
   'kernel_regularizer': None,
   'kernel_size': [7, 7],
   'name': 'conv1',
   'padding': [3, 3],
   'strides': [2, 2],
   'trainable': True,
   'use_bias': True},
  'inbound_nodes': [[['input_1', 0, 0, {}]]],
  'name': 'conv1'},
```

# フォーマット詳細
モデル構造を生成する`to_json()`は以下の場所にある。ここから情報を収集してjsonにまとめている。

https://github.com/fchollet/keras/blob/8c0a8b4b0498ad96faa76ab5bae3320de28bc5b3/keras/engine/topology.py#L2594

同じレイヤーが複数回使用される場合やモデルが入れ子になっている状況のサポート。
```
{'class_name': 'Model',
 'config': {'input_layers': [['input_1', 0, 0]],
  'layers': [{'class_name': 'InputLayer',
    'config': {'batch_input_shape': [None, 28, 28, 1],
     'dtype': 'float32',
     'name': 'input_1',
     'sparse': False},
    'inbound_nodes': [],
    'name': 'input_1'},
   {'class_name': 'Conv2D',
    'config': {'activation': 'relu',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'data_format': 'channels_last',
     'dilation_rate': [1, 1],
     'filters': 8,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'kernel_size': [3, 3],
     'name': 'conv2d_1',
     'padding': 'valid',
     'strides': [1, 1],
     'trainable': True,
     'use_bias': True},
    'inbound_nodes': [[['input_1', 0, 0, {}]]],
    'name': 'conv2d_1'},
   {'class_name': 'Model',
    'config': {'input_layers': [['input_2', 0, 0]],
     'layers': [{'class_name': 'InputLayer',
       'config': {'batch_input_shape': [None, 26, 26, 8],
        'dtype': 'float32',
        'name': 'input_2',
        'sparse': False},
       'inbound_nodes': [],
       'name': 'input_2'},
      {'class_name': 'Conv2D',
       'config': {'activation': 'relu',
        'activity_regularizer': None,
        'bias_constraint': None,
        'bias_initializer': {'class_name': 'Zeros', 'config': {}},
        'bias_regularizer': None,
        'data_format': 'channels_last',
        'dilation_rate': [1, 1],
        'filters': 8,
        'kernel_constraint': None,
        'kernel_initializer': {'class_name': 'VarianceScaling',
         'config': {'distribution': 'uniform',
          'mode': 'fan_avg',
          'scale': 1.0,
          'seed': None}},
        'kernel_regularizer': None,
        'kernel_size': [3, 3],
        'name': 'conv2d_2',
        'padding': 'valid',
        'strides': [1, 1],
        'trainable': True,
        'use_bias': True},
       'inbound_nodes': [[['input_2', 0, 0, {}]], [['conv2d_2', 0, 0, {}]]],
       'name': 'conv2d_2'},
      {'class_name': 'Conv2D',
       'config': {'activation': 'relu',
        'activity_regularizer': None,
        'bias_constraint': None,
        'bias_initializer': {'class_name': 'Zeros', 'config': {}},
        'bias_regularizer': None,
        'data_format': 'channels_last',
        'dilation_rate': [1, 1],
        'filters': 16,
        'kernel_constraint': None,
        'kernel_initializer': {'class_name': 'VarianceScaling',
         'config': {'distribution': 'uniform',
          'mode': 'fan_avg',
          'scale': 1.0,
          'seed': None}},
        'kernel_regularizer': None,
        'kernel_size': [3, 3],
        'name': 'conv2d_3',
        'padding': 'valid',
        'strides': [1, 1],
        'trainable': True,
        'use_bias': True},
       'inbound_nodes': [[['conv2d_2', 0, 0, {}]]],
       'name': 'conv2d_3'}],
     'name': 'model_1',
     'output_layers': [['conv2d_3', 0, 0], ['conv2d_2', 1, 0]]},
    'inbound_nodes': [[['conv2d_1', 0, 0, {}]]],
    'name': 'model_1'},
   {'class_name': 'Flatten',
    'config': {'name': 'flatten_2', 'trainable': True},
    'inbound_nodes': [[['model_1', 1, 1, {}]]],
    'name': 'flatten_2'},
   {'class_name': 'Sequential',
    'config': [{'class_name': 'Conv2D',
      'config': {'activation': 'relu',
       'activity_regularizer': None,
       'batch_input_shape': [None, 22, 22, 16],
       'bias_constraint': None,
       'bias_initializer': {'class_name': 'Zeros', 'config': {}},
       'bias_regularizer': None,
       'data_format': 'channels_last',
       'dilation_rate': [1, 1],
       'dtype': 'float32',
       'filters': 16,
       'kernel_constraint': None,
       'kernel_initializer': {'class_name': 'VarianceScaling',
        'config': {'distribution': 'uniform',
         'mode': 'fan_avg',
         'scale': 1.0,
         'seed': None}},
       'kernel_regularizer': None,
       'kernel_size': [3, 3],
       'name': 'conv2d_4',
       'padding': 'valid',
       'strides': [1, 1],
       'trainable': True,
       'use_bias': True}},
     {'class_name': 'Flatten',
      'config': {'name': 'flatten_1', 'trainable': True}},
     {'class_name': 'Dense',
      'config': {'activation': 'linear',
       'activity_regularizer': None,
       'bias_constraint': None,
       'bias_initializer': {'class_name': 'Zeros', 'config': {}},
       'bias_regularizer': None,
       'kernel_constraint': None,
       'kernel_initializer': {'class_name': 'VarianceScaling',
        'config': {'distribution': 'uniform',
         'mode': 'fan_avg',
         'scale': 1.0,
         'seed': None}},
       'kernel_regularizer': None,
       'name': 'dense_1',
       'trainable': True,
       'units': 10,
       'use_bias': True}}],
    'inbound_nodes': [[['model_1', 1, 0, {}]]],
    'name': 'sequential_1'},
   {'class_name': 'Dense',
    'config': {'activation': 'linear',
     'activity_regularizer': None,
     'bias_constraint': None,
     'bias_initializer': {'class_name': 'Zeros', 'config': {}},
     'bias_regularizer': None,
     'kernel_constraint': None,
     'kernel_initializer': {'class_name': 'VarianceScaling',
      'config': {'distribution': 'uniform',
       'mode': 'fan_avg',
       'scale': 1.0,
       'seed': None}},
     'kernel_regularizer': None,
     'name': 'dense_2',
     'trainable': True,
     'units': 10,
     'use_bias': True},
    'inbound_nodes': [[['flatten_2', 0, 0, {}]]],
    'name': 'dense_2'},
   {'class_name': 'Add',
    'config': {'name': 'add_1', 'trainable': True},
    'inbound_nodes': [[['sequential_1', 1, 0, {}], ['dense_2', 0, 0, {}]]],
    'name': 'add_1'},
   {'class_name': 'Activation',
    'config': {'activation': 'softmax',
     'name': 'activation_1',
     'trainable': True},
    'inbound_nodes': [[['add_1', 0, 0, {}]]],
    'name': 'activation_1'}],
  'name': 'model_2',
  'output_layers': [['activation_1', 0, 0]]}}
```