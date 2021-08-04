## Q&A汇总

Q：如何解决切换双系统时，时间不一致的问题？

A：

打开Ubuntu系统，打开终端，依次输入：
安装“ntpdate”：

```
sudo apt-get install ntpdate
```

连接“time.windows.com”：

```
sudo ntpdate time.windows.com
```

然后，再输入下面的命令，更新硬件：

```
sudo hwclock --localtime --systohc
```



其他解决方法参考链接：https://blog.csdn.net/weixin_42042056/article/details/104438687

### detection模块编译问题（默认安装了Opencv4时）

报错如下：

```
CMake Error at /opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake:113 (message):
  Project 'cv_bridge' specifies '/usr/include/opencv' as an include dir,
  which is not found.  It does neither exist as an absolute directory nor in
  '${{prefix}}//usr/include/opencv'.  Check the issue tracker
  'https://github.com/ros-perception/vision_opencv/issues' and consider
  creating a ticket if the problem has not been reported yet.
Call Stack (most recent call first):
  /opt/ros/melodic/share/catkin/cmake/catkinConfig.cmake:76 (find_package)
  CMakeLists.txt:51 (find_package)
```

重新安装opencv3.3.1

- 下载opencv-3.3.1.zip

http://jario.ren/upload/opencv-3.3.1.zip

- 下载opencv_contrib-3.3.1.zip

http://jario.ren/upload/opencv_contrib-3.3.1.zip

将两个zip文件在同一文件夹下解压，然后运行

```
cd opencv-3.3.1
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D WITH_CUDA=OFF -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.3.1/modules ..
make -j8
sudo make install
```

打开ros中的cmake文件

```
sudo gedit /opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake
```

修改96行，`/usr/include/opencv`->`/usr/local/include/opencv`

```
  set(_include_dirs "include;/usr/include;/usr/local/include/opencv")  # line 96
```

然后重新编译detection模块

```
cd <path to prometheus>
sudo rm -r build
sudo rm -r devel
./compile_detection.sh
```
**Q：** 有大佬会用英伟达的板子收can口的消息吗

**A：** 我玩过can和485，不过是在stm32上不是在英伟达上，可以通过一个分析仪can转usb插到英伟达上，然后把他当成串口用就好了
![在这里插入图片描述](https://img-blog.csdnimg.cn/e2718279a28c4143a7955516f03eed24.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L01ha2VyX3BhY2U=,size_16,color_FFFFFF,t_70)
**A：**  我是这样用的，大概看看can协议（一张表），我是找到要用的can盒的官网，下载官方的ros功能包和demo，照着demo改一改，能通信，能控制vcu了就直接用了。感觉好像不用这么麻烦的学一遍。


----

**Q：**  兄弟们，碰到个问题，我把一个cpp改坏了，然后我把原来的代码粘贴回去之后又编译了，source了，可是机器人的行为还是跟我改坏的那个文件里写的一样，这是啥问题呀


**A：**   中间文件，删了。 rosclean
**Q：**   直接在终端敲rosclean？
**A：**    可能删一下build，重新编译一遍？
**A：**    正常来说应该是build会被覆盖吧如果编译的话,干就完了，多试试

----

**Q：**  在编译px4的时候遇到了这个问题，查了一些资料，有卸载重新安装gazebo，也有在.bashrc中export这个路径，但是都不能解决。有没有大佬知道该怎么解决呀
![在这里插入图片描述](https://img-blog.csdnimg.cn/635989981ac246e2ad7e4085f99a4380.jpg#pic_center)

**A：**   我也遇到过。你的gazebo版本是多少吖
**A：**    .bashrc需要export一下sdf的路径，搜一下csdn有挺多的
**A：**   是gazebo9的
**A：**   我也加了一下，最开始也不太行，后来又试了好多，也不知道是给sdf加权限还是又安装了什么就突然又好了