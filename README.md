# 안녕하세요, 지속 가능한 서비스를 추구하는 개발자, 김은혜입니다.

> **"기술 구현을 넘어, 안정적인 운영과 신뢰할 수 있는 서비스를 제공합니다."**
> 시스템의 확장성과 무결성을 유지하며 사용자 중심의 가치를 만드는 데 보람을 느낍니다.

---

## About Me

- 🌱 **현재 학습 중**: 대규모 트래픽 환경에서의 캐싱 전략 및 비동기 아키텍처
- 💬 **이런 주제로 편하게 물어보세요**: Spring Boot / Spring Security / API 성능 최적화 / 인증(SSO, OAuth2)
- 👯 **협업하고 싶은 분야**: 안정적인 백엔드 시스템 설계, 인프라 자동화
- ⚡ **Fun fact**: 장애를 만나면 일단 로그부터 열어봅니다.

---

## Tech Stack

### Backend & Frameworks
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=spring-security&logoColor=white)
![Spring Batch](https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

### Cloud & DevOps & Infra
![OpenStack](https://img.shields.io/badge/OpenStack-EB192D?style=flat-square&logo=openstack&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Database & Security
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-000000?style=flat-square&logo=keycloak&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-3D4521?style=flat-square&logo=oauth&logoColor=white)

---

## Featured Projects

### 1. OpenSource Keycloak 기반 SSO(통합 인증) 서버 구축
**설명**: 교내 파편화된 8개 웹 서비스의 계정 관리를 일원화하기 위한 OAuth2/OIDC 표준 기반 통합 인증 서버 구축

**주요 역할 & 성과**
- Keycloak 커스터마이징을 통한 학교 이메일 인증 및 매직링크 기능 확장 개발
- 약 300명의 실사용자 대상 서비스 안정적 운영 및 사용자 접근 가이드 작성
- 보안성 및 확장성을 높여 시스템 접근 무결성 확보

### 2. IDE 이벤트 분석 백엔드 & API 성능 최적화 (KCC2025 논문 게재)
**설명**: 학생들의 프로그래밍 활동(코드 수정, 빌드/실행 이벤트)을 기록·시각화하여 학습 과정을 평가하는 분석 백엔드 시스템

**주요 역할 & 성과**
- 수백만 건 데이터 누적으로 발생한 **API 9초 지연 및 타임아웃 장애 해결**
- 운영 로그 분석 기반 병목 구간 도출 후 **인메모리 캐싱** 및 **CPU 바운드 작업의 비동기 스레드 풀 분리** 적용
- 학기 중 장애 없는 안정화 달성, 교육적 유용성을 인정받아 **KCC2025 학술대회 논문 게재**

### 3. 안전 특화 부동산 정보 서비스
**설명**: 치안 인프라(CCTV, 가로등 등) 데이터 매핑 및 AI 기반 매물 안전 종합 분석 브리핑을 제공하는 백엔드 시스템

**주요 역할 & 성과**
- Spring Security + JWT 기반 무상태(Stateless) 인증 체계 구축
- Spring AI 및 LLM 연동을 통한 실시간 매물 안전 요약 브리핑 RESTful API 설계
- Spring Batch 기반 배치 잡으로 CCTV·가로등·보안등 등 치안 인프라 데이터를 주기적으로 수집·적재하는 파이프라인 구축
- Docker 컨테이너 기반으로 애플리케이션을 배포하고 Nginx 리버스 프록시 설정을 통해 서비스 운영 환경 구성

### 4. 중고 노트북 신뢰 거래 플랫폼 (검수 도메인 백엔드 & AI 기반 자동 진단)
**설명**: 중고 노트북 거래의 고질적 문제인 "사양 허위 기재"를 막기 위해, 판매자가 올린 증빙(스크린샷·진단 파일)을 AI OCR 및 자동 파싱으로 검증해 신뢰도 있는 검수 결과를 제공하는 백엔드 시스템 구축

**주요 역할 & 성과**
- 검수(Inspection) 도메인을 엔티티 설계부터 API 8종, 재검수(reinspection) 요청·처리, 증빙 업로드·삭제까지 전 주기 단독 담당 개발
- Naver Clova OCR API를 연동해 스크린샷에서 시스템 사양을 자동 추출하는 파이프라인을 구축하고, 인식 실패 시 그레이스케일·명암 대비 보정으로 재시도하는 이미지 전처리 로직 구현
- dxdiag(TXT/XML), 배터리 리포트(HTML) 등 포맷이 다른 3종의 진단 파일 파서를 각각 설계하고, 실제 파일 기반 통합 테스트로 파싱 신뢰성 검증
- OCR·파일 파싱 결과를 필드 단위로 대조해 값 충돌을 자동 감지하고, AI 추출이 실패해도 판매자가 직접 값을 채우는 수동 확인 플로우로 자동 전환되도록 설계해 서비스 중단 없는 검수 흐름 확보

---

## Experience & Education

- **대학 연합 IT 동아리 (멋쟁이사자처럼)** | 백엔드 개발자 및 팀 프로젝트 리딩
- **전북대 운영체제 연구실** | 교내 학습 플랫폼 관리 및 클라우드 인프라(OpenStack) 운영
- **SSAFY (삼성청년SW아카데미)** | 소프트웨어 전공자 과정 이수

---

## 📫 Contact & Link

<p align="left">
  <a href="mailto:eunhyekim811@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/>
  </a>
  <!-- <a href="https://notion.so/YOUR_NOTION_PAGE">
    <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/>
  </a> -->
  <a href="https://github.com/eunhyekim811">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
  </a>
</p>
