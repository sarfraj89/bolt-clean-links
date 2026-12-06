# Clean tracking links — a Bolt App

`=clean-links` removes click-tracking parameters from links **on your device**, before you share them in chat, email, docs or an AI prompt.

It is a **Tier 2 transform** App for [Bolt](https://sparcle.app/bolt/) by Sparcle: no commands, no network access, no files. The text never leaves the device.

## What it does

- Strips `utm_*`, `fbclid`, `gclid`, `gbraid`, `wbraid`, `dclid`, `msclkid`, `mc_cid`, `mc_eid`, `igsh`, `igshid`, `yclid`, `ttclid`, `twclid`, `li_fat_id`, `_hsenc`, `_hsmi`, `mkt_tok`
- Keeps real parameters (`id`, `ref`, `q`…) and `#fragments`
- Tidies the leftover `?` or `&`
- Works on one link or a whole pasted list, and removes duplicates
- Offers itself automatically when you paste a tracked link into the launcher

## Example

Input:
```
https://shop.example.com/item?utm_source=news&utm_medium=email&id=42
https://blog.example.com/post?id=7&fbclid=AbC123
https://example.com/page?gclid=XyZ&ref=home#section
```

Output:
```
https://shop.example.com/item?id=42
https://blog.example.com/post?id=7
https://example.com/page?ref=home#section
```

## Who it's for

Anyone who pastes links into Slack, email, docs or AI tools and doesn't want to pass on campaign IDs or click identifiers that tie a visit back to them.

## Install (manual)

1. In Bolt, open **Settings → Desktop App → User Apps** and turn on **Allow User Apps on this device**.
2. Copy `utilities/clean-links.yaml` into Bolt's `user-utils` folder. On Linux:
   ```bash
   cp utilities/clean-links.yaml ~/.local/share/app.sparcle.bolt.enterprise/user-utils/
   ```
3. Click **Reload** (or restart Bolt).
4. In the launcher, type `=clean-links` followed by a link, or just paste a tracked link.

## How it works

A four-stage pipe, using only the built-in transform steps:

1. `replace` removes each tracking parameter together with the `&` that follows it
2. `replace` cleans a dangling `?` or `&` before a `#fragment` or the end of the line
3. `lines` + `trim` split and tidy the input
4. `dedupe` removes links that became identical after cleaning

Regexes use the JavaScript dialect that Bolt's launcher compiles with `new RegExp`.

## Files

```
bolt-app.json               listing, tier, permissions and tests
utilities/clean-links.yaml  the User App (runtime: transform)
README.md                   this file
```

## Tests

`bolt-app.json` has three transform tests:
- removing the first, middle and last parameter
- fragments preserved, and look-alike values (`q=utm`) left alone
- whitespace trimmed and duplicates collapsed

The tests fail if the cleanup step is removed.

## Permissions

| Tier | Permissions |
|------|-------------|
| 2 | `reads_launcher_input`, `copies_to_clipboard` |

No commands, no network, no file access.

## Author

Sarfraj Khan · built while exploring the Bolt Apps ecosystem.

## License

Apache 2.0, the same as [SparcleHQ/bolt-apps](https://github.com/SparcleHQ/bolt-apps).