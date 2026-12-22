# ESP32-Robotic-Arm
An ESP32-based robotic arm developd using the Arduino IDE, featuring custom-designed mechanical components 3D-printed on a Bambu Lab printer
这是一个基于ESP32的机械臂项目，编程平台为Arduino IDE，部件由Fusion360以及Soliworks绘制，由拓竹3D打印制成

# 
| 类别 | 项目 | 设计规格 |
|---|---|---|
| 基础参数 | 自由度 | 3 DOF |
| | 最大伸展长度 | 300 mm |
| | 大臂长度 | 170 mm |
| | 小臂长度（含末端） | 130 mm |
| | 最大举升高度 | 200 mm |
| | 目标有效负载 | 100 g |
| | 底座旋转范围 | ±75° |
| 机械结构 | 外观 | 半封闭式 |
| | 臂段 | 镂空轻量化 |
| | 姿态保持 | 平行四边形连杆 |
| | 末端执行器 | 可拆卸电磁铁 |
| | 底座 | 模块化工作平台 |
| 控制系统 | 开发板 | ESP32 × 2 |
| | 通信协议 | ESP-NOW |
| | 操作方式 | 无线双摇杆 |
| | 控制逻辑 | 摇杆速度控制 |
| 供电系统 | 机械臂 | 外接直流电源适配器 |
| | 遥控器 | 充电电池 |
| 开发环境 | 编程 | Arduino IDE / C++ |
| | 建模 | Fusion 360 |
| | 制造 | 3D 打印 |
