# Testing Guide

Comprehensive testing documentation for ALANTRA-NEW-UI.

## Table of Contents

- [Overview](#overview)
- [Testing Strategy](#testing-strategy)
- [Unit Testing](#unit-testing)
- [Integration Testing](#integration-testing)
- [End-to-End Testing](#end-to-end-testing)
- [Test Coverage](#test-coverage)
- [Best Practices](#best-practices)
- [Mocking](#mocking)
- [Performance Testing](#performance-testing)
- [Accessibility Testing](#accessibility-testing)

---

## Overview

We use a comprehensive testing approach to ensure code quality and reliability:

- **Unit Tests** - Test individual components and functions
- **Integration Tests** - Test component interactions
- **E2E Tests** - Test complete user flows
- **Visual Tests** - Test UI appearance
- **Accessibility Tests** - Ensure WCAG compliance

### Testing Stack

| Tool | Purpose |
|------|---------|
| Vitest | Unit & Integration Testing |
| React Testing Library | Component Testing |
| Playwright | E2E Testing |
| MSW | API Mocking |
| Axe | Accessibility Testing |

---

## Testing Strategy

### Testing Pyramid

```
        /\
       /  \
      / E2E \         Small number of E2E tests
     /______\
    /        \
   /Integration\     Moderate integration tests
  /_____________\
 /               \
/   Unit Tests    \   Large number of unit tests
/__________________\
```

### What to Test

**✅ DO Test:**
- Component rendering
- User interactions
- State changes
- API calls
- Error handling
- Edge cases
- Critical user flows

**❌ DON'T Test:**
- Implementation details
- Third-party libraries
- Styling (use visual tests)
- Trivial code

---

## Unit Testing

### Component Testing

#### Basic Component Test

```typescript
// Button.test.tsx
import { render, screen } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('applies variant class', () => {
    render(<Button variant="primary">Click me</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('btn-primary');
  });
  
  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});
```

#### Testing User Interactions

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button interactions', () => {
  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('handles keyboard interaction', async () => {
    const user = userEvent.setup();
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    const button = screen.getByRole('button');
    button.focus();
    await user.keyboard('{Enter}');
    
    expect(handleClick).toHaveBeenCalled();
  });
});
```

#### Testing with Props

```typescript
import { render, screen } from '@testing-library/react';
import { Card } from './Card';

describe('Card', () => {
  const defaultProps = {
    title: 'Test Card',
    content: 'Test content'
  };
  
  it('renders with default props', () => {
    render(<Card {...defaultProps} />);
    expect(screen.getByText('Test Card')).toBeInTheDocument();
    expect(screen.getByText('Test content')).toBeInTheDocument();
  });
  
  it('renders with custom variant', () => {
    render(<Card {...defaultProps} variant="elevated" />);
    expect(screen.getByText('Test Card').closest('div')).toHaveClass('card-elevated');
  });
});
```

### Hook Testing

```typescript
// useCounter.test.ts
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('initializes with default value', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });
  
  it('initializes with custom value', () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });
  
  it('increments count', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
  
  it('decrements count', () => {
    const { result } = renderHook(() => useCounter(5));
    
    act(() => {
      result.current.decrement();
    });
    
    expect(result.current.count).toBe(4);
  });
  
  it('resets count', () => {
    const { result } = renderHook(() => useCounter(10));
    
    act(() => {
      result.current.increment();
      result.current.reset();
    });
    
    expect(result.current.count).toBe(10);
  });
});
```

### Utility Function Testing

```typescript
// formatDate.test.ts
import { formatDate } from './formatDate';

describe('formatDate', () => {
  it('formats date with default format', () => {
    const date = new Date('2025-11-28');
    expect(formatDate(date)).toBe('2025-11-28');
  });
  
  it('formats date with custom format', () => {
    const date = new Date('2025-11-28');
    expect(formatDate(date, 'MM/DD/YYYY')).toBe('11/28/2025');
  });
  
  it('handles invalid date', () => {
    expect(formatDate('invalid')).toBe('Invalid Date');
  });
  
  it('formats timestamp', () => {
    const timestamp = 1732752000000;
    expect(formatDate(timestamp, 'YYYY-MM-DD')).toBe('2025-11-28');
  });
});
```

---

## Integration Testing

### Form Testing

```typescript
// LoginForm.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from './LoginForm';

describe('LoginForm', () => {
  it('submits form with valid data', async () => {
    const user = userEvent.setup();
    const handleSubmit = vi.fn();
    
    render(<LoginForm onSubmit={handleSubmit} />);
    
    // Fill in form
    await user.type(screen.getByLabelText('Email'), 'test@example.com');
    await user.type(screen.getByLabelText('Password'), 'password123');
    
    // Submit form
    await user.click(screen.getByRole('button', { name: /login/i }));
    
    // Verify submission
    await waitFor(() => {
      expect(handleSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
        password: 'password123'
      });
    });
  });
  
  it('shows validation errors', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={vi.fn()} />);
    
    // Submit without filling form
    await user.click(screen.getByRole('button', { name: /login/i }));
    
    // Check for errors
    expect(await screen.findByText('Email is required')).toBeInTheDocument();
    expect(await screen.findByText('Password is required')).toBeInTheDocument();
  });
  
  it('disables submit button while loading', async () => {
    const user = userEvent.setup();
    const handleSubmit = vi.fn(() => new Promise(resolve => setTimeout(resolve, 1000)));
    
    render(<LoginForm onSubmit={handleSubmit} />);
    
    await user.type(screen.getByLabelText('Email'), 'test@example.com');
    await user.type(screen.getByLabelText('Password'), 'password123');
    await user.click(screen.getByRole('button', { name: /login/i }));
    
    expect(screen.getByRole('button', { name: /loading/i })).toBeDisabled();
  });
});
```

### Testing with Context

```typescript
// UserProfile.test.tsx
import { render, screen } from '@testing-library/react';
import { AuthProvider } from '@/contexts/AuthContext';
import { UserProfile } from './UserProfile';

const mockUser = {
  id: '1',
  name: 'John Doe',
  email: 'john@example.com'
};

function renderWithAuth(ui: React.ReactElement, { user = mockUser } = {}) {
  return render(
    <AuthProvider value={{ user, isAuthenticated: !!user }}>
      {ui}
    </AuthProvider>
  );
}

describe('UserProfile', () => {
  it('displays user information when authenticated', () => {
    renderWithAuth(<UserProfile />);
    
    expect(screen.getByText('John Doe')).toBeInTheDocument();
    expect(screen.getByText('john@example.com')).toBeInTheDocument();
  });
  
  it('redirects to login when not authenticated', () => {
    renderWithAuth(<UserProfile />, { user: null });
    
    expect(screen.getByText('Please log in')).toBeInTheDocument();
  });
});
```

### Testing API Calls

```typescript
// UserList.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import { UserList } from './UserList';

const mockUsers = [
  { id: '1', name: 'John Doe' },
  { id: '2', name: 'Jane Smith' }
];

const server = setupServer(
  rest.get('/api/users', (req, res, ctx) => {
    return res(ctx.json(mockUsers));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('UserList', () => {
  it('displays users after loading', async () => {
    render(<UserList />);
    
    expect(screen.getByText('Loading...')).toBeInTheDocument();
    
    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument();
      expect(screen.getByText('Jane Smith')).toBeInTheDocument();
    });
  });
  
  it('handles API errors', async () => {
    server.use(
      rest.get('/api/users', (req, res, ctx) => {
        return res(ctx.status(500));
      })
    );
    
    render(<UserList />);
    
    expect(await screen.findByText(/error/i)).toBeInTheDocument();
  });
});
```

---

## End-to-End Testing

### Playwright Setup

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:3000',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    { name: 'firefox', use: { browserName: 'firefox' } },
    { name: 'webkit', use: { browserName: 'webkit' } },
  ],
});
```

### Authentication Flow Test

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test('user can login', async ({ page }) => {
    await page.goto('/login');
    
    // Fill in credentials
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'password123');
    
    // Submit form
    await page.click('button[type="submit"]');
    
    // Verify redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    
    // Verify user is logged in
    await expect(page.locator('text=Welcome, Test User')).toBeVisible();
  });
  
  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/login');
    
    await page.fill('[name="email"]', 'wrong@example.com');
    await page.fill('[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');
    
    await expect(page.locator('text=Invalid credentials')).toBeVisible();
  });
  
  test('user can logout', async ({ page }) => {
    // Login first
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    
    // Logout
    await page.click('button:has-text("Logout")');
    
    // Verify redirect to home
    await expect(page).toHaveURL('/');
  });
});
```

### CRUD Operations Test

```typescript
// e2e/posts.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Posts CRUD', () => {
  test('user can create a post', async ({ page }) => {
    await page.goto('/posts/new');
    
    await page.fill('[name="title"]', 'My Test Post');
    await page.fill('[name="content"]', 'This is the content of my test post.');
    await page.click('button:has-text("Publish")');
    
    await expect(page).toHaveURL(/\/posts\/\d+/);
    await expect(page.locator('h1')).toHaveText('My Test Post');
  });
  
  test('user can edit a post', async ({ page }) => {
    await page.goto('/posts/1');
    
    await page.click('button:has-text("Edit")');
    await page.fill('[name="title"]', 'Updated Title');
    await page.click('button:has-text("Save")');
    
    await expect(page.locator('h1')).toHaveText('Updated Title');
  });
  
  test('user can delete a post', async ({ page }) => {
    await page.goto('/posts/1');
    
    await page.click('button:has-text("Delete")');
    await page.click('button:has-text("Confirm")');
    
    await expect(page).toHaveURL('/posts');
    await expect(page.locator('text=Post deleted')).toBeVisible();
  });
});
```

### Page Navigation Test

```typescript
// e2e/navigation.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Navigation', () => {
  test('navigates through main pages', async ({ page }) => {
    await page.goto('/');
    
    // Navigate to About
    await page.click('a:has-text("About")');
    await expect(page).toHaveURL('/about');
    
    // Navigate to Contact
    await page.click('a:has-text("Contact")');
    await expect(page).toHaveURL('/contact');
    
    // Navigate back to Home
    await page.click('a:has-text("Home")');
    await expect(page).toHaveURL('/');
  });
  
  test('breadcrumbs work correctly', async ({ page }) => {
    await page.goto('/products/1');
    
    await page.click('nav[aria-label="Breadcrumb"] a:has-text("Products")');
    await expect(page).toHaveURL('/products');
    
    await page.click('nav[aria-label="Breadcrumb"] a:has-text("Home")');
    await expect(page).toHaveURL('/');
  });
});
```

---

## Test Coverage

### Running Coverage

```bash
# Run all tests with coverage
npm run test:coverage

