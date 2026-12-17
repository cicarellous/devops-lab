# Log Triage

Read [output contract](docs/reference.md) and [examples](docs/runbook.md). Preserve versioned JSON, separate stdout/stderr and documented exit codes. Check relevant multiline boundaries, timestamps, empty input and threshold equality. For gate changes assert both passing and failing command exit codes.

~~~powershell
python -m unittest -v
python -m ruff check log_triage log_triage.py test_log_triage.py
python -m mypy --python-version 3.12 log_triage/cli.py
~~~

Packaging: compare log_triage.py with installed log-triage and check the ZIP includes current README workflows.
