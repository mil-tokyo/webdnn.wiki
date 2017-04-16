# Pure JSによるリファレンス実装

frontendからの計算グラフを素直にJavaScriptコードにするbackend。結果の整合性確認に使いやすいよう、backendでの最適化は極力せずシンプルなコードを生成する。

## カーネルデータ (GraphDescriptorFallback)

メモリアドレスの静的配置はせず、動的にTypedArrayを確保する。

- inputs: 変数名リスト
- outputs: 変数名リスト
- batch_size: batch_size
- exec_infos: カーネルリスト
- kernel_source: カーネルソース(eval用)
- weights: ウェイト名とサイズリスト
- variables: 変数名とサイズリスト

exec_info
- inputs: 入力変数名リスト
- outputs: 出力変数名リスト
- weights: ウェイト名リスト
- entry_func_name: 関数名
- func_option: 関数パラメータ(dict)
