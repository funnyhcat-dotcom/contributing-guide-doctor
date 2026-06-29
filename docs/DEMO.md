# Demo

```bash
node bin/contributing-guide-doctor.js examples/good.md --profile strict
```

Expected result: grade A.

```bash
node bin/contributing-guide-doctor.js examples/bad.md --format markdown
```

Expected result: missing setup, tests, PR workflow, coding standards, security reporting, and placeholder warnings.
