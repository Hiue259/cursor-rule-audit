# Contributing

Thanks for improving rule audit tooling! Start by checking the roadmap and existing issues.

1. Fork the repository and create a descriptive branch.
2. Make a focused change and add a small synthetic fixture or test.
3. From the repository root, run `python -m unittest discover -s tests -v` and the example in README.
4. Open a pull request with the reason for the change, expected output, and test results.

No private project rules, credentials, customer code or actual source trees in issues, logs or tests. Only use synthetic fixtures. Keep standard-library-only portability and preserve the read-only design. Ask before adding dependencies or changing JSON schema/exit codes. Document heuristic assumptions and product-version limits. Do not loosen path containment or file size controls. Contributions should be respectful and reviewable; passing tests are necessary but not a substitute for review.
