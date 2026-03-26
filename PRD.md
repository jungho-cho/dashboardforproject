# PRD: Project Management Dashboard

## 개요

100개의 사이드 프로젝트를 단일 대시보드에서 관리하기 위한 내부 툴.
Vercel(50계정) + Supabase(50계정)를 2개씩 묶어 운영하며, GA4/GSC는 단일 구글 계정으로 통합 관리.

---

## 핵심 목표

- 매번 각 서비스에 로그인하는 번거로움 제거
- 배포 상태를 한눈에 확인
- 프로젝트별 DB, 트래픽, 검색 데이터를 한 곳에서 조회
- Supabase 쿼리를 대시보드에서 직접 실행

---

## 페이지 구조

### 1. 목록 페이지 `/`

- 전체 프로젝트 카드 목록 표시
- 카드당 표시 정보:
  - 프로젝트 이름
  - 로그인 계정 (참고용)
  - Vercel 배포 상태 (새로고침 시 API 호출)
- 프로젝트 클릭 시 상세 페이지로 이동

### 2. 상세 페이지 `/project/:id`

#### Vercel 탭
- 최근 배포 내역
- 빌드 상태 및 로그

#### Supabase 탭
- DB 사용량
- 쿼리 실행창 (직접 SQL 입력 및 결과 조회)

#### GA4 탭
- 트래픽 (세션, 사용자)
- 주요 이벤트

#### Google Search Console 탭
- 클릭수 / 노출수
- 평균 순위
- 주요 검색어

---

## 데이터 모델

### projects 테이블

| 컬럼 | 설명 |
|------|------|
| id | PK |
| name | 프로젝트 이름 |
| login_email | 해당 계정 이메일 (참고용) |
| vercel_token | Vercel Personal Access Token |
| vercel_project_id | Vercel 프로젝트 ID |
| supabase_token | Supabase Access Token |
| supabase_project_ref | Supabase 프로젝트 Ref |
| ga4_property_id | GA4 속성 ID |
| gsc_site_url | Search Console 등록 URL |

### 전역 환경변수

| 변수 | 설명 |
|------|------|
| GOOGLE_SERVICE_ACCOUNT_JSON | Google 서비스 계정 키 (GA4/GSC 전체 공통) |

---

## 인증 구조

- **Vercel**: 계정별 Personal Access Token
- **Supabase**: 계정별 Access Token
- **GA4 / GSC**: Google 계정 1개에 모든 속성 등록 → 서비스 계정 1개로 전체 접근

---

## 기술 요구사항

- 목록 페이지: 새로고침 시마다 Vercel API 호출 (캐시 없음)
- 상세 페이지: 탭 진입 시 해당 API 호출
- Supabase 쿼리 실행: Supabase Management API 또는 직접 DB 연결

---

## 범위 외

- 실시간 모니터링 / 알림
- 프로젝트 생성 / 삭제 기능
- 팀 공유 / 권한 관리
