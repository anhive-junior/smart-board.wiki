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
#confirm_to_continue "step.1 to set personalization(raspi-config)"

#set personalization
sudo raspi-config
#end of script
```

## 1.3. 스크린 테두리 없애기

- 모니터의 전체화면을 사용할 수 있도록 환경정보를 수정합니다.

```
# remove frame of display
sudo sed -i.old 's/#disable_overscan=1/disable_overscan=1/g' /boot/config.txt
grep disable_overscan /boot/config.txt
 
#end of script
```

## 2. WIFI 연결하기

```
sudo raspi-config
```

![2. Network Options 선택](https://user-images.githubusercontent.com/36920367/58378509-0a0c1580-7fd0-11e9-96ec-1761bfe96504.png)

![N2 Wi-fi](https://user-images.githubusercontent.com/36920367/58378578-3a07e880-7fd1-11e9-881d-7276864670d9.png)

![SSID 입력](https://user-images.githubusercontent.com/36920367/58378614-c0bcc580-7fd1-11e9-8d37-9505df472ef4.png)

![패스워드 입력](https://user-images.githubusercontent.com/36920367/58378630-f9f53580-7fd1-11e9-909e-6944d6d2eb9f.png)

```
## 입력 후 wi-fi가 잡히는지 확인하기
ifconfig
```

![image](https://user-images.githubusercontent.com/36920367/58378640-2b6e0100-7fd2-11e9-8b3a-8d501e73c8ea.png)

정상적으로 wlan0에서 아이피가 올라오는지 확인.

# 3. Raspbian 아카이브 서버 설정

## 3.1. KAIST 아카이브 서버로 변경

- 라즈베리파이 자료는 영국에 있고, 이를 한국에서 이용하려면 속도가 낮습니다. 최근에는 harukasan 라즈비안 아카이브 서버가 국내에서 자료를 업데이트할 떄 서버로 자동으로 연결이 되어서 서비스를 받을 수 있습니다. 만약 harukasan 서버가 느리다면 해당 스크립트에서 kaist 서버로 변경하고 사용하시길 바랍니다.

```
#confirm_to_continue "step.3 to set RASPBIAN mirror [KAIST]"
 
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

## 3.2 로컬 아카이브 서버 사용하기

- 학교 실습과정에서 인터넷 접속이 불가능한 경우가 있습니다.
- 준비된 서버 박스 (RPi-wifihive)에서 설치파일을 이용하여 설치할 수 있습니다.

```
# use this script as the internet is not available
if ping -q -c 1 -W 1 8.8.8.8 >/dev/null; then
  echo "Internet is up"
else
  sudo sh -c "echo '192.168.200.1  ftp.kaist.ac.kr' >> /etc/hosts"
fi
# end of script
```