# File Path Traversal: Validation of Start of Path

## Lab overview

- **Platform:** PortSwigger Web Security Academy
- **Topic:** File path traversal (directory traversal)
- **Difficulty:** Practitioner
- **Objective:** Retrieve the contents of `/etc/passwd` by exploiting a weak path-prefix validation check.
- **Status:** Solved in the supplied lab environment

## 1. Vulnerability explained

The application displays product images using a request parameter named `filename`. The server expects image paths to be located under:

```text
/var/www/images/
```

A naive validation check may confirm that the supplied string starts with this directory. That check is insufficient: a path can begin with the approved prefix and then contain parent-directory references (`..`) that navigate outside it.

This is a **path traversal** vulnerability. It occurs when an application uses user-controlled path data to access files without reliably restricting the final resolved path to an intended directory.

## 2. Why prefix validation fails

An ordinary image path might look like:

```text
/var/www/images/product.jpg
```

It begins with the expected directory. However, this value also begins with the same prefix:

```text
/var/www/images/../../../etc/passwd
```

The string-prefix check can accept it, but the filesystem resolves each `..` as “move to the parent directory”.

Conceptually, resolution proceeds as follows:

1. Start at `/var/www/images/`.
2. First `..` moves to `/var/www/`.
3. Second `..` moves to `/var/`.
4. Third `..` moves to `/`.
5. Append `etc/passwd`.

The final resolved path is `/etc/passwd`, outside the intended images directory.

## 3. Step-by-step lab solution

Use Burp Suite to inspect the image request in the authorized PortSwigger lab:

1. Open the lab and browse the product listing.
2. Intercept a request that retrieves a product image.
3. Send the request to Repeater so it can be modified and resent.
4. Locate the `filename` parameter in the request.
5. Replace its value with the following lab payload:

   ```text
   /var/www/images/../../../etc/passwd
   ```

6. Send the modified request.
7. Inspect the response. The lab is solved when the response contains the contents of `/etc/passwd`.

The important detail is that the payload **still starts with** `/var/www/images/`, satisfying the weak prefix check, while directory traversal changes the final destination.

## 4. Request example

The relevant part of the request will resemble:

```http
GET /image?filename=/var/www/images/../../../etc/passwd HTTP/2
Host: <lab-host>
```

The host above is a placeholder. Use only the host assigned to your own active lab session.

## 5. What this teaches

- A string beginning with an approved directory is not necessarily confined to that directory.
- Validation must account for the canonical, resolved filesystem path.
- The application should not trust a client-supplied filesystem path.
- File access should be restricted to the intended directory and to files the application is designed to expose.

## 6. Remediation and secure design

For developers, robust defenses include:

1. **Avoid accepting raw filesystem paths.** Prefer an opaque image identifier that the server maps to a known file.
2. **Canonicalize before checking.** Resolve the candidate path to its canonical filesystem path, including parent-directory references and symbolic links where relevant.
3. **Enforce directory containment.** Verify that the resolved path is inside the intended image directory using a path-aware containment check, not a simple string-prefix comparison. Account for path separators and platform-specific behavior.
4. **Use an allowlist.** Restrict access to expected image names, file types, and application-owned records.
5. **Apply least privilege.** The application process should have only the filesystem permissions it needs.
6. **Handle errors safely.** Do not expose absolute server paths or filesystem details in error responses.

A conceptual secure flow is:

```text
User supplies image ID
        |
        v
Validate ID against allowlist
        |
        v
Map ID to a server-controlled file
        |
        v
Resolve canonical path
        |
        v
Confirm path remains inside image directory
        |
        v
Read and return the permitted file
```

The exact implementation depends on the language and operating system. A containment check should compare path components or use a well-tested filesystem API rather than relying on a textual prefix.

## 7. Key takeaway

**Never treat a path-prefix check as proof that a file is contained inside a directory.** Validate the canonical destination and enforce directory containment before opening the file.

## References

- [PortSwigger Web Security Academy — File path traversal, validation of start of path](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)
- [PortSwigger — Directory traversal](https://portswigger.net/web-security/file-path-traversal)

---

*For authorized security education and testing in the PortSwigger Web Security Academy lab environment.*
