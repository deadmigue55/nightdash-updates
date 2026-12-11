# Nightdash updates

The update channel for Nightdash, a car screen app. Each release holds one signed build (`nightdash-<versionCode>.apk`)
and `update.json`, which names its version, size and SHA-256. The app reads
`releases/latest/download/update.json`, fetches the build, checks size and SHA-256, and asks Android to install it.
Android refuses a build signed with another key.

No source code lives here, and nothing but our builds and their manifests. MIT License, as the app.
