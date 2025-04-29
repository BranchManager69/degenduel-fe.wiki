# Deployment

This page describes the deployment process and environments for the DegenDuel frontend.

## Deployment Architecture

The DegenDuel frontend is deployed through a simple yet efficient NGINX-based architecture:

- NGINX is configured to serve `dist-dev/` content at https://dev.degenduel.me
- NGINX is configured to serve `dist/` content at https://degenduel.me

## Build Process

### Development Build

The development build is unminified for easier debugging:

```bash
npm run build:dev
```

This command builds the application and outputs to the `dist-dev/` directory.

### Production Build

The production build is optimized and minified:

```bash
npm run build:prod
```

This command builds the application and outputs to the `dist/` directory.

## Deployment Process

1. Run the appropriate build command
2. The build output is automatically served by NGINX
3. Changes are immediately available at the corresponding domain
4. No server restart is required

## Deployment Tips

- Always run build commands in the background by appending `&` to the command:
  ```bash
  npm run build:prod &
  ```
- After deploying, verify the site is functioning correctly
- Check the browser console for any errors
- Test critical functionality

## Environment Configuration

The frontend uses environment variables to configure its behavior:

- `.env` - Production configuration
- `.env.development` - Development configuration
- `.env.local` - Local overrides (not committed to Git)

Key environment variables:

- `VITE_WS_URL` - WebSocket server URL
- `VITE_API_URL` - API server URL
- `VITE_ENV` - Current environment name

## Rollback Procedure

If a deployment causes issues:

1. Identify the problematic changes
2. Fix the issues in your development environment
3. Run the build command again to deploy the fixed version
4. For critical issues, roll back to a previous version:
   ```bash
   git checkout [previous-commit-hash]
   npm run build:prod &
   ```

## Monitoring Deployments

- Check server logs for any errors
- Monitor application performance
- Watch for increased error rates
- Use browser developer tools to identify client-side issues