# NOTT for Windows Terminal

Nótt, Rökkr and Dagr, the dark, graphite and light variants of [NOTT theme](https://github.com/nott-theme/nott), for Windows Terminal.

<!-- screenshot -->

## Install

In Settings, select Open JSON file. Add the three objects from `nott.json` to `schemes` and save. Choose a scheme under your profile’s Appearance > Color scheme and click Save.

## Manual install

1. Open Settings > Open JSON file. For the stable Store release, this opens `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`.
2. Find the top-level `"schemes"` array. If absent, add `"schemes": []` at the top level.
3. Copy the contents between the outer brackets of `nott.json` into that array. Separate objects with commas.
4. Set `"colorScheme"` to `"NOTT Nótt"`, `"NOTT Rökkr"` or `"NOTT Dagr"` in the desired profile under `profiles.list`.
5. Save `settings.json`.

## Contributing

Issues and pull requests are welcome. The colours come from the palette in [nott-theme/nott](https://github.com/nott-theme/nott), so a colour change starts there.

## License

[MIT](./LICENSE)
