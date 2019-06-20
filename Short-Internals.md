# Short Internal

## Kernel is different

 We have a log facilty using kprintf
 We have allocator, as kalloc, kfree
 But most allocation are done using kmap/kunmap
 We havec multi-bytes string support

 Note : `time_t, size_t, off_t, CSTR`

## Memory

 We needd an initial heap area, for dynamic alloc
 > Issue REQ pages ASAP
 > Possib deadlock beetween kalloc/kmap

 We have two address spacce depending on architecture layout

 Explain how resolution is handled

 - Private anonuymous(HEAP, STACK | PRIVATE DATA)
 - Shared annonymou (SHARABLE)
 - Shared FILES
 - Private physique (KERNEL IO)
 - Executable image (private, share r CoW)
 - Table (struct)

## CPU Iniializaion

 Wake up by architecture dependant code, then kernel_start continue to initialize all other modules and create kernel task.

 A word on multi-core

## Time managment
 
 Time unitm handle by main CPU
 Scheduler

## Task

## VFS

## Inodes

### Devices
### Volumes
### Ohers

## Network

## Desktop


