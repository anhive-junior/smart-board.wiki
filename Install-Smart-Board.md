# Smart-board 설치하기

Smart-board 프로그램을 설치하기 전에 라즈비안 OS 설치하기 과정을 거치셔야합니다.

- [라즈비안 OS 설치](https://github.com/anhive-junior/smart-board/wiki/%EB%9D%BC%EC%A6%88%EB%B9%84%EC%95%88-OS-%EC%84%A4%EC%B9%98)

# 1. 라즈베리파이 설정
## 1.1. 라즈베리파이 로그인
```
#default login ID & password
#ID:pi
#password: raspberry
# 비밀번호는 보안상 입력내용이 화면에 표시되지 않습니다. 
#end of script
```

## 1.2. 라즈베리파이 설정

- pi 계정 비밀번호 변경
- hostname 변경 ( 개인 영문 이니셜 사용 : a-z, A-Z, -(dash), _(underbar)만 사용가능)
- *hostname은 무선공유기 이름을 결정함으로 개인 이니셜을 사용합니다.
- local time 적용 ( Asia / Seoul )
- Interface 사용 ( SSH, VNC, Serial 활성화 )

```
##### be smart
#set personalization
sudo raspi-config
#end of script
```

## 1.3. 스크린 테두리 없애기 및 GUI 설정

- 모니터의 전체화면을 사용할 수 있도록 환경정보를 수정합니다.
- 라즈비안 버스터 버전 이후, HDMI가 연결되지 않은 상태에서는 GUI 환경이 기본적으로 동작하지 않습니다. hdmi 설정을 통해서 라즈베리파이가 동작하고 있는 상태에서 무조건적으로 GUI 환경이 동작하게하는 작업입니다. 

```
# remove frame of display
sudo sed -i.old 's/#disable_overscan=1/disable_overscan=1/g' /boot/config.txt
grep disable_overscan /boot/config.txt

# HDMI hotplugin configuration
sudo sed -i.old 's/#hdmi_force_hotplug=1/hdmi_force_hotplug=1/g' /boot/config.txt
sudo sed -i.old 's/#hdmi_drive=2/hdmi_drive=2/g' /boot/config.txt
sudo sed -i.old 's/#hdmi_group=1/hdmi_group=0/g' /boot/config.txt
#end of script
```

## 1.4. USB 마운트 설정

```
SS="KERNEL!=\"sd[a-z][0-9]\", GOTO=\"media_by_label_auto_mount_end\"  
# Import FS infos  
IMPORT{program}=\"/sbin/blkid -o udev -p %N\"  
# Get a label if present, otherwise specify one  
ENV{ID_FS_LABEL}!=\"\", ENV{dir_name}=\"pi/%E{ID_FS_LABEL}\"  
ENV{ID_FS_LABEL}==\"\", ENV{dir_name}=\"usbhd-%k\"  
# Global mount options  
ACTION==\"add\", ENV{mount_options}=\"relatime\"
# Filesystem-specific mount options  
ACTION==\"add\", ENV{ID_FS_TYPE}==\"vfat|ntfs\", ENV{mount_options}=\"\$env{mount_options},utf8,gid=100,umask=000\"
# Mount the device  
ACTION==\"add\", RUN+=\"/bin/mkdir -p /media/%E{dir_name}\", RUN+=\"/bin/mount -o \$env{mount_options} /dev/%k /media/%E{dir_name}\"
# Clean up after removal  
ACTION==\"remove\", ENV{dir_name}!=\"\", RUN+=\"/bin/umount -l /media/%E{dir_name}\", RUN+=\"/bin/rmdir /media/%E{dir_name}\"
# Exit  
LABEL=\"media_by_label_auto_mount_end\"
"
echo "$SS" > a.aa 
sudo sh -c "cat a.aa >> /etc/udev/rules.d/11-media-by-label-auto-mount.rules"
rm a.aa
 
sudo udevadm control --reload-rules

## raspberry pi pcmanfm automount modify
sed -i s/mount_on_startup=1/mount_on_startup=0/g ~/.config/pcmanfm/LXDE-pi/pcmanfm.conf
sed -i s/mount_removable=1/mount_removable=0/g ~/.config/pcmanfm/LXDE-pi/pcmanfm.conf
```
## 1.5. wpa_supplicant.conf 권한 설정

```
sudo chmod o+w /etc/wpa_supplicant/wpa_supplicant.conf
```
## 2. WIFI 연결하기

```
# 밑에 명령어를 입력하여 Wi-Fi를 연결합니다.
# $ sudo raspi-config
```

> WI-FI 국가코드는 GB [Britian UK] 를 선택해주시길 바랍니다.

![2. Network Options 선택](https://user-images.githubusercontent.com/36920367/58378509-0a0c1580-7fd0-11e9-96ec-1761bfe96504.png)

![N2 Wi-fi](https://user-images.githubusercontent.com/36920367/58378578-3a07e880-7fd1-11e9-881d-7276864670d9.png)

![SSID 입력](https://user-images.githubusercontent.com/36920367/58378614-c0bcc580-7fd1-11e9-8d37-9505df472ef4.png)

![패스워드 입력](https://user-images.githubusercontent.com/36920367/58378630-f9f53580-7fd1-11e9-909e-6944d6d2eb9f.png)

```
# 입력 후 wi-fi가 잡히는지 확인하기
# $ ifconfig
```

![image](https://user-images.githubusercontent.com/36920367/58378640-2b6e0100-7fd2-11e9-8b3a-8d501e73c8ea.png)

정상적으로 wlan0에서 아이피가 올라오는지 확인.

# 3. Raspbian 아카이브 서버 설정

## 3.1. KAIST 아카이브 서버로 변경

- 라즈베리파이 자료는 영국에 있고, 이를 한국에서 이용하려면 속도가 낮습니다. 최근에는 harukasan 라즈비안 아카이브 서버가 국내에서 자료를 업데이트할 떄 서버로 자동으로 연결이 되어서 서비스를 받을 수 있습니다. 만약 harukasan 서버가 느리다면 해당 스크립트에서 kaist 서버로 변경하고 사용하시길 바랍니다.

```
##### be smart
 
module=$(head -n 1 /etc/apt/sources.list | awk '{print $3}')
echo "deb http://ftp.kaist.ac.kr/raspbian/raspbian/ $module main contrib non-free rpi" > /run/shm/s.d
cat /run/shm/s.d
if [ -e /etc/apt/sources.list.org ]
then
	sudo cp /etc/apt/sources.list.org /etc/apt/sources.list 
else
  	sudo cp /etc/apt/sources.list /etc/apt/sources.list.org
fi
 
sudo sh -c "sed -i 's/deb http/#deb http/g' /etc/apt/sources.list"
sudo sh -c "cat /run/shm/s.d /etc/apt/sources.list > /etc/apt/sources.list.net"
cat /etc/apt/sources.list.net
sudo sh -c "cat /run/shm/s.d /etc/apt/sources.list > /etc/apt/sources.list.net"
sudo mv /etc/apt/sources.list.net /etc/apt/sources.list
 
echo "===================="
cat /etc/apt/sources.list
# end of script
```

## 3.2. 최신 패키지 아카이브 정보 갱신

- 설치 자료를 변경된 서버로부터 참조할 수 있도록 정보를 업데이트 합니다.

```
# change archive information
 
sudo apt update
# sudo apt -y upgrade
sudo apt clean
#notice 3 "RASPBIN updated"
#sudo reboot

# end of script
```

# 4. (옵션) Samba 설치하기 : 파일을 PC와 공유하기

- [삼바 설치하기](https://github.com/anhive-junior/smart-board/wiki/Samba%20%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)

# 5. APACHE : 웹 서버 설치하기

- 웹 브라우저에서 라즈베리파이에 접속할 수 있는 환경을 제공합니다.

## 5.1. 웹 서버 설치

- 웹 서버에 여러 사람이 동시에 라즈베리파이를 사용할 수 있도록 합니다.

```
##### be smart
# start web
# confirm_to_continue "step.5 to install web server(APACHE)"

sudo apt -y install apache2
# end of script
```

## 5.2. 웹 개발 및 서비스 환경 설정

- 라즈베리파이 웹 서버 환경을 통일합니다.
- 일반 사람들도 쉽게 프로그램 개발하고 테스트 할 수 있도록 사용자 환경을 변경합니다.

```
sudo sed -i 's/DocumentRoot \/var\/www\/html/DocumentRoot \/var\/www/' /etc/apache2/sites-enabled/000-default.conf
grep 'DocumentRoot \/var\/www' /etc/apache2/sites-enabled/000-default.conf
 
# share contents between www-data and pi
sudo usermod -a -G www-data pi && id pi
sudo usermod -a -G pi www-data && id www-data
 
#control for display power on/off
sudo usermod -a -G video www-data && id www-data
 
# end of script
```

## 5.3. PHP : 어플리케이션 서버 설치

- 사용자에 맞춰서 자료를 제공할 수 있도록 웹 서버 환경을 보완합니다.

```
# set php server
# sudo apt -y install php5 libapache2-mod-php5 php5-mcrypt php5-gd
sudo apt -y install php libapache2-mod-php php-mcrypt php-gd
# end of script
```

## 5.4. PHP 서버 운영 환경 설정 (대용량 비디오 수용)

```
#set for file transfer bigger then 2M
phpini=$(find /etc/php/*/apache2 -name php.ini)
sudo sed -i 's/post_max_size = .M/post_max_size = 2G/' $phpini
grep "post_max_size =" $phpini
sudo sed -i 's/upload_max_filesize = .M/upload_max_filesize = 2G/' $phpini
grep "upload_max_filesize =" $phpini
# end of script
```

# 6. 멀티미디어 응용 프로그램 설치

## 6.1. 패키지 설치

- 슬라이드 쇼 응용 프로그램 : feh
- 비디오 플레이어 : omxplayer

```
##### be smart
#confirm_to_continue "step.6 to install multimedia application(FEH)"
 
sudo apt -y install feh omxplayer
# end of script
```

## 6.2. 프로그램 실행 숏키

- 라즈베리파이 화면에서 슬라이드 쇼를 실행할 수 있는 단축키를 설정합니다.

> Ctrl+Alt+f  : 슬라이드 쇼

> Ctrl+Alt+o  : 비디오 플레이어

```
# short key registration
cd ~
SS="
<keybind key=\"A-C-f\">
<action name=\"Execute\"><command>/etc/hive/signage/feh.sh</command></action>
</keybind>
<keybind key=\"A-C-o\">
<action name=\"Execute\"><command>/etc/hive/signage/omx.sh</command></action>
</keybind>
 
</keyboard>
"
echo "$SS" > src.txt
 
# raspbian version compatible
if [ -d /home/pi/.config/openbox ]
then
  sudo rm -rf /home/pi/.config/openbox /home/pi/.config/lxsession
fi
 
# backup openbox of xml file
if [ ! -f /etc/xdg/openbox/lxde-pi-rc.xml.bak ]
then
  sudo cp /etc/xdg/openbox/lxde-pi-rc.xml /etc/xdg/openbox/lxde-pi-rc.xml.bak
fi
 
# for lxde as default
if [ -e /etc/xdg/openbox/lxde-pi-rc.xml ]
then
	sudo sed -i '/<\/keyboard>/r src.txt' /etc/xdg/openbox/lxde-pi-rc.xml
	sudo sed -i '0,/<\/keyboard>/{s/<\/keyboard>//}' /etc/xdg/openbox/lxde-pi-rc.xml
	ls -la  /etc/xdg/openbox/lxde-pi-rc.xml
	grep signage /etc/xdg/openbox/lxde-pi-rc.xml
else
	echo "fail to change [/etc/xdg/openbox/lxde-pi-rc.xml]"
fi
 
rm src.txt
#notice 6 "FEH installed"
# end of script
```

# 7. 인터넷 액자 설치

- 인터넷 액자가 자동으로 실행하고 상시 슬라이드 쇼를 제공할 수 있도록 SW 설치합니다.

## 7.1. 설치환경 설정

- 인터넷 액자를 관리하기 위한 기본 위치 지정

```
##### be smart
# confirm_to_continue "step.7 to install Internet Photo frame(SurpriseBox)"
 
# set hive package space
sudo mkdir -p /etc/hive
# end of script
```

## 7.2. 디지털 액자 설치

```
# install smart-board program
cd ~
[ ! -d smart-board ] && git clone https://github.com/anhive-junior/smart-board.git
cd ~/smart-board
# end of script
```

## 7.3. rinput : 원격 입력 프로그램 설치

- 스마트폰으로도 키보드를 누른 것과 같은 효과를 내기 위한 SW를 설치한다.

```
#remote key input
cd ~
ln -sfT ~/smart-board/.installer/core/rinput ./rinput && cd ~/rinput
make
sudo make install > /dev/null 2>&1 &	
wait $! ## waiting 
# end of script
```

## 7.4. scheduler : 자동 실행 프로그램 설치

```
# schedule job
cd ~
ln -sfT ~/smart-board/.installer/core/scheduler ./scheduler && cd ~/scheduler
cp Makefile_pi Makefile
make
sudo make install > /dev/null 2>&1 &	
wait $! ## waiting 

sudo sh -c "echo -n > /etc/hive/tasks/schedule.tasks"
sudo chmod 666 /etc/hive/tasks/schedule.tasks
sudo chmod 777 /etc/hive/tasks
sudo service timeworks start
# end of script
```

## 7.5. 디지털 액자 웹 서비스 설정

```
# signage configuration
cd ~
ln -sfT ~/smart-board ~/signage && cd ~/signage
# end of script
```

```
# set default landing page
cd ~/signage/.installer
sudo ln -sfT ~/smart-board /var/www/signage
sudo ln -sfT ~/smart-board/.installer/res/index.html /var/www/index.html

 
# set permission
chmod -R g+w ~/signage/custom/sample
 
# set folders
mkdir -p ~/media/slide
mkdir -p ~/media/playlist
mkdir -p ~/media/captions
ln -sfT ~/media/captions ~/media/playlist/captions
mkdir -p ~/media/thumbs
mkdir -p ~/media/video
mkdir -p ~/media/info
 
# open to web
sudo ln -sfT ~/media /var/www/media
chmod -R 775 ~/media

# open usb access
sudo chmod -R 755 /media
# end of script
```

## 7.6. 슬라이드 쇼 및 비디오 플레이어 실행 스크립트 지정

- 슬라이드쇼 관리프로그램을 통제가능한 디렉토리에 복제

```
#set application env
sudo mkdir -p /etc/hive/signage
sudo ln res/feh.sh /etc/hive/signage/feh.sh
sudo ln res/omx.sh /etc/hive/signage/omx.sh
sudo chmod -R 775 /etc/hive/signage
ls -la /etc/hive/signage/
# end of script
```
## 7.7. 시스템 환경에 연결

```
#set system env
sudo mkdir -p /etc/hive/default
sudo ln -sfT ~/smart-board /etc/hive/default/signage
ls -al /etc/hive/default/signage
# end of script
```

## 7.8. startup 프로그램 등록

```
# setup for startup
if [ -f /etc/xdg/lxsession/LXDE-pi/autostart.bak ]; then
   echo "this file already fix"
else
   sudo cp /etc/xdg/lxsession/LXDE-pi/autostart /etc/xdg/lxsession/LXDE-pi/autostart.bak
   sudo sh -c "echo '/etc/hive/signage/feh.sh' >> /etc/xdg/lxsession/LXDE-pi/autostart"
fi
# end of script
```

## 7.9. 종속포털 접속 네트워크 관리
```
#set network controls
cd ~/signage/.installer
sudo mkdir -p /etc/hive/bin
sudo cp res/shellcmd /etc/hive/bin/shellcmd
sudo chmod -R 755 /etc/hive/bin
cd ~
# end of script
```

```
#set super user permitions
sudo sh -c "echo 'www-data ALL = NOPASSWD: /usr/sbin/arp' >> /etc/sudoers.d/sign_sudoers"
 
cat /etc/sudoers.d/sign_sudoers
# end of script
```

# 8. 무선 공유기 설치

- 라즈베리파이의 WiFi 칩을 이용하여 공유기로 만듭니다.

## 8.1. 무선공유기 패키지(hostapd) 설치

```
##### be smart
#confirm_to_continue "step.8 to insall AP applications(HOSTAP)"
cd ~
sudo apt -y install hostapd
# end of script
```

### 8.1.1. 무선공유기 서비스 환경(said/pw) 설정
```
# set path
cd ~ && mkdir -p ap && chmod 775 ap && cd ap
 
#hostapd configuration
SS="#base setting
interface=wlan0
driver=nl80211
hw_mode=g
ieee80211n=1
wmm_enabled=1
channel=5
ssid=AnHive-SurpriseBox
ignore_broadcast_ssid=0
 
#security
wpa=2
wpa_passphrase=surprisebox
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
auth_algs=3
macaddr_acl=0
"
 
echo "$SS" > ~/ap/hostapd_sign.conf
sed -i "s/ //g" ~/ap/hostapd_sign.conf
# set said with hostname 
sed -i "s/ssid=AnHive/ssid=$(hostname)/g" ~/ap/hostapd_sign.conf
cat ~/ap/hostapd_sign.conf
chmod 664 ~/ap/hostapd_sign.conf
 
grep ssid ~/ap/hostapd_sign.conf
# end of script
```

### 8.1.2. 무선공유기 서비스 관리 환경 설정
```
#set environment
sudo mkdir -p /etc/hive/default
sudo chown www-data:www-data /etc/hive/default
sudo chmod 775 /etc/hive/default
sudo ln -sfT ~/ap/hostapd_sign.conf /etc/hive/default/hostapd.conf
# end of script
```

## 8.2. AP 접속자 IP 자동할당 (DHCP) 설정

### 8.2.1. DHCP 설치
```
#install dhcp server
sudo apt -y install isc-dhcp-server
# end of script
```

### 8.2.2. DHCP 서비스 환경 설정 ( 192.168.201.0/24 )

```
#set dhcp configuration
 
[ ! -e /etc/dhcp/dhcpd.conf.org ] && sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.org
 
SS="
ddns-update-style none;
ignore client-updates;
authoritative;
option local-wpad code 252 = text;
 
subnet 192.168.201.0 netmask 255.255.255.0 {
        # --- default gateway
        option routers 192.168.201.1;
        # --- Netmask
        option subnet-mask 255.255.255.0;
        # --- Broadcast Address
        option broadcast-address 192.168.201.255;
        # --- Domain name servers, tells the clients which DNS servers to use.
        option domain-name-servers 8.8.8.8, 8.8.4.4;
        option time-offset 0;
        range 192.168.201.11 192.168.201.254;
        default-lease-time 3600;
        max-lease-time 7200;
}
"
 
echo "$SS" > ss.tmp && sudo cp ss.tmp /etc/dhcp/dhcpd.conf && rm ss.tmp
cat /etc/dhcp/dhcpd.conf
# end of script
```

## 8.3. initAP : 무선공유기 실행 코드

```
#ap startup script
 
SS="#\!/bin/bash
#Initial wifi interface configuration
 
DIR=\$(dirname \$0)
if [ -e \"\$DIR/disable_ap\" ]
then
   echo \"disabled access point by disable_ap file in \$DIR\"
   exit 0
fi
 
CONF=\$1
APIF=\$2
WAN=\$3
 
ETH0=\$(sudo ls /sys/class/net | grep eth)
[ \"x\$ETH0\" != \"x\" ] && [ \"x\$WAN\" == \"x\" ] && WAN=\$ETH0
 
ifconfig \$APIF up 192.168.201.1 netmask 255.255.255.0
sleep 2
###########Start DHCP, comment out / add relevant section##########
killall dhcpd
sleep 1
if [ \"\$(ps -e | grep dhcpd)\" == \"\" ]; then
        dhcpd \$APIF &
fi
###########
#Enable NAT
iptables --flush
iptables --table nat --flush
iptables --delete-chain
iptables --table nat --delete-chain
iptables --table nat --append POSTROUTING --out-interface \$WAN -j MASQUERADE
iptables --append FORWARD --in-interface \$APIF -j ACCEPT
 
sysctl -w net.ipv4.ip_forward=1
#start hostapd
/usr/sbin/hostapd -B \$CONF
"
 
echo "$SS" > ~pi/ap/initAP
sed -i 's/\\!\/bin/!\/bin/' ~pi/ap/initAP
chmod 755 ~pi/ap/initAP
ls -l ~pi/ap/initAP
# end of script
```

## 8.4. 무선공유기 시작 스크립트 설치

- AP, init script

```
# start AP
SS="#\!/bin/bash
### BEGIN INIT INFO
# Provides:          anhive
# Required-Start:    \$local_fs \$syslog
# Required-Stop:     \$local_fs \$syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# X-Interactive:     true
# Short-Description: Start/stop sign-hive application
### END INIT INFO
 
PATH=/sbin:/usr/sbin:/bin:/usr/bin
PIDF=/run/sign-hive.pid
PID=\$(cat \$PIDF)
 
do_start () {
  # Start remote input for application 
  sleep 2
  ETH0=\$(sudo ls /sys/class/net | grep eth | head -1 )
  /home/pi/ap/initAP /home/pi/ap/hostapd_sign.conf wlan0 \$ETH0
  echo \$1 > \$PIDF
}
 
do_status () {
  ps -ef | grep \$PID
  return \$PID
}
 
do_stop () {
  # check current status which is good or bat
  kill -9 \$(ps -ef | grep \$PID | awk '{print \$2}')
  rm \$PIDF
}
 
case \"\$1\" in
 start|\"\")
      do_start
      exit \$?
      ;;
 restart|reload|force-reload)
      do_stop
      do_start
      exit \$?
      ;;
 stop)
      do_stop
      exit \$?
      ;;
 status)
      do_status
      exit \$?
      ;;
 *)
      echo \"Usage: sign-hive [start|stop|status]\" >&2
      exit 3
      ;;
esac
"
 
# set init script to sign-hive
echo "$SS" > ~pi/ap/sign-hive
sed -i 's/\\!\/bin/!\/bin/' ~pi/ap/sign-hive
sudo mv ~pi/ap/sign-hive /etc/init.d/
sudo chmod +x /etc/init.d/sign-hive
ls -l /etc/init.d/sign-hive

# regist init script
sudo update-rc.d sign-hive defaults
# end of script
```

## 8.5. 무선 AP 기능 전환 설정
### 8.5.1. 무선공유기 실행 제한

- 라즈베리파이를 무선공유기로 설정하고 유선네트워크를 연결하면
- SSID : ???-SurpriseBox 가 나타난다.
- 기본비번 : surprisebox

> disable_ap 파일은 initAP 실행을 중단합니다.

```
# set disable parameter
echo "remove this file, access point will be available" > ~pi/ap/disable_ap
# end of script
```

### 8.5.2. wpa 자동연결 제한 해제

- wpa는 등록된 wlan interface에 자동으로 ip를 할당한다.
- denyinterfaces 는 해당 인터페이스에 자동 할당을 금한다.

```
# set wpa control parameter
SS="
# stop to assign ip to wlan0
# uncomment if AP mode 
#denyinterfaces wlan0 
"
echo "$SS" > ss.tmp
sudo sh -c "cat ss.tmp  >> /etc/dhcpcd.conf"
# end of script
```

### 8.5.3. AP control to enable / disable
```
# set enable/disable AP script
SS="#\!/bin/bash
# AnHive, 2017.01
 
cd ~pi/ap
 
[ \"\$#\" -lt \"1\" ] && echo \"usage \$0 enable\|disagle\" && exit 0
 
if [ \"\$1\" == \"enable\" ]
then
    sudo sed -i 's/#denyinterfaces/denyinterfaces/g' /etc/dhcpcd.conf
    [ -e disable_ap ] && mv disable_ap enable_ap
    sudo sed -i 's/wlan0/wlanX/g' /etc/network/interfaces
elif [ \"\$1\" == \"disable\" ]
then
    sudo sed -i 's/denyinterfaces/#denyinterfaces/g' /etc/dhcpcd.conf
    [ -e enable_ap ] && mv enable_ap disable_ap
    sudo sed -i 's/wlanX/wlan0/g' /etc/network/interfaces
else
  echo \"not defined option \$1.\"
fi
"
 
echo "$SS" > ~pi/ap/set_ap.sh
sed -i 's/\\!\/bin/!\/bin/' ~pi/ap/set_ap.sh
chmod 755 ~pi/ap/set_ap.sh
sudo cp ~pi/ap/set_ap.sh /etc/hive/bin/set_ap.sh
sudo sh -c "echo 'www-data ALL = NOPASSWD: /etc/hive/bin/set_ap.sh' >> /etc/sudoers.d/sign_sudoers"
 
#notice 8 "AP installed"
# end of script
```

# 9. 무선 공유기 실행
## 9.1. 추가 패키지 설치

- 키보드/마우스 입력값 테스트 : evtest
- 이미지 사이즈 조정 : imagemagik
- 라우터 인터넷 연결 포트 형성 : miniupnpc

```
##### be smart
# install additional program
cd ~
sudo apt -y install evtest imagemagick miniupnpc
# end of script
```

## 9.2. 무선공유기 활성화
```
##### be smart wifi
#enable(start) WiFi
cd ~/ap
sudo ./set_ap.sh enable
#notice 9 "AP enabled"
 
sudo reboot
cd ~
# end of script
```

# 10. 무선공유기 종료
## 10.1. 무선공유기 종료
```
#stop AP

#disable(stop) AP 
cd ~/ap
sudo ./set_ap.sh disable
sudo reboot

# end of script
```

## 10.2. 재시작
```
#  restart SurpriseBox

#notice 9 "AP disabled"
sudo reboot

# end of script
```