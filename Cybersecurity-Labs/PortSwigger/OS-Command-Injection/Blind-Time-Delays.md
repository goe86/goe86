# Blind OS Command Injection with Time Delays

## Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | OS command injection |
| Classification | CWE-78 |
| Environment | Authorized training lab |
| Tools | Burp Suite Repeater |

## Objective

Understand how unsafe handling of user input can allow operating-system command execution, and how response latency can reveal behavior even when command output is not returned.

## Application analysis

The feedback form submits a URL-encoded POST request to `/feedback/submit`. Its fields include `csrf`, `name`, `email`, `subject`, and `message`. The normal response is HTTP 200 with an empty JSON object (`{}`). Session credentials and CSRF tokens have been omitted from this write-up.

## Investigation and findings

1. Capture a normal feedback submission and establish a response-time baseline.
2. Observe that the response does not expose command output.
3. The initial investigation of the message field produced no observed delay.
4. The documented lab identifies the email field as the vulnerable input. A controlled timing comparison demonstrates the underlying weakness.
5. Compare repeated measurements to distinguish application behavior from ordinary network latency.

The learner reported a positive outcome after reviewing the documented solution; exact timing measurements and independent verification were not available.

## Root cause

Untrusted input is incorporated into an operating-system command without adequate separation between data and executable instructions. A blind vulnerability can expose a timing side channel even when output is suppressed.

## Security impact

Depending on the application's privileges and environment, command injection may compromise confidentiality, integrity, and availability.

## Remediation

- Avoid shell invocation when native application APIs can perform the task.
- Use structured argument passing without shell interpretation where subprocesses are unavoidable.
- Validate input against strict expected formats.
- Run services with least privilege and appropriate isolation.
- Add regression tests, monitoring, and alerting for unexpected process execution.

## References

- [PortSwigger: Blind OS command injection with time delays](https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays)
- [MITRE CWE-78](https://cwe.mitre.org/data/definitions/78.html)

## Ethical scope

This write-up documents an intentionally vulnerable training environment for educational and defensive purposes. Testing must remain within explicitly authorized systems.
