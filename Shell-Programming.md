Source :: http://linuxcommand.org/lc3_writing_shell_scripts.php

a shell script is a file containing a series of commands. The shell reads this file and carries out the
 commands as though they have been entered directly on the command line.

The shell is somewhat unique, in that it is both a powerful command line interface to the system 
and a scripting language interpreter. 

To successfully write a shell script, you have to do three things:

    1) Write a script
    2) Give the shell permission to execute it
    3) Put it somewhere the shell can find it




Command-line entries will be preceded by the Dollar sign ($). If your prompt is different, enter the command: 
PS1="$ " ; export PS1

You can directly create a file in terminal and push the entries to the file with the following commands

$ echo '#!/bin/sh' > my-script.sh  #The first line of the file is entered as '#!/bin/sh'
$ echo 'echo Hello World' >> my-script.sh #The first line of the file is entered as 'echo Hello World'
$ chmod 755 my-script.sh  
Hello World




The first line of the script is important. This is a special clue, called a shebang, given to the shell 
indicating what program is used to interpret the script. In this case, it is /bin/bash. Other scripting 
languages such as Perl, awk, tcl, Tk, and python also use this mechanism.
Everything that appears after a "#" symbol is ignored by bash.  'echo' command simply prints its arguments on the display.

Note that to make a file executable, you must set the eXecutable bit, and for a shell script, 
the Readable bit must also be set:

$ chmod a+rx my-script.sh
$ ./my-script.sh

The next thing we have to do is give the shell permission to execute your script. This is done with the chmod 
command as follows:

$chmod 755 my-script.sh  

The "755" will give you read, write, and execute permission. Everybody else will get only read and execute permission. 
If you want your script to be private (i.e., only you can read and execute), use "700" instead.
See https://askubuntu.com/questions/932713/what-is-the-difference-between-chmod-x-and-chmod-755 ./my-script.sh
to learn about permissions

the shell maintains a list of directories where executable files (programs) are kept, and only searches the directories 
in that list. If it does not find the program after searching each directory in the list, it will issue the famous
command not found error message.

This list of directories is called your path. You can view the list of directories with the following command:
$echo $PATH

You can add directories to your path  as
$ export PATH=$PATH:directory

you can also edit  .bash_profile or .profile file (depending on your distribution) to include the above command. 

See Content of any file use
cat file_name

Most Linux distributions encourage a practice in which each user has a specific directory for the programs he/she 
personally uses. This directory is called bin and is a subdirectory of your home directory. If you do not already 
have one, create it with the following command:
$ mkdir bin

Move your script into your new bin directory and you're all set. Now you just have to type:
my-script.sh  


During your session, the system is holding a number of facts about the world in its memory. This information 
is called the environment. The environment contains such things as your path, your user name, the name of 
the file where your mail is delivered, and much more. You can see a complete list of what is in your environment 
with the set command.

How Is The Environment Established?

When you log on to the system, the bash program starts, and reads a series of configuration scripts called 
startup files. These define the default environment shared by all users. This is followed by more startup 
files in your home directory that define your personal environment. The exact sequence depends on the type 
of shell session being started. There are two kinds: a login shell session and a non-login shell session. 
A login shell session is one in which we are prompted for our user name and password; when we start a virtual
 console session, for example. A non-login shell session typically occurs when we launch a terminal session 
 in the GUI.

Login shells read one or more startup files as shown below:


File                      Contents \n
	
/etc/profile		  A global configuration script that applies to all users. 

~/.bash_profile 	A user's personal startup file. Can be used to extend or override settings in the global 
                  configuration script. 

~/.bash_login 	  If ~/.bash_profile is not found, bash attempts to read this script. 

~/.profile 	      If neither ~/.bash_profile nor ~/.bash_login is found, bash attempts to read this file. 
                  This is the default in Debian-based distributions, such as Ubuntu. 


                  Non-login shell sessions read the following startup files:


                  	

File                 Contents 

/etc/bash.bashrc	A global configuration script that applies to all users. 

~/.bashrc 	      A user's personal startup file. Can be used to extend or override settings 

                  in the global configuration script. 



$export PATH

The export command tells the shell to make the contents of PATH available to child processes of this shell.

Aliases

An alias is an easy way to create a new command which acts as an abbreviation for a longer one. It has the following syntax:
alias name=value 

where name is the name of the new command and value is the text to be executed whenever name is entered on the command line.

`alias l='ls -l'`
`alias today='date +"%A, %B %-d, %Y"'`
we can either define the alias function in bashrc or in terminal. 

the alias command is just another shell builtin. You can create your aliases directly at the command prompt; 
however they will only remain in effect during your current shell session. 

Shell functions
Shell functions can be thought of as "scripts within scripts" or little sub-scripts. Let's try one. Open 
.bashrc with your text editor again and replace the alias for "today" with the following:

`if [ -f ~/.bashrc ]; then
	. ~/.bashrc
fi`

This is called an if compound command which means if the file `~/.bashrc` exists, then read the `~/.bashrc` file.


`$vim /.bashrc`

`today() {
   echo -n "Today's date is: "
   date +"%A, %B %-d, %Y"
`}


Writing html script in shell
`#!/bin/bash

# sysinfo_page - A script to produce an HTML file

echo "<html>
 <head>
   <title>
   The title of your page
   </title>
 </head>
 
 <body>
   Your page content goes here.
 </body>
 </html>"`

`$ sysinfo_page > sysinfo_page.html`

Two types of commands are often contained in the environment. They are aliases and shell functions.