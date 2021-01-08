# Prometheus项目概览

###　代码框架

| 代码目录   | 功能               |
| ---------- | ------------------ |
| Modules    | 各模块功能的源代码 |
| Simulator  | 仿真飞行相关代码   |
| Experiment | 真实飞行相关代码   |

### Modules介绍

| 模块           | 目录                     | 功能               |
| -------------- | ------------------------ | ------------------ |
| 控制模块       | Modules/control          | 底层控制           |
| 规划模块       | Modules/planning         | 路径规划           |
| SLAM模块       | Modules/slam             | 定位与建图         |
| 目标检测模块   | Modules/object_detection | 目标识别与检测     |
| 地面站模块     | Modules/ground_station   | 地面监控与消息打印 |
| 任务模块       | Modules/mission          | 上层任务           |
| 公用模块       | Modules/common           | 各模块公用代码     |
| 自定义消息模块 | Modules/common/msgs      | 本项目自定义消息   |


