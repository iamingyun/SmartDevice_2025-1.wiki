# 6주차 실습
오늘은 ESP32 WiFi 모드를 사용하여 웹서버 구현과 내장 LED 제어하는 웹서버 실습을 해볼 것이다.

## :bookmark_tabs: 실습 목적
* ESP32가 Wi-Fi 네트워크에 접속하여 IP 주소를 할당받고, 브라우저에서 접근 가능한 웹 서버를 구동하는 방법을 익힌다.
* ESP Async WebServer 및 Async TCP 라이브러리를 사용하여 웹 페이지에서 버튼 클릭을 통해 ESP32의 내장 LED를 ON/OFF하는 방법을 실습한다.

### 🔍 실습을 위한 준비물
* ESP32
* ESP32 확장 실드
* ESP Async WebServer, Async TCP 라이브러리 (Arduino Library Manager에서 설치)
* Wi-Fi 네트워크 환경

## 🌐 ESP32 WiFi 모드란?
ESP32는 강력한 Wi-Fi 기능을 내장하고 있어서, 무선 네트워크에 연결하거나 자체적으로 Wi-Fi 네트워크를 생성할 수 있다. 이 기능을 통해 다양한 IoT 응용이 가능해지는데, 크게 **STA 모드(Station 모드)** 와 **AP 모드(Access Point 모드)** 로 구분된다.

## 📶 1. STA 모드 (Station Mode)
### ✅ 개념
* **ESP32가 Wi-Fi 클라이언트(사용자 기기)** 로 동작
* 집이나 회사의 기존 Wi-Fi 공유기에 연결됨
* 연결된 상태에서 인터넷 사용 가능하거나, 다른 장치들과 네트워크 내 통신 가능

### ✅ 특징
* 일반 스마트폰이나 노트북처럼 기존 Wi-Fi 네트워크에 접속
* 로컬 IP 주소를 공유기로부터 할당받음
* 인터넷과 연결된 웹서버 구축 시 주로 사용

### ✅ 예시 코드

``` cpp
WiFi.begin("MyWiFi", "MyPassword");

while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.println("Connecting...");
}

Serial.println("Connected with IP:");
Serial.println(WiFi.localIP());
```

### ✅ 사용 예
* 집안 Wi-Fi에 연결한 후, 웹 브라우저로 ESP32 IP 접속
* 센서값 확인용 웹서버, LED 원격제어 등

---

## 📡 2. AP 모드 (Access Point Mode)
### ✅ 개념
* ESP32가 Wi-Fi 공유기 역할을 함
* 스마트폰, 태블릿 등 다른 기기가 ESP32에 직접 연결

### ✅ 특징
* 인터넷 없이도 작동 가능 (로컬 통신 전용)
* SSID 및 비밀번호 직접 설정 가능
* 연결된 장치는 ESP32에서 제공하는 페이지/서비스에 접근 가능

### ✅ 예시 코드

```cpp
WiFi.softAP("ESP32-AccessPoint", "12345678");

IPAddress IP = WiFi.softAPIP();
Serial.println("AP IP address: ");
Serial.println(IP);
```

### ✅ 사용 예
* 캠핑장, 농장, 전기시설 등 Wi-Fi 없는 외부 환경에서 ESP32 직접 제어
* 앱이나 브라우저에서 직접 ESP32에 접속 (인터넷 불필요)
---

## 🔁 STA + AP 동시 모드 (혼합 모드)

ESP32는 **STA + AP 모드 동시 지원**도 가능하다.
즉, 다른 Wi-Fi에 연결되면서도 자체 네트워크를 열 수 있다.

```cpp
WiFi.begin("MyWiFi", "MyPassword");
WiFi.softAP("ESP32-AP", "ap_password");
```

이 모드는 **ESP32를 중간 다리 역할**로 활용할 때 유용하다.

---

<html>
<body>

## **STA 모드 vs AP 모드 비교**

항목 | STA 모드 | AP 모드
-- | -- | --
역할 | Wi-Fi 클라이언트 | Wi-Fi 공유기
인터넷 접속 | 가능 | 불가능(기본)
사용 환경 | 기존 네트워크 환경 | 독립적인 환경 (외부, 현장 등)
연결 장치 | ESP32 → 공유기 | 스마트폰/PC → ESP32
활용 예 | 웹서버, 클라우드 연결 | 로컬 제어, 오프라인 제어

