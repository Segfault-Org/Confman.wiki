`Action = delete`

Deletes the exact path to the item. The item could be any file or folder.

# Requirements

The user running Confman must have appropriate permission of deleting that file or folder.

# Options `[Delete]`

| Option               | Required | Type          | Description                                                                                                                                    |
|----------------------|----------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| ContinueWhenNotExist | No       | Boolean       | During check stage, do not report an error if the item does not exist on the target system. Also silently report success during the run stage. |
