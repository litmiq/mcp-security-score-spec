# EXEC-007: eval() on a dynamic expression

| Severity | Weight | Cap | Category | Applies to |
| --- | --- | --- | --- | --- |
| high | 10 | 25 | Command and code execution | JavaScript, TypeScript, Python, Go |

Permanent link: https://litmiq.com/methodology/rules/EXEC-007/

## What it matches

The rule matches eval() in any supported language unless the argument is a plain quoted string. Method calls such as model.eval() are excluded, because machine learning libraries use that name for something else.

```text
(?<![\w.])eval\s*\(\s*(?![\"'`][^\"'`]*[\"'`]\s*\))
```

## Why it matters

eval() turns text into running code. If the text is model output, a web response or a tool argument, whoever shaped the text can run code with the permissions of the server. Calculator tools are a common place to find it.

## Flagged

```python
def calculate(expression):
    return eval(expression)
```

## Not flagged by this rule

```python
import ast
import operator

OPS = {ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul, ast.Div: operator.truediv}

def calculate(text):
    def walk(node):
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS:
            return OPS[type(node.op)](walk(node.left), walk(node.right))
        raise ValueError("unsupported expression")
    return walk(ast.parse(text, mode="eval").body)
```

## When it is usually fine

The text is created by the project itself, for example in a template compiler that never sees outside input.

## Known limits

Passing empty globals to eval() in Python does not make it safe, and the rule reports it either way. Indirect use, such as an alias for eval, is missed.

## How to review a finding

- Find out where the evaluated text comes from.
- Use JSON.parse or ast.literal_eval when the text is data.
- Use a parser with an explicit list of allowed operations when the text is an expression.

## References

- [CWE-95: Eval Injection](https://cwe.mitre.org/data/definitions/95.html)
- [Python documentation: ast.literal_eval](https://docs.python.org/3/library/ast.html)
- Related: MCP05:2025 Command Injection and Execution
