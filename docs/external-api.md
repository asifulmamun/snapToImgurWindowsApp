# External API: Imgur

| Item | Value |
|------|-------|
| Method / URL | `POST https://api.imgur.com/3/image` |
| Auth header | `Authorization: Client-ID <IMGUR_CLIENT_ID>` (anonymous upload) |
| Body | multipart, field `image` = PNG bytes |
| Success | JSON `success: true`, link in `data.link` |
| Not used | `data.deletehash` (needed to delete an anonymous image), `IMGUR_CLIENT_SECRET` |

Code: `upload_to_imgur()` in `screenshot_uploader.py`. Imgur app settings: https://imgur.com/account/settings/apps
