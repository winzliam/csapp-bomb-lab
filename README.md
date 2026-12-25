# CS:APP Bomb Lab

วิชา 204437 ความปลอดภัยระบบคอมพิวเตอร์ | GitHub Codespaces และ GDB (x86-64)

## สรุปคำตอบ

| Phase | คำตอบ | แนวคิดหลัก |
|---|---|---|
| 1 | `Border relations with Canada have never been better.` | เปรียบเทียบสตริง |
| 2 | `1 2 4 8 16 32` | ลูป |
| 3 | `0 207` | switch / jump table |
| 4 | `7 0` | recursion (binary search) |
| 5 | `ionefg` | ตารางแทนตัวอักษร |
| 6 | `4 3 2 1 6 5` | linked list |

## วิธีวิเคราะห์ที่ใช้ทุกด่าน

1. `disassemble phase_N` เพื่ออ่านโค้ด
2. หา `call explode_bomb` แล้วดูเงื่อนไขก่อนหน้า
3. ใช้ `x/` ดูค่าในหน่วยความจำที่โค้ดอ้างถึง
4. ตั้ง `break explode_bomb` ก่อน `run` เพื่อหยุดก่อนระเบิดทำงาน แล้วทดสอบด้วย `run answers.txt`

---

## Phase 1

**การวิเคราะห์**

```
0x400ee4 <+4>:   mov    $0x402400,%esi
0x400ee9 <+9>:   call   0x401338 <strings_not_equal>
0x400eee <+14>:  test   %eax,%eax
0x400ef0 <+16>:  je     0x400ef7 <phase_1+23>
0x400ef2 <+18>:  call   0x40143a <explode_bomb>
```

`%rdi` คือข้อความที่ป้อน และ `%esi` คือแอดเดรสของสตริงคงที่ ถ้า `strings_not_equal` คืน 0 (สตริงตรงกัน) จะข้าม `explode_bomb`

**คำสั่ง GDB**

- `disassemble phase_1` พบการเปรียบเทียบสตริง
- `x/s 0x402400` ได้ `"Border relations with Canada have never been better."`

**คำตอบ:** `Border relations with Canada have never been better.`
ผ่านเพราะตรงกับสตริงที่แอดเดรส `0x402400` ทุกตัวอักษร

**ผลการทดสอบ:** `Phase 1 defused. How about the next one?`

---

## Phase 2

**การวิเคราะห์**

```
0x400f05 <+9>:   call   0x40145c <read_six_numbers>
0x400f0a <+14>:  cmpl   $0x1,(%rsp)
0x400f17 <+27>:  mov    -0x4(%rbx),%eax
0x400f1a <+30>:  add    %eax,%eax
0x400f1c <+32>:  cmp    %eax,(%rbx)
0x400f25 <+41>:  add    $0x4,%rbx
0x400f29 <+45>:  cmp    %rbp,%rbx
0x400f2c <+48>:  jne    0x400f17 <phase_2+27>
```

อ่านเลข 6 ตัวเก็บบน stack ตัวแรกต้องเป็น 1 จากนั้นลูปตรวจว่าแต่ละตัวเท่ากับตัวก่อนหน้าคูณ 2 โดย `%rbx` ชี้ตัวปัจจุบัน และ `%rbp` เป็นจุดสิ้นสุด

**คำสั่ง GDB**

- `disassemble phase_2` พบเงื่อนไขตัวแรกและลูป

**คำตอบ:** `1 2 4 8 16 32`
ผ่านเพราะตัวแรกเป็น 1 และตัวถัดไปเป็น 2 เท่าของตัวก่อนทุกตัว

**ผลการทดสอบ:** `That's number 2.  Keep going!`

---

## Phase 3

**การวิเคราะห์**

```
0x400f51 <+14>:  mov    $0x4025cf,%esi
0x400f5b <+24>:  call   0x400bf0 <__isoc99_sscanf@plt>
0x400f60 <+29>:  cmp    $0x1,%eax
0x400f6a <+39>:  cmpl   $0x7,0x8(%rsp)
0x400f6f <+44>:  ja     0x400fad <phase_3+106>
0x400f75 <+50>:  jmp    *0x402470(,%rax,8)
0x400fbe <+123>: cmp    0xc(%rsp),%eax
```

`sscanf` ต้องอ่านได้มากกว่า 1 ค่า ตัวแรกต้องอยู่ใน 0–7 (`ja` เทียบแบบ unsigned) และใช้เลือกตำแหน่งใน jump table แต่ละกรณีใส่ค่าลง `%eax` ซึ่งตัวที่สองต้องเท่ากับค่านั้น

**คำสั่ง GDB**

- `x/s 0x4025cf` ได้ `"%d %d"` คือต้องป้อนจำนวนเต็ม 2 ตัว
- `x/8gx 0x402470` ได้ jump table

