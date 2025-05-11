# 10주차 실습
대표적인 데이터베이스인 Firebase에 ESP32의 센서값을 저장하는 실습을 해보자. <br>
<img src="https://github.com/user-attachments/assets/7ee22042-a7cb-4b38-9a31-249b07390f40" width="300" height="300"/>


### ✅ IoT 시스템에서 데이터베이스를 사용 시 장점
1. 데이터 저장: 데이터베이스를 사용하여 장치에서 생성된 데이터를 저장. <br>
데이터를 장기적으로 보존하고 분석, 추세 식별 및 장치 성능 모니터링에 활용.
2. 데이터 공유: 데이터베이스를 사용하여 장치 간에 데이터를 공유하여 장치 간 상호작용 및 정보 공유
3. 데이터 분석: 생성된 데이터를 분석을 통해 추세를 파악하고 분석 결과를 바탕으로 장치 성능을 개선.
4. 데이터 보안: 데이터베이스는 무단 액세스, 사용, 공개, 중단, 수정 또는 파괴로부터 데이터를 보호.
5. 데이터 백업: 데이터 손실로부터 데이터를 보호하고, 중요한 정보를 복구할 수 있는 안정성을 제공.

---
# 실습 전 준비

## 1. Firebase 프로젝트 만들기
* Firebase Realtime Database의 데이터를 ESP32에서 읽어와 이 정보를 가지고 내장 LED를 제어하는 실습을 해보자
* 프로그래밍 전에 먼저 Firebase 프로젝트를 만들어야한다.

### 1. Firebase 홈페이지(https://firebase.google.com/?hl=ko)에 들어가서 구글 아이디로 로그인한다.

### 2. 로그인 첫 화면에서 아래 사진과 같이 **Go to console**을 클릭 후 **Firebase 프로젝트 시작하기**를 클릭한다.

![image](https://github.com/user-attachments/assets/9af7c6a9-e7f2-44c0-9e3c-32590325f94e)

![image](https://github.com/user-attachments/assets/0696efbf-405d-4080-ab11-2cf7d6efad47)

### 3. 프로젝트 이름을 입력한 후, 안내에 따라 계속 진행한다.
<img src="https://github.com/user-attachments/assets/7a99dfd0-2ce9-410c-94f3-dd10a109ef33" width="400" height="400"/>

<img src="https://github.com/user-attachments/assets/8d839bd3-b9d0-4a4a-b90b-26f78d5cc26d" width="400" height="400"/>

## 2. Realtime Database 설정

### 1. "빌드 > Realtime Database" 이동 후, "데이터베이스 만들기"를 클릭한다.
<img src="https://github.com/user-attachments/assets/022fe1cd-f6de-4e17-9e3b-5b82e1ba15f3" width="200" height="600"/>

<img src="https://github.com/user-attachments/assets/0873d74b-b43b-4ab2-bac0-1f7c9579d361" width="1000" height="600"/>

### 2. 데이터베이스 서버의 위치를 설정하고 테스트 모드로 사용 설정해준다.
<img src="https://github.com/user-attachments/assets/6287793c-d218-4961-82db-8e5b79d590aa" width="600" height="400"/>

<img src="https://github.com/user-attachments/assets/6bb3814a-bb4a-4edd-b421-f9e936287d73" width="600" height="400"/>


### 3. 데이터베이스의 URL을 확인하고 복사해두고 데이터베이스의 읽기, 쓰기 규칙을 설정해준다. <br>

### `규칙 > ".read": true, ".write": true 로 수정 > 게시` <br>

<img src="https://github.com/user-attachments/assets/ed269cf7-8c74-4ff6-839b-74fce321bb27" width="600" height="400"/>

<img src="https://github.com/user-attachments/assets/3e87a568-58d8-464b-96ce-0011135626f9" width="600" height="400"/>

## 3. Firebase 인증 등록

### 1. Firebase 콘솔의 "빌드 > Authentication"으로 이동하여 시작하기를 클릭한다.
<img src="https://github.com/user-attachments/assets/b4bdff1d-aa81-40f0-9dca-ca077159f11c" width="250" height="600"/>
<img src="https://github.com/user-attachments/assets/a1805d22-f19f-4033-8000-878c93b41fcd" width="600" height="400"/>

### 2. 익명(Anonymous) 방식을 선택하고 사용 설정을 켜준다.
![image](https://github.com/user-attachments/assets/2c9145c6-fe01-4c32-824d-c57b06bfa264)

![image](https://github.com/user-attachments/assets/d183b3a8-e3ab-495b-bb80-e07b6134dc7b)

## 4. 웹 API 키 받기

### 1. "프로젝트 설정"으로 들어가서 웹 API 키를 확인하고 복사한다.
<img src="https://github.com/user-attachments/assets/d533cd0d-fa9f-4ab8-84a4-b60da320dc80" width="500" height="300"/>

<img src="https://github.com/user-attachments/assets/8734afa2-2d9c-4ae1-8ec4-4eae8de0a0c2" width="600" height="400"/>


## 5. 라이브러리 설치

### 1. "Firebase ESP32 Client by Mobizt"를 검색하고 설치한다.
<img src="https://github.com/user-attachments/assets/e6ff9382-a889-4164-a288-c01a6334c4bd" width="400" height="400"/>

