## 일괄 설치 프로그램

- 일괄설치 프로그램은 WiFi연결을 포함하여 전체 10개 단계로 진행 한다.
- 각 단계는 “y”를 입력하여 실행하고 “n”을 입력하여 건너 뛸 수 있다.

```
--------step.1 to set personalization(raspi-config)" ------continue Y/n
--------step.2 to set WiFi connections" ------continue Y/n
input SSID to connect WiFi AP:
input Access Code (PSK) for combase :
--------step.3 to set RASPBIAN mirror ------continue Y/n
--------step.4 to install file share(SAMBA) ------continue Y/n
New SMB password:
Retype new SMB password:
------- step.5 to install web server(APACHE) ------continue Y/n
------- step.6 to install multimedia applicatiopn(FEH) ------continue Y/n
------- step.7 to install Internet Photoframe(SurpriseBox) ------continue Y/n
------- step.8 to install suppliment package(Utilities) ------continue Y/n
------- step.9 to insall AP applications(HOSTAP) ------continue Y/n
------- step.10 to change to AP mode ------continue Y/n
```

## 실행 방법
### git clone, - 클론으로 스마트 액자 프로그램 다운로드
```
cd ~
git clone https://github.com/anhive-junior/smart-board
```
### auto installing, - 자동 설치 스크립트 실행
```
cd ~/smart-board/.installer/
bash install_strech.sh
```