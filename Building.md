# Building AEOS
1. Download sources from the [offical repository](https://github.com/EnderDragon114514/AEOS)

2. Copy all files to a VM,Real computer,DOSBox,NTVDM or other DOS environment and containers

3. Edit the source codes in `src\` if you want to modify the operating system(Skip this step if you want to use origional system)

4. Run `.\makesys.bat`

5. Create a DOS bootdisk

6. Copy all files from `base\` , `driver\` and `output\`to the bootdisk's root directory

7. Install a DOS boot sector to the bootdisk,suggested MS-DOS 6.22(and higher versions) and FreeDOS

# Modifying code
## File structure
Source code
```
src/
|-51kern.cpp(Kernel and RbVM Executor source file)
|-bgidm.cpp(BGIDM Source file)
|-ABKI.cpp(AEOS Boot and Kernel Initilazer Service source file)
|-memdef.h(Memory definition file for Kernel)
|-memdef.cpp(Memory definition file chainer for Kernel)
|-memdef1.h(External memory definitions)
|-memdef2.h(External memory definitions)
|-memdef3.h(External memory definitions)
```
Bootdisk
```
BOOTDISK
|-COMMAND.COM(MS-DOS 8.0 Kernel)
|-MSDOS.SYS(MS-DOS 8.0 Driver)
|-IO.SYS(DOS I/O Driver)
|-KEYB.COM(Keyboard driver)
|-ctmouse.exe(CuteMouse driver installer)
|-cm16.sys(CuteMouse driver)
|-vga.exe(Console rendering mode switcher)
|-config.sys(DOS Driver configuration)
|-autoexec.bat(AutoExec script for MS-DOS)
|-51kern.exe(AEOS 5.11 Kernel and RbVM Executor)
|-ABKI.EXE(AEOS Boot and Kernel Initilazer Service)
|-bgidm.exe(BorlandGraphicsInterface Display Manager,Graphics interface for AEOS)
|-BGI/(BGI Video Driver)
|-ROOTFS/(RTFS for AEOS)
|-SYSCFG/(Configuration files)
```
Note:Settings can be modified by shell command `syscfg`, so no need to modify settings by modifying code