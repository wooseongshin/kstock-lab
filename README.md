# kstock-lab

한국 주식 분석/전략 평가 플랫폼 모노레포.

## Stack (계획)
- Web: Next.js (Vercel 배포)
- API: NestJS
- DB: Supabase (PostgreSQL)

## 폴더 구조
- `apps/web`: 프론트엔드
- `apps/api`: NestJS 백엔드
- `packages/shared`: 공통 타입/유틸
- `docs`: 설계/데이터 소스 문서

## API 키 보안 규칙
- API 키는 절대 Git에 커밋하지 않습니다.
- 로컬 `.env` 사용 (이미 `.gitignore` 처리)
- 배포 환경은 Vercel/서버 환경변수로 주입

## 빠른 시작
```bash
cp .env.example .env
```
