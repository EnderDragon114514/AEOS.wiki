# AGSH
AGSH is a shell designed for AEOS

Every time,when you finish logging in in AGeTTy,AGSH will start.Although AEOS will start BGIDM first,AGSH will still work background.

This shell is the default shell,with a variety of shell styles that can be changed using `syscfg agsh`

Shell commands and usages:
|Commands|Usage|Examples
|---|---|---|
|ls|Show files in current directory|ls|
|exit|Exit AGSH|exit|
|echo|Show some text|echo hello world!|
|exec|Start an RbVM Program by filename|exec cuitest.rba|
|clear|Clear console|clear|
|shutdown/poweroff|Shutdown this computer|shutdown/poweroff|
|reboot/restart|Rebot this computer|reboot/restart|
|pwd|Show current directory|pwd|
|ver|Show system version|ver|
|help|Show AGSH help page|help|
|ps|Show running processes|ps|
|kill|Terminate a process by its PID|kill 1|
|open|Set a background process to foreground by its PID|open 1|
|bgidm|Start BGIDM(The graphics interface for AEOS)|bgidm|
|passwd|Change password,similar to linux's one|passwd|
|whoami|Show current user|whoami|
|lsusr|Show all users|lsusr|
|arm|AEOS Repository Manager,a package manager for AEOS,requires network connection|arm update-repo|
|syscfg|Modify system configurations|syscfg bgidm|
|cdufetch|Show system information,similar to screenfetch|cdufetch|

Note:Network only supports SNet eX1000 on COM1~COM4.If you don't have any of these devices,you can try making a virtual card by yourself.I don't have time to implent this so I will not do it.
