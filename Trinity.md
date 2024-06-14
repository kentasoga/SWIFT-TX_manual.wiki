# ローカルの設定
ホームディレクトリ直下に .ssh ディレクトリがあると思うので、そこで色々設定する。
とりあえず .ssh ディレクトリに移動：`cd ~/.ssh`  
config の設定。（configがない場合は作る: `touch config`）  
config に以下を書く。
```
Host trinity
        HostName trinity.ccs.tsukuba.ac.jp
        User Your_user_name
        IdentityFile ~/.ssh/Name_of_your_private_key
        ServerAliveInterval 60
        ServerAliveCountMax 5
```
User と IdentityFile は自分のものに設定してください。IdentityFile は秘密鍵の指定です。鍵を作るときに名前を特に指定していなければ、デフォルトでは "id_rsa" です。

# Trinity へのログイン
`ssh user_name@trinity`

# モジュールの設定
Trinity ではコンパイラ等を自分でインストールせずにロードすることで使用可能です。  
使えるモジュールになにがあるかを調べるには、`module avail`を使います。  
このコマンドを打つと以下のように出力されます。
```

---------------------------- /usr/share/Modules/modulefiles -----------------------------
dot         module-git  module-info modules     null        use.own

----------------------------------- /opt/modulefiles ------------------------------------
compiler/gcc-4.8.5             mpich/3.3/intel-19.0.2.187
compiler/gcc-6.3.1             openmpi/4.0.0/gcc-6.3.1
compiler/intel-19.0.2.187      openmpi/4.0.0/intel-19.0.2.187
intel-perflib/2018.0           slurm/18.08.5-2
mpich/3.3/gcc-6.3.1

---------------------------------- /optC79/modulefiles ----------------------------------
C79/mpich/3.3/gcc-6.3.1            C79/openmpi/4.0.0/gcc-6.3.1
C79/mpich/3.3/intel-19.0.2.187     C79/openmpi/4.0.0/intel-19.0.2.187
```
とりあえず、コンパイラをロードしてみましょう。  
`module load compiler/gcc-6.3.1`

次に、モジュールがちゃんとロードできたか確認しましょう:
`module list`。
うまくいっていれば次のようなメッセージが出力されます。
```
Currently Loaded Modulefiles:
  1) compiler/gcc-6.3.1
```
ちなみに失敗していると`No Modulefiles Currently Loaded.`って言われます。

module load を Trinity にログインする度に行うのは面倒だという人は bashrc に書いておきましょう。`~/.bashrc`というファイルがある（ない場合は作る）のでそのファイルに`module load compiler/gcc-6.3.1`を書いておけばログイン時に自動的にロードしてくれます。

ロードしたコンパイラを別のものに変えたい場合がときどきあります。その際、以前にロードしたものをやめたい場合は `module purge` を使うといいでしょう。

# ジョブの投げ方
ジョブの投げ方の詳しい解説は研究室Wikiの「各種設定」→「計算機環境」のページにマニュアルがあるのでそちらを参照。  
とりあえず、Trinity で `./a.out` をしたいときに投げるジョブスクリプトは以下のような感じです。
```
#!/bin/bash
#SBATCH -J JOB_NAME                     # name of run
#SBATCH -p defq                         # partition name
#SBATCH -t 24:00:00                     # calculation time

./a.out
```

上記の内容が書かれたジョブスクリプトの名前が "job.sh" のときに、ジョブの投入のやり方は、`sbatch job.sh`です。

ジョブが投入されたかどうかは`squeue`で確認できます。また、一度投入したジョブを途中でやめる場合は`scancel JOBID`で止められます。


