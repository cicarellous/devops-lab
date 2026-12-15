# DevOps Lab

Two independently packaged Python CLIs share this repository. Read [Log Triage instructions](log-triage/AGENTS.md) or [FIX Printer instructions](fix-printer/AGENTS.md) before working on that tool. Check both for changes to shared behavior or packaging.

- Use the tool's pyproject.toml and matching workflow in .github/workflows for supported versions and CI checks. Run commands from the tool directory with the project environment. Use synthetic logs in tests and examples.
- Keep CLI behavior, help, examples, docs/reference.md and docs/runbook.md consistent. Check the root README description and links whenever a tool's scope or release changes.
- For packaging changes, verify the wheel entry point and the extracted bundle in clean temporary directories. Inspect the packaged README and sample workflows, not just source files. Match names and versions to the tool's release workflow. Publishing or replacing release assets requires an explicit request.
