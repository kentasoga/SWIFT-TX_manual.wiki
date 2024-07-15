# 初期条件作成
宇宙論的な初期条件と孤立銀河の初期条件の2種類を扱えるようになることが目標。そのために、前者では MUSIC、後者には MAGI を用いる。以下、これらのコードのインストールと使い方のレビュー。

## MUSIC

## MAGI
### インストールからmakeまで
[https://bitbucket.org/ymiki/magi/src/master/](https://bitbucket.org/ymiki/magi/src/master/)
リンクからコードを取ってきて指示通りに build & make すればとりあえず動く。個人的に嵌った箇所のログを残しておく。
* Cmake version > 3.xx.x が必要。バージョンが古い場合は右のコマンドを打つ。`pip3 install cmake --upgrade`
* Intel コンパイラでは make できなかった。コンパイルが通ったのは gcc-6.3.1。
* ~~libiomp5.so が必要らしいので Intel コンパイラの module load はしないといけない。~~  
* build の段階でどの module を load してあるかで make が通るかどうかが変わる？ Intel compiler が load されている状況で build した後に、コンパイラを module switch で gcc に切り替えるとコンパイラが通らなかった。

以下は筆者用の備忘録。

* ~~DUSE_HDF5=ON にするときは、mabe PATH を切っておかないとコンパイルが通らない。たぶん、何かのディレクトリとぶつかってる。~~
