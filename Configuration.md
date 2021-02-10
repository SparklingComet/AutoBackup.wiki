## Introduction

This page contains the default settings of each config option, as well as the descriptions. The configuration uses the YAML format. If you are unfamiliar with it, it is suggested you read this short article:

    https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html

First off, the latest config can be found [here](https://github.com/SparklingComet/AutoBackup/blob/master/src/main/resources/config.yml). The following contains a list of all possible settings in the latest plugin version and their default values, as well as when they were added.

**It should be noted, that although the plugin was designed with safety and performance in mind, incorrect usage can cause problems. The author(s) is/are not responsible for any damage(s) and the plugin comes with no warranty. Please read the documentation carefully when in doubt!**

## Contents
* [Settings](#settings)
  * [Current settings](#current-settings)
  * [Past settings](#past-settings)
* [Mode configuration](#backup-modes)

## Settings

### Current settings

* `disable-updater: false` - The updater system is a feature that waits for the plugin to load and then checks whether there is a new version by comparing the current version string to the one on [SpigotMC](https://www.spigotmc.org/resources/autobackup.88209/). If this is the case, it notifies the server's administrator by logging this to the console.

  **Note:** The plugin does _not_ download and install the new version, that would be quite a breach of trust.

  **Note 2:** It is highly recommended that you leave this setting to its default value(`false`) as the plugin should always be updated to new versions in order to received new features, bug fixes and performance optimizations.


* `default-modes: ['overworld', 'nether', 'end']` - These are the backup modes that are executed when running the command `/backup default`. What these modes mean can be specified in the modes section of the `config.yml` file.

  **Note:** These names (in the example 'overworld', 'nether', 'end') should be defined in the section below, otherwise the backup cannot be performed and the particular mode name will be ignored.


* `exclude-backup: true` - If set to `true`, this setting ensures that the backup directory will be excluded from future backups. This is very important because if you include this directory within future backups, this backs past backups up, which causes an exponential increase in both backup time and disk space taken up.

  **Note:** The only reason why this setting is provided is in case the backup directory exclusion system fails and needs to be disabled, or if your backup directory lies outside the file subsystem that is being backed up (in this case, it does not hurt to leave this enabled anyway).


* `relative-paths: true` - This setting determines whether paths in this config are to be taken relative to the Minecraft server root as opposed to actual system root. Leave the default option (true) unless you know what you are doing and you would like to export the backups outside your Minecraft server directory.


* `backup-dir: '/backups'` - This setting specified the directory where the plugin should dump the backup archives in. The directory '/' represents _root_, which can be either the Minecraft server root directory or the actual file system root of your operating system (if on a UNIX-like system), depending on what `relative-paths` is set to. You can also choose a directory that is more deeply nested, for example `/data/backups` or `/world/backups/`.

  **Note:** For reasons connected to the `exclude-backup` system, setting this value to `/` may break the backup directory exclusion system, which can have serious consequences such as extremely prolonged backup times and very rapid filling up of your server's disk space. If you are backing stuff up outside of your Minecraft server root, do NOT set the backup directory as a direct parent of the MC server root. An "uncle" directory is fine.

  **Examples:** If `relative-paths: false` and if your server root lies at `/a/b/c`, then setting `backup-dir: /a/b/d`, `/a/c` or `/a/b/c/a` is fine, but `a/b` and `/a/b/c` are _not_. If you are not sure what this means, **please contact me and ask (!)** by way of SpigotMC or GitHub issues (links above).

  **Note 2:** Perhaps in the future a check will be introduced to make sure this config is valid.

  _If you do not wish to worry about these things, it is recommended you leave this setting to its default value._


* `log-to-console: true` - This setting determines whether or not to log to console when backups are performed successfully. If a backup fails, the plugin will log it regardless of whether this option is set to true or false. It is recommended that you set this to `true` for logging completeness, especially since the plugin interacts with your filesystem.


* `immediate-backup: false` - This setting determines whether or not to perform the first iteration of a scheduled backup cycle on server start and on plugin reload, or wait the scheduled time interval before the first cycle. Setting to true may cause the server startup TPS to drop, depending on the other plugins on the server and the backup size.


* `allow-force-console: true` - This setting determines whether the console is allowed to perform a backup even if the manual trigger option for the backup (`allow-manual` option, see backup modes) is disabled. Basically, this decides whether the console should be allowed to bypass settings that are meant to stop admins from performing unwanted in-game commands.


* The next setting is a multiple-line block (see below). This feature was requested by a user, and consists in the file-logging of backups. If `enable` is set to `true`, then all backups that are performed are logged to a file called `backup-log.txt`, which resides within the backups directory specified by the `backup-dir` option. `log-entity` determines whether the entity (player or console) who performs the backup should be logged as well, the default being true since server owners might find it interesting to know who performed an unexpected backup. The options `log-success` and `log-failure` determine whether successful and unsuccessful backups should be logged, respectively. If they are both set to `false`, nothing is logged, regardless of whether `enable` is set to `true` or `false`. An example `backup-log.txt` file can be found [here - LINK SOON]() (taken from my test server).

  **Note:** This feature has nothing to do with the feature tied to the `log-to-console` setting: that one logs to the _console_, this one to a _file_. The settings are completely independent from each other.

```
backup-log:
  enable: true
  log-entity: true
  log-success: true
  log-failure: true`
```


### Past Settings

These settings are no longer present in the latest version and are described here in case you are running an old version of the plugin, in which case it is highly recommended that you update ([download link](https://www.spigotmc.org/resources/autobackup.88209/)) or, if that is not possible due to an incompatibility, please notify the author by posting an [issue](https://github.com/SparklingComet/AutoBackup/issues) (preferred) or, if you do not wish to open a GitHub account, reply to the plugin's [discussion thread](https://www.spigotmc.org/threads/autobackup.485357/) on SpigotMC.org.

## Backup Modes