# Route API

Base path: `/api/v1/route`

All authenticated endpoints require `X-API-Key: <your-api-key>`.

## `POST /api/v1/route/quote`

Compute optimal yield route for a deposit amount.

```bash
curl -s -X POST -H "X-API-Key: $API_KEY" -H "Content-Type: application/json" \
  -d '{"asset":"USDC","amount":"1000.00"}' \
  https://api.yieldroutes.xyz/api/v1/route/quote
```

**Response (`200 OK`)**

```json
{
  "recommendedPoolId": "pool-xlm-usdc",
  "expectedApy": 6.42,
  "estimatedFee": "0.00010"
}
```

**Errors**: `400 Bad Request`, `401 Unauthorized`, `422 Unprocessable Entity`

## `POST /api/v1/route/execute`

Build an unsigned Soroban transaction XDR for the selected route.

```bash
curl -s -X POST -H "X-API-Key: $API_KEY" -H "Content-Type: application/json" \
  -d '{"poolId":"pool-xlm-usdc","amount":"1000.00","sender":"G..."}' \
  https://api.yieldroutes.xyz/api/v1/route/execute
```

**Errors**: `400 Bad Request`, `401 Unauthorized`, `500 Internal Server Error`
