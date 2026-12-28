# 안녕하세요, 백엔드 개발자 김은혜입니다.

<p align="left">
  <a href="mailto:eunhyekim811@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/>
  </a>
  <!-- <a href="https://notion.so/YOUR_NOTION_PAGE">
    <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/>
  </a> -->
  <a href="https://canva.link/zsgo5sfe5i8ases">
    <img src="https://img.shields.io/badge/Portfolio-4A5CC7?style=flat-square&logo=readthedocs&logoColor=white"/>
  </a>
  <a href="https://github.com/eunhyekim811">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
  </a>
</p>

> **"느린 응답은 줄이고 어긋난 데이터는 막아, 안정적인 서비스를 만듭니다."**

설계부터 운영·유지보수까지 시스템을 끝까지 책임지는 개발자가 되겠습니다.

---

## About Me

- 💬 **이런 주제로 편하게 물어보세요**: Spring Boot / Spring Security / API 성능 최적화 / 동시성·결제 정합성 / 인증(SSO, OAuth2)
- 👯 **협업하고 싶은 분야**: 안정적인 백엔드 시스템 설계, 인프라 자동화
- ⚡ **Fun fact**: 장애를 만나면 일단 로그부터 열어봅니다.

---

## Tech Stack

### Backend & Frameworks
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Batch](https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

### Database & Security
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-000000?style=flat-square&logo=keycloak&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-3D4521?style=flat-square&logo=oauth&logoColor=white)

### Cloud & DevOps & Infra
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![OpenStack](https://img.shields.io/badge/OpenStack-EB192D?style=flat-square&logo=openstack&logoColor=white)

### Frontend & Collaboration
![Vue 3](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

---

## Featured Projects

### 1. JEduTools — 전북대 SW 교육 플랫폼
`2024.04 ~ 2025.12` · [Organization](https://github.com/JBNU-JEduTools) · [Service](https://jedutools.jbnu.ac.kr/)

#### JIGSSO — Keycloak 기반 통합 로그인(SSO)
교내에 파편화된 8개 서비스의 계정을 일원화한 OAuth2/OIDC 표준 기반 통합 인증 서버

- 학교 구글 계정·이메일 매직링크 로그인 지원, 학교 도메인만 가입 허용
- Keycloak 커스터마이징·한국어화·운영·문서화 담당
- 약 300명의 실사용자 대상 서비스 안정적 운영

#### STORY Engine — 코딩 학습 로그 분석 백엔드 · [GitHub](https://github.com/JBNU-JEduTools/JCode-Watcher)
학생의 코드 수정·빌드·실행 과정을 수집해 학습 현황을 통계와 그래프로 제공 (FastAPI 백엔드 API 전체 담당)

- 수백만 건의 데이터 누적으로 지연·타임아웃이 발생한 **API 응답을 최대 9초 → 4초로 단축**
  - N+1 쿼리 제거, 필요한 컬럼만 조회
  - 읽기 전용 결과에 TTL 캐시(10분) 직접 구현
  - CPU 연산을 `asyncio.to_thread`로 분리해 이벤트 루프 블로킹 해소
- 학기 중 장애 없는 안정화 달성
- **KCC 2025 학부생 논문·포스터 발표 (제1저자)**

### 2. PeachTalk — AI 버추얼 아이돌 1:1 대화 팬 서비스
`2026.10 ~ 2026.11` · 백엔드(Spring Boot) 담당 · [GitHub](https://github.com/eunhyekim811/peachtalk)

`Spring Boot` `PostgreSQL` `Redis` `AWS S3` `토스페이먼츠`

- 구독·결제(정기 갱신, 해지, 환불, 빌링키 AES-256-GCM 암호화), 플랜별 사용량 한도, 인증·회원 기능 개발
- **결제·환불 응답 유실 시 이중 처리 방지**: 기록을 먼저 저장 → DB 잠금 밖에서 멱등키로 PG 호출 → 스케줄러가 결과 재확인
- **동시 요청 정합성 확보**: 조건부 UPSERT와 요청 키 UNIQUE 제약으로 한도 초과·중복 차감 차단
- 회원 행 잠금 후 상태를 재확인해, 탈퇴와 구독 시작이 겹칠 때 탈퇴 회원에게 결제되는 문제 방지

### 3. LumiRoom — 공공데이터 기반 매물 안전 정보 서비스
`2026.05 ~ 2026.06` · 백엔드 + 프론트엔드 + 배포 · [GitHub](https://github.com/eunhyekim811/lumiroom-back)

`Java 21` `Spring Boot` `Spring Batch` `Spring AI` `MyBatis` `MySQL(Spatial)` `Redis` `Vue 3` `Docker` `Nginx`

- CCTV·가로등·보안등·치안시설 데이터 수집 배치: 좌표 변환, 이상값 제외, upsert로 중복 없는 재적재
- **AI 안심 브리핑(RAG)**: 서버가 직접 치안 뉴스를 검색해 인프라 통계와 함께 LLM에 전달, 구조화된 응답 수신
- Spring Security + JWT + Redis 인증 (Refresh Token 교체, Access Token 블랙리스트)
- 조회 최적화: 4개 테이블에 걸친 실시간 공간 연산을 가로등 1개로 줄이고, 나머지는 사전 집계 테이블 조회

### 4. LIMIT — 중고 전자기기 상태 검증 거래 서비스
`2026.07 ~ 2026.08` · 검수 도메인 백엔드 담당 · [GitHub](https://github.com/eunhyekim811/LIMIT)

`Java 21` `Spring Boot 4` `JPA` `CLOVA OCR` `Jsoup` `AWS S3`

- 검수 도메인의 엔티티 설계부터 API 8종, 재검수 요청·처리, 증빙 업로드·삭제까지 단독 개발
- 스크린샷(OCR)·dxdiag·배터리 리포트 결과를 14종 필드로 취합하고 값 충돌 자동 감지
- **OCR 파서 재설계**: 좌표(centerY) 기반으로 라벨·값을 매핑해 인식 순서·줄바꿈 문제 해결
- 필드 다수 누락 시 그레이스케일·명암 보정 후 1회 재시도, AI 추출 실패 시 수동 입력으로 전환
- 실제 진단 파일 기반 통합 테스트로 파싱 신뢰성 검증

---

## Experience & Education

| 기간 | 내용 |
| --- | --- |
| 2026.01 ~ | 삼성청년SW·AI아카데미(SSAFY) 15기 |
| 2022.03 ~ 2026.02 | 전북대학교 컴퓨터공학부 졸업 (학점 4.26 / 4.5) |
| 2024.09 ~ 2024.11 | SW중심대학 멘토링 프로그램 멘토 |
| 2024.04 ~ 2025.12 | **전북대 운영체제 연구실** - 교내 학습 플랫폼 관리 |
| 2024.01 ~ 2024.12 | 멋쟁이사자처럼대학 12기 백엔드 |
| 2023.03 ~ 2025.06 | 전북대 중앙동아리 CPU (컴퓨터 학술 동아리) |

## Awards

| 날짜 | 수상 |
| --- | --- |
| 2026.06 | SSAFY 15기 1학기 성적우수상 (광주 2반 3등) |
| 2024.11 | 오픈소스 SW 아이디어 해커톤 캠프 우수상 |
| 2024.06 | 생성 AI 활용 서비스 SW 개발 공모전 장려상 |
| 2023.12 | 컴퓨터인공지능학부 작품경진대회 은상 |
