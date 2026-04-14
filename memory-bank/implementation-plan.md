# Implementation Plan

## 1. 초기 세팅
- [ ] React + TypeScript + Vite 프로젝트 생성
- [ ] Tailwind CSS 설정 및 기본 테마 구성
- [ ] ESLint/Prettier/tsconfig strict 모드 확인
- [ ] 디렉토리 구조 정리 (`features`, `components`, `lib`, `hooks`)

## 2. Supabase 연동 준비
- [ ] Supabase 프로젝트 생성
- [ ] `.env.example` 작성
  - [ ] `VITE_SUPABASE_URL`
  - [ ] `VITE_SUPABASE_ANON_KEY`
- [ ] 클라이언트 초기화 모듈 작성 (`lib/supabase/client.ts`)

## 3. DB 및 스토리지 설계 반영
- [ ] `posts` 테이블 생성 SQL
- [ ] `comments` 테이블 생성 SQL
- [ ] 인덱스 생성 SQL
- [ ] RLS 정책 SQL
- [ ] Storage `post-images` 버킷 생성 및 정책 설정

## 4. 등록 페이지 구현 (`/`)
- [ ] 입력 폼(author, message)
- [ ] 이미지 업로드 모드
  - [ ] 파일 타입/크기 검증
  - [ ] 미리보기
- [ ] 캔버스 드로잉 모드
  - [ ] 그리기
  - [ ] 지우기/초기화
  - [ ] Blob 변환
- [ ] 제출 처리
  - [ ] Storage 업로드
  - [ ] posts insert
  - [ ] 성공/실패 UX

## 5. 보드 페이지 구현 (`/board`)
- [ ] posts 조회 훅 작성 (`usePostsQuery`)
- [ ] 포스트잇 카드 컴포넌트 구현
- [ ] 반응형 그리드 레이아웃
- [ ] 클릭 시 상세 모달 연동

## 6. 상세 모달 + 댓글 구현
- [ ] post 상세 뷰 렌더링
- [ ] comments 조회 훅 (`useCommentsQuery(postId)`)
- [ ] 댓글 작성 mutation
- [ ] 로딩/에러/빈 상태 UX

## 7. 실시간 동기화 구현
- [ ] posts Realtime 구독 훅 (`useRealtimePosts`)
- [ ] comments Realtime 구독 훅 (`useRealtimeComments(postId)`)
- [ ] 캐시 병합/중복 제거 로직
- [ ] 구독 해제(cleanup) 처리

## 8. 품질 및 검증
- [ ] 입력 검증 강화(문자열 길이, 공백 처리)
- [ ] 네트워크 오류/업로드 실패 재시도 UX
- [ ] 동시 접속 실시간 테스트 시나리오 실행
- [ ] 성능 점검(리렌더 최소화, 이미지 최적화)

## 9. 문서화 산출물
- [ ] README 실행 가이드
- [ ] SQL 마이그레이션 문서
- [ ] 테스트 시나리오 문서
- [ ] 에러 처리/엣지 케이스 체크리스트

## 10. 구현 순서 원칙
1. 스키마/정책 확정 이전에는 UI 구현 최소화
2. 업로드 파이프라인(스토리지 + insert)을 먼저 완성
3. 조회/보드 구현 후 실시간 구독을 결합
4. 마지막에 UX 디테일과 예외 처리 보강
