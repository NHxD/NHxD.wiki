Syntax: `{Property[:Modifiers]}`

*Customizable format strings are defined in user data configuration files (e.g.,* `user/settings.json`*).*

## Examples

"6817 - UNUSUAL PUPILS (3,900)":
`{Tag.Id} - {Tag.Name:Transform.ToUpperCase} ({Tag.Count:Localize,N0})`

"C:/Program%20Files%20(x86)/NHxD/":
`{Path.Application:Uri.SanitizePath:Uri.FixPath:Html.Encode}`

## Properties

### Background

- `Background.Image`

### FileVersionInfo

- `FileVersionInfo.Comments`
- `FileVersionInfo.CompanyName`
- `FileVersionInfo.FileBuildPart`
- `FileVersionInfo.FileDescription`
- `FileVersionInfo.FileMajorPart`
- `FileVersionInfo.FileMinorPart`
- `FileVersionInfo.FileName`
- `FileVersionInfo.FilePrivatePart`
- `FileVersionInfo.FileVersion`
- `FileVersionInfo.InternalName`
- `FileVersionInfo.IsDebug`
- `FileVersionInfo.IsPatched`
- `FileVersionInfo.IsPreRelease`
- `FileVersionInfo.IsPrivateBuild`
- `FileVersionInfo.IsSpecialBuild`
- `FileVersionInfo.Language`
- `FileVersionInfo.LegalCopyright`
- `FileVersionInfo.LegalTrademarks`
- `FileVersionInfo.OriginalFilename`
- `FileVersionInfo.PrivateBuild`
- `FileVersionInfo.ProductBuildPart`
- `FileVersionInfo.ProductMajorPart`
- `FileVersionInfo.ProductMinorPart`
- `FileVersionInfo.ProductName`
- `FileVersionInfo.ProductPrivatePart`
- `FileVersionInfo.ProductVersion`
- `FileVersionInfo.SpecialBuild`
- `FileVersionInfo.Website`

### Metadata

- `Metadata.Artists`
- `Metadata.Categories`
- `Metadata.Characters`
- `Metadata.Cover.CachedPath`
- `Metadata.Cover.Width`
- `Metadata.Cover.Height`
- `Metadata.Groups`
- `Metadata.Id`
- `Metadata.Language.Primary`
- `Metadata.Languages`
- `Metadata.MediaId`
- `Metadata.NumPages`
- `Metadata.NumFavorites`
- `Metadata.Parodies`
- `Metadata.Scanlator`
- `Metadata.Title.English`
- `Metadata.Title.Japanese`
- `Metadata.Title.Pretty`
- `Metadata.Titles`
- `Metadata.Tags`
- `Metadata.UploadDate`

### MetadataKeywordList

- `MetadataKeywordList.Blacklist`
- `MetadataKeywordList.Hidelist`
- `MetadataKeywordList.Ignorelist`
- `MetadataKeywordList.Whitelist`

### Path

- `Path.Application`
- `Path.Source`
- `Path.TempPath`
- `Path.TempFileName`

### Search

- `Search.PageIndex`
- `Search.TagId`
- `Search.Query`

### SearchResult

- `SearchResult.PerPage`
- `SearchResult.NumPages`
- `SearchResult.Items`
- `SearchResult.Target`

### SpecialFolder

- `SpecialFolder.ApplicationData`
- `SpecialFolder.CommonApplicationData`
- `SpecialFolder.Cookies`
- `SpecialFolder.Desktop`
- `SpecialFolder.History`
- `SpecialFolder.InternetCache`
- `SpecialFolder.LocalApplicationData`
- `SpecialFolder.MyDocuments`
- `SpecialFolder.MyPictures`
- `SpecialFolder.UserProfile`

### Tag

- `Tag.Count`
- `Tag.Id`
- `Tag.Name`
- `Tag.Type`
- `Tag.Url`

## Modifiers

### Culture

- `Culture.Localize`
- `Culture.Localize,N` *(where `N` is a format string)*

### Encoding

- `Encoding.Base64.Decode`
- `Encoding.Base64.Encode`

### Html

- `Html.AttributeEncode`
- `Html.Decode`
- `Html.Encode`

### Tag

- `Tag.Count`
- `Tag.Id`
- `Tag.Name`
- `Tag.Type`
- `Tag.Url`

*The `Tag` modifier is used in combination with the property `Search.Query`.*

### Transform

- `Transform.ToCamelCase`
- `Transform.ToLowerCase`
- `Transform.ToPascalCase`
- `Transform.ToTitleCase`
- `Transform.ToUpperCase`

*`ToCamelCase` and `ToPascalCase` are aliases for `ToTitleCase`.*

### Uri

- `Uri.EscapeDataString`
- `Uri.FixPath`
- `Uri.SanitizePath`
- `Uri.SanitizePath,N` *(where `N` is a replacement string)*
- `Uri.SanitizeFileName`
- `Uri.SanitizeFileName,N` *(where `N` is a replacement string)*

### Url

- `Url.Decode`
- `Url.Encode`

### Xml

- `Xml.Escape`
