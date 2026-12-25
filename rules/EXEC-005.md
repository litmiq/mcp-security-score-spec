# EXEC-005: subprocess import

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| medium | 4 | 12 | Command and code execution | Python |

Permanent link: https://litmiq.com/methodology/rules/EXEC-005/

## What it matches

The rule matches a line that starts with import subprocess or from subprocess import.

```text
^\s*(?:import\s+subprocess|from\s+subprocess\s+import)
```

## Why it matters

The import by itself is not a flaw. It tells a reviewer that this process can start others, which matters when a language model picks the inputs. For most servers a reader can settle the finding in a few minutes by looking at each call.

## Flagged

```python
import subprocess

def run(cmd):
    return subprocess.run(cmd)
```

## Not flagged by this rule

```python
from pathlib import Path

def list_files(root):
    # The standard library does the job, so no process is started
    return [p.name for p in Path(root).iterdir()]
```

## When it is usually fine

Each call passes a list whose first item is a constant, sets a timeout and leaves the shell off.

## Known limits

The rule does not see os.exec* functions, pty or third-party wrappers such as sh and plumbum.

## How to review a finding

- Find each call and check that the program name is fixed.
- Add a timeout so that a hung command cannot block the server.
- Check whether a standard library function can replace the call.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Python documentation: subprocess](https://docs.python.org/3/library/subprocess.html)
- [MCP documentation: Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- Related: MCP05:2025 Command Injection and Execution
