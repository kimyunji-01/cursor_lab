## 임무 개요

- 목적: PRD 기반 1페이지 이력서 웹사이트 제작
- 제약: 순수 HTML/CSS, Grid 전용, 모든 div는 `padding: 5px`, `border: 1px solid black`
- 산출물: `index.html`, `style.css`

## 단계 1: HTML 뼈대(위치/레이아웃) 만들기

- 공통 규칙: 모든 div에 기본 패딩/보더 적용, 시맨틱 태그(`header`, `main`, `section`, `footer`) 활용
- 최상위 구조: `body` → `div.page`
  - `header.hero`
  - `main`
    - `section.about`
    - `section.skills`
    - `section.certifications`
    - `section.portfolio`
    - `section.contact`
  - `footer.footer`
- Grid 배치(초기):
  - `body`에 페이지 폭 제한(예: 1200px)과 중앙 정렬
  - `main`을 단일 컬럼 grid로 두고, 추후 미디어쿼리로 2컬럼(예: skills/portfolio 병렬) 확장 여지 확보
- 내용은 자리표시자 텍스트만 배치(섹션 타이틀, 짧은 문장/목록 더미)

## 단계 2: 섹션별 세부 구성(PRS 반영)

- Hero
  - 이름, 직무(백엔드/풀스택/모바일), 태그라인(마이크로서비스·AI·Flutter/MVVM 반복), 연락 버튼 2종(이메일, 링크드인)
- About
  - 한 단락 자기소개, 좌우명(짧은 문장)
- Skills (그룹화)
  - Backend / Cloud-DevOps / AI / Mobile-Flutter / Architecture
  - 각 스킬에 레벨/키워드 표시용 리스트 자리표시자
- Certifications
  - 자격증 카드 리스트(발급처, 연도)
- Portfolio
  - 3~4개 카드, 구조: 문제 → 해결 → 성과(지표) → 사용 기술 → 역할
  - 호버 시 요약→상세 전환을 고려한 레이어 구조 자리잡기
- Contact/CTA
  - 이메일, 깃허브, 링크드인, 복사 가능한 링크 문구

## 단계 3: 스타일링 계획(구현 시)

- 색상 4개 이하, CSS 변수 정의
- Grid만 사용해 섹션 간 간격/열 배치 구성, 미디어쿼리로 모바일 1컬럼 전환
- 접근성: 대비 확보, 포커스 표시, `aria-label` 버튼 텍스트 명확화
- 성능: 아이콘/이미지 최소화, 초기 로드 100KB 이하 염두

## 완료 체크리스트

- [ ] 모든 div에 padding 5px, border 1px solid black 적용
- [ ] Grid 레이아웃만 사용(플렉스/플로트 금지)
- [ ] 섹션 구조가 Hero/About/Skills/Certifications/Portfolio/Contact/Footer로 배치됨
- [ ] 색상 4개 이하, CSS 변수 정의
- [ ] 시맨틱 태그 사용 및 접근성 기본 요소 반영
