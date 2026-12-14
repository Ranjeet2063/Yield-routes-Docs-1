# Oracle API

Base path: `/api/v1/oracle`

All authenticated endpoints require `X-API-Key: <your-api-key>`.

## `GET /api/v1/oracle/prices`

Fetch latest normalized asset prices.

```bash
curl -s -H "X-API-Key: $API_KEY" https://api.yieldroutes.xyz/api/v1/oracle/prices
```

**Response (`200 OK`)**

```json
{
  "timestamp": "2026-12-14T00:00:00Z",
  "prices": {
    "XLM": "0.3821",
    "USDC": "1.0000"
  }
}
```

**Errors**: `401 Unauthorized`, `503 Service Unavailable`

## `GET /api/v1/oracle/apy/:poolId`

Fetch current APY breakdown for a pool.

```bash
curl -s -H "X-API-Key: $API_KEY" https://api.yieldroutes.xyz/api/v1/oracle/apy/pool-xlm-usdc
```

**Errors**: `401 Unauthorized`, `404 Not Found`
