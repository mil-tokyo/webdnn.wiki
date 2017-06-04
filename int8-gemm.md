int8でのデータ表現および行列積を行うことに関して実験

eigenで行列積の本体は次の場所にある。
Eigen/src/Core/products/GeneralBlockPanelKernel.h
“defaultL1CacheSize”のような識別子があるあたり、相当なチューニングが入っている。
速度 [ms] (Safari TP 30, WASM)

|impl/dtype|int8_t|int32_t|float|
|---|---|---|---|
|naive|329|507|412|
|eigen|74|69|60|

* int8_tのnaive実装: int16にキャストした2変数を掛けてint32変数に保存
* int8_tのeigen実装: 行列全体をint32にキャストしてからeigenで行列積
* int8_t行列同士を単純にeigenで掛け算すると64ms。もちろんこれはほとんどの場合オーバーフローし結果が誤る。

この結果を見る限りは、いい結果が得られそうにない。

x64のSSE命令だと次のものを使うのが良いだろうか？
PMADDUBSW - Packed Multipy ADD Unsigned Byte Signed Word (8bit変数同士の積2つの和を16bitに格納)
http://www.officedaytime.com/tips/simd.html
手動でCを書かない限り使えないだろう。

