To pass CloudFlare check, cookies are needed to be set.

## Automatic

If cookies aren't set yet, upon starting the application, a WebView2 browser will pop up and automatically fetch them for you.

> *WebView2 support was only added to Windows 7/8 in newer updates, so if it doesn't work, consider updating Windows.*

## Manual

if you want to specify the user agent and cookies manually, you need to edit the `network` property in the `settings.json` file, found in `%APPDATA%/Roaming/NHxD/user/`, by default.

1. Open [nhentai.net](https://nhentai.net/api/gallery/1) in your internet browser, then open the developer tools (usually with `F12` or `Ctrl+Shift+J`), go to the `Application` tab, expand `Cookies` in the tree view on the left, select `https://nhentai.net`, then copy the cookies as described below.

2. Still with the developer tools open, click on the `Console` tab, then type `navigator.userAgent` (case sensitive) and press `Enter` twice, then copy the result (without quotes) as described below.

For example:

```json
{
  "network": {
    "client": {
      "baseAddress": "https://nhentai.net",
      "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/104.0.5112.81 Safari/537.36 Edg/104.0.1293.54",
      },
      "cookies": {
        "cf_clearance": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
      }
    }
  }
```
