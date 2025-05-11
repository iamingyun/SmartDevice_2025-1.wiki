# 9주차 실습
초음파 센서는 음파 파동을 사용하여 거리를 측정하는 센서이다.
초음파 센서를 ESP32에 연결해 거리를 측정해보자

---

## ✅ **MQTT** 란?
* **MQTT는 Message Queuing Telemetry Transport**의 약자로, Machine-to-Machine(M2M) 및 Internet of Things(IoT) 응용 프로그램을 위해 설계된 경량 프로토콜이다.
* 사물인터넷(IoT) 기기 간 신속하고 효율적인 메시지 교환을 위해 설계되었음.
* 핵심 개념은 **발행(Publish) / 구독(Subscribe)** 모델이다.

### 🧩 구조 구성

1. **브로커 (Broker)**

   * MQTT 통신의 중심 허브 역할. 모든 메시지는 브로커를 통해 전달됨.
   * 예: Mosquitto, HiveMQ 등

2. **클라이언트 (Client)**

   * 센서, 모바일 앱, 서버 등 MQTT에 연결된 장치.
   * **Publish**: 데이터를 전송
   * **Subscribe**: 원하는 주제(Topic)를 구독하여 메시지를 수신

### 🔁 동작 과정 예시

<img src="https://github.com/user-attachments/assets/4f2590e7-99f2-4b5a-b274-fc303b94d96a" width="600" height="300"/>


1. **센서 (Publisher)**

   * 온도 센서가 24℃를 측정하고
   * `temperature`라는 토픽(topic)에 데이터를 발행(Publish)함

2. **브로커 (Broker)**

   * 이 데이터를 받아서
   * `temperature` 토픽을 **구독(Subscribe)** 중인 모든 클라이언트에게 전달함

3. **클라이언트들 (Subscribers)**

   * 스마트폰이나 서버 같은 장치들이
   * `temperature` 토픽을 구독하고 있어서
   * 자동으로 24℃ 데이터를 **받음**
> MQTT는 **비동기 방식**이라 실시간성도 뛰어나고, 저전력 환경에서도 효율적으로 작동한다.


### 📌 한 줄 요약:

센서가 데이터를 **보내면**, 브로커가 받아서, 구독 중인 **모든 기기에 전달**해주는 방식이다.

---

### 🌍 MQTT 사용 사례

#### 🏠 1. 스마트 홈

* 센서(온도, 습도, 움직임 등) → 홈 서버로 데이터 전송
* 조명, 가전 제어: 휴대폰 앱에서 MQTT로 명령 → 가전제품 제어

#### 🏭 2. 산업 자동화

* 공장 기계 상태 모니터링, 온도/압력 등 실시간 전송
* 이상 발생 시 즉시 알림 전달 및 자동 제어

#### 🚗 3. 차량 모니터링

* 차량의 속도, 위치, 배터리 상태 등을 MQTT로 전송 → 실시간 관제

#### 🌱 4. 스마트 농업

* 토양 습도, 온도 센서를 통해 데이터 전송
* 자동으로 물 주기, 온실 온도 조절 등 제어 가능

#### 💡 5. 에너지 관리

* 스마트 계량기 데이터 수집
* 전력 사용 패턴 분석 및 제어

---

## HTTP vs MQTT 비교

항목 | HTTP | MQTT
-- | -- | --
사용 사례 | 웹 애플리케이션, API | IoT, 실시간 메시징
프로토콜 | 요청-응답 | 게시-구독
통신 방식 | 동기 통신 | 비동기 통신
연결 유지 | 요청 후 연결 종료 | 연결 유지 가능
대역폭/리소스 | 높음 | 낮음
메시지 크기 | 큰 메시지 전송 가능 | 작은 메시지에 최적화
확장성 | 서버 확장성 제한 | 수백만 클라이언트 지원 가능
신뢰성 | 데이터 손실 가능 | 다양한 QoS 지원, 데이터 신뢰성 보장
보안 | 별도 보안 추가 필요 | SSL/TLS 지원

---

# ✔ 실습1. 초음파 센서 거리 측정
### :bookmark_tabs: 실습 목적
* MTQQ를 활용한 IoT 서비스 구성

### :mag: 실습을 위한 준비물

* ESP32 개발 보드
* ESP32 확장 실드
* 초음파 센서
* 능동 부저

### 🔹 회로 연결

<img src="https://github.com/user-attachments/assets/05ed007a-60f2-4777-8dc6-c431576b8355" width="900" height="450"/>

ESP32 핀 | 초음파 센서 핀
-- | --
D12 | Trig (S)
D14 | Echo (S)
5V | Vcc
GND | GND

* **Trig 핀**: 초음파 신호 송신 (Output)
* **Echo 핀**: 반사된 초음파 수신(Input)
* **거리 계산**: Echo 핀으로 들어오는 신호 시간을 측정하여 거리 계산

