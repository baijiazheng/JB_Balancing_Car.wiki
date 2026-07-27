---
Problem

GitHub贡献图不显示

Cause

Commit Email错误

Solution

修改Git Email

---
Problem

TB6612烧毁

Cause

PWM配置错误

Solution

重新设计驱动

---
Problem

主板在焊接阶段连通异常

Cause

把0欧电阻和电容位置焊接反了，导致电阻直接将逻辑电路和逻辑地联通，使开关被击穿（发生断路）

Solution

将开关废弃，直接将开关2、3引脚用锡焊接

---
Problem

马达驱动异常

Cause

6n137光耦的330欧电阻虚焊

Solution

重新焊接解决

---
Problem

一个轮驱动正常当两个轮同时驱动时则Arduino控制板重启

Cause

买的PTCC（自恢复保险丝）限位电流太小，又因为两个轮同时驱动电流将近4A，才出现这样的情况

Solution

- 先驱动一个轮子，再驱动另一个，则两个同时转动没问题，确定是两个同时启动时的启动电流过大，而非TB6612问题
- 再用一根跳线短接了保险丝两侧，同时启动时正常，确定是保险丝限位电流问题，查找数据手册，发现确实限位电流只有2A
- 把保险丝直接拨走，把两个焊盘短接，完美驱动双轮

---
Problem

High-frequency oscillation occurred when the motor rapidly switched direction.

Cause

The sudden direction reversal generated mechanical vibration,
which propagated through the chassis and interfered with the IMU measurements.

Solution

- Implement a PWM Slew Rate Limiter to smooth the motor output.
- Maintain strong recovery capability for large disturbances while reducing vibration around the balance point.

---

# Encoder Test Log

Date:
2026-07-24

Problem:
Encoder lost pulses under USB power only.

Cause:
Insufficient power condition / unstable signal.

Solution:
Use complete battery power system.

Status:
Resolved.

---

Encoder feedback corruption under motor PWM

[[text](url)](https://github.com/baijiazheng/JB_Balancing_Car/blob/main/doc/debugging/Encoder_Debug-notes.md)