# EXEC-004: subprocess with shell=True

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | Python |

Permanent link: https://litmiq.com/methodology/rules/EXEC-004/

## What it matches

The rule matches subprocess.run, call, check_call, check_output, Popen, getoutput and getstatusoutput when shell=True appears in the call on the same line.

```text
\bsubprocess\.(?:run|call|check_call|check_output|Popen|getoutput|getstatusoutput)\s*\([^)]*shell\s*=\s*True
```

## Why it matters

With shell=True Python passes the command to /bin/sh. A tool argument placed in that string can add commands of its own. Quoting by hand is easy to get wrong. An argument list avoids the question, because no shell reads the text.

## Flagged

```python
import subprocess

def grep(term):
    return subprocess.run("grep -r " + term, shell=True, capture_output=True)
```

## Not flagged by this rule

```python
import subprocess

def grep(term):
    # "--" stops a term such as "-f" from being read as an option
    return subprocess.run(["grep", "-r", "--", term, "."], capture_output=True, check=False)
```

## When it is usually fine

The command is a literal string with no variable in it, for example a build script that needs a pipe.

## Known limits

Calls that put shell=True on a later line are missed, since matching works line by line. asyncio.create_subprocess_shell is not covered in v1.0.

## How to review a finding

- Turn the string into a list and drop shell=True.
- If you need a pipe, connect two processes in Python instead.
- Where a shell is unavoidable, quote each value with shlex.quote().

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Python documentation: subprocess](https://docs.python.org/3/library/subprocess.html)
- Related: MCP05:2025 Command Injection and Execution
