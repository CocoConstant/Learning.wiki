# Basic command of linux
## 1. file processing 文件处理
### 1.1 check directory 查看目录
```shell
# switch directory
cd floder_name
# check current pathway  
pwd
# current directory
.
# parent of working directory
..
```
### 1.2 check file
```shell
ls -option

```
| option | function |
| :-----: | :-----: |
| \ | display files and floders of current floders |
| -F | discriminate file and directory |
| -a | display hidden file |
| -R | iteratively disply file of subfloder of current floder |
| -l | show more information of file |
| -i | check the inode of file 查看文件的inode编号 |

### 1.3 file processing
```shell
# create file
touch filename

# copy file
cp filename your_destination

# soft links
ln -s filename softlink_name # original file is not equal to softline_file

# hard links
ln filename link_name # them is same

# file rename and moving
mv oldname newname
mv file directory

# delete file or directory
-r 是迭代展示当前目录下的文件和子文件夹，子文件夹中的文件也会迭代展示
-f 强制删除
rm file # delete file
rm -rf # delete directory
```

### 1.4 regulate directory
```shell
# create floder
mkdir name
# delete floder
rmdir name # only can delete empty floder
```

### 1.5 check file
```shell
# check file type
file file_name
# check entire file
cat filename
cat -n filename # 给所有行加上行号
cat -b filename # 只给有文本的行加上行号

# 使用“Enter”逐行查看，使用“空格”向前翻页，使用“q”退出
more filename

# 支持与more相同的命令
less filename

# head and tail all support option "-n"
tail filename
head filename
```

## 2. more command of bash shell
### 2.1 ps
```shell
# display or surveillance the process
ps # there are many option of ps command so we just konw some commond command.
```
`ps -ef`  
UID : 启动该进程的用户  
PID : 进程ID  
PPID : 父进程的PID（另一个进程启动的该进程）  
C : CPU利用率  
STIME : 进程启动时的系统时间  
TTY : 进程从那个终端设备启动的  
TIME : 运行累计的CPU时间  
CMD : 启动的程序名称  
```
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 10:58 ?        00:00:00 /init
root         7     1  0 10:58 ?        00:00:00 /init
root         8     7  0 10:58 ?        00:00:00 /init
bio_kang     9     8  0 10:58 pts/0    00:00:00 -bash
bio_kang   364     9  0 15:45 pts/0    00:00:00 ps -ef
```
`ps -l`  
F : 内核分配给进程的系统标志  
S : 进程的状态 S 休眠 R 可运行/等待运行 T 停止 Z 僵化   
PRI : 进程的优先级，数字越大，优先级越低
NI : 谦让度，用于决定优先级  
ADDR : 进程的内存地址  
SZ : 进程呗换出是所需交换空间的大致大小  
WCHAN ： 进程休眠的内核函数地址
```
F S   UID   PID  PPID  C PRI  NI ADDR SZ WCHAN  TTY          TIME CMD
4 S  1000     9     8  0  80   0 -  2641 do_wai pts/0    00:00:00 bash
0 S  1000   374     9  0  80   0 -  1808 hrtime pts/0    00:00:00 sleep
0 R  1000   375     9  0  80   0 -  2631 -      pts/0    00:00:00 ps
```

### 2.2 top
top command can display real time processing information  
NI : 进程的谦让度  
VIRT : 进程占用虚拟内存总量  
RES : 进程占用物理内存总量  
SHR : 进程和其他进程共享的内存总量
%MEM : 进程使用的可用物理内存比例
```
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
    1 root      20   0    1744   1080   1016 S   0.0   0.0   0:00.01 init
    7 root      20   0    1752     68      0 S   0.0   0.0   0:00.00 init
    8 root      20   0    1752     76      0 S   0.0   0.0   0:00.04 init
    9 bio_kang  20   0   10564   5612   3384 S   0.0   0.1   0:00.15 bash
  376 bio_kang  20   0   10860   3700   3184 R   0.0   0.1   0:00.00 top
```

### 2.3 end process
```shell
kill PID # only can use PID
pkill process_name # can use process name to replace PID
```

### 2.4 search data
```shell
grep [option] patter [file]
```

| option | function |
| :-----: | :-----: |
| -v | 反向搜索 |
| -n | 添加行号 |
| -c | 匹配了多少行 |
| -e | 多个匹配模式 |