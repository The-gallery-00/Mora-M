# MORA

> 명함·포스터·티켓을 카메라로 찍으면 필요한 정보를 뽑아 저장하고, 검색과 일정으로 이어 주는 서비스

6인 팀 프로젝트 · 2026.02 – · **2026 MIDAS CDP 경진대회 우수상**

**현재 상태**: Android 앱 Google Play 비공개 테스트 중 (공개 출시 전)

이 저장소는 MORA의 **대표 저장소**입니다. 웹 서비스로 시작한 MORA를 Android 앱으로 확장하면서, 앱과 앱 전용 서버를 이곳에서 함께 개발하고 배포합니다.
웹 버전은 [MORA (웹)](https://github.com/The-gallery-00/Mora/tree/dev) 저장소에 있습니다.

<p align="center">
  <img src="docs/images/scan.png" width="200" alt="사진 인식 결과 확인 화면" />
  <img src="docs/images/home.png" width="200" alt="홈 화면" />
  <img src="docs/images/storage.png" width="200" alt="보관함 화면" />
  <img src="docs/images/search.png" width="200" alt="검색 화면" />
</p>

---

## 1. 해결하려는 문제

명함, 공모전 포스터, 기차·공연 티켓은 사진으로 남겨 두어도 사진첩과 여러 앱에 흩어집니다.
다시 찾거나 연락처·일정으로 옮기려면 결국 사진을 다시 읽고 직접 입력해야 합니다.

MORA는 **찍는 순간** 필요한 정보를 뽑아 저장하고, 나중에 **기억나는 말로 찾고**, 날짜가 있는 문서는 **일정으로** 이어 줍니다.

---

## 2. 프로젝트 흐름

| 시기 | 내용 |
|---|---|
| 2026.02 | 팀 구성과 주제 결정 |
| 2026.03 – 06 | 웹 MORA 개발. 5월부터 `dev` 브랜치 기준으로 배포해 두고 개발하며 확인 |
| 2026.06 | OCR 서버를 Google Cloud Run으로 이전, 장애(502·503) 대응 |
| 2026.07 | Android 확장 결정. 이 저장소를 만들고 웹 서버에서 앱에 필요한 코드만 옮겨 분리 |
| 2026.08 | 소셜 로그인 3종, 홈·보관함·검색·알림, Google Play 내부 테스트 |
| 2026.09 | 2026 MIDAS CDP 경진대회 우수상 |
| 2026.11 – | 출시 전 보안·권한 정리, Google Play 비공개 테스트 |

---

## 3. 주요 기능

| 기능 | 설명 |
|---|---|
| 스캔 | 카메라 촬영·갤러리 업로드 → OCR → 확인·수정 후 저장 (명함·포스터·티켓) |
| 보관함 | 문서별 목록·상세·수정·삭제, 명함 그룹 |
| 홈 | 주간 캘린더, 오늘 일정, 다가오는 일정, 진행 중 일정과 D-day |
| 검색 | 하이브리드 검색, 최근 검색어 |
| 알림 | 일정·마감 알림, 알림 설정 |
| 계정 | 이메일·Google·Kakao·Naver 로그인(로그인 후 앱으로 복귀), 닉네임·비밀번호 변경, 데이터 삭제 |
| 위젯 | Android 홈 화면 위젯 2종 (다가오는 일정, 달력) — [WIDGETS.md](WIDGETS.md) |

---

## 4. 주요 결정과 이유

기능을 만들기 전에 규칙과 범위를 먼저 정하고, 회의록에 남긴 뒤 구현했습니다.

| 결정 | 내용 | 이유 |
|---|---|---|
| 웹 → Android 확장 | 과목 범위 밖이었지만 여름방학에 앱으로 확장. 1차 목표는 카메라로 찍어 바로 올리기와 앱을 다시 열어도 로그인 유지 | 명함은 받은 자리에서, 티켓은 산 순간에 찍어야 하는데 데스크톱 기준 웹으로는 그 순간을 잡기 어려웠음 |
| 앱 전용 서버 분리 | 웹 서버에서 필요한 코드만 옮겨 따로 배포 | 앱을 고치다 운영 중인 웹을 깨뜨리지 않기 위해 |
| OCR 서버만 Cloud Run으로 | 나머지 서비스는 두고 OCR만 분리 | 모델을 올린 OCR이 유료 4GB 환경에서도 502와 지연을 반복해, 비용을 비교한 뒤 OCR만 옮김 |
| 홈 화면 우선순위 | 오늘 일정과 다가오는 일정을 먼저, 이번 주는 한 줄 주간 캘린더로 | 앱을 열었을 때 가장 먼저 알고 싶은 것은 "오늘 무엇이 있는지"와 "곧 다가오는 일정" |
| 일정 분류 규칙 | 시작 전은 '다가오는 일정', 시작 후 종료 전은 '진행 중', 종료일까지 D-day | 문서마다 중요한 날짜가 다름 (공연·공모전은 시작일, 서류 제출·신청은 마감일). 같은 일정이 여러 영역에 겹쳐 보이던 문제도 정리 |
| 명함 그룹 | 그룹은 사용자가 만들고, 명함은 한 그룹에만, 그룹을 지워도 명함은 미분류로 남김 | 사람마다 필요한 분류가 다르고, 그룹만 정리하려다 연락처를 잃지 않게 |
| 데이터 전체 삭제 | 서비스 데이터만 지우고 사용자가 연동한 외부 캘린더 일정은 남김 | 외부 캘린더에 이미 들어간 일정까지 지우지 않도록 |

---

## 5. 시스템 구조

```
Android 앱 (Expo · React Native)
   │  HTTPS
   ▼
Spring Boot API 서버 ──────── Google Cloud Run ── Cloud SQL (PostgreSQL + pgvector)
   │
   └──▶ OCR 서버 (FastAPI + PaddleOCR) ── Google Cloud Run
문서 이미지 ────────────────── Google Cloud Storage
```

- 서버 코드는 `server/`에 있고, `server/cloudrun/` 스크립트로 배포합니다. 비밀값은 Secret Manager로 관리합니다.
- DB 스키마는 Flyway 마이그레이션으로 관리합니다.

---

## 6. 기술 스택

| 영역 | 기술 |
|---|---|
| 앱 | Expo SDK 57, React Native 0.86, TypeScript, expo-router, NativeWind, TanStack Query, zustand, expo-secure-store |
| API 서버 | Java 21, Spring Boot 3.5, Spring Security, JWT, Flyway |
| OCR | Python, FastAPI, PaddleOCR |
| 인프라 | Google Cloud Run, Cloud SQL, Cloud Storage, Secret Manager, EAS Build |

---

## 7. 폴더 구조

| 경로 | 내용 |
|---|---|
| `app/` | expo-router 화면 (탭, 스캔, 문서, 설정, 인증) |
| `src/` | 기능별 코드(`features/`), 공통 컴포넌트, API 서비스, 상태, 테마 |
| `widgets/`, `plugins/` | Android 홈 화면 위젯과 주입 플러그인 |
| `server/` | Spring API(`spring/`), OCR 서버(`ocr/`), Cloud Run 배포 스크립트(`cloudrun/`) |
| `wiki/` | 기획·설계 문서 (요구사항, 화면 정의, API 계약, ADR) |

---

## 8. 실행

```bash
# 서버 (PostgreSQL · OCR · Spring)
cd server
docker compose up --build

# 앱 (개발 빌드)
npm install
npm run start

# Android 빌드
npm run build:preview     # 테스트용
npm run build:prod        # 스토어 제출용
```

서버 설정과 보안 관련 내용은 [server/README.md](server/README.md), [SECURITY.md](server/SECURITY.md), [RELEASE_SECURITY.md](server/RELEASE_SECURITY.md)를 참고해 주세요.

---

## 9. 문서

- [wiki/Home.md](wiki/Home.md): 2026년 7월 앱 설계 단계에서 작성한 요구사항·화면·API 설계 문서입니다. 이후 구현 과정에서 달라진 부분이 있습니다.
- [WIDGETS.md](WIDGETS.md): Android 위젯 구조
- [MOCK.md](MOCK.md): 서버 없이 앱을 실행하는 목 모드

---

## 10. 팀

| GitHub | 역할 | 주요 담당 |
|---|---|---|
| [@The-gallery-00](https://github.com/The-gallery-00) (최범수) | 팀장 · PM · 기획 · 백엔드 · 배포 | 프로젝트 운영, 기능 결정과 구체화, 웹 → 앱 확장 제안, 서버 분리와 클라우드 배포, 인증·소셜 로그인, 빌드와 Play 테스트 운영 |
| [@lavermeanyou](https://github.com/lavermeanyou) (김민우)| 기획 · OCR | OCR 파이프라인과 문서 분류·파서, 웹 화면의 앱 이식, Android 위젯 |
| [@Seeun126](https://github.com/Seeun126) (김세은) | 백엔드 | 문서 CRUD·하이브리드 검색, 데이터 삭제, 계정 설정 |
| [@ose0919](https://github.com/ose0919) (오세은) | 백엔드 | 백엔드 보안 강화, 대시보드·알림·검색 기록 API |
| [@cjftns](https://github.com/cjftns) (박철순) | 프론트엔드 | 홈·캘린더·검색 화면 |
| [@powdang](https://github.com/powdang) (이초은) | 디자인 · 프론트엔드 | 보관함·회원가입·설정 화면 |
