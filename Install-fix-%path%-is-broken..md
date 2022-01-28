# These Issues happen from
- sys.bat [source code of sys.bat](https://github.com/fusedevgithub/Virtual-Computer/blob/main/batch-cmd/sys.bat)
- **What is sys.bat?** sys.bat is will fix your environment variables and add qemu location.
- what is **%path%**? the path is useful for opening any program from cmd eg. you can open npm without the cd location of node.js
- some user may be found issues.

# What does Installer do?
- The installer will backup your %path% on ```C:\Users\%USERNAME%\backup-path.txt``` [source from Form1.cs of Installer.](https://github.com/fusedevgithub/Virtual-Computer/blob/main/source%20code/virtual%20computer%20installer/virtual%20computer%20installer/Form1.cs#L92) Before will fix it.

# How to Fix.

1. go to C:\Users\%USERNAME% and open backup-path.txt
![Fixpath1](https://github.com/fusedevgithub/Virtual-Computer/raw/main/png/wiki/Fixpath1.PNG)

2. copy all by Ctrl + a and Ctrl + v

![Fixpath2](https://github.com/fusedevgithub/Virtual-Computer/raw/main/png/wiki/Fixpath2.PNG)

3. Right Click This PC > advanced system settings > Environment Variables > PATH > Edit
# For Windows 8.1 or older will be like this.
![Fixpath3](https://github.com/fusedevgithub/Virtual-Computer/raw/main/png/wiki/Fixpath3.PNG)
- Now follow with template:
C:/Program Files/qemu;[paste a text from backup-path.txt]
- will be like this:
C:/Program Files/qemu;C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\Program Files\dotnet\;C:\Program Files\nodejs\;C:\Users\Fusedev\.dotnet\tools;C:\Users\Fusedev\AppData\Local\Programs\Microsoft VS Code\bin;C:\Users\Fusedev\AppData\Roaming\npm
- Done Click OK, OK again and exit.
# For Windows 10 or newer will be like this:
![ahhhhhhhhhhhhhh](https://helpdeskgeek.com/wp-content/pictures/2017/09/add-new-envrionment-variable.png)
- Add C:/Program Files/qemu on first (unless that add already)
- in backup-path.txt replace ; with enter or new title.
- Click OK and exit.

# Done for check please type ```qemu-system-x86_64``` if that working mean working!
# if not please report in issues.