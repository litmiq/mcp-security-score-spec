# EXEC-002: child_process import

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| medium | 4 | 12 | Command and code execution | JavaScript, TypeScript |

Permanent link: https://litmiq.com/methodology/rules/EXEC-002/

## What it matches

The rule matches an import or require of child_process, with or without the node: prefix.

```text
(?:require\(\s*[\"'](?:node:)?child_process[\"']\s*\)|from\s+[\"'](?:node:)?child_process[\"'])
```

## Why it matters

Many good MCP servers run other programs. That is often the whole point of the tool. It also means that a mistake in argument handling has a larger effect, because the server runs with the permissions of the person who started it. The finding tells a reviewer where to look first.

## Flagged

```js
import { spawn } from "node:child_process";
export const run = (cmd) => spawn(cmd, []);
```

## Not flagged by this rule

```js
import { simpleGit } from "simple-git";
// A library with a narrow API replaces direct process control.
export const status = () => simpleGit().status();
```

## When it is usually fine

Program names are fixed strings, arguments go in an array and tool input is validated before it is used. A server with a clear reason to start processes can keep the import and accept the small deduction.

## Known limits

A dependency that starts processes on the server's behalf is invisible to this rule, because only the repository's own files are read.

## How to review a finding

- List every call that uses the import.
- Confirm that the program name is a constant in each one.
- Confirm that no call sets shell to true. EXEC-003 covers that case.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Node.js documentation: child_process](https://nodejs.org/api/child_process.html)
- [MCP documentation: Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- Related: MCP05:2025 Command Injection and Execution
