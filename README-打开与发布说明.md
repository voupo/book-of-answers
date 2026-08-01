# 答案之书：打开与发布

## 本地直接打开

双击项目根目录中的 `答案之书-单文件版.html`。它已经内嵌脚本、样式、封面和插画，不需要安装 Node.js、Python 或其他依赖。

## 上传到 GitHub Pages

1. 把整个项目上传到 GitHub 仓库。
2. 在仓库 Settings → Pages 中，将发布来源设置为当前分支的 `/docs` 文件夹。
3. 保存后，GitHub Pages 会使用 `docs/index.html` 作为网页入口。

下载仓库的人也可以直接双击 `docs/index.html` 或根目录中的单文件版。

## 开发版

`书本机械原型-Mantine.html` 仍是开发入口，它依赖 `work/` 和 `assets/` 的相对目录结构，移动该文件时必须同时保留这些目录。