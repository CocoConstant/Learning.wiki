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

## 1.3 nested `if` construct
Treating that we need testing several conditions can use nested `if-then` construct. For instance, we can use it when we inspect whether some user name and its master directory are existing in `etc/passwd` file.
**$ cat ./4test.sh**

```bash
#!/usr/bin/bash

test_user=NoSuchUser

# testing whether it exists
if grep $test_user /etc/passwd
then
        echo "the user $test_user account exists on this system"
else
        echo "the user $test_user does not exist on this system"
        # test its master directory
        if ls -d /home/$test_user
        then
                echo "however $test_user has a directory"
        fi
fi
echo "we are outside the nested if statement"
```

**$ ./4test.sh**

```bash
the user NoSuchUser does not exist on this system
ls: cannot access '/home/NoSuchUser': No such file or directory
we are outside the nested if statement
```

There is a question about using nested `if-then` statement that the corns are uneasy to read and logical flow is vague.
## 1.4 `if-then-elif-then` statement

```bash
if command1
then
    commands
elif command2
then
    more commands
fi
```

`elif` statement provides another testing command as analogous as oringal `if` statement. For instance:

**$ cat 5test.sh**
```bash
#!/usr/bin/bash

test_user=bio_kang

if grep $test_user /etc/passwd
then
        echo "the user $test_user account exists on this system"
elif ls -d /home/$test_user
then
        echo "the user $test_user has a directory"
fi
echo "we are outside the nested if statement"
```

**$ ./5test.sh**

```bash
bio_kang:x:1000:1000:,,,:/home/bio_kang:/bin/bash
the user bio_kang account exists on this system
we are outside the nested if statement
```