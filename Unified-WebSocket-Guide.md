# Unified WebSocket Guide

## Connection Details

- **Connection Path**: `/api/v69/ws`
- **Max Payload Size**: 50KB
- **Protocol**: Secure WebSocket (`wss://`)

## Establishing a Connection

```javascript
const socket = new WebSocket('wss://degenduel.me/api/v69/ws');
```

## Authentication

Include auth token when subscribing to restricted topics:

```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['portfolio', 'user'],
  authToken: 'your-jwt-token'
}));
```

Authentication is required for: `portfolio`, `user`, `wallet`, and `admin` topics.

## Topic Subscription

To subscribe to topics:

```javascript
socket.send(JSON.stringify({
  type: 'SUBSCRIBE',
  topics: ['market-data', 'system']
}));
```

To unsubscribe from topics:

```javascript
socket.send(JSON.stringify({
  type: 'UNSUBSCRIBE',
  topics: ['market-data']
}));
```

## Error Handling

Always handle WebSocket errors appropriately:

```javascript
socket.addEventListener('error', (event) => {
  console.error('WebSocket error:', event);
});
```

## Heartbeats

The server sends periodic heartbeat messages to keep connections alive. Clients should respond to maintain the connection.