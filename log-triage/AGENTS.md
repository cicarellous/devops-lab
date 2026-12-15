# Log Triage

Read the [reference](docs/reference.md) for the output contract and [runbook](docs/runbook.md) for end-to-end examples. Preserve versioned JSON, stdout/stderr separation and documented exit codes. Check multiline boundaries, timestamps, empty input and threshold equality when relevant. For gate changes exercise both passing and failing commands and assert their exit codes.

From log-triage with the project environment active, run:

~~~powershell
python -m unittest -v
python -m ruff check log_triage log_triage.py test_log_triage.py
python -m mypy --python-version 3.12 log_triage/cli.py
~~~

Compare direct execution via log_triage.py with the installed log-triage command when changing packaging. Verify that the ZIP includes the current README workflows.