# View coverage report
npm run coverage:report
```

### Coverage Thresholds

Configure in `vitest.config.ts`:

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80
      },
      exclude: [
        'node_modules/',
        'test/',
        '**/*.test.ts',
        '**/*.spec.ts'
      ]
    }
  }
});
```

### Coverage Goals

- **Critical paths:** 100%
- **Components:** 90%+
- **Utilities:** 100%
- **Overall:** 80%+

---

## Best Practices

### 1. Write Clear Test Names

```typescript
// ✅ Good - Descriptive
it('displays error message when email is invalid', () => {});
it('disables submit button while form is submitting', () => {});

// ❌ Bad - Vague
it('works', () => {});
it('test 1', () => {});
```

### 2. Follow Arrange-Act-Assert Pattern

```typescript
it('increments counter when button is clicked', () => {
  // Arrange
  const { result } = renderHook(() => useCounter());
  
  // Act
  act(() => {
    result.current.increment();
  });
  
  // Assert
  expect(result.current.count).toBe(1);
});
```

### 3. Test User Behavior, Not Implementation

```typescript
// ✅ Good - Tests behavior
it('shows success message after form submission', async () => {
  const user = userEvent.setup();
  render(<ContactForm />);
  
  await user.type(screen.getByLabelText('Name'), 'John');
  await user.click(screen.getByText('Submit'));
  
  expect(await screen.findByText('Message sent!')).toBeInTheDocument();
});

// ❌ Bad - Tests implementation
it('calls setState when button is clicked', () => {
  const setState = vi.fn();
  // Testing internal state management
});
```

