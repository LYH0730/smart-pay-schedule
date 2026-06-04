# 🚀 Smart Pay Schedule (스마트 페이 스케줄)

## 📖 프로젝트 개요

**스마트 페이 스케줄**은 소규모 사업장을 위한 **SaaS형 급여 관리 솔루션**입니다. 기존의 단순 급여 계산기를 넘어, 정확하고 법적으로 안전한 급여 관리 기능을 제공합니다. 사장님들이 겪는 복잡한 세무 처리 및 4대 보험 로직을 시스템에 내장하여 데이터 무결성을 보장하고, 1원의 오차도 없는 신뢰도 높은 급여 정산을 목표로 합니다.

## ✨ 현재 구현된 핵심 기능

- **AI 기반 근무 기록 분석 (OCR)**:
  - Gemini API (Gemini 3.1 Flash-Lite, 3.5 Flash 등 최신 모델)를 활용하여 사장님이 업로드한 사진(스케줄표, 출근부 등)을 자동 분석
  - 일별 출/퇴근 시간 및 휴게 시간을 추출하여 빠르고 정확한 최종 월급 리포트 자동 생성
- **리포트 다운로드 지원**:
  - 생성된 '급여 명세서' 및 '근무 확인표'를 PDF 및 Word(.docx) 형식으로 즉시 다운로드 가능
- **유연한 정책 설정 및 최적화**:
  - 브라우저 단 이미지 최적화(압축)를 통한 빠르고 효율적인 AI 분석 지원
  - 특정 시간 이상 근무 시 자동으로 휴게 시간을 차감하는 '자동 휴게 기준' 옵션
  - '주휴수당 포함 시급' 옵션 제공 및 별도 최저임금 기준(12,384원) 미달 경고 알림
- **정밀한 정산 시스템**: 주휴수당(주 15시간 이상 근무 등) 자동 판별 및 계산 기능
- **투명한 급여 산출 검증기 (Logic Inspector)**: 시스템이 산출한 급여의 수식과 과정을 시각적으로 공개하여 사용자의 신뢰도 향상
- **서버 단 변조 방어 로직**: 2025년 기준 최저시급(10,030원) 미만으로 설정된 비정상적인 데이터 요청을 서버 단에서 차단하여 무결성 확보

## 🛠 기술 스택

- **Framework**: Next.js (App Router), React 19
- **Styling**: Tailwind CSS
- **AI / OCR**: @google/generative-ai (Gemini 3.1 및 3.5 모델군)
- **Database ORM**: Prisma
- **Backend/Auth**: Self-hosted Supabase (Docker 환경), NextAuth
- **PDF/Docx Generation**: jspdf, docx, docxtemplater

## 📁 주요 디렉토리 구조

```text
smart-pay-schedule/
├── src/                # Next.js 애플리케이션 소스 코드
│   ├── app/            # Next.js App Router (auth, dashboard, login 등)
│   ├── components/     # UI 컴포넌트
│   └── lib/            # 유틸리티 및 분리된 Tax Engine (세무 로직)
├── prisma/             # Prisma 데이터베이스 스키마 및 마이그레이션
├── supabase/           # 데이터베이스 SQL 스크립트 및 설정
├── docker-compose.yml  # 로컬 개발용 Supabase 스택 컨테이너 설정
├── package.json        # 의존성 패키지 관리
└── SYSTEM_EXPANSION_FINAL_PLAN.md # 프로젝트 상세 기획 및 설계서
```

## 🚀 시작하기

### 1. 로컬 환경 설정 (Supabase)
이 프로젝트는 Docker를 통해 자체 호스팅(self-hosted) Supabase 스택을 실행합니다.
```bash
# Docker 데몬이 켜진 상태에서 Supabase 컨테이너 백그라운드 실행
docker compose up -d
```

### 2. 패키지 설치
```bash
npm install
```

### 3. 환경 변수 설정
루트 디렉토리의 `.env` 파일에 데이터베이스 연결 정보 등을 올바르게 설정합니다.

### 4. 데이터베이스 마이그레이션 적용
```bash
npx prisma generate
npx prisma migrate dev
```

### 5. 개발 서버 실행
```bash
npm run dev
# 외부 접속 터널링(DuckDNS 등) 포함 실행 시: npm run dev:all
```
정상적으로 실행되면 브라우저에서 `http://localhost:3000` 로 접속하여 확인할 수 있습니다.

## 🚀 향후 확장 목표 (SaaS 로드맵)

현재 단일 계산기를 넘어선 본격적인 SaaS 급여 관리 시스템으로 거듭나기 위해, 기획서(`SYSTEM_EXPANSION_FINAL_PLAN.md`)에 기반한 다음과 같은 아키텍처 및 기능 확장을 준비하고 있습니다.

- **Calculation/Ledger Layer 패턴 도입**: 
  - 실시간 근무 기록(Shift) 기반 급여 계산 처리
  - 사장님이 확정한 급여 내역을 영구 스냅샷(Payslip)으로 보존하는 급여 대장 시스템 구축
- **독립적인 Tax Engine 구축**: 
  - 4대 보험, 소득세, 퇴직금 계산 로직을 독립 모듈로 분리
  - 연도별 세법 규칙(Rule Versioning) 관리로 매년 변경되는 요율 자동 대응
- **고도화된 실무 방어 로직 내장**: 
  - 5인 미만 사업장 수당 가산 예외 처리 적용
  - 4대 보험 산정 상·하한액 자동 적용 및 방어 로직
  - 비과세 식대 자동 최적화 로직 및 부양가족 수 검증
- **Killer UX 및 시뮬레이션 기능**:
  - 채용 전 4대보험 vs 3.3% 실수령액/사업주 부담금 비교 시뮬레이션
  - 퇴사자 최종 정산 미리보기 및 사장님 총 인건비 리포트
  - 매월 10일 세금 납부 알림 위젯 및 퇴직금 정밀 시뮬레이터 제공

---
*본 프로젝트의 구체적인 아키텍처 설계와 향후 계획은 루트 폴더의 `SYSTEM_EXPANSION_FINAL_PLAN.md` 문서를 참조하시기 바랍니다.*
