# Intel CPU目标检测Yolov5-OpenVINO

## 一、安装OpenVINO

> 官网教程：`https://docs.openvinotoolkit.org/latest/openvino_docs_install_guides_installing_openvino_linux.html`

#### 1. 下载安装包

地址：

`https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit/download.html?operatingsystem=linux&distributions=webdownload&version=2021%203%20(latest)&options=offline`

![image-20210402001238180](http://jario.ren/images/2104/image-20210402001238180.png)

#### 2. 如果之前安装过openvino，重命名或删除以下文件：

```shell
~/inference_engine_samples_build
~/openvino_models
```

#### 3. 打开终端，解压安装包并进入解压路径

```shell
cd ~/Downloads/
tar -xvzf l_openvino_toolkit_p_<version>.tgz
cd l_openvino_toolkit_p_<version>
```

#### 4. 安装OpenVINO

```shell
sudo ./install_GUI.sh
```

#### 5. 安装软件依赖

```shell
cd /opt/intel/openvino_2021/install_dependencies
sudo -E ./install_openvino_dependencies.sh
```

#### 6. 配置模型优化器

```shell
cd /opt/intel/openvino_2021/deployment_tools/model_optimizer/install_prerequisites
sudo ./install_prerequisites.sh
```

> 如果下载很慢，可以修改`~/.pip/pip.conf`，转到国内源
>
> ```
> [global]
> index-url = http://mirrors.aliyun.com/pypi/simple/
> [install]
> trusted-host = mirrors.aliyun.com
> ```

## 二、配置Yolov5，运行演示程序

#### 1. 下载Prometheus子模块Yolov5，并配置

```shell
sudo apt install python3-pip
cd <path to Prometheus>/
./Scripts/install_detection_yolov5openvino.sh
```

#### 2. 下载模型权重或<u>训练自己的模型</u>

以官方权重为例

```shell
cd <path to Prometheus>/Modules/object_detection_yolov5openvino/weights
wget https://github.com/ultralytics/yolov5/releases/download/v3.0/yolov5s.pt
```

#### 3. 将.pt权重文件转换为.onnx文件

运行命令：

```shell
cd <path to Prometheus>/Modules/object_detection_yolov5openvino
python3 models/export.py --weights weights/yolov5s.pt --img 384 --batch 1
```

#### 4. 将.onnx文件转换为IR文件

```shell
cd <path to Prometheus>/Modules/object_detection_yolov5openvino
python3 /opt/intel/openvino_2021/deployment_tools/model_optimizer/mo.py  --input_model weights/yolov5s.onnx --model_name weights/yolov5s -s 255 --reverse_input_channels --output Conv_487,Conv_471,Conv_455
```

#### 5. 运行演示程序

```shell
cd <path to Prometheus>/
./Scripts/start_yolov5openvino_server.sh
# Ctrl+t 打开一个新的命令行页面，并运行：
roslaunch prometheus_detection yolov5_intel_openvino.launch
```

运行结果如下：

![image-20210403230951069](http://jario.ren/images/2104/image-20210403230951069.png)

#### 6. 输入ROS-Launch参数

以`<path to Prometheus>/Modules/object_detection/launch/yolov5_intel_openvino.launch`为例：

```yaml
<launch>
    <node pkg="prometheus_detection" type="yolov5_openvino_client.py" name="yolov5_openvino_client" output="screen">
        <param name="output_topic" value="/prometheus/object_detection/yolov5_openvino_det"/>
        <param name="camera_parameters" type="string" value="$(find prometheus_detection)/shell/calib_webcam_640x480.yaml" />
        <param name="object_names_txt" value="coco"/>
    </node>
</launch>
```

其中：

- **output_topic**：检测结果输出话题（消息类型：`MultiDetectionInfo.msg`）
- **camera_parameters**：相机参数文件（为了估计视线角误差、目标位置）
- **object_names_txt**：目标类别描述`txt`问题（具体见：`<path to Prometheus>/Modules/object_detection/py_nodes/yolov5_openvion_client/class_desc/coco.txt`）

#### 7. 输出ROS话题解析

默认输出话题，消息类型：

```yaml
##`MultiDetectionInfo.msg`
Header header
## 检测到的目标数量
int32 num_objs
## 每个目标的检测结果
DetectionInfo[] detection_infos
```

```yaml
##`DetectionInfo.msg`
## 是否检测到目标
bool detected
## 目标类别名称
string object_name
## 类别ID
int32 category
## 0表示相机坐标系, 1表示机体坐标系, 2表示惯性坐标系
int32 frame
## 目标位置[相机系下：右方x为正，下方y为正，前方z为正]
float32[3] position
## 目标姿态-欧拉角-(z,y,x)
float32[3] attitude
## 目标姿态-四元数-(qx,qy,qz,qw)
float32[4] attitude_q
## 视线角度[相机系下：右方x角度为正，下方y角度为正]
float32[2] sight_angle
## 偏航角误差
float32 yaw_error
```

注意：默认情况下**每个目标**仅有`detected`, `object_name`, `category`, `frame`, `sight_angle`的输出。

**如果想输出**`position`，需要在类别描述文件（如`<path to Prometheus>/Modules/object_detection/py_nodes/yolov5_openvion_client/class_desc/coco.txt`）中填写目标的高度与宽度（单位：`m`）。

![image-20210403231019265](http://jario.ren/images/2104/image-20210403231019265.png)

> 如上图，以人（person）为例，设置宽度`0.5m`，高度`1.8m`

**然后**，需要修改源代码，这里以**高度**估计人距离摄像机的距离，并以此估计`position`。

源代码位置：`<path to Prometheus>/Modules/object_detection/py_nodes/yolov5_openvion_client/yolov5_openvion_client.py`，（`112-114`行）

![image-20210403231510904](http://jario.ren/images/2104/image-20210403231510904.png)

> `cls==0`用来判断是否为类别—person，`cls_hs[cls]`用来读取目标高度（读到的数就是我们写在`coco.txt`里的`1.8m`），`camera_matrix[1][1]`为垂直方向像素焦距（由相机标定参数文件决定），`h`物体的像素高度（为实时检测结果，并被归一化到0-1）

#### 附：目标位置测量原理

![image-20210404002310773](http://jario.ren/images/2104/image-20210404002310773.png)

## 三、训练自己的yolov5模型并部署

未完待续...