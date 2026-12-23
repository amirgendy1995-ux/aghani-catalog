# Aghani catalog

Remote catalog for the «أغاني» Android app. The app fetches `catalog.json` on launch,
caches it, and falls back to its bundled catalog offline.

To add a singer/songs: edit `catalog.json`, bump `version`, commit and push.
No new APK needed. Song id namespaces (resolved by the app):
- <1000000 albumaty main song id
- 1000000+ albumaty a/ song id
- 2000000+ albumaty n/ song id
- 3000000+ esm3 song id
- 4000000+ sounds.nghmat.com song id
Covers/photos for new artists: use full https URLs.
`unavailable`: song ids whose source audio is dead (shown «مش شغالة من المصدر»).
