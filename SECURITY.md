# Security

Run the tool against a trusted local checkout or a synthetic fixture. It is a static linter, not a security scanner, policy enforcement system or replacement for reviewing rule instructions.
- No rule is executed or passed to an agent. File bodies are neither printed nor sent anywhere.
- The audit reads bounded regular UTF-8 .mdc files and scans path metadata only. Symlinks are skipped; concurrently changing or hostile filesystem trees are outside the supported threat model.
- Output includes relative filenames and finding codes, which may still be sensitive.

Please use GitHub private vulnerability reporting if enabled. If not, do not publish an exploit with private data; open a nonsensitive issue requesting a private contact route. Include a minimal synthetic reproduction and affected version.
