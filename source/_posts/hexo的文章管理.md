---
title: hexo的文章管理
date: 2024-07-14 21:36:42
tags: 
  - 标签1
  - 标签2
  - 标签3
---

使用Hexo管理文章可以通过几种不同的方法来实现，以下是一些常见的管理文章的方法：

1. **手动管理**

   - 使用命令行工具创建新的文章：`hexo new "Post Title"` 或者 `hexo n "Post Title"`。
   - 文章将自动创建在`source/_posts`目录下，文件名基于文章标题。
   - 编辑文章需要手动在`source/_posts`目录下找到相应的`.md`文件。
   - 修改完成后，使用`hexo generate`或`hexo g`来重新生成站点。
   - 使用`hexo server`或`hexo s`来预览更改。
   - 部署到远程服务器使用`hexo deploy`或`hexo d`。

2. **使用Hexo插件**

   - **Hexo Admin**：这是一个图形界面插件，允许你在浏览器中管理文章、分类、标签，并且可以一键部署到GitHub Pages等地方。安装此插件后，你可以在本地服务器上访问`localhost:4000/admin`（或你的服务器地址）来登录并管理你的博客。

   ```
   npm install hexo-admin --save
   ```

3. **编辑工具**

   - 如Typora，可以用来编写Markdown文件，然后再导入到Hexo中。

##### 直接在source/_posts目录下新建md文件，和使用命令行工具创建新的文章是一样的吗

直接在`source/_posts`目录下创建文件可以达到同样的目的，但你需要确保手动添加必要的元数据，在Hexo中，修改或删除文章主要是通过编辑或删除相应的Markdown文件来实现的，但是Hexo并没有直接提供一个特定的命令来修改文章内容。
