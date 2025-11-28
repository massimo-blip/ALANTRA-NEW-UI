# Contributing Guide

Thank you for your interest in contributing to ALANTRA-NEW-UI! This guide will help you get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)
- [Community](#community)

---

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. Please be respectful and professional in all interactions.

### Expected Behavior

- **Be respectful** - Value each other's ideas, styles, and viewpoints
- **Be collaborative** - Work together to find the best solutions
- **Be patient** - Everyone has different levels of experience
- **Be constructive** - Provide helpful feedback and suggestions

### Unacceptable Behavior

- Harassment or discrimination of any kind
- Trolling, insulting comments, or personal attacks
- Publishing others' private information
- Any conduct that could reasonably be considered inappropriate

---

## Getting Started

### Prerequisites

Before you begin, ensure you have installed:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Git**

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:

```bash
git clone https://github.com/YOUR-USERNAME/ALANTRA-NEW-UI.git
cd ALANTRA-NEW-UI
```

3. Add the upstream repository:

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/ALANTRA-NEW-UI.git
```

### Install Dependencies

```bash
npm install
# or
yarn install
```

### Run the Development Server

```bash
npm run dev
# or
yarn dev
```

The application should now be running at `http://localhost:3000`.

---

## Development Workflow

### 1. Create a Branch

Create a new branch for your work:

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

**Branch naming conventions:**

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Adding or updating tests
- `chore/` - Maintenance tasks

### 2. Make Your Changes

- Write clean, maintainable code
- Follow the coding standards (see below)
- Add tests for new features
- Update documentation as needed

### 3. Test Your Changes

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run linter
npm run lint

# Run type checker
npm run type-check
```

### 4. Commit Your Changes

Follow our [commit guidelines](#commit-guidelines) when making commits:

```bash
git add .
git commit -m "feat: add new button component"
```

### 5. Keep Your Branch Updated

Regularly sync your branch with the upstream main branch:

```bash
git fetch upstream
git rebase upstream/main
```

### 6. Push Your Changes

```bash
git push origin feature/your-feature-name
```

### 7. Create a Pull Request

Go to GitHub and create a pull request from your branch to the main repository.

---

## Coding Standards

### TypeScript

We use TypeScript for type safety. Follow these guidelines:

#### Type Definitions

```typescript
// ✅ Good - Explicit types
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

function getUser(id: string): Promise<User> {
  return fetchUser(id);
}

// ❌ Bad - Using 'any'
function getUser(id: any): any {
  return fetchUser(id);
}
```

#### Interfaces vs Types

```typescript
// ✅ Use interfaces for object shapes
interface ButtonProps {
  variant: 'primary' | 'secondary';
  size: 'sm' | 'md' | 'lg';
  onClick: () => void;
}

// ✅ Use types for unions, intersections, and primitives
type Status = 'pending' | 'success' | 'error';
type ID = string | number;
```

### React Components

#### Functional Components

```typescript
// ✅ Good - Typed props with interface
interface ButtonProps {
  variant?: 'primary' | 'secondary';
  children: React.ReactNode;
  onClick?: () => void;
}

export function Button({ variant = 'primary', children, onClick }: ButtonProps) {
  return (
    <button className={`btn-${variant}`} onClick={onClick}>
      {children}
    </button>
  );
}

// ❌ Bad - Untyped props
export function Button(props) {
  return <button>{props.children}</button>;
}
```

#### Hooks Usage

```typescript
// ✅ Good - Proper hook usage
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchUser(userId)
      .then(setUser)
      .finally(() => setLoading(false));
  }, [userId]);
  
  if (loading) return <Spinner />;
  if (!user) return <div>User not found</div>;
  
  return <div>{user.name}</div>;
}
```

### File Organization

```typescript
// ✅ Good - Organized imports
// 1. External dependencies
import React, { useState, useEffect } from 'react';
import { useQuery } from '@tanstack/react-query';

// 2. Internal dependencies
import { Button } from '@/components';
import { useAuth } from '@/hooks';

// 3. Types
import type { User } from '@/types';

// 4. Styles
import styles from './Component.module.css';

// Component code here
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `Button`, `UserProfile` |
| Functions | camelCase | `fetchUser`, `formatDate` |
| Hooks | camelCase (use prefix) | `useAuth`, `useFetch` |
| Constants | UPPER_SNAKE_CASE | `API_URL`, `MAX_RETRIES` |
| Types/Interfaces | PascalCase | `User`, `ApiResponse` |
| Files | Match export | `Button.tsx`, `useAuth.ts` |

### Code Formatting

We use **Prettier** for code formatting. Run before committing:

```bash
npm run format
```

### Linting

We use **ESLint** for code quality. Fix linting issues:

```bash
npm run lint:fix
```

---

## Commit Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, missing semicolons, etc.)
- **refactor**: Code refactoring
- **perf**: Performance improvements
- **test**: Adding or updating tests
- **chore**: Maintenance tasks
- **ci**: CI/CD changes

### Examples

