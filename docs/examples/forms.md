# Form Examples

Comprehensive examples for building forms with ALANTRA-NEW-UI.

## Table of Contents

- [Basic Forms](#basic-forms)
- [Form Validation](#form-validation)
- [Complex Forms](#complex-forms)
- [Multi-Step Forms](#multi-step-forms)
- [File Upload](#file-upload)
- [Form Libraries Integration](#form-libraries-integration)

---

## Basic Forms

### Simple Contact Form

```jsx
import { useState } from 'react';
import { Input, Button, Stack, toast } from '@alantra/ui';

function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    subject: '',
    message: ''
  });
  const [loading, setLoading] = useState(false);

  const handleChange = (field) => (e) => {
    setFormData(prev => ({
      ...prev,
      [field]: e.target.value
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);

    try {
      await submitContactForm(formData);
      toast.success('Message sent successfully!');
      setFormData({ name: '', email: '', subject: '', message: '' });
    } catch (error) {
      toast.error('Failed to send message');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <Stack spacing="1rem">
        <Input
          label="Name"
          value={formData.name}
          onChange={handleChange('name')}
          placeholder="Enter your name"
          required
        />

        <Input
          label="Email"
          type="email"
          value={formData.email}
          onChange={handleChange('email')}
          placeholder="your@email.com"
          required
        />

        <Input
          label="Subject"
          value={formData.subject}
          onChange={handleChange('subject')}
          placeholder="What is this about?"
          required
        />

        <Input
          label="Message"
          value={formData.message}
          onChange={handleChange('message')}
          multiline
          rows={5}
          placeholder="Your message..."
          required
        />

        <Button type="submit" loading={loading} fullWidth>
          {loading ? 'Sending...' : 'Send Message'}
        </Button>
      </Stack>
    </form>
  );
}
```

### Login Form

```jsx
import { useState } from 'react';
import { Input, Button, Checkbox, Stack, Alert } from '@alantra/ui';
import { useAuth } from '@alantra/hooks';
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [rememberMe, setRememberMe] = useState(false);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  const { login } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    try {
      await login({ email, password, rememberMe });
      navigate('/dashboard');
    } catch (err) {
      setError(err.message || 'Invalid credentials');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <Stack spacing="1.5rem">
        {error && (
          <Alert variant="error" onClose={() => setError('')}>
            {error}
          </Alert>
        )}

        <Input
          label="Email Address"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="your@email.com"
          autoComplete="email"
          required
        />

        <Input
          label="Password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Enter your password"
          autoComplete="current-password"
          required
        />

        <Checkbox
          label="Remember me"
          checked={rememberMe}
          onChange={setRememberMe}
        />

        <Button type="submit" loading={loading} fullWidth>
          Login
        </Button>

        <div style={{ textAlign: 'center' }}>
          <a href="/forgot-password">Forgot password?</a>
        </div>
      </Stack>
    </form>
  );
}
```

---

## Form Validation

### Client-Side Validation

```jsx
import { useState } from 'react';
import { Input, Button, Stack } from '@alantra/ui';
import { validateEmail } from '@alantra/utils';

function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validate = (field, value) => {
    switch (field) {
      case 'username':
        if (!value) return 'Username is required';
        if (value.length < 3) return 'Username must be at least 3 characters';
        if (!/^[a-zA-Z0-9_]+$/.test(value)) {
          return 'Username can only contain letters, numbers, and underscores';
        }
        return '';

      case 'email':
        if (!value) return 'Email is required';
        if (!validateEmail(value)) return 'Invalid email address';
        return '';

      case 'password':
        if (!value) return 'Password is required';
        if (value.length < 8) return 'Password must be at least 8 characters';
        if (!/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(value)) {
          return 'Password must contain uppercase, lowercase, and number';
        }
        return '';

      case 'confirmPassword':
        if (!value) return 'Please confirm your password';
        if (value !== formData.password) return 'Passwords do not match';
        return '';

      default:
        return '';
    }
  };

  const handleChange = (field) => (e) => {
    const value = e.target.value;
    setFormData(prev => ({ ...prev, [field]: value }));

    // Validate if field has been touched
    if (touched[field]) {
      const error = validate(field, value);
      setErrors(prev => ({ ...prev, [field]: error }));
    }
  };

  const handleBlur = (field) => () => {
    setTouched(prev => ({ ...prev, [field]: true }));
    const error = validate(field, formData[field]);
    setErrors(prev => ({ ...prev, [field]: error }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Validate all fields
    const newErrors = {};
    Object.keys(formData).forEach(field => {
      const error = validate(field, formData[field]);
      if (error) newErrors[field] = error;
    });

    setErrors(newErrors);
    setTouched(Object.keys(formData).reduce((acc, key) => ({ ...acc, [key]: true }), {}));

    if (Object.keys(newErrors).length === 0) {
      // Submit form
      console.log('Form is valid:', formData);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <Stack spacing="1rem">
        <Input
          label="Username"
          value={formData.username}
          onChange={handleChange('username')}
          onBlur={handleBlur('username')}
          error={touched.username ? errors.username : ''}
          required
        />

        <Input
          label="Email"
          type="email"
          value={formData.email}
          onChange={handleChange('email')}
          onBlur={handleBlur('email')}
          error={touched.email ? errors.email : ''}
          required
        />

        <Input
          label="Password"
          type="password"
          value={formData.password}
          onChange={handleChange('password')}
          onBlur={handleBlur('password')}
          error={touched.password ? errors.password : ''}
          required
        />

        <Input
          label="Confirm Password"
          type="password"
          value={formData.confirmPassword}
          onChange={handleChange('confirmPassword')}
          onBlur={handleBlur('confirmPassword')}
          error={touched.confirmPassword ? errors.confirmPassword : ''}
          required
        />

        <Button type="submit" fullWidth>
          Register
        </Button>
      </Stack>
    </form>
  );
}
```

### Schema-Based Validation (Zod)

```jsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Input, Button, Stack } from '@alantra/ui';

const schema = z.object({
  email: z.string().email('Invalid email address'),
  password: z.string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Password must contain uppercase letter')
    .regex(/[a-z]/, 'Password must contain lowercase letter')
    .regex(/[0-9]/, 'Password must contain number'),
  age: z.number()
    .min(18, 'Must be at least 18 years old')
    .max(120, 'Invalid age')
});

function ZodValidationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm({
    resolver: zodResolver(schema)
  });

  const onSubmit = async (data) => {
    console.log('Valid data:', data);
    await submitForm(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Stack spacing="1rem">
        <Input
          label="Email"
          type="email"
          {...register('email')}
          error={errors.email?.message}
        />

        <Input
          label="Password"
          type="password"
          {...register('password')}
          error={errors.password?.message}
        />

        <Input
          label="Age"
          type="number"
          {...register('age', { valueAsNumber: true })}
          error={errors.age?.message}
        />

        <Button type="submit" loading={isSubmitting}>
          Submit
        </Button>
      </Stack>
    </form>
  );
}
```

---

## Complex Forms

### User Profile Form

```jsx
import { useState } from 'react';
import { Input, Select, Checkbox, Button, Stack, Grid, Avatar } from '@alantra/ui';

function UserProfileForm({ initialData }) {
  const [formData, setFormData] = useState(initialData || {
    avatar: '',
    firstName: '',
    lastName: '',
    email: '',
    phone: '',
    country: '',
    city: '',
    bio: '',
    interests: [],
    notifications: {
      email: true,
      push: false,
      sms: false
    }
  });

  const handleChange = (field) => (e) => {
    setFormData(prev => ({ ...prev, [field]: e.target.value }));
  };

  const handleNestedChange = (parent, field) => (value) => {
    setFormData(prev => ({
      ...prev,
      [parent]: { ...prev[parent], [field]: value }
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    // Submit logic
  };

  return (
    <form onSubmit={handleSubmit}>
      <Stack spacing="2rem">
        {/* Avatar Section */}
        <div style={{ display: 'flex', alignItems: 'center', gap: '1rem' }}>
          <Avatar src={formData.avatar} size="xl" name={formData.firstName} />
          <Button variant="outline">Change Avatar</Button>
        </div>

        {/* Personal Information */}
        <div>
          <h3>Personal Information</h3>
          <Grid columns={2} gap="1rem">
            <Input
              label="First Name"
              value={formData.firstName}
              onChange={handleChange('firstName')}
              required
            />
            <Input
              label="Last Name"
              value={formData.lastName}
              onChange={handleChange('lastName')}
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
              label="Phone"
              type="tel"
              value={formData.phone}
              onChange={handleChange('phone')}
            />
          </Grid>
        </div>

        {/* Location */}
        <div>
          <h3>Location</h3>
          <Grid columns={2} gap="1rem">
            <Select
              label="Country"
              value={formData.country}
              onChange={(value) => setFormData(prev => ({ ...prev, country: value }))}
              options={[
                { value: 'us', label: 'United States' },
                { value: 'uk', label: 'United Kingdom' },
                { value: 'ca', label: 'Canada' }
              ]}
            />
            <Input
              label="City"
              value={formData.city}
              onChange={handleChange('city')}
            />
          </Grid>
        </div>

        {/* Bio */}
        <Input
          label="Bio"
          value={formData.bio}
          onChange={handleChange('bio')}
          multiline
          rows={4}
          placeholder="Tell us about yourself..."
        />

        {/* Notification Preferences */}
        <div>
          <h3>Notification Preferences</h3>
          <Stack spacing="0.5rem">
            <Checkbox
              label="Email notifications"
              checked={formData.notifications.email}
              onChange={handleNestedChange('notifications', 'email')}
            />
            <Checkbox
              label="Push notifications"
              checked={formData.notifications.push}
              onChange={handleNestedChange('notifications', 'push')}
            />
            <Checkbox
              label="SMS notifications"
              checked={formData.notifications.sms}
              onChange={handleNestedChange('notifications', 'sms')}
            />
          </Stack>
        </div>

        {/* Actions */}
        <Stack direction="row" justify="end" spacing="0.5rem">
          <Button variant="ghost">Cancel</Button>
          <Button type="submit" variant="primary">Save Changes</Button>
        </Stack>
      </Stack>
    </form>
  );
}
```

---

## Multi-Step Forms

### Wizard Form

```jsx
import { useState } from 'react';
import { Button, Stack, Progress } from '@alantra/ui';

function MultiStepForm() {
  const [step, setStep] = useState(1);
  const [formData, setFormData] = useState({
    // Step 1
    email: '',
    password: '',
    // Step 2
    firstName: '',
    lastName: '',
    // Step 3
    company: '',
    role: ''
  });

  const totalSteps = 3;
  const progress = (step / totalSteps) * 100;

  const handleNext = () => setStep(prev => Math.min(prev + 1, totalSteps));
  const handleBack = () => setStep(prev => Math.max(prev - 1, 1));

  const handleSubmit = async () => {
    console.log('Form submitted:', formData);
    // Submit logic
  };

  const renderStep = () => {
    switch (step) {
      case 1:
        return <Step1 data={formData} setData={setFormData} />;
      case 2:
        return <Step2 data={formData} setData={setFormData} />;
      case 3:
        return <Step3 data={formData} setData={setFormData} />;
      default:
        return null;
    }
  };

  return (
    <div>
      <Progress value={progress} />
      <h2>Step {step} of {totalSteps}</h2>

      {renderStep()}

      <Stack direction="row" justify="between" style={{ marginTop: '2rem' }}>
        <Button
          variant="ghost"
          onClick={handleBack}
          disabled={step === 1}
        >
          Back
        </Button>

        {step < totalSteps ? (
          <Button onClick={handleNext}>Next</Button>
        ) : (
          <Button onClick={handleSubmit}>Submit</Button>
        )}
      </Stack>
    </div>
  );
}

function Step1({ data, setData }) {
  return (
    <Stack spacing="1rem">
      <h3>Account Information</h3>
      <Input
        label="Email"
        type="email"
        value={data.email}
        onChange={(e) => setData({ ...data, email: e.target.value })}
        required
      />
      <Input
        label="Password"
        type="password"
        value={data.password}
        onChange={(e) => setData({ ...data, password: e.target.value })}
        required
      />
    </Stack>
  );
}

function Step2({ data, setData }) {
  return (
    <Stack spacing="1rem">
      <h3>Personal Information</h3>
      <Input
        label="First Name"
        value={data.firstName}
        onChange={(e) => setData({ ...data, firstName: e.target.value })}
        required
      />
      <Input
        label="Last Name"
        value={data.lastName}
        onChange={(e) => setData({ ...data, lastName: e.target.value })}
        required
      />
    </Stack>
  );
}

function Step3({ data, setData }) {
  return (
    <Stack spacing="1rem">
      <h3>Professional Information</h3>
      <Input
        label="Company"
        value={data.company}
        onChange={(e) => setData({ ...data, company: e.target.value })}
      />
      <Input
        label="Role"
        value={data.role}
        onChange={(e) => setData({ ...data, role: e.target.value })}
      />
    </Stack>
  );
}
```

---

## File Upload

### Single File Upload

```jsx
import { useState } from 'react';
import { Button, Stack, Alert } from '@alantra/ui';

function FileUploadForm() {
  const [file, setFile] = useState(null);
  const [preview, setPreview] = useState(null);
  const [uploading, setUploading] = useState(false);
  const [error, setError] = useState('');

  const handleFileChange = (e) => {
    const selectedFile = e.target.files[0];
    
    if (!selectedFile) return;

    // Validate file size (max 5MB)
    if (selectedFile.size > 5 * 1024 * 1024) {
      setError('File size must be less than 5MB');
      return;
    }

    // Validate file type
    if (!selectedFile.type.startsWith('image/')) {
      setError('Only image files are allowed');
      return;
    }

    setError('');
    setFile(selectedFile);

    // Generate preview
    const reader = new FileReader();
    reader.onloadend = () => {
      setPreview(reader.result);
    };
    reader.readAsDataURL(selectedFile);
  };

  const handleUpload = async () => {
    if (!file) return;

    setUploading(true);
    const formData = new FormData();
    formData.append('file', file);

    try {
      await uploadFile(formData);
      toast.success('File uploaded successfully!');
      setFile(null);
      setPreview(null);
    } catch (err) {
      setError('Upload failed: ' + err.message);
    } finally {
      setUploading(false);
    }
  };

  return (
    <Stack spacing="1rem">
      {error && <Alert variant="error">{error}</Alert>}

      <div>
        <input
          type="file"
          id="file-upload"
          onChange={handleFileChange}
          accept="image/*"
          style={{ display: 'none' }}
        />
        <label htmlFor="file-upload">
          <Button as="span" variant="outline">
            Choose File
          </Button>
        </label>
      </div>

      {preview && (
        <div>
          <img
            src={preview}
            alt="Preview"
            style={{ maxWidth: '300px', borderRadius: '8px' }}
          />
          <p>{file.name} ({(file.size / 1024).toFixed(2)} KB)</p>
        </div>
      )}

      <Button
        onClick={handleUpload}
        disabled={!file || uploading}
        loading={uploading}
      >
        Upload
      </Button>
    </Stack>
  );
}
```

### Drag and Drop Upload

```jsx
import { useState, useRef } from 'react';
import { Button, Stack } from '@alantra/ui';

function DragDropUpload() {
  const [files, setFiles] = useState([]);
  const [isDragging, setIsDragging] = useState(false);
  const dropZoneRef = useRef(null);

  const handleDragOver = (e) => {
    e.preventDefault();
    setIsDragging(true);
  };

  const handleDragLeave = () => {
    setIsDragging(false);
  };

  const handleDrop = (e) => {
    e.preventDefault();
    setIsDragging(false);

    const droppedFiles = Array.from(e.dataTransfer.files);
    setFiles(prev => [...prev, ...droppedFiles]);
  };

  const removeFile = (index) => {
    setFiles(prev => prev.filter((_, i) => i !== index));
  };

  return (
    <Stack spacing="1rem">
      <div
        ref={dropZoneRef}
        onDragOver={handleDragOver}
        onDragLeave={handleDragLeave}
        onDrop={handleDrop}
        style={{
          border: `2px dashed ${isDragging ? '#007bff' : '#ccc'}`,
          borderRadius: '8px',
          padding: '2rem',
          textAlign: 'center',
          backgroundColor: isDragging ? '#f0f8ff' : 'transparent',
          cursor: 'pointer'
        }}
      >
        <p>Drag and drop files here, or click to select</p>
        <Button variant="outline">Browse Files</Button>
      </div>

      {files.length > 0 && (
        <div>
          <h4>Selected Files:</h4>
          <Stack spacing="0.5rem">
            {files.map((file, index) => (
              <div
                key={index}
                style={{
                  display: 'flex',
                  justifyContent: 'space-between',
                  padding: '0.5rem',
                  border: '1px solid #ddd',
                  borderRadius: '4px'
                }}
              >
                <span>{file.name}</span>
                <Button
                  size="sm"
                  variant="ghost"
                  onClick={() => removeFile(index)}
                >
                  Remove
                </Button>
              </div>
            ))}
          </Stack>
        </div>
      )}

      <Button disabled={files.length === 0}>
        Upload {files.length} file(s)
      </Button>
    </Stack>
  );
}
```

---

## Form Libraries Integration

### React Hook Form Integration

```jsx
import { useForm, Controller } from 'react-hook-form';
import { Input, Select, Button, Stack } from '@alantra/ui';

function ReactHookFormExample() {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm({
    defaultValues: {
      name: '',
      email: '',
      country: ''
    }
  });

  const onSubmit = async (data) => {
    console.log('Form data:', data);
    await submitForm(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Stack spacing="1rem">
        <Controller
          name="name"
          control={control}
          rules={{ required: 'Name is required' }}
          render={({ field }) => (
            <Input
              {...field}
              label="Name"
              error={errors.name?.message}
            />
          )}
        />

        <Controller
          name="email"
          control={control}
          rules={{
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address'
            }
          }}
          render={({ field }) => (
            <Input
              {...field}
              type="email"
              label="Email"
              error={errors.email?.message}
            />
          )}
        />

        <Controller
          name="country"
          control={control}
          rules={{ required: 'Please select a country' }}
          render={({ field }) => (
            <Select
              {...field}
              label="Country"
              options={[
                { value: 'us', label: 'United States' },
                { value: 'uk', label: 'United Kingdom' },
                { value: 'ca', label: 'Canada' }
              ]}
              error={errors.country?.message}
            />
          )}
        />

        <Button type="submit" loading={isSubmitting}>
          Submit
        </Button>
      </Stack>
    </form>
  );
}
```

---

**Last Updated:** November 28, 2025
