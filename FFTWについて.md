# FFTW について

宇宙論的な計算をするためにはFFTWのライブラリが必要。  
FFTWのバージョンは、3.3.x 以上が必要。  
基本的にはインストールしたあとに PATH を通しておけば、configure の段階で FFTW のディレクトリを指定する必要はないが、変な場所にインストールしてあるとうまくいかない場合があるらしい。  
その場合は、config の段階で直接 PATH を指定するやり方もある。  
`./configure --with-fftw=PATH_TO_THE_FFTW_LIBRARY`  

何らかの理由で FFTW がうまくビルドできていない、かつ、上記のように config で直接 PATH を指定するやり方をすると、config が途中で止まって次のようなエラーが出力される。  
```
checking for fftw_malloc in -lfftw3... no
configure: error: something is wrong with the FFTW library!  
```
FFTW がビルドできていない、かつ、単に `./configure` だけの場合は、config 自体は（他に不具合がない限り）成功するが FFTW なしの Makefile ができあがる。  
config 後に結果の summary が出力されるのでそれをチェックするとよい。
以下は成功例。  
```
 ------- Summary --------

   SWIFT v.1.0.0

   Compiler             : mpicc
    - vendor            : gnu
    - version           : 6.3.1
    - flags             :  -flto -O3 -fomit-frame-pointer -malign-double -fstrict-aliasing -ffast-math -funroll-loops -march=broadwell -mavx2 -pthread -Wall -Wextra -Wno-unused-parameter -Wshadow -Werror -Wstrict-prototypes
   MPI enabled          : yes
   HDF5 enabled         : yes
    - parallel          : no
   METIS/ParMETIS       : no / no
   FFTW3 enabled        : yes
    .........
    以下略
```
