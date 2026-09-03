# Mobile Test Data

A deterministic, scalable strategy for managing test data across Android and iOS automation. Mobile test data must be reliable, reproducible, and isolated from UI flakiness. This page defines the engineering principles, data sources, and architecture patterns required for senior‑level mobile test data management.

---

## Goals

- Provide deterministic test data for Android + iOS  
- Eliminate hardcoded values inside tests  
- Support API‑driven data creation  
- Maintain reusable data providers  
- Ensure test isolation and repeatability  
- Integrate test data into CI/CD pipelines  

---

## Types of Mobile Test Data

### 1. API‑Generated Data
Data created dynamically via backend APIs.

**Examples**
- User accounts  
- Orders  
- Products  
- Session tokens  

**Benefits**
- Fresh, isolated data  
- No dependency on UI flows  
- Fast and deterministic  

---

### 2. Local Fixtures
Static JSON/YAML files stored in the repo.

**Examples**
- Mock users  
- Mock products  
- Configurations  
- Device‑specific settings  

**Benefits**
- Fast  
- Version‑controlled  
- Ideal for offline testing  

---

### 3. Dynamic Runtime Data
Data generated during test execution.

**Examples**
- Randomized usernames  
- Unique emails  
- Timestamps  
- UUIDs  

**Benefits**
- Avoid collisions  
- Ensure uniqueness  
- Useful for parallel execution  

---

### 4. Device‑Specific Data
Data tied to device state.

**Examples**
- Permissions  
- Network state  
- Locale settings  
- Storage state  

**Benefits**
- Ensures consistent device behavior  
- Reduces environment‑based flakiness  

---

## Test Data Principles

### 1. No Hardcoded Data
Avoid embedding values directly in tests.

**Bad**
```
await login("testuser123", "password");
```

**Good**
```
const user = dataProvider.getUser();
await login(user.username, user.password);
```

---

### 2. Centralized Data Provider
All test data must come from a single source.

**Example Structure**
```
test-data/
├── fixtures/
│   ├── users.json
│   ├── products.json
│   └── config.json
├── api/
│   └── data_creator.js
└── provider.js
```

---

### 3. API + UI Hybrid Validation
Use API to create data, UI to validate behavior.

**Example**
- Create user via API  
- Login via UI  
- Validate profile via API  

---

### 4. Environment‑Aware Data
Data must adapt to dev, QA, staging, and production.

**Example**

---

### 3. API + UI Hybrid Validation
Use API to create data, UI to validate behavior.

**Example**
- Create user via API  
- Login via UI  
- Validate profile via API  

---

### 4. Environment‑Aware Data
Data must adapt to dev, QA, staging, and production.

**Example**

---

### 3. API + UI Hybrid Validation
Use API to create data, UI to validate behavior.

**Example**
- Create user via API  
- Login via UI  
- Validate profile via API  

---

### 4. Environment‑Aware Data
Data must adapt to dev, QA, staging, and production.

**Example**

---

### 3. API + UI Hybrid Validation
Use API to create data, UI to validate behavior.

**Example**
- Create user via API  
- Login via UI  
- Validate profile via API  

---

### 4. Environment‑Aware Data
Data must adapt to dev, QA, staging, and production.

**Example**
```
env/
├── dev.json
├── qa.json
└── staging.json
```

---

## API‑Driven Test Data

### Benefits
- Fast  
- Deterministic  
- Independent of UI  
- Ideal for parallel execution  

### Best Practices
- Use schema validation  
- Store API clients in shared layer  
- Handle authentication tokens centrally  

### Example API Data Creator
```
POST /api/users/create
POST /api/orders/create
GET  /api/products
```

---

## Local Fixtures

### Use Cases
- Offline testing  
- Mocking backend failures  
- Static configurations  

### Best Practices
- Version‑control fixtures  
- Keep fixtures small and semantic  
- Avoid storing sensitive data  

---

## Dynamic Runtime Data

### Use Cases
- Unique emails  
- Unique usernames  
- Unique identifiers  

### Best Practices
- Use UUIDs  
- Use timestamps  
- Avoid randomness that affects determinism  

---

## Device‑Specific Data

### Android
- Permissions  
- Network toggling  
- Locale settings  

### iOS
- Permissions  
- Biometrics  
- Simulator runtime settings  

### Best Practices
- Reset device state before tests  
- Validate device readiness  

---

## Test Data Validation

### Automated Checks
- Validate API responses  
- Validate schema correctness  
- Validate data availability  

### Manual Checks
- Inspect fixtures  
- Validate accessibility‑id coverage  
- Validate backend contracts  

---

## CI/CD Integration

### Pipeline Stages
- Generate test data via API  
- Load fixtures  
- Inject environment variables  
- Run tests  
- Publish data logs  

### Best Practices
- Fail fast on missing data  
- Store data logs centrally  
- Use environment‑specific data providers  

---

## Recommended Folder Structure

```
mobile-test-data/
├── fixtures/
├── api/
├── provider.js
├── env/
└── utils/
```

---

## Summary

- No hardcoded data  
- Centralized data provider  
- API‑driven data creation  
- Deterministic runtime data  
- Device‑specific data handling  
- CI/CD‑integrated data pipelines  
- Platform‑agnostic data strategy  