```
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

| ตัวแรก | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| ตัวที่สอง | 207 | 311 | 707 | 256 | 389 | 206 | 682 | 327 |

**คำตอบ:** `0 207`
กรณี 0 กระโดดไป `0x400f7c` ซึ่งทำ `mov $0xcf,%eax` และ `0xcf` = 207

**ผลการทดสอบ:** `Halfway there!`

---

## Phase 4

**การวิเคราะห์**

`phase_4` อ่านเลข 2 ตัว (`"%d %d"`) ตัวแรกต้องอยู่ใน 0–14 แล้วเรียก `func4(a, 0, 14)` ซึ่งต้องคืน 0 และตัวที่สองต้องเป็น 0

```
0x40102e <+34>:  cmpl   $0xe,0x8(%rsp)
0x401048 <+60>:  call   0x400fce <func4>
0x40104d <+65>:  test   %eax,%eax
0x401051 <+69>:  cmpl   $0x0,0xc(%rsp)
```

`func4` เป็น binary search แบบ recursive เขียนเป็นภาษา C ได้ว่า

```c
int func4(int x, int lo, int hi) {
    int mid = lo + (hi - lo) / 2;
    if (mid > x) return 2 * func4(x, lo, mid - 1);
    if (mid < x) return 2 * func4(x, mid + 1, hi) + 1;
    return 0;
}
```

ผลจะเป็น 0 เมื่อค้นเจอโดยไปทางซ้ายเท่านั้น เพราะการไปทางขวาจะบวก 1 ค่าที่ผ่านคือ 0, 1, 3, 7

**คำสั่ง GDB**

- `disassemble phase_4` พบช่วงของตัวแรกและเงื่อนไขของผลลัพธ์
- `disassemble func4` พบการหาค่ากลางและการเรียกตัวเอง

**คำตอบ:** `7 0`
ค่ากลางรอบแรกคือ 7 จึงคืน 0 ทันที และตัวที่สองเป็น 0

**ผลการทดสอบ:** `So you got that one.  Try this one.`

---

## Phase 5

**การวิเคราะห์**

```
0x40107a <+24>:  call   0x40131b <string_length>
0x40107f <+29>:  cmp    $0x6,%eax
0x401096 <+52>:  and    $0xf,%edx
0x401099 <+55>:  movzbl 0x4024b0(%rdx),%edx
0x4010b3 <+81>:  mov    $0x40245e,%esi
0x4010bd <+91>:  call   0x401338 <strings_not_equal>
```

ข้อความต้องยาว 6 ตัว โปรแกรมนำ 4 บิตล่างของแต่ละตัวอักษรไปเป็นลำดับในตาราง ผลที่ได้ต้องตรงกับสตริงเป้าหมาย

**คำสั่ง GDB**

- `x/s 0x4024b0` ได้ `"maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"` ตารางคือ 16 ตัวแรก
- `x/s 0x40245e` ได้ `"flyers"`

**การถอดย้อนกลับ**

| เป้าหมาย | ลำดับในตาราง | ตัวที่ป้อน | ASCII |
|---|---|---|---|
| f | 9 | i | 0x69 |
| l | 15 | o | 0x6F |
| y | 14 | n | 0x6E |
| e | 5 | e | 0x65 |
| r | 6 | f | 0x66 |
| s | 7 | g | 0x67 |

**คำตอบ:** `ionefg`
แปลงผ่านตารางแล้วได้ `flyers`

**ผลการทดสอบ:** `Good work!  On to the next...`

---

## Phase 6

**การวิเคราะห์**

1. `read_six_numbers` อ่านเลข 6 ตัว
2. `+32` ถึง `+93` ตรวจว่าแต่ละตัวอยู่ใน 1–6 และไม่ซ้ำ
3. `+108` ถึง `+121` แปลง `x` เป็น `7 - x`
4. `+130` ถึง `+181` เลือก node ตามเลขจาก linked list ที่เริ่มที่ `0x6032d0`
5. `+183` ถึง `+222` ต่อ node ใหม่ตามลำดับ
6. `+235` ถึง `+257` ตรวจว่าค่าเรียงจากมากไปน้อย (`cmp %eax,(%rbx)` และ `jge`)

**คำสั่ง GDB**

- `x/24wx 0x6032d0`

```
0x6032d0 <node1>:  0x0000014c  0x00000001  0x006032e0  0x00000000
0x6032e0 <node2>:  0x000000a8  0x00000002  0x006032f0  0x00000000
0x6032f0 <node3>:  0x0000039c  0x00000003  0x00603300  0x00000000
0x603300 <node4>:  0x000002b3  0x00000004  0x00603310  0x00000000
0x603310 <node5>:  0x000001dd  0x00000005  0x00603320  0x00000000
0x603320 <node6>:  0x000001bb  0x00000006  0x00000000  0x00000000
```

| node | 3 | 4 | 5 | 6 | 1 | 2 |
|---|---|---|---|---|---|---|
| ค่า | 924 | 691 | 477 | 443 | 332 | 168 |
| ต้องป้อน (7 - node) | 4 | 3 | 2 | 1 | 6 | 5 |

**คำตอบ:** `4 3 2 1 6 5`
หลังแปลงได้ลำดับ node 3 4 5 6 1 2 ซึ่งค่าเรียงจากมากไปน้อย

**ผลการทดสอบ:** `Congratulations! You've defused the bomb!` (ปลดชนวนครบ 6 ด่าน)

---

## ผลการรันรวม

คำสั่ง: `break explode_bomb` แล้ว `run answers.txt`

```
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```
