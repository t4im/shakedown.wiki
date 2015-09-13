Cubictest can export testresults in different [[report formats]].
It will do so once after the testrun to the chat and/or log depending on its settings.

`/cubictest:export <name> [format]` allows you save the testreport of the last testrun at any time to a file in your worlddirectory, without rerunning the tests.

## Settings
key | default | accepted values
--- | --- | ---
report_chat | "simple" | [[report formats]]
report_log | "simple" | [[report formats]]
report_chat_verbosity | "warnings" | "warnings", "steps", "info"
report_log_verbosity | "warnings" | "warnings", "steps", "info"