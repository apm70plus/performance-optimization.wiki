## Git是什么？
Git是目前世界上最先进的分布式版本控制系统。其工作原理如下：  

![git](https://raw.githubusercontent.com/wiki/apm70plus/performance-optimization/uploads/48fa8f55b2efd076c9da0fcabd253ab3/git.jpg)

## SVN与Git最主要的区别
SVN是集中式版本控制系统，版本库集中放在中央服务器。工作的时候需要先从中央服务器获取最新的文件版本，工作完成再把最新的版本提交到中央服务器。
如果网速慢的话，特保是大型项目，使用体验不太好，与服务器之间进行的版本比对工作负载很高。

Git是分布式版本控制系统，它是可以没有中央服务器的，每个人的电脑就可以是一个完整的版本库。本地版本库一方面不依赖于网络，另一方面，本地的使用体验远比依赖中央服务器的要好。需要团队协作的时候，可以将变更都推送给同一个远程版本库，并从该版本库拉取更新，就可以实现协作了。

## 安装
- windows安装git  
msysgit是 windows版的Git，从网上下载安装.exe文件即可。  
安装完成后，需要设置全局的账户信息。因为Git是分布式版本控制系统，所以需要填写用户名和邮箱作为用户标识。  
```
git config --global user.name "daliu"
git config --global user.email "daliu@neusoft.com"
```

**注意**：git config --global 参数，表示你这台机器上所有的Git仓库都会使用这个配置，当然你也可以对某个仓库指定不同的用户名和邮箱。

## 常用操作

git 自带的帮助文档非常有用，帮助文档是学习Git的最佳入口  
```
$ git help
用法：git [--version] [--help] [-C <path>] [-c name=value]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

这些是各种场合常见的 Git 命令：

开始一个工作区（参见：git help tutorial）
   clone      克隆一个仓库到一个新目录
   init       创建一个空的 Git 仓库或重新初始化一个已存在的仓库

在当前变更上工作（参见：git help everyday）
   add        添加文件内容至索引
   mv         移动或重命名一个文件、目录或符号链接
   reset      重置当前 HEAD 到指定状态
   rm         从工作区和索引中删除文件

检查历史和状态（参见：git help revisions）
   bisect     通过二分查找定位引入 bug 的提交
   grep       输出和模式匹配的行
   log        显示提交日志
   show       显示各种类型的对象
   status     显示工作区状态

扩展、标记和调校您的历史记录
   branch     列出、创建或删除分支
   checkout   切换分支或恢复工作区文件
   commit     记录变更到仓库
   diff       显示提交之间、提交和工作区之间等的差异
   merge      合并两个或更多开发历史
   rebase     本地提交转移至更新后的上游分支中
   tag        创建、列出、删除或校验一个 GPG 签名的标签对象

协同（参见：git help workflows）
   fetch      从另外一个仓库下载对象和引用
   pull       获取并整合另外的仓库或一个本地分支
   push       更新远程引用和相关的对象

命令 'git help -a' 和 'git help -g' 显示可用的子命令和一些概念帮助。
查看 'git help <命令>' 或 'git help <概念>' 以获取给定子命令或概念的
帮助。

```


### 1. `git init` 创建版本库
在你电脑的特定目录下，执行`git init`操作，就会将该目录变成git可管理的仓库。
这时候该目录下会多了一个.git的目录，这个目录是Git来跟踪管理版本的，千万不要人为修改这个目录里面的文件，否则，会把git仓库给搞坏了。

### 2. `git add` 添加文件到暂存区
```
# 新建一个文件 test.txt，添加到暂存区
$ git add test.txt
# 如果要把目录下（包括子目录）所有新建的文件添加到暂存区，使用 --all
$ git add --all
```

### 3. `git status` 查看当前分支，暂存区是否有待提交的文件
```
$ git status
位于分支 2.1.0
您的分支与上游分支 'origin/2.1.0' 一致。
无文件要提交，干净的工作区

# 我们修改README.md文件后，执行上面的命令看下效果
$ git status
位于分支 2.1.0
您的分支与上游分支 'origin/2.1.0' 一致。
尚未暂存以备提交的变更：
  （使用 "git add <文件>..." 更新要提交的内容）
  （使用 "git checkout -- <文件>..." 丢弃工作区的改动）

	修改：     README.md

修改尚未加入提交（使用 "git add" 和/或 "git commit -a"）
```

### 4. `git commit` 暂存区内容提交到仓库
```
$ git commit README.md -m "本次提交的注释"
# 如果要提交所有变更，使用 -a
$ git commit -a -m "本次提交的注释"
```