<!--EndFragment-->
</body>
</html>

## ✔ 실습1. 기본 웹 서버에 "Hello from ESP32!" 출력하는 실습
ESP32를 사용하여 ip주소를 할당받은 후 브라우저에 입력하면 **"Hello from ESP32!"** 를 출력하는 실습을 하자.
웹서버 실습을 하기에 앞서 웹서버 개념에 대해서 알아보자
### 웹서버란?
웹서버는 클라이언트(브라우저)의 요청을 받아 웹페이지를 제공하는 역할을 한다. ESP32는 간단한 웹서버를 구동해 다양한 센서 정보 제공 및 제어가 가능하다.

---
### 실습 진행

### 1. ESP32를 포트에 연결 후 아래 코드를 업로드한다. 
>(코드에 현재 연결된 와이파이나 연결할 와이파이의 SSID와 와이파이 비밀번호를 입력한다.)

```cpp
#include <WiFi.h>

const char* ssid = "YourSSID"; // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "YourPassword"; // Wi-Fi의 비밀번호를 입력합니다.

WiFiServer server(80);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println(WiFi.localIP());
  server.begin();
}

void loop() {
  WiFiClient client = server.available();
  if (client) {
    client.println("Hello from ESP32!");
    delay(10);
    client.stop();
  }
}
```

### ⚠️ (※ 실습하는 WiFi환경에 맞게 ssid와 password를 설정합니다. ESP32는 2G대역만 지원하므로 5G대역 ssid는 입력하지 않습니다.)

<img src="https://github.com/user-attachments/assets/7851bf4a-f4a1-4306-a055-4e12eec6a410" width="400" height="300"/>

### 2. 성공하면 이처럼 ESP32에 할당된 ip주소가 나오게 된다. 그 후 브라우저에 할당된 ip주소를 입력하게 한다.

---

### 실습 결과

<img src="https://github.com/user-attachments/assets/448c72c8-d0df-49ca-8c68-fbea759ef368" width="400" height="300"/>

* **Hello from ESP32!** 라는 문구를 볼 수 있다.

### ⚠️ 주의사항
* 📶 **핫스팟은 2.4GHz 대역에서만 작동**
    * 아이폰의 경우:
`설정 > 개인용 핫스팟 > 최대 호환성` 옵션을 활성화
* 🌐 **웹 접속은 같은 네트워크(핫스팟)에 연결된 기기에서만 가능**
* 시리얼 모니터에 `. . .`이 계속 뜨면 ESP32가 WiFi 연결하지 못하고 계속 시도 중이라는 것이다.
* 🧠 **와이파이 SSID와 비밀번호를 오타없이 입력했는지 확인한다.(대소문자 구분)**
* 🖥️ 사파리(Safari)에서 접속이 안 될 경우 **Chrome 브라우저 사용 권장**
* 📟 시리얼 모니터를 통해 IP 주소 확인 필수
* 🔌 LED 핀(GPIO2)은 보드마다 동작 여부 다를 수 있음 → 외장 LED 사용 추천
* 🧵 `readStringUntil('\r')`로 한 줄만 읽으므로, 추가 요청 분석이 필요한 경우 `client.readString()`으로 변경 고려

---

## ✔ 실습2-1. 웹 페이지에서 버튼으로 LED 제어하는 실습

### 1. 라이브러리 매니저에서 `ESP Async WebServer` 와 `Async TCP` 를 설치한다.

<img src="https://github.com/user-attachments/assets/a551c1f3-242d-4bbd-8f84-1f32255676a3" width="300" height="300"/>
<img src="https://github.com/user-attachments/assets/9e804a13-9ff2-4a47-8773-6d2ad52796ff" width="300" height="300"/>

### 2. 라이브러리 설치 후 아래 코드를 업로드한다.

```cpp
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

// Replace with your network credentials
const char* ssid = "YourSSID";
const char* password = "YourPassword";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```

---

### 실습 결과
https://github.com/user-attachments/assets/d072c07e-70fe-49c0-a75a-2b961d6c2ee5

* 이처럼 ON/OFF 버튼을 통해서 LED를 제어할 수 있다.

