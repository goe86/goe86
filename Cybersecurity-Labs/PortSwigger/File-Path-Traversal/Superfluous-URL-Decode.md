# PortSwigger Web Security Academy: File Path Traversal — Superfluous URL Decode

> A practical walkthrough of a deliberately vulnerable training lab demonstrating how inconsistent URL decoding can undermine path-traversal filters.

## Lab information

- **Platform:** PortSwigger Web Security Academy
- **Topic:** File path traversal
- **Lab:** File path traversal, traversal sequences stripped with superfluous URL-decode
- **Difficulty:** Practitioner
- **Reference:** [Official lab](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
- **Scope:** This walkthrough is intended only for the PortSwigger-provided lab environment or other systems for which you have explicit authorization.

## 1. Objective

The application serves product images through a URL parameter named `filename`. The lab demonstrates how a path-traversal defense can fail when it filters traversal characters or sequences before all URL decoding has finished.

The learning objective is to understand the order of URL decoding and input validation, then recognize why validation performed at the wrong stage can be bypassed.

## 2. Understand the encoding

A percent-encoded character uses the format `%HH`, where `HH` is the hexadecimal value of a byte.

For example:

| Representation | Meaning |
| --- | --- |
| `/` | Forward slash |
| `%2f` | URL-encoded forward slash |
| `%252f` | The percent sign in `%2f` is itself encoded |

The important distinction is that `%252f` becomes `%2f` after one URL-decoding pass. A second decoding pass turns it into `/`.

In other words:

```text
%252f  --decode once-->  %2f  --decode again-->  /
```

This is called **double URL encoding**.

## 3. Why the filter can be bypassed

A vulnerable processing sequence may look conceptually like this:

1. The application receives the encoded filename.
2. A filter checks the value and removes recognizable traversal sequences.
3. A later processing step performs another URL-decoding pass.
4. Characters that were hidden from the earlier filter become path separators.

The security issue is not URL encoding itself. The issue is validating one representation of the input and later using a different, decoded representation.

A secure application must canonicalize input consistently before validating it, and should avoid relying on fragile string-replacement filters.

## 4. Reproduce the issue in the lab

Use the browser and Burp Suite only with your own active PortSwigger lab instance.

### Step 1 — Open the lab

Launch the official lab from the link above and wait until PortSwigger confirms that the instance is active.

### Step 2 — Capture an image request

Browse the lab application and select a product image. In Burp Proxy, locate the request that retrieves the image. It will contain a parameter similar to:

```http
GET /image?filename=... HTTP/2
```

The parameter of interest is `filename`.

### Step 3 — Send the request to Repeater

In Burp Proxy, right-click the image request and choose **Send to Repeater**. Work on the request in Repeater so you can safely compare responses within the lab.

### Step 4 — Test the lab's double-encoded traversal sequence

In the lab's `filename` parameter, use the following lab payload:

```text
..%252f..%252f..%252fetc/passwd
```

The encoded separators are important. Each `%252f` becomes `%2f` after one decoding pass and `/` after a second pass.

### Step 5 — Send and inspect the response

Send the request and inspect the HTTP response in Repeater. In the intended lab environment, a successful traversal demonstrates that the server interpreted the decoded path outside the expected image directory.

Do not assume success from the request alone: verify the response and the lab's completion indicator.

## 5. Analyze the request

Consider this simplified parameter value:

```text
..%252f..%252f..%252fetc/passwd
```

After one decoding pass:

```text
..%2f..%2f..%2fetc/passwd
```

After a second decoding pass:

```text
../../../etc/passwd
```

The resulting path contains traversal components (`..`) separated by forward slashes. The lab is designed to show how a filter that checks the value before the final decoding step may fail to recognize the traversal sequence.

## 6. Root cause

The underlying weakness is inconsistent canonicalization and validation order.

Common contributing mistakes include:

- Validating encoded input and then decoding it again later.
- Applying string replacement to block known traversal patterns.
- Allowing multiple components to decode the same input independently.
- Constructing filesystem paths directly from user-controlled input.
- Checking for suspicious substrings instead of enforcing an approved base directory.

## 7. Defensive recommendations

Developers should:

1. **Canonicalize once:** Decode and normalize input using a consistent, well-defined process before validation.
2. **Avoid repeated decoding:** Ensure downstream components do not decode the same value again unexpectedly.
3. **Use allowlists:** Prefer mapping an approved identifier to a known file rather than accepting arbitrary filesystem paths.
4. **Constrain file access:** Resolve the final path and verify that it remains inside the intended directory.
5. **Use safe filesystem APIs:** Where available, use APIs that safely resolve paths relative to a trusted directory.
6. **Apply least privilege:** Run the application with only the filesystem permissions it requires.
7. **Test normalization edge cases:** Include encoded separators, repeated encoding, alternate separators, and platform-specific path behavior in security tests.

A string-prefix check alone is not sufficient for path containment. The application should compare normalized, resolved paths using filesystem-aware logic.

## 8. Key takeaways

- `%252f` can become `/` after two URL-decoding passes.
- Input validation must happen after consistent canonicalization.
- Filters based only on string replacement are fragile.
- The safest design is to avoid accepting arbitrary paths and to enforce filesystem boundaries.
- Always test security behavior in an authorized environment.

## 9. Further reading

- [PortSwigger: Path traversal](https://portswigger.net/web-security/file-path-traversal)
- [PortSwigger: File path traversal lab — superfluous URL decode](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)

---

*Notes are provided for educational purposes. Perform testing only against systems you own or have explicit permission to assess.*
