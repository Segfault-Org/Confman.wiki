`Action = mkdir`

Create directories with the same path as item (relative to system).

# Requirements

The user running Confman must have requirements to create the directories.

# Options `[Mkdir]`

| Option               | Required | Type          | Description                                                                                                                                    |
|----------------------|----------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Force                | No       | Boolean       | During check stage, do not report an error if the folder exists on the target system. Also silently report success during the run stage.       |

# Notes

You do not need to create an item file if your item is the current folder. Instead, specify `Item = .` in the INI.