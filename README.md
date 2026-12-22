# sunbird-plugins

verstummter's [Sunbird](https://github.com/sunbird-tools/sunbird) plugins as a plugin repository:

- [clip-upload](https://github.com/verstummter/clip-upload)
- [music-controls](https://github.com/verstummter/music-controls)
- [notification-volume](https://github.com/verstummter/notification-volume)
- [quick-reply](https://github.com/verstummter/quick-reply)

## Add it

On Sunbird 0.7.2 or newer, go to Settings → Sunbird in Discord, choose Add Repository and enter:

```
verstummter/sunbird-plugins
```

Plugins installed from the repository update through Sunbird's own update check.

## Files

- `external.json` is attached to the latest release, which is what `verstummter/sunbird-plugins` points Sunbird at. It lists where each plugin's wasm lives on its repo's main branch, so it only changes when a plugin is added or removed.
- `index.json` is the same list with each plugin's current version. The plugins read it to tell people who installed from a link that an update is out, so bump the version here when you push a plugin update.
