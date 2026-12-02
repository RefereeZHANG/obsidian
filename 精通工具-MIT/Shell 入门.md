**Shell是用来做什么的?** Shell是一个古老而强大的文本界面。随着计算机技术的飞速发展，与计算机交互的方式有很多：图形化界面、语音输入、AR/VR、大模型等等，但是这些工具的局限性也很大：无法点击一个不存在的图标，无法调用不支持这些东西的计算机的工具。而Shell提供了这样一种方式，可以高效的调用计算机的所有方法工具。
**Shell如何操作？** 需要一个终端。我这里是在服务器上进行这些操作，所以我直接用了工具 Xshell，搭配XFTP，可以在这里[下载](https://www.xshell.com/zh/free-for-home-school/) 。当然如果直接就有Linux系统的电脑或者mac，就可以直接唤醒系统自带的终端。其他想尝试docker，VM，WSL的同学，也可以自行探索一下，网上教程很多。
## Shell中导航

在通过Xshell连接到服务器后，通常如下图所示，这就是Shell的主要交互界面：
![[Pasted image 20260915163443.png]]
前面的主要告诉你：当前以root的身份，在名为iZf8z56fe420vz9tmvbd9yZ的机器上操作。之后的字符串代表当前的工作目录，初始进入是`~`。`~`在这里代表的是`/root`文件夹，#代表的是root用户。但是如果我们以其他非root用户登录如zjh，那么`~`代表的是`/home/zjh`，后面的`#`也会变成`$`。我们可以在绿色的这里输入我们想要运行的命令（运行一个程序）。

- 切换工作目录需要用到工具`cd`：这个是Shell的内建命令，不是独立的程序（所以 `which cd` 会显示 `no cd found`）。给他传入一个路径，该路径就会变成你的工作目录。cd有自动补全功能可以输入前几个字符然后按下Tab键快速补全。这里可以输入绝对路径，也可以输入相对路径（`.`表示当前目录，`..`表示父目录）。**要时刻牢记自己在哪里！！！** ![[Pasted image 20260915164431.png]]
## Shell中的可用程序

shell去哪里找echo或者date这些命令的呢？是通过查询`$PATH`这个变量，这个变量会列出一组目录，Shell在目录中寻找名字匹配的程序。如下图所示：每个冒号分割开一个目录。![[Pasted image 20260915165323.png]]
使用`ls /bin` 可以列出所有可以使用的程序。
- `cat hello.txt`：打印 `hello.txt` 的全部内容
- `sort hello.txt`：将 `hello.txt` 的各行按字典序排序后输出
- `uniq hello.txt`：去除 `hello.txt` 中连续重复的行
- `head hello.txt` 和 `tail hello.txt`：分别打印 `hello.txt` 的前几行和后几行
- `find` 可以递归的查找满足特定条件的文件：
	- `find ~/Downloads -type f -name "*.zip" -mtime +30` 在下载目录下找到所有超过30天的ZIP文件
	- `find . -name "*.py" -exec grep -l "TODO" {} \;`这会在当前工作目录下查找所有包含 TODO （这个大写单词）的 `.py` 文件。注意，**`-exec` 接受一条命令**，命令以 `;` 结尾（因此需要像转义空格那样对它转义）。`find` 会把每个匹配文件的路径替换到 `{}` 的位置。
- awk是用来解析文件的。最常见的用途是处理CSV数据文件。

## Shell 语言Bash

这里引入一个新概念：管道（|）。它可以把一个程序的输出连接到另一个程序的输入。数命令行程序在未给出 `file` 参数时，会从「标准输入」（通常即键盘）读取数据。`|` 会把前面程序的「标准输出」（通常打印在终端上的内容）作为后面程序的标准输入。借助这个我们可以compose起来多个shell。大多数 Shell（如 bash）本身都实现了一套完整的编程语言。
- 重定向：`> file`把程序的标准输入写入到`file`中而不是显示在终端。`>> file` 追加到`file`而不是覆盖。`< file` 让程序从 `file` 读取输入而不是从键盘。
- `tee` 会把标准输入原样输出到标准输出（和 `cat` 一样），但**同时也会把内容写入文件**。
- 对于bash来说：有条件语句，循环等等，我们习惯于把这些写在`.sh`文件中，下面我们以一段sh代码来分析一下：
```bash
#!/bin/bash
set -euo pipefail

# Start CPU stress in background
stress --cpu 8 &
STRESS_PID=$!

# Setup log file
LOGFILE="test_runs_$(date +%s).log"
echo "Logging to $LOGFILE"

# Run tests until one fails
RUN=1
while cargo test my_test > "$LOGFILE" 2>&1; do
    echo "Run $RUN passed"
    ((RUN++))
done

# Cleanup and report
kill $STRESS_PID
echo "Test failed on run $RUN"
echo "Last 20 lines of output:"
tail -n 20 "$LOGFILE"
echo "Full log: $LOGFILE"
```
第一行是「解释器指示行（shebang）」，你在很多脚本文件开头都会看到。 当以 `#!/path` 开头的文件被执行时，Shell 会启动 `/path` 指向的程序，把文件内容作为输入传给它。 对 Shell 脚本来说，就是把脚本内容交给 bash；但你也可以写 Python 脚本，用 `/usr/bin/python` 作为 shebang。 
第二行让 bash 以更「严格」的模式运行，可以避免很多 Shell 脚本中常见的陷阱。`set` 接受很多参数，简单说：
- `-e` 表示任何命令失败时脚本立即退出
- `-u` 表示使用未定义变量时直接报错，而不是默默当作空字符串
- `-o pipefail` 表示在 `|` 管道序列中，只要有程序失败，整个脚本也会尽早退出
第三行是调用了`stress`工具，人为的制造8个CPU的压力 `&` 代表在后台执行
第四行的 `$!` 代表的是最近一个的后台进程的PID，所以这里是获取了刚刚stress的任务的PID
第五行的$(...)是代替的意思，这里是先执行`date + %s` 获取时间戳，然后放到字符串中
第六行是输出的日志内容，告诉用户日志在哪个文件中。
第七行初始化了一个变量`RUN`，这里代表的是实验轮次
之后的几行是实验的核心：`cargo`是RUST的命令，用来执行测试。执行my_test这个测试。
代码中会出现类似下面的方法：
```
#[test]
fn my_test() {
    assert_eq!(1 + 1, 2);
}
```
当这个测试返回值是成功=0的时候，才会继续在执行`while`，`> "$LOGFILE"`是把原本应该输出到控制台的重定向到日志文件中。后面的数字意思如下 0 → stdin 1 → stdout 2 → stderr，所以这里是把错误输出重定向到标准输出，然后到日志文件；
之后如果在某一轮（假设5）发生错误，会跳出循环，然后杀死刚刚的压力任务，输出日志，然后把日志的最后20行输出。


