# Structured Command
## 1. if-then and case
There are some commands allow script to skip part commands and change execution workflow on the basis of condition, which is commanly known as structured command. 
### 1.1 if-then
`if-then` is the best fundamental command and its format is below:
```bash
if command
then
    commands
fi
```
If the exiting statement of command at the back of `if` is `0`, the commands at the back of `then` will be executed.  
**$ cat 1test.sh**

```bash
# 1test.sh
#!/usr/bin/bash
if pwd
then
    echo "we locate on $HOME"
fi
```

**$ ./1test.sh**

```
/home/bio_kang/Learning/bash
we locate on /home/bio_kang
``` 

The existing statement is `0` in above script, so it also execute the commands at the back of `then`. Well, let's see another sample.  
**$ cat 2test.sh**

```bash
#!/usr/bin/bash
if NotThisCommand
then
    echo "it worked"
fi
```

**$ ./2test.sh**

```
./2test.sh: line 3: NotThisCommand: command not found
```

## 1.2 if-then-else
Regardless of the command is successfully executed or isn't executed, you only one selection in the `if-then`. Here, we introduce `if-then-else` that provides another group command. The commands at the back of `then` will be executed when the existing statement is `0`. Nevertheless, `bash shell` will execute commands at the back of `else` when the existing statement is not `0`.

```bash
if command
then
    commands
else
    commands
fi
```

**$ cat 3test.sh**

```bash
#!/usr/bin/bash
if NotThisCommand
then
        echo it worked
else
        echo it not work
fi
```

**$ ./3test.sh**

```bash
./3test.sh: line 2: NotThisCommand: command not found
it not work
```