```bash
# Feature
feat(auth): add password reset functionality

# Bug fix
fix(button): resolve click event propagation issue

# Documentation
docs(api): update authentication examples

# Refactoring
refactor(hooks): simplify useFetch implementation

# Breaking change
feat(api): change authentication flow

BREAKING CHANGE: Authentication now requires OAuth 2.0
```

### Commit Message Rules

1. Use the imperative mood ("add" not "added")
2. Don't capitalize the first letter
3. No period at the end
4. Keep the subject line under 50 characters
5. Separate subject from body with a blank line
6. Wrap body at 72 characters
7. Explain what and why, not how

---

## Pull Request Process

### Before Creating a PR

1. ✅ Ensure all tests pass
2. ✅ Update documentation
3. ✅ Add tests for new features
4. ✅ Follow coding standards
5. ✅ Rebase on latest main branch
6. ✅ Ensure no merge conflicts

### PR Title

Follow the same format as commit messages:

```
feat(component): add new button variant
fix(auth): resolve token refresh issue
```

### PR Description Template

```markdown
## Description
Brief description of the changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing
Describe the tests you ran and how to reproduce them.

## Screenshots (if applicable)
Add screenshots to demonstrate visual changes.

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
- [ ] New and existing unit tests pass locally
```

### Review Process

1. **Automated Checks** - CI/CD pipeline runs tests and linters
2. **Code Review** - At least one maintainer reviews your code
3. **Feedback** - Address any requested changes
4. **Approval** - Once approved, your PR will be merged

### Review Guidelines

When reviewing PRs:

- **Be constructive** - Provide helpful suggestions
- **Be specific** - Point to exact lines or files
- **Be timely** - Try to review within 2-3 business days
- **Be thorough** - Check code quality, tests, and documentation

---

## Testing Guidelines

### Unit Tests

Test individual components and functions:

```typescript
// Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders with children', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('applies correct variant class', () => {
    render(<Button variant="primary">Click me</Button>);
    expect(screen.getByText('Click me')).toHaveClass('btn-primary');
  });
});
```

### Integration Tests

Test component interactions:

```typescript
// LoginForm.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from './LoginForm';

describe('LoginForm', () => {
  it('submits form with valid credentials', async () => {
    const user = userEvent.setup();
    const handleSubmit = vi.fn();
    
    render(<LoginForm onSubmit={handleSubmit} />);
    
    await user.type(screen.getByLabelText('Email'), 'test@example.com');
    await user.type(screen.getByLabelText('Password'), 'password123');
    await user.click(screen.getByText('Login'));
    
    await waitFor(() => {
      expect(handleSubmit).toHaveBeenCalledWith({
        email: 'test@example.com',
        password: 'password123'
      });
    });
  });
});
```

### E2E Tests

Test complete user flows:

```typescript
// auth.spec.ts
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) => {
  await page.goto('/login');
  
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('text=Welcome')).toBeVisible();
});
```

### Test Coverage

Aim for:

- **80%+** overall coverage
- **100%** for critical paths
- **100%** for utility functions

Check coverage:

```bash
npm run test:coverage
```

---

## Documentation

### Code Comments

```typescript
// ✅ Good - Explain why, not what
// Debounce search to avoid excessive API calls
const debouncedSearch = debounce(handleSearch, 300);

// ❌ Bad - Stating the obvious
// Set the user variable to the user object
const user = getUser();
```

### JSDoc Comments

```typescript
/**
 * Fetches user data from the API
 * @param userId - The unique identifier for the user
 * @returns Promise resolving to the user object
 * @throws {NetworkError} If the request fails
 * @example
 * const user = await fetchUser('123');
 * console.log(user.name);
 */
async function fetchUser(userId: string): Promise<User> {
  // Implementation
}
```

### README Updates

When adding new features, update relevant documentation:

- Main README.md
- Component documentation
- API documentation
- Examples

---

## Community

### Getting Help

- **Documentation** - Check the docs first
- **GitHub Issues** - Search existing issues
- **Discussions** - Join GitHub Discussions
- **Discord** - Join our Discord server (if available)

### Reporting Bugs

Use the bug report template when creating an issue:

```markdown
**Describe the bug**
A clear description of the bug.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
Add screenshots if applicable.

**Environment**
- OS: [e.g. macOS, Windows]
- Browser: [e.g. Chrome, Firefox]
- Version: [e.g. 1.0.0]
```

### Feature Requests

Use the feature request template:

```markdown
**Feature Description**
Describe the feature you'd like to see.

**Use Case**
Explain why this feature would be useful.

**Proposed Solution**
Describe how you think this should work.

**Alternatives**
Any alternative solutions you've considered.
```

---

## Recognition

Contributors will be recognized in:

- `CONTRIBUTORS.md` file
- Release notes
- Project website (if applicable)

---

## Questions?

If you have questions about contributing, feel free to:

- Open a GitHub Discussion
- Contact the maintainers
- Join our community channels

Thank you for contributing to ALANTRA-NEW-UI! 🎉

---

**Last Updated:** November 28, 2025
