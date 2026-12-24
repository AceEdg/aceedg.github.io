---
title:  华为畅享20 Pro刷GSI
date:  2026-12-24 17:36:00 +0800
tags:  [Huawei,Huawei enjoy20Pro,华为畅享20Pro, 刷机, root]
description: Huawei Enjoy20Pro华为畅享20pro刷Gsi
image: "/huaweienjoy20pro/01.jpg"
---
> 作者：AceEdg ｜ 时间：30分钟前 ｜ 机型：iPhone 15

文件：#**[天翼](https://cloud.189.cn/t/EJ7VZzFvUrmy)提取码:0dqq**
      #**[移动](https://yun.139.com/shareweb/#/w/i/2zwSpELmnvm93)提取码:cj9e**

首先设备必须解BL锁，这是一切的根本  
不会解酷安上有教程  
首先我们需要先查看这个手机的treble支持情况

![](/huaweienjoy20pro/02.jpg)

trebleinfo

接下来就要重启到fastbootd模式

![](/huaweienjoy20pro/03.jpg)

fastbootd

“不要进入到bootloader，因为因为没法刷逻辑分区”

![](/huaweienjoy20pro/04.jpg)

电脑操作

“由于华为的system镜像原厂很小这台手机要刷的镜像，一般来说都是不能超过2.3G，所以需要删除一些逻辑分区。”  
1.删除逻辑分区cust（当然如果你能找到更小的 镜像，也可以不用删）  
fastboot delete-logical-partition cust  
2.刷入system镜像  
fastboot flash system C:\\ArrowOS-12.1-arm 64_bvN-Unofficial.img  
3.重启到bootloader  
fastboot reboot bootloader

![](/huaweienjoy20pro/05.jpg)

4.格式化userdata  
fastboot -w  
5.fastboot reboot

![](/huaweienjoy20pro/06.jpg)

![](/huaweienjoy20pro/07.jpg)

![](/huaweienjoy20pro/08.jpg)

如果发现屏幕过暗，之后安装Root管理器这里安装的是Apatch

![](/huaweienjoy20pro/09.jpg)

之后安装亮度修复模块

![](/huaweienjoy20pro/10.jpg)
