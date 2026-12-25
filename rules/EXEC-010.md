# EXEC-010: Go exec.Command with a shell or a variable program

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | Go |

Permanent link: https://litmiq.com/methodology/rules/EXEC-010/

## What it matches

The rule matches exec.Command() in Go when the first argument is a variable, or when it is sh, bash, zsh, cmd or powershell followed by -c.

```text
exec\.Command\(\s*\"(?:sh|bash|zsh|cmd|powershell)\"\s*,\s*\"-c\"|exec\.Command\(\s*[a-zA-Z_]
```

## Why it matters

Go's os/exec package does not use a shell unless you ask for one, which prevents most injection. Two patterns give that up. Running sh -c brings the shell back. Taking the program name from a variable lets configuration or input decide what runs.

## Flagged

```go
package main

import "os/exec"

func run(cmd string) ([]byte, error) {
	return exec.Command("sh", "-c", cmd).Output()
}
```

## Not flagged by this rule

```go
package main

import "os/exec"

func gitLog(ref string) ([]byte, error) {
	// "--end-of-options" keeps ref from being read as a flag
	return exec.Command("git", "log", "--end-of-options", ref).Output()
}
```

## When it is usually fine

The variable holds the result of exec.LookPath() for a fixed name, or a path the operator sets in a configuration file.

## Known limits

exec.CommandContext is not matched in v1.0, although it deserves the same review.

## How to review a finding

- Check where the variable gets its value.
- Use a fixed program name and separate arguments.
- Review exec.CommandContext calls by hand.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Go documentation: os/exec](https://pkg.go.dev/os/exec)
- Related: MCP05:2025 Command Injection and Execution
