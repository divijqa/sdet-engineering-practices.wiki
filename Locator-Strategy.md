# Locator Strategy

A stable locator strategy is the foundation of reliable UI automation. Poor locator choices lead to flakiness, maintenance overhead, and brittle tests. This page documents engineering practices for designing robust locator strategies for UI automation frameworks.

---

## 1. Goals of a Locator Strategy

- Ensure stability across UI changes  
- Reduce flakiness caused by dynamic elements  
- Improve readability and maintainability  
- Support long-term automation scalability  

---

## 2. Preferred Locator Types

### 1. Test-Specific Attributes (Recommended)
Use dedicated attributes added by developers:

- data-test-id  
- data-testid  
- data-qa  
- data-role  

Example:

```
page.getByTestId("login-button")
```

### 2. Role-Based Locators
Use semantic roles for accessibility-friendly apps:

```
page.getByRole('button', { name: 'Submit' })
```

### 3. Label-Based Locators
Useful for forms:

```
page.getByLabel('Email')
```

### 4. Text-Based Locators (Use Sparingly)
Only when text is stable:

```
page.getByText('Add to Cart')
```

---

## 3. Locators to Avoid

### 1. Complex CSS Selectors
Avoid deeply nested selectors:

```
div.container > ul > li:nth-child(3) > span
```

### 2. Dynamic Attributes
Avoid IDs or classes that change frequently:

- auto-generated IDs  
- hashed class names  
- dynamic DOM structures  

### 3. XPath (Avoid Unless Necessary)
XPath is brittle and hard to maintain:

```
//*[@id="root"]/div[2]/div[1]/button
```

---

## 4. Locator Design Principles

### Stability
Choose locators that remain consistent across UI changes.

### Intent-Based
Locators should reflect the purpose of the element.

### Readability
Locators should be easy to understand and maintain.

### Collaboration
Work with developers to introduce test-friendly attributes.

---

## 5. Recommended Practices

- Request developers to add `data-test-id` attributes  
- Avoid relying on CSS structure  
- Use Playwright’s smart locators (`getByRole`, `getByLabel`)  
- Centralize locators inside page objects  
- Never expose raw locators in tests  

---

## 6. Example Locator Strategy

```
class LoginPage {
readonly usernameInput = this.page.getByLabel('Username');
readonly passwordInput = this.page.getByLabel('Password');
readonly loginButton = this.page.getByTestId('login-button');
}
```

---

## Summary

A strong locator strategy ensures:

- Stable automation  
- Reduced flakiness  
- Faster maintenance  
- Cleaner page objects  

This is a core pillar of UI automation engineering.
