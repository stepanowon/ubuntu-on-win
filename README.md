# 우분투 3개노드 VM 설정, Jenkins 설정, Gitea 설정

- 이 컨텐츠는 "내 PC로 실습하는 k8s와 gitops 기반 CI/CD 자동화" 교육 과정을 위해 만들어졌습니다.

## 목차

- [Hyper-V 끄기](#hyper-v-끄기)
- [우분투 24 가상머신 설정](#우분투-24-가상머신-설정)
- [Jenkins 설치](#jenkins-설치)
- [Jenkins 분산 에이전트 추가](#jenkins-분산-에이전트-추가)
- [Gitea 설치 및 설정](#gitea-설치-및-설정)

## Hyper-V 끄기

Hyper-V가 켜져 있으면 VirtualBox가 호환 모드로 동작하여 VM이 느려지거나 몇 분씩 멈출 수 있습니다. `vagrant up`으로 VM을 생성하기 전에 Hyper-V를 끕니다. WSL2, 메모리 무결성 등도 Hyper-V를 사용하므로 함께 꺼야 합니다.

> **주의**
>
> - 메모리 무결성을 비롯한 Windows 보안 기능이 꺼지므로 PC의 보안 수준이 낮아집니다. 실습이 끝나면 [원래대로 되돌리기](#원래대로-되돌리기)를 진행하세요.
> - WSL2, Docker Desktop, Windows 샌드박스, Hyper-V VM을 사용할 수 없습니다. WSL2를 사용하고 있다면 **2번 단계에서 먼저** WSL1으로 변환하세요.
> - BitLocker(장치 암호화)를 사용한다면 재부팅할 때 복구 키를 요구할 수 있으므로 https://aka.ms/myrecoverykey 에서 복구 키를 미리 확인하세요.
> - 회사에서 관리하는 PC는 관리자에게 먼저 문의하세요.

### 관리자 권한으로 PowerShell 실행

아래의 모든 명령어는 **관리자 권한으로 실행한 PowerShell**에서 실행해야 합니다. 일반 권한으로 실행하면 '액세스가 거부되었습니다' 오류가 발생하고 설정이 변경되지 않습니다.

- 시작 메뉴에서 'PowerShell'을 검색한 후 마우스 오른쪽 버튼을 클릭하여 '관리자 권한으로 실행' 선택
- 창 제목에 '관리자'가 표시되는지 확인
- Windows PowerShell 5.1과 PowerShell 7 모두 사용할 수 있음

### 1. 현재 상태 확인

다음 명령어를 실행하여 `False`가 나오면 이미 꺼져 있으므로 다음 단계는 필요하지 않습니다.

```powershell
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
```

### 2. WSL2를 WSL1으로 변환

WSL2를 사용하지 않는다면 이 단계는 넘어갑니다. Hyper-V를 꺼도 WSL2 배포판은 WSL1으로 자동 변환되지 않고 실행할 수 없는 상태가 됩니다. 변환에는 WSL2가 필요하므로 **Hyper-V를 끄기 전에** 진행합니다.

```powershell
# 배포판 이름과 버전 확인
wsl.exe -l -v

# VERSION이 2인 배포판을 WSL1으로 변환. 배포판 이름이 다르면 Ubuntu-24.04를 바꿔서 실행
wsl.exe --shutdown

# (선택) 변환 전 백업
wsl.exe --export Ubuntu-24.04 "$HOME\ubuntu-24.04-backup.tar"

wsl.exe --set-version Ubuntu-24.04 1
wsl.exe --set-default-version 1

# VERSION이 1인지 확인
wsl.exe -l -v
```

- VERSION이 2인 배포판이 여러 개라면 각각 변환함
- WSL1에서는 Docker를 실행할 수 없음

### 3. Windows 기능 끄기

다음 명령어는 Hyper-V, 가상 머신 플랫폼, Windows 하이퍼바이저 플랫폼, Windows 샌드박스 중에서 켜져 있는 기능만 끕니다. 재부팅은 5번에서 한 번만 합니다.

```powershell
$names = 'Microsoft-Hyper-V-All', 'VirtualMachinePlatform', 'HypervisorPlatform', 'Containers-DisposableClientVM'
$enabled = Get-CimInstance Win32_OptionalFeature |
  Where-Object { $_.InstallState -eq 1 -and $_.Name -in $names } |
  ForEach-Object { $_.Name }

# 켜져 있던 기능 목록 백업 (되돌릴 때 사용). 이미 백업 파일이 있으면 덮어쓰지 않음
if (-not (Test-Path "$HOME\windows-features-backup.txt")) {
  Set-Content "$HOME\windows-features-backup.txt" $enabled
}

# 켜져 있는 기능 끄기
foreach ($name in $enabled) {
  dism.exe /online /disable-feature /featurename:$name /norestart
}
```

> 명령어 대신 '제어판 - 프로그램 및 기능 - Windows 기능 켜기/끄기'에서 다음 항목의 체크를 해제해도 됩니다. 목록에 없는 항목은 넘어가고, 다시 시작하라는 창이 나타나면 '다시 시작 안 함'을 선택합니다. 이 방법을 사용하면 기능 목록이 백업되지 않으므로 되돌릴 때도 제어판에서 직접 체크합니다.
>
> - Hyper-V
> - Virtual Machine Platform(가상 머신 플랫폼)
> - Windows 하이퍼바이저 플랫폼
> - Windows 샌드박스

### 4. 하이퍼바이저와 보안 기능 끄기

**관리자 권한**으로 실행한 PowerShell에서 다음 명령어를 실행합니다.

```powershell
$dg = 'HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard'

# 현재 설정 백업 (되돌릴 때 사용). 이미 백업 파일이 있으면 덮어쓰지 않음
if (-not (Test-Path "$HOME\deviceguard-backup.reg")) {
  reg export 'HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard' "$HOME\deviceguard-backup.reg"
}

# BitLocker를 사용한다면 다음 재부팅 한 번만 일시 중지
if ((Get-BitLockerVolume -MountPoint C:).ProtectionStatus -eq 'On') {
  Suspend-BitLocker -MountPoint C: -RebootCount 1
}

# 하이퍼바이저 끄기
bcdedit /set hypervisorlaunchtype off

# 메모리 무결성 등 하이퍼바이저를 사용하는 보안 기능 끄기
Set-ItemProperty $dg EnableVirtualizationBasedSecurity 0 -Type DWord
Get-ChildItem "$dg\Scenarios" | Where-Object { $_.GetValue('Enabled') -eq 1 } |
  ForEach-Object { Set-ItemProperty $_.PSPath Enabled 0 -Type DWord }
```

### 5. 다시 시작 후 확인

시작 메뉴에서 반드시 **'다시 시작'**을 선택합니다. '시스템 종료' 후 전원을 다시 켜면 Windows의 '빠른 시작' 기능 때문에 이전 상태가 복원되어 설정이 적용되지 않습니다. 다음 명령어로 다시 시작할 수도 있습니다. 바로 다시 시작되므로 작업 중인 파일을 먼저 저장하세요.

```powershell
shutdown /r /t 0
```

다시 시작한 후 1번 명령어를 다시 실행하여 `False`가 나오는지 확인합니다. `True`가 나오면 'Windows 보안 - 장치 보안 - 코어 격리'에서 메모리 무결성이 꺼져 있는지 확인하고 한 번 더 '다시 시작'합니다.

### 원래대로 되돌리기

**관리자 권한**으로 실행한 PowerShell에서 다음 명령어를 실행합니다.

```powershell
if ((Get-BitLockerVolume -MountPoint C:).ProtectionStatus -eq 'On') {
  Suspend-BitLocker -MountPoint C: -RebootCount 1
}
bcdedit /set hypervisorlaunchtype auto
Remove-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard' EnableVirtualizationBasedSecurity
reg import "$HOME\deviceguard-backup.reg"

# 3번에서 끈 Windows 기능 다시 켜기
if (Test-Path "$HOME\windows-features-backup.txt") {
  foreach ($name in Get-Content "$HOME\windows-features-backup.txt") {
    dism.exe /online /enable-feature /featurename:$name /all /norestart
  }
}
```

WSL2를 다시 사용하려면 이어서 다음 명령어도 실행합니다. WSL2에 필요한 '가상 머신 플랫폼' 기능을 켭니다.

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

> Windows 기능은 '제어판 - 프로그램 및 기능 - Windows 기능 켜기/끄기'에서 직접 체크해도 됩니다.

모두 실행한 후 시작 메뉴에서 **'다시 시작'**을 선택합니다. ('시스템 종료' 후 다시 켜면 적용되지 않을 수 있음)

#### WSL1을 WSL2로 되돌리기

위의 명령어만으로는 WSL1으로 변환한 배포판이 WSL2로 바뀌지 않습니다. 다시 시작한 후 PowerShell에서 다음 명령어를 실행합니다. 배포판 이름이 다르면 `Ubuntu-24.04`를 바꿔서 실행합니다.

```powershell
wsl.exe --shutdown

# WSL2로 변환하고 새로 설치할 배포판의 기본 버전도 2로 지정
wsl.exe --set-version Ubuntu-24.04 2
wsl.exe --set-default-version 2

# VERSION이 2인지 확인
wsl.exe -l -v
```

- 변환할 때 가상화가 활성화되지 않았다는 오류가 나면 '가상 머신 플랫폼' 기능이 켜져 있는지, BIOS(UEFI)에서 가상화(Intel VT-x, AMD SVM)가 켜져 있는지 확인
- WSL2로 되돌리면 VirtualBox가 다시 호환 모드로 동작하므로 VM이 느려지거나 멈출 수 있음

---

## 우분투 24 가상머신 설정

- user1/asdf 로 사용자 생성
- user1을 sudoer로 등록
- git, docker 설치
- hostname : server1 ~ server3
- ip 주소 : 192.168.56.101~103
- 모든 vm에 hosts 파일 등록 : server1~3

### 설치방법

- [Hyper-V 끄기](#hyper-v-끄기)를 먼저 진행
- Oracle VirtualBox 설치 - https://www.virtualbox.org
- Vagrant 설치 - https://developer.hashicorp.com/vagrant/install?product_intent=vagrant

```ssh
git clone https://github.com/stepanowon/ubuntu-on-win
cd ubuntu-on-win
vagrant up

# 모두 설치 후
vagrant reload

# 사용자 계정/패스워드 --> user1/asdf
```

---

## Jenkins 설치

### JDK 설치

```ssh
# server1, 2, 3 모두에서 실행
sudo apt update
sudo apt install openjdk-21-jdk-headless
```

### Jenkins 설치

```ssh
# server1에서만 실행
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update -y
sudo apt install jenkins -y
```

### docker 설치

```ssh
sudo apt-get update
sudo apt-get install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

sudo usermod -a -G docker jenkins

sudo systemctl enable docker
sudo systemctl start docker
sudo chmod 666 /var/run/docker.sock
```

### jenkins 초기 패스워드 획득

```ssh
# server1에서 실행
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### Jenkins 서버 접속

- 브라우저를 열고 http://192.168.56.101:8080 으로 접속함

---

## Jenkins 분산 에이전트 추가

### 사전 조건

- Agent Node로 등록할 호스트, 인스턴스에는 JDK가 미리 설치되어 있어야 함

### SSH 키 생성(server1 에서)

```ssh
# ssh-keygen -t rsa 명령어로 키페어 생성
# 생성된 키페어 중 Public Key를 server, server3으로 복사
   ssh-copy-id 192.168.56.102
   ssh-copy-id 192.168.56.103
# jenkins의 Jenkins관리-Credential에 ssh Private Key 등록
```

### 노드 추가 시작(Jenkins UI 화면에서)

```ssh
# Jenkins 관리 - Nodes 로 이동하여 New Node 버튼 클릭
# 노드명은 적절히 예) 서버명 입력하고 Type을 Permanent Agent 지정 ---> Create

# ---다음 단계로---
# 설명은 간단히 알아보기 쉽게 : 서버명, IP 주소등 입력
# Number of executors : 2
# Remote Root Directory : /home/user1/jenkins-agent   (사용자 홈디렉토리에 생성)
   * 디렉토리 미리 생성해두어야 함
   * 디렉토리가 명령 실행시에 접근할 수 있는 권한이 있어야 함.
   * 루트에 디렉토리를 생성했다면 sudo!!
# Labels : agent 지정시 사용할 레이블
# launch method : launch agent via SSH
# Host : 192.168.56.202(연결하려는 Agent의 주소)
# Credentials : Jenkins Credentials에 등록한 자격증명 지정
# Host Key Verification Strategy : Manually trusted key Verification Strategy
# Availability : Keep this agent online as much as posiible
```

### 노드간 시간이 일치하지 않을 때

```sh
# 모든 노드에서 다음 명령어 실행
sudo timedatectl set-ntp yes
```

## Gitea 설치 및 설정

### Gitea를 위한 PostgreSQL 서버 준비

```sh
# server3 가상머신에 접속
ssh user1@192.168.56.103

# postgresql 서버 설치
$ sudo apt install postgresql -y
# postgresql 설정 파일 위치 확인
$ sudo -i -u postgres psql -U postgres -c 'SHOW config_file'

# etc/postgresql/16/main/postgresql.conf 설정 파일의 두가지 정보 변경
$ sudo vi /etc/postgresql/16/main/postgresql.conf
......
listen_addresses = '*'
password_encryption = scram-sha-256
......

# /etc/postgresql/16/main/pg_hba.conf 편집
# 클라이언트의 주소와 역할 이름을 지정하고 모든 데이터베이스에 연결을 허용할지 여부를 설정
$ sudo vi /etc/postgresql/16/main/pg_hba.conf

# Database administrative login by Unix domain socket
local   all             postgres                                trust
......

# 다음 열은 추가
host    giteadb         gitea           192.168.56.0/24         scram-sha-256

------------------
# 편집이 끝났다면 서비스 재시작
$ sudo systemctl restart postgresql.service

# 새로운 postgresql 데이터베이스 사용자 추가
# 데이터베이스 : giteadb
# 사용자 : gitea / giteapwd

$ psql -U postgres
psql (16.6 (Ubuntu 16.6-0ubuntu0.24.04.1))
Type "help" for help.

# 사용자명/패스워드는 적절하게 변경하여 사용할 수 있음
CREATE ROLE gitea WITH LOGIN PASSWORD 'giteapwd';

# 데이터베이스 생성. 데이머베이스명을 적절하게 변경할 수 있음
CREATE DATABASE giteadb WITH OWNER gitea TEMPLATE template0 ENCODING UTF8 LC_COLLATE 'en_US.UTF-8' LC_CTYPE 'en_US.UTF-8';

# psql을 빠져나오기 위해 다음 명령어 사용
exit

# 연결 테스트
$ psql "postgres://gitea@192.168.56.103/giteadb"

```

### Gitea 서버 설치

```sh
# server2 가상머신 접속
ssh user1@192.168.56.102

# 새로운 사용자 추가
sudo adduser --system --shell /bin/bash --gecos 'Git Version Control' --group --disabled-password --home /home/git  git

# 바이너리 파일 다운로드, 복사
VERSION=1.22.6
sudo wget -O /tmp/gitea https://dl.gitea.io/gitea/${VERSION}/gitea-${VERSION}-linux-amd64
sudo mv /tmp/gitea /usr/local/bin
sudo chmod +x /usr/local/bin/gitea

# 맥OS 용 다운로드, 복사
VERSION=1.22.6
sudo wget -O /tmp/gitea https://dl.gitea.io/gitea/${VERSION}/gitea-${VERSION}-linux-arm64
sudo mv /tmp/gitea /usr/local/bin
sudo chmod +x /usr/local/bin/gitea

# 필요한 디렉토리 설정
sudo mkdir -p /var/lib/gitea/{custom,data,log}
sudo chown -R git:git /var/lib/gitea/
sudo chmod -R 750 /var/lib/gitea/
sudo mkdir /etc/gitea
sudo chown root:git /etc/gitea
sudo chmod 770 /etc/gitea

# systemd로 등록 & 시작

sudo wget https://raw.githubusercontent.com/go-gitea/gitea/refs/heads/release/v1.22/contrib/systemd/gitea.service \
     -P /etc/systemd/system/

sudo systemctl enable gitea
sudo systemctl start gitea

# 상태 확인
sudo systemctl status gitea

# 방화벽에서 3000번 포트 허용
sudo ufw allow 3000/tcp

```

### Gitea 설정 및 테스트

- 브라우저 접속
  - http://192.168.56.102:3000 으로 접속하여 브라우저 기반의 설정 시작
  - 만일 chrome, firefox로 접속되지 않는다면 edge, safari 브라우저를 사용할 것
- gitea 초기 설정 화면이 브라우저에 나타나면 다음과 같이 설정할 것
  - 데이터베이스 설정
    - 데이터베이스 유형 : PostgreSQL
    - 호스트 : 192.168.56.103:5432
    - 이름(사용자명) : gitea
    - 비밀번호 : giteapwd
    - 데이터베이스 이름 : giteadb
    - 나머지 설정은 기본값으로
  - 기본 설정
    - 사이트 제목 : 임의의 이름 지정(예: 테스트 깃서버)
    - 실행사용자명 : git
    - 나머지는 기본값으로 지정
  - 관리자 계정 설정
    - 관리자 이름 : admin1
    - 이메일 주소 : admin1@test.com
    - 비밀번호 : admin1pwd

- 새로운 gitea 사용자 추가
  - 브라우저 화면 오른쪽 상단의 사용자 아이콘 클릭 후 '사이트 관리' 클릭
  - 'Identity & Access' 아래의 '사용자 계정' 클릭
  - 사용자 계정 생성
    - 인증 소스 : 로컬
    - User visibility : Limited
    - 사용자명 : user1
    - 이메일주소 : user1@test.com
    - 비밀번호 : user1pwd
    - '사용자에게 비밀번호 변경을 요청 (권장됨)' 체크 해제

- 사용자 생성 후 로그아웃하고 생성된 사용자로 다시 로그인
