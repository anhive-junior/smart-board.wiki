## 4.1. 삼바 설치

```
# confirm_to_continue "step.4 to install file share(SAMBA)"

sudo apt-get -y install samba samba-common-bin
## end of script
```

## 4.2. pi 사용자 비밀번호 설정

```
# set password to share file on windows explorer
sudo smbpasswd -a pi
# end of script
```

## 4.3. pi 사용자 디렉토리 공유 설정

- PC에서 공유할 디렉토리를 지정합니다.

```
# confirm share folder on raspberry pi
cat << EOF > smb.tmp
[pi]
path=/home/pi
comment = PI SAMBA SERVER
writable = no
browseable = yes
create mask = 0777
#public = yes
read list = pi
write list = pi
EOF

sudo sh -c "cat smb.tmp >> /etc/samba/smb.conf"
rm smb.tmp
 
tail /etc/samba/smb.conf
# end of script
```

# > [smart-board 설치 스크립트로 돌아가기](https://github.com/anhive-junior/smart-board/wiki/Smart-board-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#4-%EC%98%B5%EC%85%98-samba-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0--%ED%8C%8C%EC%9D%BC%EC%9D%84-pc%EC%99%80-%EA%B3%B5%EC%9C%A0%ED%95%98%EA%B8%B0)