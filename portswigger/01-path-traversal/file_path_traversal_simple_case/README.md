# File path traversal, simple case

**Platform:** PortSwigger Web Security Academy
**Topic:** Path Traversal
**Difficulty:** Apprentice
**Date:** 2026-12-22

## Overview

The target shopping application loads product images using a `filename` query parameter without any path traversal defenses. By replacing the image filename with a relative traversal payload (`../../../etc/passwd`), we can read `/etc/passwd` from the underlying Linux server and solve the lab.

## Target & Recon

- **Endpoint:** `GET /image?filename=<file>`
- **Parameter / Vector:** `filename` query parameter
- **Observation:** Inspecting any product image on the home page reveals an `<img>` tag loading images via `/image?filename=71.jpg`.

![Lab Landing Page](./images/01-lab-page.png)

![Inspecting Image HTML Snippet](./images/02-inspect-image-url.png)

## Exploitation

1. Capture the image request (`GET /image?filename=71.jpg`) in **Burp Proxy**.

![Burp Proxy Intercept](./images/03-burp-proxy-intercept.png)

2. Send the request to **Burp Repeater** (`Ctrl + R`).

![Burp Repeater Initial Request](./images/04-burp-repeater-request.png)

3. Modify the `filename` parameter to traverse up to the filesystem root and read `/etc/passwd`:

```http
GET /image?filename=../../../etc/passwd HTTP/2
```

4. Send the request. The server returns `200 OK` with the contents of `/etc/passwd` in the response body, solving the lab.

![Burp Repeater Response with /etc/passwd](./images/05-burp-repeater-etc-passwd.png)

**Key payload:**

```text
../../../etc/passwd
```

## Root Cause

- The application appends the user-controlled `filename` parameter directly to a base image directory and passes it to a filesystem read API without validating or canonicalizing the resulting path.

## Remediation

- Avoid passing user-supplied filenames directly to filesystem APIs (use indirect references/IDs mapped server-side).
- If direct filenames are required, canonicalize the full path and verify that it resolves within the intended base directory before serving the file.
