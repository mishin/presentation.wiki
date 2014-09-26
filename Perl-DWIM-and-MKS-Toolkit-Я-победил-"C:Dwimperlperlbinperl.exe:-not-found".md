c:\Users\rb102870\Documents\job\soft\perl\IO-All-0.79>
)dmake
C:Dwimperlperlbinperl.exe: not found

нужно из PATH удалить C:\Program Files (x86)\MKS Toolkit\mksnt;

https://cygwin.com/ml/cygwin/2002-07/msg00736.html
I was able to establish peace by removing the MKS-related
environment variables from the system configuration (Start ->
Settings -> Control Panel -> System -> Advanced -> Environment
Variables) and moving them into profile.ksh.  Specifically:

и удалить переменные среды
        MKS_TK_PATH_BACK
	NUTCROOT=C:\PROGRA~2\MKSTOO~1
	ROOTDIR=C:/PROGRA~2/MKSTOO~1
	SHELL=C:/PROGRA~2/MKSTOO~1/mksnt/sh.exe
	TERM (value had been "nutc")
	TERMCAP (value had been "E:\MKS\etc\termcap")C:\PROGRA~2\MKSTOO~1\etc\termcap
	TERMINFO (value had been "E:\MKS\usr\lib\terminfo")C:\PROGRA~2\MKSTOO~1\usr\lib\terminfo

тогда
ставим свой путь
set PATH=C:\Dwimperl\perl\bin;C:/Dwimperl/perl/site/bin;C:/Dwimperl/c/bin;C:\windows\system32;C:\windows;C:\windows\System32\Wbem;C:\windows\System32\WindowsPowerShell\v1.0\;

не убивая путь к cmd!!