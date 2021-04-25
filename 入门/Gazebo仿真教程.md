# Gazebo仿真教程

PX4支持的软件在环一共是有[jMAVSim](https://dev.px4.io/en/simulation/jmavsim.html)、[Gazebo](https://dev.px4.io/en/simulation/gazebo.html)、[AirSim](https://dev.px4.io/en/simulation/airsim.html)这三种。其中，Gazebo是PX4官方最为推荐的一种仿真器，支持旋翼、固定翼、倾转、小车等，是所有仿真器里支持平台最多的，也能支持多个无人机的仿真。

## Gazebo仿真是如何进行的？

![enter image description here](https://dev.px4.io/assets/simulation/px4_simulator_messages.png)

上一张官方图，Flight stack代表飞控即PX4，Simulator代表仿真器（如Gazebo）。所有仿真器与PX4的通讯都是通过MAVLink消息来进行的，SITL使用simulator模块中的[simulator_mavlink.cpp](https://github.com/PX4/Firmware/blob/master/src/modules/simulator/simulator_mavlink.cpp)来处理这些消息，而HITL是使用mavlink模块中的[mavlink_receiver.cpp](https://github.com/PX4/Firmware/blob/master/src/modules/mavlink/mavlink_receiver.cpp)来处理这些消息。梳理一下这里的消息流向：

  1. **PX4到仿真器**。PX4给仿真器只会发送一个[HIL_ACTUATOR_CONTROLS](https://mavlink.io/en/messages/common.html#HIL_ACTUATOR_CONTROLS)的MAVLink消息，熟悉PX4的应该知道这个对应的uORB消息是[actuator_outputs.msg](https://github.com/PX4/Firmware/blob/master/msg/actuator_controls.msg)，也就是姿态控制器最后的输出控制量。这里也就意味着，混控是在仿真器中进行的，仿真器中也包含电机的模型。
  2. **仿真器到PX4**。仿真器的作用就是模拟真实飞行，即模拟计算出真实飞行时的传感器状态，包括GPS，IMU等，将这些信息发送给飞控后，再由飞控中的估计模块计算出飞机状态量。
  3. **外部到PX4**。这里的外部就比如地面站QGC（可以外接遥控器），Mavros，Dronecode SDK等，这里也就可以模拟我们平时控制飞机的方式。

 下面这张图更清楚的表示出了PX4与各个部分之间的关系。仿真器包含了传感器和执行机构的模型，负责产生传感器的原始数据和执行最后的底层控制指令；Offboard API及QGC负责发送传输上层指令（位置期望点、速度期望值等）并且监控飞机状态；PX4固件本身则运行控制及估计模块（即飞控核心算法）。

更多内容，请购买Prometheus在线课程学习！

## prometheus_gazebo功能包

| 目录                         | 功能               |
| :--------------------------- | ------------------ |
| gazebo_simulator/amov_models | 特定模型文件       |
| gazebo_simulator/models      | 通用模型文件       |
| gazebo_simulator/worlds      | 地图文件           |
| gazebo_simulator/cpp_nodes   | 辅助的cpp节点      |
| gazebo_simulator/py_nodes    | 辅助的python节点   |
| gazebo_simulator/launch_xxxx | 各类启动文件       |
| gazebo_simulator/config      | 仿真相关的配置文件 |



## 仿真功能启动说明

注：

- 未提及到的launch文件功能正在开发中，可能无法稳定运行
- **开发建议**：阅读gazebo文件及其所指向的源文件（大部分代码都有注释）！
- 部分参数在launch文件中可直接修改，部分参数需要修改对应的config文件

##### launch_basic文件夹

此文件夹中存放基本或通用的launch文件

- 最基本的仿真启动文件，大部分功能均依赖此launch文件
- 必须成功运行，基本所有功能都会调用该文件

``` 
    roslaunch prometheus_gazebo sitl.launch	
```

##### launch_control文件夹

此文件夹中存放与控制相关的launch文件,如位置环控制

- px4_sender控制测试脚本

- 上手难度：★

- 建议熟练使用！！！

  ```c
  roslaunch prometheus_gazebo sitl_control.launch	
  ```

- px4_pos_controller控制测试脚本

- 上手难度：★★

  ``` c
  roslaunch prometheus_gazebo sitl_pos_control.launch
  ```

- 航点追踪脚本

- 上手难度：★

  ``` c
  roslaunch prometheus_gazebo sitl_waypoint_tracking.launch
  ```

##### launch_swarm文件夹

此文件夹中存放与编队控制相关的launch文件

- 安装必备依赖项

sudo apt install xmlstarlet

- 多无人机编队飞行(可实现切换阵型,编队飞行等)

- 上手难度：★★

  ```c
  roslaunch prometheus_gazebo sitl_swarm_control_3uav.launch
  roslaunch prometheus_gazebo sitl_swarm_control_5uav.launch
  ```

- 多无人机无人车混合编队飞行(需要安装turtlebot功能包)

- 注：该功能处于开发测试阶段,目前仅可以实现简单移动（无人车与无人机无信息交互）

- 上手难度：★★

  ``` c
  roslaunch prometheus_gazebo sitl_swarm_5uav_4ugv.launch
  ```

- 集群仿真支持激光雷达传感器

- 上手难度：★

  ```
  roslaunch prometheus_gazebo sitl_swarm_control_3uav_with_laser.launch
  ```



##### launch_detection文件夹

此文件夹中存放与目标检测相关的launch文件,如自主降落等

- 自主降落(静止目标与移动目标)

  ```c
  roslaunch prometheus_gazebo sitl_landing_static_target.launch
  roslaunch prometheus_gazebo sitl_landing_moving_target.launch
  运动目标降落,需要在飞机起飞后运行
  rosrun prometheus_gazebo move_landing_pad.py
  ```

- 数字识别

  ``` c
  roslaunch prometheus_gazebo sitl_number_detection.launch
  ```

- 颜色识别与根据颜色巡线

  ``` c
  roslaunch prometheus_gazebo sitl_color_line_following.launch
  ```

- 圆形识别与圆形穿越

  ``` c
  roslaunch prometheus_gazebo sitl_circle_crossing.launch
  ```

- KCF框选追踪

  ``` c
  roslaunch prometheus_gazebo sitl_kcf_detection.launch
  ```

- Aruco码检测

  ``` c
  roslaunch prometheus_gazebo sitl_aruco_detection.launch
  ```

- 云台相关仿真，上手难度：★

  ```
  ## 与其他仿真不同，云台相关仿真使用typhoon_h480模型
  ## 云台基本控制测试
  roslaunch prometheus_gazebo sitl_gimbal_control.launch
  ## 云台示例程序1：刷锅
  roslaunch prometheus_gazebo sitl_gimbal_circle.launch
  ## 云台示例程序2：目标追踪（无视觉信息反馈，使用目标真值进行控制）
  roslaunch prometheus_gazebo sitl_gimbal_tracking_no_vision.launch
  ## 云台示例程序3：目标追踪（有视觉信息反馈，使用目标真值进行控制）
  roslaunch prometheus_gazebo sitl_gimbal_tracking.launch
  ```

##### launch_planning文件夹

此文件夹中存放与路径规划相关的launch文件

- 局部规划 - APF方法

  ```c
  APF方法使用2d激光雷达
  roslaunch prometheus_gazebo sitl_apf_2dlidar.launch
  APF方法使用rgbd相机（有些小问题，正在解决中）
  roslaunch prometheus_gazebo sitl_apf_rgbd.launch
  ```
  
- 局部规划 - VFH方法(有bug，不推荐使用)

  ```c
  VFH方法使用2d激光雷达
  roslaunch prometheus_gazebo sitl_vfh_2dlidar.launch
  ```
  
- 全局规划 - Astar方法

  ``` c
  Astar方法使用3d激光雷达
  roslaunch prometheus_gazebo sitl_astar_3dlidar.launch
  Astar方法使用2d激光雷达(建议，比较贴合实际)
  roslaunch prometheus_gazebo sitl_astar_2dlidar.launch
  Astar方法使用rgbd相机（有些小问题，正在解决中）
  roslaunch prometheus_gazebo sitl_astar_rgbd.launch
  ```

- 全局规划 - 混合Astar方法

  ``` c
  混合Astar方法使用3d激光雷达
  roslaunch prometheus_gazebo sitl_astar_3Dlidar.launch
  混合Astar方法使用2d激光雷达(建议，比较贴合实际)
  roslaunch prometheus_gazebo sitl_astar_hokuyo.launch
  ```

  

- 轨迹规划 - fastplanner

##### launch_slam文件夹

- cartographer slam(需要安装cartographer 功能包)

  ``` c
  roslaunch prometheus_gazebo sitl_cartorgrapher_rplidar.launch
  ```

- octomap建图

  ``` c
  roslaunch prometheus_gazebo sitl_octomap.launch
  ```

- rtabmap建图

  ``` c
  roslaunch prometheus_gazebo sitl_rtabmap.launch
  ```

##### launch_formation文件夹

此文件夹中存放无人机集群相关功能launch文件，已在真机上实现，并提供仿真。

- 多无人机仿真环境运行

  ```c
  roslaunch prometheus_gazebo sitl_formation_4uav.launch
  roslaunch prometheus_gazebo sitl_formation_5uav.launch
  ```

- 无人机集群仿真启动脚本（启动脚本位于/Prometheus/gazebo_simulator/sh文件夹下）

  ```c
  sitl_formation.sh: 无人机集群控制功能
  sitl_formation_square.sh: 四机正方形绕圈飞行demo
  ```
