
WindowsPCスペック  
メモリ：8GB  
Yoctoリファレンスによるとディスク容量：90GB、RAM：8GB必要。  
.wslconfigでRAMの変更が可能。  

# Todo
* wsl2でqemuを起動する  
https://qiita.com/eggman/items/cdcfe885da1547be07f9  
https://zenn.dev/blackengineer/articles/525cd174a0f333cce430
* yoctoでqemuを起動する  
[Yocto公式ページ](https://docs.yoctoproject.org/#what-is-the-yocto-project)  
[LeavaTailの日記](https://leavatail.hatenablog.com/entry/2020/02/23/150022)

公式の通り以下を実施する  
`sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev python3-subunit mesa-common-dev zstd liblz4-tool file locales`

Pokyをクローン  
`git clone git://git.yoctoproject.org/poky`  

ブランチをKirkstoneにする  
`cd poky`
`git checkout kirkstone`

ビルド環境の初期化  
source oe-init-build-env
  
bitbake core-image-minimal  
runqemu qemuarm64 nographic
`bitbake coreimageminimal`
* raspberryPI用のqemuを起動する
