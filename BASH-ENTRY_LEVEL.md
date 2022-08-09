# Basic command of linux
## 1. file processing 文件处理
### 1.1 check directory 查看目录
``` bash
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
``` bash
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
``` bash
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
``` bash
# create floder
mkdir name
# delete floder
rmdir name # only can delete empty floder
```

### 1.5 check file
``` bash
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