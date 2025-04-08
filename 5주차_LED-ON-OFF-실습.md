# 5주차 실습
ESP32의 블루투스 시리얼 통신을 활용하여 LED를 원격으로 제어하는 방법 이를 통해 스마트폰이나 다른 블루투스 지원 기기에서 명령을 보내 LED를 켜거나 끌 수 있다.

## ✔ 실습을 위한 준비물
* ESP32 개발 보드
* LED 1개
* 점퍼 와이어

## 회로 연결
<img src="https://github.com/user-attachments/assets/6b86670e-5c89-4e40-98e2-5ce9a49e1be7" width="900" height="450"/>

회로는 이처럼 연결한다.

### 실습 방법
1. ESP32에 장치를 연결하고 코드를 업로드한다. <br>
<img src="https://github.com/user-attachments/assets/57ddb30b-12dc-4141-92ed-6743404a0279" width="600" height="600"/>


```
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

const int ledPin = 22; // LED가 연결된 핀 번호

void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32-BT-LED"); // 블루투스 장치 이름 설정
  Serial.println("Bluetooth Started! Pair with ESP32-BT-LED");

  pinMode(ledPin, OUTPUT); // LED 핀을 출력으로 설정
  digitalWrite(ledPin, LOW); // 초기 상태를 OFF로 설정
}

void loop() {
  if (SerialBT.available()) {
    char incoming = SerialBT.read();
    Serial.write(incoming); // 수신된 데이터를 시리얼 모니터에 출력

    if (incoming == '1') {
      digitalWrite(ledPin, HIGH); // '1'을 수신하면 LED ON
      Serial.println("LED ON");
    } else if (incoming == '0') {
      digitalWrite(ledPin, LOW); // '0'을 수신하면 LED OFF
      Serial.println("LED OFF");
    }
  }
}
```
실습코드이다. <br>

* **블루투스 초기화**: `SerialBT.begin("ESP32-BT-LED");`를 통해 블루투스 장치의 이름을 "ESP32-BT-LED"로 설정하고, 블루투스 통신을 시작한다.

* **LED 핀 설정**: `pinMode(ledPin, OUTPUT);`를 사용하여 LED가 연결된 핀을 출력 모드로 설정하고, 초기 상태를 LOW(꺼짐)으로 설정한다.

* **블루투스 데이터 수신 및 처리**: `SerialBT.available()`를 통해 블루투스 시리얼로부터 데이터가 수신되었는지 확인하고, 수신된 데이터가 '1'이면 LED를 켜고, '0'이면 LED를 끈다.

2. 스마트폰 블루투스에서 "ESP32-BT-LED"라는 이름의 장치와 페어링한다.

3. 터미널 앱에서 1을 전송하면 LED가 켜지고, 0을 전하면 LED가 꺼진다.
    

https://github.com/user-attachments/assets/bb458d26-621a-427a-aedf-fad6aa4d5d6a

위 실습 영상처럼 1을 전송하면 LED가 켜지고, 0을 전송하면 LED가 꺼지는 것을 확인할 수 있다.

> ## 느낀점
이번 실습에서는 ESP32의 블루투스 시리얼 기능을 활용하여 스마트폰에서 명령을 보내 LED를 제어해보았다. 처음에는 블루투스를 활용한 시리얼 통신 개념이 다소 낯설게 느껴졌지만, 직접 스마트폰 앱(예: Serial Bluetooth Terminal)을 통해 ESP32와 연결하고 간단한 문자 명령 0과 1로 LED를 켜고 끄는 것을 확인했을 때 큰 성취감을 느꼈다.

무선으로 제어가 가능하다는 점에서 유선 연결보다 훨씬 자유도가 높고, 실제로 IoT 환경이나 스마트 홈 기술에 어떻게 적용될 수 있을지를 간접적으로 체험할 수 있었다. 또한, 간단한 코드 몇 줄만으로 하드웨어를 원격 제어할 수 있다는 것이 흥미로웠고, 기술의 확장 가능성을 실감했다.

이번 실습을 통해 블루투스를 통한 시리얼 통신 방식에 대한 이해도가 높아졌고, 향후 다른 센서나 액추에이터를 연동한 무선 제어 시스템에도 도전해보고 싶다는 생각이 들었다.