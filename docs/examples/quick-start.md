# Quick Start Guide

Get started with ALANTRA-NEW-UI in minutes.

## Installation

### Create a New Project

```bash
# Using npm
npm create alantra-app my-app
cd my-app
npm install

# Using yarn
yarn create alantra-app my-app
cd my-app
yarn install
```

### Or Add to Existing Project

```bash
npm install @alantra/ui @alantra/core
# or
yarn add @alantra/ui @alantra/core
```

---

## Basic Setup

### 1. Wrap Your App with Providers

```jsx
// App.jsx
import { ThemeProvider, AuthProvider } from '@alantra/ui';

function App() {
  return (
    <ThemeProvider>
      <AuthProvider>
        <YourApp />
      </AuthProvider>
    </ThemeProvider>
  );
}

export default App;
```

### 2. Import Styles

```jsx
// main.jsx
import '@alantra/ui/dist/styles.css';
import './index.css';
```

---

## Your First Component

### Simple Button Example

```jsx
import { Button } from '@alantra/ui';

function MyComponent() {
  const handleClick = () => {
    alert('Button clicked!');
  };

  return (
    <div>
      <h1>Hello World</h1>
      <Button onClick={handleClick} variant="primary">
        Click Me
      </Button>
    </div>
  );
}
```

### Form Example

```jsx
import { Input, Button, Form } from '@alantra/ui';
import { useState } from 'react';

function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted:', formData);
  };

  const handleChange = (field) => (e) => {
    setFormData({ ...formData, [field]: e.target.value });
  };

  return (
    <Form onSubmit={handleSubmit}>
      <Input
        label="Name"
        value={formData.name}
        onChange={handleChange('name')}
        required
      />
      
      <Input
        label="Email"
        type="email"
        value={formData.email}
        onChange={handleChange('email')}
        required
      />
      
      <Input
        label="Message"
        value={formData.message}
        onChange={handleChange('message')}
        multiline
        rows={4}
      />
      
      <Button type="submit" variant="primary">
        Send Message
      </Button>
    </Form>
  );
}
```

---

## Using Hooks

### Authentication Hook

```jsx
import { useAuth } from '@alantra/hooks';
import { Button } from '@alantra/ui';

function UserProfile() {
  const { user, logout, isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <div>Please log in</div>;
  }

  return (
    <div>
      <h2>Welcome, {user.name}!</h2>
      <p>Email: {user.email}</p>
      <Button onClick={logout} variant="secondary">
        Logout
      </Button>
    </div>
  );
}
```

### Data Fetching Hook

```jsx
import { useFetch } from '@alantra/hooks';
import { Card, Spinner } from '@alantra/ui';

function UserList() {
  const { data, loading, error } = useFetch('/api/users');

  if (loading) return <Spinner />;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      {data.map(user => (
        <Card key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </Card>
      ))}
    </div>
  );
}
```

---

## Layout Components

### Basic Layout

```jsx
import { Container, Stack, Grid, Card } from '@alantra/ui';

function Dashboard() {
  return (
    <Container maxWidth="lg">
      <Stack spacing="2rem">
        <h1>Dashboard</h1>
        
        <Grid columns={3} gap="1rem">
          <Card>
            <h3>Total Users</h3>
            <p>1,234</p>
          </Card>
          
          <Card>
            <h3>Active Sessions</h3>
            <p>567</p>
          </Card>
          
          <Card>
            <h3>Revenue</h3>
            <p>$12,345</p>
          </Card>
        </Grid>
      </Stack>
    </Container>
  );
}
```

---

## Data Display

### Table Example

```jsx
import { Table } from '@alantra/ui';

function UsersTable() {
  const columns = [
    { key: 'id', label: 'ID' },
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' },
    { key: 'role', label: 'Role' }
  ];

  const data = [
    { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'User' }
  ];

  return (
    <Table
      columns={columns}
      data={data}
      sortable
      pagination
      pageSize={10}
    />
  );
}
```

---

## Feedback Components

### Toast Notifications

```jsx
import { Button, toast } from '@alantra/ui';

function NotificationDemo() {
  const showSuccess = () => {
    toast.success('Operation completed successfully!');
  };

  const showError = () => {
    toast.error('An error occurred');
  };

  const showWarning = () => {
    toast.warning('Please check your input');
  };

  return (
    <div>
      <Button onClick={showSuccess}>Show Success</Button>
      <Button onClick={showError} variant="danger">Show Error</Button>
      <Button onClick={showWarning} variant="warning">Show Warning</Button>
    </div>
  );
}
```

