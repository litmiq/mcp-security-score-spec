# EXEC-009: Python exec() on a dynamic string

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| medium | 4 | 12 | Command and code execution | Python |

Permanent link: https://litmiq.com/methodology/rules/EXEC-009/

## What it matches

The rule matches the Python built-in exec() when its argument is anything other than a plain quoted string. Method calls such as cursor.exec() are excluded.

```text
(?<![\w.])exec\s*\(\s*(?![\"'][^\"']*[\"']\s*\))
```

## Why it matters

Agents that write and run Python are useful, and exec() is the shortest way to build one. It is also the least isolated way. The generated code shares memory, files and environment variables with the server, so a prompt injection can read every secret the process holds.

## Flagged

```python
def run_python(code):
    scope = {}
    exec(code, scope)
    return scope.get("result")
```

## Not flagged by this rule

```python
import subprocess

def run_python(code):
    # Runs in a container with no network, no mounted files and a time limit
    return subprocess.run(
        ["docker", "run", "--rm", "-i", "--network=none", "--read-only", "--memory=256m", "python:3.13-slim", "python", "-"],
        input=code, text=True, capture_output=True, timeout=30, check=False)
```

## When it is usually fine

The whole process already runs inside a disposable sandbox. Static analysis cannot see that, so say it in the README and the review goes faster.

## Known limits

The severity is medium, because this scanner cannot see where the process runs. In a server on a laptop the practical risk is higher than the label suggests.

## How to review a finding

- Find out who writes the string: the project, the user or a model.
- Move execution to a container or a separate sandbox service.
- Remove secrets from the environment of the process that runs the code.

## References

- [CWE-95: Eval Injection](https://cwe.mitre.org/data/definitions/95.html)
- [MCP documentation: Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- Related: MCP05:2025 Command Injection and Execution