---

## ✔ 실습2-1. 텍스트 기반 내장 LED 제어 웹 서버
* 웹 브라우저에서 http://ESP32_IP/에 접속하면 GPIO 상태를 단순한 텍스트 형식으로 보여주고,
/2/on, /2/off 경로를 통해 GPIO 2번 핀을 ON/OFF 할 수 있다.
* 아래는 HTML이나 CSS 없이 텍스트 기반으로 실습할 수 있도록 변형한 코드이다.

### ✅ 텍스트 기반 코드

```cpp
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

// Wi-Fi 접속 정보
const char* ssid = "네트워크_SSID";
const char* password = "네트워크_비밀번호";

// GPIO 상태 저장 변수
String output2State = "off";
const int output2 = 2;

// 비동기 웹서버 객체 생성
AsyncWebServer server(80);

void setup() {
  Serial.begin(115200);
  delay(3000);

  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW); // 기본 OFF

  Serial.print("Wi-Fi 연결 중: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi 연결됨");
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 페이지 - 현재 상태 표시
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String message = "ESP32 GPIO 제어 페이지\n\n";
    message += "현재 GPIO 2 상태: " + output2State + "\n\n";
    message += "GPIO 2를 ON 하려면 /2/on\n";
    message += "GPIO 2를 OFF 하려면 /2/off\n";
    request->send(200, "text/plain; charset=utf-8", message);
  });

  // GPIO 2 ON
  server.on("/2/on", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(output2, HIGH);
    output2State = "on";
    Serial.println("GPIO 2 ON");
    request->send(200, "text/plain", "GPIO 2 is now ON\n");
  });

  // GPIO 2 OFF
  server.on("/2/off", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(output2, LOW);
    output2State = "off";
    Serial.println("GPIO 2 OFF");
    request->send(200, "text/plain", "GPIO 2 is now OFF\n");
  });

  server.begin();
}

void loop() {
  // 비동기 웹 서버이므로 loop 내용 없음
}
```

## ✅ 한글 깨짐 발생시 해결방법
웹 서버에서 글자 깨짐 현상이 발생한다면 코드 request->send(200, "text/plain;", msg);에서
charset=utf-8을 추가하여 request->send(200, "text/plain; charset=utf-8", msg);변경하여 글자 깨짐 현상을 해결한다.

---

### 실습 결과

<img src="https://github.com/user-attachments/assets/5b3529ef-e5e1-4d37-bc0a-74d3f3477b5b" width="300" height="300"/>

![image](https://github.com/user-attachments/assets/da384755-3ece-42b1-8806-59fb8e06fb83)
![image](https://github.com/user-attachments/assets/453c075c-57a9-457c-886d-1ea210716c0b)
![image](https://github.com/user-attachments/assets/778fdeba-90f1-4526-92ad-dbe971cbd35b)

<img src="https://github.com/user-attachments/assets/d225f36e-c638-4494-a1f0-27540121a316" width="450" height="450"/>

![image](https://github.com/user-attachments/assets/6e3c2c81-92e9-46c8-89d5-327a6717aa20)
![image](https://github.com/user-attachments/assets/c194d9a6-bb58-4c2a-bf91-e0f5f8e15ead)

<img src="https://github.com/user-attachments/assets/2f84f80d-0f8e-408f-9b18-4b78d065b16b" width="450" height="450"/>

이처럼 /2/on, /2/off 경로를 통해 GPIO 2번 핀을 ON/OFF 할 수 있다.

> ## 느낀점
이번 실습을 통해 ESP32가 Wi-Fi에 연결되어 웹 서버를 구동할 수 있음을 확인하였으며, HTML 기반의 간단한 웹 인터페이스를 통해 물리적 장치(내장 LED)를 제어할 수 있음을 체험했다. ESPAsyncWebServer 라이브러리를 사용함으로써 비동기 방식으로 빠르고 효율적인 웹 서버를 구현할 수 있다는 점도 장점이다.

실습 과정에서 HTML 페이지를 직접 구성하고, 요청 URL에 따라 처리하는 방식(GET 요청 처리)을 이해하게 되었으며, 이는 향후 IoT 기기 제어 및 센서 데이터를 웹 상에 시각화할 때 매우 유용할 것으로 판단된다.


