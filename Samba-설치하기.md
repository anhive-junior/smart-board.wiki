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