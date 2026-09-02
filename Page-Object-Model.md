# Page Object Model (POM)

The Page Object Model is a design pattern used to create maintainable, scalable, and readable UI automation frameworks. This page documents engineering practices for building robust page objects and components.

---

## 1. Goals of POM

- Encapsulate UI behavior  
- Reduce duplication  
- Improve readability  
- Centralize locators and actions  
- Support long-term maintainability  

---

## 2. Page Object Structure

A page object represents a single screen or major flow.

### Example Structure

```
pages/
LoginPage.ts
DashboardPage.ts
ProductPage.ts
```

---

## 3. Page Object Guidelines

### High-Level Actions Only
Expose meaningful actions:

```
await loginPage.login(username, password);
await dashboardPage.search("Laptop");
```

Avoid exposing:

- Raw locators  
- Low-level Playwright/Selenium calls  

### Single Responsibility
Each page handles one screen or flow.

### No Assertions in Page Objects
Assertions belong in tests, not pages.

### Stable Locators
Use:

- data-test-id  
- getByRole  
- getByLabel  

---

## 4. Component-Based Architecture

Components represent reusable UI fragments.

### Examples

- Header  
- Sidebar  
- Modal  
- Dropdown  
- Table  

### Benefits

- Reduces duplication  
- Improves maintainability  
- Encourages modular design  

---

## 5. Example Page Object (Playwright)

```
export class LoginPage {
constructor(private page: Page) {}
usernameInput = this.page.getByLabel('Username');
passwordInput = this.page.getByLabel('Password');
loginButton = this.page.getByTestId('login-button');
async login(username: string, password: string) {
await this.usernameInput.fill(username);
await this.passwordInput.fill(password);
await this.loginButton.click();
}
}
```

---

## 6. Example Component

```
export class Modal {
constructor(private page: Page) {}
modalContainer = this.page.getByTestId('modal-container');
closeButton = this.page.getByRole('button', { name: 'Close' });
async close() {
await this.closeButton.click();
}
}
```

---

## 7. Best Practices

- Keep page objects small and focused  
- Use components for reusable UI fragments  
- Avoid business logic inside page objects  
- Centralize locators  
- Keep tests readable and scenario-focused  

---

## Summary

POM ensures:

- Clean architecture  
- Maintainable automation  
- Reusable components  
- Scalable test suites  

It is a foundational pattern for UI automation engineering.
