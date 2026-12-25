# csapp-bomb-lab

## phase-1

เมื่อใช้คำสั่ง disassemble phase_1

```text
Dump of assembler code for function phase_1:
   0x0000000000400ee0 <+0>:     sub    $0x8,%rsp
   0x0000000000400ee4 <+4>:     mov    $0x402400,%esi
   0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:    test   %eax,%eax
   0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
   0x0000000000400ef7 <+23>:    add    $0x8,%rsp
   0x0000000000400efb <+27>:    ret
End of assembler dump.
```

เมื่ออ่านพบว่า assembly ดังกล่าวน่าจะกำลังเทียบ strings_not_equal ระหว่าง input กับตำแหน่งที่ 0x402400 จาก mov
จึงตรวจหาค่าด้วย x/s 0x402400 ได้

```text
0x402400:       "Border relations with Canada have never been better."
```

จึงทำการ run และป้อนประโยคดังกล่าวเมื่อรันเสร็จสิ้นพบว่าคำตอบถูกต้อง

```text
Border relations with Canada have never been better.
Phase 1 defused. How about the next one?
```

## phase-2

```text
Dump of assembler code for function phase_2:
   0x0000000000400efc <+0>:     push   %rbp
   0x0000000000400efd <+1>:     push   %rbx
   0x0000000000400efe <+2>:     sub    $0x28,%rsp
   0x0000000000400f02 <+6>:     mov    %rsp,%rsi
   0x0000000000400f05 <+9>:     call   0x40145c <read_six_numbers>
   0x0000000000400f0a <+14>:    cmpl   $0x1,(%rsp)
   0x0000000000400f0e <+18>:    je     0x400f30 <phase_2+52>
   0x0000000000400f10 <+20>:    call   0x40143a <explode_bomb>
   0x0000000000400f15 <+25>:    jmp    0x400f30 <phase_2+52>
   0x0000000000400f17 <+27>:    mov    -0x4(%rbx),%eax
   0x0000000000400f1a <+30>:    add    %eax,%eax
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400f1c <+32>:    cmp    %eax,(%rbx)
   0x0000000000400f1e <+34>:    je     0x400f25 <phase_2+41>
   0x0000000000400f20 <+36>:    call   0x40143a <explode_bomb>
   0x0000000000400f25 <+41>:    add    $0x4,%rbx
   0x0000000000400f29 <+45>:    cmp    %rbp,%rbx
   0x0000000000400f2c <+48>:    jne    0x400f17 <phase_2+27>
   0x0000000000400f2e <+50>:    jmp    0x400f3c <phase_2+64>
   0x0000000000400f30 <+52>:    lea    0x4(%rsp),%rbx
   0x0000000000400f35 <+57>:    lea    0x18(%rsp),%rbp
   0x0000000000400f3a <+62>:    jmp    0x400f17 <phase_2+27>
   0x0000000000400f3c <+64>:    add    $0x28,%rsp
   0x0000000000400f40 <+68>:    pop    %rbx
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400f41 <+69>:    pop    %rbp
   0x0000000000400f42 <+70>:    ret
End of assembler dump.
```

ในเฟสนี้คือการ compare เกี่ยวกับตัวเลข จากมีการจองตัวแปรสองตัว และพื้นมี่จำนวนนึง

```asm
   0x0000000000400efc <+0>:     push   %rbp
   0x0000000000400efd <+1>:     push   %rbx
   0x0000000000400efe <+2>:     sub    $0x28,%rsp
   0x0000000000400f02 <+6>:     mov    %rsp,%rsi
```

คำใบ้คือ call   0x40145c <read_six_numbers> เดาคร่าวๆได้ว่าอาจมีเลขหกตัว

เลขตัวที่หนึ่ง จาก cmpl   $0x1,(%rsp)  ทำให้รุ้ว่าตัวแรกต้องเป็นหนึ่ง

เลขตัวที่สอง(ตัวต่อไป)เกิดจากการเทียบใน

```asm
   0x0000000000400f15 <+25>:    jmp    0x400f30 <phase_2+52>
   0x0000000000400f17 <+27>:    mov    -0x4(%rbx),%eax
   0x0000000000400f1a <+30>:    add    %eax,%eax
   0x0000000000400f1c <+32>:    cmp    %eax,(%rbx)
   0x0000000000400f1e <+34>:    je     0x400f25 <phase_2+41>
   0x0000000000400f20 <+36>:    call   0x40143a <explode_bomb>
   ...
   0x0000000000400f30 <+52>:    lea    0x4(%rsp),%rbx
   0x0000000000400f35 <+57>:    lea    0x18(%rsp),%rbp
   0x0000000000400f3a <+62>:    jmp    0x400f17 <phase_2+27>
```

