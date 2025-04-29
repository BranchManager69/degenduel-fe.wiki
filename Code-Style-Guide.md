# Code Style Guide

This guide outlines the coding standards and conventions used in the DegenDuel frontend codebase.

## General Guidelines

- Write clean, readable, and maintainable code
- Follow consistent naming conventions
- Keep functions small and focused
- Comment complex logic
- Use proper indentation and formatting
- Use TypeScript for type safety

## File Organization

### Imports Order

Imports should be organized in the following order:

1. Built-in Node.js modules
2. External modules (from npm)
3. Internal modules (absolute imports)
4. Parent/sibling modules (relative imports)
5. Index imports

Example:

```typescript
// Built-in modules (none in browser context)

// External modules
import React, { useState, useEffect } from 'react';
import { motion } from 'framer-motion';
import classNames from 'classnames';

// Internal modules (absolute imports)
import { useTokenData } from 'src/hooks/useTokenData';
import { formatCurrency } from 'src/utils/format';

// Parent/sibling modules (relative imports)
import { TokenCard } from '../TokenCard';
import { useTokenSelection } from './hooks/useTokenSelection';

// Index imports
import './styles.css';
```

### File Structure

- One component per file
- Related components in a directory
- Utility functions in separate files
- Types in dedicated type files or alongside components

## Naming Conventions

- **PascalCase** for component names, interfaces, and types
- **camelCase** for variables, functions, and instances
- **UPPER_CASE** for constants and static values
- **kebab-case** for file names (except for components which use PascalCase)

Examples:

```typescript
// Component (PascalCase)
const UserProfile: React.FC<UserProfileProps> = () => {
  // ...
};

// Function (camelCase)
const calculateTotalValue = (prices: number[]): number => {
  // ...
};

// Constant (UPPER_CASE)
const MAX_TOKENS_PER_PAGE = 20;

// Interface (PascalCase with I prefix)
interface IUserProfileProps {
  username: string;
  avatar: string;
}

// Type (PascalCase)
type TokenStatus = 'active' | 'inactive' | 'pending';
```

## React Conventions

### Component Structure

```typescript
import React, { useState, useEffect } from 'react';
import { useTokenData } from 'src/hooks/useTokenData';
import { TokenCard } from '../TokenCard';
import { formatCurrency } from 'src/utils/format';

interface TokenGridProps {
  filter?: string;
  sortBy?: 'name' | 'price' | 'change';
}

export const TokenGrid: React.FC<TokenGridProps> = ({ 
  filter = '', 
  sortBy = 'name' 
}) => {
  const [tokens, setTokens] = useState<Token[]>([]);
  const { data, loading, error } = useTokenData();
  
  useEffect(() => {
    if (data) {
      // Process data
      setTokens(data);
    }
  }, [data]);
  
  // Component logic
  
  return (
    <div className="token-grid">
      {/* JSX content */}
    </div>
  );
};
```

### Hooks

- Use descriptive names that reflect their purpose
- Extract complex logic into custom hooks
- Keep hooks concise and focused
- Follow the React hooks rules

Example:

```typescript
import { useState, useEffect } from 'react';
import { fetchTokens } from 'src/services/api';

export const useTokens = (filter = '') => {
  const [tokens, setTokens] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const getTokens = async () => {
      setLoading(true);
      try {
        const data = await fetchTokens(filter);
        setTokens(data);
        setError(null);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };
    
    getTokens();
  }, [filter]);
  
  return { tokens, loading, error };
};
```

## TypeScript Conventions

- Use strong typing and avoid `any` types
- Define interfaces for component props
- Export types and interfaces for reuse
- Use generics appropriately
- Leverage TypeScript utility types

## Error Handling

- Use try/catch blocks for async operations
- Provide meaningful error messages
- Handle errors at appropriate levels
- Use centralized error handling when possible

Example:

```typescript
const fetchData = async () => {
  try {
    const response = await api.get('/endpoint');
    return response.data;
  } catch (error) {
    if (error.response && error.response.status === 404) {
      throw new Error('Resource not found');
    }
    throw new Error('Failed to fetch data');
  }
};
```

## Comments and Documentation

- Add JSDoc comments for functions and components
- Comment complex logic and edge cases
- Keep comments updated when code changes
- Document any non-obvious behavior

Example:

```typescript
/**
 * Calculates the weighted average of token prices
 * @param prices - Array of token prices
 * @param weights - Array of weights corresponding to prices
 * @returns Weighted average price
 */
export const calculateWeightedAverage = (
  prices: number[], 
  weights: number[]
): number => {
  // Implementation
};
```

## Testing

- Write tests for components and hooks
- Use descriptive test names
- Test edge cases and error states
- Keep tests independent and isolated

Example:

```typescript
describe('TokenCard', () => {
  it('renders token information correctly', () => {
    // Test implementation
  });
  
  it('shows price change in green when positive', () => {
    // Test implementation
  });
  
  it('shows loading state when data is loading', () => {
    // Test implementation
  });
});
```