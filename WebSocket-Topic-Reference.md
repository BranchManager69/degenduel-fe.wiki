# WebSocket Topic Reference

| Topic ID | Name | Description | Authentication Required |
|----------|------|-------------|-------------------------|
| `market-data` | Market Data | Real-time market data for tokens | No |
| `portfolio` | Portfolio | User portfolio information | Yes |
| `system` | System | System-wide notifications and events | No |
| `contest` | Contest | Contest information and updates | No (Public), Yes (User-specific) |
| `user` | User | User profile and statistics | Yes |
| `admin` | Admin | Administrative functions | Yes (Admin role) |
| `wallet` | Wallet | Wallet information and transactions | Yes |
| `skyduel` | SkyDuel | SkyDuel game data | No (Public), Yes (User-specific) |
| `logs` | Logs | Client logging facility | No |

## Topic Details

### Market Data Topic
Provides real-time token price and market information.

Sample subscription:
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['market-data']
}));
```

### Portfolio Topic
Provides user-specific portfolio tracking and performance data.

Sample subscription (requires authentication):
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['portfolio'],
  authToken: 'your-jwt-token'
}));
```

### System Topic
Delivers platform-wide notifications, maintenance updates, and status information.

Sample subscription:
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['system']
}));
```

### Contest Topic
Delivers information about ongoing and upcoming trading contests.

Sample subscription:
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['contest']
}));
```

### User Topic
Provides user profile information, achievements, and statistics.

Sample subscription (requires authentication):
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['user'],
  authToken: 'your-jwt-token'
}));
```

### Admin Topic
Administrative controls and monitoring (restricted access).

Sample subscription (requires admin authentication):
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['admin'],
  authToken: 'your-admin-jwt-token'
}));
```

### Wallet Topic
Delivers wallet balance updates and transaction history.

Sample subscription (requires authentication):
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['wallet'],
  authToken: 'your-jwt-token'
}));
```

### SkyDuel Topic
Provides game state information for the SkyDuel feature.

Sample subscription:
```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['skyduel']
}));
```

### Logs Topic
Allows clients to submit log information to the server.

Sample usage:
```javascript
socket.send(JSON.stringify({
  type: 'COMMAND',
  topic: 'logs',
  action: 'submit-logs',
  payload: {
    level: 'error',
    message: 'Connection failed',
    context: { component: 'WebSocketManager' }
  }
}));
```