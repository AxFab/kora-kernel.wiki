Drafts

------


# Port the kernel on a new architecture

 - Boot
 - Write syslog
 - Map available pages
 - Cpu save / restore
 - Make IRQ  works
 - Kernel check
 - Drivers

# Applications

 - Calculator
 - Terminal (krish)
 - Notepad
 - Paint
 - Photos
 - Medias
 - Wordpad
 - Spreadsheet
 - Preze
 - File browser
 - Web broswser


# Master task

 - load drivers
 - Look for /
 - Select CHROOT
 - Search /etc/.kora-settings
 - Create user/session enries
 - Identify desktop devices group [fb0, kdb, mse]
 - Start logon program
 - Star deamons
 - Handle plugNplay requests

# Straces
```
[thrd    1] open("bin/logon", 078) = 4
[thrd    1] fork(0777, 4) = 2
[thrd    1] mmap(NULL, 8192, -1, 07866) = 0x480000
[thrd    1] read(0, <unfinished ...>
[thrd  643] nanosleep({0'08"000.000}, <unfinished ...>
[thrd  643] <... nanosleep resumed>, {0'08"000.000}) = 0
[thrd    3] write(2, "Error\n", 6) = 6
```


# Tasks

# Learn KoraOS

 - Krishshell
 - File navigaion
 - User managmen
 - Networl Managment
 - System initialization
 - Basic system administration
   - File navigation
   - Install new programs
   - Use of krish shell
   - Manage users account
   - Disk and devices
   - Backu and updates
   - Network
 - Hack the system
    - Compil kernel
    - Devices and drivers
    - Customize dstributions
    - Improve performances
    - Fixing issues
 - Network admnistration
    - Secure a connection
    - Network security
    - Firewall setup
    - Security policy
    - Measure security
 - Cloud applicative system
   - Configure services
   - Manage accounts
   - Peer-to-peer
   - Distributed computing

# Technotes

 _(CC BY-NC 4.0)_

 - Cloud account
 - Extendable syscalls
 - Fork or not to fork
 - Video stream, as kernel resx

# Scripts static analyzer

 > Tool to analyze headers deps (part of compilor, not found, or private


