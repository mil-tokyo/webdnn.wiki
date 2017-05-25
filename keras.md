Keras model converter

対象バージョン Keras 2.0.4

Kerasは世界的に普及しているフレームワークであり、モデルコンバータを実装することは重要。

KerasのモデルはHDF5形式で保存することができ、ネットワーク構造と重みパラメータの両方を格納する。
https://keras.io/ja/getting-started/faq/#keras-model

目標は、モデルファイルをパースしてWebDNNのIRに変換すること。
