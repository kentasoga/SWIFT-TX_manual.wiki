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


# SWIFT Data 形式
SWIFT は Gadget-2 の type3 形式をサポートしている。type3 とは Gadget 形式かつ HDF5 ファイルであることを意味する。ただし、粒子の種類を管理する PartType や宇宙論的な計算における単位系に変更があるので以下にまとめる。 

## PartType の定義変更
| PartType |     SWIFT     |   Gadget-2  |
|----------|---------------|-------------|
|    0     |      Gas      |     Gas     |
|    1     |  Dark matter  | Dark matter |
|    2     | Background DM |    Disk     |
|    3     |     Sinks     |    Bulge    |
|    4     |     Stars     |    Stars    |
|    5     |  Black Holes  |    Bndry    |
|    6     |  Neutrino DM  |      x      |

## 宇宙論計算における単位系と速度の定義の変更
Gadget-2 では宇宙論計算における単位系はハッブル定数 $h$ で規格化されているが、SWIFT では "h-free" 形式となっている。そのため、初期条件を作るときには注意が必要。ただし、これまでの初期条件をそのまま使えるように、データ読み込みの時点で "h-free" に変換するフラグも用意されている。

Gadget-2 における速度の定義はスケール因子 $a$ と固有速度 $v$ を使って、$\sqrt{a}v$ と定義されていたが、SWIFT では $v$ に変更された。

# データファイルの作り方
## 簡単な例
重力多体問題で等質量の N 個の粒子に位置と速度を乱数で与えて初期条件を作る場合を考える。この場合、swiftsimio にサンプルプログラムがあるので、それを参考にするとよい: [https://swiftsimio.readthedocs.io/en/latest/creating_initial_conditions/index.html](https://swiftsimio.readthedocs.io/en/latest/creating_initial_conditions/index.html)。


## MAGI の初期条件を変換
>[!WARNING]
>現時点では変換した初期条件を SWIFT で使うことに失敗しています。それにも関わらず、なぜこの項目あるかというと、せっかく行ったこれまでの作業を"抹消"してしまうのはもったいないので、現時点でどこまで行きついたかの履歴を残すことが目的です。したがって、この項目を読んですぐに MAGI 初期条件を SWIFT で使えるわけではないことにご注意ください。
