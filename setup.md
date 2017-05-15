ユーザにセットアップさせる方法の構築。

# 要件
- PYTHONPATHはいじりたくない。
- Caffeの変換は、コマンド形式で処理したい。 `python bin/convert_caffe.py ...`
- Chainerの変換は、モデルを実行している側からimportしたい(モデルのpythonファイルが独立しているとは限らないので)。 `import graph_transpiler.converter...`
- JavaScriptサイドは、typescriptコンパイラ等がなくても利用するだけなら問題ないようにしたい。コンパイル済みjsの添付。

# 実装
## python部分
setuptoolsを使ってインストールさせる。

```
python setup.py install
```

これで、任意のディレクトリから`import graph_transpiler`が可能となる。webdnnという名前は出てこない。

なお、モジュール中の各ディレクトリに`__init__.py`が必要。さもないとインストール対象とみなされない。

`webassembly_header.js`というファイルが必要なので、これもコピーされるようにしてある(setup.py内で定義)。
