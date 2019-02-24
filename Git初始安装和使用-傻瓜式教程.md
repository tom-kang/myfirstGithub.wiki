Welcome to the myfirstGithub wiki!
##github网页部分
1.github 是 只能使用git作为版本库管理的网站社区
先注册个账号,英文不好看不懂网页的建议用谷歌浏览器,有自动翻译插件

2.点击右上角的+号,new repository创建一个自己的仓库,
仓库名一般和项目名一致, 项目描述, 初始化readme文件可以勾选上

3.创建好后可以看到右边有个绿色的 clone和download,用来通过http或者SSH的方式来将项目下载到本地

##git软件部分
1.去官网下载Git-2.18.0-64-bit.exe,软件,选择自己合适的位数和版本,
安装一般都是默认一路走到底,中间有部安装在C盘的可以改别的盘
cmd --命令行 输入git 来看是否正确安装配置

2.安装好后设置全局变量
右键---git bash here --
设置用户名 git config --global user.name "用户名"
设置密码  git config --global user.email "邮箱地址"

##使用git可视化工具 小乌龟进行管理部分
1.安装TortoiseGit-2.6.0.0-64bit.msi 软件
然后去安装目录下找到
2.D:\Program Files\TortoiseGit\bin puttygen.exe文件,点击generate,生成小乌龟的公钥,
此处注意鼠标最好始终保持在页面前方点点
3.将进度条下方的公钥 ---进入github官网---settings ---SSHKey 配置进去
然后点击save private 保存私钥,以ppk为结尾的文件
4.打开 同目录下的 pageant.exe,将ppk结尾的文件添加进去

##github和小乌龟管理工具关联
1.进入github官网,找到自己刚才创建的项目--**点击绿色的clone按钮**,选择SSH,复制
2.进入自己本地磁盘, 右键--tortoiseGit--clone---复制刚才的ssh地址, 下面再配上
puttykey ---选中刚才自己生成的ppk文件

点击ok,大功告成,本地磁盘中的.git文件记录了git仓库的信息








