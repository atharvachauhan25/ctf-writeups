# Unprotected admin functionality with unpredictable URL — PortSwigger Writeup

**Platform:** PortSwigger Web Security Academy  
**Category:** Access Control  
**Difficulty:** Apprentice  
**Date:** 2026-12-23

## Overview

The application attempts to protect its admin panel by hosting it at an unpredictable URL ("security by obscurity") with no server-side access control. Inspecting the page's client-side JavaScript reveals the hidden admin path, allowing any user to browse to it directly and delete `carlos`.

**Final result:** Vertical privilege escalation by extracting `/admin-nt8taj` from inline `<script>` source and deleting `carlos`.

![Lab Landing Page](./images/01-lab-landing.png)

---

## 1. Reconnaissance

Browsing to the lab home page shows no visible link to an admin panel.

---

## 2. Enumeration

Inspecting the page HTML in browser DevTools and searching for `<script>` reveals an inline script in the navigation header that conditionally renders the admin link based on `isAdmin`:

```javascript
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-nt8taj');
    adminPanelTag.innerText = 'Admin panel ';
    ...
}
```

This discloses the hidden admin path: `/admin-nt8taj`.

![DevTools Script Leak](./images/02-devtools-script-leak.png)

---

## 3. Exploitation

Browsing directly to `/admin-nt8taj` opens the unprotected admin panel listing users `wiener` and `carlos`.

![Admin Panel at Unpredictable URL](./images/03-admin-panel.png)

### Verification

Clicking **Delete** next to `carlos` removes the user and solves the lab.

![Lab Solved](./images/04-lab-solved.png)

---

## 4. Root Cause

- The `/admin-nt8taj` endpoint lacks server-side authorization checks, relying solely on an unpredictable URL ("security by obscurity").
- The application leaks the hidden URL in client-side JavaScript sent to all users regardless of role.

## 5. Remediation

- Enforce strict server-side role-based access control on all administrative endpoints.
- Never ship privileged URLs or admin UI construction logic to unprivileged clients.

---

## Tools Used

`Browser`, `Browser DevTools`
