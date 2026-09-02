# Reusable Libraries

Reusable libraries form the backbone of a scalable automation framework. They encapsulate common logic, reduce duplication, and provide consistent utilities that can be shared across UI and API layers. This page documents engineering practices for designing reusable libraries that improve maintainability and reliability.

---

## 1. Goals of Reusable Libraries

- Centralize common logic  
- Reduce duplication across tests and services  
- Improve maintainability  
- Provide consistent utilities for UI and API automation  
- Enable faster development and easier onboarding  

---

## 2. Types of Reusable Libraries

Reusable libraries typically fall into the following categories:

### 1. Assertion Libraries
Custom assertions that extend built-in frameworks.

Examples:
- Status code validation  
- Schema validation  
- UI element state validation  
- Business-rule assertions  

### 2. Data Builders
Generate deterministic or dynamic test data.

Examples:
- UserBuilder  
- ProductBuilder  
- OrderBuilder  

### 3. Environment Helpers
Centralize environment configuration and switching.

Examples:
- Load environment configs  
- Resolve base URLs  
- Manage tokens/secrets  

### 4. Logging Utilities
Provide consistent logging across UI and API layers.

Examples:
- Request/response logs  
- Browser logs  
- Console logs  
- Network logs  

### 5. Retry & Resilience Utilities
Handle transient failures gracefully.

Examples:
- Retry logic  
- Exponential backoff  
- Circuit breakers  

### 6. Schema Validators (API)
Validate API responses using JSON schema.

Examples:
- `validateSchema(response, "user-schema.json")`  

### 7. File & Artifact Utilities
Handle screenshots, traces, videos, logs, and attachments.

### 8. Common Helpers
General-purpose utilities.

Examples:
- Date/time helpers  
- Random value generators  
- String manipulation  
- UUID generators  

---

## 3. Example Library Structure

```
common/
assertions/
data/
environment/
logging/
retry/
schema/
files/
utils/
```

---

## 4. Assertion Library Example

```
export class ApiAssertions {
static assertStatus(response, expectedStatus) {
if (response.status !== expectedStatus) {
throw new Error(Expected ${expectedStatus}, got ${response.status});
}
}
static assertSchema(response, schemaPath) {
// JSON schema validation logic
}
}
```

---

## 5. Data Builder Example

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
}
```

---

## 6. Environment Helper Example

```
export class Environment {
static load(envName) {
const config = require(../config/${envName}.json);
return config;
}
}
```

---

## 7. Retry Utility Example

```
export async function retry(fn, retries = 3) {
let lastError;
for (let attempt = 1; attempt <= retries; attempt++) {
try {
return await fn();
} catch (error) {
lastError = error;
}
}
throw lastError;
}
```

---

## 8. Schema Validator Example

```
import Ajv from "ajv";
export function validateSchema(response, schemaFile) {
const ajv = new Ajv();
const schema = require(../schemas/${schemaFile});
const validate = ajv.compile(schema);
if (!validate(response.body)) {
throw new Error(JSON.stringify(validate.errors, null, 2));
}
}
```

---

## 9. Best Practices for Reusable Libraries

- Keep libraries small and focused  
- Avoid business logic inside libraries  
- Ensure libraries are framework-agnostic where possible  
- Version libraries if used across multiple repos  
- Write unit tests for library functions  
- Document each library clearly  
- Avoid tight coupling between libraries and test layers  

---

## 10. Benefits of Reusable Libraries

- Faster test development  
- Reduced duplication  
- Cleaner architecture  
- Easier onboarding  
- More reliable automation  
- Consistent patterns across UI and API  

---

## Summary

Reusable libraries are essential for:

- Scalable automation  
- Maintainable frameworks  
- Consistent engineering practices  
- High-quality test architecture  

They form the foundation of modern SDET engineering.
