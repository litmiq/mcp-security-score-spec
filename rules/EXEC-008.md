# EXEC-008: new Function() compiles code

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | JavaScript, TypeScript |

Permanent link: https://litmiq.com/methodology/rules/EXEC-008/

## What it matches

The rule matches the text new Function( in JavaScript and TypeScript files.

```text
\bnew\s+Function\s*\(
```

## Why it matters

The constructor compiles its last argument as code. The new function runs in global scope with access to everything the process can reach. Developers often choose it because a linter blocks eval(), but untrusted text is just as dangerous here.

## Flagged

```js
export const compute = (formula, x) => new Function("x", "return " + formula)(x);
```

## Not flagged by this rule

```js
const FORMULAS = {
  double: (x) => x * 2,
  square: (x) => x * x,
};
export const compute = (name, x) => {
  if (!Object.hasOwn(FORMULAS, name)) throw new Error("unknown formula");
  return FORMULAS[name](x);
};
```

## When it is usually fine

Schema validators and template engines generate code from trusted definitions for speed. When the source is part of the project, the finding can be closed after a short review.

## Known limits

Calling Function() without new has the same effect and is not matched in v1.0. The vm module is not covered.

## How to review a finding

- Check whether any part of the compiled string can come from a request.
- Replace the compiled string with a table of named functions.
- If users need formulas, use an expression parser that does not generate JavaScript.

## References

- [CWE-95: Eval Injection](https://cwe.mitre.org/data/definitions/95.html)
- [OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10)
- Related: MCP05:2025 Command Injection and Execution
