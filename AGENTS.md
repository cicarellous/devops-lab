# DevOps Lab

Read [Log Triage](log-triage/AGENTS.md) or [FIX Printer](fix-printer/AGENTS.md) before work, both for shared behavior or packaging. Each CLI ships independently.

- Run checks in the tool directory with the project environment. Follow its pyproject.toml and .github/workflows CI for versions and checks. Use synthetic logs for tests and examples.
- Align behavior, help, examples, reference and runbook. Check root README description and links on scope or release changes.
- Packaging: test wheel entry point and extracted bundle in clean temp directories. Verify bundled README and sample workflows. Match release workflow names and versions. Publish or replace assets only on explicit request.
