# 👋 안녕하세요, 펌웨어 개발자를 준비하는 고승환입니다

**펌웨어 개발자를 준비하고 있습니다.**

STM32와 ESP32에서 센서 입력과 장치 제어를 구현하고, 라즈베리파이에서 객체 탐지와 사용자 인터페이스를 연동하는 프로젝트를 진행했습니다.

- **관심 분야** STM32 펌웨어, 임베디드 시스템 검증, 온디바이스 AI
- **수상** 교내 차세대 마이크로디그리 SD MD 공모전 대상 · 차세대 디스플레이 분야 교과목 구성 제안

## 🧠 주요 프로젝트

| 프로젝트 | 구현 내용 | 맡은 역할 |
| --- | --- | --- |
| [**STM32 회전체 안전 모니터링**](https://github.com/gosh020401-prog/firmware_project) | STM32F411 두 대를 이용한 진동·소음 감시 및 모터 정지 시스템 | 릴레이 구동 및 모터 전원 ON/OFF 제어, 이상 진동·비상 정지 조건과 연동 |
| [**Jetson·ESP32 음악 스트리밍 스피커**](https://github.com/gosh020401-prog/bluetooth-speaker) | Jetson에서 Wi-Fi/TCP로 음원을 전송하고 ESP32 스피커에서 재생 | MySQL 기반 회원·기기·요금제·음원 DB 설계 및 C API 작성, 조이스틱 음량·버튼 재생 제어 |
| [**CCTV 객체 탐지·추적**](https://github.com/gosh020401-prog/project) | Raspberry Pi 5를 활용한 카메라 영상 기반 객체 탐지·추적 시스템 | 데이터 수집 및 라벨링, YOLO 기반 탐지 모델 구현, PySide6 관제 UI 구현 |

## 🛠 기술 스택

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

| 분야 | 사용 기술 |
| --- | --- |
| 펌웨어 | STM32 HAL, Arduino ESP32, GPIO, ADC, PWM |
| 임베디드 시스템 | Jetson·Embedded Linux, Raspberry Pi, TCP/IP, I2C, I2S |
| 영상 처리·UI | YOLO, OpenCV, PySide6(Qt for Python) |
| 데이터베이스 | MySQL, 스키마 설계, C 연동 |
