# shared

공유 계약(Contract)과 정책을 관리합니다.

## Contract Source of Truth
- `contracts/openapi.v1.yaml`

## Version Policy
- `openapi: 3.1.0` 고정
- `info.version` 필수
- 최소 1개 `/api/v1` 경로 필수
- Breaking change 시 `openapi.v2.yaml` + `/api/v2`로 승격
- Non-breaking change는 `v1` 유지 + `info.version` minor/patch 증가

## Validation
```bash
npx @redocly/cli@latest lint contracts/openapi.v1.yaml
```
