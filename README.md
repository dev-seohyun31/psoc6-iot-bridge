# psoc6-iot-bridge

PSoC 6 MCU와 Spring Boot 서버를 MQTT로 연결하는 레퍼런스 구현체입니다.

Infineon PSoC 6 보드에서 센서 데이터를 수집하고,
MQTT 브로커를 통해 Spring Boot 서버로 전송,
REST API로 외부에 노출하는 전체 스택을 다룹니다.

## Stack

**Firmware**
- Infineon PSoC 6 (CY8CKIT-062-WIFI-BT)
- ModusToolbox 3.x
- FreeRTOS
- MQTT (Eclipse Paho)

**Server**
- Java 17
- Spring Boot 3.x
- Spring Integration MQTT
- REST API

## Architecture
```
[PSoC 6] --MQTT--> [Broker] --MQTT--> [Spring Boot] --REST--> [Client]
```

## Status

🚧 WIP — 펌웨어 기초 작업 중

## Why this project?

PSoC 6 기반의 MCU-to-Server 전체 스택 레퍼런스가 거의 없습니다.
Java/Spring 백그라운드를 가진 개발자가 임베디드 IoT 스택을 이해하는 데
도움이 되는 레퍼런스를 목표로 합니다.

---

*Maintained by a software engineer working with Infineon ecosystem.*