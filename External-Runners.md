`Action = /path/to/the/executable`

External runners gives ultimate ability to Confman.

# How does it work?

During check, pre-hook, run and post-hook stages, Confman will run your given executable, supply necessary information, and take their return codes. 

We understand that you may use a single executable for various actions. Thus, we have an option `ActionVerb` describing the action, so you no need to specify it yourself.

Information supplied:

* Environment variable `CONFMAN_EXT_INI`: The full path to the INI file.

* Environment variable `CONFMAN_EXT_ACTION`: Your `ActionVerb`. Can be empty if you do not specify that.

* Environment variable `CONFMAN_EXT_STAGE`: The current stage. Can be `CHECK` `BEFORE` `RUN` `AFTER`

# Requirements

The user must have permissions executing the runner.

# Options `[Item]`

| Option               | Required | Type          | Description                                                                                                                                    |
|----------------------|----------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| ActionVerb           | No       | String        | Custom action verb for the runner. Can be empty.                                                                                               |

# Runner specific options

We strongly recommend runners to place custom options in their own section. However, as runners have the ability to read and even write the INI file, they can place them in whatever section.

# Security

External runners are not from Confman, and they are running under the same UID as of Confman. Thus, you should take care about what the runners are doing. We do not take the responsibility for external runners and the result of using them.