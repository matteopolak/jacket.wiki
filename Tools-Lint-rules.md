The 112 rules `jailint` and `jaic` check, by category. [jailint](Tools-jailint) says how to run it, configure rules and silence a finding.

A rule's category sets its default level. Name a category wherever a rule name works (`[lint.rules]`, `-W`, `// jailint: allow(...)`). The compiler's warnings are reported too and take levels and `// jailint: allow(...)` comments the same way, by code (`format-extra-argument`, `deprecated_use`), or all at once as `compiler`. A rule that an editor fades or strikes through says so on its page.

| Category | Default | What |
| --- | --- | --- |
| [`correctness`](Tools-Lint-rules-Correctness) | deny | code that is wrong: it does not do what it says |
| [`suspicious`](Tools-Lint-rules-Suspicious) | warn | code that is most likely wrong, or does nothing |
| [`complexity`](Tools-Lint-rules-Complexity) | warn | code that says something in a roundabout way |
| [`style`](Tools-Lint-rules-Style) | warn | code that works but is not written the usual way |
| [`perf`](Tools-Lint-rules-Perf) | warn | code that could be faster |
| [`pedantic`](Tools-Lint-rules-Pedantic) | allow | stricter checks with more false positives |
| [`restriction`](Tools-Lint-rules-Restriction) | allow | checks that forbid things a project may choose to avoid |

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
