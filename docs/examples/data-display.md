# Data Display Examples

Comprehensive examples for displaying data with ALANTRA-NEW-UI.

## Table of Contents

- [Tables](#tables)
- [Lists](#lists)
- [Cards](#cards)
- [Data Visualization](#data-visualization)
- [Infinite Scroll](#infinite-scroll)
- [Search and Filter](#search-and-filter)

---

## Tables

### Basic Table

```jsx
import { Table } from '@alantra/ui';

function BasicTable() {
  const columns = [
    { key: 'id', label: 'ID' },
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' },
    { key: 'role', label: 'Role' }
  ];

  const data = [
    { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'User' },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com', role: 'User' }
  ];

  return <Table columns={columns} data={data} />;
}
```

### Sortable Table

```jsx
import { useState } from 'react';
import { Table, Button } from '@alantra/ui';

function SortableTable() {
  const [data, setData] = useState([
    { id: 1, name: 'John', age: 30, salary: 50000 },
    { id: 2, name: 'Jane', age: 25, salary: 60000 },
    { id: 3, name: 'Bob', age: 35, salary: 55000 }
  ]);
  const [sortConfig, setSortConfig] = useState({ key: null, direction: 'asc' });

  const handleSort = (key) => {
    let direction = 'asc';
    if (sortConfig.key === key && sortConfig.direction === 'asc') {
      direction = 'desc';
    }

    const sorted = [...data].sort((a, b) => {
      if (a[key] < b[key]) return direction === 'asc' ? -1 : 1;
      if (a[key] > b[key]) return direction === 'asc' ? 1 : -1;
      return 0;
    });

    setData(sorted);
    setSortConfig({ key, direction });
  };

  const columns = [
    { 
      key: 'name', 
      label: 'Name',
      sortable: true,
      onSort: () => handleSort('name')
    },
    { 
      key: 'age', 
      label: 'Age',
      sortable: true,
      onSort: () => handleSort('age')
    },
    { 
      key: 'salary', 
      label: 'Salary',
      sortable: true,
      onSort: () => handleSort('salary'),
      render: (row) => `$${row.salary.toLocaleString()}`
    }
  ];

  return <Table columns={columns} data={data} />;
}
```

### Table with Actions

```jsx
import { Table, Button, Stack } from '@alantra/ui';

function TableWithActions() {
  const handleEdit = (row) => {
    console.log('Edit:', row);
  };

  const handleDelete = (row) => {
    console.log('Delete:', row);
  };

  const columns = [
    { key: 'id', label: 'ID' },
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' },
    {
      key: 'actions',
      label: 'Actions',
      render: (row) => (
        <Stack direction="row" spacing="0.5rem">
          <Button size="sm" onClick={() => handleEdit(row)}>
            Edit
          </Button>
          <Button size="sm" variant="danger" onClick={() => handleDelete(row)}>
            Delete
          </Button>
        </Stack>
      )
    }
  ];

  const data = [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
  ];

  return <Table columns={columns} data={data} />;
}
```

### Paginated Table

```jsx
import { useState } from 'react';
import { Table, Button, Stack } from '@alantra/ui';

function PaginatedTable({ data }) {
  const [currentPage, setCurrentPage] = useState(1);
  const itemsPerPage = 10;

  const totalPages = Math.ceil(data.length / itemsPerPage);
  const startIndex = (currentPage - 1) * itemsPerPage;
  const endIndex = startIndex + itemsPerPage;
  const currentData = data.slice(startIndex, endIndex);

  const columns = [
    { key: 'id', label: 'ID' },
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' }
  ];

  return (
    <div>
      <Table columns={columns} data={currentData} />

      <Stack direction="row" justify="center" spacing="0.5rem" style={{ marginTop: '1rem' }}>
        <Button
          variant="outline"
          onClick={() => setCurrentPage(prev => Math.max(prev - 1, 1))}
          disabled={currentPage === 1}
        >
          Previous
        </Button>

        <span style={{ padding: '0.5rem 1rem' }}>
          Page {currentPage} of {totalPages}
        </span>

        <Button
          variant="outline"
          onClick={() => setCurrentPage(prev => Math.min(prev + 1, totalPages))}
          disabled={currentPage === totalPages}
        >
          Next
        </Button>
      </Stack>
    </div>
  );
}
```

---

## Lists

### Simple List

```jsx
import { List, Avatar } from '@alantra/ui';

function UserList({ users }) {
  return (
    <List>
      {users.map(user => (
        <List.Item key={user.id}>
          <Avatar src={user.avatar} name={user.name} size="sm" />
          <div style={{ marginLeft: '1rem' }}>
            <strong>{user.name}</strong>
            <p style={{ margin: 0, color: '#666' }}>{user.email}</p>
          </div>
        </List.Item>
      ))}
    </List>
  );
}
```

### Interactive List

```jsx
import { List, Badge, Button, Stack } from '@alantra/ui';

function NotificationList({ notifications }) {
  const handleMarkAsRead = (id) => {
    console.log('Mark as read:', id);
  };

  return (
    <List>
      {notifications.map(notification => (
        <List.Item
          key={notification.id}
          style={{
            backgroundColor: notification.read ? 'white' : '#f0f8ff',
            padding: '1rem',
            borderBottom: '1px solid #ddd'
          }}
        >
          <Stack direction="row" justify="between" align="center">
            <div>
              <Stack direction="row" spacing="0.5rem" align="center">
                <strong>{notification.title}</strong>
                {!notification.read && <Badge variant="primary">New</Badge>}
              </Stack>
              <p style={{ margin: '0.5rem 0 0 0', color: '#666' }}>
                {notification.message}
              </p>
              <small style={{ color: '#999' }}>{notification.timestamp}</small>
            </div>

            {!notification.read && (
              <Button
                size="sm"
                variant="ghost"
                onClick={() => handleMarkAsRead(notification.id)}
              >
                Mark as read
              </Button>
            )}
          </Stack>
        </List.Item>
      ))}
    </List>
  );
}
```

### Grouped List

```jsx
import { List } from '@alantra/ui';

function GroupedList({ items }) {
  const grouped = items.reduce((acc, item) => {
    const category = item.category;
    if (!acc[category]) acc[category] = [];
    acc[category].push(item);
    return acc;
  }, {});

  return (
    <div>
      {Object.entries(grouped).map(([category, items]) => (
        <div key={category} style={{ marginBottom: '2rem' }}>
          <h3>{category}</h3>
          <List>
            {items.map(item => (
              <List.Item key={item.id}>
                {item.name}
              </List.Item>
            ))}
          </List>
        </div>
      ))}
    </div>
  );
}
```

---

## Cards

### Product Card

```jsx
import { Card, Button, Badge, Stack } from '@alantra/ui';

function ProductCard({ product }) {
  return (
    <Card hoverable>
      <img
        src={product.image}
        alt={product.name}
        style={{ width: '100%', height: '200px', objectFit: 'cover' }}
      />
      
      <div style={{ padding: '1rem' }}>
        <Stack spacing="0.5rem">
          <Stack direction="row" justify="between" align="center">
            <h3 style={{ margin: 0 }}>{product.name}</h3>
            {product.featured && <Badge variant="success">Featured</Badge>}
          </Stack>

          <p style={{ color: '#666' }}>{product.description}</p>

          <Stack direction="row" justify="between" align="center">
            <span style={{ fontSize: '1.5rem', fontWeight: 'bold' }}>
              ${product.price}
            </span>
            <Button variant="primary">Add to Cart</Button>
          </Stack>
        </Stack>
      </div>
    </Card>
  );
}
```

### Stats Card

```jsx
import { Card, Stack } from '@alantra/ui';

function StatsCard({ title, value, change, icon }) {
  const isPositive = change > 0;
  
  return (
    <Card>
      <Stack direction="row" justify="between" align="center">
        <div>
          <p style={{ margin: 0, color: '#666' }}>{title}</p>
          <h2 style={{ margin: '0.5rem 0' }}>{value}</h2>
          <span style={{ color: isPositive ? 'green' : 'red' }}>
            {isPositive ? '↑' : '↓'} {Math.abs(change)}%
          </span>
        </div>
        
        <div style={{ 
          fontSize: '2.5rem',
          backgroundColor: '#f0f0f0',
          borderRadius: '50%',
          width: '60px',
          height: '60px',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center'
        }}>
          {icon}
        </div>
      </Stack>
    </Card>
  );
}

// Usage
function Dashboard() {
  return (
    <Grid columns={3} gap="1rem">
      <StatsCard
        title="Total Revenue"
        value="$45,678"
        change={12.5}
        icon="💰"
      />
      <StatsCard
        title="Active Users"
        value="1,234"
        change={8.2}
        icon="👥"
      />
      <StatsCard
        title="Conversion Rate"
        value="3.2%"
        change={-2.1}
        icon="📈"
      />
    </Grid>
  );
}
```

### Timeline Card

```jsx
import { Card, Stack, Badge } from '@alantra/ui';

function TimelineCard({ events }) {
  return (
    <Card>
      <h3>Activity Timeline</h3>
      <Stack spacing="1rem">
        {events.map((event, index) => (
          <div key={index} style={{ display: 'flex', gap: '1rem' }}>
            <div style={{
              width: '40px',
              height: '40px',
              borderRadius: '50%',
              backgroundColor: '#007bff',
              color: 'white',
              display: 'flex',
              alignItems: 'center',
              justifyContent: 'center',
              flexShrink: 0
            }}>
              {event.icon}
            </div>

            <div style={{ flex: 1 }}>
              <Stack direction="row" spacing="0.5rem" align="center">
                <strong>{event.title}</strong>
                <Badge variant={event.type}>{event.type}</Badge>
              </Stack>
              <p style={{ margin: '0.25rem 0', color: '#666' }}>
                {event.description}
              </p>
              <small style={{ color: '#999' }}>{event.timestamp}</small>
            </div>
          </div>
        ))}
      </Stack>
    </Card>
  );
}
```

---

## Data Visualization

### Progress Bars

```jsx
import { Card, Progress, Stack } from '@alantra/ui';

function ProgressDashboard({ metrics }) {
  return (
    <Card>
      <h3>Progress Metrics</h3>
      <Stack spacing="1.5rem">
        {metrics.map(metric => (
          <div key={metric.id}>
            <Stack direction="row" justify="between" style={{ marginBottom: '0.5rem' }}>
              <span>{metric.label}</span>
              <span>{metric.value}%</span>
            </Stack>
            <Progress value={metric.value} variant={metric.variant} />
          </div>
        ))}
      </Stack>
    </Card>
  );
}

// Usage
<ProgressDashboard
  metrics={[
    { id: 1, label: 'CPU Usage', value: 75, variant: 'primary' },
    { id: 2, label: 'Memory', value: 60, variant: 'success' },
    { id: 3, label: 'Disk Space', value: 90, variant: 'warning' },
    { id: 4, label: 'Network', value: 45, variant: 'info' }
  ]}
/>
```

### Simple Bar Chart

```jsx
import { Card } from '@alantra/ui';

function BarChart({ data }) {
  const maxValue = Math.max(...data.map(d => d.value));

  return (
    <Card>
      <h3>Sales by Month</h3>
      <div style={{ padding: '1rem 0' }}>
        {data.map(item => (
          <div key={item.label} style={{ marginBottom: '1rem' }}>
            <div style={{
              display: 'flex',
              alignItems: 'center',
              gap: '1rem'
            }}>
              <span style={{ width: '80px', textAlign: 'right' }}>
                {item.label}
              </span>
              <div style={{ flex: 1, backgroundColor: '#f0f0f0', borderRadius: '4px' }}>
                <div style={{
                  width: `${(item.value / maxValue) * 100}%`,
                  height: '30px',
                  backgroundColor: '#007bff',
                  borderRadius: '4px',
                  display: 'flex',
                  alignItems: 'center',
                  justifyContent: 'flex-end',
                  paddingRight: '0.5rem',
                  color: 'white',
                  fontWeight: 'bold'
                }}>
                  ${item.value}
                </div>
              </div>
            </div>
          </div>
        ))}
      </div>
    </Card>
  );
}

// Usage
<BarChart
  data={[
    { label: 'Jan', value: 12000 },
    { label: 'Feb', value: 15000 },
    { label: 'Mar', value: 18000 },
    { label: 'Apr', value: 16000 }
  ]}
/>
```

---

## Infinite Scroll

### Infinite Scroll List

```jsx
import { useState, useEffect, useRef } from 'react';
import { List, Spinner } from '@alantra/ui';

function InfiniteScrollList() {
  const [items, setItems] = useState([]);
  const [page, setPage] = useState(1);
  const [loading, setLoading] = useState(false);
  const [hasMore, setHasMore] = useState(true);
  const loaderRef = useRef(null);

  useEffect(() => {
    const loadMore = async () => {
      setLoading(true);
      
      // Simulate API call
      const newItems = await fetchItems(page);
      
      setItems(prev => [...prev, ...newItems]);
      setHasMore(newItems.length > 0);
      setLoading(false);
    };

    loadMore();
  }, [page]);

  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && !loading && hasMore) {
          setPage(prev => prev + 1);
        }
      },
      { threshold: 1.0 }
    );

    if (loaderRef.current) {
      observer.observe(loaderRef.current);
    }

    return () => observer.disconnect();
  }, [loading, hasMore]);

  return (
    <div>
      <List>
        {items.map(item => (
          <List.Item key={item.id}>
            {item.name}
          </List.Item>
        ))}
      </List>

      <div ref={loaderRef} style={{ padding: '1rem', textAlign: 'center' }}>
        {loading && <Spinner />}
        {!hasMore && <p>No more items</p>}
      </div>
    </div>
  );
}

async function fetchItems(page) {
  // Simulate API delay
  await new Promise(resolve => setTimeout(resolve, 1000));
  
  // Generate mock items
  return Array.from({ length: 20 }, (_, i) => ({
    id: (page - 1) * 20 + i + 1,
    name: `Item ${(page - 1) * 20 + i + 1}`
  }));
}
```

---

## Search and Filter

### Searchable Table

```jsx
import { useState } from 'react';
import { Table, Input, Stack } from '@alantra/ui';

function SearchableTable({ data }) {
  const [searchTerm, setSearchTerm] = useState('');
  const [filteredData, setFilteredData] = useState(data);

  const handleSearch = (value) => {
    setSearchTerm(value);
    
    const filtered = data.filter(item =>
      Object.values(item).some(val =>
        String(val).toLowerCase().includes(value.toLowerCase())
      )
    );
    
    setFilteredData(filtered);
  };

  const columns = [
    { key: 'id', label: 'ID' },
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' },
    { key: 'role', label: 'Role' }
  ];

  return (
    <Stack spacing="1rem">
      <Input
        placeholder="Search..."
        value={searchTerm}
        onChange={(e) => handleSearch(e.target.value)}
      />
      
      <Table columns={columns} data={filteredData} />
      
      <p style={{ color: '#666' }}>
        Showing {filteredData.length} of {data.length} results
      </p>
    </Stack>
  );
}
```

### Advanced Filter

```jsx
import { useState } from 'react';
import { Table, Input, Select, Button, Stack, Grid } from '@alantra/ui';

function FilterableTable({ data }) {
  const [filters, setFilters] = useState({
    search: '',
    role: '',
    status: ''
  });

  const handleFilterChange = (key, value) => {
    setFilters(prev => ({ ...prev, [key]: value }));
  };

  const handleReset = () => {
    setFilters({ search: '', role: '', status: '' });
  };

  const filteredData = data.filter(item => {
    const matchesSearch = !filters.search ||
      Object.values(item).some(val =>
        String(val).toLowerCase().includes(filters.search.toLowerCase())
      );
    
    const matchesRole = !filters.role || item.role === filters.role;
    const matchesStatus = !filters.status || item.status === filters.status;

    return matchesSearch && matchesRole && matchesStatus;
  });

  const columns = [
    { key: 'name', label: 'Name' },
    { key: 'email', label: 'Email' },
    { key: 'role', label: 'Role' },
    { key: 'status', label: 'Status' }
  ];

  return (
    <Stack spacing="1rem">
      {/* Filters */}
      <Grid columns={4} gap="1rem">
        <Input
          placeholder="Search..."
          value={filters.search}
          onChange={(e) => handleFilterChange('search', e.target.value)}
        />
        
        <Select
          placeholder="Filter by role"
          value={filters.role}
          onChange={(value) => handleFilterChange('role', value)}
          options={[
            { value: '', label: 'All Roles' },
            { value: 'admin', label: 'Admin' },
            { value: 'user', label: 'User' },
            { value: 'guest', label: 'Guest' }
          ]}
        />
        
        <Select
          placeholder="Filter by status"
          value={filters.status}
          onChange={(value) => handleFilterChange('status', value)}
          options={[
            { value: '', label: 'All Statuses' },
            { value: 'active', label: 'Active' },
            { value: 'inactive', label: 'Inactive' },
            { value: 'pending', label: 'Pending' }
          ]}
        />
        
        <Button variant="outline" onClick={handleReset}>
          Reset Filters
        </Button>
      </Grid>

      {/* Results */}
      <Table columns={columns} data={filteredData} />
      
      <p style={{ color: '#666' }}>
        Showing {filteredData.length} of {data.length} results
      </p>
    </Stack>
  );
}
```

### Real-time Search

```jsx
import { useState, useEffect } from 'react';
import { Input, List, Spinner } from '@alantra/ui';
import { useDebounce } from '@alantra/hooks';

function RealTimeSearch() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  
  const debouncedQuery = useDebounce(query, 500);

  useEffect(() => {
    if (!debouncedQuery) {
      setResults([]);
      return;
    }

    const searchAPI = async () => {
      setLoading(true);
      try {
        const response = await fetch(`/api/search?q=${debouncedQuery}`);
        const data = await response.json();
        setResults(data);
      } catch (error) {
        console.error('Search failed:', error);
      } finally {
        setLoading(false);
      }
    };

    searchAPI();
  }, [debouncedQuery]);

  return (
    <div style={{ position: 'relative' }}>
      <Input
        placeholder="Search..."
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />

      {query && (
        <div style={{
          position: 'absolute',
          top: '100%',
          left: 0,
          right: 0,
          backgroundColor: 'white',
          border: '1px solid #ddd',
          borderRadius: '4px',
          marginTop: '0.25rem',
          boxShadow: '0 2px 8px rgba(0,0,0,0.1)',
          maxHeight: '300px',
          overflowY: 'auto',
          zIndex: 1000
        }}>
          {loading ? (
            <div style={{ padding: '1rem', textAlign: 'center' }}>
              <Spinner size="sm" />
            </div>
          ) : results.length > 0 ? (
            <List>
              {results.map(result => (
                <List.Item key={result.id}>
                  <a href={result.url} style={{ textDecoration: 'none', color: 'inherit' }}>
                    <strong>{result.title}</strong>
                    <p style={{ margin: 0, color: '#666' }}>{result.description}</p>
                  </a>
                </List.Item>
              ))}
            </List>
          ) : (
            <div style={{ padding: '1rem', textAlign: 'center', color: '#666' }}>
              No results found
            </div>
          )}
        </div>
      )}
    </div>
  );
}
```

---

**Last Updated:** November 28, 2025
