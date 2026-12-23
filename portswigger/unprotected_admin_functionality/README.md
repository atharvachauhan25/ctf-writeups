# Unprotected admin functionality — PortSwigger Writeup

**Platform:** PortSwigger Web Security Academy  
**Category:** Access Control  
**Difficulty:** Apprentice  
**Date:** 2026-12-23

## Overview

The application exposes its admin panel without any server-side access control. Although the admin URL is not linked in the regular user interface, it is disclosed in `/robots.txt`, allowing any user to browse to it directly and delete the user `carlos`.

**Final result:** Vertical privilege escalation via `/robots.txt` disclosure (`/administrator-panel`) to delete `carlos`.

![Lab Landing Page](./images/01-lab-landing.png)

---

## 1. Reconnaissance

Browsing to the lab landing page shows a standard shop interface with `Home` and `My account` links. Testing the common `/admin` path returns `"Not Found"`.

![/admin Not Found](./images/02-admin-not-found.png)

---

## 2. Enumeration

Checking `/robots.txt` reveals a disallowed path for the admin interface:

```text
User-agent: *
Disallow: /administrator-panel
```

![/robots.txt Disclosing Admin Path](./images/03-robots-txt-disallow.png)

---

## 3. Exploitation

Navigating directly to `/administrator-panel` loads the admin user management page without requiring authentication or admin privileges.

![Unprotected Administrator Panel](./images/04-administrator-panel.png)

### Verification

Clicking **Delete** next to `carlos` deletes the user and solves the lab.

![Lab Solved](./images/05-lab-solved.png)

---

## 4. Root Cause

- The `/administrator-panel` endpoint and its user-deletion actions do not enforce server-side authentication or role-based access control.
- Relying on `/robots.txt` `Disallow` directives only asks search crawlers not to index the path—it also advertises sensitive endpoints to attackers.

## 5. Remediation

- Enforce server-side authorization checks on all admin endpoints and actions (deny by default).
- Remove sensitive paths from `robots.txt` and rely on proper authentication/authorization instead of hiding links.

---

## Tools Used

`Browser`
