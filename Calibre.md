If you use [Calibre](http://calibre-ebook.com/) for managing your galleries, you may want to:

1. Enable the `Cbz` archive writer plugin.
2. Enable the `Calibre` metadata processor plugin.
3. Open `user/settings.json` and edit `pathFormatter.enabled` and `pathFormatter.archive` as follow:

```json
{
    "pathFormatter": {
        "enabled": true,
        "archive": "{@CachePath}/{Metadata.Title.Pretty:Uri.SanitizeFileName} - {Metadata.Artists:Uri.SanitizeFileName}{FileExt}",
    }
}
```
4. To update automatically, open `user/settings.json` and edit `plugins.archive.autoCreate` as follow:

```json
{
    "plugins": {
        "archive": {
            "autoCreate": true,
        }
    }
}
```
5. To update manually, right-click on the cover of a gallery (in the details or download view) and choose `Create Archive`, then `Process Metadata`.
6. Make sure Calibre is not already running.
