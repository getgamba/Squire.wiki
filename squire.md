
# squire.jsのビルド反映方法について

`rm -rf build/`

make allを実行する際はnode verは「8.15.0」に設定しないと反映できないため

Nodebrewやnvm等のバージョン管理管理ツールを使用し、8.15.0に切り替えた後に「make all」コマンドを実行すること