# Change Log

## Version 3.1.0: December 2, 2026
### New Features
* Decoration property `problem` (`message`, `severity`, `source`, `code`, `codeUrl`, `tags`) to report a matched group in the Problems panel; `message` supports `$0..$n`, `$<name>` and `$$`.
* `hoverMessage` supports `$0..$n`, `$<name>` and `$$` (matched text is escaped).
### Build
* Generate `package.json` from a Liquid template (`scripts/package.liquid.json`) with `scripts/generate.js` (LiquidJS fetched on demand via `npx`) instead of Jinja/Python.
* Replace `scripts/build.sh` with `npm run generate`, `npm run deliver` and `npm run deliver:install`; the version is taken from the current `package.json`.

## Version 3.0.0: October 14, 2026
### New Features
* Toggle button in the Visible, Active and Custom views to show matches by regex, capture group and child regex.
### Fix
* Freeze of the extension host when a settings file is truncated (unterminated string, key or comment).
* Wrong decoration position with an escaped `\|`, with a group inside a repeated group, or with an invalid backreference.
* Duplicated decorations when `regexFlag` does not contain `g` (`g` is now always added).
* `cacheLimit`, `defaultRegexLimit` and `defaultRegexFlag` changes are now applied without reloading.
* Wrong item selected after moving the last entry down.
* `Toggle check all` ignored entries without `active` property.
### Breaking Change
* Capture group positions now use the native `d` regex flag (`indices`).
  A repeated capture group (e.g. `(\w\s)+`) now decorates only its last repetition, as in standard JavaScript.
  To decorate the whole sequence, wrap it: `((?:\w\s)+)`.
### Documentation
* Add "Highlight extra space end of line" example to `examples.md`.
* Replace `.drawio.png` example screenshots with rendered `.png` images.
* Add `generate_images/` HTML/CSS sources and `html_to_png.py` script used to render the example screenshots.
### Major Update
* Complete TypeScript migration with modular architecture.
* Refactored from single JavaScript file to organized TypeScript modules.
* Improved type safety with strict TypeScript mode.

## Version 2.3.3: November 30, 2025
### Fix
* Parsing regex setting error.

## Version 2.3.2: November 30, 2025
### Enhancements
* Add an `Edit` button to the parsing regex setting error.

## Version 2.3.1: July 20, 2025
### Fix
* Default example.
* Named group parsing.

## Version 2.3.0: July 06, 2025
### New Features
* Add `visible` treeView.
* Add `customs` treeView.

## Version 2.2.2: February 19, 2025
### Enhancements
* New method for use global tree manager with user/remote setting.

## Version 2.2.1: February 17, 2025
### Fix
* Readme default example.

## Version 2.2.0: February 17, 2025
### Enhancements
* Use global tree manager with user/remote setting.

## Version 2.1.2: February 10, 2025
### Fix
* Usage of backreferences.

## Version 2.1.1: February 04, 2025
### Fix
* Usage of named backreferences.

## Version 2.1.0: January 31, 2025
### New Features
* Add `highlight.regex.clear.cache` command
* Add `highlight.regex.refresh` command

## Version 2.0.4: November 07, 2024
### Enhancements
* Sort active treeview correctly.
### Fix
* Minimum vscode version.

## Version 2.0.3: November 06, 2024
### Fix
* For loop without counter.

## Version 2.0.2: November 04, 2024
### Fix
* Update tree active at update editor event.

## Version 2.0.1: November 04, 2024
### Enhancements
* Readme tree delete demo.
### Fix
* Copy to global.

## Version 2.0.0: October 10, 2024
### New Features
* New icon.
* Add `treeView` manager.
### Enhancements
* Quickpick now have a section for `active` editor.
* Zindex for the css background properties.
### Fix
* Quickpick without name and regex.

## Version 1.5.0: September 29, 2024
### New Features
* Add `highlight.regex.choose.names` command for quickpick regex by name.
* Add `name` setting in `regexes` object.
* Add `description` setting in `regexes` object.
* Add `active` setting in `regexes` object.

## Version 1.4.3: September 18, 2024
### Fix
* Decorations artifacts.

## Version 1.4.2: September 18, 2024
### Fix
* Order of decoration index.

## Version 1.4.1: September 18, 2024
### Fix
* Old decorations at update event.

## Version 1.4.0: September 16, 2024
### Update
* Rename `highlight.regex.timeout` setting to `highlight.regex.delay`.
* Remove delay at change visibility event.
* `regex` setting accept array of strings.
* Examples.
* README.
### New Features
* Use vscode log in output channel.
* Add `languageRegex` setting in `regexes` object.
* Add `filenameRegex` setting in `regexes` object.
* Add automatic `z-index` level css for background.

## Version 1.3.1: September 9, 2024
### Fix
* Cache with toggle command.

## Version 1.3.0: September 9, 2024
### New Features
* Cache decorations.
* Cache limit setting `highlight.regex.cacheLimit`.

## Version 1.2.2: July 11, 2024
### Update
* README: Demo gif.

## Version 1.2.1: July 10, 2024
### Fix
* Gave nested regexes higher priority on decorations.
* Reset limit regex each search.

## Version 1.2.0: January 16, 2024
### New Features
* Scope settings `highlight.regex.machine.regexes` and `highlight.regex.workspace.regexes`.
* Toggle scope commands `highlight.regex.toggle`, `highlight.regex.global.toggle`, `highlight.regex.machine.toggle`, `highlight.regex.workspace.toggle`.

## Version 1.1.0: January 08, 2024
### New Features
* Property hoverMessage.

## Version 1.0.0: August 19, 2023
### New Features
* Use name capture group like index.
### Fix
* Capture group not preceded by another capture group.

## Version 0.4.3: April 20, 2023
### Update
* Examples.
* README.

## Version 0.4.2: January 26, 2023
### New Features
* Add error popup when your configuration is bad.

## Version 0.4.0: April 27, 2022
### Enhancements
* Rename `languages` in `highlight.regex.regexes` setting to `languageIds`.
* Remove `highlight.regex.showReadme` command.