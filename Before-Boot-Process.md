# Useful Resources

[intel IA 32 document(Japanese)](https://www.intel.co.jp/content/dam/www/public/ijkk/jp/ja/documents/developer/IA32_Arh_Dev_Man_Vol3_i.pdf)

[INTEL 80386
PROGRAMMER'S REFERENCE MANUAL
             1986(PDF)](https://css.csail.mit.edu/6.858/2014/readings/i386.pdf)

[Intel 80386 Programmer's Reference Manual](http://www.logix.cz/michal/doc/i386/)

# Preparation

 - QEMU execute with GDB
 - GDB connect it

# First State of registers.
>note:QEMU gdb start with -S option.

```
(qemu) info registers
EAX=00000000 EBX=00000000 ECX=00000000 EDX=00000663
ESI=00000000 EDI=00000000 EBP=00000000 ESP=00000000
EIP=0000fff0 EFL=00000002 [-------] CPL=0 II=0 A20=1 SMM=0 HLT=0
ES =0000 00000000 0000ffff 00009300
CS =f000 ffff0000 0000ffff 00009b00
SS =0000 00000000 0000ffff 00009300
DS =0000 00000000 0000ffff 00009300
FS =0000 00000000 0000ffff 00009300
GS =0000 00000000 0000ffff 00009300
LDT=0000 00000000 0000ffff 00008200
TR =0000 00000000 0000ffff 00008b00
GDT=     00000000 0000ffff
IDT=     00000000 0000ffff
CR0=60000010 CR2=00000000 CR3=00000000 CR4=00000000
DR0=00000000 DR1=00000000 DR2=00000000 DR3=00000000 
DR6=ffff0ff0 DR7=00000400
EFER=0000000000000000
FCW=037f FSW=0000 [ST=0] FTW=00 MXCSR=00001f80
FPR0=0000000000000000 0000 FPR1=0000000000000000 0000
FPR2=0000000000000000 0000 FPR3=0000000000000000 0000
FPR4=0000000000000000 0000 FPR5=0000000000000000 0000
FPR6=0000000000000000 0000 FPR7=0000000000000000 0000
XMM00=00000000000000000000000000000000 XMM01=00000000000000000000000000000000
XMM02=00000000000000000000000000000000 XMM03=00000000000000000000000000000000
XMM04=00000000000000000000000000000000 XMM05=00000000000000000000000000000000
XMM06=00000000000000000000000000000000 XMM07=00000000000000000000000000000000
```

>This fact, together with the initial values of CS:IP, causes instruction execution to begin at physical address FFFFFFF0H.

http://www.logix.cz/michal/doc/i386/chp10-02.htm#10-02


- EIP= 0x0000FFF0
- CS = 0x0000FFFF
- 4bit left shift CS = 0xFFFF0000
- physical address is 0xFFFF0000 + FFF0H = FFFFFFF0H

check 0xFFFFFFF0H with GDB

```
(gdb) x/10bi 0xFFFFFFF0
   0xfffffff0:	jmp    0x3630:0xf000e05b
   0xfffffff7:	das    
   0xfffffff8:	xor    dh,BYTE PTR [ebx]
   0xfffffffa:	das    
   0xfffffffb:	cmp    DWORD PTR [ecx],edi
   0xfffffffd:	add    ah,bh
   0xffffffff:	add    BYTE PTR [eax],al
   0x1:	add    BYTE PTR [eax],al
   0x3:	add    BYTE PTR [eax],al
   0x5:	add    BYTE PTR [eax],al
(gdb) 
```

>jmp    0x3630:0xf000e05b

This is CPU's first instruction.

# execute first instruction

```
(gdb) ni
```


QEMU monitor

```
EIP=0000e05b
CS =0000ffff
```

physical address is 0xFFFF0000 + 0xe05b = 0xFFFFe05b

check 0xFFFFE05B

```
(gdb) x/10bi 0xFFFFe05b
   0xffffe05b:	cmp    WORD PTR cs:[esi],0xff88
   0xffffe060:	popa   
   0xffffe061:	add    BYTE PTR [edi],cl
   0xffffe063:	test   DWORD PTR [ebx-0x10],edi
   0xffffe066:	xor    edx,edx
   0xffffe068:	mov    ss,edx
   0xffffe06a:	mov    sp,0x7000
   0xffffe06e:	add    BYTE PTR [eax],al
   0xffffe070:	mov    dx,0x1baf
   0xffffe074:	verw   cx

```

dump instruction 0xffffe05b to 0xffffffff at here

https://github.com/yuyabu/HariboteOS/blob/master/debug/instructions.txt