### 실습 코드

```cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

---

### 실습 결과
https://github.com/user-attachments/assets/51dc6506-931f-4589-a4f3-ceb56f1188f6

* 1초마다 초음파센서와 물체 사이의 거리가 출력된다.

# ✔ 실습2. 초음파센서값 Publish
* 초음파 센서 데이터를 발행하는 Publisher를 만들어보자.

### ✅ **주요설정**
* **WiFi 정보 설정**: SSID, PASSWORD 수정
* **MQTT 서버 주소 설정**
* MQTT Client 객체 생성
* 고유한 Client ID 생성 후 서버 연결

## 실습 방법

### 1. 라이브러리에서 ` "PubSubClient by Nick O'Leary" ` 를 검색하고 설치한다.
<img src="https://github.com/user-attachments/assets/e7a2325a-fd16-4831-b55f-8a3edc1c15b4" width="300" height="300"/>

### 2. https://mqtt-explorer.com/ 에서 자신의 환경에 맞게 설치한다.
![image](https://github.com/user-attachments/assets/0905ae78-a0fd-41b5-ad92-535b328cc587)

### 3. Topic에 `user1/esp32/ultra`를 입력 후 Publish한다.
![image](https://github.com/user-attachments/assets/8d9c51e2-c4c3-4e9a-b0b1-fcfd7d0d28ba)

### 4. 아래 실습코드를 업로드한다.

``` cpp
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```

---

### 실습 결과

https://github.com/user-attachments/assets/69e33781-f4e5-4c20-bd6d-f7801fe56759

* 실시간 거리 값을 그래프로 확인할 수 있다. 

# ✔ 실습3-1. 능동 부저 제어
* 능동 부저는 전기 신호를 가지고 직접 소리를 발생시키는 부저이다. 
* ESP로 부저를 켜고 끄는 간단한 예제를 실행해보자

### :mag: 실습을 위한 준비물

* ESP32 개발 보드
* ESP32 확장 실드
* 능동부저

### 🔹 회로 연결

<img src="https://github.com/user-attachments/assets/1e072b27-1018-4517-a1e7-c6a3df4f1dd5" width="900" height="450"/>

ESP32 핀 | 능동 부저 핀
-- | --
D2 | S
5V | Vcc
GND | GND

### 실습 코드

```cpp
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

### 실습 결과

https://github.com/user-attachments/assets/9fbd2e0a-c2eb-4890-8ad8-612c45878411

* 규칙적으로 삐 소리가 나는 것을 볼 수 있다.

# ✔ 실습3-2. 능동 부저 제어 (Subscribe 만들기)
* 실습3-1 순서를 따라하고 아래 실습 코드 업로드한다.
* Topic은 `"user1/esp32/buzzer"` 구독


### 실습 코드
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

---

### 실습 결과

https://github.com/user-attachments/assets/cbbb1b19-9f84-40e3-bcd1-a61b623d8b69

* 메시지 창에 1 입력시 부저가 켜지고, 0 입력시 부저가 꺼지는 것을 볼 수 있다.

---

> ## 느낀점
이번 실습을 통해 IoT 시스템의 기본적인 센서 데이터 수집과 MQTT를 활용한 실시간 데이터 송수신, 그리고 외부 장치 제어 과정을 직접 경험할 수 있었다. 초음파 센서를 이용해 1초마다 거리 데이터를 측정하고 이를 MQTT를 통해 `user1/esp32/ultra` 토픽으로 전송하여 MQTT Explorer에서 실시간으로 거리 값을 확인했을 때, 센서와 클라우드 간 데이터 흐름을 직관적으로 이해할 수 있었다. 특히 그래프를 통해 거리 변화가 시각적으로 표현되는 것을 보며 IoT 시스템이 데이터를 어떻게 활용하고 모니터링할 수 있는지 체감할 수 있었다.

또한, 능동 부저를 활용한 실습에서는 센서와 액추에이터가 결합된 IoT 시스템의 동작 원리를 더 잘 이해하게 되었다. 주기적으로 부저가 울리는 실습은 단순 반복 동작을 구현하는 연습이 되었고, MQTT 메시지를 통해 부저를 제어하는 과정에서는 원격 제어의 기본 개념을 명확히 익힐 수 있었다. 메시지 창에 1이나 0을 입력해 부저의 상태를 제어하는 과정은 간단하지만 매우 인상 깊었고, 실제 IoT 장치들이 어떻게 외부 명령에 반응하는지 실감할 수 있는 좋은 기회였다.

전체적으로 하드웨어와 소프트웨어, 네트워크가 융합된 시스템을 직접 구성해보며 IoT의 구조와 가능성에 대해 한층 더 깊이 이해하게 되었고, 앞으로의 프로젝트나 학습에 큰 도움이 될 수 있을 것 같다.