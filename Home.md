### ESP32_CAMERA_QR使用教程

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

4.打开工程文件app_main.c，修改CAMERA_FRAME_SIZE，CAMERA_FRAME_SIZE格式（默认配置JPEG格式）



5.


