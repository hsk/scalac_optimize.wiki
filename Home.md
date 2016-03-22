Scalacの高速化を考えるWiki

- [x] IntelliJをインストールする。
- [ ] IntelliJでScalacのプロジェクトを作成する。
    - [ ] [Building Scala using IntelliJ IDEA](https://github.com/scala/scala/blob/d5c74a245d95822c353bff514cb92e144a607967/src/intellij/README.md) を読んで実行する。
- [ ] プロファイラの結果を見てみる。
- [x] matchをテーブルジャンプする。バージョンは忘れたけどバイナリ作ってみたけどやってみたら遅かった。
- [x] ListBufferをArrayBufferにする。あまり変わらなかった。
- [ ] @inlineを使う等して高速化する。
- [ ] ビジターパターン的な所の無駄なトラバース処理を消してみる。[transformer](https://github.com/hsk/scalac_optimize/tree/master/transformer)
- [x] OCamlとScalaのmatchの速度のベンチマークを取ってみる。[match](https://github.com/hsk/scalac_optimize/tree/master/match)

    大差ない事が分かった。
    ActionScript3コンパイラよりHaxeが速かった。
    原因の一つは、JVMの起動の遅さと、HotSpot適用前の初回実行時の遅さがあって、fscやsbtが開発された速くなった。
    sbtの初回コンパイルまでの起動時間と、初回のコンパイルの遅さは仕方ないが気になるのかもしれない。

- [ ] LLVM化で起動速度アップ
- [ ] 動的に型を解決するようにして動的実行する事でコンパイル時間を無くす。

   https://github.com/hsk/scalac_optimize/issues/1 で詳しく議論してみます。

- [ ] https://github.com/solodon4/Mach7 を参考に様々なデータについてのベンチマークを取ってみる。
