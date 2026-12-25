# EXEC-003: spawn() with shell: true

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | JavaScript, TypeScript |

Permanent link: https://litmiq.com/methodology/rules/EXEC-003/

## What it matches

The rule matches spawn() or spawnSync() when shell: true appears inside the same call on the same line.

```text
\bspawn(?:Sync)?\s*\([^)]*shell\s*:\s*true
```

## Why it matters

spawn() is safer than exec() because each argument reaches the program unchanged. Setting shell to true undoes that. Node.js joins the arguments into one string and gives it to a shell, so an argument that contains shell syntax is interpreted.

## Flagged

```js
import { spawn } from "node:child_process";
export const install = (pkg) => spawn("npm", ["install", pkg], { shell: true });
```

## Not flagged by this rule

```js
import { spawn } from "node:child_process";
const npm = process.platform === "win32" ? "npm.cmd" : "npm";
export const install = (pkg) => {
  if (!/^(@[a-z0-9-]+\/)?[a-z0-9][a-z0-9._-]*$/.test(pkg)) throw new Error("invalid package name");
  return spawn(npm, ["install", "--ignore-scripts", pkg]);
};
```

## When it is usually fine

Every argument is a constant. The option is sometimes set only to make .cmd files start on Windows, and a fixed command with fixed arguments carries little risk.

## Known limits

A call whose options object is defined elsewhere, or spread over several lines, is not matched.

## How to review a finding

- Remove shell: true and run the tests on Windows as well.
- If a shell is required, check every argument against an allowlist.
- Look for the same option in execFile() calls, which this rule does not cover.

## References

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [Node.js documentation: child_process](https://nodejs.org/api/child_process.html)
- Related: MCP05:2025 Command Injection and Execution
