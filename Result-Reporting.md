Result Reporting provides a both human-readable and machine-readable result of applying the config package.

# Overview

Sometimes when you have lots of machine in a network, it is impossible for the administrator to read the results of each machine one by one. Thus, Confman provides a feature called Result Reporting, allowing the administrator to collect both human-readable or machine-readable result of each execution. Therefore, you can use other software to automatically generate a summary for multiple machines.

The configuration of reporting is done in command line, by the option `--report`. Possible values: `console`, `json` and `none`.

# Console

A human-readable result of applying. Example output:

```
/tmp/b/./etc/foo/01-bar.ini
  RESOLVE	SUCCESS
  VERIFY	SUCCESS
  CHECK	FAILURE
  PRE_HOOK	SKIPPED
  RUN	SKIPPED
  POST_HOOK	SKIPPED
```

# JSON

A machine-readable result. Example output:

```json
[
  {
    "ini": "/tmp/b/./etc/foo/01-bar.ini",
    "stages": [
      {
        "stage": "RESOLVE",
        "result": "SUCCESS"
      },
      {
        "stage": "VERIFY",
        "result": "SUCCESS"
      },
      {
        "stage": "CHECK",
        "result": "FAILURE"
      },
      {
        "stage": "PRE_HOOK",
        "result": "SKIPPED"
      },
      {
        "stage": "RUN",
        "result": "SKIPPED"
      },
      {
        "stage": "POST_HOOK",
        "result": "SKIPPED"
      }
    ]
  }
]
```