# Layout Examples

Comprehensive examples for building layouts with ALANTRA-NEW-UI.

## Table of Contents

- [Basic Layouts](#basic-layouts)
- [Dashboard Layouts](#dashboard-layouts)
- [App Shell](#app-shell)
- [Responsive Layouts](#responsive-layouts)
- [Grid Layouts](#grid-layouts)
- [Sidebar Layouts](#sidebar-layouts)

---

## Basic Layouts

### Centered Container

```jsx
import { Container } from '@alantra/ui';

function CenteredLayout({ children }) {
  return (
    <Container maxWidth="md" style={{ padding: '2rem 0' }}>
      {children}
    </Container>
  );
}

// Usage
<CenteredLayout>
  <h1>Welcome</h1>
  <p>Content is centered and has max width</p>
</CenteredLayout>
```

### Full Width with Padding

```jsx
import { Container } from '@alantra/ui';

function FullWidthLayout({ children }) {
  return (
    <Container maxWidth="full" style={{ padding: '0 2rem' }}>
      {children}
    </Container>
  );
}
```

### Stack Layout

```jsx
import { Stack, Card, Button } from '@alantra/ui';

function VerticalLayout() {
  return (
    <Stack spacing="1rem">
      <Card>
        <h2>Section 1</h2>
        <p>Content for section 1</p>
      </Card>
      
      <Card>
        <h2>Section 2</h2>
        <p>Content for section 2</p>
      </Card>
      
      <Stack direction="row" justify="end" spacing="0.5rem">
        <Button variant="ghost">Cancel</Button>
        <Button variant="primary">Save</Button>
      </Stack>
    </Stack>
  );
}
```

---

## Dashboard Layouts

### Basic Dashboard

```jsx
import { Container, Grid, Card, Stack } from '@alantra/ui';

function Dashboard() {
  return (
    <Container maxWidth="xl">
      <Stack spacing="2rem">
        <h1>Dashboard</h1>
        
        {/* Stats Grid */}
        <Grid columns={4} gap="1rem">
          <Card>
            <h3>Total Users</h3>
            <p style={{ fontSize: '2rem', fontWeight: 'bold' }}>1,234</p>
            <span style={{ color: 'green' }}>+12% from last month</span>
          </Card>
          
          <Card>
            <h3>Revenue</h3>
            <p style={{ fontSize: '2rem', fontWeight: 'bold' }}>$45,678</p>
            <span style={{ color: 'green' }}>+8% from last month</span>
          </Card>
          
          <Card>
            <h3>Orders</h3>
            <p style={{ fontSize: '2rem', fontWeight: 'bold' }}>567</p>
            <span style={{ color: 'red' }}>-3% from last month</span>
          </Card>
          
          <Card>
            <h3>Conversion</h3>
            <p style={{ fontSize: '2rem', fontWeight: 'bold' }}>3.2%</p>
            <span style={{ color: 'green' }}>+0.5% from last month</span>
          </Card>
        </Grid>
        
        {/* Charts Grid */}
        <Grid columns={2} gap="1rem">
          <Card>
            <h3>Sales Overview</h3>
            {/* Chart component */}
          </Card>
          
          <Card>
            <h3>Traffic Sources</h3>
            {/* Chart component */}
          </Card>
        </Grid>
        
        {/* Recent Activity */}
        <Card>
          <h3>Recent Activity</h3>
          {/* Activity list */}
        </Card>
      </Stack>
    </Container>
  );
}
```

### Dashboard with Sidebar

```jsx
import { useState } from 'react';
import { Stack } from '@alantra/ui';

function DashboardWithSidebar() {
  const [sidebarOpen, setSidebarOpen] = useState(true);

  return (
    <div style={{ display: 'flex', minHeight: '100vh' }}>
      {/* Sidebar */}
      <aside
        style={{
          width: sidebarOpen ? '250px' : '60px',
          backgroundColor: '#f8f9fa',
          borderRight: '1px solid #dee2e6',
          transition: 'width 0.3s'
        }}
      >
        <Sidebar collapsed={!sidebarOpen} />
      </aside>

      {/* Main Content */}
      <main style={{ flex: 1, padding: '2rem' }}>
        <button onClick={() => setSidebarOpen(!sidebarOpen)}>
          Toggle Sidebar
        </button>
        <DashboardContent />
      </main>
    </div>
  );
}

function Sidebar({ collapsed }) {
  const menuItems = [
    { icon: '📊', label: 'Dashboard', path: '/dashboard' },
    { icon: '👥', label: 'Users', path: '/users' },
    { icon: '📦', label: 'Products', path: '/products' },
    { icon: '📈', label: 'Analytics', path: '/analytics' },
    { icon: '⚙️', label: 'Settings', path: '/settings' }
  ];

  return (
    <Stack spacing="0">
      {menuItems.map(item => (
        <a
          key={item.path}
          href={item.path}
          style={{
            display: 'flex',
            alignItems: 'center',
            gap: '1rem',
            padding: '1rem',
            textDecoration: 'none',
            color: 'inherit'
          }}
        >
          <span>{item.icon}</span>
          {!collapsed && <span>{item.label}</span>}
        </a>
      ))}
    </Stack>
  );
}
```

---

## App Shell

### Complete App Layout

```jsx
import { Navbar, Container, Stack } from '@alantra/ui';
import { useAuth } from '@alantra/hooks';

function AppShell({ children }) {
  const { user, logout } = useAuth();

  return (
    <div style={{ minHeight: '100vh', display: 'flex', flexDirection: 'column' }}>
      {/* Header */}
      <Navbar>
        <Navbar.Brand>
          <img src="/logo.png" alt="Logo" style={{ height: '32px' }} />
          My App
        </Navbar.Brand>
        
        <Navbar.Nav>
          <Navbar.Link href="/">Home</Navbar.Link>
          <Navbar.Link href="/products">Products</Navbar.Link>
          <Navbar.Link href="/about">About</Navbar.Link>
          <Navbar.Link href="/contact">Contact</Navbar.Link>
        </Navbar.Nav>
        
        <Navbar.Actions>
          {user ? (
            <>
              <span>Welcome, {user.name}</span>
              <Button variant="outline" onClick={logout}>
                Logout
              </Button>
            </>
          ) : (
            <Button href="/login">Login</Button>
          )}
        </Navbar.Actions>
      </Navbar>

      {/* Main Content */}
      <main style={{ flex: 1, padding: '2rem 0' }}>
        {children}
      </main>

      {/* Footer */}
      <footer style={{
        backgroundColor: '#f8f9fa',
        borderTop: '1px solid #dee2e6',
        padding: '2rem 0'
      }}>
        <Container maxWidth="lg">
          <Grid columns={3} gap="2rem">
            <div>
              <h4>About</h4>
              <p>Brief description of your company</p>
            </div>
            
            <div>
              <h4>Links</h4>
              <Stack spacing="0.5rem">
                <a href="/terms">Terms of Service</a>
                <a href="/privacy">Privacy Policy</a>
                <a href="/support">Support</a>
              </Stack>
            </div>
            
            <div>
              <h4>Contact</h4>
              <p>Email: contact@example.com</p>
              <p>Phone: (555) 123-4567</p>
            </div>
          </Grid>
          
          <div style={{ textAlign: 'center', marginTop: '2rem', paddingTop: '2rem', borderTop: '1px solid #dee2e6' }}>
            <p>© 2025 My App. All rights reserved.</p>
          </div>
        </Container>
      </footer>
    </div>
  );
}
```

---

## Responsive Layouts

### Responsive Grid

```jsx
import { Grid, Card } from '@alantra/ui';

function ResponsiveGrid() {
  const items = Array.from({ length: 12 }, (_, i) => ({
    id: i + 1,
    title: `Item ${i + 1}`,
    description: 'Description for this item'
  }));

  return (
    <Grid
      columns={{
        xs: 1,    // 1 column on mobile
        sm: 2,    // 2 columns on small tablets
        md: 3,    // 3 columns on tablets
        lg: 4     // 4 columns on desktop
      }}
      gap="1rem"
    >
      {items.map(item => (
        <Card key={item.id}>
          <h3>{item.title}</h3>
          <p>{item.description}</p>
        </Card>
      ))}
    </Grid>
  );
}
```

### Responsive Stack

```jsx
import { Stack, Button } from '@alantra/ui';
import { useMediaQuery } from '@alantra/hooks';

function ResponsiveStack() {
  const isMobile = useMediaQuery('(max-width: 768px)');

  return (
    <Stack
      direction={isMobile ? 'column' : 'row'}
      spacing="1rem"
      align={isMobile ? 'stretch' : 'center'}
    >
      <Button fullWidth={isMobile}>Action 1</Button>
      <Button fullWidth={isMobile}>Action 2</Button>
      <Button fullWidth={isMobile}>Action 3</Button>
    </Stack>
  );
}
```

### Mobile-First Layout

```jsx
import { useState } from 'react';
import { Button, Stack } from '@alantra/ui';
import { useMediaQuery } from '@alantra/hooks';

function MobileFirstLayout() {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const isMobile = useMediaQuery('(max-width: 768px)');

  return (
    <div>
      {/* Mobile Header */}
      {isMobile && (
        <header style={{
          display: 'flex',
          justifyContent: 'space-between',
          padding: '1rem',
          borderBottom: '1px solid #ddd'
        }}>
          <h1>App</h1>
          <Button
            variant="ghost"
            onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
          >
            ☰
          </Button>
        </header>
      )}

      {/* Navigation */}
      {(isMobile ? mobileMenuOpen : true) && (
        <nav style={{
          padding: '1rem',
          backgroundColor: isMobile ? '#f8f9fa' : 'transparent'
        }}>
          <Stack spacing="0.5rem">
            <a href="/">Home</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
          </Stack>
        </nav>
      )}

      {/* Content */}
      <main style={{ padding: '1rem' }}>
        <h2>Content</h2>
        <p>Your page content here</p>
      </main>
    </div>
  );
}
```

---

## Grid Layouts

### Masonry Layout

```jsx
import { useRef, useEffect, useState } from 'react';
import { Card } from '@alantra/ui';

function MasonryLayout({ items }) {
  const [columns, setColumns] = useState(3);
  const containerRef = useRef(null);

  useEffect(() => {
    const handleResize = () => {
      const width = containerRef.current?.offsetWidth || 0;
      if (width < 600) setColumns(1);
      else if (width < 900) setColumns(2);
      else setColumns(3);
    };

    handleResize();
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  // Distribute items into columns
  const columnArrays = Array.from({ length: columns }, () => []);
  items.forEach((item, i) => {
    columnArrays[i % columns].push(item);
  });

  return (
    <div
      ref={containerRef}
      style={{
        display: 'grid',
        gridTemplateColumns: `repeat(${columns}, 1fr)`,
        gap: '1rem'
      }}
    >
      {columnArrays.map((column, colIndex) => (
        <div key={colIndex} style={{ display: 'flex', flexDirection: 'column', gap: '1rem' }}>
          {column.map(item => (
            <Card key={item.id}>
              <img src={item.image} alt={item.title} style={{ width: '100%' }} />
              <h3>{item.title}</h3>
              <p>{item.description}</p>
            </Card>
          ))}
        </div>
      ))}
    </div>
  );
}
```

### Holy Grail Layout

```jsx
function HolyGrailLayout() {
  return (
    <div style={{
      display: 'grid',
      gridTemplateRows: 'auto 1fr auto',
      gridTemplateColumns: '200px 1fr 200px',
      gridTemplateAreas: `
        "header header header"
        "sidebar main aside"
        "footer footer footer"
      `,
      minHeight: '100vh',
      gap: '1rem'
    }}>
      {/* Header */}
      <header style={{
        gridArea: 'header',
        backgroundColor: '#f8f9fa',
        padding: '1rem'
      }}>
        <h1>Header</h1>
      </header>

      {/* Left Sidebar */}
      <aside style={{
        gridArea: 'sidebar',
        backgroundColor: '#f8f9fa',
        padding: '1rem'
      }}>
        <h3>Sidebar</h3>
        <nav>Navigation links...</nav>
      </aside>

      {/* Main Content */}
      <main style={{
        gridArea: 'main',
        padding: '1rem'
      }}>
        <h2>Main Content</h2>
        <p>Your main content goes here</p>
      </main>

      {/* Right Sidebar */}
      <aside style={{
        gridArea: 'aside',
        backgroundColor: '#f8f9fa',
        padding: '1rem'
      }}>
        <h3>Aside</h3>
        <p>Additional content</p>
      </aside>

      {/* Footer */}
      <footer style={{
        gridArea: 'footer',
        backgroundColor: '#f8f9fa',
        padding: '1rem',
        textAlign: 'center'
      }}>
        <p>© 2025 My App</p>
      </footer>
    </div>
  );
}
```

---

## Sidebar Layouts

### Collapsible Sidebar

```jsx
import { useState } from 'react';
import { Button, Stack } from '@alantra/ui';

function CollapsibleSidebarLayout() {
  const [collapsed, setCollapsed] = useState(false);

  return (
    <div style={{ display: 'flex', minHeight: '100vh' }}>
      <aside style={{
        width: collapsed ? '60px' : '250px',
        backgroundColor: '#2c3e50',
        color: 'white',
        transition: 'width 0.3s',
        overflow: 'hidden'
      }}>
        <div style={{ padding: '1rem' }}>
          <Button
            variant="ghost"
            onClick={() => setCollapsed(!collapsed)}
            style={{ color: 'white' }}
          >
            {collapsed ? '→' : '←'}
          </Button>
        </div>

        <Stack spacing="0">
          <SidebarItem
            icon="📊"
            label="Dashboard"
            collapsed={collapsed}
          />
          <SidebarItem
            icon="👥"
            label="Users"
            collapsed={collapsed}
          />
          <SidebarItem
            icon="📦"
            label="Products"
            collapsed={collapsed}
          />
        </Stack>
      </aside>

      <main style={{ flex: 1, padding: '2rem' }}>
        <h1>Main Content</h1>
        <p>Content goes here</p>
      </main>
    </div>
  );
}

function SidebarItem({ icon, label, collapsed }) {
  return (
    <a
      href="#"
      style={{
        display: 'flex',
        alignItems: 'center',
        gap: '1rem',
        padding: '1rem',
        color: 'white',
        textDecoration: 'none',
        whiteSpace: 'nowrap'
      }}
    >
      <span style={{ fontSize: '1.5rem' }}>{icon}</span>
      {!collapsed && <span>{label}</span>}
    </a>
  );
}
```

### Overlay Sidebar (Mobile)

```jsx
import { useState } from 'react';
import { Button } from '@alantra/ui';

function OverlaySidebarLayout() {
  const [sidebarOpen, setSidebarOpen] = useState(false);

  return (
    <div>
      {/* Header */}
      <header style={{
        display: 'flex',
        justifyContent: 'space-between',
        padding: '1rem',
        backgroundColor: '#f8f9fa',
        borderBottom: '1px solid #dee2e6'
      }}>
        <Button
          variant="ghost"
          onClick={() => setSidebarOpen(true)}
        >
          ☰ Menu
        </Button>
        <h1>App Title</h1>
        <div style={{ width: '60px' }} /> {/* Spacer */}
      </header>

      {/* Sidebar Overlay */}
      {sidebarOpen && (
        <>
          {/* Backdrop */}
          <div
            onClick={() => setSidebarOpen(false)}
            style={{
              position: 'fixed',
              top: 0,
              left: 0,
              right: 0,
              bottom: 0,
              backgroundColor: 'rgba(0, 0, 0, 0.5)',
              zIndex: 999
            }}
          />

          {/* Sidebar */}
          <aside style={{
            position: 'fixed',
            top: 0,
            left: 0,
            bottom: 0,
            width: '250px',
            backgroundColor: 'white',
            boxShadow: '2px 0 8px rgba(0, 0, 0, 0.1)',
            zIndex: 1000,
            padding: '1rem'
          }}>
            <Button
              variant="ghost"
              onClick={() => setSidebarOpen(false)}
            >
              ← Close
            </Button>

            <nav style={{ marginTop: '2rem' }}>
              <Stack spacing="0.5rem">
                <a href="/">Home</a>
                <a href="/about">About</a>
                <a href="/contact">Contact</a>
              </Stack>
            </nav>
          </aside>
        </>
      )}

      {/* Main Content */}
      <main style={{ padding: '2rem' }}>
        <h2>Content</h2>
        <p>Your content here</p>
      </main>
    </div>
  );
}
```

---

**Last Updated:** November 28, 2025
