# iOS UI Automation

Engineering practices for building stable, deterministic, and scalable iOS UI automation using XCUITest and Appium. This page defines locator strategy, synchronization, device utilities, and architectural principles required for senior‑level iOS UI automation.

---

## Goals

- Provide deterministic iOS UI automation  
- Use XCUITest for native UI testing  
- Use Appium for cross‑platform flows  
- Eliminate flakiness caused by sleeps and XPath  
- Support real devices + simulators  
- Integrate cleanly into CI/CD pipelines  

---

## Core Components

### XCUITest (Native iOS)
- Fast, deterministic UI testing  
- NSPredicate‑based waits  
- Ideal for component‑level testing  

### Appium + XCUITest Driver
- Cross‑platform automation  
- W3C actions for gestures  
- Accessibility‑id locators  

---

## Locator Strategy

### Preferred Locators
- `accessibility-id`  
- `name` (only when accessibility-id is missing)  

### Avoid
- XPath  
- Class chain (use only when required)  
- Coordinate‑based selectors  

### Best Practices
- Work with developers to expose accessibility identifiers  
- Validate locators using Xcode Accessibility Inspector  
- Keep locator names semantic and platform‑agnostic  

---

## Synchronization & Stability

### XCUITest Synchronization
- Use NSPredicate waits  
- Avoid sleeps  
- Validate UI state deterministically  

### Appium Synchronization
- Use explicit waits  
- Prefer accessibility-id selectors  
- Avoid polling with sleeps  

### Device Stability
- Disable animations  
- Ensure consistent simulator/device state  
- Reset app state between tests  

---

## Gesture Engineering

Use W3C actions for gestures when using Appium.

### Supported Gestures
- Tap  
- Long press  
- Swipe  
- Scroll  
- Drag and drop  

### Best Practices
- Avoid coordinate‑based gestures  
- Use element‑based actions  
- Build a unified gesture library  

---

## Device Utilities

### Common Utilities
- Permissions handling  
- Biometrics simulation  
- App lifecycle (install, launch, reset)  
- Simulator management  
- Xcode command‑line wrappers  

### Best Practices
- Keep utilities platform‑specific  
- No UI logic inside utilities  
- Abstract utilities behind interfaces  

---

## Architecture Layers

### Test Layer
- Business logic  
- Assertions  
- No driver calls  

### Service Layer
- Reusable actions  
- Gestures  
- Synchronization  

### Page Layer
- Screens  
- Locators  
- UI state validations  

### Device Layer
- Permissions  
- Biometrics  
- Simulator utilities  

---

## CI/CD Integration

### Best Practices
- Run tests on simulators + real devices  
- Use snapshots for fast simulator boot  
- Clean WDA between runs  
- Store logs + videos centrally  

---

## Recommended Folder Structure

```
ios-ui-automation/
├── xcuitest/
├── appium/
├── pages/
├── services/
├── gestures/
├── devices/
└── ci/
```

---

## Summary

- Prefer accessibility‑id  
- Avoid XPath entirely  
- Use XCUITest for deterministic UI testing  
- Use Appium for cross‑platform flows  
- Maintain deterministic waits  
- Integrate cleanly with CI/CD  