### 4. Keep Tests Independent

```typescript
// ✅ Good - Each test is independent
describe('Counter', () => {
  it('increments from 0', () => {
    const counter = new Counter();
    counter.increment();
    expect(counter.value).toBe(1);
  });
  
  it('decrements from 0', () => {
    const counter = new Counter();
    counter.decrement();
    expect(counter.value).toBe(-1);
  });
});

// ❌ Bad - Tests depend on each other
describe('Counter', () => {
  const counter = new Counter();
  
  it('increments', () => {
    counter.increment();
    expect(counter.value).toBe(1);
  });
  
  it('decrements', () => {
    counter.decrement(); // Depends on previous test
    expect(counter.value).toBe(0);
  });
});
```

### 5. Use Data-Driven Tests

```typescript
describe('formatDate', () => {
  it.each([
    ['2025-11-28', 'YYYY-MM-DD', '2025-11-28'],
    ['2025-11-28', 'MM/DD/YYYY', '11/28/2025'],
    ['2025-11-28', 'DD-MM-YYYY', '28-11-2025'],
  ])('formats %s with %s as %s', (date, format, expected) => {
    expect(formatDate(date, format)).toBe(expected);
  });
});
```

---

## Mocking

### Mocking Functions

```typescript
import { vi } from 'vitest';

// Create mock function
const mockFn = vi.fn();

// Mock implementation
mockFn.mockImplementation((x) => x * 2);

// Mock return value
mockFn.mockReturnValue(42);

// Mock resolved value (Promise)
mockFn.mockResolvedValue({ data: 'success' });

// Mock rejected value (Promise)
mockFn.mockRejectedValue(new Error('Failed'));
```

