#Dev Tools

## What is the primary function of a shell in a computer's operating system?
- The function of a shell in a computer operating system (OS) is to allow humans to interact with the computer at any moment. 
- There are many shells that can allow interactions to a computer's kernel, Bash is one of the most popular and commonly known shell. 
## How does Bash locate and execute commands on a Linux or Unix system?
- Bash is an application that primarily focuses on running other applications. In order to run a command on a Linux or Unix system, Bash looks at the /usr/bin and /sbin directories, if the command exists then Bash will execute it.   
## How can you determine if your system is running a Bash shell?
- Most modern Linux and Unix distributions provide Bash shell by default. In order to see the type of shell your OS is using, since different distributions could have differently configuration, use the echo $0 command on the command line.
## What makes Bash scripting powerful and why is it considered scriptable?
- The ability to list commands in a plain-text file and have Bash run it is what makes Bash scripting powerful.
- Bash is considered scriptable because commands can be scripted into an executable text file (or even on the command line on the fly), and Bash will run it for you thereby avoiding spending time manually running hundreds of commands. 
- Administrators can save money by writing scripts that saves time in the workflow and allowing them to focus on other tasks. 
## Bash scripting allows for customization, automation, and efficiency. Discuss methods or practices from your previous work experience or cultural background that aim to achieve similar goals in daily tasks.
- One method I could use Bash scripting for is daily incremental backup reminders. I can set up an executable bash script text file to remind me that certain backups needs to be performed, and I can even go a step further by implementing a script that conducts a backup if my reply to my text is no. 