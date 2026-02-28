# Contract Versioning

## Contract SoT
- `packages/shared/contracts/openapi.v1.yaml`

## Rules
- OpenAPI 버전은 `3.1.0` 고정
- `info.version` 필수
- 최소 1개 이상의 `/api/v1` 경로 필수

## Version Policy
- Breaking change: `openapi.v2.yaml` 신설 + `/api/v2` 경로 추가
- Non-breaking change: `v1` 유지, `info.version`의 minor/patch만 증가

## Validation
```bash
npx @redocly/cli@latest lint packages/shared/contracts/openapi.v1.yaml
```
