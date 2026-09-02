# Schema Validation

Schema Validation ensures that API responses follow the expected structure, types, and constraints defined by the engineering team. It prevents breaking changes, enforces consistency, and strengthens API reliability across environments. This page documents engineering practices for designing and implementing schema validation in automation frameworks.

---

## 1. Goals of Schema Validation

- Detect breaking changes early  
- Ensure API responses follow expected structure  
- Enforce strict contract rules  
- Improve reliability of distributed systems  
- Reduce flakiness caused by unexpected response formats  

---

## 2. What Schema Validation Covers

Schema validation checks:

### 1. Required Fields
Ensures mandatory fields exist.

### 2. Field Types
Validates types such as:
- string  
- number  
- boolean  
- object  
- array  

### 3. Enum Values
Ensures fields match allowed values.

### 4. Nested Objects
Validates structure of nested JSON objects.

### 5. Arrays
Validates array length, item types, and constraints.

### 6. Format Validation
Examples:
- email  
- uuid  
- date-time  

---

## 3. Schema Formats Used

### 1. JSON Schema (Recommended)
Industry-standard for API validation.

### 2. OpenAPI / Swagger
Defines endpoint structure and models.

### 3. Custom Schemas
Manually defined JSON/YAML structures.

### 4. Pact Contracts
Used for consumer-driven contract testing.

---

## 4. Example JSON Schema

```
{
"type": "object",
"required": ["id", "email", "role"],
"properties": {
"id": { "type": "string" },
"email": { "type": "string", "format": "email" },
"role": { "type": "string", "enum": ["user", "admin"] },
"createdAt": { "type": "string", "format": "date-time" }
}
}
```

---

## 5. Schema Validation Architecture

```
schema-validation/
schemas/
validators/
tests/
utils/
```

### Folder Responsibilities

- **schemas/**  
  JSON schema files.

- **validators/**  
  Schema validation logic.

- **tests/**  
  Schema validation test cases.

- **utils/**  
  Helpers for loading schemas, parsing responses, etc.

---

## 6. Schema Validation Code Example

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

## 7. Example Schema Validation Test

```
const response = await userService.getUser("123");
validateSchema(response, "user-schema.json");
expect(response.status).toBe(200);
```

---

## 8. Schema Validation in CI/CD

Schema validation should run in:

### Pre‑Merge Gates
- Validate schemas  
- Validate OpenAPI spec  

### Pre‑Deployment Gates
- Validate provider responses  
- Validate consumer expectations  

### Nightly Contract Validation
- Validate all endpoints  
- Detect breaking changes early  

---

## 9. Best Practices

- Version schemas  
- Validate schemas in every pipeline  
- Use JSON schema for all critical endpoints  
- Keep schemas small and modular  
- Document schema changes clearly  
- Automate schema validation in CI/CD  
- Avoid hardcoding response structures in tests  

---

## 10. Anti‑Patterns

Avoid these practices:

- Relying only on integration tests  
- Using production data for schema validation  
- Ignoring optional fields  
- Not versioning schemas  
- Hardcoding response structures in test code  

---

## Summary

Schema Validation ensures:

- Reliable API evolution  
- Strong compatibility between provider and consumer  
- Early detection of breaking changes  
- Stable distributed systems  

It is a critical pillar of modern API engineering.
