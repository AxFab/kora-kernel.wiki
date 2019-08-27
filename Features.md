# Features

- **Kernel name**: Kora
- **Operating system**: KoraOS
- **Creator**: Fabien B.
- **License**: AGPL
- **Kernel language**: C
- **OS Family**: Unix-like
- **Kernel type**: Monolithic
- **Year of first release**: objective 2020
- **Last release**: none
- **Executable format**: ELF
- **Architecture**: i386
- **SMP support**: WIP
- **NUMA awareness**: No
- **Multitasking**: Yes
- **Real-time support**: No
- **RTC in UTC**: Yes

## Security 

- **File access control**: No (goal unix permissions, custom ACL)
- **Disable memory execution**: No (Invalid on i386)
- **Kernel ASLR**: Yes (19bits random)
- **Mandatory access control**: No
- **Capability-based security**: WIP
- **In kernel key management**: No
- **Audit API**: None
- **Sandbox**: None
- **Integrated firewall**: No
- **SYN flood protection**: N/A
- **UDP flood protection**: No
- **Ping flood protection**: No
- **Smurf flood protection**: No
- **Network behavior analysis**: No

## Drivers 

#### File systems (rw)

FAT, ext2.

#### File systems (ro)

Iso 9660

#### Network protocol 

Ethernet, IP4, UDP
