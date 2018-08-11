### ESP32_CAMERA_QR使用教程
前期准备

1.串口工具

2.杜邦线

下载准备：
请按照下面图片接线
![](https://raw.githubusercontent.com/donny681/other/master/ESP32CAM/cam_uart.jpg)

## 1.搭建esp32开发环境

自己搭建环境：https://esp-idf.readthedocs.io/zh_CN/latest/get-started/index.html

现成虚拟机下载地址：http://wiki.ai-thinker.com/esp32/lubuntu


## 2.下载工程

下载代码：git clone https://github.com/donny681/ESP32_CAMERA_QR.git

下载子模块：git submodule update --init

## 3.修改工程参数

在终端输入“make menuconfig”，配置WiFi和摄像头参数

![](https://github.com/donny681/other/blob/master/ESP32CAM/makemenuconfig.PNG)

![](https://github.com/donny681/other/blob/master/ESP32CAM/pin.PNG)

4.打开工程文件app_main.c，修改CAMERA_FRAME_SIZE，CAMERA_FRAME_SIZE（照片大小）宏定义（默认配置JPEG格式）

5.在终端输入“make flash monitor”，编译工程，并且烧录。
![](https://github.com/donny681/other/blob/master/ESP32CAM/make%20monitor.PNG)

6.查看串口信息，或者模组ip信息，然后输入http://模组ip地址+"/jpg"即可获取图像，请确保电脑，模组在同一个局域网下。

例如本例子模组获取地址是192.168.40.137，在浏览器中输入“http://192.168.40.137/jpg”，即可收到图像信息
