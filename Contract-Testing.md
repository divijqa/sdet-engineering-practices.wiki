# Contract Testing

Contract Testing ensures that API providers and consumers agree on the structure, behavior, and expectations of an API. It prevents breaking changes, enforces consistency, and enables independent development across teams. This page documents engineering practices for designing reliable and scalable contract testing frameworks.

---

## 1. Goals of Contract Testing

- Ensure API responses match expected structure  
- Prevent breaking changes from reaching consumers  
- Enable independent development between provider and consumer teams  
- Validate compatibility across versions  
- Improve reliability of distributed systems  

---

## 2. Types of Contract Testing

### 1. Provider Contract Tests
Validate that the API provider returns responses that match the contract.

Examples:
- Validate response fields  
- Validate types  
- Validate required fields  
- Validate enums and constraints  

### 2. Consumer Contract Tests
Validate that the consumer expects the correct structure and behavior.

Examples:
- Validate consumer parsing logic  
- Validate required fields  
- Validate expected response formats  

### 3. Bi‑Directional Contract Tests
Both provider and consumer validate the same shared contract.

Examples:
- OpenAPI/Swagger validation  
- Shared JSON schema  
- Pact bi‑directional contracts  

---

## 3. Contract Sources

### 1. OpenAPI / Swagger
Defines API structure, endpoints, request/response models.

### 2. JSON Schema
Defines structure for individual responses.

### 3. Pact Contracts
Defines interactions between consumer and provider.

### 4. Custom Contracts
Manually defined JSON/YAML structures.

---

## 4. Contract Testing Architecture

```
contract-testing/
schemas/
pact/
validators/
tests/
utils/
```

### Folder Responsibilities

- **schemas/**  
  JSON schemas for API responses.

- **pact/**  
  Pact files for consumer/provider interactions.

- **validators/**  
  Schema validation logic.

- **tests/**  
  Contract test cases.

- **utils/**  
  Helpers for loading schemas, parsing responses, etc.

---

## 5. Schema Validation

Schema validation ensures API responses follow expected structure.

### Example Schema (user-schema.json)

```
{
"type": "object",
"required": ["id", "email", "role"],
"properties": {
"id": { "type": "string" },
"email": { "type": "string", "format": "email" },
"role": { "type": "string", "enum": ["user", "admin"] }
}
}
```

### Example Validation Code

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

## 6. Pact Contract Testing

Pact enables consumer-driven contract testing.

### Consumer Test Example

```
provider
.uponReceiving("A request for user details")
.withRequest({
method: "GET",
path: "/users/123"
})
.willRespondWith({
status: 200,
body: {
id: "123",
email: "john@example.com",
role: "user"
}
});
```

### Provider Verification

Provider verifies the contract against actual implementation.

---

## 7. Contract Testing in CI/CD

### Pre‑Merge Gates
- Validate schemas  
- Validate Pact contracts  
- Validate OpenAPI spec  

### Pre‑Deployment Gates
- Validate provider responses  
- Validate consumer expectations  
- Block deployment if contract fails  

### Nightly Contract Validation
- Validate all endpoints  
- Detect breaking changes early  

---

## 8. Best Practices

- Keep contracts versioned  
- Validate contracts in every pipeline  
- Use JSON schema for all critical endpoints  
- Use Pact for consumer-driven interactions  
- Avoid breaking changes without versioning  
- Document contract changes clearly  
- Automate contract validation in CI/CD  

---

## 9. Anti‑Patterns

Avoid these practices:

- Relying only on integration tests  
- Using production data for contract validation  
- Hardcoding response structures in tests  
- Ignoring optional fields  
- Not versioning contracts  

---

## 10. Example Contract Test

```
const response = await userService.getUser("123");
validateSchema(response, "user-schema.json");
expect(response.status).toBe(200);
```

---

## Summary

Contract Testing ensures:

- Reliable API evolution  
- Strong compatibility between provider and consumer  
- Early detection of breaking changes  
- Stable distributed systems  

It is a critical pillar of modern API engineering.
