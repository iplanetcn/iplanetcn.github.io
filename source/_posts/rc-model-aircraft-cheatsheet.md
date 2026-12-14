---
title: RC航模相关知识
date: 2026-12-14 15:17:00
categories: Hobby
tags:
  - RC
  - 航模
  - FPV
  - cheatsheet
---

从入门术语到飞控 / FPV 的速查笔记。

## 目录

1. [分类](#分类)
2. [核心组成](#核心组成)
3. [飞行控制](#飞行控制)
4. [空气动力学](#空气动力学)
5. [遥控与信号](#遥控与信号)
6. [飞控与高级系统](#飞控与高级系统)
7. [FPV](#fpv)
8. [缩写速查](#缩写速查)
9. [入门路径](#入门路径)
10. [工程化延伸](#工程化延伸)

---

## 分类

### 按类型

| 类型 | 英文 | 要点 |
| --- | --- | --- |
| 固定翼 | Fixed-wing | 类似真机，初学优先 |
| 直升机 | Helicopter | 操作难、结构复杂 |
| 多旋翼 | Multirotor | 四轴 / 六轴，常见于无人机 |

---

## 核心组成

### 动力系统（Power System）

- **电机（Motor）**：有刷（Brushed）· 无刷（Brushless，主流）
- **电调（ESC）**：控制电机转速；关键参数为电流（A）、支持电压（S）
- **电池（Battery）**：常见 LiPo
  - `3S` / `4S` → 电压等级
  - `mAh` → 容量
  - `C` 倍率 → 放电能力

### 控制系统（Control System）

- **遥控器（Transmitter, TX）**
- **接收机（Receiver, RX）**
- **通道（Channels）**：如 4 通道 = 油门 · 方向 · 副翼 · 升降

### 舵机（Servo）

控制舵面运动。关键参数：扭矩（kg·cm）、速度（sec/60°）。

### 机体结构（Airframe）

- **EPP**：抗摔
- **Balsa**：木结构
- **碳纤维**：轻、刚

---

## 飞行控制

### 四大操控面

| 中文 | 英文 | 作用 |
| --- | --- | --- |
| 油门 | Throttle | 控制动力 |
| 副翼 | Aileron | 左右翻滚 |
| 升降舵 | Elevator | 抬头 / 俯冲 |
| 方向舵 | Rudder | 左右偏航 |

### 三轴

| 轴 | 英文 | 对应舵面 |
| --- | --- | --- |
| 横滚 | Roll | 副翼 |
| 俯仰 | Pitch | 升降舵 |
| 偏航 | Yaw | 方向舵 |

---

## 空气动力学

| 术语 | 英文 | 说明 |
| --- | --- | --- |
| 升力 | Lift | 飞机能飞的根本 |
| 阻力 | Drag | 空气对飞行的阻碍 |
| 推力 | Thrust | 来自螺旋桨 / 电机 |
| 重力 | Weight | 与升力等构成四力平衡 |

- **翼型（Airfoil）**：机翼截面形状，决定升力效率
- **攻角（Angle of Attack）**：机翼与气流夹角；过大 → **失速（Stall）**

---

## 遥控与信号

| 术语 | 含义 |
| --- | --- |
| 2.4GHz | 主流遥控频段 |
| Bind | 遥控器与接收机对频 |
| Failsafe | 失控保护 |
| Latency | 延迟 |

---

## 飞控与高级系统

### 飞控（Flight Controller, FC）

常见开源系统：

- **Betaflight**
- **INAV**
- **ArduPilot**

### 传感器

- 陀螺仪（Gyro）
- 加速度计（Accelerometer）
- GPS

### 飞行模式

| 模式 | 说明 |
| --- | --- |
| Angle Mode | 自稳 |
| Acro Mode | 全手动 |
| GPS Hold | 定点 |

---

## FPV

**FPV** = First Person View（第一视角飞行）

核心组件：摄像头 · 图传（VTX）· 眼镜（Goggles）

---

## 缩写速查

| 缩写 | 全称 | 含义 |
| --- | --- | --- |
| ESC | Electronic Speed Controller | 电调 |
| BEC | Battery Eliminator Circuit | 稳压供电 |
| KV | RPM per Volt | 电机转速常数 |
| PNP | Plug and Play | 不含接收机 |
| RTF | Ready to Fly | 到手即飞 |
| ARF | Almost Ready to Fly | 基本组装好 |

---

## 入门路径

推荐顺序：

1. 固定翼（高翼 / 滑翔机）
2. 模拟器练习
3. 再进阶多旋翼或 FPV

避坑：

- 不要一开始玩直升机
- 不要买过便宜的杂牌电池（安全风险）
- 先掌握失速识别与改出

---

## 工程化延伸

适合有编程 / 游戏 / 模拟背景时延伸：

### 飞行模拟器

简化版动力学：升力模型 · 控制输入 · 风

### 飞控系统

- PID 控制
- 状态估计（Kalman Filter）

### ECS + 物理

| 层 | 例子 |
| --- | --- |
| 实体 | 飞机 |
| 组件 | 空气动力、控制输入、传感器 |
| 系统 | 飞行更新 |
