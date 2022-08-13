# Intermediate command
## 1.1 `alias`
`alias` is a practical shell command that allows making an alias for common command in order to reduce input to the bare minimum.  
  
Using `alias -p` check currently usable alias.  
  
You also can use `alias` to construct yourself alias like:  
```bash
alias li='ls -ish'
```
  
You can use alias in `shell` or `shell script` anytime after defening alias. It is should be noted that alias only valid in `shell` that is defined.  

## 1.2 environmental variable
There are two environmental variables in `bash shell`, global variable and local variable. Global variable is visible for `shell` and `son shell`, however, local variable is only visible for `son shell`.  
### 1.2.1 global variable
We can use `env` or `printenv` command to check global variable  
```bash
$printenv
[...]
WSL_DISTRO_NAME=Ubuntu
[...]
```
If you want to check individual environmental variable, you can use `printenv` but don't use `env` command.  
We can use `echo` command to check the value of variable. You must add `$` in the front of variable when you cite one variable. Remarkably, the environmental variable of system must capital letter.  
```bash
echo $HOME
/home/bio_kang
```
### 1.2.2 local variable
`set` command is used to check all environmental variables that include local, global and user-defined variables in particular process.  
```bash
set
BASH=/bin/bash
[...]
```
### 1.2.3 user-defined variable
You can define own variable in `shell` process after opening `bash shell` or `shell` script.  
```bash
my_var=Hello
echo $my_var
Hello
```
If the characters contain blank, we should use `'` or `"` to limit start-stop.
```bash
my_var=Hello world
bash: world : command not found...
my_var="Hello world"
echo $my_var
Hello world
```
Remarkably, there is no blank in variable name, equal sign and value, which is significant. If you add blank in formula, `bash shell` will take blank as a command. The variable, produced in this way, is local variable, which you can't use after you exit `son shell`. In order to create a global variable for all `shell` process, we take an approach that create a local variable firstly and then expot it to global variable. Notedly, don't add `$` when you use `export` command to export variable name.
```bash
my_var="I am Global now"
export my_var
echo $my_var
I am Global now
bash # create a son shell
echo $my_var
I am Global now
```
Modifying the global variable of `son shell` doesn't influence the global variable of `father shell`.  
```bash
export $my_var="I am pig"
echo $my_var
I am pig
bash # create a son shell
echo $my_var
I am pig
my_var="Null"
echo $my_var
Null
exit # exit son shell
echo $my_var
I am pig
``` 
# 1.2.4 delete environmental variable
Using `unset` command can delete existing variable without using `$`.  
```bash
my_var=Hello
echo $my_var
Hello
unset my_var
echo $my_var

```
# 2. set PATH environmental variable
Using to seek command and the directory of program is defined by the PATH environmental variable. It is familiar for us that we want to use its functions after we install the software. 
```
echo $PATH # it is obscure that this form
/home/bio_kang/software/anaconda3/bin:/home/bio_kang/software/anaconda3/condabin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```
```bash
# using an exemple: anaconda3
echo /home/yourname/workpath/anaconda3 >> ~/.bashrc # remember using >> rather than >
```

# 3. introduce file of environmental variable
## 3.1 `/etc/profile`
The `/etc/profile` is a default and mainly starting file for `bash shell`. `bash` will carry out commands of the `/etc/profile` file as long as log in Linux system.  
If you modify the file, which will cause all users being affected.

## 3.2 the start files of $HOME directory
These start files are provided a private setting in the `HOME` directory with the goal that define private environmental variable for user.
```bash
# the file begining with `.` belongs to hidden file
$HOME/.bash_profile 
$HOME/.bashrc #  
$HOME/.bash_login
$HOME/.profile
```
The `$HOME/.bash_profile` that automatically start when Linux system start will execute `$HOME/.bashrc`, so if we want to add PATH into environmental variable, just add into `$HOME/.bashrc`.