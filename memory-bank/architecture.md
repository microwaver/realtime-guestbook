# Architecture

## 1. 목표
실시간 전자 방명록 웹앱을 구축한다. 사용자는 첫 화면에서 사진 업로드 또는 그림 그리기로 게시물을 등록하고, 두 번째 화면에서 포스트잇 보드 형태로 결과를 확인하며, 상세 모달에서 댓글이 실시간으로 동기화되어야 한다.

## 2. 기술 스택
- Frontend: React + TypeScript + Vite
- Styling: Tailwind CSS
- Data/Realtime/Storage: Supabase (PostgreSQL, Realtime, Storage)
- Client State & Server State: React Query
- Drawing: HTML Canvas API

## 3. 상위 아키텍처
- SPA 2개 주요 화면 + 상세 모달
- Supabase를 단일 BaaS로 사용
  - DB: posts/comments
  - Storage: post-images 버킷
  - Realtime: posts/comments 변경 이벤트 구독
- 클라이언트는 React Query 캐시를 중심으로 데이터 조회/갱신

## 4. 기능별 구성
### 4.1 등록 페이지 (Route: `/`)
- 입력 요소:
  - author(닉네임)
  - message(한 줄 메시지)
  - 이미지 입력 방식 탭(업로드 / 캔버스 드로잉)
- 업로드 모드:
  - 파일 선택 후 미리보기
  - 이미지 포맷/용량 검증
- 드로잉 모드:
  - Canvas에 선 그리기
  - 지우기/초기화/완료 버튼
  - 완료 시 Blob으로 변환 후 업로드 파이프라인 재사용
- 저장 플로우:
  1. 유효성 검사
  2. Storage 업로드
  3. posts insert
  4. 성공 시 보드 페이지로 이동 또는 성공 토스트

### 4.2 포스트잇 보드 페이지 (Route: `/board`)
- posts 목록 조회 및 포스트잇 카드 렌더링
- 반응형 그리드 레이아웃
- Realtime 구독으로 posts insert/update/delete 즉시 반영
- 카드 클릭 시 상세 모달 오픈

### 4.3 상세 모달
- 선택 post의 원본 이미지 + 본문 표시
- comments 목록 조회/작성
- Realtime 구독으로 comments 변경 이벤트 즉시 반영
- 중복 반영 방지(캐시 업데이트 시 id 기준 upsert)

## 5. 데이터 모델
### 5.1 posts
- id: uuid (PK)
- author: text not null
- message: text not null
- image_url: text not null
- created_at: timestamptz default now()

### 5.2 comments
- id: uuid (PK)
- post_id: uuid (FK -> posts.id on delete cascade)
- author: text not null
- content: text not null
- created_at: timestamptz default now()

### 5.3 인덱스
- posts(created_at desc)
- comments(post_id, created_at asc)

## 6. 실시간 동기화 전략
- 채널 1: posts 테이블 변경 구독
- 채널 2: comments 테이블 변경 구독 (post_id 필터)
- 이벤트 처리 원칙:
  - INSERT: 목록에 추가
  - UPDATE: 동일 id 치환
  - DELETE: 동일 id 제거
- React Query cache update API로 낙관적/실시간 업데이트 통합

## 7. 보안/RLS 전략
- 읽기 정책: posts/comments 공개 읽기 허용
- 쓰기 정책: 인증 사용자만 insert 허용 또는 익명 키 기반 제한 정책 선택
- Storage 정책:
  - 읽기 공개
  - 쓰기 제한(버킷별 정책)
- 서버 키 노출 금지 (클라이언트는 anon/publishable key만 사용)

## 8. 폴더 구조(목표)
- src/
  - app/
  - pages/
  - components/
  - features/posts/
  - features/comments/
  - features/drawing/
  - lib/supabase/
  - hooks/
  - types/
  - styles/
- supabase/
  - migrations/
- memory-bank/

## 9. 주요 리스크
- Canvas → Blob 변환 실패/브라우저 호환성
- Realtime 중복 이벤트 처리
- 공개 쓰기 허용 시 스팸/악성 업로드
- Storage URL 정책 미스매치로 인한 이미지 접근 실패