เห็นได้ว่ามีการนำเลขหลักแรกมาใส่ใน %eax และตัวสองมาใส่ใน %rbx จากนั้น add %eax ด้วยตัวเองและเทียบกับหลักสองใน %rbx
จึงคิดตัวต่อไปได้ว่าคือตัวแรกคูณสอง

เลขสิ้นสุดที่ตัวที่หกจาก lea    0x18(%rsp),%rbp (0x18 = 24 ฐาน 10) (24/4 = 6 คือเลขตัวที่หก)

```asm
   0x0000000000400f29 <+45>:    cmp    %rbp,%rbx
   0x0000000000400f2c <+48>:    jne    0x400f17 <phase_2+27>
   0x0000000000400f2e <+50>:    jmp    0x400f3c <phase_2+64>
```

หาก not equal ให้วน loop หากไม่ ให้ไปจบการทำงาน
จึงทำการ run และป้อนเลขดังกล่าวเมื่อรันเสร็จสิ้นพบว่าคำตอบถูกต้อง

```text
1 2 4 8 16 32
That's number 2.  Keep going!
```

## phase-3

```text
Dump of assembler code for function phase_3:
   0x0000000000400f43 <+0>:     sub    $0x18,%rsp
   0x0000000000400f47 <+4>:     lea    0xc(%rsp),%rcx
   0x0000000000400f4c <+9>:     lea    0x8(%rsp),%rdx
   0x0000000000400f51 <+14>:    mov    $0x4025cf,%esi
   0x0000000000400f56 <+19>:    mov    $0x0,%eax
   0x0000000000400f5b <+24>:    call   0x400bf0 <__isoc99_sscanf@plt>
   0x0000000000400f60 <+29>:    cmp    $0x1,%eax
   0x0000000000400f63 <+32>:    jg     0x400f6a <phase_3+39>
   0x0000000000400f65 <+34>:    call   0x40143a <explode_bomb>
   0x0000000000400f6a <+39>:    cmpl   $0x7,0x8(%rsp)
   0x0000000000400f6f <+44>:    ja     0x400fad <phase_3+106>
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400f71 <+46>:    mov    0x8(%rsp),%eax
   0x0000000000400f75 <+50>:    jmp    *0x402470(,%rax,8)
   0x0000000000400f7c <+57>:    mov    $0xcf,%eax
   0x0000000000400f81 <+62>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f83 <+64>:    mov    $0x2c3,%eax
   0x0000000000400f88 <+69>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f8a <+71>:    mov    $0x100,%eax
   0x0000000000400f8f <+76>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f91 <+78>:    mov    $0x185,%eax
   0x0000000000400f96 <+83>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f98 <+85>:    mov    $0xce,%eax
   0x0000000000400f9d <+90>:    jmp    0x400fbe <phase_3+123>
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400f9f <+92>:    mov    $0x2aa,%eax
   0x0000000000400fa4 <+97>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400fa6 <+99>:    mov    $0x147,%eax
   0x0000000000400fab <+104>:   jmp    0x400fbe <phase_3+123>
   0x0000000000400fad <+106>:   call   0x40143a <explode_bomb>
   0x0000000000400fb2 <+111>:   mov    $0x0,%eax
   0x0000000000400fb7 <+116>:   jmp    0x400fbe <phase_3+123>
   0x0000000000400fb9 <+118>:   mov    $0x137,%eax
   0x0000000000400fbe <+123>:   cmp    0xc(%rsp),%eax
   0x0000000000400fc2 <+127>:   je     0x400fc9 <phase_3+134>
   0x0000000000400fc4 <+129>:   call   0x40143a <explode_bomb>
   0x0000000000400fc9 <+134>:   add    $0x18,%rsp
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400fcd <+138>:   ret
End of assembler dump.
```

เริ่มด้วยการอ่าน address ของ %esi

```text
(gdb) x/s 0x4025cf
0x4025cf:       "%d %d"
```

รหัสต้องมีสองเลขหากน้อยกว่าจะ bomb จาก

```asm
   0x0000000000400f60 <+29>:    cmp    $0x1,%eax
   0x0000000000400f63 <+32>:    jg     0x400f6a <phase_3+39>
   0x0000000000400f65 <+34>:    call   0x40143a <explode_bomb>
```

เลขแรกต้องอยู่ในช่วง 0-7

```asm
   0x0000000000400f6a <+39>:    cmpl   $0x7,0x8(%rsp)
   0x0000000000400f6f <+44>:    ja     0x400fad <phase_3+106>
   ...
   0x0000000000400fad <+106>:   call   0x40143a <explode_bomb>
```

มีการ jmp    *0x402470(,%rax,8) อ่านค่าได้ว่า

