Syntax: `property:[!]filter`

*A negation prefix `!` can be added at the beginning of a filter to invert the result.*

## Examples

To include galleries only in "english":
`language:english`

To include galleries in any language other than "chinese":
`language:!chinese`

To include parodies of "fate grand order":
`parody:fate grand order`

To include galleries featuring both the character "flandre scarlet" **and** the tag "sleeping":
`character:flandre scarlet&tag:sleeping`

To include galleries featuring either "small breasts" **or** "big breasts":
`tag:small breasts|tag:big breasts`

To include galleries featuring **any** kind of "breasts":
`tag:$breasts`

To include galleries whose title include the word "love":
`title:~love`

To include galleries whose short title starts with the sentence "COMIC ":
`title.pretty:^COMIC `

To include galleries uploaded between "2015" (exclusive) and "2018" (inclusive):
`upload_date:>2015&upload_date:<=2018`

## Types

### Text

| Equals | Contains | StartsWith | EndsWith |
| - | -    | -   | -   |
|   | `~`  | `^` | `$` |

### Number

| Equals | LessThan | LessThanOrEquals | GreaterThan | GreaterThanOrEquals |
| - | -   | -    | -   | -    |
|   | `<` | `<=` | `>` | `>=` |

### DateTime

| Equals | Before | BeforeOrEquals | After | AfterOrEquals |
| - | -   | -    | -   | -    |
|   | `<` | `<=` | `>` | `>=` |

### Boolean

| Equals |
| - |
|  |

## Properties

| Properties | Type | Example | Comments
| - | - | - | - |
| `title` | Text | `title:~love` |
| `title.english` | Text | `title.english:~(anthology)` |
| `title.japanese` | Text | `title.japanese:~ichi` |
| `title.pretty` | Text | `title.pretty:^comic` |
| `language` | Text | `language:english` |
| `group` | Text | `group:tamagou` |
| `tag` | Text | `tag:bunny girl` |
| `parody` | Text | `parody:touhou project` |
| `character` | Text | `character:galko` |
| `category` | Text | `category:doujinshi` |
| `scanlator` | Text | `scanlator:~redlantern` | *Currently not supported* |
| `upload_date` | Date | `upload_date:<2000` |
| `pages` | Number | `pages:>=100` |
| `favorites` | Number | `favorites:>=9000` |
| `id` | Number | `id:291486` |
| `media_id` | Number | `media_id:1520123` |
| `cached` | Boolean | `cached:true` | Returns whether every page has been downloaded and saved to the local cache |
