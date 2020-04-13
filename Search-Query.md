Syntax: `type:query[:page_index]`

## Examples

To search the most recently uploaded galleries: 
`recent`

To search for galleries matching the sentence "comic mugen":
`query:comic mugen`

To search the latest galleries tagged with "gyaru":
`tagged:tag:gyaru`

To search the 100th page of galleries in the "manga" category:
`tagged:category:manga:100`

You may use tag id's directly if you know them, e.g., "tomboy":
`tagged:29366`

## Commands

*If the argument `page_index` is not specified, it is assumed to be `1`.*

| Type| Syntax | Alt syntax
| - | - | - |
| Recent Search | `recent`[:page_index] | |
| Query Search | `query:`value[:page_index] | |
| Tagged Search | `tagged`:tag_type:tag_name[:page_index] | `tagged:`tag_id[:page_index]
| Library Search | `library`[:page_index] | |
