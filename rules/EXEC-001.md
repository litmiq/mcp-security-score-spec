# EXEC-001: Shell command built from a dynamic value

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | JavaScript, TypeScript |

Permanent link: https://litmiq.com/methodology/rules/EXEC-001/

## What it matches

The rule matches exec() or execSync() in JavaScript and TypeScript when the first argument is a template string with an interpolated value, or a quoted string joined to something with a plus sign.

```text
\b(?:exec|execSync)\s*\(\s*(?:`[^`]*\$\{|[\"'][^\"']*[\"']\s*\+)
```

## Why it matters

Both functions hand the whole string to a shell. If any part of it comes from a tool argument, characters such as a semicolon, a backtick or $( ) end the intended command and start another one. In an MCP server the argument is chosen by a model, and the model may be following text it read on a web page or in a ticket.

## Flagged

```js
import { execSync } from "node:child_process";
export const log = (ref) => execSync(`git log ${ref}`).toString();
```

## Not flagged by this rule

```js
import { execFileSync } from "node:child_process";
export const log = (ref) => {
  if (!/^[\w.\/][\w.\/-]{0,99}$/.test(ref)) throw new Error("invalid ref");
  return execFileSync("git", ["log", ref]).toString();
};
```

## When it is usually fine

The interpolated value is a constant defined in the project, or a number that was parsed and range-checked just above. The rule cannot follow the value back to its source, so it still reports the line.

## Known limits

Commands assembled in an earlier variable and passed as exec(cmd) do not match this pattern. EXEC-002 still records that the file can start processes.

## How to review a finding

- Trace the interpolated value back to where it enters the program.
- Replace the call with execFile() or spawn() and an argument array.
- Reject values that start with a dash, so an argument cannot turn into a command-line option.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Node.js documentation: child_process](https://nodejs.org/api/child_process.html)
- [MCP specification 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- Related: MCP05:2025 Command Injection and Execution
