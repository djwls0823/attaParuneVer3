# 🍽️ AttaParune (아따빠르네)

> 회사 식대 포인트를 활용한 식당 예약 및 결제 서비스

## 📌 프로젝트 소개

식당 예약 서비스(테이블링)와 회사 식대 관리 시스템(식권대장)을 결합한 식당 예약 및 포인트 기반 결제 플랫폼입니다.

짧은 점심시간 동안 발생하는 대기 시간과 결제의 불편함을 줄이기 위해 식당 예약 기능과 회사에서 지급한 식대 포인트를 활용한 결제 시스템을 제공하는 것을 목표로 합니다.

학원 교육 과정에서 진행한 팀 프로젝트로, 백엔드와 프론트엔드 개발자가 협업하여 서비스를 구현했습니다. 또한 학원에서 제공한 Docker 기반 배포 환경에서 HTTPS를 적용하여 외부 접속이 가능한 환경을 구성했습니다.

---

## 🛠 기술 스택

### Backend
- Java
- Spring Boot
- Spring Security
- MyBatis (2차 프로젝트)
- JPA (3차 프로젝트)
- Swagger

### Database
- MariaDB

### Collaboration
- GitHub
- Notion
- Slack

---

## 🏗 서비스 구조

- **사용자**: 식당 조회, 예약, 결제, 함께 결제, 주문 내역 확인
- **식당 관리자**: 메뉴 및 식당 정보 관리, 예약 관리
- **회사 관리자**: 사원 관리 및 식대 포인트 지급
- **시스템 관리자**: 식당 및 회사 관리

---

## 🔄 서비스 흐름

사용자 → 식당 조회 → 예약 및 주문 → 포인트 결제 → 주문 내역 확인

---

## 🧩 주요 기능

- 사용자 및 관리자 권한에 따른 기능 제공
- 회사 식대 포인트를 활용한 결제
- 식당 조회 및 예약
- 여러 사용자가 함께 결제할 수 있는 공동 결제 기능
- 회사 관리자의 사원 및 포인트 관리

---

## 🙋‍♂️ 담당 역할

### 📊 사용자 기능
- 메인 화면에서 식당 목록을 조회하는 기능 구현
- 식당의 별점 및 리뷰 등을 기준으로 식당 정보 제공
- 사용자의 진행 중인 주문 및 주문 내역 조회 기능 구현

### 💳 결제 및 포인트 기능
- 여러 사용자가 함께 결제할 때 승인 요청 기능 구현
- 회사 관리자의 사원 포인트 지급 기능 개발

### 🛠 관리자 기능
- 회사 관리자 페이지에서 직원 및 포인트 관리 CRUD 기능 구현
- 식당 관리자 페이지에서 음식점 이미지 등록 및 수정 기능 구현

### 🔐 배포 및 보안
- Let's Encrypt를 활용한 SSL 인증서 발급
- Spring Boot 설정을 수정하여 HTTPS 통신 환경 구성
- 사용자와 서버 간 통신을 암호화하여 데이터 보호

### 🔍 기술적 구현 포인트
- Spring Security를 활용한 역할 기반 인증 및 인가 처리
- 예외 처리 구조를 통한 API 응답 일관성 유지

---

## 🚨 트러블슈팅

### HTTPS 적용 과정에서 발생한 포트 설정 문제

HTTPS 적용 후 배포 환경에서 도메인으로 접속했을 때 정상적으로 연결되지 않는 문제가 발생했습니다.

당시 로컬 개발 환경에서는 Spring Boot 애플리케이션이 8080 포트를 사용하고 있었지만, 학원에서 제공한 Docker 기반 배포 환경에서는 외부 접근 포트가 별도로 지정되어 있었습니다.

해당 프로젝트의 외부 접근 포트는 5232였으며, 외부 포트와 Spring Boot 애플리케이션의 내부 포트인 8080을 구분해야 했습니다.

**문제 해결 과정**
- 로컬 개발 환경과 배포 환경의 포트 구조 차이 확인
- 외부 접근 포트 5232와 내부 애플리케이션 포트 8080의 관계 파악
- 배포 환경에 맞게 HTTPS 관련 설정을 조정하여 접속 문제 해결

이 경험을 통해 로컬 환경에서 정상적으로 동작하는 설정이 실제 배포 환경에서는 다르게 적용될 수 있다는 점을 배웠습니다.

---

## 🖼 실행 화면

### 메인 화면

<img src="https://github.com/user-attachments/assets/192ee4d0-5c41-49e4-971d-f0f6faa5dc8e" width="200"/>

> 식당 리스트를 별점순 및 리뷰순으로 조회할 수 있는 메인 화면

### 주문 내역

<img src="https://github.com/user-attachments/assets/2fbf7d4b-c5a7-49d2-9dea-8d755e134076" width="200"/>
<img src="https://github.com/user-attachments/assets/4384a4f2-5ae7-4628-b86c-b9f71883a06e" width="200"/>

### 함께 결제

<img src="https://github.com/user-attachments/assets/c16bd081-33e9-4cbc-a2f2-13a7c7197926" width="200"/>
<img src="https://github.com/user-attachments/assets/b7f6a936-7f87-4501-9027-22d527d1ddac" width="200"/>

### 관리자 페이지

<img src="https://github.com/user-attachments/assets/a3dc12e5-f338-44a7-932b-f869feeb520e" height="300"/>

> 회사 관리자 페이지

<img src="https://github.com/user-attachments/assets/a79c61d7-84d6-4318-b07c-c1eaf0914402" height="300"/>

> 식당 관리자 페이지

---

## 📎 Links

- Team Notion: https://spectacular-polyester-0b5.notion.site/atta-parune-1ec6d625693f802cb1ace897caf0e629
- Repository: https://github.com/djwls0823/attaParuneVer3
