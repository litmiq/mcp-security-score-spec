# EXEC-006: os.system() or os.popen()

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | Python |

Permanent link: https://litmiq.com/methodology/rules/EXEC-006/

## What it matches

The rule matches any call to os.system() or os.popen().

```text
\bos\.(?:system|popen)\s*\(
```

## Why it matters

Unlike subprocess, these functions have no safe mode. They take one string and a shell reads it. If a tool argument is part of the string, the person or page that influenced the argument also influences the command. os.system() also hides errors, because it returns an exit status that is easy to ignore.

## Flagged

```python
import os

def ping(host):
    os.system("ping -c 1 " + host)
```

## Not flagged by this rule

```python
import ipaddress
import subprocess

def ping(host):
    addr = str(ipaddress.ip_address(host))  # raises on anything else
    return subprocess.run(["ping", "-c", "1", addr], timeout=10, check=False)
```

## When it is usually fine

The string is a constant, such as os.system("clear") in a terminal program.

## Known limits

The rule cannot tell a constant string from a dynamic one. Both are reported at the same severity.

## How to review a finding

- Replace the call with subprocess.run() and a list.
- Validate the value with a parser that knows its type, such as ipaddress.
- Check the return code.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Python documentation: subprocess](https://docs.python.org/3/library/subprocess.html)
- Related: MCP05:2025 Command Injection and Execution
