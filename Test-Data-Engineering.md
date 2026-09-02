# Test Data Engineering

Test Data Engineering is a critical part of building reliable and scalable automation. Well‑designed test data ensures tests are deterministic, independent, and easy to maintain across environments. This page documents engineering practices for designing robust test data strategies for UI and API automation.

---

## 1. Goals of Test Data Engineering

- Ensure deterministic and predictable test results  
- Reduce flakiness caused by inconsistent or shared data  
- Support parallel execution without collisions  
- Enable fast test setup and teardown  
- Centralize data creation logic for maintainability  

---

## 2. Types of Test Data

### 1. Static Test Data
Predefined values stored in files or configs.

Examples:
- Default admin user  
- Predefined product IDs  
- Known environment URLs  

### 2. Dynamic Test Data
Generated at runtime using builders or utilities.

Examples:
- Randomized emails  
- Unique usernames  
- UUID-based identifiers  

### 3. API-Generated Data
Created using API calls before tests run.

Examples:
- Create user via API  
- Create order via API  
- Seed database with API calls  

### 4. Environment-Specific Data
Data that varies by environment.

Examples:
- Tokens  
- Base URLs  
- Feature flags  

---

## 3. Recommended Test Data Strategy

### Use API Calls for Setup
Avoid UI flows for creating data.  
API setup is faster, more reliable, and easier to maintain.

### Use Builders for Dynamic Data
Builders generate structured, reusable data.

Example:

```
UserBuilder.withRandomEmail().withAdminRole()
```

### Keep Data Deterministic
Tests should not rely on unpredictable values.

### Avoid Shared Data
Shared accounts or IDs cause collisions and flakiness.

### Clean Up When Necessary
Delete or reset data after tests if the environment requires it.

---

## 4. Example Test Data Builder

```
export class UserBuilder {
static default() {
return {
name: "John Doe",
email: john.${Date.now()}@example.com,
role: "user"
};
}
static withAdminRole() {
const user = this.default();
user.role = "admin";
return user;
}
static withRandomEmail() {
const user = this.default();
user.email = user.${Math.random()}@example.com;
return user;
}
}
```

---

## 5. API-Based Data Setup

### Example: Create User via API

```
const response = await api.post("/users", {
body: UserBuilder.withRandomEmail()
});
```

### Benefits
- Faster than UI  
- More reliable  
- Easier to debug  
- Supports parallel execution  

---

## 6. Test Data Storage

### 1. JSON Files
Store static data:

```
data/
users.json
products.json
config.json
```

### 2. Environment Files
Store environment-specific values:

```
config/
dev.json
qa.json
prod.json
```

### 3. Secrets Management
Store tokens securely (never in repo):

- Azure Key Vault  
- AWS Secrets Manager  
- GitHub Secrets  

---

## 7. Deterministic Data Practices

### Use UUIDs
Generate unique identifiers:

```
import { v4 as uuid } from "uuid";
const id = uuid();
```

### Use Timestamps
Append timestamps to avoid collisions:

```
order-${Date.now()}
```

### Use Random Generators
For emails, usernames, etc.

---

## 8. Test Data Anti‑Patterns

Avoid these practices:

- Creating data through UI flows  
- Using shared accounts  
- Hardcoding environment-specific data  
- Relying on production data  
- Using brittle or inconsistent data sources  

---

## 9. Test Data in CI/CD

### Pre‑Test Setup Stage
- Seed data using API  
- Generate tokens  
- Load environment configs  

### Parallel Execution Considerations
- Ensure unique data per worker  
- Avoid shared IDs  
- Use builders for isolation  

---

## 10. Example Test Using Engineered Data

```
const userPayload = UserBuilder.withRandomEmail().withAdminRole();
const response = await userService.createUser(userPayload);
expect(response.status).toBe(201);
expect(response.body.email).toBe(userPayload.email);
```

---

## Summary

Test Data Engineering ensures:

- Deterministic tests  
- Reliable automation  
- Scalable parallel execution  
- Maintainable frameworks  
- Faster test setup  

It is a foundational pillar of modern SDET engineering.
