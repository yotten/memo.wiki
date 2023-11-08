
WindowsPCスペック  
メモリ：8GB  
Yoctoリファレンスによるとディスク容量：90GB、RAM：8GB必要。  
.wslconfigでRAMの変更が可能。  


# wsl2でyocto環境を構築

## 参考資料
* wsl2でqemuを起動する  
https://qiita.com/eggman/items/cdcfe885da1547be07f9  
https://zenn.dev/blackengineer/articles/525cd174a0f333cce430
* yoctoでqemuを起動する  
[Yocto公式ページ](https://docs.yoctoproject.org/#what-is-the-yocto-project)  
[LeavaTailの日記](https://leavatail.hatenablog.com/entry/2020/02/23/150022)

## 手順
### 公式の通り以下を実施する  
`sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev python3-subunit mesa-common-dev zstd liblz4-tool file locales`

### Pokyをクローン  
`git clone git://git.yoctoproject.org/poky`  

### ブランチをKirkstoneにする  
`cd poky`
`git checkout kirkstone`

### ビルド環境の初期化  
`source oe-init-build-env`

### conf/local.confを修正
MACHINE ?= "qemuarm64"を有効にする

### bitbake実行
`bitbake core-image-minimal`  

#### pokyのディレクトリ構造  
<pre>
poky/  
├ classes/  
│ └ core-image.bbclass  
└ meta/  
  └ recipes-core/  
    └ images/  
      ├ core-image-base.bb  
      ├ core-image-minimal.bb  
</pre>
#### FEATURE_PACKAGES変数について
core-image.bbclassに定義されている以下について
<pre>
FEATURE_PACKAGES_weston = "packagegroup-core-weston"
</pre>
IMAGE_FEATURESに「weston」が追加されている場合、 packagegroup-core-westonがイメージに含まれる。


※ マシンスペックの問題か、bitbake途中でエラーが発生したので、.wslconfigを修正。  
   /mnt/c/Users/(ユーザ名)/.wslconfig  
   memory=1GB→2GBに変更。
  
runqemu qemuarm64 nographic
`bitbake coreimageminimal`
* raspberryPI用のqemuを起動する
