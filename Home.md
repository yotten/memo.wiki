<summary>折りたたまれるタイトル</summary>
<pre>
<code>
折りたたまれる部分
折りたたまれる部分
折りたたまれる部分
</code>
</pre>
</details>

## core-image.bbclassのレシピを確認
poky/meta/recipes-core/images/core-image-base.bbより
```Java:poky/meta/recipes-core/images/core-image-base.bb
SUMMARY = "A console-only image that fully supports the target device \
hardware."

IMAGE_FEATURES += "splash"

LICENSE = "MIT"

inherit core-image
```
`inherit core-image`はcoreimage.bbclassの処理を取り込むという意味。  
poky/meta/classes/core-image.bbclassより
```
FEATURE_PACKAGES_weston = "packagegroup-core-weston"
FEATURE_PACKAGES_x11 = "packagegroup-core-x11"
FEATURE_PACKAGES_x11-base = "packagegroup-core-x11-base"
FEATURE_PACKAGES_x11-sato = "packagegroup-core-x11-sato"
FEATURE_PACKAGES_tools-debug = "packagegroup-core-tools-debug"
FEATURE_PACKAGES_eclipse-debug = "packagegroup-core-eclipse-debug"
FEATURE_PACKAGES_tools-profile = "packagegroup-core-tools-profile"
FEATURE_PACKAGES_tools-testapps = "packagegroup-core-tools-testapps"
FEATURE_PACKAGES_tools-sdk = "packagegroup-core-sdk packagegroup-core-standalone-sdk-target"
FEATURE_PACKAGES_nfs-server = "packagegroup-core-nfs-server"
FEATURE_PACKAGES_nfs-client = "packagegroup-core-nfs-client"
FEATURE_PACKAGES_ssh-server-dropbear = "packagegroup-core-ssh-dropbear"
FEATURE_PACKAGES_ssh-server-openssh = "packagegroup-core-ssh-openssh"
FEATURE_PACKAGES_hwcodecs = "${MACHINE_HWCODECS}"

# IMAGE_FEATURES_REPLACES_foo = 'bar1 bar2'
# Including image feature foo would replace the image features bar1 and bar2
IMAGE_FEATURES_REPLACES_ssh-server-openssh = "ssh-server-dropbear"
# Do not install openssh complementary packages if either packagegroup-core-ssh-dropbear or dropbear
# is installed # to avoid openssh-dropbear conflict
# see [Yocto #14858] for more information
PACKAGE_EXCLUDE_COMPLEMENTARY:append = "${@bb.utils.contains_any('PACKAGE_INSTALL', 'packagegroup-core-ssh-dropbear dropbear', ' openssh', '' , d)}"

# IMAGE_FEATURES_CONFLICTS_foo = 'bar1 bar2'
# An error exception would be raised if both image features foo and bar1(or bar2) are included

MACHINE_HWCODECS ??= ""

CORE_IMAGE_BASE_INSTALL = '\
    packagegroup-core-boot \
    packagegroup-base-extended \
    \
    ${CORE_IMAGE_EXTRA_INSTALL} \
    '

CORE_IMAGE_EXTRA_INSTALL ?= ""

IMAGE_INSTALL ?= "${CORE_IMAGE_BASE_INSTALL}"

inherit image
```
IMAGE_FEATURESにssh-server-dropbearが含まれている場合は、packagegroup-core-ssh-dropbearがインストール対象になる。
poky/meta/classes/image.bbclassより
```
...
export PACKAGE_INSTALL ?= "${IMAGE_INSTALL} ${ROOTFS_BOOTSTRAP_INSTALL} ${FEATURE_INSTALL}"
...
```
最終的なインストール対象がPACKAGE_INSTALLに集約される。  
* IMAGE_INSTALL  
local.confやイメージのレシピなどでパッケージを追加する場合にパッケージ名を指定する。
* ROOTFS_BOOTSTRAP_INSTALL
* FEATURE_INSTALL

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
1. 公式の通り以下を実施する  
`sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev python3-subunit mesa-common-dev zstd liblz4-tool file locales`

1. Pokyをクローン  
`git clone git://git.yoctoproject.org/poky`  

1. ブランチをKirkstoneにする  
`cd poky`
`git checkout kirkstone`

1. ビルド環境の初期化  
`source oe-init-build-env`

1. conf/local.confを修正  
MACHINE ?= "qemuarm64"を有効にする

1. bitbake実行  
`bitbake core-image-minimal`  

1. pokyのディレクトリ構造  
<pre>
poky/  
├ classes/  
│ └ core-image.bbclass  
└ meta/  
  └ recipes-core/  
    └ images/  
      ├ core-image-base.bb    ← core-image(.bbclass)をベースとしている
      ├ core-image-minimal.bb  
</pre>
#### FEATURE_PACKAGES変数について
core-image.bbclassに定義されている以下について
<pre>
FEATURE_PACKAGES_weston = "packagegroup-core-weston"
</pre>
IMAGE_FEATURES変数に「weston」が追加されている場合、 packagegroup-core-westonがイメージに含まれる。

#### 作業用meta-localの作成
最小構成は以下になる。
<pre>
meta-local
└ conf
　└ layer.conf
</pre>
参考：[raspberrypiでメディアサーバ(その2)](https://mickey-happygolucky.hatenablog.com/entry/2015/01/20/221652)  

#### build成果物
<pre>  
build  
└ tmp  
  ├ deploy/  
  │ ├ image/  
  │ │ └ qemuarm64  
  │ └ licence/
  └ log/
    └ cooker/
      └ qemuarm64/
        └ console-latest.log 
</pre>
#### systemdについて
ユニットファイルについて、basic.targetより早くserviceを起動させたい場合、`DefaultDependencies=no`の記載が必要。
https://man.kusakata.com/man/systemd.special.7.html  

#### yoctoのコマンド
* bitbake (recipe) でビルド
* bitbake -e (recipe) 変数の確認
* bitbake-layers show-layers 読み込むレイヤの表示
* bitbake-layers show-recipes 読み込むレシピの表示
* oe-pkgdata-util list-pkgs パッケージリストを表示
* oe-pkgdata-util list-pkg-files (package) パッケージに含まれるファイル  
<pre>
$ oe-pkgdata-util list-pkg-files grep
grep:
        /bin/egrep.grep
        /bin/fgrep.grep
        /bin/grep.grep
$
</pre>

[Yocto 入門](https://qiita.com/propella/items/3b57d0c40537ac8638fa)
#### 次の作業
systemdを使用  
https://qiita.com/nonemu/items/4fd768eaedaddcbdb796

※ マシンスペックの問題か、bitbake途中でエラーが発生したので、.wslconfigを修正。  
   /mnt/c/Users/(ユーザ名)/.wslconfig  
   memory=1GB→2GBに変更。

### デバッグのツールと手法
#### 失敗したタスクのログの表示(Viewing Logs from Failed Tasks)
タスクのログは${WORKDIR}/temp/log._do_taskname_.にある。  
例)  
tmp/work/qemux86-poky-linux/core-image-minimal/1.0-r0/temp/log.do_compile  
#### 変数の表示(Viewing Variable Values)  
`$ bitbake -e`  
`$ bitbake -e recipename`  

#### パッケージの表示(oe-pkgdata-util)
`oe-pkgdata-util list-pkgs`
`oe-pkgdata-util list-pkg-files sysvinit`
`oe-pkgdata-util find-path /bin/mountpoint.sysvinit`
`bitbake -g -u taskexp recipename`

runqemu qemuarm64 nographic
`bitbake coreimageminimal`
* raspberryPI用のqemuを起動する
