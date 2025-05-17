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
# 1. 실습 전 준비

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

---

# 2. 실습

# ✔ 실습1. Firebase를 활용한 LED 제어

### 실습 코드

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

## 실습 결과


https://github.com/user-attachments/assets/913608cb-459e-4aec-86bd-d83db95feac1

* Firebase의 ledState값이 0인지 1인지에 따라 ESP32의 내장 LED가 꺼지거나 켜지는 것을 볼 수 있다.

---

# ✔ 실습2. 빛 감지 센서값 읽기
* 빛 감지 센서 값을 일정 시간 간격으로 읽어오는 실습을 해보자.

### 🔍 실습을 위한 준비물
* ESP32
* ESP32 확장 실드
* 빛 감지 센서

### 🔹 회로 연결

![image](https://github.com/user-attachments/assets/b047e631-cadc-4dd4-97a0-7323c78064b8)

### 실습 코드

```cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

## 실습 결과

https://github.com/user-attachments/assets/d57825b4-7b9f-4e4a-9c26-adcd31c8194e

* 시리얼 모니터를 열고 값을 확인해보면, 빛 감지 센서를 가렸을 때 값이 감소하고 빛을 비추어 주면 값이 증가한다.

---

# ✔ 실습3. 타임스탬프 기반 데이터 로깅 및 빛 센서 측정

* ESP32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅하는 법을 알아보자.

### 실습 코드

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

## 실습 결과
![image](https://github.com/user-attachments/assets/df06a953-5c2c-47a2-a2d4-481cf1a8f919)

* Firebase 데이터베이스에서 room1 폴더에 20초마다 새로운 노드가 생기는 것을 확인할 수 있다.

---

# ✔ 실습4. 웹 앱 구현 및 데이터 시각화
* ESP32에 시간대별로 저장된 빛 센서의 변화량을 실시간으로 표시해주는 앱을 만들어보자.

### 1. "ESP32-LIGHT-SENSOR" 프로젝트 생성 및 클릭.
![image](https://github.com/user-attachments/assets/d8016ffa-a6fe-479f-8251-5633231e6f01)

### 2. 웹 앱 아이콘을 선택하여 앱 설정으로 진입한다.
![image](https://github.com/user-attachments/assets/89cddf40-dc8b-4027-901d-970b345af4c4)

### 3. 앱 이름을 정해주고 "앱 등록"을 클릭한다.
![image](https://github.com/user-attachments/assets/c69eb4b4-26be-4566-bdc2-2c87841fcfc2)

### 4. "<script>태그 사용"을 선택 후 콘솔로 이동 클릭.

![image](https://github.com/user-attachments/assets/47006aa6-fa7f-4c31-a882-d14a39f34499)

### 실습 코드

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
 const firebaseConfig = {
    apiKey: "AIzaSyDrJa0Qa7hLSShla3b2ExdgkTgaJ26prOw",
    authDomain: "esp32-light-sensor-f53ef.firebaseapp.com",
    databaseURL: "https://esp32-light-sensor-f53ef-default-rtdb.firebaseio.com/",
    projectId: "esp32-light-sensor-f53ef",
    storageBucket: "esp32-light-sensor-f53ef.firebasestorage.app",
    messagingSenderId: "303755532549",
    appId: "1:303755532549:web:ce5d5b2862d87f2dc0bf6c"
  };

    // Firebase 초기화
firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```

### ⚠️ 주의사항
* 메모장이나 기타 편집기에서 HTML, JAVA SCRIPT 코드를 작성한 뒤, index.html로 저장해서 chrome 등 브라우저 창에서 열어준다.

## 실습 결과

![image](https://github.com/user-attachments/assets/9d9b5024-319d-43b5-8f65-bd72483e783a)
* ESP32에서 보내서 Firebase에 저장되는 데이터들이 실시간으로 그래프로 그려지는 것을 관찰할 수 있다.

---

# ✔ 실습5. Firebase Hosting을 통한 웹 배포
Firebase 웹 앱을 어디서나 접속하여 조회할 수 있도록 웹사이트 호스팅을 해보자.

### 1. https://firebase.google.com/docs/cli?hl=ko 에서 CLI 실행 파일을 다운로드 받는다.
![image](https://github.com/user-attachments/assets/93188761-438b-4fd3-b584-8173eb71b306)

### 2. 실행하면 Firebase 로그인 메시지가 발생하고, 로그인이 완료되면 Firebase 프롬프트를 사용할 수 있게 된다.

### 3. 프롬프트에 아래 명령어를 입력한다.
![image](https://github.com/user-attachments/assets/0490d332-cb6d-4779-bae0-26f9ef5804fe)

### 4. 다음 명령어를 실행하여 Firebase 프로젝트 리스트 확인과 hosting 설정을 진행한다.
`firebase projects:list`(리스트 확인) > `firebase init` > "Are you ready to proceed?" 라는 질문에 `yes` 입력 > `Hosting` 선택
![image](https://github.com/user-attachments/assets/5c8b616f-18e4-4e07-ac22-3ae51f655a0b)

`Use an existing project`선택 > 화살표 키로 `ESP32-LIGHT-SENSOR` 선택 후 엔터 > 호스팅 설정은 기본값을 사용할 예정이므로 다음 질문에 모두 엔터 쳐서 종료

* What do you want to use as your public directory? (public) <엔터>
* Configure as a single-page app (rewrite all urls to /index.html)? (y/N) <엔터>
* Set up automatic builds and deploys with GitHub (y/N) <엔터>

실습4에서 작성한 index.html을 `d:\project\public` 폴더로 복사한다.

프롬프트 창에서 `firebase deploy`(웹 앱 호스팅) 입력

![image](https://github.com/user-attachments/assets/1df55a86-adab-4002-be90-c28020a9e845)

### 5. Hosting URL에 있는 주소를 복사 붙여넣기하여 결과를 본다.

## 실습 결과
![스크린샷 2025-05-18 000459](https://github.com/user-attachments/assets/683f453a-5fdb-49ec-a069-8e4374a5be23)
* CLI화면에 표시된 Hosting URL을 브라우저에 입력해주면 세계 어디서나 ESP32에서 보내는 빛 센서값을 모니터링할 수 있다.

---

> ## 🔍 느낀점

오늘 실습을 통해 IoT 시스템에서 클라우드(Firebase)를 활용한 데이터 저장, 제어, 시각화 전반의 흐름을 실질적으로 이해할 수 있었다. 단순히 센서 데이터를 읽는 데 그치지 않고, 이를 Firebase Realtime Database에 저장하고, 저장된 값을 바탕으로 ESP32의 내장 LED를 제어하거나 실시간 그래프를 통해 시각화하는 등 다양한 기능을 구현해보며 **IoT와 클라우드가 어떻게 유기적으로 연결되는지를 몸소 체험할 수 있었다.**

특히 Firebase 프로젝트 생성부터 인증 등록, 웹 API 키 획득까지의 설정 과정을 직접 해보면서 Firebase의 구성 요소와 동작 원리를 알게 되었고, **ledState 값에 따라 ESP32의 LED가 켜지고 꺼지는 것을 확인했을 때 즉각적인 반응을 눈으로 보면서 IoT 제어의 기본 개념을 명확히 이해할 수 있었다.**

또한 빛 감지 센서를 이용해 실시간 데이터를 수집하고, 이를 타임스탬프를 기준으로 Firebase에 주기적으로 저장하는 로깅 실습에서는, 데이터가 정해진 구조에 맞게 저장되고 이를 기반으로 **시간 흐름에 따른 센서값 변화 추이를 추적할 수 있다는 점에서 매우 인상 깊었다.** 마지막으로 Firebase Hosting 기능을 이용해 **웹 앱을 실제 배포하고, 브라우저에서 전 세계 어디서나 접속해 데이터를 시각화할 수 있었던 점은 IoT 서비스가 얼마나 쉽게 구현 가능한지를 보여주는 좋은 사례였다고 생각한다.**

이번 실습은 단순한 프로그래밍을 넘어, **IoT 시스템 전체를 설계하고 구성하는 능력**을 키우는 데 큰 도움이 되었고, 향후 다양한 센서를 활용한 응용 프로젝트에 자신감을 갖게 되었다.
