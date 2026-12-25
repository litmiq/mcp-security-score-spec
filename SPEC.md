# Litmiq MCP Security Score v1.0

Published December 25, 2026. Implemented by Litmiq scanner 1.1.1. Web edition: https://litmiq.com/methodology/

## Summary

The Litmiq MCP Security Score is an open method for grading the source code of MCP servers and AI agents. A repository starts at 100 points and loses points for patterns that deserve a security review. The result is a score from 0 to 100 and a grade from A+ to F. Anyone can read the rules, run the scanner and check a result.

**A grade is a static review signal.** It is not a certification, an audit, an endorsement or proof that a repository is safe or can be exploited. **Paying Litmiq never changes a grade.** Litmiq sells CI and private repository plans, and customers are scored by the same rules as everybody else.

## What is scanned

- **Languages:** JavaScript, TypeScript, Python and Go.

- **Security Index and web scanner:** up to 12 files from the default branch. Up to three package manifests come first. The rest is source code, starting with files that have "mcp" in the path and names such as server, index, main or tools. Test files are left out.

- **GitHub Action and command line:** every supported source file in the folder up to 400 KB, including tests. A full scan can find more than the web scan, so the two scores can differ.

- **Skipped folders:** node_modules, dist, build, vendor and similar generated or third-party code.

- **Repository facts:** whether a security policy and a license exist.

The scanner reads text. It never runs the code, never contacts a project's servers and never tests a credential.

## How the score is calculated

1. Each rule is checked line by line. Comment lines are skipped. One rule counts once per line.
2. The most severe finding of a rule deducts its full weight. Every further finding of the same rule deducts a quarter of its weight.
3. The deduction for one rule stops at the cap for its severity.
4. The deductions of all rules in a category are added and stop at 45 points.
5. The score is 100 minus the deductions of all categories, rounded to a whole number and never below 0.

| Severity | First finding | Each further finding | Cap per rule |
| --- | --- | --- | --- |
| critical | 20 | 5 | 40 |
| high | 10 | 2.5 | 25 |
| medium | 4 | 1 | 12 |
| low | 1 | 0.25 | 4 |

Findings in test files count as medium at most. Two rules also depend on context: ACC-004 drops to low when no HTTP transport was found, and ACC-006 is reported at most once.

### Worked example

A Python server imports subprocess (EXEC-005, 4 points) and has one call with shell=True (EXEC-004, 10 points). It requests a caller-supplied URL on three lines (ACC-003, 4 + 1 + 1 = 6 points) and has no security policy (GOV-001, 1 point). The deductions are 14 for execution, 6 for access and 1 for governance. The score is 100 - 21 = 79, which is a B.

## Grade bands

| Grade | Score |
| --- | --- |
| A+ | 95 to 100 |
| A | 88 to 94 |
| B | 78 to 87 |
| C | 65 to 77 |
| D | 50 to 64 |
| F | 0 to 49 |

## Rules

Each rule has a permanent ID and its own page with the exact pattern, an example, a tested fix and its known limits. An ID is never reused for something else. The last column names the related item of the OWASP MCP Top 10. Most rules cover only a part of that item.

