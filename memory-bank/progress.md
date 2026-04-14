# Progress

## 현재 상태
- 상태: 초기 기획/문서화 단계
- 코드 구현: 미착수
- 인프라 연동: 미착수

## 완료된 작업
- 요구사항 기반 프롬프트 초안 정리
- 프로젝트 운영 문서 `AGENTS.md` 생성
- memory-bank 초기 문서 3종 생성
  - architecture.md
  - implementation-plan.md
  - progress.md

## 진행 중 작업
- 없음

## 다음 작업(우선순위)
1. Vite + React + TypeScript 프로젝트 초기화
2. Tailwind CSS 설정
3. Supabase 프로젝트 생성 및 환경 변수 연결
4. DB 스키마/인덱스/RLS 마이그레이션 작성
5. 등록 페이지(업로드/드로잉) 구현
6. 보드 페이지 + 상세 모달 + 댓글 기능 구현
7. Realtime 구독 및 캐시 동기화 구현
8. 에러 처리/검증/테스트 시나리오 점검

## 의사결정 로그
- 상태관리는 서버 상태 중심이므로 React Query 채택
- 댓글 실시간은 post_id 단위 필터 구독을 기본 전략으로 사용
- 이미지 저장소는 Supabase Storage `post-images` 버킷 사용

## 리스크 및 대응
- 스팸 등록 위험: rate limit / captcha / 인증 정책 검토 필요
- 실시간 중복 반영: id 기반 병합 로직과 query invalidation 규칙 정립 필요
- 대용량 이미지: 업로드 전 용량/해상도 제한 필요

## 업데이트 규칙
- 작업 시작 시: 해당 작업을 "진행 중 작업"으로 이동
- 작업 완료 시: "완료된 작업"에 근거와 함께 기록
- 설계 변경 시: architecture.md, implementation-plan.md와 동기화
