# Grackle のインストール 
## HDF5 のインストール 
Grackle を使うために必要な HDF5 をあらかじめインストールしておく。  
Trinity user は安部さんのディレクトリに HDF5 が入っているので、そちらに PATH を通しておけばよいと思われるかもしれませんが、 HDF5 が入っているディレクトリと Grackle をインストールする親ディレクトリがそろっている必要があるみたいです。どうゆうことかというと、  
HDF5 が入っているディレクトリ： /home/**mabe**/software/local  
Grackle をインストールしたいディレクトリ： /home/**soga**/software  
みたいなことはうまくいきませんでした。

HDF5 のソースをダウンロード [https://www.hdfgroup.org/downloads/hdf5/source-code/?1717494960](https://www.hdfgroup.org/downloads/hdf5/source-code/?1717494960)  
`tar -zxvf hdf5-1.14.4-2.tar.gz`  
`cd hdf5-1.14.4-2/`  
`./configure --prefix=/home/soga/software`   
`make`  
`make install`  
`make check`  


## Grackle のインストール
Grackle マニュアル [https://grackle.readthedocs.io/en/latest/index.html](https://grackle.readthedocs.io/en/latest/index.html)  
`git clone https://github.com/grackle-project/grackle`  
`git submodule update --init`  
`cd grackle`  
`./configure`  
`cd src/clib`  
Make.machine.linux-gnu の調整
```
MACH_CFLAGS   = -std=c99
LOCAL_INCLUDES_HDF5   = -I/home/soga/software/include
LOCAL_LIBS_HDF5   = -L/home/soga/software/lib
MACH_INSTALL_PREFIX = /home/soga/software
```
`make machine-linux-gnu`  
`make`  
ここまでインストール完了。

### テスト
`cd ../example`  
Makefile の調整(-lhdf5を追加) `GRACKLE_LIB = -L$(MACH_INSTALL_PREFIX)/lib -lgrackle -lhdf5`  
`make clean && make`  
`export LD_LIBRARY_PATH=/home/soga/software/lib:$LD_LIBRARY_PATH`  
`./cxx_example`  


## SWIFT で Grakle を使おうとして怒られたときのログ
`./configure --with-chemistry=GEAR_10  --with-cooling=grackle_0  --with-pressure-floor=GEAR --with-stars=GEAR --with-star-formation=GEAR --with-feedback=GEAR --with-grackle=/home/soga/software/grackle` 

`configure: error: Wrong grackle library version. Please consult the documentation for specifics.`  
なんで？  
-> SWIFT がサポートしている Grackle のバージョンは 3.2.1 らしい。[https://swift.strw.leidenuniv.nl/docs/SubgridModels/GEAR/index.html#cooling-grackle](https://swift.strw.leidenuniv.nl/docs/SubgridModels/GEAR/index.html#cooling-grackle)