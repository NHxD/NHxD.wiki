## Responsiveness

- Plugin API is not asynchronous
- Tree views are not populated asynchronously
- I/O calls are not made asynchronously (i.e., will freeze the webbrowsers for a while)

## Multi-threading

- The code doesn't use any locks at all to protect against race conditions 
- Background tasks can be run in parallel but would probably cause deadlocks
- Background tasks are cancellable but not working properly yet

## Visual feedback

- Search progress bar is not animated
- Search items with queued page downloads do not display a progress bar on their cover
- Page download progress does not display `downloaded size / total size`
- Title parser is not able to parse malformed titles
- Some thumbnails fail to render in the download page (for some galleries, nhentai misreports jpegs as pngs, confusing the webbrowser)

## Controls

### Combo boxes

- Deletion (with the Delete key) crashes the application sometimes
- Auto-completion resets the caret at the beginning upon finding a match*
- When the mouse is clicked outside a combobox, it closes its dropdown but keeps the focus on its textbox*

\* *Default, but annoying, Winforms behaviour*

### Tree views

- Bookmark and Browsing tree view collapsed state are not correctly saved & restored
- Bookmark folders and items cannot be moved nor duplicated

### Web browsers

- Browser zoom scale value detection doesn't always yield correct results

## Gallery filter

- Gallery filter does not support quote-delimited values*

\* *at the moment, it is impossible to specify values with & and | characters in them (e.g., `group:x & y | z`)*

## Gallery sorting

- It seems that after sorting by metadata (e.g., by artist), then sorting back to None doesn't work
