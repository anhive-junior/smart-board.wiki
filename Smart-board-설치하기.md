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

