# How to execute a shell script?
Shell is a power scripting language supported in most modern operating languages like Linux, Mac OS. All programmers has his own way for betterment of his own ststem settings for future aspects. I have also my own system settings for **_`aliases and environment settings`_**. This page will show how to create a shell file and execute it. Let's get started ...

Table of contents
-----------------
- [Prerequisites](https://github.com/engrjislam/settings/wiki/Shell-Scripting#prerequisites)
- [Creating shell file](https://github.com/engrjislam/settings/wiki/Shell-Scripting#creating-shell-file)
- [Executing shell file](https://github.com/engrjislam/settings/wiki/Shell-Scripting#executing-shell-file)
- [References](https://github.com/engrjislam/settings/wiki/Shell-Scripting#references)

Prerequisites
-------------
- Unix System
- Sublime Text (Any text editor is OK also)

Creating shell file
-------------------
Any shell file has an extension with **_`sh`_**. Let's create a shell file named with **_`settings`_** --
```
sudo subl /etc/profile.d/settings.sh
```
Here -- 
- **_sudo_** = **_super user do (in short -- sudo)_**
- **_subl_** = **_sublime text editor_**
- **_path_** = **_/etc/profile.d/_** is the path for **_settings.sh_** at root root
- **_settings.sh_** = name of the shell script that we are going to create

Now put following to **_settings.sh_** --
```
# file: settings.sh
# contents:
# ---------

: '
1. variables
2. aliases
3. environment variables
'

# variables
username="$(whoami)"
script="$0"

echo "----------------------------------------------------------------"
echo "Loading $username's settings from $script ..."
echo "----------------------------------------------------------------"
```
Here --

- **_#_** = holds a single line command
- : ' ' = multiline comments -- there is need of a space between : and '. all in ' and ' are multiline comments
- username = a variable that holds the output of `whoami` command (print the owner of the compputer)
- script = associate path of the file
- echo = used to print something on the terminal window

Now save and close the window **_settings.sh_** file.

Executing shell file
--------------------
Now let's make **_settings.sh_** executable for current user by --
```
sudo chmod +755 /ect/profile.d/setting.sh
or 
sudo chmod +x /etc/profile.d/setting.sh
```
Execution can be done in manys --

1. **_for current session_** --
```
. /etc/profile.d/setting.sh
```
It shows the following out when run the above command on my terminal where ```<username>``` is the real username of my unix pc --
```
----------------------------------------------------------------
Loading <username>'s settings from /etc/profile.d/settings.sh ...
----------------------------------------------------------------
```
The execution will be terminated as soon as the current terminal exit by the user. So, user will not get anything from **_/etc/profile.d/setting.sh_** after that.

2. **_for all session_**
- to execute for all other terminal we have to open **_~/.bashrc_** --
```
sudo subl ~/.bashrc
```
- Now append following lines of code to **_~/.bashrc_** --
```
# execute user's settings
source . /etc/profile.d/settings.sh
```
Now logout and login to you Unix (in my case Linux). A new terminal shows following output at top of the window like where ```<username>``` is the real username of your unix pc --
```
----------------------------------------------------------------
Loading <username>'s settings from /etc/profile.d/settings.sh ...
----------------------------------------------------------------
``` 
References
----------
- [Multiline comments in bash](https://stackoverflow.com/questions/43158140/way-to-create-multiline-comments-in-bash)
- [Set a variable with a username in shell](https://stackoverflow.com/questions/20221707/how-to-save-the-current-user-to-a-variable)
- [Get the name of a script with absolute path](https://stackoverflow.com/questions/192319/how-do-i-know-the-script-file-name-in-a-bash-script)
- [Ronniegnr's blog](http://www.ronniegnr.com/blog/post/4)
- [STEFAAN LIPPENS - blog](https://www.stefaanlippens.net/my_bashrc_aliases_profile_and_other_stuff/)

That's all --