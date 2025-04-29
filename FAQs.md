# Frequently Asked Questions

## Development

### How do I start the development server?
```bash
npm run dev
```

### How do I check for TypeScript errors?
```bash
npm run type-check
```

### How do I run tests?
```bash
npm run test
```
For specific tests:
```bash
npm test -- -t "test name"
```

### What's the recommended way to debug WebSocket issues?
Use the WebSocket monitoring components located in `src/components/debug/websocket/`. These provide real-time visibility into WebSocket connections, messages, and errors.

### How should I handle environment variables?
Use the `.env.local` file for local development overrides. These values will not be committed to Git.

## Deployment

### How do I deploy changes to the development environment?
```bash
npm run build:dev &
```
The changes will be immediately available at https://dev.degenduel.me

### How do I deploy changes to production?
```bash
npm run build:prod &
```
The changes will be immediately available at https://degenduel.me

### Do I need to restart NGINX after building?
No, the NGINX configuration automatically serves the content from the build directories.

## Architecture

### How is the WebSocket system organized?
The Unified WebSocket System (v69) provides a centralized WebSocket implementation using a topic-based subscription model through a single connection. See the [WebSocket System](WebSocket-System) documentation for details.

### What state management solution does the project use?
The project primarily uses React's Context API and custom hooks for state management. For specific features requiring more complex state, Zustand is used.

### How should I create new components?
Follow the existing patterns in the codebase. Place UI components in `src/components/ui/`, layout components in `src/components/layout/`, and feature-specific components in dedicated feature folders.

## WebSockets

### How do I subscribe to real-time updates?
Use the appropriate hook for the data you need:

```typescript
import { useTokenDataWebSocket } from 'src/hooks/websocket/useTokenDataWebSocket';

// Inside your component
const { data, loading, error } = useTokenDataWebSocket();
```

### How do I handle WebSocket authentication?
Authentication is handled automatically when you use the WebSocket hooks. Ensure your user is authenticated through the AuthContext before subscribing to authenticated topics.

### What should I do if I'm experiencing WebSocket connection issues?
1. Check if the WebSocket server is running
2. Verify you're using the correct WebSocket URL
3. Ensure your authentication token is valid
4. Check for network issues or firewalls blocking WebSocket connections
5. Look at the browser's Network tab to inspect WebSocket frames

### How do I implement a new WebSocket topic?
1. Add the topic to the topic constants
2. Create a new hook in `src/hooks/websocket/` following existing patterns
3. Implement any necessary transformations or business logic
4. Ensure proper TypeScript typing for the data