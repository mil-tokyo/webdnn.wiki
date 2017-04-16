# Pure JSによるリファレンス実装

frontendからの計算グラフを素直にJavaScriptコードにするbackend。結果の整合性確認に使いやすいよう、backendでの最適化は極力せずシンプルなコードを生成する。Layer.next_node により複数カーネルを連結する最適化は解除する(temporary variableを生成)。

## カーネルデータ (GraphDescriptorFallback)

メモリアドレスの静的配置はせず、動的にTypedArrayを確保する。しかしウェイトに関しては一括読み込みをする都合、WebGPUと同様のオフセット指定がなされる。

- inputs: 変数名リスト
- outputs: 変数名リスト
- batch_size: batch_size
- exec_infos: カーネルリスト
- kernel_source: カーネルソース(eval用)
- params_allocation: {total_size: ..., allocation: ...}
- variables_allocation: {total_size: ..., allocation: ...}

exec_info
- inputs: 入力変数名リスト
- outputs: 出力変数名リスト
- params: ウェイト名リスト
- entry_func_name: 関数名
- call_option: 関数パラメータ(dict)

## カーネル関数イメージ

````javascript
dnn_fallback_kernel = {
linear: function(input_arrays, output_arrays, param_arrays, option) {
var x = input_arrays[0];
var w = param_arrays[0];
var y = output_arrays[0];
// y[i] = x[i] * ...
}

````
