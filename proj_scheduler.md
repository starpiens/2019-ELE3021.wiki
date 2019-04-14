# Overview

CPU scheduler for xv6.  
Two types of scheduling algorithms are supported: Stride(default), MLFQ.

# APIs

## cpu_share
```c
int cpu_share(unsigned double portion);
```
A system call that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
Processes that doesn't call any other system calls run with equal CPU portion. 

### Parameters 
- **portion**  
The portion(0-20%) of CPU that the calling process want to request. 

### Return value
The function returns 0 on success. 
Otherwise, returns -1.


## run_MLFQ
```c
void run_MLFQ();
```
A system call that requests the calling process to run with MLFQ scheduling algorithm.
MLFQ algorithm run with fixed portion of CPU (20%). 



# Implementation details

## Stride 