# 烧录linux image

1. 在SD卡中烧录openwrt镜像

        linux平台使用dd
        windows平台使用Win32 Disk Imager

2. 把SD卡插入galileo板启动

# 编译app
1. 下载编译工具

        download...

2. 下载代码

        git clone https://github.com/SmartFarm2015/libsensor.git

3. 编译， 结果在smartfarm目录下

        cd libsensor
        ./build.sh

4. copy file 
        
        cd ./smartfarm
        scp smartfarm root@192.168.1.118:/root/bin
        scp smartfarm.json root@192.168.1.118:/root/bin


# 运行
1. 在网站中添加设备ID，然后把设备ID写到配置文件中。

        http://www.easyiot.com.cn/cloud/devices.html
        /etc/iotsysm/iotsysm.conf

2. 启动iotsystem agent（默认开机自启动）

        /etc/init.d/iotsysm

3. 创建文件/root/run_smartfarm.sh

        #!/bin/sh
        
        sleep 30
        wpa_supplicant -d -B -i wlan0 -c /etc/wpa.conf -D nl80211
        udhcpc -i wlan0
        echo "nameserver 192.168.1.1" > /etc/resolv.conf
        
        cd /root/bin/
        ./smartfarm

4. 运行

        chomd a+x ./run_smartfarm.sh

5. 设置为自启动，在/etc/rc.local中添加

        sh /root/run_smartfarm.sh
   