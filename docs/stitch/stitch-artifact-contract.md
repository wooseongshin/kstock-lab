# Stitch Artifact Contract

## Source of Truth (SoT)
- Source: `docs/stitch/artifacts/stitch-export.v1.json`
- Schema: `docs/stitch/artifacts/stitch-export.schema.json`

## Required Keys
- `meta`
- `tokens`
- `components`
- `screens`

## Flow
1. Stitch에서 export 생성
2. SoT 파일(`stitch-export.v1.json`) 갱신 및 커밋
3. AJV 검증 실행
4. 검증 통과 후 client 반영 파일 생성

## Validation Gate
```bash
npx ajv-cli@5 validate -s docs/stitch/artifacts/stitch-export.schema.json -d docs/stitch/artifacts/stitch-export.v1.json --strict=true
```

검증 실패(스키마 불일치/필수 키 누락) 시 반영을 중단합니다.
