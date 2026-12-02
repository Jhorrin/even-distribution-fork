# Even Distribution Fork — Translation testing

This is the `translation-testing` branch, based on version 2.2.4, for translators to try the localisation changes and report problems before integration into `main`. The mod version in `info.json` is 2.2.4.

This branch adds 22 English locale entries for the remaining settings text, units and nutrient destination dialog. Lua syntax and locale checks passed, including comparisons of English GUI text and switch callbacks with and without GUI Unifier. In-game translation testing is pending.

A fork of [Even Distribution by 321freddy](https://github.com/321freddy/even-distribution) for Factorio 2.1. It distributes items across machines with Ctrl + click-drag and moves unneeded inventory items into nearby machines with Shift + C.

[**Mod guide**](https://jhorrin.github.io/even-distribution-fork/)

This repository contains the Even Distribution Fork 2.2.4 source. See [changelog.txt](changelog.txt) for changes and the [Factorio Mod Portal](https://mods.factorio.com/mod/even-distribution-fork) for published releases.

The original mod is listed under the GNU Lesser General Public License v3.0 on the [Factorio Mod Portal](https://mods.factorio.com/mod/even-distribution). See [COPYING.LESSER](COPYING.LESSER) and [COPYING](COPYING) for the license texts.

## Translations

Copy [locale/en/even-distribution.cfg](locale/en/even-distribution.cfg) to `locale/<language-code>/even-distribution.cfg`, for example `locale/cs/even-distribution.cfg` for Czech. Save it as UTF-8 and translate the text after each `=`. Existing translations can add just the missing entries. Factorio falls back to English for entries without a translation.

Keep section names, keys, parameters such as `__1__`, `__2__` and `__CONTROL__inventory-cleanup__`, and rich-text tags such as `[img=utility/warning_icon]`. Translate text inside formatting tags and plural alternatives, preserving their syntax. Use `\n` for line breaks within an entry. Labels, tooltips and the module and nutrient dialogs all use these locale entries. New interface text should get an English locale entry and be referenced from Lua as `{"section.key"}`.

### Trying this branch

Download this branch using **Code → Download ZIP**. Extract it and name the folder `even-distribution-fork_2.2.4`, with `info.json` directly inside. Move the installed Even Distribution Fork ZIP or folder out of your Factorio mods directory, then put this test folder there.

Add your language file under `locale/<language-code>/even-distribution.cfg` and restart Factorio after each locale edit. When loading an existing save, close and reopen the Even Distribution settings window to rebuild its labels. Check the settings window, advanced order switches, tooltips, unit labels, and the module and nutrient destination dialogs in your language.

Submit translations and fixes as pull requests targeting `translation-testing`. Include the game language and a screenshot or reproduction steps for missing text, clipped labels or other problems. Once testing is satisfactory, the changes can be integrated into `main`.
