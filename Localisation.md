# Game language and launcher language

Two separate settings: the language Roblox renders the game in, and the language Luckstrap itself uses.

## Forcing the game language

Settings → Behaviour → Force game language.

The option edits the launch arguments: launching from the website puts `gameLocale:<language>` on the command line, and Luckstrap copies that value into `robloxLocale`.

It applies only to launches from the Roblox website. Launches from Luckstrap's favourites or recently played have no `gameLocale` on the command line.

## Launcher language

Settings → Appearance → Language.

"System default" follows the Windows display language and updates when you switch back to it. The choice is saved in `Settings.json` under `Locale`.

Language files live in `Bloxstrap/Resources/Strings.*.resx`: `Strings.resx` is the English source, `Strings.zh-CN.resx` is kept as a complete mirror, and the other locales translate as much as they can. Any key a locale does not have falls back to English, so a partial translation is still useful.

### Translating

1. Run the coverage report to see which keys a language is missing:

   ```
   python Scripts/Translations/check.py .
   ```

2. Copy the missing `<data name="...">` entries from `Strings.resx` into `Strings.<locale>.resx` and translate the values. Keep placeholders like `{0}` and `{1}` unchanged, and keep markdown links intact.
3. Run the report again; it fails on empty values or keys that do not exist in `Strings.resx`, so stale or broken entries are caught before a pull request.
4. Send the changed `.resx` file as a pull request. `Strings.Designer.cs` does not need to be touched for existing keys.

`Scripts/Translations` also has helpers used by maintainers: `add_strings.py` adds new keys to the English, Simplified Chinese and Designer files in one go, `apply_locale_strings.py` applies a JSON map of translations to locale files, and `fill_zh_hant.py` fills missing Traditional Chinese entries from the Simplified Chinese ones.

### Adding new strings to the code

New interface text must be added to both `Strings.resx` and `Strings.zh-CN.resx`, plus a matching property in `Strings.Designer.cs`. The `Bloxstrap.Tests` project checks that the two key sets match, so a key added to only one side fails the build.

## Still the wrong language in game

First confirm the game was launched from the website. If the website itself shows the wrong language, change the language setting at the bottom of the Roblox site and launch again.
