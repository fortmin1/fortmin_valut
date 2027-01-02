几个需要区分的命令：
set,declare
shopt
env
printenv
type
file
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
文件名扩展：
文件名扩展失败就会原样输出
花括号扩展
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
`*`只匹配当前目录，不会匹配子目录。
```sh
# 子目录有一个 a.txt
# 无效的写法
$ ls *.txt

# 有效的写法
$ ls */*.txt
```
Bash 4.0 引入了一个参数`globstar`，当该参数打开时，允许`**`匹配零个或多个子目录。因此，`**/*.txt`可以匹配顶层的文本文件和任意深度子目录的文本文件。
## 方括号扩展
方括号拓展匹配括号之中的任意一个字符,只有文件确实存在的前提下才会扩展。如果文件不存在，就会原样输出。
```sh
# 存在文件 a.txt 和 b.txt
$ ls [ab].txt
a.txt b.txt

# 只存在文件 a.txt
$ ls [ab].txt
a.txt
```
方括号扩展还有两种变体：`[^...]`和`[!...]`。它们表示匹配不在方括号里面的字符。
## [start-end] 扩展
方括号扩展有一个简写形式`[start-end]`，表示匹配一个连续的范围。比如，`[a-c]`等同于`[abc]`，`[0-9]`匹配`[0123456789]`。
```sh
# 存在文件 a.txt、b.txt 和 c.txt
$ ls [a-c].txt
a.txt
b.txt
c.txt

# 存在文件 report1.txt、report2.txt 和 report3.txt
$ ls report[0-9].txt
report1.txt
report2.txt
report3.txt
...
```
下面是一些常用简写的例子。
- `[a-z]`：所有小写字母。
- `[a-zA-Z]`：所有小写字母与大写字母。
- `[a-zA-Z0-9]`：所有小写字母、大写字母与数字。
- `[abc]*`：所有以`a`、`b`、`c`字符之一开头的文件名。
- `program.[co]`：文件`program.c`与文件`program.o`。
- `BACKUP.[0-9][0-9][0-9]`：所有以`BACKUP.`开头，后面是三个数字的文件名。
这种简写形式有一个否定形式`[!start-end]`，表示匹配不属于这个范围的字符。比如，`[!a-zA-Z]`表示匹配非英文字母的字符。
```sh
$ ls report[!1–3].txt
report4.txt report5.txt
```
## 大括号扩展
大括号扩展`{...}`表示分别扩展成大括号里面的所有值，各个值之间使用逗号分隔。比如，`{1,2,3}`扩展成`1 2 3`。
```sh
$ echo {1,2,3}
1 2 3

$ echo d{a,e,i,u,o}g
dag deg dig dug dog

$ echo Front-{A,B,C}-Back
Front-A-Back Front-B-Back Front-C-Back
```
注意，大括号扩展不是文件名扩展。它会扩展成所有给定的值，而不管是否有对应的文件存在。
逗号前面可以没有值，表示扩展的第一项为空。
```sh
$ cp a.log{,.bak}

# 等同于
# cp a.log a.log.bak
```
大括号也可以与其他模式联用，并且总是先于其他模式进行扩展。
```sh
$ echo /bin/{cat,b*}
/bin/cat /bin/b2sum /bin/base32 /bin/base64 ... ...

# 基本等同于
$ echo /bin/cat;echo /bin/b*
```
大括号可以用于多字符的模式，方括号不行（只能匹配单字符）。
```sh
$ echo {cat,dog}
cat dog
```
由于大括号扩展`{...}`不是文件名扩展，所以它总是会扩展的。这与方括号扩展`[...]`完全不同，如果匹配的文件不存在，方括号就不会扩展。这一点要注意区分。
```sh
# 不存在 a.txt 和 b.txt
$ echo [ab].txt
[ab].txt

$ echo {a,b}.txt
a.txt b.txt
```
## {start..end} 扩展
大括号扩展有一个简写形式`{start..end}`，表示扩展成一个连续序列。比如，`{a..z}`可以扩展成26个小写英文字母。
```sh
$ echo {a..c}
a b c

$ echo d{a..d}g
dag dbg dcg ddg

$ echo {1..4}
1 2 3 4

$ echo Number_{1..5}
Number_1 Number_2 Number_3 Number_4 Number_5
```
## 变量扩展
Bash 将美元符号`$`开头的词元视为变量，将其扩展成变量值。
```sh
$ echo $SHELL
/bin/bash
```
变量名除了放在美元符号后面，也可以放在`${}`里面。
```sh
$ echo ${SHELL}
/bin/bash
```
## 子命令扩展
`$(...)`可以扩展成另一个命令的运行结果，该命令的所有输出都会作为返回值。
```sh
$ echo $(date)
Tue Jan 28 00:01:13 CST 2020
```
还有另一种较老的语法，子命令放在反引号之中，也可以扩展成命令的运行结果。
```sh
$ echo `date`
Tue Jan 28 00:01:13 CST 2020
```
`$(...)`可以嵌套，比如`$(ls $(pwd))`。
## 算术扩展
`$((...))`可以扩展成整数运算的结果。
```sh
$ echo $((2 + 2))
4
```
## 字符类
`[[:class:]]`表示一个字符类，扩展成某一类特定字符之中的一个。常用的字符类如下。
- `[[:alnum:]]`：匹配任意英文字母与数字
- `[[:alpha:]]`：匹配任意英文字母
- `[[:blank:]]`：空格和 Tab 键。
- `[[:cntrl:]]`：ASCII 码 0-31 的不可打印字符。
- `[[:digit:]]`：匹配任意数字 0-9。
- `[[:graph:]]`：A-Z、a-z、0-9 和标点符号。
- `[[:lower:]]`：匹配任意小写字母 a-z。
- `[[:print:]]`：ASCII 码 32-127 的可打印字符。
- `[[:punct:]]`：标点符号（除了 A-Z、a-z、0-9 的可打印字符）。
- `[[:space:]]`：空格、Tab、LF（10）、VT（11）、FF（12）、CR（13）。
- `[[:upper:]]`：匹配任意大写字母 A-Z。
- `[[:xdigit:]]`：16进制字符（A-F、a-f、0-9）。
字符类的第一个方括号后面，可以加上感叹号`!`（或`^`），表示否定。比如，`[![:digit:]]`(或`[^[:digit:]]`)匹配所有非数字。
```sh
$ echo [![:digit:]]*
```
## 量词语法
量词语法有下面几个。
- `?(pattern-list)`：模式匹配零次或一次。
- `*(pattern-list)`：模式匹配零次或多次。
- `+(pattern-list)`：模式匹配一次或多次。
- `@(pattern-list)`：只匹配一次模式。
- `!(pattern-list)`：匹配给定模式以外的任何内容。
```sh
$ ls abc?(.)txt
abctxt abc.txt
```
上面例子中，`?(.)`匹配零个或一个点。
```sh
$ ls abc?(def)
abc abcdef
```
上面例子中，`?(def)`匹配零个或一个`def`。
```sh
$ ls abc@(.txt|.php)
abc.php abc.txt
```
上面例子中，`@(.txt|.php)`匹配文件有且只有一个`.txt`或`.php`后缀名。
```sh
$ ls abc+(.txt)
abc.txt abc.txt.txt
```
上面例子中，`+(.txt)`匹配文件有一个或多个`.txt`后缀名。
```sh
$ ls a!(b).txt
a.txt abb.txt ac.txt
```
## shopt 命令
`shopt`命令可以调整 Bash 的行为。它有好几个参数跟通配符扩展有关。
`shopt`命令的使用方法如下。
```sh
# 打开某个参数
$ shopt -s [optionname]

# 关闭某个参数
$ shopt -u [optionname]

# 查询某个参数关闭还是打开
$ shopt [optionname]
```
**（1）dotglob 参数**
`dotglob`参数可以让扩展结果包括隐藏文件（即点开头的文件）。
正常情况下，扩展结果不包括隐藏文件。
```sh
$ ls *
abc.txt
```
打开`dotglob`，就会包括隐藏文件。
```sh
$ shopt -s dotglob
$ ls *
abc.txt .config
```
**（2）nullglob 参数**
`nullglob`参数可以让通配符不匹配任何文件名时，返回空字符。
默认情况下，通配符不匹配任何文件名时，会保持不变。
```sh
$ rm b*
rm: 无法删除'b*': 没有那个文件或目录
```
上面例子中，由于当前目录不包括`b`开头的文件名，导致`b*`不会发生文件名扩展，保持原样不变，所以`rm`命令报错没有`b*`这个文件。
打开`nullglob`参数，就可以让不匹配的通配符返回空字符串。
```sh
$ shopt -s nullglob
$ rm b*
rm: 缺少操作数
```
上面例子中，由于没有`b*`匹配的文件名，所以`rm b*`扩展成了`rm`，导致报错变成了”缺少操作数“。
**（3）failglob 参数**
`failglob`参数使得通配符不匹配任何文件名时，Bash 会直接报错，而不是让各个命令去处理。
```sh
$ shopt -s failglob
$ rm b*
bash: 无匹配: b*
```
上面例子中，打开`failglob`以后，由于`b*`不匹配任何文件名，Bash 直接报错了，不再让`rm`命令去处理。
**（4）extglob 参数**
`extglob`参数使得 Bash 支持 ksh 的一些扩展语法。它默认应该是打开的。
```sh
$ shopt extglob
extglob        	on
```
它的主要应用是支持量词语法。如果不希望支持量词语法，可以用下面的命令关闭。
```sh
$ shopt -u extglob
```
**（5）nocaseglob 参数**
`nocaseglob`参数可以让通配符扩展不区分大小写。
```sh
$ shopt -s nocaseglob
$ ls /windows/program*
/windows/ProgramData
/windows/Program Files
/windows/Program Files (x86)
```
上面例子中，打开`nocaseglob`以后，`program*`就不区分大小写了，可以匹配`ProgramData`等。
**（6）globstar 参数**
`globstar`参数可以使得`**`匹配零个或多个子目录。该参数默认是关闭的。
假设有下面的文件结构。
```sh
a.txt
sub1/b.txt
sub1/sub2/c.txt
```
上面的文件结构中，顶层目录、第一级子目录`sub1`、第二级子目录`sub1\sub2`里面各有一个文本文件。请问怎样才能使用通配符，将它们显示出来？
默认情况下，只能写成下面这样。
```
$ ls *.txt */*.txt */*/*.txt
a.txt  sub1/b.txt  sub1/sub2/c.txt
```
这是因为`*`只匹配当前目录，如果要匹配子目录，只能一层层写出来。
打开`globstar`参数以后，`**`匹配零个或多个子目录。因此，`**/*.txt`就可以得到想要的结果。
```sh
$ shopt -s globstar
$ ls **/*.txt
a.txt  sub1/b.txt  sub1/sub2/c.txt
```
# 变量
## 环境变量
环境变量是 Bash 环境自带的变量，进入 Shell 时已经定义好了，可以直接使用。它们通常是系统定义好的，也可以由用户从父 Shell 传入子 Shell。
`env`命令或`printenv`命令，可以显示所有环境变量。
```sh
$ env
# 或者
$ printenv
```
下面是一些常见的环境变量。
- `BASHPID`：Bash 进程的进程 ID。
- `BASHOPTS`：当前 Shell 的参数，可以用`shopt`命令修改。
- `DISPLAY`：图形环境的显示器名字，通常是`:0`，表示 X Server 的第一个显示器。
- `EDITOR`：默认的文本编辑器。
- `HOME`：用户的主目录。
- `HOST`：当前主机的名称。
- `IFS`：词与词之间的分隔符，默认为空格。
- `LANG`：字符集以及语言编码，比如`zh_CN.UTF-8`。
- `PATH`：由冒号分开的目录列表，当输入可执行程序名后，会搜索这个目录列表。
- `PS1`：Shell 提示符。
- `PS2`： 输入多行命令时，次要的 Shell 提示符。
- `PWD`：当前工作目录。
- `RANDOM`：返回一个0到32767之间的随机数。
- `SHELL`：Shell 的名字。
- `SHELLOPTS`：启动当前 Shell 的`set`命令的参数，参见《set 命令》一章。
- `TERM`：终端类型名，即终端仿真器所用的协议。
- `UID`：当前用户的 ID 编号。
- `USER`：当前用户的用户名。
## 自定义变量
自定义变量是用户在当前 Shell 里面自己定义的变量，仅在当前 Shell 可用。一旦退出当前 Shell，该变量就不存在了。
`set`命令可以显示所有变量（包括环境变量和自定义变量），以及所有的 Bash 函数。
```sh
$ set
```
## 创建变量
Bash 没有数据类型的概念，所有的变量值都是字符串。
```sh
variable=value
```
## 读取变量
读取变量的时候，直接在变量名前加上`$`就可以了。
读取变量的时候，变量名也可以使用花括号`{}`包围，比如`$a`也可以写成`${a}`。这种写法可以用于变量名与其他字符连用的情况。
```sh
$ a=foo
$ echo $a_file

$ echo ${a}_file
foo_file
```
事实上，读取变量的语法`$foo`，可以看作是`${foo}`的简写形式。
如果变量的值本身也是变量，可以使用`${!varname}`的语法，读取最终的值。
```sh
$ myvar=USER
$ echo ${!myvar}
ruanyf
```
## 删除变量
`unset`命令用来删除一个变量。
```sh
unset NAME
```
删除一个变量，也可以将这个变量设成空字符串。
```sh
$ foo=''
$ foo=
```
## 特殊变量
（1）`$?`
`$?`为上一个命令的退出码，用来判断上一个命令是否执行成功。返回值是`0`，表示上一个命令执行成功；如果不是零，表示上一个命令执行失败。
```sh
$ ls doesnotexist
ls: doesnotexist: No such file or directory

$ echo $?
1
```
上面例子中，`ls`命令查看一个不存在的文件，导致报错。`$?`为1，表示上一个命令执行失败。
（2）`$$`
`$$`为当前 Shell 的进程 ID。
```sh
$ echo $$
10662
```
这个特殊变量可以用来命名临时文件。
```sh
LOGFILE=/tmp/output_log.$$
```
（3）`$_`
`$_`为上一个命令的最后一个参数。
```sh
$ grep dictionary /usr/share/dict/words
dictionary

$ echo $_
/usr/share/dict/words
```
（4）`$!`
`$!`为最近一个后台执行的异步命令的进程 ID。
```sh
$ firefox &
[1] 11064

$ echo $!
11064
```
上面例子中，`firefox`是后台运行的命令，`$!`返回该命令的进程 ID。
（5）`$0`
`$0`为当前 Shell 的名称（在命令行直接执行时）或者脚本名（在脚本中执行时）。
```sh
$ echo $0
bash
```
上面例子中，`$0`返回当前运行的是 Bash。
（6）`$-`
`$-`为当前 Shell 的启动参数。
```sh

$ echo $-
himBHs
```
（7）`$@`和`$#`
`$#`表示脚本的参数数量，`$@`表示脚本的参数值，参见脚本一章。
## 变量的默认值
Bash 提供四个特殊语法，跟变量的默认值有关，目的是保证变量不为空。
```sh
${varname:-word}
```
上面语法的含义是，如果变量`varname`存在且不为空，则返回它的值，否则返回`word`。它的目的是返回一个默认值，比如`${count:-0}`表示变量`count`不存在时返回`0`。
```sh
${varname:=word}
```
上面语法的含义是，如果变量`varname`存在且不为空，则返回它的值，否则将它设为`word`，并且返回`word`。它的目的是设置变量的默认值，比如`${count:=0}`表示变量`count`不存在时返回`0`，且将`count`设为`0`。
```sh
${varname:+word}
```
上面语法的含义是，如果变量名存在且不为空，则返回`word`，否则返回空值。它的目的是测试变量是否存在，比如`${count:+1}`表示变量`count`存在时返回`1`（表示`true`），否则返回空值。
```sh
${varname:?message}
```
上面语法的含义是，如果变量`varname`存在且不为空，则返回它的值，否则打印出`varname: message`，并中断脚本的执行。如果省略了`message`，则输出默认的信息“parameter null or not set.”。它的目的是防止变量未定义，比如`${count:?"undefined!"}`表示变量`count`未定义时就中断执行，抛出错误，返回给定的报错信息`undefined!`。
上面四种语法如果用在脚本中，变量名的部分可以用数字`1`到`9`，表示脚本的参数。
```sh
filename=${1:?"filename missing."}
```
上面代码出现在脚本中，`1`表示脚本的第一个参数。如果该参数不存在，就退出脚本并报错。
## declare 命令
`declare`命令可以声明一些特殊类型的变量，为变量设置一些限制，比如声明只读类型的变量和整数类型的变量。
它的语法形式如下。
```sh
declare OPTION VARIABLE=value
```
`declare`命令的主要参数（OPTION）如下。
- `-a`：声明数组变量。
- `-f`：输出所有函数定义。
- `-F`：输出所有函数名。
- `-i`：声明整数变量。
- `-l`：声明变量为小写字母。
- `-p`：查看变量信息。
- `-r`：声明只读变量。
- `-u`：声明变量为大写字母。
- `-x`：该变量输出为环境变量。
`declare`命令如果用在函数中，声明的变量只在函数内部有效，等同于`local`命令。
不带任何参数时，`declare`命令输出当前环境的所有变量，包括函数在内，等同于不带有任何参数的`set`命令。
```sh
$ declare
```
## readonly 命令
`readonly`命令等同于`declare -r`，用来声明只读变量，不能改变变量值，也不能`unset`变量。
```sh
$ readonly foo=1
$ foo=2
bash: foo：只读变量
$ echo $?
1
```
上面例子中，更改只读变量`foo`会报错，命令执行失败。
`readonly`命令有三个参数。
- `-f`：声明的变量为函数名。
- `-p`：打印出所有的只读变量。
- `-a`：声明的变量为数组。
## let 命令
`let`命令声明变量时，可以直接执行算术表达式。
```sh
$ let foo=1+2
$ echo $foo
3
```
# 字符串操作
## 字符串长度
```sh
${#varname}
```
## 子字符串
```sh
${varname:offset:length}
```
## 搜索和替换
**（1）字符串头部的模式匹配。**
以下两种语法可以检查字符串开头，是否匹配给定的模式。如果匹配成功，就删除匹配的部分，返回剩下的部分。原始变量不会发生变化。
```sh
# 如果 pattern 匹配变量 variable 的开头，
# 删除最短匹配（非贪婪匹配）的部分，返回剩余部分
${variable#pattern}

# 如果 pattern 匹配变量 variable 的开头，
# 删除最长匹配（贪婪匹配）的部分，返回剩余部分
${variable##pattern}
```
匹配模式`pattern`可以使用`*`、`?`、`[]`等通配符。
**（2）字符串尾部的模式匹配。**
以下两种语法可以检查字符串结尾，是否匹配给定的模式。如果匹配成功，就删除匹配的部分，返回剩下的部分。原始变量不会发生变化。
```sh
# 如果 pattern 匹配变量 variable 的结尾，
# 删除最短匹配（非贪婪匹配）的部分，返回剩余部分
${variable%pattern}

# 如果 pattern 匹配变量 variable 的结尾，
# 删除最长匹配（贪婪匹配）的部分，返回剩余部分
${variable%%pattern}
```
**（3）任意位置的模式匹配。**
以下两种语法可以检查字符串内部，是否匹配给定的模式。如果匹配成功，就删除匹配的部分，换成其他的字符串返回。原始变量不会发生变化。
```sh
# 如果 pattern 匹配变量 variable 的一部分，
# 最长匹配（贪婪匹配）的那部分被 string 替换，但仅替换第一个匹配
${variable/pattern/string}

# 如果 pattern 匹配变量 variable 的一部分，
# 最长匹配（贪婪匹配）的那部分被 string 替换，所有匹配都替换
${variable//pattern/string}
```
这个语法还有两种扩展形式。
```sh
# 模式必须出现在字符串的开头
${variable/#pattern/string}

# 模式必须出现在字符串的结尾
${variable/%pattern/string}
```
## 改变大小写
下面的语法可以改变变量的大小写。
```sh
# 转为大写
${varname^^}

# 转为小写
${varname,,}
```
# 算数运算
## 算术表达式
`((...))`语法可以进行**整数**的算术运算。
```sh
$ ((foo = 5 + 5))
$ echo $foo
10
```
`((...))`语法支持的算术运算符如下。
- `+`：加法
- `-`：减法
- `*`：乘法
- `/`：除法（整除）
- `%`：余数
- `**`：指数
- `++`：自增运算（前缀或后缀）
- `--`：自减运算（前缀或后缀）
注意，除法运算符的返回结果总是整数，比如`5`除以`2`，得到的结果是`2`，而不是`2.5`。
`$((...))`内部可以用圆括号改变运算顺序。
```sh
$ echo $(( (2 + 3) * 4 ))
20
```
上面例子中，内部的圆括号让加法先于乘法执行。
`$((...))`结构可以嵌套。
```sh
$ echo $(((5**2) * 3))
75
# 等同于
$ echo $(($((5**2)) * 3))
75
```
这个语法只能计算整数，否则会报错。
```sh
# 报错
$ echo $((1.5 + 1))
bash: 语法错误
```
`$((...))`的圆括号之中，不需要在变量名之前加上`$`，不过加上也不报错。
```sh
$ number=2
$ echo $(($number + 1))
3
```
上面例子中，变量`number`前面有没有美元符号，结果都是一样的。
如果在`$((...))`里面使用字符串，Bash 会认为那是一个变量名。如果不存在同名变量，Bash 就会将其作为空值，因此不会报错。
```sh
$ echo $(( "hello" + 2))
2
$ echo $(( "hello" * 2))
0
```
最后，`$[...]`是以前的语法，也可以做整数运算，不建议使用。
```sh
$ echo $[2+2]
4
```
## 数值的进制
Bash 的数值默认都是十进制，但是在算术表达式中，也可以使用其他进制。
- `number`：没有任何特殊表示法的数字是十进制数（以10为底）。
- `0number`：八进制数。
- `0xnumber`：十六进制数。
- `base#number`：`base`进制的数。
下面是一些例子。
```sh
$ echo $((0xff))
255
$ echo $((2#11111111))
255
```
上面例子中，`0xff`是十六进制数，`2#11111111`是二进制数。
## 位运算
`$((...))`支持以下的二进制位运算符。
- `<<`：位左移运算，把一个数字的所有位向左移动指定的位。
- `>>`：位右移运算，把一个数字的所有位向右移动指定的位。
- `&`：位的“与”运算，对两个数字的所有位执行一个`AND`操作。
- `|`：位的“或”运算，对两个数字的所有位执行一个`OR`操作。
- `~`：位的“否”运算，对一个数字的所有位取反。
- `^`：位的异或运算（exclusive or），对两个数字的所有位执行一个异或操作。
下面是右移运算符`>>`的例子。
```sh
$ echo $((16>>2))
4
```
下面是左移运算符`<<`的例子。
```sh
$ echo $((16<<2))
64
```
下面是`17`（二进制`10001`）和`3`（二进制`11`）的各种二进制运算的结果。
```
$ echo $((17&3))
1
$ echo $((17|3))
19
$ echo $((17^3))
18
```
## 逻辑运算
`$((...))`支持以下的逻辑运算符。
- `<`：小于
- `>`：大于
- `<=`：小于或相等
- `>=`：大于或相等
- `==`：相等
- `!=`：不相等
- `&&`：逻辑与
- `||`：逻辑或
- `!`：逻辑否
- `expr1?expr2:expr3`：三元条件运算符。若表达式`expr1`的计算结果为非零值（算术真），则执行表达式`expr2`，否则执行表达式`expr3`。
如果逻辑表达式为真，返回`1`，否则返回`0`。
```sh
$ echo $((3 > 2))
1
$ echo $(( (3 > 2) || (4 <= 1) ))
1
```
三元运算符执行一个单独的逻辑测试。它用起来类似于`if/then/else`语句。
```sh
$ a=0
$ echo $((a<1 ? 1 : 0))
1
$ echo $((a>1 ? 1 : 0))
0
```
上面例子中，第一个表达式为真时，返回第二个表达式的值，否则返回第三个表达式的值。
## 赋值运算
算术表达式`$((...))`可以执行赋值运算。
```sh
$ echo $((a=1))
1
$ echo $a
1
```
上面例子中，`a=1`对变量`a`进行赋值。这个式子本身也是一个表达式，返回值就是等号右边的值。
`$((...))`支持的赋值运算符，有以下这些。
- `parameter = value`：简单赋值。
- `parameter += value`：等价于`parameter = parameter + value`。
- `parameter -= value`：等价于`parameter = parameter – value`。
- `parameter *= value`：等价于`parameter = parameter * value`。
- `parameter /= value`：等价于`parameter = parameter / value`。
- `parameter %= value`：等价于`parameter = parameter % value`。
- `parameter <<= value`：等价于`parameter = parameter << value`。
- `parameter >>= value`：等价于`parameter = parameter >> value`。
- `parameter &= value`：等价于`parameter = parameter & value`。
- `parameter |= value`：等价于`parameter = parameter | value`。
- `parameter ^= value`：等价于`parameter = parameter ^ value`。
下面是一个例子。
```sh
$ foo=5
$ echo $((foo*=2))
10
```
如果在表达式内部赋值，可以放在圆括号中，否则会报错。
```sh
$ echo $(( a<1 ? (a+=1) : (a-=1) ))
```
## 求值运算
逗号`,`在`$((...))`内部是求值运算符，执行前后两个表达式，并返回后一个表达式的值。
```sh
$ echo $((foo = 1 + 2, 3 * 4))
12
$ echo $foo
3
```
上面例子中，逗号前后两个表达式都会执行，然后返回后一个表达式的值`12`。
## expr 命令
`expr`命令支持算术运算，可以不使用`((...))`语法。
```sh
$ expr 3 + 2
5
```
`expr`命令支持变量替换。
```sh
$ foo=3
$ expr $foo + 2
5
```
`expr`命令也不支持非整数参数。
```sh
$ expr 3.5 + 2
expr: 非整数参数
```
上面例子中，如果有非整数的运算，`expr`命令就报错了。
## let 命令
`let`命令用于将算术运算的结果，赋予一个变量。
```sh
$ let x=2+3
$ echo $x
5
```
上面例子中，变量`x`等于`2+3`的运算结果。
注意，`x=2+3`这个式子里面不能有空格，否则会报错。`let`命令的详细用法参见《变量》一章。