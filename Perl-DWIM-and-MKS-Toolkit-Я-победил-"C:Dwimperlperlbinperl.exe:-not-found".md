`c:\Users\rb102870\Documents\job\soft\perl\IO-All-0.79>`
`)dmake`
`C:Dwimperlperlbinperl.exe: not found`

`нужно из PATH удалить C:\Program Files (x86)\MKS Toolkit\mksnt;`

`https://cygwin.com/ml/cygwin/2002-07/msg00736.html`
`I was able to establish peace by removing the MKS-related`
`environment variables from the system configuration (Start ->`
`Settings -> Control Panel -> System -> Advanced -> Environment`
`Variables) and moving them into profile.ksh.  Specifically:`

`и удалить переменные среды`
        `MKS_TK_PATH_BACK`
	`NUTCROOT=C:\PROGRA~2\MKSTOO~1`
	`ROOTDIR=C:/PROGRA~2/MKSTOO~1`
	`SHELL=C:/PROGRA~2/MKSTOO~1/mksnt/sh.exe`
	`TERM (value had been "nutc")`
	`TERMCAP (value had been "E:\MKS\etc\termcap")C:\PROGRA~2\MKSTOO~1\etc\termcap`
	`TERMINFO (value had been "E:\MKS\usr\lib\terminfo")C:\PROGRA~2\MKSTOO~1\usr\lib\terminfo`

`тогда`
`ставим свой путь`
`set PATH=C:\Dwimperl\perl\bin;C:/Dwimperl/perl/site/bin;C:/Dwimperl/c/bin;C:\windows\system32;C:\windows;C:\windows\System32\Wbem;C:\windows\System32\WindowsPowerShell\v1.0\;`

### `не убивая путь к cmd!!`

> `set MKS_TK_PATH_BACK=`  
> `set NUTCROOT=`  
> `set ROOTDIR=`  
> `set SHELL=`  
> `set TERM=`  
> `set TERMCAP=`  
> `set TERMINFO=`  

`C:\Program Files (x86)\MKS Toolkit\mksnt;C:\PROGRA~2\MKSTOO~1\bin64;C:\PROGRA~2\MKSTOO~1\bin;C:\PROGRA~2\MKSTOO~1\bin\X11;C:\PROGRA~2\MKSTOO~1\mksnt;`

`echo %PATH%`
`set PATH=C:\IBM\InformationServer\ASBNode\apps\jre\bin\classic;C:\IBM\InformationServer\ASBNode\lib\cpp;C:\IBM\InformationServer\ASBNode\apps\proxy\cpp\vc60\MT_dll\bin;C:\Program Files (x86)\ActiveState Komodo IDE 8\;C:\Perl64\site\bin;C:\Perl64\bin;C:\windows\system32;C:\windows;C:\windows\System32\Wbem;C:\windows\System32\WindowsPowerShell\v1.0\;C:\Program Files (x86)\IBM\Client Access\Emulator;C:\Program Files (x86)\IBM\Client Access\Shared;C:\Program Files (x86)\IBM\Client Access\;C:\PROGRA~1\IBM\SQLLIB~1\BIN;C:\PROGRA~1\IBM\SQLLIB~1\FUNCTION;C:\PROGRA~1\IBM\SQLLIB~1\SAMPLES\REPL;"c:\Program Files\IBM\SQLLIB\include" ;C:\Program Files\nodejs;C:\Program Files (x86)\Microsoft SQL Server\100\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL Server\100\DTS\Binn\;C:\Program Files (x86)\WinRAR;c:\Program Files (x86)\GnuWin32\bin;.;C:\Users\rb102870\AppData\Roaming\npm`
