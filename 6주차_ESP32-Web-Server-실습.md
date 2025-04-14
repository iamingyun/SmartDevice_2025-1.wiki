# 6주차 실습
오늘은 ESP32 WiFi 모드를 사용하여 웹서버 구현을 해볼 것이다.

## ESP32 WiFi 모드란?
ESP32는 강력한 Wi-Fi 기능을 내장하고 있어서, 무선 네트워크에 연결하거나 자체적으로 Wi-Fi 네트워크를 생성할 수 있다. 이 기능을 통해 다양한 IoT 응용이 가능해지는데, 크게 **STA 모드(Station 모드)** 와 **AP 모드(Access Point 모드)** 로 구분된다.

## STA 모드 (Station Mode)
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