# FIX Printer

Use the [reference](docs/reference.md) and [runbook](docs/runbook.md) for decoding and investigation semantics. Preserve readable tag tables for FIX 4.2 and 4.4. For matching or latency changes test session direction, unrelated orders sharing identifiers, missing paired fields and ambiguous responses. Keep venue-specific legacy behavior opt-in.

From fix-printer with the project environment active, run:

~~~powershell
python -m unittest -v
python -m ruff check .
~~~

For dictionary or packaging changes, exercise both FIX versions using sample logs from a clean extracted bundle and the installed fix-printer entry point. Verify bundled dictionaries and the root README description.
