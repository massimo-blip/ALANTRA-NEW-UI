# API Documentation

Complete reference for all public APIs in ALANTRA-NEW-UI.

## Table of Contents

- [Core API](#core-api)
- [Authentication API](#authentication-api)
- [Data Management API](#data-management-api)
- [Utility Functions](#utility-functions)
- [Hooks](#hooks)
- [Error Handling](#error-handling)

---

## Core API

### `initializeApp(config)`

Initializes the application with the provided configuration.

**Parameters:**
- `config` (Object): Configuration object
  - `apiKey` (string): API key for authentication
  - `baseUrl` (string): Base URL for API calls
  - `timeout` (number, optional): Request timeout in milliseconds (default: 5000)
  - `retryAttempts` (number, optional): Number of retry attempts (default: 3)

**Returns:** `Promise<AppInstance>`

**Example:**

```javascript
import { initializeApp } from '@alantra/core';

const app = await initializeApp({
  apiKey: 'your-api-key',
  baseUrl: 'https://api.example.com',
  timeout: 10000,
  retryAttempts: 3
});
```

**Throws:**
- `ConfigurationError` - If required configuration is missing
- `NetworkError` - If unable to connect to the API

---

### `getVersion()`

Returns the current version of the library.

**Returns:** `string`

**Example:**

```javascript
import { getVersion } from '@alantra/core';

console.log(getVersion()); // "1.0.0"
```

---

## Authentication API

### `authenticate(credentials)`

Authenticates a user with the provided credentials.

**Parameters:**
- `credentials` (Object): User credentials
  - `username` (string): User's username
  - `password` (string): User's password
  - `rememberMe` (boolean, optional): Whether to persist the session

**Returns:** `Promise<AuthToken>`

**Example:**

```javascript
import { authenticate } from '@alantra/auth';

try {
  const token = await authenticate({
    username: 'user@example.com',
    password: 'securePassword123',
    rememberMe: true
  });
  
  console.log('Authenticated:', token.accessToken);
} catch (error) {
  console.error('Authentication failed:', error.message);
}
```

**Response Structure:**

```typescript
interface AuthToken {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
  tokenType: string;
}
```

---

### `logout()`

Logs out the current user and clears the session.

**Returns:** `Promise<void>`

**Example:**

```javascript
import { logout } from '@alantra/auth';

await logout();
console.log('User logged out successfully');
```

---

### `refreshToken(token)`

Refreshes an expired access token.

**Parameters:**
- `token` (string): The refresh token

**Returns:** `Promise<AuthToken>`

**Example:**

```javascript
import { refreshToken } from '@alantra/auth';

const newToken = await refreshToken(oldToken.refreshToken);
```

---

## Data Management API

### `fetchData(endpoint, options)`

Fetches data from a specified endpoint.

**Parameters:**
- `endpoint` (string): API endpoint path
- `options` (Object, optional): Request options
  - `method` (string): HTTP method (default: 'GET')
  - `headers` (Object): Custom headers
  - `params` (Object): Query parameters
  - `body` (any): Request body
  - `cache` (boolean): Whether to cache the response (default: true)

**Returns:** `Promise<Response>`

**Example:**

```javascript
import { fetchData } from '@alantra/data';

// Simple GET request
const users = await fetchData('/users');

// POST request with body
const newUser = await fetchData('/users', {
  method: 'POST',
  body: {
    name: 'John Doe',
    email: 'john@example.com'
  }
});

// GET with query parameters
const filteredUsers = await fetchData('/users', {
  params: {
    status: 'active',
    limit: 10
  }
});
```

---

### `createResource(type, data)`

Creates a new resource of the specified type.

**Parameters:**
- `type` (string): Resource type (e.g., 'user', 'post', 'comment')
- `data` (Object): Resource data

**Returns:** `Promise<Resource>`

**Example:**

```javascript
import { createResource } from '@alantra/data';

const newPost = await createResource('post', {
  title: 'My First Post',
  content: 'This is the content of my post',
  author: 'john-doe',
  tags: ['tutorial', 'javascript']
});

console.log('Created post with ID:', newPost.id);
```

---

### `updateResource(type, id, data)`

Updates an existing resource.

**Parameters:**
- `type` (string): Resource type
- `id` (string | number): Resource ID
- `data` (Object): Updated data

**Returns:** `Promise<Resource>`

**Example:**

```javascript
import { updateResource } from '@alantra/data';

const updatedPost = await updateResource('post', 123, {
  title: 'Updated Title',
  content: 'Updated content'
});
```

---

### `deleteResource(type, id)`

Deletes a resource.

**Parameters:**
- `type` (string): Resource type
- `id` (string | number): Resource ID

**Returns:** `Promise<void>`

**Example:**

```javascript
import { deleteResource } from '@alantra/data';

await deleteResource('post', 123);
console.log('Post deleted successfully');
```

---

## Utility Functions

### `formatDate(date, format)`

Formats a date according to the specified format.

**Parameters:**
- `date` (Date | string | number): Date to format
- `format` (string, optional): Format string (default: 'YYYY-MM-DD')

**Returns:** `string`

**Example:**

```javascript
import { formatDate } from '@alantra/utils';

formatDate(new Date(), 'YYYY-MM-DD'); // "2025-11-28"
formatDate('2025-11-28', 'MM/DD/YYYY'); // "11/28/2025"
formatDate(1732752000000, 'DD MMM YYYY'); // "28 Nov 2025"
```

**Supported Format Tokens:**
- `YYYY` - 4-digit year
- `MM` - 2-digit month
- `DD` - 2-digit day
- `HH` - 2-digit hours (24-hour)
- `mm` - 2-digit minutes
- `ss` - 2-digit seconds

---

### `debounce(func, wait)`

Creates a debounced function that delays invoking `func` until after `wait` milliseconds.

**Parameters:**
- `func` (Function): Function to debounce
- `wait` (number): Milliseconds to wait

**Returns:** `Function`

**Example:**

```javascript
import { debounce } from '@alantra/utils';

const handleSearch = debounce((query) => {
  console.log('Searching for:', query);
  // Perform search...
}, 300);

// Usage in an input handler
input.addEventListener('input', (e) => {
  handleSearch(e.target.value);
});
```

---

### `throttle(func, limit)`

Creates a throttled function that only invokes `func` at most once per `limit` milliseconds.

**Parameters:**
- `func` (Function): Function to throttle
- `limit` (number): Milliseconds to throttle

**Returns:** `Function`

**Example:**

```javascript
import { throttle } from '@alantra/utils';

const handleScroll = throttle(() => {
  console.log('Scroll position:', window.scrollY);
}, 100);

window.addEventListener('scroll', handleScroll);
```

---

### `deepClone(obj)`

Creates a deep copy of an object.

**Parameters:**
- `obj` (any): Object to clone

**Returns:** `any`

**Example:**

```javascript
import { deepClone } from '@alantra/utils';

const original = {
  name: 'John',
  address: {
    city: 'New York',
    zip: '10001'
  }
};

const copy = deepClone(original);
copy.address.city = 'Boston';

console.log(original.address.city); // "New York" (unchanged)
console.log(copy.address.city); // "Boston"
```

---

### `validateEmail(email)`

Validates an email address.

**Parameters:**
- `email` (string): Email address to validate

**Returns:** `boolean`

**Example:**

```javascript
import { validateEmail } from '@alantra/utils';

validateEmail('user@example.com'); // true
validateEmail('invalid-email'); // false
```

---

## Hooks

### `useAuth()`

Hook for accessing authentication state and methods.

**Returns:** `AuthContext`

**Example:**

```javascript
import { useAuth } from '@alantra/hooks';

function LoginComponent() {
  const { user, login, logout, isAuthenticated } = useAuth();
  
  if (isAuthenticated) {
    return (
      <div>
        <p>Welcome, {user.name}!</p>
        <button onClick={logout}>Logout</button>
      </div>
    );
  }
  
  return <LoginForm onSubmit={login} />;
}
```

**Context Properties:**
- `user` (Object | null): Current user object
- `isAuthenticated` (boolean): Whether user is authenticated
- `login` (Function): Function to log in
- `logout` (Function): Function to log out
- `isLoading` (boolean): Whether auth state is loading

---

### `useFetch(endpoint, options)`

Hook for fetching data with automatic loading and error states.

**Parameters:**
- `endpoint` (string): API endpoint
- `options` (Object, optional): Fetch options

**Returns:** `FetchResult`

**Example:**

```javascript
import { useFetch } from '@alantra/hooks';

function UserList() {
  const { data, loading, error, refetch } = useFetch('/users');
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <div>
      <button onClick={refetch}>Refresh</button>
      <ul>
        {data.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Return Properties:**
- `data` (any): Fetched data
- `loading` (boolean): Loading state
- `error` (Error | null): Error object if request failed
- `refetch` (Function): Function to refetch data

---

### `useLocalStorage(key, initialValue)`

Hook for managing localStorage with React state.

**Parameters:**
- `key` (string): localStorage key
- `initialValue` (any): Initial value if key doesn't exist

**Returns:** `[value, setValue]`

**Example:**

```javascript
import { useLocalStorage } from '@alantra/hooks';

function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
```

---

### `useDebounce(value, delay)`

Hook for debouncing a value.

**Parameters:**
- `value` (any): Value to debounce
- `delay` (number): Delay in milliseconds

**Returns:** `any` - Debounced value

**Example:**

```javascript
import { useDebounce } from '@alantra/hooks';
import { useState, useEffect } from 'react';

function SearchComponent() {
  const [searchTerm, setSearchTerm] = useState('');
  const debouncedSearchTerm = useDebounce(searchTerm, 500);
  
  useEffect(() => {
    if (debouncedSearchTerm) {
      // Perform search with debounced term
      console.log('Searching for:', debouncedSearchTerm);
    }
  }, [debouncedSearchTerm]);
  
  return (
    <input
      type="text"
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

---

## Error Handling

### Error Types

All API errors extend the base `AlantraError` class:

```typescript
class AlantraError extends Error {
  code: string;
  statusCode?: number;
  details?: any;
}
```

**Common Error Types:**

#### `ConfigurationError`
Thrown when configuration is invalid or missing.

```javascript
try {
  initializeApp({ /* missing required fields */ });
} catch (error) {
  if (error instanceof ConfigurationError) {
    console.error('Configuration error:', error.message);
  }
}
```

#### `NetworkError`
Thrown when network requests fail.

```javascript
try {
  await fetchData('/users');
} catch (error) {
  if (error instanceof NetworkError) {
    console.error('Network error:', error.message);
    console.error('Status code:', error.statusCode);
  }
}
```

#### `AuthenticationError`
Thrown when authentication fails.

```javascript
try {
  await authenticate({ username, password });
} catch (error) {
  if (error instanceof AuthenticationError) {
    console.error('Authentication failed:', error.message);
  }
}
```

#### `ValidationError`
Thrown when input validation fails.

```javascript
try {
  await createResource('user', { /* invalid data */ });
} catch (error) {
  if (error instanceof ValidationError) {
    console.error('Validation error:', error.message);
    console.error('Details:', error.details);
  }
}
```

### Global Error Handler

You can set up a global error handler:

```javascript
import { setErrorHandler } from '@alantra/core';

setErrorHandler((error) => {
  console.error('Global error:', error);
  // Send to error tracking service
  trackError(error);
  // Show user notification
  showNotification('An error occurred', 'error');
});
```

---

## Best Practices

### 1. Always Handle Errors

```javascript
// ✅ Good
try {
  const data = await fetchData('/users');
  processData(data);
} catch (error) {
  handleError(error);
}

// ❌ Bad
const data = await fetchData('/users'); // Unhandled promise rejection
```

### 2. Use Type Checking

```javascript
// ✅ Good
import { validateEmail } from '@alantra/utils';

if (validateEmail(email)) {
  await sendEmail(email);
}

// ❌ Bad
await sendEmail(email); // No validation
```

### 3. Implement Proper Authentication

```javascript
// ✅ Good
const { isAuthenticated } = useAuth();
if (!isAuthenticated) {
  return <Redirect to="/login" />;
}

// ❌ Bad
// No authentication check
```

### 4. Cache When Appropriate

```javascript
// ✅ Good - Cache static data
const countries = await fetchData('/countries', { cache: true });

// ✅ Good - Don't cache dynamic data
const userActivity = await fetchData('/user/activity', { cache: false });
```

---

## Migration Guide

### Upgrading from v0.x to v1.x

Key changes in v1.0:

1. **Authentication API** - New token-based authentication
2. **Hook names** - Renamed for consistency (see mapping below)
3. **Error handling** - New error types and structured errors

**Hook Name Changes:**

| Old Name | New Name |
|----------|----------|
| `useAuthState` | `useAuth` |
| `useApiCall` | `useFetch` |
| `useStorage` | `useLocalStorage` |

---

## Support

For questions about the API:

- Check the [examples directory](./examples/)
- Review the [component documentation](./COMPONENTS.md)
- Open an issue on GitHub
- Contact the development team

**Last Updated:** November 28, 2025
