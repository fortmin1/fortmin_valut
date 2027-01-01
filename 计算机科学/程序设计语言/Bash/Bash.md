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
Shell 接收到用户输入的命令以后，会根据空格将用户的输入，拆分成一个个词元（token）。然后，Shell 会扩展词元里面的特殊字符，扩展完成后才会调用相应的命令。
这种特殊字符的扩展，称为模式扩展（globbing）。其中有些用到通配符，又称为通配符扩展（wildcard expansion）。Bash 一共提供八种扩展。
- 波浪线扩展
- `?` 字符扩展
- `*` 字符扩展
- 方括号扩展
- 大括号扩展
- 变量扩展
- 子命令扩展
- 算术扩展
## 波浪线扩展
波浪线`~`会自动扩展成当前用户的主目录。
```sh
# 进入 /home/me/foo 目录
$ cd ~/foo
```
`~user`表示扩展成用户`user`的主目录。
```sh
$ echo ~foo
/home/foo

$ echo ~root
/root
```
`~+`会扩展成当前所在的目录，等同于`pwd`命令。
```sh
$ cd ~/foo
$ echo ~+
/home/me/foo
```
##  `?`字符扩展
`?`字符代表文件路径里面的任意单个字符，不包括空字符。比如，`Data???`匹配所有`Data`后面跟着三个字符的文件名。
`?` 字符扩展属于文件名扩展，只有文件确实存在的前提下，才会发生扩展。如果文件不存在，扩展就不会发生。
```sh
# 当前目录有 a.txt 文件
$ echo ?.txt
a.txt

# 当前目录为空目录
$ echo ?.txt
?.txt
```
## `*` 字符扩展
`*`字符代表文件路径里面的任意数量的任意字符，包括零个字符。
注意，`*`字符扩展属于文件名扩展，只有文件确实存在的前提下才会扩展。如果文件不存在，就会原样输出。
```sh
# 当前目录不存在 c 开头的文件
$ echo c*.txt
c*.txt
```