awtk-previewer 默认使用 8000 端口，有时可能和其它应用程序冲突。最简单的解决办法就是停掉其它服务，如果不行，可以使用下面的办法修改端口：

* 1. 在 awtk-previewer 中，把 src/app/window_main.c 里的 8000 换成其它端口，并重新编译。

* 2. 修改安装之后的插件：将 ~/.vscode/extensions/awtk-team.awtk-preview-completion-0.0.1/media/main.js 里的 8000 换成其它端口。

> ~ 表示用户目录。