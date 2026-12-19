# ExGudang Backend — Migration Status

**Status: MIGRATED**

Backend production has been migrated from Wagram to KLONY.

## Production deployment

| Item | Value |
|---|---|
| VPS | KLONY |
| Public IP | 202.155.13.14 |
| API domain | https://apigudang.doodweb.tech |
| Health endpoint | https://apigudang.doodweb.tech/health |
| systemd service | exgudang-backend.service |
| Local bind | 127.0.0.1:4000 |
| Backend source | /application/exgudang/backend |
| SQLite database | /application/exgudang/database/exgudang.sqlite |
| Reverse proxy | Nginx |
| TLS | Let's Encrypt; expiry 2027-03-19; automatic renewal configured |

## Verification

- Health endpoint returned HTTP 200.
- Unauthenticated dashboard endpoint returned HTTP 401 as expected.
- SQLite integrity_check returned ok.
- Verified row counts: admins 1, auth_sessions 2, categories 3, items 20, stock_movements 343.
- npm run check passed.
- systemd service and Nginx are active.

## Rollback

The original Wagram backend and database are retained temporarily for rollback. Do not delete them until production frontend verification and owner approval.

## Data protection

The production .env, secrets, SQLite database, WAL, and SHM files are excluded from Git and are not part of this repository migration record.

## Remaining validation

End-to-end frontend integration should be checked against https://apigudang.doodweb.tech before retiring the Wagram rollback instance.
