---
# DATE: 2026-07-18 | STATUS: RUNNING
## [FEAT] Achievements
* **build up a nice Wiki**
## [BUG] Bottlenecks & Blocks
* **false PID** 
## [TODO] Tomorrow's First Strike
* **make the car standing up** 
---
# DATE: 2026-07-19 | STATUS: RUNNING
Sprint : V1.0 First Self Balancing

Today's Mission

- [x] IMU检查

- [x] 编码器检查

- [x] 电机检查

- [x] 电源检查

- [x] PID调试

- [x] Commit

- [x] 更新Development Log

Stretch Goal（挑战目标）

⭐ 编码器读数正常


Boss Goal（终极目标）

🏆 小车连续站立10秒

_"The car stood up for the first time. It was unstable and oscillating, but the control loop was alive. From today, the project enters the optimization stage rather than the debugging stage."_
---
# DATE: 2026-07-21 | STATUS: RUNNING

Sprint: V1.0 First Self Balancing & Motion Smoothing

Today's Mission

- [x] 检查 IMU 静态噪声（记录 Pitch 波动）

- [x] implement the PWM Slew Rate Limiter.

- [x] 调整 Target_Angle（0° ~ ±2°）

- [x] 测试不同 Motor_MAX_PWM & PWM_Dead-zone

- [ ] 接入速度环（Encoder）

- [x] Git Commit

- [x] 更新 Development Log

Stretch Goal（挑战目标）

⭐ 连续站立 30 秒

Boss Goal（终极目标）

🏆 V1.0 First Self Balancing Release

_"因为控制器命令电机在极短时间内完成正反转切换，执行器产生换向冲击（Direction Reversal Shock），机械振动通过车架传递到 IMU，形成额外的反馈振荡。"_

---

# DATE: 2026-07-23 | STATUS: RUNNING

Sprint: V1.1 Velocity Control Introduction

Today's Mission

- [x] Encoder velocity verification

Confirm left/right speed reading
Record unit (pulse/s or rpm)

- [x] Understand cascade control architecture

Angle PD = inner loop

Speed PI = outer loop

- [x] Implement Speed Feedback Prototype

---

# DATE: 2026-07-24 | STATUS: RUNNING

JB_Balancing_Car V1.1 — Speed Loop Day01

Today's Mission

- [x] System Mode

- [x] Resolved the Encoder electronic problem

---

# DATE：2026-07-24 | STATUS: RUNNING

JB_Balancing_Car V1.1 — Speed Loop Day01

Today's Mission

- [x] resolve the Encoder problem.

---
# DATE：2026-07-28 | STATUS: RUNNING

JB_Balancing_Car V1.1 — Speed Loop Day05

Today's Mission

- [x] resolve the Encoder’s other problem.

- [x] implement the PD velocity loop.

- [x] tune the KP
