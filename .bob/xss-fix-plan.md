# XSS Vulnerability Fix Plan

**Issue:** #2 - XSS (Cross-Site Scripting) Vulnerabilities  
**Status:** 📋 PLANNING  
**Date:** 2026-06-11  
**Planned By:** Bob (AI Assistant)

---

## 🎯 Objective

Fix all XSS vulnerabilities in [`public/app.js`](../public/app.js) by replacing unsafe `innerHTML` usage with secure alternatives and implementing proper input sanitization.

---

## 🔍 Vulnerability Analysis

### Current XSS Attack Vectors

#### 1. **Direct innerHTML Manipulation (Lines 30-32)**
**Severity:** HIGH  
**Location:** [`calculateLoan()`](../public/app.js:10-43)

```javascript
// VULNERABLE CODE
document.getElementById('monthlyPayment').innerHTML = 'Rp ' + formatNumber(monthly);
document.getElementById('totalInterest').innerHTML = 'Rp ' + formatNumber(totalInterest);
document.getElementById('totalPayment').innerHTML = 'Rp ' + formatNumber(totalPayment);
```

**Attack Vector:** If `formatNumber()` returns malicious HTML/script tags, they will be executed.

**Fix Strategy:** Replace with `textContent` since we're only displaying formatted numbers.

---

#### 2. **Unsanitized Username in Alert (Line 122)**
**Severity:** MEDIUM  
**Location:** [`handleLogin()`](../public/app.js:106-128)

```javascript
// VULNERABLE CODE
alert('Login berhasil! Selamat datang ' + username);
```

**Attack Vector:** Username could contain script tags that might be rendered in certain contexts.

**Fix Strategy:** Sanitize username before display, use textContent for DOM manipulation.

---

#### 3. **User Input Storage Without Sanitization**
**Severity:** HIGH  
**Location:** Multiple functions

- [`handleLogin()`](../public/app.js:106-128) - Lines 114-115
- [`handleRegister()`](../public/app.js:131-159) - Lines 147-152
- [`submitApplication()`](../public/app.js:186-217) - Lines 190-203

**Attack Vector:** User inputs stored in localStorage/global variables without sanitization can be exploited when rendered.

**Fix Strategy:** Implement input sanitization before storage and rendering.

---

## 🛠️ Implementation Strategy

### Phase 1: Replace innerHTML with textContent
**Priority:** HIGH  
**Estimated Effort:** 30 minutes

**Changes Required:**
1. Line 30: `monthlyPayment` display
2. Line 31: `totalInterest` display  
3. Line 32: `totalPayment` display

**Implementation:**
```javascript
// SECURE CODE
document.getElementById('monthlyPayment').textContent = 'Rp ' + formatNumber(monthly);
document.getElementById('totalInterest').textContent = 'Rp ' + formatNumber(totalInterest);
document.getElementById('totalPayment').textContent = 'Rp ' + formatNumber(totalPayment);
```

---

### Phase 2: Create Sanitization Helper Functions
**Priority:** HIGH  
**Estimated Effort:** 45 minutes

**New Functions to Add:**

```javascript
/**
 * Sanitize text input by escaping HTML special characters
 * @param {string} text - The text to sanitize
 * @returns {string} - Sanitized text safe for display
 */
function sanitizeText(text) {
    if (!text) return '';
    var div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

/**
 * Sanitize and validate email format
 * @param {string} email - Email to validate
 * @returns {string|null} - Sanitized email or null if invalid
 */
function sanitizeEmail(email) {
    if (!email) return null;
    var sanitized = sanitizeText(email.trim().toLowerCase());
    var emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(sanitized) ? sanitized : null;
}

/**
 * Sanitize numeric input
 * @param {string} value - Value to sanitize
 * @returns {number} - Sanitized number or 0
 */
function sanitizeNumber(value) {
    var num = parseFloat(String(value).replace(/[^\d.-]/g, ''));
    return isNaN(num) ? 0 : num;
}
```

---

### Phase 3: Update User Input Handling
**Priority:** HIGH  
**Estimated Effort:** 1 hour

**Functions to Update:**

1. **`handleLogin()`** (Lines 106-128)
   - Sanitize username before storage
   - Use textContent for any DOM updates
   - Sanitize before localStorage storage

2. **`handleRegister()`** (Lines 131-159)
   - Sanitize name, email before storage
   - Validate email format
   - Use sanitized values in alerts

3. **`submitApplication()`** (Lines 186-217)
   - Sanitize all 11 form fields
   - Validate required fields
   - Store sanitized data only

---

### Phase 4: Add DOMPurify Library (Optional)
**Priority:** MEDIUM  
**Estimated Effort:** 30 minutes

**Decision Criteria:**
- ✅ Use DOMPurify if we need to render rich HTML content
- ❌ Skip if we only need text content (current case)

**Recommendation:** Skip for now since we're only displaying text. The built-in sanitization functions are sufficient.

---

### Phase 5: Implement Content Security Policy
**Priority:** MEDIUM  
**Estimated Effort:** 30 minutes

**Add to [`server.js`](../server.js):**

