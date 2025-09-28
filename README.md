# liteview

#### 介绍
LiteView是一个面向国产架构和操作系统的浏览器，采用中科院软件所研发自主可控的浏览器内核Livi，具备资源占用低、渲染性能强、可快速移植等特性。

Livi浏览器内核是一个在chromium基础上进行精简的浏览器内核软件，将精简的重心放在网页的排版和渲染方面，将与此无关的内容都精简掉，因而Livi浏览器内核比较小，采用纯C接口调用，适合运行在计算资源比较有限的机器中，用来显示网页等。目前Livi浏览器内核支持运行在Linux操作系统中，包括openEuler、麒麟和Ubuntu等。


#### 安装教程

###### 依赖安装
```shell
sudo yum install make
sudo yum install automake
sudo yum install gcc
sudo yum install gcc-c++
sudo yum install kernel-devel

sudo yum install cmake
sudo yum install libev-devel
sudo yum install openssl-devel
sudo yum install gtk3-devel
sudo yum install sqlite-devel
```

###### 编译步骤
```shell
cd /path/to/source
mkdir build
cd build
cmake ..
cd ..
make -C build
./release.sh
```

###### 运行
```shell
./livi-browser/liteview
```


#### 参与贡献

1.  Fork 本仓库
2.  新建 Feat_xxx 分支
3.  提交代码
4.  新建 Pull Request


#### 特技

1.  使用 Readme\_XXX.md 来支持不同的语言，例如 Readme\_en.md, Readme\_zh.md
2.  Gitee 官方博客 [blog.gitee.com](https://blog.gitee.com)
3.  你可以 [https://gitee.com/explore](https://gitee.com/explore) 这个地址来了解 Gitee 上的优秀开源项目
4.  [GVP](https://gitee.com/gvp) 全称是 Gitee 最有价值开源项目，是综合评定出的优秀开源项目
5.  Gitee 官方提供的使用手册 [https://gitee.com/help](https://gitee.com/help)
6.  Gitee 封面人物是一档用来展示 Gitee 会员风采的栏目 [https://gitee.com/gitee-stars/](https://gitee.com/gitee-stars/)
