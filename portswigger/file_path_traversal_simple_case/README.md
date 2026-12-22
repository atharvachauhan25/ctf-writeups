# File path traversal, simple case — PortSwigger Writeup

**Platform:** PortSwigger Web Security Academy  
**Category:** Path Traversal  
**Difficulty:** Apprentice  
**Date:** 2026-12-22

## Overview

A simple path traversal lab on a shopping web application where product images are fetched via a `filename` query parameter without any path validation. Manipulating the `filename` parameter allows reading arbitrary files on the server.

**Final result:** Arbitrary file read (`/etc/passwd`) via `GET /image?filename=../../../etc/passwd`.

![Lab Landing Page](./images/01-lab-page.png)

---

## 1. Reconnaissance

Browsing the lab landing page shows a standard e-commerce storefront with product thumbnails. Inspecting any product image in browser DevTools reveals how images are loaded:

```html
<img src="/image?filename=71.jpg">
```

![Inspecting Image HTML Snippet](./images/02-inspect-image-url.png)

---

## 2. Enumeration

The image endpoint accepts a `filename` query parameter:

```
https://0a9100d7033cada5817fc06a00f40084.web-security-academy.net/image?filename=71.jpg
```

Capturing the request in **Burp Proxy** confirms a straightforward `GET /image?filename=71.jpg` request with no additional tokens or signatures protecting the parameter.

![Burp Proxy Intercept](./images/03-burp-proxy-intercept.png)

---

## 3. Exploitation

1. Forward the captured request from **Burp Proxy** to **Burp Repeater** (`Ctrl + R`).

![Burp Repeater Initial Request](./images/04-burp-repeater-request.png)

2. Replace `filename=71.jpg` with a relative path traversal payload targeting `/etc/passwd`:

```http
GET /image?filename=../../../etc/passwd HTTP/2
```

### Verification

Sending the modified request returns `HTTP/2 200 OK` with the contents of `/etc/passwd` in the response body, solving the lab.

![Burp Repeater Response with /etc/passwd](./images/05-burp-repeater-etc-passwd.png)

---

## 4. Root Cause

- The backend appends the user-supplied `filename` parameter directly to a base image directory and passes it to a filesystem read API.
- No input validation, allowlisting, or path canonicalization check is performed to ensure the resolved path stays within the intended directory.

## 5. Remediation

- Avoid passing user-supplied input directly to filesystem APIs (map opaque IDs to filenames server-side instead).
- If user input must reference files, canonicalize the full resolved path and verify it starts with the expected base directory before reading.

---

## Tools Used

`Burp Suite`, `Browser DevTools`
