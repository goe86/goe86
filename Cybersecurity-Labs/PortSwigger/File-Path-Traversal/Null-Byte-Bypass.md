# File Path Traversal: Validation of File Extension with Null Byte Bypass

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Path Traversal  
> **Difficulty:** Practitioner lab  
> **Status:** Walkthrough  
> **Lab URL:** https://0a10003d04c69f1e813fcfe1004b004b.web-security-academy.net/  
> **Official reference:** https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass

## 1. Overview

This lab demonstrates a **path traversal vulnerability** in the way an application serves product images.

The application checks that a supplied filename ends with an expected image extension. However, the validation can be bypassed by appending a **null byte** followed by the expected extension.

The objective is to retrieve the contents of the Linux file:

`/etc/passwd`

This file contains account information used by Linux systems.

## 2. Understanding the vulnerability

### What is path traversal?

Path traversal (also called directory traversal) occurs when an application uses user-controlled input to construct a file path without properly restricting where that path can point.

A common path traversal sequence is:

- `../` — move one directory level up.
- `../../` — move up two directory levels.
- Repeating the sequence may reach a location outside the intended directory.

If an application accepts an unsafe path, an attacker may be able to access files outside the directory intended for images.

### What is a null byte?

A null byte is a byte with the value `0x00`. It is commonly represented in URL-encoded form as `%00`.

Historically, some software components treated a null byte as a string terminator. In vulnerable legacy environments, this could cause different components to interpret the same filename differently.

For this lab:

- The filename validation checks for the expected `.png` extension.
- The supplied value includes `%00.png`.
- In the vulnerable environment, the null byte can cause the file-handling operation to treat the path as ending before the extension.

**Important:** Null-byte truncation is a legacy behavior and is not universally supported by modern runtimes or file APIs. The lab intentionally reproduces a vulnerable scenario.

## 3. Step-by-step lab walkthrough

### Step 1 — Open the lab

Launch the lab in your browser and confirm that the product catalog loads.

### Step 2 — Intercept a product-image request

1. Open Burp Suite.
2. Configure your browser to use Burp Proxy.
3. Visit a product page or load the product catalog.
4. In **Proxy → HTTP history**, locate a request that retrieves a product image.

The request should contain a filename parameter, similar to:

```http
GET /image?filename=product.png HTTP/2
Host: <lab-host>
```

The exact original filename may differ.

### Step 3 — Send the request to Repeater

Right-click the image request and select **Send to Repeater**. Open the Repeater tab so that you can safely modify and resend the request within the authorized lab.

### Step 4 — Modify the filename parameter

Replace the current filename value with the lab's payload:

```text
../../../etc/passwd%00.png
```

The resulting request will look similar to:

```http
GET /image?filename=../../../etc/passwd%00.png HTTP/2
Host: <lab-host>
```

Keep the request path, host, and other required headers from the original intercepted request.

### Step 5 — Send the request and inspect the response

Click **Send** in Repeater.

If the vulnerable behavior is present, the response body will contain the contents of `/etc/passwd` instead of image data. PortSwigger should then mark the lab as solved.

## 4. Payload breakdown

| Payload component | Purpose |
|---|---|
| `../../../` | Attempts to move up three directory levels |
| `/etc/passwd` | Specifies the target Linux file |
| `%00` | Encoded null byte |
| `.png` | Adds the extension expected by the application's validation |

The key issue is the mismatch between filename validation and the way the vulnerable file-handling layer interprets the null byte.

## 5. Root cause

The application relies on a filename-extension check that does not safely account for how the underlying file-handling component interprets the supplied value.

The validation and file access operation therefore do not enforce the same effective filename. This allows the extension check to be bypassed in the lab's legacy-style environment.

## 6. Security impact

A path traversal flaw can expose sensitive files outside an application's intended content directory. Depending on the server's permissions and the files accessible to the application, the impact may include:

- Disclosure of operating-system or application configuration.
- Exposure of credentials, secrets, or internal data stored in readable files.
- Information disclosure that helps an attacker understand the server environment.

The actual impact depends on the application's privileges, filesystem layout, and deployment configuration.

## 7. Mitigation and secure development

Developers should not rely on a filename-extension check as the primary path traversal defense.

Recommended controls include:

1. **Use server-side identifiers:** Map an opaque image ID to a known file rather than accepting arbitrary filesystem paths.
2. **Canonicalize and constrain paths:** Resolve the final path and verify that it remains inside the intended directory.
3. **Reject invalid input:** Reject null bytes and unexpected path separators or traversal sequences where they are not required.
4. **Use allowlists:** Accept only known file identifiers or strictly validated filenames.
5. **Use safe file APIs:** Avoid legacy APIs or inconsistent string handling that can interpret filenames differently.
6. **Apply least privilege:** Ensure the application process can read only the files it actually needs.
7. **Test validation and file access together:** Verify that the exact path opened by the application is the path that was validated.

## 8. Key takeaways

- Path traversal abuses unsafe construction of filesystem paths from user input.
- The `../` sequence can navigate to parent directories.
- A null byte is represented as `%00` in URL encoding.
- Legacy null-byte handling can create a mismatch between validation and file access.
- Extension validation alone does not prevent path traversal.
- Canonical path validation, strict file mapping, and least-privilege permissions provide stronger protection.

## 9. Lab summary

| Item | Value |
|---|---|
| Vulnerability | Path Traversal |
| Bypass technique | Null Byte Injection |
| Parameter | `filename` |
| Target file | `/etc/passwd` |
| Tool | Burp Suite — Repeater |
| Payload | `../../../etc/passwd%00.png` |
| Root cause | Inconsistent filename validation and file-path interpretation |

---

**Reference:** [PortSwigger Web Security Academy — File path traversal, validation of file extension with null byte bypass](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)

**Disclaimer:** This walkthrough is for educational use in the intentionally vulnerable PortSwigger Web Security Academy lab. Only test systems you own or have explicit permission to assess.
