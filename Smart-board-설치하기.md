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

## 1.4. WIFI 연결하기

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

# 2. Raspbian 아카이브 서버 설정
