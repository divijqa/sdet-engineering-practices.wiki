# Mobile Locator Strategy

A deterministic, platform‑agnostic locator strategy for Android and iOS automation. The goal is to eliminate flakiness, remove XPath dependency, and ensure stable element identification across releases.

---

## Principles of a Good Locator Strategy

- Deterministic and stable across app versions  
- Platform‑agnostic naming conventions  
- Zero reliance on XPath  
- One locator per element  
- Version‑controlled locator definitions  
- Accessibility‑driven design  

---

## Preferred Locators

### 1. accessibility-id (Primary)
Works across Android + iOS when implemented correctly.

**Why use it**
- Fast  
- Stable  
- Cross‑platform  
- Supported by Appium, Espresso, XCUITest  

**Examples**
- `login_button`  
- `profile_avatar`  
- `search_input`  

---

### 2. resource-id (Android)
Best choice when accessibility-id is missing.

**Why use it**
- Native Android identifier  
- Fast lookup  
- Stable across UIAutomator2 and Espresso  

**Examples**
- `com.app:id/btnLogin`  
- `com.app:id/txtUsername`  

---

### 3. name (iOS)
Use only when accessibility-id is not available.

**Why use it**
- Native iOS identifier  
- Works well with XCUITest  

**Examples**
- `Login`  
- `Continue`  

---

## Locators to Avoid

### XPath
- Slow  
- Unstable  
- Breaks with minor UI changes  
- Causes flakiness  

### Class Chain (iOS)
Use only when absolutely necessary.

### Image-Based Locators
- Non-deterministic  
- Break with theme changes  
- High maintenance  

---

## Locator Naming Conventions

### Rules
- Use lowercase snake_case  
- Avoid platform-specific prefixes  
- Use semantic names  
- Avoid UI terms like “button”, “text”, “view” unless required  

### Examples
| Bad | Good |
|-----|------|
| `btnLogin` | `login_button` |
| `txtUser` | `username_input` |
| `imgProfile` | `profile_avatar` |

---

## Locator Versioning

Locators must be version-controlled to prevent breakage during app releases.

### Versioning Strategy
- Maintain a `locators.json` or `locators.yaml`  
- Update locators per release branch  
- Add deprecation notes for removed elements  

### Example Structure
```
{
"login_screen": {
"username_input": {
"android": "com.app:id/txtUsername",
"ios": "username_input"
},
"login_button": {
"android": "com.app:id/btnLogin",
"ios": "login_button"
}
}
}
```

---

## Locator Validation

### Automated Checks
- Validate locator presence during build pipeline  
- Run smoke tests on both platforms  
- Fail fast if locator is missing  

### Manual Checks
- Inspect elements using Appium Inspector  
- Validate accessibility-id coverage  
- Work with developers to enforce accessibility standards  

---

## Locator Strategy by Platform

### Android
- Prefer `resource-id`  
- Use `content-desc` for accessibility-id  
- Avoid XPath  
- Validate IDs via UIAutomatorViewer or Appium Inspector  

### iOS
- Prefer `accessibility-id`  
- Use `name` only when necessary  
- Avoid class chain unless required  
- Validate IDs via Xcode Accessibility Inspector  

---

## Recommended Folder Structure

```
locators/
├── android/
│   └── login_screen.yaml
├── ios/
│   └── login_screen.yaml
└── shared/
└── locator_map.json
```

---

## Best Practices Summary

- Always request accessibility-id from developers  
- Maintain a shared locator dictionary  
- Avoid XPath entirely  
- Validate locators in CI  
- Keep locator names semantic and platform-agnostic  

---