```javascript
// Add CSP headers middleware
app.use(function(req, res, next) {
    res.setHeader(
        'Content-Security-Policy',
        "default-src 'self'; " +
        "script-src 'self' 'unsafe-inline'; " +
        "style-src 'self' 'unsafe-inline'; " +
        "img-src 'self' data: https:; " +
        "font-src 'self'; " +
        "connect-src 'self'; " +
        "frame-ancestors 'none';"
    );
    next();
});
```

**Note:** `'unsafe-inline'` is needed for inline scripts/styles. In production, consider moving to external files.

---

## 📋 Detailed Task Breakdown

### Task 1: Fix innerHTML in calculateLoan()
- [ ] Replace line 30: `innerHTML` → `textContent`
- [ ] Replace line 31: `innerHTML` → `textContent`
- [ ] Replace line 32: `innerHTML` → `textContent`
- [ ] Test with normal values
- [ ] Test with special characters

### Task 2: Add Sanitization Functions
- [ ] Add `sanitizeText()` function
- [ ] Add `sanitizeEmail()` function
- [ ] Add `sanitizeNumber()` function
- [ ] Add JSDoc comments
- [ ] Test each function with XSS payloads

### Task 3: Update handleLogin()
- [ ] Sanitize username input (line 110)
- [ ] Sanitize password input (line 111)
- [ ] Update alert to use sanitized username (line 122)
- [ ] Sanitize before localStorage (line 126)
- [ ] Test with XSS payloads

### Task 4: Update handleRegister()
- [ ] Sanitize name input (line 134)
- [ ] Sanitize and validate email (line 135)
- [ ] Sanitize password inputs (lines 136-137)
- [ ] Update user object with sanitized values (lines 147-152)
- [ ] Test with XSS payloads

### Task 5: Update submitApplication()
- [ ] Sanitize all 11 form fields (lines 191-200)
- [ ] Add validation for required fields
- [ ] Update application object with sanitized values
- [ ] Test with XSS payloads

### Task 6: Add CSP Headers
- [ ] Add CSP middleware to server.js
- [ ] Test CSP doesn't break functionality
- [ ] Verify CSP blocks inline scripts in browser console

### Task 7: Testing
- [ ] Test with `<script>alert('XSS')</script>`
- [ ] Test with `<img src=x onerror=alert('XSS')>`
- [ ] Test with `javascript:alert('XSS')`
- [ ] Test with encoded payloads
- [ ] Verify all user inputs are sanitized

### Task 8: Documentation
- [ ] Create `.bob/xss-fixes.md` with all changes
- [ ] Document before/after code examples
- [ ] Add testing recommendations
- [ ] Update issue #2 status

---

## 🧪 Testing Strategy

### Manual Testing Payloads

```javascript
// Test 1: Script tag injection
username: "<script>alert('XSS')</script>"
expected: Displayed as text, not executed

// Test 2: Image onerror
name: "<img src=x onerror=alert('XSS')>"
expected: Displayed as text, not executed

// Test 3: Event handler
email: "test@test.com' onload='alert(1)"
expected: Sanitized or rejected

// Test 4: JavaScript protocol
address: "javascript:alert('XSS')"
expected: Displayed as text, not executed

// Test 5: HTML entities
fullName: "<script>alert('XSS')</script>"
expected: Properly escaped and displayed
```

### Automated Testing (Future)

```bash
# Install OWASP ZAP or similar tool
# Run automated XSS scan
zap-cli quick-scan http://localhost:3000

# Expected: No XSS vulnerabilities found
```

---

## 📊 Impact Assessment

### Before Fix
- **XSS Vulnerabilities:** 3+ critical points
- **Input Sanitization:** 0%
- **CSP Protection:** None
- **Risk Level:** HIGH

### After Fix
- **XSS Vulnerabilities:** 0
- **Input Sanitization:** 100%
- **CSP Protection:** Implemented
- **Risk Level:** LOW

---

## ⚠️ Considerations

### What This Fix Addresses
✅ Direct innerHTML manipulation  
✅ Unsanitized user input display  
✅ XSS through form submissions  
✅ Basic CSP implementation  

### What This Fix Does NOT Address (Out of Scope)
❌ CSRF protection (separate issue)  
❌ SQL injection (already fixed in issue #1)  
❌ Authentication/authorization issues  
❌ Rate limiting  
❌ Input validation on server-side  

---

## 🚀 Implementation Order

1. **Phase 1:** Replace innerHTML → textContent (Quick win)
2. **Phase 2:** Add sanitization functions (Foundation)
3. **Phase 3:** Update all user input handling (Core fix)
4. **Phase 5:** Add CSP headers (Defense in depth)
5. **Phase 4:** Consider DOMPurify (Only if needed)

---

## 📚 References

- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN: textContent vs innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [Content Security Policy Reference](https://content-security-policy.com/)
- [DOMPurify Documentation](https://github.com/cure53/DOMPurify)

---

## ✅ Success Criteria

- [ ] All innerHTML usages replaced with textContent where appropriate
- [ ] All user inputs sanitized before storage and display
- [ ] CSP headers implemented and tested
- [ ] No XSS vulnerabilities detected in testing
- [ ] Documentation complete
- [ ] Issue #2 requirements fully met

---

**Next Steps:** Review this plan with the user, get approval, then switch to Code mode for implementation.