```text
(gdb) x/ag 0x402470
0x402470:       0x400f7c <phase_3+57>
```

พิจารณาโค้ดที่กระโดดไป

```asm
   0x0000000000400f7c <+57>:    mov    $0xcf,%eax
   0x0000000000400f81 <+62>:    jmp    0x400fbe <phase_3+123>
   ...
   0x0000000000400fbe <+123>:   cmp    0xc(%rsp),%eax
   0x0000000000400fc2 <+127>:   je     0x400fc9 <phase_3+134>
   0x0000000000400fc4 <+129>:   call   0x40143a <explode_bomb>
   0x0000000000400fc9 <+134>:   add    $0x18,%rsp
```

ืนำ %eax = 207 มาเทียบกับเลขที่สอง คำตอบคู่นึงหากเลขแรกเป็น 0 จะได้ 0 207

จึงทำการ run และป้อนเลขดังกล่าวเมื่อรันเสร็จสิ้นพบว่าคำตอบถูกต้อง

```text
0 207
Halfway there!
```

## phase-4

```text
Dump of assembler code for function phase_4:
   0x000000000040100c <+0>:     sub    $0x18,%rsp
   0x0000000000401010 <+4>:     lea    0xc(%rsp),%rcx
   0x0000000000401015 <+9>:     lea    0x8(%rsp),%rdx
   0x000000000040101a <+14>:    mov    $0x4025cf,%esi
   0x000000000040101f <+19>:    mov    $0x0,%eax
   0x0000000000401024 <+24>:    call   0x400bf0 <__isoc99_sscanf@plt>
   0x0000000000401029 <+29>:    cmp    $0x2,%eax
   0x000000000040102c <+32>:    jne    0x401035 <phase_4+41>
   0x000000000040102e <+34>:    cmpl   $0xe,0x8(%rsp)
   0x0000000000401033 <+39>:    jbe    0x40103a <phase_4+46>
   0x0000000000401035 <+41>:    call   0x40143a <explode_bomb>
--Type <RET> for more, q to quit, c to continue without paging--
   0x000000000040103a <+46>:    mov    $0xe,%edx
   0x000000000040103f <+51>:    mov    $0x0,%esi
   0x0000000000401044 <+56>:    mov    0x8(%rsp),%edi
   0x0000000000401048 <+60>:    call   0x400fce <func4>
   0x000000000040104d <+65>:    test   %eax,%eax
   0x000000000040104f <+67>:    jne    0x401058 <phase_4+76>
   0x0000000000401051 <+69>:    cmpl   $0x0,0xc(%rsp)
   0x0000000000401056 <+74>:    je     0x40105d <phase_4+81>
   0x0000000000401058 <+76>:    call   0x40143a <explode_bomb>
   0x000000000040105d <+81>:    add    $0x18,%rsp
   0x0000000000401061 <+85>:    ret
End of assembler dump.
```

ใน phase นี้มีเลขสองค่าคล้ายกับ phase 3
เงื่อนไขแรก

```asm
   0x000000000040102e <+34>:    cmpl   $0xe,0x8(%rsp)
   0x0000000000401033 <+39>:    jbe    0x40103a <phase_4+46>
   0x0000000000401035 <+41>:    call   0x40143a <explode_bomb>
```

คือเลขแรกต้องอยู่ระหว่าง 0-14

เงื่อนไขที่สองอยู่ใน func4 จึงต้อง disassemble func4

```text
Dump of assembler code for function func4:
   0x0000000000400fce <+0>:     sub    $0x8,%rsp
   0x0000000000400fd2 <+4>:     mov    %edx,%eax
   0x0000000000400fd4 <+6>:     sub    %esi,%eax
   0x0000000000400fd6 <+8>:     mov    %eax,%ecx
   0x0000000000400fd8 <+10>:    shr    $0x1f,%ecx
   0x0000000000400fdb <+13>:    add    %ecx,%eax
   0x0000000000400fdd <+15>:    sar    $1,%eax
   0x0000000000400fdf <+17>:    lea    (%rax,%rsi,1),%ecx
   0x0000000000400fe2 <+20>:    cmp    %edi,%ecx
   0x0000000000400fe4 <+22>:    jle    0x400ff2 <func4+36>
   0x0000000000400fe6 <+24>:    lea    -0x1(%rcx),%edx
--Type <RET> for more, q to quit, c to continue without paging--
   0x0000000000400fe9 <+27>:    call   0x400fce <func4>
   0x0000000000400fee <+32>:    add    %eax,%eax
   0x0000000000400ff0 <+34>:    jmp    0x401007 <func4+57>
   0x0000000000400ff2 <+36>:    mov    $0x0,%eax
   0x0000000000400ff7 <+41>:    cmp    %edi,%ecx
   0x0000000000400ff9 <+43>:    jge    0x401007 <func4+57>
   0x0000000000400ffb <+45>:    lea    0x1(%rcx),%esi
   0x0000000000400ffe <+48>:    call   0x400fce <func4>
   0x0000000000401003 <+53>:    lea    0x1(%rax,%rax,1),%eax
   0x0000000000401007 <+57>:    add    $0x8,%rsp
   0x000000000040100b <+61>:    ret
End of assembler dump.
```

