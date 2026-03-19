# 여행 동행 ✈️

나라와 일정을 선택해 함께 여행할 동행을 구하는 앱입니다.

## 기능

- **나라 선택**: 120개국 이상 지원
- **일정 필터**: 출발일~귀국일 기준으로 동행 글 검색
- **동행 구하기**: 나라, 일정, 소개 메시지로 글 작성
- **매칭**: 동행 신청 → 수락/거절
- **실시간 채팅**: 수락된 매칭과 1:1 채팅 (SSE 기반)

## 실행 방법

```bash
npm install
npx prisma migrate dev   # DB 마이그레이션 (최초 1회)
npx prisma db seed       # 샘플 데이터 (선택)
npm run dev
```

브라우저에서 http://localhost:3000 접속

## 기술 스택

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- Prisma + SQLite (영구 저장)
- Server-Sent Events (실시간 채팅)

## 데이터베이스

- **SQLite** (`dev.db`) - 로컬 파일 기반, 별도 DB 서버 불필요
- 서버 재시작해도 데이터 유지
- 배포 시 PostgreSQL 등으로 교체 가능 (Prisma 스키마만 변경)

## 실시간 채팅

- SSE(Server-Sent Events) 스트리밍으로 새 메시지 실시간 수신
- 상대방이 메시지 보내면 약 1초 이내 화면에 표시
