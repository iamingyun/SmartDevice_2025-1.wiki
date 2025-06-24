# 15주차 실습

---

# ✅ 1. Node-RED란?
* Node-RED는 JavaScript 기반의 플로우(Flow)-기반 개발 도구로, 데이터를 처리하고 외부 시스템과 연동할 수 있는 애플리케이션을 브라우저에서 블록처럼 드래그앤드롭하여 구성할 수 있다.

## 🔍 주요 특징

기능 | 설명
-- | --
플로우 기반 UI | 복잡한 로직을 시각적으로 설계 가능 (드래그 & 드롭 방식)
수많은 노드(Node) | HTTP, MQTT, WebSocket, Database, GPIO 등 다양한 입출력 노드
로직 처리 가능 | 조건문, 함수(JavaScript 코드), 반복 등 로직 처리 가능
확장성 | npm을 통해 커스텀 노드 추가 가능
웹 기반 편집기 | 로컬 또는 원격에서 웹 브라우저로 접근 가능


## 🔍 Node-RED는 어떤 데서 쓰일까?

1. IoT 시스템 구축: 센서 데이터를 받아서 분석/저장하거나 자동화 제어
2. 홈 오토메이션: 스마트 홈 기기 연동 (예: 온도센서 → 에어컨 제어)
3. 웹 서비스 중개: API 데이터 가공, API 게이트웨이 역할
4. 모니터링 시스템: 서버 상태, 기기 상태 실시간 시각화

---

# 1. 실습 전 준비

### 1. https://nodejs.org/en/download 에서 Node.js 다운로드 및 설치한다.
![image](https://github.com/user-attachments/assets/beccd9a8-ab35-4c1e-82dd-b81ebb9242cc)

### 2. cmd에 npm install -g --unsafe-perm node-red 입력 후 node-red 작성 http://127.0.0.1:1880/ <- URL 실습 페이지 실행
![image](https://github.com/user-attachments/assets/29f72436-d230-4e51-864c-64602abf5e37)
![image](https://github.com/user-attachments/assets/947f87df-b7be-4f13-b85c-fefa50774ce4)
![image](https://github.com/user-attachments/assets/d0f5ab84-105a-40ba-9171-bd2132a39286)

# ✔ 실습.

---

# 🌐 Node-RED 실습 정리

## ✅ 1. Inject + Debug: 문자열 보내기

**목표:** 문자열을 전송하고 디버그 콘솔에서 출력 확인하기

### 🔧 Inject 노드 설정

* **Payload:** `string`
* **값 입력:** `"Hello, Node-RED!"`

### 🐞 Debug 노드 설정

* **출력값:** `msg.payload`

### 🔗 노드 연결

```
[Inject] → [Debug]
```

### ▶ 실행 방법

* Inject 노드 왼쪽 버튼 클릭
  → 오른쪽 Debug 패널에서 **"Hello, Node-RED!"** 출력 확인

---

## ✅ 2. msg 객체 전체 확인하기

**목표:** payload와 topic을 함께 전송하여 msg 객체 전체 구조 확인

### 🔧 Inject 노드 설정

* **Payload:** `string` → `"Sensor Value"`
* **Topic:** `"sensor/temp"`

### 🐞 Debug 노드 설정

* **출력값:** `complete msg object`

### 🔗 노드 연결

```
[Inject] → [Debug]
```

### ▶ 실행 방법

* Inject 노드 클릭
  → Debug 패널에서 `msg.payload`, `msg.topic` 등 전체 구조 확인

---

## ✅ 3. Function 노드로 값 가공하기

**목표:** 숫자 10을 받아 Function 노드에서 2배로 가공 후 출력

### 🔧 Inject 노드 설정

* **Payload:** `number` → `10`

### 💡 Function 노드 설정

```javascript
msg.payload = msg.payload * 2;
return msg;
```

### 🐞 Debug 노드 설정

* **출력값:** `msg.payload`

### 🔗 노드 연결

```
[Inject] → [Function] → [Debug]
```

### ▶ 실행 방법

* Inject 노드 클릭
  → Debug 패널에서 **20** 출력 확인

---

## 실습 결과
![image](https://github.com/user-attachments/assets/36f5f40d-d30f-47cc-b6b8-c14b1278130b)
![image](https://github.com/user-attachments/assets/aefcc929-7e12-4c97-ac75-6a0f3662a371)
