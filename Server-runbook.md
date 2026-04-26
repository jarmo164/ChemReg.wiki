# Server runbook

## Minimum runbook items
- required secrets and env vars
- deploy command/path
- smoke-check after deploy
- rollback path
- backup/recovery ownership

## Smoke-check after deploy
- frontend loads
- backend API reachable
- login works
- SDS list loads
- SDS upload endpoint works
- SDS extraction returns an expected state (`success`/`partial`/`unsupported`)
- chemical product list loads

## Rollback baseline
- keep last known-good deployment package or image
- keep last known-good backend jar if image is built from host artifact
- restore previous env if secrets changed
- rerun compose with prior artifact
