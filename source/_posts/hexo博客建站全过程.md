---
title: hexo博客建站全过程
date: 2026-11-28 15:02:30
tags:
---
好主意！把整个流程顺下来，不仅是为你这次的成功做一个复盘，更是给你留下一份“建站操作手册”。以后你换了新电脑，或者朋友想让你教他，直接看这一篇就能完全复刻。

这是属于你的《Hexo + GitHub 博客建站全记录》，我们总共经历了五个阶段：

---

第一阶段：装备打底（安装必备软件）

在开始建站前，必须要有三个基础工具：

1. Node.js：Hexo 运行的基础环境（安装时会自动附带 npm 包管理器）。
2. Git：代码版本管理工具，也是推送到 GitHub 的桥梁。
   (验证方法：在 cmd 窗口中输入 node -v、npm -v 和 git --version 出现版本号即可)

第二阶段：本地筑巢（本地跑通博客）

1. 安装 Hexo：在命令行输入 npm install -g hexo-cli。
2. 创建站点（避坑：千万别在 C 盘根目录）：
   · 在 D 盘新建文件夹（如 my-blog）。
   · 命令行执行 D: 然后 cd my-blog 进入该文件夹。
   · 执行 hexo init 下载博客骨架。
   · 执行 npm install 安装依赖。
3. 本地预览：
   · 输入 hexo s 启动本地服务器。
   · 浏览器访问 http://localhost:4000 看到网页，说明本地建站成功！

第三阶段：通往世界（推送到 GitHub）

1. 建仓库：登录 GitHub，新建一个名为 你的用户名.github.io 的公开仓库。
2. 配置 Git 身份（防报错）：
   · git config --global user.email "你的邮箱"
   · git config --global user.name "你的用户名"
3. 推送到云端：
   · git init (初始化 Git 仓库)
   · git add . (把所有文件加入缓存)
   · git commit -m "first commit" (提交)
   · git remote add origin https://github.com/你的用户名/你的用户名.github.io.git (连接远程仓库)
   · git push -u origin main (推送，此时需在弹窗中授权登录 GitHub)

第四阶段：自动化流水线（配置 GitHub Actions）

（这是避开 Hexo 传统部署坑的最佳方案）

1. 创建配置文件：
   · 在你的电脑上，进入 D:\my-blog 目录。
   · 使用命令行快捷创建：notepad .github\workflows\pages.yml（避坑：用命令行建绝对不会有 .txt 后缀的烦恼）。
   · 把标准的一套 YAML 流水线代码粘贴进去保存。
2. 推送到 GitHub：
   · git add .
   · git commit -m "add workflow"
   · git push
3. 开启设置：
   · 进入 GitHub 仓库的 Settings -> Pages。
   · 把 Source（来源）从“从分支部署”改为 “GitHub Actions”。
4. 见证奇迹：
   · 去 Actions 页面，看到流水线任务变成绿色对勾。
   · 访问 https://你的用户名.github.io，博客正式上线！

第五阶段：日常维护（以后怎么发文章？）

你以后写的每一篇文章，都不会自动跑到网上，需要经历下面这个“三步走”：

1. 新建文章：黑窗口输入 hexo new "文章标题"。
2. 写作：用 VS Code 打开 source/_posts/文章标题.md，写完保存。
3. 一键发布（最重要）：
   · 执行 hexo g（生成静态文件）
   · 执行 git add .（暂存变动）
   · 执行 git commit -m "更新文章"（记录变动）
   · 执行 git push（推送到 GitHub，流水线会自动帮你部署，等一两分钟网页就更新了）

---

💡 顺便记下你踩过的 3 个经典坑（以后绝不再犯）：

1. 权限坑：在 C 盘系统目录或 D 盘纯根目录下直接建站，容易报 EPERM 权限错误。解决：建个正常名字的文件夹再进去操作。
2. 后缀坑：Windows 默认隐藏文件后缀，导致建出了 pages.yml.txt。解决：用命令行 notepad xxxx 直接创建，或者打开系统设置勾选“显示文件扩展名”。
3. 依赖坑：如果以后运行 npm install 遇到网络卡死或报错，大概率是 npm 官方源太慢。解决：执行 npm config set registry https://registry.npmmirror.com 换成国内淘宝镜像。

---