### Mocking Modules

```typescript
// Mock entire module
vi.mock('@/api/users', () => ({
  fetchUsers: vi.fn(() => Promise.resolve([
    { id: '1', name: 'John' }
  ]))
}));

// Partial mock
vi.mock('@/utils', async () => {
  const actual = await vi.importActual('@/utils');
  return {
    ...actual,
    formatDate: vi.fn(() => '2025-11-28')
  };
});
```

### Mocking API with MSW

```typescript
// Setup MSW handlers
import { rest } from 'msw';
import { setupServer } from 'msw/node';

const handlers = [
  rest.get('/api/users', (req, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json([
        { id: '1', name: 'John' },
        { id: '2', name: 'Jane' }
      ])
    );
  }),
  
  rest.post('/api/users', async (req, res, ctx) => {
    const body = await req.json();
    return res(
      ctx.status(201),
      ctx.json({ id: '3', ...body })
    );
  })
];

const server = setupServer(...handlers);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## Performance Testing

### Testing Render Performance

```typescript
import { render } from '@testing-library/react';
import { LargeList } from './LargeList';

describe('LargeList Performance', () => {
  it('renders 1000 items efficiently', () => {
    const items = Array.from({ length: 1000 }, (_, i) => ({
      id: i,
      name: `Item ${i}`
    }));
    
    const startTime = performance.now();
    render(<LargeList items={items} />);
    const endTime = performance.now();
    
    expect(endTime - startTime).toBeLessThan(1000); // Should render in < 1s
  });
});
```

### Testing Memory Leaks

```typescript
describe('Memory Leaks', () => {
  it('cleans up event listeners on unmount', () => {
    const { unmount } = render(<Component />);
    
    const listenerCount = window.eventListeners?.length || 0;
    unmount();
    
    expect(window.eventListeners?.length || 0).toBe(listenerCount);
  });
});
```

---

## Accessibility Testing

### Using axe

```typescript
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

describe('Accessibility', () => {
  it('should not have accessibility violations', async () => {
    const { container } = render(<Button>Click me</Button>);
    const results = await axe(container);
    
    expect(results).toHaveNoViolations();
  });
});
```

### Testing Keyboard Navigation

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

describe('Keyboard Navigation', () => {
  it('navigates through form with Tab key', async () => {
    const user = userEvent.setup();
    render(<LoginForm />);
    
    const emailInput = screen.getByLabelText('Email');
    const passwordInput = screen.getByLabelText('Password');
    const submitButton = screen.getByRole('button', { name: /login/i });
    
    emailInput.focus();
    expect(emailInput).toHaveFocus();
    
    await user.tab();
    expect(passwordInput).toHaveFocus();
    
    await user.tab();
    expect(submitButton).toHaveFocus();
  });
});
```

### Testing Screen Reader Announcements

```typescript
describe('Screen Reader', () => {
  it('announces loading state', () => {
    render(<DataList loading />);
    
    expect(screen.getByRole('status')).toHaveTextContent('Loading...');
    expect(screen.getByRole('status')).toHaveAttribute('aria-live', 'polite');
  });
  
  it('announces errors', () => {
    render(<Form error="Invalid input" />);
    
    expect(screen.getByRole('alert')).toHaveTextContent('Invalid input');
    expect(screen.getByRole('alert')).toHaveAttribute('aria-live', 'assertive');
  });
});
```

---

## Continuous Integration

### GitHub Actions Example

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run unit tests
        run: npm test
      
      - name: Run E2E tests
        run: npm run test:e2e
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/react)
- [Playwright Documentation](https://playwright.dev/)
- [MSW Documentation](https://mswjs.io/)
- [Jest Axe](https://github.com/nickcolley/jest-axe)

---

**Last Updated:** November 28, 2025