### Modal Dialog

```jsx
import { useState } from 'react';
import { Button, Modal } from '@alantra/ui';

function ModalDemo() {
  const [open, setOpen] = useState(false);

  const handleConfirm = () => {
    console.log('Confirmed!');
    setOpen(false);
  };

  return (
    <>
      <Button onClick={() => setOpen(true)}>
        Open Modal
      </Button>

      <Modal
        open={open}
        onClose={() => setOpen(false)}
        title="Confirm Action"
      >
        <p>Are you sure you want to proceed?</p>
        <div style={{ display: 'flex', gap: '0.5rem', justifyContent: 'flex-end' }}>
          <Button variant="ghost" onClick={() => setOpen(false)}>
            Cancel
          </Button>
          <Button variant="primary" onClick={handleConfirm}>
            Confirm
          </Button>
        </div>
      </Modal>
    </>
  );
}
```

---

## API Integration

### Initialize API Client

```jsx
// config/api.js
import { initializeApp } from '@alantra/core';

const app = initializeApp({
  apiKey: process.env.REACT_APP_API_KEY,
  baseUrl: process.env.REACT_APP_API_URL,
  timeout: 10000
});

export default app;
```

### Make API Calls

```jsx
import { fetchData, createResource } from '@alantra/data';

// GET request
async function getUsers() {
  const users = await fetchData('/users');
  return users;
}

// POST request
async function createUser(userData) {
  const newUser = await createResource('user', {
    name: userData.name,
    email: userData.email
  });
  return newUser;
}

// Usage in component
function CreateUser() {
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (data) => {
    setLoading(true);
    try {
      await createUser(data);
      toast.success('User created successfully!');
    } catch (error) {
      toast.error('Failed to create user');
    } finally {
      setLoading(false);
    }
  };

  return <UserForm onSubmit={handleSubmit} loading={loading} />;
}
```

---

## Theming

### Custom Theme

```jsx
import { ThemeProvider } from '@alantra/ui';

const customTheme = {
  colors: {
    primary: '#007bff',
    secondary: '#6c757d',
    success: '#28a745',
    danger: '#dc3545',
    warning: '#ffc107',
    info: '#17a2b8'
  },
  fonts: {
    body: 'system-ui, -apple-system, sans-serif',
    heading: 'Georgia, serif'
  },
  spacing: {
    sm: '0.5rem',
    md: '1rem',
    lg: '2rem',
    xl: '3rem'
  },
  borderRadius: {
    sm: '4px',
    md: '8px',
    lg: '12px'
  }
};

function App() {
  return (
    <ThemeProvider theme={customTheme}>
      <YourApp />
    </ThemeProvider>
  );
}
```

### Dark Mode

```jsx
import { useTheme } from '@alantra/hooks';

function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();

  return (
    <Button onClick={toggleTheme}>
      {theme === 'light' ? '🌙' : '☀️'}
      {theme === 'light' ? 'Dark Mode' : 'Light Mode'}
    </Button>
  );
}
```

---

## Next Steps

Now that you've got the basics, explore:

1. **[Component Documentation](../COMPONENTS.md)** - Full component reference
2. **[API Documentation](../API.md)** - Complete API guide
3. **[Architecture Guide](../ARCHITECTURE.md)** - System design
4. **[Examples](./README.md)** - More detailed examples

---

## Common Patterns

### Protected Routes

```jsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '@alantra/hooks';

function ProtectedRoute({ children }) {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

// Usage
<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

### Error Boundary

```jsx
import { Component } from 'react';
import { Alert } from '@alantra/ui';

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <Alert variant="error" title="Something went wrong">
          {this.state.error?.message}
        </Alert>
      );
    }

    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <YourApp />
</ErrorBoundary>
```

---

## Troubleshooting

### Common Issues

**Issue: Styles not loading**
```jsx
// Make sure you import styles
import '@alantra/ui/dist/styles.css';
```

**Issue: Components not rendering**
```jsx
// Ensure ThemeProvider wraps your app
<ThemeProvider>
  <App />
</ThemeProvider>
```

**Issue: API calls failing**
```jsx
// Check your API configuration
const app = initializeApp({
  apiKey: 'your-key',
  baseUrl: 'https://api.example.com'
});
```

---

## Get Help

- **Documentation**: [docs](../README.md)
- **GitHub Issues**: [github.com/your-repo/issues](https://github.com)
- **Discord**: Join our community
- **Email**: support@example.com

---

**Last Updated:** November 28, 2025
