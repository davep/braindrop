# Braindrop ChangeLog

## v1.1.2

**Released: 2026-12-03**

- Fixed the potential for duplicate IDs being downloaded from the
  raindrop.io API. ([#210](https://github.com/davep/braindrop/pull/210))

## v1.1.1

**Released: 2026-08-06**

- Fixed a crash when cancelling the Wayback lookup.
  ([#204](https://github.com/davep/braindrop/pull/204))

## v1.1.0

**Released: 2026-05-15**

- Added `JumpToNavigation`, `JumpToRaindrops` and `JumpToDetails` commands
  for quickly jumping between the 3 main panels.
  ([#201](https://github.com/davep/braindrop/pull/201))

## v1.0.0

**Released: 2025-12-16**

- Made some cosmetic changes to the raindrop input dialog.
  ([#194](https://github.com/davep/braindrop/pull/194))

## v0.13.0

**Released: 2025-11-03**

- Added `--theme` as a command line switch.
  ([#190](https://github.com/davep/braindrop/pull/190))
- Deduplicated tag suggestions in the raindrop editor dialog (so now things
  like `AI` vs `ai` won't be seen as different suggestions).
  ([#191](https://github.com/davep/braindrop/pull/191))

## v0.12.0

**Released: 2025-10-21**

- Sorted tag suggestions in the raindrop editing dialog.
  ([#185](https://github.com/davep/braindrop/pull/185))
- Added some colour to the tag suggestions to better emphasise the
  difference between suggestions from tags used by the user before and
  never-before-used tags.
  ([#185](https://github.com/davep/braindrop/pull/185))

## v0.11.0

**Released: 2025-09-23**

- Expanded the tag suggestions to ensure that the "new" suggestions from
  `raindrop.io` are shown.
  ([#180](https://github.com/davep/braindrop/pull/180))

## v0.10.0

**Released: 2025-09-04**

- Migrated from `rye` to `uv` for development management.
  ([#166](https://github.com/davep/braindrop/pull/166))
- Added Python 3.14 as a tested/supported Python version.
  ([#168](https://github.com/davep/braindrop/pull/168))
- Fixed a bug where collection titles weren't being escaped to make them
  Textual-friendly. (with thanks to
  [@anuarkaliyev23](https://github.com/anuarkaliyev23):
  [#172](https://github.com/davep/braindrop/pull/172))
- Changed compact mode so that it only shows the first physical line of the
  excerpt, unwrapped, in the list, as opposed to each physical line
  unwrapped. ([#175](https://github.com/davep/braindrop/pull/175))

## v0.9.0

**Released: 2025-08-12**

- Pinned to Python 3.12 or later.
  ([#160](https://github.com/davep/braindrop/pull/160))

## v0.8.2

**Released: 2025-05-09**

- Fixed clash with Textual's newly-introduced `compact` reactive.
  ([#156](https://github.com/davep/braindrop/pull/156))

## v0.8.1

**Released: 2025-05-06**

- Fixed <kbd>Enter</kbd> not visiting the raindrop link any more.
  ([#154](https://github.com/davep/braindrop/pull/154))

## v0.8.0

**Released: 2025-05-01**

- Added support for rebinding the keys for application commands.
  ([#152](https://github.com/davep/braindrop/pull/152))
- Added `--bindings` as a command line switch.
  ([#152](https://github.com/davep/braindrop/pull/152))
- Added `--help` as a command line switch.
  ([#152](https://github.com/davep/braindrop/pull/152))
- Added `--license` as a command line switch.
  ([#152](https://github.com/davep/braindrop/pull/152))
- Added `--version` as a command line switch.
  ([#152](https://github.com/davep/braindrop/pull/152))

## v0.7.3

**Released: 2025-04-27**

- Fixed some typos (with thanks to [@kianmeng](https://github.com/kianmeng):
  [#141](https://github.com/davep/braindrop/pull/141))
- Unpinned Textual. ([#145](https://github.com/davep/braindrop/pull/145))
- Fixed the raindrop details panel going empty on a redownload.
  ([#138](https://github.com/davep/braindrop/issues/138))

## v0.7.2

**Released: 2025-02-16**

- Pinned Textual to v1.0.0 for now; as v2.x has introduced some instability.

## v0.7.1

**Released: 2025-01-28**

- Extended the disabling of edits to any Raindrop associated with a file
  that has been uploaded to `raindrop.io`. In testing it seems the data loss
  happens with any Raindrop with an `up.raindrop.io` domain.
  ([#128](https://github.com/davep/braindrop/pull/128) in support of
  [#123](https://github.com/davep/braindrop/issues/123))

## v0.7.0

**Released: 2025-01-27**

- Tag suggestions displayed below the tag input field in the raindrop
  editing dialog now style locally-known tags differently from suggestions
  that haven't ever been used by the user.
  ([#115](https://github.com/davep/braindrop/pull/115))
- Fixed focus getting lost for a moment if it was within the details panel
  and the details panel was closed.
  ([#114](https://github.com/davep/braindrop/issues/114))
- Temporarily disabled the ability to edit a Raindrop that is an uploaded
  image type. ([#124](https://github.com/davep/braindrop/pull/124) in
  support of [#123](https://github.com/davep/braindrop/issues/123))

## v0.6.1

**Released: 2025-01-15**

- Made the code that loads a group's collections more defensive, hopefully
  to fix a crash one person was reporting.
  ([#106](https://github.com/davep/braindrop/pull/106))

## v0.6.0

**Released: 2025-01-14**

- Fixed the count of collections within a group when there is a hierarchy of
  collections in that group.
  ([#86](https://github.com/davep/braindrop/issues/86))
- Free text search now also looks in the link of a raindrop.
  ([#96](https://github.com/davep/braindrop/pull/96))
- Free text search now also looks in the domain of a raindrop.
  ([#96](https://github.com/davep/braindrop/pull/96))
- Added raindrop types to the navigation panel.
  ([#100](https://github.com/davep/braindrop/pull/100))

## v0.5.0

**Released: 2025-01-11**

- Fixed title and excerpt content not fully showing if there was text
  wrapped in square brackets within them.
  ([#64](https://github.com/davep/braindrop/issues/64))
- Added <kbd>#</kbd> as an alternative key for pulling up the tag search in
  the command palette. ([#71](https://github.com/davep/braindrop/pull/71))
- Added collection suggestions to the raindrop edit dialog.
  ([#73](https://github.com/davep/braindrop/pull/73))
- Added handling of the Raindrop.IO API rate limit when downloading all the
  data. ([#22](https://github.com/davep/braindrop/issues/22),
  [#72](https://github.com/davep/braindrop/issues/72))
- Fixed a problem where groups were showing the total collection count
  rather than the count of collections in that group.
  ([#77](https://github.com/davep/braindrop/issues/77))
- Fixed a crash after a redownload after a populated collection has been
  deleted. ([#79](https://github.com/davep/braindrop/issues/79))

## v0.4.0

**Released: 2025-01-09**

- Updated the help screen so that the command table shows the command name
  first. ([#53](https://github.com/davep/braindrop/pull/53))
- Updated the help screen so that the commands are sorted by the command
  name. ([#53](https://github.com/davep/braindrop/pull/53))
- Various cosmetic tweaks to the help screen.
  ([#53](https://github.com/davep/braindrop/pull/53))
- Notes are now rendered as a Markdown document.
  ([#60](https://github.com/davep/braindrop/pull/60))
- Fixed a crash caused by Raindrop sometimes including collections without
  parents in the list of child collections.
  ([#61](https://github.com/davep/braindrop/pull/61))

## v0.3.0

**Released: 2025-01-08**

- Fixed doubling-up of the raindrop details panel's help when the raindrop's
  tags have focus. ([#39](https://github.com/davep/braindrop/issues/39))
- Added a `Visit Link` command to the command palette.
  ([#43](https://github.com/davep/braindrop/pull/43))
- Added <kbd>v</kbd> as a global key for visiting a currently-highlighted
  link. ([#43](https://github.com/davep/braindrop/pull/43))
- Added public/private icons to the raindrops list.
  ([#48](https://github.com/davep/braindrop/pull/48))
- Added public/private icons and the collection name to the raindrop detail
  view. ([#48](https://github.com/davep/braindrop/pull/48))
- Fixed a trashed raindrop, while still in trash, thinking its collection is
  the last collection it was in.
  ([#47](https://github.com/davep/braindrop/issues/47))
- Made compact mode sticky.
  ([#51](https://github.com/davep/braindrop/pull/51))

## v0.2.0

**Released: 2025-01-05**

- Small tweaks to the styling of the raindrop details panel.
  ([#30](https://github.com/davep/braindrop/pull/30))
- Improved the way the age and the tags share the line in the raindrops view
  widget. ([#31](https://github.com/davep/braindrop/pull/31))
- Improved the styling of the main panels.
  ([#34](https://github.com/davep/braindrop/pull/34))
- Existing data is now shown a wee bit earlier on startup.
  ([#37](https://github.com/davep/braindrop/pull/37))

## v0.1.1

**Released: 2025-01-04**

- Fixed unnecessary error notifications when asking raindrop.io for
  suggestions for an URL that isn't really an URL.
  ([#21](https://github.com/davep/braindrop/pull/21))
- Suggested URL when making a new raindrop is now taken from the first line
  of the clipboard, ignoring any other text.
  ([#21](https://github.com/davep/braindrop/pull/21))

## v0.1.0

**Released: 2025-01-03**

- Added the ability to add a raindrop. ([#2](https://github.com/davep/braindrop/pull/2))
- Added the ability to edit a raindrop. ([#2](https://github.com/davep/braindrop/pull/2))
- Added the ability to delete a raindrop. ([#2](https://github.com/davep/braindrop/pull/2))
- Changed the redownload decision to work off last update rather than last
  action. ([#2](https://github.com/davep/braindrop/pull/2))

## v0.0.2

**Released: 2024-12-31**

- Initial pre-release version; a read-only client to test and show off the
  UI.

## v0.0.1

**Released: 2024-11-28**

- Initial placeholder package to test that the name is available in PyPI.

[//]: # (ChangeLog.md ends here)
