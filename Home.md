Scalacの高速化を考えるWiki

- [x] IntelliJをインストールする。
- [ ] IntelliJでScalacのプロジェクトを作成する。
    - [ ] [Building Scala using IntelliJ IDEA](https://github.com/scala/scala/blob/d5c74a245d95822c353bff514cb92e144a607967/src/intellij/README.md) を読んで実行する。
- [ ] プロファイラの結果を見てみる。
- [x] matchをテーブルジャンプする。バージョンは忘れたけどバイナリ作ってみたけどやってみたら遅かった。
- [x] ListBufferをArrayBufferにする。あまり変わらなかった。
- [ ] @inlineを使う等して高速化する。
- [ ] ビジターパターン的な所の無駄なトラバース処理を消してみる。
- [ ] OCamlとScalaのmatchの速度のベンチマークを取ってみる。
