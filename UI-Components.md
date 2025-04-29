# UI Components

This page documents the core UI components used throughout the DegenDuel frontend application.

## Base Components

### Button

Located in `src/components/ui/Button.tsx`

The Button component is used for all clickable actions throughout the application.

**Usage:**

```tsx
import { Button } from 'src/components/ui/Button';

<Button variant="primary" size="md" onClick={() => console.log('clicked')}>
  Click Me
</Button>
```

**Props:**

- `variant`: 'primary' | 'secondary' | 'success' | 'danger' | 'warning' | 'info'
- `size`: 'sm' | 'md' | 'lg'
- `disabled`: boolean
- `fullWidth`: boolean
- `onClick`: () => void

### Input

Located in `src/components/ui/Input.tsx`

The Input component is used for text input fields.

**Usage:**

```tsx
import { Input } from 'src/components/ui/Input';

<Input 
  type="text"
  placeholder="Enter your name"
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```

**Props:**

- `type`: 'text' | 'password' | 'email' | 'number'
- `placeholder`: string
- `value`: string | number
- `onChange`: (e: React.ChangeEvent<HTMLInputElement>) => void
- `disabled`: boolean
- `error`: string

### Select

Located in `src/components/ui/Select.tsx`

The Select component is used for dropdown selections.

**Usage:**

```tsx
import { Select } from 'src/components/ui/Select';

<Select
  options={[
    { value: 'option1', label: 'Option 1' },
    { value: 'option2', label: 'Option 2' }
  ]}
  value="option1"
  onChange={(value) => console.log(value)}
/>
```

**Props:**

- `options`: Array<{ value: string, label: string }>
- `value`: string
- `onChange`: (value: string) => void
- `placeholder`: string
- `disabled`: boolean

### Card

Located in `src/components/ui/Card.tsx`

The Card component is used to group related content.

**Usage:**

```tsx
import { Card } from 'src/components/ui/Card';

<Card title="User Information">
  <p>This is the card content</p>
</Card>
```

**Props:**

- `title`: string (optional)
- `children`: React.ReactNode
- `className`: string (optional)

## Display Components

### Badge

Located in `src/components/ui/Badge.tsx`

The Badge component is used to highlight status or categories.

**Usage:**

```tsx
import { Badge } from 'src/components/ui/Badge';

<Badge variant="success">Completed</Badge>
```

**Props:**

- `variant`: 'primary' | 'secondary' | 'success' | 'danger' | 'warning' | 'info'
- `children`: React.ReactNode

### Spinner

Located in `src/components/ui/Spinner.tsx`

The Spinner component is used to indicate loading states.

**Usage:**

```tsx
import { Spinner } from 'src/components/ui/Spinner';

<Spinner size="md" />
```

**Props:**

- `size`: 'sm' | 'md' | 'lg'

### Skeleton

Located in `src/components/ui/Skeleton.tsx`

The Skeleton component is used for content loading states.

**Usage:**

```tsx
import { Skeleton } from 'src/components/ui/Skeleton';

<Skeleton width="100%" height="20px" />
```

**Props:**

- `width`: string
- `height`: string
- `count`: number (default: 1)
- `circle`: boolean

## Form Components

### Switch

Located in `src/components/ui/Switch.tsx`

The Switch component is used for boolean toggle inputs.

**Usage:**

```tsx
import { Switch } from 'src/components/ui/Switch';

<Switch
  checked={isEnabled}
  onChange={(checked) => setIsEnabled(checked)}
  label="Enable feature"
/>
```

**Props:**

- `checked`: boolean
- `onChange`: (checked: boolean) => void
- `label`: string
- `disabled`: boolean

### Slider

Located in `src/components/ui/Slider.tsx`

The Slider component is used for range inputs.

**Usage:**

```tsx
import { Slider } from 'src/components/ui/Slider';

<Slider
  min={0}
  max={100}
  value={50}
  onChange={(value) => console.log(value)}
/>
```

**Props:**

- `min`: number
- `max`: number
- `value`: number
- `onChange`: (value: number) => void
- `step`: number
- `disabled`: boolean