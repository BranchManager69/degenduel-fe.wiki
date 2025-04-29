# Component Library

DegenDuel uses a comprehensive component library organized by purpose and functionality. This modular approach ensures consistency, reusability, and maintainability across the application.

## Component Categories

### UI Components
Basic UI building blocks used throughout the application. Located in `src/components/ui/`.

- Buttons, inputs, selectors
- Cards, badges, dividers
- Loading indicators, skeletons
- Typography elements

### Layout Components
Components that define the structure and layout of pages. Located in `src/components/layout/`.

- Header, footer
- Navigation elements
- Sidebars, panels
- Price tickers

### Feature Components
Components specific to application features. Located in dedicated feature folders in `src/components/`.

- Contest components
- Token-related components
- Profile and user-related components
- Admin components

## Component Structure

Each component typically follows a consistent structure:

```
ComponentName/
├── ComponentName.tsx     # Main component
├── ComponentName.test.ts # Tests
├── index.ts              # Re-export
└── types.ts              # Type definitions (optional)
```

## Component Documentation

### UI Components
- [UI Components](UI-Components) - Basic UI elements

### Layout Components
- [Layout Components](Layout-Components) - Page structure components

### Feature Components
- [Feature Components](Feature-Components) - Feature-specific components

## Component Design Principles

1. **Single Responsibility**: Each component should have one clear purpose
2. **Composability**: Components should be easily combined
3. **Reusability**: Design for reuse across the application
4. **Consistency**: Follow established patterns and styles
5. **Accessibility**: Ensure components are accessible and keyboard navigable

## Using Components

Import components directly from their module:

```typescript
import { Button } from 'src/components/ui/Button';
import { Header } from 'src/components/layout/Header';
import { TokenCard } from 'src/components/tokens-list/TokenCard';
```

Alternatively, some components can be imported through index files:

```typescript
import { Button, Card, Input } from 'src/components/ui';
```