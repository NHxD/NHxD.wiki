Plugins provide a way to extend built-in functionality.

*Plugins are disabled by default, Read below to learn how to activate them.*

## Archive Writers

Archive writers add support for creating comic book archives.

If enabled, an option `Create Archive` is added to the context menu when right-clicking on a cover image in the details or download view.

To enable the built-in archive writer plugins, open `user/settings.json` and edit `plugins.archiveWriters` as follow:

```json
{
    "plugins": {
        "archiveWriters": {
            "NHxD.Plugin.ArchiveWriter.Cbz": {
                "enabled": "True",
                "compressionLevel": "Fastest"
            }
        }
    }
}

```

## Metadata Converters

Metadata converters add support for creating third-party metadata files such as `ComicInfo.xml` and `CoMet.xml`.

If enabled, an option `Convert Metadata` is added to the context menu when right-clicking on a cover image in the details or download view.

To enable the built-in metadata converter plugins, open `user/settings.json` and edit `plugins.metadataConverters` as follow:

```json
{
    "plugins": {
        "metadataConverters": {
            "NHxD.Plugin.MetadataConverter.Nhentai": {
                "enabled": "True",
                "indent": "True"
            },
            "NHxD.Plugin.MetadataConverter.ComicInfo": {
                "enabled": "True",
                "indent": "True"
            },
            "NHxD.Plugin.MetadataConverter.Comet": {
                "enabled": "True",
                "indent": "True"
            }
        }
    }
}
```

## Metadata Processors

Metadata processors can do anything with a gallery metadata. For example, the `Calibre` plugin can update or add a gallery to the Calibre database.

If enabled, an option `Process Metadata` is added to the context menu when right-clicking on a cover image in the details or download view.

To enable the built-in metadata processors plugins, open `user/settings.json` and edit `plugins.metadataProcessors` as follow:

```json
{
    "plugins": {
        "metadataProcessors": {
            "NHxD.Plugin.MetadataProcessor.Calibre": {
                "enabled": "True",
                "verbose": "True",
                "quiet": "False",
                "calibredb": "calibredb.exe"
            }
        }
    }
}
```
