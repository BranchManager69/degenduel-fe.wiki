# WebSocket Message Types

## Client to Server Messages

| Type | Description | Example Use |
|------|-------------|-------------|
| `SUBSCRIBE` | Subscribe to topics | Subscribe to market data |
| `UNSUBSCRIBE` | Unsubscribe from topics | Stop receiving portfolio updates |
| `REQUEST` | Request specific data | Get token details |
| `COMMAND` | Execute an action | Execute a trade |

### SUBSCRIBE Format
```json
{
  "type": "SUBSCRIBE",
  "topics": ["market-data", "system"],
  "authToken": "optional-jwt-token"
}
```

### UNSUBSCRIBE Format
```json
{
  "type": "UNSUBSCRIBE",
  "topics": ["market-data"]
}
```

### REQUEST Format
```json
{
  "type": "REQUEST",
  "topic": "market-data",
  "action": "get-token-details",
  "payload": {
    "tokenId": "123"
  }
}
```

### COMMAND Format
```json
{
  "type": "COMMAND",
  "topic": "portfolio",
  "action": "execute-trade",
  "payload": {
    "tokenId": "123",
    "amount": 100
  },
  "authToken": "required-jwt-token"
}
```

## Server to Client Messages

| Type | Description | Example Use |
|------|-------------|-------------|
| `DATA` | Data payload | Market data updates |
| `ERROR` | Error information | Authentication failure |
| `SYSTEM` | System messages | Connection status |
| `ACKNOWLEDGMENT` | Confirm client action | Subscription confirmation |

### DATA Format
```json
{
  "type": "DATA",
  "topic": "market-data",
  "data": {
    "tokens": [
      { "id": "123", "price": 0.5, "change": 2.3 }
    ]
  }
}
```

### ERROR Format
```json
{
  "type": "ERROR",
  "code": 4010,
  "message": "Authentication required for this topic"
}
```

### SYSTEM Format
```json
{
  "type": "SYSTEM",
  "subType": "connection",
  "message": "Connected successfully"
}
```

### ACKNOWLEDGMENT Format
```json
{
  "type": "ACKNOWLEDGMENT",
  "requestType": "SUBSCRIBE",
  "status": "success",
  "topics": ["market-data", "system"]
}
```

## Error Codes

| Code Range | Type | Description |
|------------|------|-------------|
| 4000-4099 | Client Error | Issues with client requests |
| 5000-5099 | Server Error | Server-side issues |

### Common Client Error Codes
- 4000: Invalid message format
- 4010: Authentication required for restricted topics
- 4011: Invalid authentication token
- 4012: Admin role required for admin topics
- 4020: Invalid topic
- 4030: Rate limit exceeded
- 4040: Resource not found

### Common Server Error Codes
- 5000: Internal server error
- 5002: Error processing request
- 5004: Error processing command
- 5010: Database error
- 5020: External service error