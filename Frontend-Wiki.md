# zipsAI Frontend Wiki

### [서비스 바로가기](https://zips-ai.com)
[Frontend Repository](https://github.com/100-hours-a-week/zipsAI-Frontend)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CICD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 1개월 차 (1~4주) | **통합 관리 DB 및 민원 접수/조회 MVP 구축**<br>• 세입자용 민원 접수 UI(웹/앱) 개발 및 관리자용 통합 대시보드 구축<br>• 시설 점검·민원·작업 이력 통합 DB 구조화 및 CRUD API 연동 |
| 2개월 차 (5~8주) | **AI 민원 자동 분류·요약 및 우선순위화**<br>• LLM 기반 민원 텍스트 요약 및 카테고리(전기/설비 등) 자동 분류 UI 연동<br>• 민원 긴급도 및 우선순위 시각화 뱃지/필터링 기능 구축 |
| 3개월 차 (9~12주) | **반복 문제/이상 징후 분석 및 가이드 시스템**<br>• 과거 이력 기반 반복 시설 문제 및 이상 징후 패턴 알림 팝업/대시보드 구축<br>• 초보 관리자용 표준 조치 가이드 AI 추천 UI 및 전체 E2E 테스트/최종 배포 |

<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명, 타입/인터페이스명 | PascalCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma | all | 모든 가능한 곳에 콤마 추가 |
| tabWidth | 2 | 들여쓰기 너비 2칸 |
| semi | true | 문장 끝 세미콜론 사용 |
| singleQuote | true | 큰따옴표 대신 작은따옴표 사용 |
| bracketSpacing | true | 객체 리터럴의 괄호 사이에 공백 삽입 |
| jsxBracketSameLine | false | JSX 멀티라인 요소의 '>'를 다음 줄에 놓음 |
| printWidth | 80 | 줄 바꿈 폭 길이 80자 제한 |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 | eslint:recommended, plugin:react/recommended |
| TypeScript 설정 | @typescript-eslint/recommended |
| 글로벌 환경 | browser, es2021, node |
| 무시 폴더 | node_modules, build, .next, dist |
| 플러그인 | react, react-hooks, @typescript-eslint, import, jsx-a11y |
| 커스텀 룰 | react/react-in-jsx-scope: off, @typescript-eslint/no-unused-vars: warn |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main | 운영 배포용 브랜치 (Production) |
| dev | 개발 통합 브랜치 (Staging) |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 (README, Wiki 등) |
| style | 코드 포맷팅, 세미콜론 누락 등 (코드 변경 없음) |
| refactor | 코드 리팩토링 (기능 변화 없음) |
| test | 테스트 코드 추가 및 수정 |
| chore | 빌드 업무, 패키지 매니저 설정 등 |
| design | UI/CSS 스타일 변경 |
| comment | 필요한 주석 추가 및 변경 |
| rename | 파일/폴더명 수정 또는 이동 |
| remove | 파일 삭제 |
| BREAKING CHANGE | 커다란 API 변경점 발생 |
| HOTFIX | 긴급 버그 수정 |

### PR 컨벤션
예시: Feature - 세입자 민원 접수 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | Refactor | 컴포넌트 재사용성 향상 및 구조 정리 |
| 성능 개선 | Perf | 렌더링 최적화 및 이미지 압축 적용 |
| 코드/파일 제거 | Chore | 미사용 파일 및 불필요 코드 정리 |
| 버그 수정 | Fix | 민원 접수 폼 유효성 검사 오류 수정 |
| 긴급 수정 | Hotfix | 배포 환경 스크립트 오류 수정 |
| 기능 추가 | Feat | AI 민원 자동 요약 카드 UI 구현 |
| UI/스타일 수정 | Design | 관리자 대시보드 모바일 반응형 스타일 수정 |
| 변경 사항 되돌리기 | Revert | 이전 커밋 상태로 복구 |
| 브랜치 병합 | Merge | dev 브랜치 최신화 병합 |
| 주석 추가/수정 | Comment | 복잡한 AI 리포트 컴포넌트 로직 주석 작성 |
| DB 관련 변경 | Chore | API DTO 타입 정의 업데이트 |

<br />

## 트러블 슈팅
- [1. AI 민원 스트리밍 응답 시 UI 끊김 현상 해결](https://github.com/100-hours-a-week/zipsAI-Frontend/issues/1)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| React / Next.js | 프론트엔드 프레임워크 |
| TypeScript | 정적 타입 타이핑 지원 |
| TanStack Query (React Query) | 서버 상태 관리 및 민원 API 캐싱 |
| Zustand | 전역 상태 관리 (유저 정보, UI 상태 등) |
| Tailwind CSS / Shadcn UI | UI 스타일링 및 컴포넌트 라이브러리 |
| Axios | HTTP 클라이언트 통신 |

<br />

## 디자인 시스템
- [1. 컬러 시스템](https://github.com/100-hours-a-week/zipsAI-Frontend/wiki/Color-System)
- [2. 폰트 시스템](https://github.com/100-hours-a-week/zipsAI-Frontend/wiki/Font-System)
- [3. 컴포넌트 구조](https://github.com/100-hours-a-week/zipsAI-Frontend/wiki/Component-Structure)

<br />

## 배포 환경 및 CI/CD 파이프라인
> GitHub Actions를 활용하여 `dev` 브랜치 PR 병합 시 Vercel Preview 환경으로 자동 배포되며, `main` 브랜치 병합 시 Vercel Production 환경으로 배포됩니다.

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| ESLint | 코드 정적 분석 | 코드 스타일 및 문법 오류 사전 감지 |
| Prettier | 코드 포맷터 | 팀원 간 일관된 코드 포맷 유지 |
| Husky & lint-staged | Git Hook 관리 | Commit/Push 전 정적 검사 자동화 |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| Vitest | 단일 단위 테스트 | 핵심 유틸리티 함수 및 상태 관리 로직 검증 |
| Playwright | E2E 테스트 | 세입자 민원 접수 ~ 관리자 처리 핵심 시나리오 검증 |