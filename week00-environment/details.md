## 1. Git 연동
### 1. 레포지토리 생성
- Use this template -> Create a new repository  
![img.png](img.png)
- Include all branches(필수는 아닌 것 같음)
- 개인 Repo에 Repository 이름 작성
- Create repository
<img src="./img_1.png" width="500" height="444"/>
### 2. git clone
- Code -> Copy URL to clipboard -> 터미널 이동
```bash

git clone {copy_url}
```
<img src="./img_3.png" width="300" height="240"/>

## 2. IntelliJ 설치
### 1. 설치
https://www.jetbrains.com/ko-kr/idea/download/?section=mac  
위 링크 접속 후 하단에 Community 버전 설치
### 2. 파일 열기
- [파일] - [열기]를 통해 git clone한 directory open

## 3. JDK21 설치
```bash

# Homebrew로 설치
brew install openjdk@21

# 설치 후 경로 설정
echo 'export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 버전 확인
java -version

# 버전 확인 결과
# openjdk version "21.0.9" 2025-10-21
# OpenJDK Runtime Environment Homebrew (build 21.0.9)
# OpenJDK 64-Bit Server VM Homebrew (build 21.0.9, mixed mode, sharing)
```

## 4. Docker Desktop 설치 및 띄우기
https://www.docker.com/products/docker-desktop/
위 링크 접속 후 운영체제에 맞는 버전 다운로드
```bash

docker --version
# Docker version 29.1.2, build 890dcca

docker run --name week00-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres:15

#Unable to find image 'postgres:15' locally
#15: Pulling from library/postgres
#76c13c3adc51: Pull complete
#6b4f28eed590: Pull complete
#f626fba1463b: Pull complete
#eccd2ce36f84: Pull complete
#46f0be4a484b: Pull complete
#8143bc8b149c: Pull complete
#7c03e57cb9d0: Pull complete
#c7dc14efbb26: Pull complete
#4b15c91cf972: Pull complete
#c71e4109d661: Pull complete
#c5cd7ec7dd0d: Pull complete
#664f0bccbde9: Pull complete
#1579d3090d45: Pull complete
#8cf4a2acf9d5: Pull complete
#760ffbf13c54: Download complete
#3b2c1eca25df: Download complete
#Digest: sha256:697ff70295146d53b702b07532fe68aaed7a5f10d04ff68edbeffd5fbacd15a5
#Status: Downloaded newer image for postgres:15
#ecf40a7b1bca8dabeb316c1aace73f78889150d2948accef57dfb3ac416a60e1

docker ps
#CONTAINER ID   IMAGE         COMMAND                   CREATED          STATUS         PORTS                                         NAMES
#ecf40a7b1bca   postgres:15   "docker-entrypoint.s…"   11 seconds ago   Up 9 seconds   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   week00-postgres
```

## 5. postman 설치 및 실행
개인적으로 web 사용이 편해 web으로 이용
![img_2.png](img_2.png)

## 6. Java 프로젝트 생성
- src/HelloBackend.java 생성 후 코드 작성
- src 우측 클릭 -> 디렉터리를 다음으로 표시 -> 소스 루트 설정