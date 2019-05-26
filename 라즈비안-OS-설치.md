# 라즈비안 OS 다운로드
최신버전 라즈비안 다운로드 : https://downloads.raspberrypi.org/raspbian_latest

# 라즈비안 OS 설치

- 8GB 이상 Micro SD 카드 사용
- 다운로드 OS 이미지 사용
- 설치과정은 약 10~15분 정도 소요

# 환경 : Window 7,8,10

- Etcher 다운로드 : https://www.balena.io/etcher/

# 환경 : Mac 10

- Terminal 열기
- SD card 적용 Disk 확인

```
diskutil unmountDisk /dev/disk2
sudo dd bs=1m if=2017-03-02-raspbian-jessie-lite.img of=/dev/rdisk2
```

### 라즈베리파이에서 시리얼 케이블 연결하여 사용하기

- 많은 라즈베리파이 사용자가 시리얼 포트가 개방된 상태로 사용하고 있기에 기본적으로 "접속불가(disable)" 상태로 되어 있음
- boot 파티션에서 config.txt 파일에 마지막에 다음 내용을 추가하여 접속 가능한 상태로 변경하여야함
```
#enable serial port
enable_uart=1
```
- 윈도우 환경에서 notepad++를 활용하여 config.txt 파일을 수정

- 이후에 SD카드를 라즈베리파이에 SD 카드 포트에 삽입 후 다음 사진과 같이 시리얼 케이블을 연결 후 사용

![image](https://user-images.githubusercontent.com/36920367/58283319-f64f8c00-7de2-11e9-955f-33141874b537.png)
![image](https://user-images.githubusercontent.com/36920367/58283368-0f583d00-7de3-11e9-8b4c-4f527c5f4e3c.png)

# USB to Serial 드라이버 설치

### Windows 7,8,10
- [PL2303 드라이버 설치](http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41)
- 압축 해제 후 PL2303_Prolific_DriverInstaller_v1160.exe 설치
### Mac
- 유사

# 라즈베리파이 연결

### Window : PUTTY를 설치하여 연결
- [Putty](https://tartarus.org/~simon/putty-snapshots/x86/putty.exe) 터미널로 라즈베리파이와 연결하기
- 윈도우 검색창에서 "devmgmt.msc" 나 "장치 관리자" 입력하여 장치관리자 열고 컴포트 확인(COM5)

![image](https://user-images.githubusercontent.com/36920367/58283573-93122980-7de3-11e9-9733-9a5a2e18d9ea.png)
![image](https://user-images.githubusercontent.com/36920367/58283588-9b6a6480-7de3-11e9-9811-90aee3afd342.png)

- 접속된 모습

![image](https://user-images.githubusercontent.com/36920367/58283611-ac1ada80-7de3-11e9-9726-9d890e422455.png)

### MAC : Terminal에서 연결
```
screen /dev/tty.usbserial 115200
```

### 라즈베리파이에 로그인하기

- 라즈베리파이는 기본 패스워드는 raspberry로 설정이 되어있음.

```
id : pi
password : raspberry
```

### 네트워크 (WIFI) 연결하기

- 무선 네트워크 정보 등록

```
sudo iwlist scan | grep ESSID
```

- 근처에 네트워크 (WIFI)를 찾아서 다음과 같이 정보를 등록합니다

```
SS="
network={
     ssid=\\\"네트워크 ID\\\"
     psk=\\\"해당 WIFI 네트워크 패스워드\\\"
}
"
sudo sh -c "echo \"$SS\" >> \/etc\/wpa_supplicant\/wpa_supplicant.conf"
sudo cat /etc/wpa_supplicant/wpa_supplicant.conf
 
sudo service dhcpcd restart
sleep 3
ifconfig
```

### 라즈베리파이 환경 조정

- 라즈베리파이 기본 설정

```
sudo raspi-config
```

![image](https://user-images.githubusercontent.com/36920367/58284196-0b2d1f00-7de5-11e9-8a55-47f92c01483e.png)

```
- 패스워드를 변경하세요. Change your passwrod
- hostname 변경하세요.
- Localization Options => Change Timezone => Asia => Seoul
- Interfacing Options => SSH Enable
- Interfacing Options => VNC Enable
```

# 시스템 재시작

- 변경된 내용을 적용하기 위해서 시스템을 다시 시작합니다.

```
sudo reboot
```

# > [Smart-board 설치하기](https://github.com/anhive-junior/smart-board/wiki/Smart-board-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)