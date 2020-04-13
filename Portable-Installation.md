*If you wish to run `NHxD` entirely in its own folder.*

Inside the folder where the application is installed, open `assets/defaults/startup.json` and edit `settingsPath` as follow:

```json
{
    "settingsPath": "{Path.Application}/user/",
}
```
Launch `NHxD` then close it. Now open `user/settings.json` and edit `pathFormatter.custom` as follow:

```json
{
    "pathFormatter": {
        "custom": {
            "CachePath": "{Path.Application}/cache/",
            "LogPath": "{Path.Application}/logs/",
            "PluginPath": "{Path.Application}/",
            "SessionPath": "{Path.Application}/sessions/",
            "SettingsPath": "{Path.Application}/user/"
        }
    }
}
```
