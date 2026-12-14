# Vault API

Base path: `/api/v1/vault`

All authenticated endpoints require `X-API-Key: <your-api-key>`.

## `GET /api/v1/vault/positions/:address`

List active vault positions for a Stellar account.

```bash
curl -s -H "X-API-Key: $API_KEY" \
  https://api.yieldroutes.xyz/api/v1/vault/positions/G...
```

**Response (`200 OK`)**

```json
{
  "address": "G...",
  "positions": [
    {
      "poolId": "pool-xlm-usdc",
      "shares": "998.1200000",
      "underlyingValue": "1004.50"
    }
  ]
}
```

**Errors**: `400 Bad Request`, `401 Unauthorized`, `404 Not Found`

## `POST /api/v1/vault/withdraw`

Build an unsigned withdrawal transaction XDR.

```bash
curl -s -X POST -H "X-API-Key: $API_KEY" -H "Content-Type: application/json" \
  -d '{"poolId":"pool-xlm-usdc","shares":"500.00","recipient":"G..."}' \
  https://api.yieldroutes.xyz/api/v1/vault/withdraw
```

**Errors**: `400 Bad Request`, `401 Unauthorized`, `422 Unprocessable Entity`
