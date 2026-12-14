# Pools API

Base path: `/api/v1/pools`

All authenticated endpoints require an API key header:

```text
X-API-Key: <your-api-key>
```

## `GET /api/v1/pools`

List all active yield pools.

```bash
curl -s -H "X-API-Key: $API_KEY" https://api.yieldroutes.xyz/api/v1/pools
```

**Response (`200 OK`)**

```json
{
  "pools": [
    {
      "id": "pool-xlm-usdc",
      "asset": "USDC",
      "apy": 6.42,
      "tvl": "1250000.00",
      "protocol": "blend"
    }
  ]
}
```

**Errors**: `401 Unauthorized`, `500 Internal Server Error`

## `GET /api/v1/pools/:id`

Fetch details for a single pool by ID.

```bash
curl -s -H "X-API-Key: $API_KEY" https://api.yieldroutes.xyz/api/v1/pools/pool-xlm-usdc
```

**Errors**: `401 Unauthorized`, `404 Not Found`, `500 Internal Server Error`
