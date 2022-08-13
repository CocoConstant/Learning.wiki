# Script
We had introduced basic command of `bash shell` in the privious chapters. Now, we will talk about how to wirte script of `bash shell`.  
## 1. create script file
Firstly, we should create a file to store the commands. Secondly, we should logically bind them in order to meet our demand. Thirdly, we should test the script.  
    
Using `touch` command or other command that you can remember to create a file with name suffix `.sh`.
```bash
touch test.sh
```
  
`#` is seen as the begining with annotation line in the normal shell script, nevertheless, the first line in shell script is an exception. The subsequent `!` will tell shell using which `shell` to script. The first line must write `#!/usr/bin/bash`. Using complier like `vim` and `nano` open file and add the `#!/usr/bin/bash` into file.
```bash
#!/usr/bin/bash
```
  
## 2. output information
Using `echo` command display character string.
```bash
echo I love you qianqian
I love you qianqian
```
In default condition, Using character string without quotation mark can display we wanted. Whereas, it is troublesome that when you use quotation mark among the character string.
```bash
echo Let's go cinema qianqian
>
```
The `bash shell` think that your input don't finish and it will wait you complete your input.
```bash
echo "let's go cinema qianqian"
les't go cinema qianqian
```
Until here, we have created a simple script
```bash
# integrated core
#!/usr/bin/bash
echo I love you qianqian 
echo "let's go cinema qianqian"
```

## 3. add permission of run
There is last stap for you to run your script after create it is to grant permission.
```bash
chmod u+x text.sh
./text.sh
```
The result of the file is following
```bash
I love you qianqian
let's go cinema qianqian
``` 
## 4. user-defined variable
The name of the user-defined variable is composed of any letters, numbers and underlines, but its length is at most 20. Remarkably, there is no blank among the variable, equal sign and value when we used equal sign to assign values. It is similar with system variable that the user-defined variable can be cited by using `$`.
```
#!/usr/bin/bash
# this is test2
var1=25
var2=250
var3=testing
var4="beautiful movie" 
echo $var1
echo $var2
echo $var3
```
It will output this as shown below when will run the script using `./test2` or `bash test2`
```bash
25
250
testing
```

## 5. input or output redirection
### 5.1 output redirection
The output will be sent into file by the command of basic redirection. The operation is realized by `>` in `bash shell`.
```
date > date.log
cat date.log
Sat Aug 13 21:33:07 CST 2022
```
It is noted that the `>` will coverage the primary content. If we want to add content to a file with primary content, we can use `>>` to realize the function.
```
cat date.log
Sat Aug 13 21:33:07 CST 2022
date > date.log
cat date.log
Sat Aug 13 21:36:21 CST 2022
date >> date.log
Sat Aug 13 21:36:21 CST 2022
Sat Aug 13 21:36:52 CST 2022
```
### 5.2 input redirection
With the output redirection contrary, the input redirection sign is `<`.
```bash
wc < date.log
2 15 58
```
Using `wc` command we can get the information of lines, words and characters. There is an another approach of input redirection named `inline inpt redirection`. This method that its sign is `<<` don't need using file to proceed redirection just needing to indicate the data using in input redirection, which must assign a text mark as the start-end sign that can be any character strings. 
```
wc << EOF
test string 1
test string 2
test string 3
EOF
3 9 42
```
## 6. pipeline
Sometimes, you want to take an output of a command as an input of another command, and you will want to use redirection to solve this problem. It is good but can be better. Here introduce a better approach Piping `|`.
```bash
date.log |sort
Sat Aug 13 21:43:20 CST 2022
Sat Aug 13 21:43:24 CST 2022
```
## 7. execute math operation
### 7.1 expr
`bash` provides a specialized command named `execute` to execute math operation. However, it is extremely clumsy.
```
expr 1 + 5
6
expr 2 * 5
expr: syntax error
```
Many signs of operation of `expr` command have other meaning in `shell`. The `expr` will produce some strange outcomes when these signs occur in the `expr` command. In order to resolve this problem, we need using escape character (EC) `\` to escape .
 ```
expr 2 \* 5
10
```
### 7.2 square brackets []
`bash shell` provides another and easier method to execute math operation using `$` and `[]`.
```bash
var1=10
var2=$[$var1 * 2]
echo $var2
20
```
Nevertheless, `bash shell` only supports integaer operation.
```
var3=5
var4=2
var5=$[$var3 / $var4]
echo $var5
2
```
### 7.3 resolve float
Aiming to resolve above problem we can use the `bash` computer bc. The below condition is command line.
```
bc
bc 1.07.1
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006, 2008, 2012-2017 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'.

12 * 5.4
64.8

quit
```
The float operation is controled by variable `scale` so that you must set the variable value before calculating or else can't get anticipant outcome.
```
bc -q
3.44 / 5
0
```
```
bc -q
scale=4
3.44 / 5
.6880
```
The below sample run in script and the `bc` basic format run in script is `variable=$(echo "options; expression" | bc)
```
#!/usr/bin/bash
var1=$(echo "scale=4; 3.44 / 5" | bc)
echo the answers is $var1
``` 