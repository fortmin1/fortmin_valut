# 基本语法
## type命令
如果要查看一个命令的所有定义，可以使用`type`命令的`-a`参数
```sh
$ type -a echo
echo is shell builtin
echo is /usr/bin/echo
echo is /bin/echo
```
`type`命令的`-t`参数，可以返回一个命令的类型：别名（alias），关键词（keyword），函数（function），内置命令（builtin）和文件（file）。
```sh
$ type -t bash
file
$ type -t if
keyword
```
## 快捷键
- `Ctrl + L`：清除屏幕并将当前行移到页面顶部。
- `Ctrl + C`：中止当前正在执行的命令。
- `Shift + PageUp`：向上滚动。
- `Shift + PageDown`：向下滚动。
- `Ctrl + U`：从光标位置删除到行首。
- `Ctrl + K`：从光标位置删除到行尾。
- `Ctrl + W`：删除光标位置前一个单词。
- `Ctrl + D`：关闭 Shell 会话。
- `↑`，`↓`：浏览已执行命令的历史记录。
# 模式扩展
