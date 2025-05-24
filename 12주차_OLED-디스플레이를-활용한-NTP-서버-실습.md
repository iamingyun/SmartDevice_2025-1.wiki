# 12주차 실습
* NTP 서버로부터 시간 정보를 얻을 수 있다.
* ESP32를 활용해 NTP 서버에서 시간을 가져와 OLED 디스플레이에 표시하는 디지털 시계를 만들어보자.

### 🔍 실습을 위한 준비물
* ESP32
* ESP32 확장 실드
* OLED 디스플레이

### 🔹 회로 연결
![image](https://github.com/user-attachments/assets/ef4f9967-c743-4e8a-aa08-5c515618cc33)

# ✔ 실습1. OLED 디스플레이에 "Hello, World!"을 출력해보자.
### 1. `Adafruit SSD1306` 라이브러리와 `Adafruit GFX` 라이브러리 두 가지 라이브러리를 설치하여 준다.

<img src="https://github.com/user-attachments/assets/b36f5263-40a8-4730-be30-8c34af2d674a" width="350" height="300"/>
<img src="https://github.com/user-attachments/assets/d5a849cd-b2dd-42b3-beba-5c66464dfc90" width="700" height="300"/>


### 2. 아래 코드를 업로드한다.

### 실습 코드

```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```

### 실습 결과
<img src="https://github.com/user-attachments/assets/6db00845-7a22-4a02-bfc4-43065977b76b" width="350" height="350"/>


* 코드를 ESP32에 업로드하면 OLED에 문자를 보여준다.

---

# ✔ 실습2. NTP 정보를 활용한 디지털시계
* NTP 정보를 활용하여 ESP32에서 시간 동기화를 수행하거나 시간 기반 작업을 수행할 수 있다.
* 현재 시간을 NTP서버에서 받아와 OLED에 표시하는 디지털시계를 구현해보자.

### 실습 코드

```cpp
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

### 실습 결과

https://github.com/user-attachments/assets/410299d3-0480-46bc-9e18-577505fc04de

* 상단에 시간을 표시하고 하단에 날짜와 요일을 표시하는 시계로 동작하게 된다.

---

> ## 느낀점
* 이번 ESP32와 OLED 디스플레이를 활용한 실습을 통해 IoT 기기의 기본적인 동작 원리를 이해할 수 있었다. 
* 처음에는 Adafruit_SSD1306과 Adafruit_GFX 라이브러리를 설치하고, 간단히 “Hello, World!”를 OLED에 출력해 보면서 작은 디스플레이를 제어하는 재미를 느꼈다. 이후 NTP 서버를 통해 현재 시간을 받아와 OLED에 시계 형태로 출력하는 실습에서는 네트워크 연결과 시간 동기화의 중요성을 깨달았다.
* 시간 정보를 OLED 상단에 출력하고 날짜와 요일을 하단에 표시하면서 디지털시계의 UI 구성과 데이터를 처리하는 과정을 경험할 수 있었다.
* 코드를 수정하고 업로드하면서 오류를 해결하는 과정에서 문제해결 능력이 길러졌다.
* 단순한 실습이었지만 실생활에 적용할 수 있는 기술을 익힐 수 있어 의미 있었다.
* 앞으로 더 복잡한 IoT 프로젝트에도 도전해보고 싶다는 생각이 들었다.
