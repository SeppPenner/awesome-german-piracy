# Project rules for Claude

## What this is

awesome-german-piracy is a curated "awesome list" of (mostly German) piracy related sites, plus a
small .NET console tool that keeps the list sorted. The list is the product, the tool is a helper.

- `README.md`: the index page, with the all-contributors section and the links to the category pages.
- `Pages/*.md`: one Markdown page per category (movies, music, eBooks, ...). `Links.md` is the flat
  link list.
- `LinkSorter/`: the helper. `LinkSorter/src/LinkSorter/LinkSorter.csproj` is a `net11.0` console app
  (`OutputType` `Exe`) that sorts the links in the `Pages` folder. `LinkSorter/Setup/` is its Inno
  Setup installer. `Binary/` holds the prebuilt `LinkSorter.exe` and `SortAllLinks.bat`.
- There are two changelogs: `Changelog.md` for the list, `LinkSorter/Changelog.md` for the tool.

## Build

The list needs no build. For the tool:

```powershell
dotnet build LinkSorter/src/LinkSorter.sln -c Release
```

- `NuGetAudit` and `NuGetAuditMode=all` are on, versions come from `GitVersion.MsBuild` out of the
  git tags.
- `Binary/SortAllLinks.bat` runs the built `LinkSorter.exe` against `../Pages` to re-sort the pages.

## Code conventions (LinkSorter)

- File header `<copyright ... company="Hämmer Electronics">` block, file-scoped namespace, XML doc
  comments. `Nullable` and `ImplicitUsings` on. Follow `LinkSorter/src/.editorconfig`.

## Known quirks

- **The prebuilt `LinkSorter.exe` in `Binary/` is checked in.** Keep it and the sorted `Pages` in
  step when the tool or the links change.
- **The all-contributors block in `README.md` is machine maintained.** Do not hand edit the badge or
  the contributor table markers.
- **This is a link list.** Adding or removing links is editorial, keep the per page format consistent.

## Releasing

1. Make the change.
2. Add an entry at the top of the matching `Changelog.md` (list or tool).
3. Commit that, tag the commit with the plain version number (no `v` prefix), push the commits and
   the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