จาก disassemble func4 พบว่าฟังก์ชันคำนวณจุดกึ่งกลางของช่วง 0 ถึง 14 ได้ 7 แล้วเก็บไว้ใน %ecx เมื่อป้อนเลขตัวแรกเป็น 7 คำสั่ง cmp %edi,%ecx จะพบว่าค่าทั้งสองเท่ากัน จึงเข้าเงื่อนไข jle และกระโดดไปที่ 0x400ff2

ผมใช้ x/10i 0x400ff2 ตรวจเส้นทางนี้ต่อ พบว่า mov $0x0,%eax กำหนดค่าคืนเป็น 0 จากนั้น cmp %edi,%ecx เปรียบเทียบค่าเดิมอีกครั้ง เมื่อค่าเท่ากัน เงื่อนไข jge เป็นจริง โปรแกรมจึงกระโดดไปที่ 0x401007 และไปถึง ret โดยที่ %eax ยังเป็น 0

คำตอบคือ 7 0 เพราะ 7 ทำให้ func4 คืนค่า 0 และเลขตัวที่สองตรงกับเงื่อนไขของ phase_4

```text
7 0
So you got that one.  Try this one.
```

## phase-5

เริ่มจากใช้ disassemble phase_5 เพื่อดูว่าโปรแกรมตรวจความยาว
ของอินพุตอย่างไร และใช้ตารางอะไรแปลงตัวอักษรแต่ละตัว

ด่านนี้ต้องการข้อความ 6 ตัวอักษร โปรแกรมใช้ AND กับ 0xf เพื่อเก็บ
เฉพาะ 4 บิตล่างของตัวอักษรแต่ละตัว แล้วนำค่าที่ได้ไปเป็นดัชนีของตาราง
ใช้ x/s ADDRESS ใน GDB เพื่อตรวจตารางและข้อความเป้าหมาย
โดยแทน ADDRESS ด้วยแอดเดรสที่พบใน Assembly

ถ้าตารางเป็น maduiersnfotvbyl และข้อความเป้าหมายเป็น flyers
ดัชนีที่ต้องการคือ 9, 15, 14, 5, 6, 7 ตามลำดับ ตัวอักษร ionefg
มีค่า 4 บิตล่างตรงกับดัชนีเหล่านี้ เช่น i มีค่า ASCII เป็น 0x69
เมื่อ AND กับ 0xf จะได้ 9 ซึ่งเลือก f จากตาราง

คำตอบที่คาดไว้คือ ionefg

```text
ionefg
Good work!  On to the next...
```

## phase-6

เริ่มจากใช้ disassemble phase_6 เพื่อดูเงื่อนไขของเลขทั้งหกตัว
โปรแกรมตรวจว่าแต่ละตัวอยู่ในช่วง 1 ถึง 6 และต้องไม่ซ้ำกัน
จากนั้นแปลงเลขแต่ละตัวด้วยสูตร 7 - x แล้วใช้ผลเป็นตำแหน่ง
ของโหนดที่ต้องเลือกจาก linked list เดิม

ใช้ x/4wx &node1 เพื่อตรวจโหนดแรกใน GDB ถ้า binary มีสัญลักษณ์
node1 จากนั้นตาม pointer next ของแต่ละโหนดเพื่ออ่านค่าจนครบ
โปรแกรมนำโหนดที่เลือกมาเชื่อมใหม่ แล้วตรวจว่าค่าของโหนดเรียง
จากมากไปน้อย

ถ้าค่าโหนดตำแหน่ง 1 ถึง 6 คือ 332, 168, 924, 691, 477, 443
เมื่อเรียงค่าจากมากไปน้อยจะได้ 924, 691, 477, 443, 332, 168
จึงต้องเลือกโหนดตามลำดับตำแหน่ง 3, 4, 5, 6, 1, 2 จากนั้น
ย้อนสูตร 7 - x เช่น ถ้าต้องการให้เลือกโหนดที่ 3 ต้องป้อน 4
เพราะ 7 - 4 = 3 ทำแบบเดียวกันครบหกตำแหน่งจะได้คำตอบ

คำตอบที่คาดไว้คือ 4 3 2 1 6 5

```text
4 3 2 1 6 5
Congratulations! You've defused the bomb!
```
