INI files are separated into two sections: `Item` and runner specific settings.

# `[Item]` Section

Contains necessary information for Confman to run your item.

```ini
[Item]
Action = install / delete / mkdir / patch / exec / (your custom runner)
# Item = .
# ActionVerb = xxx
# ExecVerify = ./verify.sh
# ExecCheck = ./relate/path/to/your/custom/environment\ checking\ script.sh
# ExecBefore = ./will_be_ran_before_executing.sh %file 
# ExecAfter = ./will_be_ran_if_success.sh
```
| Option     | Required | Type          | Description                                                                            |
|------------|----------|---------------|----------------------------------------------------------------------------------------|
| Action     | Yes      | String        | The runner of the action. See builtin runners, or specify path to the external runner. |
| Item       | No       | String (Path) | Specify a custom path to the item. Must be an existing file or folder.                 |
| ActionVerb | No       | String | See External Runners.                |
| ExecVerify | No       | String (Path) | Verification script. (See below note on scripts)                                       |
| ExecCheck  | No       | String (Path) | Additional environment check script. (See below note on scripts)                       |
| ExecBefore | No       | String (Path) | Pre-exec hook. (See below note on scripts)                                             |
| ExecAfter  | No       | String (Path) | Post-exec hook. (See below note on scripts)                                            |

## Note on scripts

All scripts should be executable. This will not be checked during the check stage.

All `%file` in paths will be replaced with the item's absolute path.

All paths will be wrapped in `sh` to get better escaping and argument processing, except `Action` with external runner. External runners will only accept path to the runner, not arguments. 

All execution take place on the direct parent folder of the INI file.

For success result, return 0. Otherwise, specify an exit code, which will become the final exit code of Codman.

# Runner related section

Please check the builtin runners' pages, or the external runners' docs.