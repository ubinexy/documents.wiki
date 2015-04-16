新建了一个仓库，利用 github 自带的项目维基功能

存放些临时的文档。




附：

发现自己还是会忘记，把 github wiki 的[[语法|https://github.com/github/gollum/wiki]]贴在这里test
test

2015年４月16日更新：
## 关于安装 github-gollum
如果你尝试过自己安装 gollum，你会发现安装过程挺麻烦的,  
要解决依赖，手动编译，还要打补丁  
尤其是对于不熟悉 ruby 的人来说（其实我就是的）.

现在给大家提供一个简单的安装方法--利用docker.  
我把自己的安装过程记录下. 我的安装环境是ubuntu 14.04

### 1. 安装docker
过程不详细说了,记得最后改下docker的权限
### 2. 安装gollum
```
$ docker search gollum
```
可以看到不少现成的镜像,我果断选择starred数最多的
```
$ docker pull suttang/gollum
```
大概600多兆,速度也不算慢. 
### 3. 运行gollum

比如, 我在本地的 `~/gollum` 用于和 github 的 ubinexy/documents.wiki 同步
```
$ git clone https://github.com/ubinexy/documents.wiki.git ~/gollum
正克隆到 'gollum'...
	remote: Counting objects: 31, done.
remote: Total 31 (delta 0), reused 0 (delta 0), pack-reused 31
Unpacking objects: 100% (31/31), done.
检查连接... 完成。
$ cd ~/gollum
$ docker run -d -P -v ~/gollum:/root/wikidata suttang/gollum --allow-uploads --mathjax
7ee88effc6e451de94d0012ef8519e4d643c3100607b3312bc63d3f2f59c804d
```
查看分配的端口
```
$ docker port 7ee8
4567/tcp -> 0.0.0.0:49157
```
在浏览器地址栏打开 0.0.0.0:49157 即可  
详细的suttang/gollum的命令请看作者的[说明](https://registry.hub.docker.com/u/suttang/gollum/)
### 4. 同步到github

```
git add .
git commit -m '....'
git push origin master
```
