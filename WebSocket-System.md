# WebSocket System

The DegenDuel Unified WebSocket System (v69) provides a centralized implementation using a topic-based subscription model through a single connection.

## Key Features

- **Single Connection**: One WebSocket connection for all data types
- **Topic-Based Subscriptions**: Subscribe to specific data channels
- **Unified Authentication**: JWT-based authentication across all topics
- **Centralized Error Handling**: Consistent error management with error codes
- **Rate Limiting**: Built-in protection against excessive requests
- **No Compression**: Explicitly disables frame compression for client compatibility
- **Heartbeats**: Automatic heartbeat messages to keep connections alive

## Important Development Guidelines

- **NEVER** rewrite the WebSocket system from scratch
- Always work incrementally with the existing implementation
- Diagnose issues methodically by tracing the chain of events
- Fix problems through careful, targeted changes that maintain compatibility
- Test all modifications thoroughly

## Detailed Documentation

- [Unified WebSocket Guide](Unified-WebSocket-Guide) - Complete implementation details
- [Topic Reference](WebSocket-Topic-Reference) - Available topics and their usage
- [Message Types](WebSocket-Message-Types) - All supported message formats