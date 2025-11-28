# Component Documentation

Complete guide to all UI components in ALANTRA-NEW-UI.

## Table of Contents

- [Core Components](#core-components)
- [Form Components](#form-components)
- [Layout Components](#layout-components)
- [Data Display Components](#data-display-components)
- [Feedback Components](#feedback-components)
- [Navigation Components](#navigation-components)
- [Component Props Reference](#component-props-reference)

---

## Core Components

### Button

A versatile button component with multiple variants and sizes.

**Import:**

```javascript
import { Button } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| variant | 'primary' \| 'secondary' \| 'outline' \| 'ghost' \| 'danger' | 'primary' | Button style variant |
| size | 'sm' \| 'md' \| 'lg' | 'md' | Button size |
| disabled | boolean | false | Whether button is disabled |
| loading | boolean | false | Show loading spinner |
| fullWidth | boolean | false | Button takes full width |
| onClick | function | - | Click handler |
| children | ReactNode | - | Button content |

**Examples:**

```jsx
// Basic usage
<Button onClick={handleClick}>
  Click me
</Button>

// Different variants
<Button variant="primary">Primary</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="danger">Danger</Button>

// Sizes
<Button size="sm">Small</Button>
<Button size="md">Medium</Button>
<Button size="lg">Large</Button>

// Loading state
<Button loading>
  Saving...
</Button>

// Disabled state
<Button disabled>
  Disabled
</Button>

// Full width
<Button fullWidth>
  Full Width Button
</Button>

// With icon
<Button>
  <Icon name="plus" />
  Add Item
</Button>
```

**Accessibility:**

- Supports keyboard navigation (Enter and Space keys)
- Proper ARIA attributes
- Focus visible styles
- Disabled state announced to screen readers

---

### Input

A flexible input component with validation and error handling.

**Import:**

```javascript
import { Input } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| type | string | 'text' | Input type (text, email, password, etc.) |
| value | string | - | Input value |
| placeholder | string | - | Placeholder text |
| label | string | - | Input label |
| error | string | - | Error message |
| disabled | boolean | false | Whether input is disabled |
| required | boolean | false | Whether input is required |
| onChange | function | - | Change handler |
| onBlur | function | - | Blur handler |

**Examples:**

```jsx
// Basic input
<Input
  placeholder="Enter your name"
  onChange={(e) => setValue(e.target.value)}
/>

// With label
<Input
  label="Email Address"
  type="email"
  placeholder="email@example.com"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>

// With error
<Input
  label="Password"
  type="password"
  value={password}
  error="Password must be at least 8 characters"
  onChange={(e) => setPassword(e.target.value)}
/>

// Required field
<Input
  label="Username"
  required
  value={username}
  onChange={(e) => setUsername(e.target.value)}
/>

// Disabled
<Input
  label="Read-only field"
  value="Cannot edit"
  disabled
/>
```

**Form Integration:**

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  
  const handleSubmit = (e) => {
    e.preventDefault();
    // Validation logic
    if (!email) {
      setErrors(prev => ({ ...prev, email: 'Email is required' }));
    }
    if (password.length < 8) {
      setErrors(prev => ({ ...prev, password: 'Password too short' }));
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <Input
        label="Email"
        type="email"
        value={email}
        error={errors.email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <Input
        label="Password"
        type="password"
        value={password}
        error={errors.password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <Button type="submit">Login</Button>
    </form>
  );
}
```

---

### Card

A container component for grouping related content.

**Import:**

```javascript
import { Card } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| variant | 'default' \| 'outlined' \| 'elevated' | 'default' | Card style |
| padding | 'none' \| 'sm' \| 'md' \| 'lg' | 'md' | Internal padding |
| children | ReactNode | - | Card content |
| onClick | function | - | Click handler (makes card clickable) |
| hoverable | boolean | false | Add hover effect |

**Sub-components:**

- `Card.Header` - Card header section
- `Card.Body` - Card body section
- `Card.Footer` - Card footer section

**Examples:**

```jsx
// Basic card
<Card>
  <h3>Card Title</h3>
  <p>Card content goes here</p>
</Card>

// With sections
<Card variant="elevated">
  <Card.Header>
    <h3>User Profile</h3>
  </Card.Header>
  <Card.Body>
    <p>Name: John Doe</p>
    <p>Email: john@example.com</p>
  </Card.Body>
  <Card.Footer>
    <Button>Edit Profile</Button>
  </Card.Footer>
</Card>

// Clickable card
<Card onClick={handleClick} hoverable>
  <h3>Click me</h3>
  <p>This entire card is clickable</p>
</Card>

// Different variants
<Card variant="outlined">Outlined Card</Card>
<Card variant="elevated">Elevated Card</Card>
```

---

## Form Components

### Form

A comprehensive form component with validation.

**Import:**

```javascript
import { Form } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| onSubmit | function | - | Form submit handler |
| initialValues | object | {} | Initial form values |
| validation | object | - | Validation rules |
| children | ReactNode | - | Form fields |

**Examples:**

```jsx
<Form
  initialValues={{ name: '', email: '' }}
  onSubmit={handleSubmit}
  validation={{
    name: (value) => {
      if (!value) return 'Name is required';
      if (value.length < 2) return 'Name too short';
    },
    email: (value) => {
      if (!value) return 'Email is required';
      if (!validateEmail(value)) return 'Invalid email';
    }
  }}
>
  {({ values, errors, handleChange }) => (
    <>
      <Input
        label="Name"
        value={values.name}
        error={errors.name}
        onChange={handleChange('name')}
      />
      <Input
        label="Email"
        type="email"
        value={values.email}
        error={errors.email}
        onChange={handleChange('email')}
      />
      <Button type="submit">Submit</Button>
    </>
  )}
</Form>
```

---

### Select

A dropdown select component.

**Import:**

```javascript
import { Select } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| options | array | - | Array of options |
| value | string | - | Selected value |
| placeholder | string | - | Placeholder text |
| label | string | - | Select label |
| error | string | - | Error message |
| onChange | function | - | Change handler |
| multiple | boolean | false | Allow multiple selections |

**Examples:**

```jsx
// Basic select
<Select
  label="Country"
  options={[
    { value: 'us', label: 'United States' },
    { value: 'uk', label: 'United Kingdom' },
    { value: 'ca', label: 'Canada' }
  ]}
  value={country}
  onChange={(value) => setCountry(value)}
/>

// Multiple select
<Select
  label="Interests"
  multiple
  options={[
    { value: 'sports', label: 'Sports' },
    { value: 'music', label: 'Music' },
    { value: 'art', label: 'Art' }
  ]}
  value={interests}
  onChange={(values) => setInterests(values)}
/>
```

---

### Checkbox

A checkbox input component.

**Import:**

```javascript
import { Checkbox } from '@alantra/components';
```

**Examples:**

```jsx
// Basic checkbox
<Checkbox
  label="I agree to the terms"
  checked={agreed}
  onChange={(checked) => setAgreed(checked)}
/>

// Checkbox group
<div>
  <Checkbox
    label="Option 1"
    checked={options.includes('1')}
    onChange={(checked) => {
      if (checked) {
        setOptions([...options, '1']);
      } else {
        setOptions(options.filter(o => o !== '1'));
      }
    }}
  />
  <Checkbox label="Option 2" />
  <Checkbox label="Option 3" />
</div>
```

---

### Radio

A radio input component.

**Import:**

```javascript
import { Radio, RadioGroup } from '@alantra/components';
```

**Examples:**

```jsx
<RadioGroup
  label="Select size"
  value={size}
  onChange={setSize}
>
  <Radio value="small" label="Small" />
  <Radio value="medium" label="Medium" />
  <Radio value="large" label="Large" />
</RadioGroup>
```

---

## Layout Components

### Container

A responsive container component for centering content.

**Import:**

```javascript
import { Container } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| maxWidth | 'sm' \| 'md' \| 'lg' \| 'xl' \| 'full' | 'lg' | Maximum width |
| children | ReactNode | - | Container content |

**Examples:**

```jsx
<Container maxWidth="md">
  <h1>Welcome</h1>
  <p>Content is centered and responsive</p>
</Container>
```

---

### Grid

A flexible grid layout system.

**Import:**

```javascript
import { Grid } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| columns | number \| object | 12 | Number of columns |
| gap | number \| string | '1rem' | Gap between items |
| children | ReactNode | - | Grid items |

**Examples:**

```jsx
// Basic grid
<Grid columns={3} gap="1rem">
  <Card>Item 1</Card>
  <Card>Item 2</Card>
  <Card>Item 3</Card>
</Grid>

// Responsive columns
<Grid
  columns={{
    xs: 1,
    sm: 2,
    md: 3,
    lg: 4
  }}
>
  <Card>Responsive Item 1</Card>
  <Card>Responsive Item 2</Card>
  <Card>Responsive Item 3</Card>
  <Card>Responsive Item 4</Card>
</Grid>
```

---

### Stack

A component for stacking elements with consistent spacing.

**Import:**

```javascript
import { Stack } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| direction | 'row' \| 'column' | 'column' | Stack direction |
| spacing | number \| string | '1rem' | Space between items |
| align | 'start' \| 'center' \| 'end' \| 'stretch' | 'stretch' | Alignment |
| justify | 'start' \| 'center' \| 'end' \| 'between' | 'start' | Justification |

**Examples:**

```jsx
// Vertical stack
<Stack spacing="1rem">
  <Button>Button 1</Button>
  <Button>Button 2</Button>
  <Button>Button 3</Button>
</Stack>

// Horizontal stack
<Stack direction="row" spacing="0.5rem" justify="center">
  <Button>Cancel</Button>
  <Button variant="primary">Submit</Button>
</Stack>
```

---

## Data Display Components

### Table

A data table component with sorting and pagination.

**Import:**

```javascript
import { Table } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| data | array | - | Table data |
| columns | array | - | Column definitions |
| sortable | boolean | false | Enable sorting |
| pagination | boolean | false | Enable pagination |
| pageSize | number | 10 | Items per page |
| onRowClick | function | - | Row click handler |

**Examples:**

```jsx
const columns = [
  { key: 'id', label: 'ID', sortable: true },
  { key: 'name', label: 'Name', sortable: true },
  { key: 'email', label: 'Email' },
  {
    key: 'actions',
    label: 'Actions',
    render: (row) => (
      <Button size="sm" onClick={() => handleEdit(row)}>
        Edit
      </Button>
    )
  }
];

const data = [
  { id: 1, name: 'John Doe', email: 'john@example.com' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
];

<Table
  data={data}
  columns={columns}
  sortable
  pagination
  pageSize={10}
  onRowClick={(row) => console.log('Clicked:', row)}
/>
```

---

### List

A flexible list component for displaying items.

**Import:**

```javascript
import { List } from '@alantra/components';
```

**Examples:**

```jsx
<List>
  <List.Item>Item 1</List.Item>
  <List.Item>Item 2</List.Item>
  <List.Item>Item 3</List.Item>
</List>

// With custom rendering
<List
  data={users}
  renderItem={(user) => (
    <List.Item key={user.id}>
      <div>
        <strong>{user.name}</strong>
        <p>{user.email}</p>
      </div>
    </List.Item>
  )}
/>
```

---

### Avatar

A component for displaying user avatars.

**Import:**

```javascript
import { Avatar } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| src | string | - | Image URL |
| alt | string | - | Alt text |
| size | 'sm' \| 'md' \| 'lg' \| 'xl' | 'md' | Avatar size |
| name | string | - | Name for initials fallback |

**Examples:**

```jsx
// With image
<Avatar src="/path/to/image.jpg" alt="John Doe" />

// With initials fallback
<Avatar name="John Doe" />

// Different sizes
<Avatar src="/image.jpg" size="sm" />
<Avatar src="/image.jpg" size="md" />
<Avatar src="/image.jpg" size="lg" />
<Avatar src="/image.jpg" size="xl" />
```

---

### Badge

A small component for labels and counts.

**Import:**

```javascript
import { Badge } from '@alantra/components';
```

**Examples:**

```jsx
<Badge>New</Badge>
<Badge variant="success">Active</Badge>
<Badge variant="warning">Pending</Badge>
<Badge variant="danger">Error</Badge>

// With count
<Button>
  Messages
  <Badge>5</Badge>
</Button>
```

---

## Feedback Components

### Alert

A component for displaying important messages.

**Import:**

```javascript
import { Alert } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| variant | 'info' \| 'success' \| 'warning' \| 'error' | 'info' | Alert type |
| title | string | - | Alert title |
| onClose | function | - | Close handler |
| children | ReactNode | - | Alert content |

**Examples:**

```jsx
<Alert variant="info" title="Information">
  This is an informational message.
</Alert>

<Alert variant="success" title="Success!" onClose={() => setShow(false)}>
  Your changes have been saved successfully.
</Alert>

<Alert variant="warning" title="Warning">
  Please review your input before proceeding.
</Alert>

<Alert variant="error" title="Error">
  An error occurred while processing your request.
</Alert>
```

---

### Modal

A modal dialog component.

**Import:**

```javascript
import { Modal } from '@alantra/components';
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| open | boolean | false | Whether modal is open |
| onClose | function | - | Close handler |
| title | string | - | Modal title |
| size | 'sm' \| 'md' \| 'lg' \| 'xl' | 'md' | Modal size |
| children | ReactNode | - | Modal content |

**Examples:**

```jsx
function Example() {
  const [open, setOpen] = useState(false);
  
  return (
    <>
      <Button onClick={() => setOpen(true)}>Open Modal</Button>
      
      <Modal
        open={open}
        onClose={() => setOpen(false)}
        title="Confirm Action"
      >
        <p>Are you sure you want to proceed?</p>
        <Stack direction="row" spacing="0.5rem" justify="end">
          <Button variant="ghost" onClick={() => setOpen(false)}>
            Cancel
          </Button>
          <Button variant="primary" onClick={handleConfirm}>
            Confirm
          </Button>
        </Stack>
      </Modal>
    </>
  );
}
```

---

### Toast

A notification component for temporary messages.

**Import:**

```javascript
import { toast, ToastContainer } from '@alantra/components';
```

**Usage:**

```jsx
// Add ToastContainer to your app root
function App() {
  return (
    <>
      <YourApp />
      <ToastContainer />
    </>
  );
}

// Show toasts anywhere in your app
toast.success('Operation successful!');
toast.error('An error occurred');
toast.warning('Please check your input');
toast.info('New message received');

// With options
toast.success('Saved!', {
  duration: 3000,
  position: 'top-right'
});
```

---

### Spinner

A loading spinner component.

**Import:**

```javascript
import { Spinner } from '@alantra/components';
```

**Examples:**

```jsx
// Basic spinner
<Spinner />

// Different sizes
<Spinner size="sm" />
<Spinner size="md" />
<Spinner size="lg" />

// With text
<div>
  <Spinner />
  <p>Loading...</p>
</div>
```

---

## Navigation Components

### Navbar

A navigation bar component.

**Import:**

```javascript
import { Navbar } from '@alantra/components';
```

**Examples:**

```jsx
<Navbar>
  <Navbar.Brand>
    <Logo />
    My App
  </Navbar.Brand>
  <Navbar.Nav>
    <Navbar.Link href="/">Home</Navbar.Link>
    <Navbar.Link href="/about">About</Navbar.Link>
    <Navbar.Link href="/contact">Contact</Navbar.Link>
  </Navbar.Nav>
  <Navbar.Actions>
    <Button variant="outline">Login</Button>
  </Navbar.Actions>
</Navbar>
```

---

### Tabs

A tabbed interface component.

**Import:**

```javascript
import { Tabs } from '@alantra/components';
```

**Examples:**

```jsx
<Tabs defaultValue="tab1">
  <Tabs.List>
    <Tabs.Tab value="tab1">Overview</Tabs.Tab>
    <Tabs.Tab value="tab2">Settings</Tabs.Tab>
    <Tabs.Tab value="tab3">Help</Tabs.Tab>
  </Tabs.List>
  
  <Tabs.Panel value="tab1">
    <h3>Overview Content</h3>
    <p>Content for the overview tab</p>
  </Tabs.Panel>
  
  <Tabs.Panel value="tab2">
    <h3>Settings Content</h3>
    <p>Content for the settings tab</p>
  </Tabs.Panel>
  
  <Tabs.Panel value="tab3">
    <h3>Help Content</h3>
    <p>Content for the help tab</p>
  </Tabs.Panel>
</Tabs>
```

---

### Breadcrumb

A breadcrumb navigation component.

**Import:**

```javascript
import { Breadcrumb } from '@alantra/components';
```

**Examples:**

```jsx
<Breadcrumb>
  <Breadcrumb.Item href="/">Home</Breadcrumb.Item>
  <Breadcrumb.Item href="/products">Products</Breadcrumb.Item>
  <Breadcrumb.Item active>Product Details</Breadcrumb.Item>
</Breadcrumb>
```

---

## Component Props Reference

### Common Props

Most components support these common props:

| Prop | Type | Description |
|------|------|-------------|
| className | string | Custom CSS class |
| style | object | Inline styles |
| id | string | Element ID |
| testId | string | Test ID for testing |

### Styling Props

Components support utility props for quick styling:

```jsx
<Box
  padding="1rem"
  margin="2rem"
  backgroundColor="primary"
  borderRadius="md"
>
  Content
</Box>
```

---

## Theming

All components can be themed using the ThemeProvider:

```jsx
import { ThemeProvider } from '@alantra/components';

const theme = {
  colors: {
    primary: '#007bff',
    secondary: '#6c757d',
    success: '#28a745',
    danger: '#dc3545',
    warning: '#ffc107',
    info: '#17a2b8'
  },
  fonts: {
    body: 'system-ui, sans-serif',
    heading: 'Georgia, serif'
  },
  spacing: {
    sm: '0.5rem',
    md: '1rem',
    lg: '2rem'
  }
};

function App() {
  return (
    <ThemeProvider theme={theme}>
      <YourApp />
    </ThemeProvider>
  );
}
```

---

## Accessibility

All components are built with accessibility in mind:

- ✅ Keyboard navigation support
- ✅ ARIA attributes
- ✅ Screen reader compatibility
- ✅ Focus management
- ✅ Color contrast compliance

---

## Best Practices

### 1. Use Semantic Components

```jsx
// ✅ Good
<Button onClick={handleClick}>Submit</Button>

// ❌ Bad
<div onClick={handleClick}>Submit</div>
```

### 2. Provide Accessible Labels

```jsx
// ✅ Good
<Input label="Email" type="email" />

// ❌ Bad
<Input placeholder="Email" /> // No label
```

### 3. Handle Loading States

```jsx
// ✅ Good
<Button loading={isLoading}>
  {isLoading ? 'Saving...' : 'Save'}
</Button>
```

### 4. Implement Error Handling

```jsx
// ✅ Good
<Input
  value={email}
  error={errors.email}
  onChange={handleChange}
/>
```

---

## Examples

For complete examples, see:

- [Form Examples](./examples/forms.md)
- [Layout Examples](./examples/layouts.md)
- [Data Display Examples](./examples/data-display.md)

---

**Last Updated:** November 28, 2025
