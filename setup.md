ユーザにセットアップさせる方法の構築。

要件
- PYTHONPATHはいじりたくない。
- Caffeの変換は、コマンド形式で処理したい。 `python bin/convert_caffe.py ...`
- Chainerの変換は、モデルを実行している側からimportしたい(モデルのpythonファイルが独立しているとは限らないので)。 `import graph_transpiler.converter...`
- JavaScriptサイドは、typescriptコンパイラ等がなくても利用するだけなら問題ないようにしたい。コンパイル済みjsの添付。

