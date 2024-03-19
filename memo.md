# サブグリッドモデルの改変に関して
例えば、star_formation のモデルを変えるときに、どこをいじればよいかを確認したい。  
src/star_formation/TSUKUBA に入っているのは、ヘッダーファイルのみで、.c ファイルはどこ？  

"runnner_others.c" に runner_do_star_formation 関数が用意されている。たぶん、これで星形成モデルが呼ばれるはず。  

runner_do_star_formation を呼んでいるのが、"runner_main.c" 内の runner_main 関数。  
ここで、よくわからないのが、この runner_main 関数がプログラム中で呼ばれるのが、一回のみで、なおかつ、
メイン計算前のセットアップ時に呼ばれているように見える。  

`grep -r runner_main *` の出力結果（ただし、長いので Makefile, Makefile.in, Makefile.am は省略）  
```
engine_config.c:    if (pthread_create(&e->runners[k].thread, NULL, &runner_main,
バイナリファイル libswiftsim_la-engine_config.o に一致しました
libswiftsim_la-runner_main.lo:# libswiftsim_la-runner_main.lo - a libtool object file
libswiftsim_la-runner_main.lo:non_pic_object='libswiftsim_la-runner_main.o'
バイナリファイル libswiftsim_la-runner_main.o に一致しました
バイナリファイル mpi-engine_config.o に一致しました
mpi-runner_main.lo:# mpi-runner_main.lo - a libtool object file
mpi-runner_main.lo:non_pic_object='mpi-runner_main.o'
バイナリファイル mpi-runner_main.o に一致しました
runner.h:void *runner_main(void *data);
runner_doiact_undef.h: * based on the values of some macros defined in runner_main.c
runner_main.c:void *runner_main(void *data) {
```


engine_config が呼ばれるのは、"swift.c" の main関数内の main loop 前。（場所は1000行と1500行当たりで２回あるのは restart or not)


engine_config で runner_main が走り始める。  
runner_main の中は２つの無限ループ構造。外側のループは engine_clean() が呼ばれない限り終わらない。  
内側のループは新しいタスクがなくなるまで終わらない。 



# swift.c
Main loop の中に engine_step().  
engine_step() の中に runner を走らせる engine_launch() がある。  
