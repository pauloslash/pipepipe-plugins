# PipePipe plugins (pauloslash)

One repository index for all my PipePipe plugins. In PipePipe: **Settings → Plugins → Add repository** and paste:

```
https://raw.githubusercontent.com/pauloslash/pipepipe-plugins/main/index.json
```

| Plugin | Source |
|---|---|
| Aniyomi — anime from Aniyomi extensions, no Aniyomi app needed | https://github.com/pauloslash/pipepipe-plugin-aniyomi |
| Telegram — videos of your chats, channels and groups (TDLib) | https://github.com/pauloslash/pipepipe-plugin-telegram |

Each entry points to the `.ppp` in its repository's releases and carries the package SHA-256 and Ed25519 signature (same key for every plugin).
To publish a new version: build and index it in its repository, then copy its entry here with an absolute `package` URL.
