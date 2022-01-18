<img src="https://z3.ax1x.com/2021/05/05/gKVnHJ.png" alt="prometheus logo" align="right" height="70" />

## **欢迎使用Prometheus项目！**

#### 使用前必读

- Prometheus项目支持**SITL软件在环仿真**及**机载飞行实验**，目前只**开源全部仿真代码**及**基础机载飞行代码**。
- **全部机载飞行实验代码与支持文档**需购买Prometheus配套整机，项目定制或无人机定制请联系阿木实验室。
- 如何上手Prometheus项目？
  - C语言基础（大部分程序为C语言，部分模块有少量C++和python的语法）
  - PX4飞控代码可不掌握，但需要掌握基本概念及基本操作。
  - ROS基础，请自学ROS官网教程，学会如何订阅发布话题即可。

- 代码及文档使用过程中，发现bug或者任何问题，请在issue区提问！

#### WIKI目录

- **入门（必读）**
  - [安装及编译](https://github.com/amov-lab/Prometheus/wiki/安装及编译)
  - [仿真环境配置](https://github.com/amov-lab/Prometheus/wiki/仿真环境配置)
  - [Promehteus仿真功能](https://github.com/amov-lab/Prometheus/wiki/Promehteus仿真功能)
  - [Q&A汇总](https://github.com/amov-lab/Prometheus/wiki/Q&A汇总)
  - [Prometheus交流群答疑精选](https://github.com/amov-lab/Prometheus/wiki/Prometheus交流群答疑精选)
- 真实飞行教程
  - [飞行实验教程](https://github.com/amov-lab/Prometheus/wiki/飞行实验教程)
  - [激光雷达配置](https://github.com/amov-lab/Prometheus/wiki/Trouble-Shoot)
  - [ROS多机及SSH教程](https://github.com/amov-lab/Prometheus/wiki/ROS多机及SSH教程)
- Demo学习 - 控制模块
  - [位置环控制器二次开发](https://github.com/amov-lab/Prometheus/wiki/位置环控制器二次开发)
  - [编队飞行](https://github.com/amov-lab/Prometheus/wiki/编队飞行)
- Demo学习 - 规划模块
  
  - [使用APF进行局部路径规划](https://github.com/amov-lab/Prometheus/wiki/使用APF进行局部路径规划)
  - [使用VFH进行局部路径规划](https://github.com/amov-lab/Prometheus/wiki/使用VFH进行局部路径规划)
  - [使用Astar进行全局路径规划](https://github.com/amov-lab/Prometheus/wiki/使用Astar进行全局路径规划)
  - [使用FastPlanner进行轨迹优化](https://github.com/amov-lab/Prometheus/wiki/使用FastPlanner进行轨迹优化)
- Demo学习 - 目标检测模块
  
  - [数字识别](https://github.com/amov-lab/Prometheus/wiki/数字识别)
  - [框选识别KCF](https://github.com/amov-lab/Prometheus/wiki/框选识别KCF)
  - [二维码检测](https://github.com/amov-lab/Prometheus/wiki/二维码检测)
  - [自主降落](https://github.com/amov-lab/Prometheus/wiki/自主降落)
  - [圆形穿越](https://github.com/amov-lab/Prometheus/wiki/圆形穿越)
  - [颜色识别及巡线](https://github.com/amov-lab/Prometheus/wiki/颜色识别及巡线)
  - [Yolov3/v4通用目标检测](https://github.com/amov-lab/Prometheus/wiki/YOLO通用目标检测)
  - [Yolov5-OpenVINO目标检测（Intel-NUC平台）](https://github.com/amov-lab/Prometheus/wiki/Yolov5-OpenVINO目标检测（Intel-NUC平台）) 
  - [Yolov5-TensorTR目标检测与点击跟踪（Nvidia-TX2/NX平台）](https://github.com/amov-lab/Prometheus/wiki/Prometheus目标检测Yolov5-TensorTR与点击跟踪)
  - [Yolov5-TensorTR多目标跟踪（Nvidia-TX2/NX平台）](https://github.com/amov-lab/Prometheus/wiki/Prometheus目标检测Yolov5-TensorTR多目标跟踪)
  - [ROS图像RTMP协议推流到地面站，CPU编解码](https://github.com/amov-lab/Prometheus/wiki/将检测结果(ROS图像)推流到地面站)
  - [ROS图像RTSP协议推流到地面站，Nvidia TX2与NX平台，低延时](https://github.com/amov-lab/Prometheus/wiki/ROS图像RTSP协议推流到地面站)
  - [单例(One-Shot)目标检测](https://github.com/amov-lab/Prometheus/wiki/单例(One-Shot)目标检测)
  - [带方向目标分割](https://github.com/amov-lab/Prometheus/wiki/Prometheus带方向目标分割)

- Demo学习 - SLAM模块
  
  - [RTAB-Map建图](https://github.com/amov-lab/Prometheus/wiki/RTAB-Map建图)
  - [Octomap建图](https://github.com/amov-lab/Prometheus/wiki/Octomap建图)
  - [D435i+T265建图](https://github.com/amov-lab/Prometheus/wiki/D435i+T265建图)
  - [VSLAM之maplab编译运行](https://github.com/amov-lab/Prometheus/wiki/VSLAM之maplab编译运行)
  - [VSLAM之相机标定篇](https://github.com/amov-lab/Prometheus/wiki/VSLAM之相机标定篇)

- 其他

  - [开发成员介绍](https://github.com/amov-lab/Prometheus/wiki/开发成员介绍)
  - [ROS常见指令](https://github.com/amov-lab/Prometheus/wiki/%E5%B8%B8%E8%A7%81ROS%E6%8C%87%E4%BB%A4)
  - [ubuntu系统软件推荐](https://github.com/amov-lab/Prometheus/wiki/ubuntu系统软件推荐)
  - [Trouble-Shoot](https://github.com/amov-lab/Prometheus/wiki/Trouble-Shoot)
  - [科学上网指引](https://github.com/amov-lab/Prometheus/wiki/%E5%85%B3%E4%BA%8EGithub%E4%BB%A5%E5%8F%8A%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91%E7%9B%B8%E5%85%B3%E6%8C%87%E5%BC%95)



