---
title: Hexo博客的搭建
date: 2025-03-23 01:39:11
tags: Hexo
categories: 博客搭建
---

### 环境搭建

Hexo 基于 Node.js，搭建过程中还需要使用 npm（Node.js 已带） 和 git，因此先搭建本地操作环境，安装 Node.js 和 Git。

- Node.js：https://nodejs.org/zh-cn

- Git：https://git-scm.com/downloads

### 本地安装 Hexo 博客程序

新建一个文件夹用来存放 Hexo 的程序文件，如 Hexo-Blog。打开该文件夹
右键 -> Git Bash Here。

#### 安装 Hexo

使用 npm 一键安装 Hexo 博客程序：

```bash
npm install hexo-cli -g
```

Hexo 初始化和本地预览：

```bash
hexo init blog     # 初始化
cd blog
npm install    # 安装组件
```

完成后依次输入下面命令，启动本地服务器进行预览：

```bash
hexo g   # 生成页面
hexo s   # 启动预览
```

访问 http://localhost:4000，出现 Hexo 默认页面，本地博客安装成功！

### 开始使用

#### 发布文章

进入博客所在目录，右键打开 Git Bash Here，创建博文：

```bash
hexo new "My New Post"
```

然后 source 文件夹中会出现一个 My New Post.md 文件，就可以使用 Markdown 编辑器在该文件中撰写文章了。

```bash
hexo g   # 生成页面
hexo d   # 部署发布
```

也可以不使用命令自己创建 .md 文件，只需在文件开头手动加入如下格式 Front-matter 即可，写完后运行 hexo g 和 hexo d 发布。

```
---
title: Hello World # 标题
date: 2019/3/26 hh:mm:ss # 时间
categories: # 分类
- Diary
tags: # 标签
- PS3
- Games
---

摘要
<!--more-->
正文
```

#### 网站设置

包括网站名称、描述、作者、链接样式等，全部在网站目录下的 _config.yml 文件中，在后面介绍，也参考官方文档按需要编辑。

注意：冒号后要加一个空格！
