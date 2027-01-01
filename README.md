> **Canonical short-named repository:** The versioned open standard (CC-BY-4.0 text + Apache-2.0 reference code) is also published at **[github.com/litmiq/mcp-score](https://github.com/litmiq/mcp-score)** (MCP-Score v1.0).

# Litmiq MCP Security Score

An open, versioned method for grading the source code of MCP servers and AI agents from A+ to F.

**Current version: 1.0** (December 25, 2026). Web edition with one page per rule: https://litmiq.com/methodology/

- [SPEC.md](SPEC.md): scope, scoring, grade bands, limits and the dispute process
- [rules/](rules): all 27 rules with pattern, reason, example, fix and known limits
- [rules.json](rules.json): the same rules as data
- [CHANGELOG.md](CHANGELOG.md)

A grade is a static review signal. It is not a certification, an audit, an endorsement or proof that a project is safe or can be exploited. Paying Litmiq never changes a grade.

## Grades

| Grade | Score |
| --- | --- |
| A+ | 95 to 100 |
| A | 88 to 94 |
| B | 78 to 87 |
| C | 65 to 77 |
| D | 50 to 64 |
| F | 0 to 49 |

A repository starts at 100. The first finding of a rule deducts its weight (critical 20, high 10, medium 4, low 1), further findings deduct a quarter of it, and there is a cap per rule and per category.

## Rules

| ID | Pattern | Severity | OWASP MCP Top 10 |
| --- | --- | --- | --- |
| [EXEC-001](rules/EXEC-001.md) | Shell command built from a dynamic value | high | MCP05 |
| [EXEC-002](rules/EXEC-002.md) | child_process import | medium | MCP05 |
| [EXEC-003](rules/EXEC-003.md) | spawn() with shell: true | high | MCP05 |
| [EXEC-004](rules/EXEC-004.md) | subprocess with shell=True | high | MCP05 |
| [EXEC-005](rules/EXEC-005.md) | subprocess import | medium | MCP05 |
| [EXEC-006](rules/EXEC-006.md) | os.system() or os.popen() | high | MCP05 |
| [EXEC-007](rules/EXEC-007.md) | eval() on a dynamic expression | high | MCP05 |
| [EXEC-008](rules/EXEC-008.md) | new Function() compiles code | high | MCP05 |
| [EXEC-009](rules/EXEC-009.md) | Python exec() on a dynamic string | medium | MCP05 |
| [EXEC-010](rules/EXEC-010.md) | Go exec.Command with a shell or a variable program | high | MCP05 |
| [PI-001](rules/PI-001.md) | Dynamic value inside a system prompt | medium | MCP06 |
| [PI-002](rules/PI-002.md) | Tool description built at runtime | medium | MCP03 |
| [PI-003](rules/PI-003.md) | Tool registered from a runtime variable | medium | MCP03 |
| [SEC-001](rules/SEC-001.md) | Hardcoded API key or token | critical | MCP01 |
| [SEC-002](rules/SEC-002.md) | Whole environment logged or serialized | high | MCP01 |
| [SEC-003](rules/SEC-003.md) | Full environment passed to a child process | medium | MCP01 |
| [SEC-004](rules/SEC-004.md) | Possible secret in a key, token or password field | medium | MCP01 |
| [ACC-001](rules/ACC-001.md) | File path taken from tool input (JavaScript) | medium | MCP02 |
| [ACC-002](rules/ACC-002.md) | open() with a variable path (Python) | medium | MCP02 |
| [ACC-003](rules/ACC-003.md) | Outbound request to a caller-supplied URL | medium | MCP02 |
| [ACC-004](rules/ACC-004.md) | Service bound to 0.0.0.0 | high | MCP07 |
| [ACC-005](rules/ACC-005.md) | CORS open to any origin | medium | MCP07 |
| [ACC-006](rules/ACC-006.md) | HTTP transport with no authentication found | high | MCP07 |
| [MOD-001](rules/MOD-001.md) | Older model name fixed in code | low | None |
| [GOV-001](rules/GOV-001.md) | No security policy (SECURITY.md) | low | MCP04 |
| [GOV-002](rules/GOV-002.md) | No license detected | low | MCP04 |
| [GOV-003](rules/GOV-003.md) | MCP SDK version not pinned | medium | MCP04 |

## Use it

- Scan a public repository in the browser: https://litmiq.com/
- Run the reference scanner on pull requests: [Litmiq GitHub Action](https://github.com/marketplace/actions/litmiq-agent-mcp-security-scan)
- Read published grades as JSON:

```sh
curl https://litmiq.com/api/v1/index.json
```

The [grades API documentation](https://litmiq.com/developers/) lists the endpoints and the attribution terms.

## Suggest a change or dispute a finding

Open an [issue](https://github.com/litmiq/mcp-security-score-spec/issues/new/choose). For a wrong finding, name the repository, the rule ID, the file and line, and the reason. Do not post undisclosed vulnerabilities or live keys in an issue. You can also write to hello@litmiq.com.

A pull request for a rule should contain one example that must be flagged and one that must not.

## License

The text and data in this repository are licensed under [CC BY 4.0](LICENSE). Credit "Litmiq" and link to https://litmiq.com/methodology/. The license does not cover the Litmiq name and logo. If you change rules or weights, please give your version another name.
