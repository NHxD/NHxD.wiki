You may configure the application by directly editing `user/settings.json`.

By default, the following paths are used:

| Type | Path |
| - | - |
| Download cache | `C:\Users\USERNAME\Documents\NHxD` |
| User data | `C:\Users\USERNAME\AppData\Roaming\NHxD\user` |
| Program logs | `C:\Users\USERNAME\AppData\Local\NHxD\logs` |

*Assuming the system drive letter is `C` and the current user is named `USERNAME`*

## Customization Examples

- To change the formatting of tag labels in the list view to display the number of galleries present in a tag:
```json
{
    "labelFormats": {
        "tag": "{Tag.Name} ({Tag.Count:Localize,N0})"
    }
}
```

- To change the duration of browsing sessions before they expire to 1 hour, 12 hours, and 1 day, respectively:
```json
{
    "cache": {
        "session": {
            "recentLifeSpan": 3600000,
            "searchLifeSpan": 43200000,
            "taggedLifeSpan": 86400000
        }
    }
}
```
*Set to 0 to completely disable caching of sessions, -1 for an infinite life span, or a duration in milliseconds.*

- To display 100 result per page in the library:
```json
{
    "library": {
        "browser": {
            "resultPerPage": 100
        }
    }
}
```
