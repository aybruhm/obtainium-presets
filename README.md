# Obtainium Presets

This repository stores personal-curated Obtainium presets (JSON files) for Android apps that I use. Import them into Obtainium to track updates without app stores.

## What is Obtainium?

Obtainium is an open-source Android app that fetches app updates directly from developers' release pages (e.g., GitHub, GitLab, F-Droid). Presets are `config.json` files specifying the source URL, version filter, and format.

## How to Use

1. Install Obtainium from https://obtainium.imranr.dev.
2. Tap 'Import from URL list' and paste a preset's raw GitHub link (e.g., https://raw.githubusercontent.com/aybruhm/obtainium-presets/main/presets/config.json).
3. Or download JSON file and import locally.

## Available Presets

| App Name | Description |
|----------|-------------|
| Aurora Store | Unofficial FOSS client for Google Play |
| Brave | Open-source web browser |
| HSBC HK | HSBC Hong Kong mobile banking app |
| Mullvad VPN | Secure and private VPN service |
| Notesnook | Free and open-source encrypted note-taking app |
| Obtainium | Get Android app updates directly from the source |
| OsmAnd | Offline maps and navigation powered by OpenStreetMap |
| Proton Authenticator | 2FA authenticator with cloud backup |
| Proton Calendar | Secure, encrypted calendar |
| Proton Drive | Secure cloud storage |
| Proton Mail | End-to-end encrypted email service |
| Proton Pass | End-to-end encrypted password manager |
| Reddit | ReVanced version of Reddit |
| Shizuku | Use system APIs with adb/root privileges |
| Signal | End-to-end encrypted messaging app |
| Steam | Steam mobile app for gaming |
| WhatsApp | Messaging and video calling app |
| ZArchiver | File archiver and extractor |

## Contributing

These are presets for apps I personally use. If you'd like to use them, simply import the config into Obtainium and remove any apps you don't want to track.

To contribute your own presets, fork the repo, update the `config.json` in `/presets/`, and open a PR. Follow the recommended Obtainium format:

```json
{
  "id": "com.example.app",
  "url": "https://github.com/example/app",
  "author": "Example Author",
  "name": "Example App",
  "preferredApkIndex": 0,
  "additionalSettings": "{\"includePrereleases\":false,\"fallbackToOlderReleases\":true,\"versionDetection\":true,\"autoApkFilterByArch\":true,\"appName\":\"Example App\",\"appAuthor\":\"Example Author\",\"about\":\"Brief description of the app.\"}"
}
```

**Note:** Do not include runtime fields like `installedVersion`, `latestVersion`, `apkUrls`, `lastUpdateCheck`, `releaseDate`, `changeLog`, etc. These are populated by Obtainium automatically.

## License

MIT License – see [LICENSE](LICENSE) for details.
