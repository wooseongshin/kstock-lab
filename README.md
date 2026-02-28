# kstock-lab

초기 구조를 `client/ + server/ + packages/shared/ + docs/`로 분리한 모노레포입니다.

## Repository Structure
- `client/` — Vite 클라이언트 부트스트랩
- `server/` — Node HTTP 서버 부트스트랩
- `packages/shared/` — 공유 계약(OpenAPI) 및 정책
- `docs/` — 마이그레이션/계약/Stitch 운영 문서

## Quick Start
```bash
cp .env.example .env
npm --prefix client install
npm --prefix server run start:dev
npm --prefix client run dev -- --host 127.0.0.1 --port 3000
```

## Verification
```bash
# boot files
node -e 'const fs=require("fs");const c=JSON.parse(fs.readFileSync("client/package.json","utf8"));if(!c.scripts?.dev)process.exit(1);const s=JSON.parse(fs.readFileSync("server/package.json","utf8"));if(!s.scripts?.["start:dev"])process.exit(1)'
test "$(grep -c '^SERVER_PORT=4000$' .env.example)" -eq 1

# server + client checks
curl -fsS http://127.0.0.1:4000/health
curl -fsS http://127.0.0.1:3000/index.html >/dev/null

# schema checks
npx ajv-cli@5 validate -s docs/stitch/artifacts/stitch-export.schema.json -d docs/stitch/artifacts/stitch-export.v1.json --strict=true
npx @redocly/cli@latest lint packages/shared/contracts/openapi.v1.yaml
```

## Deployment
- https://krstock-lab.vercel.app
- https://client-zeta-rust.vercel.app
- details: `docs/deploy-handoff.md`