### Command and code execution

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`EXEC-001`](https://litmiq.com/methodology/rules/EXEC-001/) | Shell command built from a dynamic value | high | 10 | 25 | MCP05 |
| [`EXEC-002`](https://litmiq.com/methodology/rules/EXEC-002/) | child_process import | medium | 4 | 12 | MCP05 |
| [`EXEC-003`](https://litmiq.com/methodology/rules/EXEC-003/) | spawn() with shell: true | high | 10 | 25 | MCP05 |
| [`EXEC-004`](https://litmiq.com/methodology/rules/EXEC-004/) | subprocess with shell=True | high | 10 | 25 | MCP05 |
| [`EXEC-005`](https://litmiq.com/methodology/rules/EXEC-005/) | subprocess import | medium | 4 | 12 | MCP05 |
| [`EXEC-006`](https://litmiq.com/methodology/rules/EXEC-006/) | os.system() or os.popen() | high | 10 | 25 | MCP05 |
| [`EXEC-007`](https://litmiq.com/methodology/rules/EXEC-007/) | eval() on a dynamic expression | high | 10 | 25 | MCP05 |
| [`EXEC-008`](https://litmiq.com/methodology/rules/EXEC-008/) | new Function() compiles code | high | 10 | 25 | MCP05 |
| [`EXEC-009`](https://litmiq.com/methodology/rules/EXEC-009/) | Python exec() on a dynamic string | medium | 4 | 12 | MCP05 |
| [`EXEC-010`](https://litmiq.com/methodology/rules/EXEC-010/) | Go exec.Command with a shell or a variable program | high | 10 | 25 | MCP05 |

### Prompt injection and tool input

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`PI-001`](https://litmiq.com/methodology/rules/PI-001/) | Dynamic value inside a system prompt | medium | 4 | 12 | MCP06 |
| [`PI-002`](https://litmiq.com/methodology/rules/PI-002/) | Tool description built at runtime | medium | 4 | 12 | MCP03 |
| [`PI-003`](https://litmiq.com/methodology/rules/PI-003/) | Tool registered from a runtime variable | medium | 4 | 12 | MCP03 |

### Credentials and secrets

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`SEC-001`](https://litmiq.com/methodology/rules/SEC-001/) | Hardcoded API key or token | critical | 20 | 40 | MCP01 |
| [`SEC-002`](https://litmiq.com/methodology/rules/SEC-002/) | Whole environment logged or serialized | high | 10 | 25 | MCP01 |
| [`SEC-003`](https://litmiq.com/methodology/rules/SEC-003/) | Full environment passed to a child process | medium | 4 | 12 | MCP01 |
| [`SEC-004`](https://litmiq.com/methodology/rules/SEC-004/) | Possible secret in a key, token or password field | medium | 4 | 12 | MCP01 |

### File, network and authentication

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`ACC-001`](https://litmiq.com/methodology/rules/ACC-001/) | File path taken from tool input (JavaScript) | medium | 4 | 12 | MCP02 |
| [`ACC-002`](https://litmiq.com/methodology/rules/ACC-002/) | open() with a variable path (Python) | medium | 4 | 12 | MCP02 |
| [`ACC-003`](https://litmiq.com/methodology/rules/ACC-003/) | Outbound request to a caller-supplied URL | medium | 4 | 12 | MCP02 |
| [`ACC-004`](https://litmiq.com/methodology/rules/ACC-004/) | Service bound to 0.0.0.0 | high | 10 | 25 | MCP07 |
| [`ACC-005`](https://litmiq.com/methodology/rules/ACC-005/) | CORS open to any origin | medium | 4 | 12 | MCP07 |
| [`ACC-006`](https://litmiq.com/methodology/rules/ACC-006/) | HTTP transport with no authentication found | high | 10 | 25 | MCP07 |

### Model references

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`MOD-001`](https://litmiq.com/methodology/rules/MOD-001/) | Older model name fixed in code | low | 1 | 4 | None |

### Supply chain and governance

| Rule | Pattern | Severity | Weight | Cap | OWASP MCP |
| --- | --- | --- | --- | --- | --- |
| [`GOV-001`](https://litmiq.com/methodology/rules/GOV-001/) | No security policy (SECURITY.md) | low | 1 | 4 | MCP04 |
| [`GOV-002`](https://litmiq.com/methodology/rules/GOV-002/) | No license detected | low | 1 | 4 | MCP04 |
| [`GOV-003`](https://litmiq.com/methodology/rules/GOV-003/) | MCP SDK version not pinned | medium | 4 | 12 | MCP04 |

## What static analysis can and cannot detect

**It can show** where a server starts commands, evaluates text, opens variable paths, requests variable addresses, listens on the network or contains something that looks like a key. These places are the same for every reader, so a result can be repeated and checked.

**It cannot show:**

- whether a flagged line can be reached with hostile input, or is protected by a check elsewhere;

- what happens at runtime, including prompt injection in the data a tool returns;

- how a server is deployed, what permissions its tokens have and who can reach it;

- whether a fixed tool description is honest, or whether the published package matches the repository;

- files outside the scanned set, older commits and unsupported languages.

Audit logging (MCP08), shadow servers (MCP09) and context sharing (MCP10) from the OWASP list have no rule here for that reason. A repository with few scanned files can earn a high grade simply because there was little to read, so scorecards state how many files were scanned. Known vulnerabilities in dependencies come from OSV.dev and are shown next to the grade. They do not change the score in version 1.0.

## How to dispute or fix a grade

There are two ways, and both are free.

1. **You fixed the code.** Scan the repository again with the [web scanner](https://litmiq.com/#scanner) to see the new result. The published scorecard follows on the next scheduled re-scan, or sooner if you ask.
2. **You think a finding is wrong.** Open an issue in the [specification repository](https://github.com/litmiq/mcp-security-score-spec/issues) or write to [hello@litmiq.com](mailto:hello@litmiq.com). Give the repository, the rule ID, the file and line, and the reason. Please do not post undisclosed vulnerabilities or live keys in a public issue.

We review the line. If the rule matched something it should not, the rule is corrected for every repository, the change goes into the changelog and affected repositories are scanned again. If the pattern is there but safe in context, the finding stays, because the scanner cannot verify the context. In that case we can add a maintainer note. We do not edit single scores by hand. Maintainers can also ask for their scorecard to be removed.

## Grade history

Litmiq records every scan of the Security Index with its date and scanner version. Grades are compared over time only between scans that used the same rule set. An improvement of the scanner therefore never appears as a change in somebody's repository.

## Versions and changelog

The first number changes when weights, caps or grade bands change. The second number changes when rules are added, removed or corrected. Clarifications that affect no score are listed without a new number. Every API response names the specification and the scanner version behind it.

| Release | Date | What changed |
| --- | --- | --- |
| Specification 1.0 | December 25, 2026 | First published version. Documents the 27 rules, weights, caps and grade bands used by Litmiq scanner 1.1.1. No score changed because of the publication. |
| Scanner 1.1.1 | December 24, 2026 | Fewer false positives. ACC-003 now ignores addresses built from a fixed base in the same file. ACC-004 ignores comparisons and block lists. ACC-006 ignores client code that only connects to a remote server. |
| Scanner 1.0.0 | December 19, 2026 | First public scanner release and first scans of the Security Index. |

## License and citation

The text of this specification is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, translate and adapt it, also commercially, if you credit Litmiq and link to this page. The license does not cover the Litmiq name and logo. If you change the rules or the weights, please call your version something else, so that readers do not confuse the two.

> Litmiq (2026). Litmiq MCP Security Score, version 1.0. https://litmiq.com/methodology/

The Markdown text, a machine-readable [rules.json](https://litmiq.com/api/v1/rules.json) and the issue tracker are in the [public specification repository](https://github.com/litmiq/mcp-security-score-spec). To show grades in your own product, see the [grades API](https://litmiq.com/developers/).
