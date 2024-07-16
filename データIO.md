# 初期条件作成
宇宙論的な初期条件と孤立銀河の初期条件の2種類を扱えるようになることが目標。そのために、前者では MUSIC、後者には MAGI を用いる。以下、これらのコードのインストールと使い方のレビュー。

## MUSIC
wiki の別ページにすでにまとめてあるのでそちらをご参照ください。
[https://github.com/kentasoga/SWIFT-TX_manual/wiki/%E5%AE%87%E5%AE%99%E8%AB%96%E7%9A%84%E3%81%AA%E5%88%9D%E6%9C%9F%E6%9D%A1%E4%BB%B6%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9](https://github.com/kentasoga/SWIFT-TX_manual/wiki/%E5%AE%87%E5%AE%99%E8%AB%96%E7%9A%84%E3%81%AA%E5%88%9D%E6%9C%9F%E6%9D%A1%E4%BB%B6%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)

> [!NOTE]
> SWIFT 論文では宇宙論初期条件作成には、MonofonIC (Michaux et al. 2021; Hahn et al. 2021) を使うとよいと記述されています。どうやらこのコードは直接 SWIFT 形式で出力できるらしいです。MUSIC を使う場合は SWIFT 形式への変換が必要なので、最初からこちらを使う選択肢もありかと思います。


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
## はじめに
この項目は公式マニュアルに書いてあることのうち、個人的に気を付けたほうがいいところを抜き出したものです。言い方を変えれば、注意深い読者にとってこの項目は情報量が落ちた公式マニュアルの劣化版です。せっかちな方ははじめから公式マニュアルを読んだほうがよろしいかと思います。  
[公式マニュアルの初期条件に関するページ](https://swift.strw.leidenuniv.nl/docs/InitialConditions/index.html#)

## 概要
![Screenshot 2024-07-16 at 13-52-56 SWIFT_code_paper_2305 13380v2 pdf](https://github.com/user-attachments/assets/5b43e71f-23bf-4878-805c-db9d6f4e2daf)  
SWIFT は Gadget-2 の mode 3 形式をサポートしている（とされている）。mode 3 とは Gadget 形式かつ HDF5 ファイルであることを意味する。残念ながら、筆者が MAGI で Gadget-2 mode 3 形式で作ったデータを SWIFT で使うことはできなかった。（これはSWIFTがいけないのかMAGIが間違えているかはよくわかりませんが、）SWIFT に必要なヘッダー情報が欠落していたり、PartType の変更があったことが原因かと思われる。ここでは、粒子の種類を管理する PartType や宇宙論的な計算における単位系に変更があるので以下にまとめる。 


### PartType の定義変更
| PartType |     SWIFT     |   Gadget-2  |
|----------|---------------|-------------|
|    0     |      Gas      |     Gas     |
|    1     |  Dark matter  | Dark matter |
|    2     | Background DM |    Disk     |
|    3     |     Sinks     |    Bulge    |
|    4     |     Stars     |    Stars    |
|    5     |  Black Holes  |    Bndry    |
|    6     |  Neutrino DM  |      x      |

### 宇宙論計算における単位系と速度の定義の変更
Gadget-2 では宇宙論計算における単位系はハッブル定数 $h$ で規格化されているが、SWIFT では "h-free" 形式となっている。そのため、初期条件を作るときには注意が必要。ただし、これまでの初期条件をそのまま使えるように、データ読み込みの時点で "h-free" に変換するフラグも用意されている。

Gadget-2 における速度の定義はスケール因子 $a$ と固有速度 $v$ を使って、$\sqrt{a}v$ と定義されていたが、SWIFT では $v$ に変更された。

# データファイルの作り方
## 簡単な例
重力多体問題で等質量の N 個の粒子に位置と速度を乱数で与えて初期条件を作る場合を考える。この場合、swiftsimio にサンプルプログラムがあるので、それを参考にするとよい: [https://swiftsimio.readthedocs.io/en/latest/creating_initial_conditions/index.html](https://swiftsimio.readthedocs.io/en/latest/creating_initial_conditions/index.html)。ただし、サンプルプログラムは流体用の初期条件を作る場合なので、例えば`x.gas.coordinates = ...` の gas の部分を `dark_matter` に変更する必要あり。


## MAGI の初期条件を変換
>[!WARNING]
>現時点では変換した初期条件を SWIFT で使うことに**失敗**しています。それにも関わらず、なぜこの項目あるかというと、せっかく行ったこれまでの作業を"抹消"してしまうのはもったいないので、現時点でどこまで行きついたかの履歴を残すことが目的です。したがって、この項目を読んですぐに MAGI 初期条件を SWIFT で使えるわけではないことにご注意ください。

MAGI で作成した Gadget 形式の HDF5 ファイルの中身  
```
FILE_CONTENTS {
 group      /
 group      /Header
 group      /PartType1
 dataset    /PartType1/Coordinates
 dataset    /PartType1/Masses
 dataset    /PartType1/ParticleIDs
 dataset    /PartType1/Velocities
 group      /PartType2
 dataset    /PartType2/Coordinates
 dataset    /PartType2/Masses
 dataset    /PartType2/ParticleIDs
 dataset    /PartType2/Velocities
 group      /PartType3
 dataset    /PartType3/Coordinates
 dataset    /PartType3/Masses
 dataset    /PartType3/ParticleIDs
 dataset    /PartType3/Velocities
 }
}
```
上述のように PartType2, 3 が Gadget-2 と SWIFT で定義が異なるため、以下では PartType2, 3 を PartType1 に追加することと、それに伴う Header の修正を行う Python code を以下に載せる。
```python
import h5py
import numpy as np

def append_datasets(source_group, target_group, dataset_name):

    # Get the source and data.
    if dataset_name in source_group:
        source_data = source_group[dataset_name][:]
        target_data = target_group[dataset_name][:]
        
        # Combine data.
        combined_data = np.concatenate((target_data, source_data), axis=0)
        
        # Delete and create new data
        del target_group[dataset_name]
        target_group.create_dataset(dataset_name, data=combined_data)

with h5py.File('ltg.hdf5', 'a') as f:

    parttype1 = f['/PartType1']
    parttype2 = f.get('/PartType2')
    parttype3 = f.get('/PartType3')
    
    header = f['/Header']
    
    datasets = ['Coordinates', 'Masses', 'ParticleIDs', 'Velocities']

    # Calculate max value of coodinate
    MaxValue1 = np.max(parttype1['Coordinates'][:])
    MaxValue2 = np.max(parttype2['Coordinates'][:])
    MaxValue3 = np.max(parttype3['Coordinates'][:])
    MaxValue = max(MaxValue1, MaxValue2, MaxValue3)
    
    # PartType2 -> PartType1
    if parttype2 is not None:
        for dataset in datasets:
            append_datasets(parttype2, parttype1, dataset)
    
    # PartType3 -> PartType1
    if parttype3 is not None:
        for dataset in datasets:
            append_datasets(parttype3, parttype1, dataset)
    
    # Modify NumPart_ThisFile and NumPart_Total in the Header.
    num_part_this_file = header.attrs['NumPart_ThisFile']
    num_part_total = header.attrs['NumPart_Total']
    
    if parttype2 is not None:
        num_part_this_file[1] += num_part_this_file[2]
        num_part_total[1] += num_part_total[2]
        num_part_this_file[2] = 0
        num_part_total[2] = 0
    
    if parttype3 is not None:
        num_part_this_file[1] += num_part_this_file[3]
        num_part_total[1] += num_part_total[3]
        num_part_this_file[3] = 0
        num_part_total[3] = 0
    
    # Save
    header.attrs['NumPart_ThisFile'] = num_part_this_file
    header.attrs['NumPart_Total'] = num_part_total
    
    # Delete PartType2 PartType3
    if parttype2 is not None:
        del f['/PartType2']
    if parttype3 is not None:
        del f['/PartType3']

    # Make "Header" if it does not exist.
    header = f.require_group('Header')
    
    # Add "boxsize" and "dimension".
    header.attrs['BoxSize'] = MaxValue*1.0001
    header.attrs['Dimension'] = 3
```
このコードを使って初期条件を変換したファイルの中身は次の通り。
```
HDF5 "ltg.hdf5" {
FILE_CONTENTS {
 group      /
 group      /Header
 group      /PartType1
 dataset    /PartType1/Coordinates
 dataset    /PartType1/Masses
 dataset    /PartType1/ParticleIDs
 dataset    /PartType1/Velocities
 }
}
```
パッと見うまくいっている。しかし、この初期条件を SWIFT で計算させようとすると次のようなエラーが出力される。  
`[00001.7] space.c:space_init():1374: Not all g-particles are within the specified domain.`  

このエラーを出力するコードを覗いてみると、
```c
    /* Same for the gparts */
    if (periodic) {
      for (size_t k = 0; k < Ngpart; k++)
        for (int j = 0; j < 3; j++) {
          while (gparts[k].x[j] < 0) gparts[k].x[j] += s->dim[j];
          while (gparts[k].x[j] >= s->dim[j]) gparts[k].x[j] -= s->dim[j];
        }
    } else {
      for (size_t k = 0; k < Ngpart; k++)
        for (int j = 0; j < 3; j++)
          if (gparts[k].x[j] < 0 || gparts[k].x[j] >= s->dim[j])
            error("Not all g-particles are within the specified domain.");
    }
```
となっている。

現状、行き着いたのはここまでです。MAGI を使う方々に何かしら参考になることが含まれていたら幸いです。

## MUSIC 初期条件を変換
wiki の別ページにすでにまとめてあるのでそちらをご参照ください。
[https://github.com/kentasoga/SWIFT-TX_manual/wiki/%E5%AE%87%E5%AE%99%E8%AB%96%E7%9A%84%E3%81%AA%E5%88%9D%E6%9C%9F%E6%9D%A1%E4%BB%B6%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9](https://github.com/kentasoga/SWIFT-TX_manual/wiki/%E5%AE%87%E5%AE%99%E8%AB%96%E7%9A%84%E3%81%AA%E5%88%9D%E6%9C%9F%E6%9D%A1%E4%BB%B6%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)


# 出力ファイルの加工の仕方
## はじめに
ここでは、**最小の労力**で SWIFT が出力したデータから知りたい物理量を ascii で出力する方法を解説します。（意図は、とりあえず ascii にさえできれば解析や可視化はできるだろう、という程度です。）実は、SWIFT にはデータの入出力用のツール SWIFTsimIO が用意されており、それを使えば以下で説明するようなことは簡単にできます。とはいえ、そこそこの分量のあるマニュアルを読むことはこの手のシミュレーションコードを使うことに不慣れな人にはしんどく感じるかもしれません。なので、とりあえずサクッとデータを読みたいという人に向けての解説を以下で行います。まじめな方は以下の文章を読むより、SWIFTsimIO のマニュアルを読むほうが有益かと思います。[SWIFTsimIO マニュアル](https://swiftsimio.readthedocs.io/en/latest/index.html)

## 本題
まず、はじめにするべきことは、出力された HDF5 ファイルがどのような構造を持っているかを把握することである。これをするには次のコマンドを使用する: `h5dump -n FileName`。このコマンドを打つと、例えば次のような出力を得る。
```
HDF5 "ics_1Mpc.dat.hdf5" {
FILE_CONTENTS {
 group      /
 group      /Header
 group      /Parameters
 group      /PartType1
 dataset    /PartType1/Coordinates
 dataset    /PartType1/Masses
 dataset    /PartType1/ParticleIDs
 dataset    /PartType1/Velocities
 group      /Units
 }
}
```
以下に PartType1/coordinates を読み込む python code を掲載しておく。
```python
import h5py
import numpy as np
import argparse

def read_hdf5_and_write_ascii(input_file, output_file):

    # Read data.
    with h5py.File(input_file, 'r') as f:
        coordinates = f['/PartType1/Coordinates'][:]
        velocities = f['/PartType1/Velocities'][:]
        masses = f['/PartType1/Masses'][:]
        particle_ids = f['/PartType1/ParticleIDs'][:]

    # Write data
    with open(output_file, 'w') as f:
        f.write("# x y z vx vy vz ID\n")
        for coord, vel, mass, pid in zip(coordinates, velocities, masses, particle_ids):
            x, y, z = coord
            vx, vy, vz = vel
            f.write(f"{x} {y} {z} {vx} {vy} {vz} {pid}\n")

def main():

    input_file = 'input.hdf5'
    output_file = 'output.txt'

    read_hdf5_and_write_ascii(input_file, output_file)

if __name__ == "__main__":
    main()
```

