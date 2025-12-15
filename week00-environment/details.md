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
위 링크 접속 후 하단에 Comunity 버전 설치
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

## 4. Docker Desktop 설치
https://www.docker.com/products/docker-desktop/
위 링크 접속 후 운영체제에 맞는 버전 다운로드
