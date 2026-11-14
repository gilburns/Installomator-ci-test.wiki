# Label Lint Rules

Every pull request that adds or changes a label in `fragments/labels/` is checked by `utils/lint_label.sh`. New and modified labels get the same checks: when you edit a label, please fix what the linter reports in that file, even if it was there before.

You can run the same checks before you open a pull request:

```sh
utils/lint_label.sh fragments/labels/<label>.sh
```

Each finding looks like this:

```
fragments/labels/arcbrowser.sh:5: ERROR: IGNORECASE is ignored by macOS awk, ... [awk-ignorecase]
```

That is the file, the line number, the level, the message, and the rule name in brackets. Find the rule name on this page for more detail.

| Level | Meaning |
|---|---|
| **ERROR** | The pull request check fails. Fix it before the PR can be merged. |
| **WARN** | Should be fixed; maintainers will usually ask about it. |
| **INFO** | A suggestion. Fix it if it applies. |

Pull requests also run two checks that are not part of the linter, **Line endings** and **Generated files**. Their messages have no rule name in brackets; see [Other pull request checks](#other-pull-request-checks) at the end of this page.

---

## Formatting

These follow the repository's `.editorconfig`. An EditorConfig plugin for your editor handles most of them automatically.

### crlf
**ERROR.** The line ends with a Windows line ending (CRLF). Save the file with Unix (LF) line endings.

### tab
**ERROR.** The line contains a tab. Indent with spaces, 4 per level.

### trailing-whitespace
**ERROR.** There are spaces or tabs at the end of the line. Remove them.

### final-newline
**ERROR.** The file does not end with a newline. The last line (`    ;;`) must be followed by exactly one newline.

### indent
**ERROR** when a body line is not indented at all; **WARN** when the indent is not a multiple of 4. Every line after the label name is indented 4 spaces, plus 4 more for each nested level (`if`, `for`, and so on).

### label-end
**ERROR** when the last line is not exactly four spaces followed by `;;`; **WARN** when there are blank lines after it.

```sh
    expectedTeamID="ABCDE12345"
    ;;
```

### comments
**WARN.** Labels do not carry comments. Installomator.sh contains every label, so comments make the script longer for everyone. This includes credit lines (see CONTRIBUTING.md), commented-out code, and comments at the end of a line. Put explanations in the pull request description instead.

---

## Label structure

### shebang
**ERROR.** The file starts with `#!`. A label is a `case` branch inside Installomator.sh, not a standalone script, so remove that line.

### header-format
**ERROR.** The label name lines are not in the expected form. The first lines of the file are the label name and any aliases, with no indentation and no spaces:

```sh
myapp)
```

or, with aliases:

```sh
myapp-alias|\
myapp)
```

### label-name
**ERROR.** Label names may only contain lowercase letters `a-z`, digits `0-9`, `-` and `_`.

### label-body
**ERROR.** The file has a label name but nothing after it.

### file-name
**WARN.** The file name does not match any label name in its header. Name the file after the label: `myapp)` belongs in `fragments/labels/myapp.sh`. A file named after one of its aliases is fine.

### syntax
**ERROR.** The label does not parse as zsh. The message shows the error zsh reported. Look for unbalanced quotes, parentheses, `if`/`fi` or `$( )`.

---

## Variables

### required
**ERROR.** One of the required variables is missing: `name`, `type`, `downloadURL` or `expectedTeamID`.

### appnewversion
**WARN.** `appNewVersion` is not set. Without it, Installomator cannot tell whether an update is needed and has to download the app every time. Maintainers expect it, so if the vendor really offers no way to find the latest version, explain that in the pull request.

### type
**ERROR.** `type` is not one of the supported values: `dmg`, `pkg`, `zip`, `tbz`, `bz2`, `pkgInDmg`, `pkgInZip`, `appInDmgInZip`, `pkgInDmgInZip`, `updateronly`. The values are case-sensitive (`pkgInDmg`, not `pkgindmg`), and there must be nothing else inside the quotes.

### team-id
`expectedTeamID` must be the 10-character Team ID from the vendor's signing certificate.

- **WARN** when the value is not 10 characters. Check the signature and use the ID shown in parentheses:
  - app: `spctl -a -vv /Applications/MyApp.app`
  - pkg: `spctl -a -vv -t install MyApp.pkg`

  Only a few older certificates have no Team ID in parentheses and use another value.
- **WARN** when the value is not in double quotes: `expectedTeamID="ABCDE12345"`.
- **INFO** for `"Software Update"`, which is only correct for pkgs signed by Apple.

### multiline-assignment
**ERROR** for `name`, `type`, `downloadURL`, `appNewVersion`, `expectedTeamID`, `archiveName`, `appName` and `packageID`; **WARN** for other variables. The assignment continues onto the next line with `\`. Tools that read labels look at one line per variable, so put the whole assignment on one line.

### array
**WARN** for `blockingProcesses` and `curlOptions`; **INFO** for `updateToolArguments` and `CLIArguments`. These are arrays:

```sh
blockingProcesses=( "MyApp" "MyApp Helper" )
```

### https
**WARN.** `downloadURL` uses `http://`. Use `https://` if the vendor offers it.

### packageid
**WARN.** `packageID` is set on a drag-and-drop type (`dmg`, `zip`, `tbz`, `bz2`, `appInDmgInZip`). It is only needed for pkg installs that do not place an app in `/Applications`.

### archivename
**WARN.** `archiveName` is set after `downloadURLFromGit`. `downloadURLFromGit` uses `archiveName` to pick the release file, so set it first.

### appcustomversion
**WARN.** Write `appCustomVersion` as a one-line function:

```sh
appCustomVersion(){ defaults read "/Library/MyApp/Info.plist" CFBundleShortVersionString }
```

### arch
**ERROR** when an `arm64` branch has no `else`/`elif`, so Intel Macs are not handled. Add an Intel branch, or for Apple Silicon-only apps, stop with a clear error:

```sh
if [[ $(arch) == "arm64" ]]; then
    downloadURL="https://example.com/MyApp-arm64.dmg"
elif [[ $(arch) == "i386" ]]; then
    downloadURL="https://example.com/MyApp-x86_64.dmg"
fi
```

```sh
if [[ $(arch) == "arm64" ]]; then
    downloadURL="https://example.com/MyApp-arm64.dmg"
else
    cleanupAndExit 95 "MyApp requires Apple Silicon" ERROR
fi
```

**INFO** when `uname -m` is used: other labels use `$(arch)` as above.

---

## Commands that do not work on every supported macOS

Installomator supports macOS 10.14 and later, and runs labels with the tools built into macOS. These commands are missing, behave differently, or are deprecated on some of those versions.

### jq
**ERROR.** `jq` is only included with macOS 15 and later. Use Installomator's `getJSONValue`:

```sh
appNewVersion=$(getJSONValue "$json" "version")
```

### python
**ERROR.** Python was removed from macOS in 12.3. Use `getJSONValue`, `xpath` or `sed`.

### perl-ruby
**WARN.** Perl and Ruby are deprecated in macOS and may be removed. Use `sed -E`, `awk` or zsh.

### xpath
Installomator has its own `xpath` function that handles the argument change in macOS 11.

- **WARN** for `/usr/bin/xpath`: call `xpath` instead.
- **ERROR** for `xpath -e`: it fails on macOS 10.15 and earlier. Call `xpath` without `-e`; the wrapper adds it when needed.

### plutil-raw
**ERROR.** `plutil -extract ... raw` requires macOS 12 or later. Use `getJSONValue` for JSON, or `defaults read` / `/usr/libexec/PlistBuddy` for plists.

### awk-ignorecase
**ERROR.** `IGNORECASE` only works in GNU awk. macOS awk treats it as an ordinary variable, so the match stays case-sensitive and silently misses, for example, `Location:` when the label expects `location:`. Compare with `tolower()` instead:

```sh
# misses "Location:" on macOS
awk 'BEGIN{IGNORECASE=1}/^location:/{print $2}'
# works everywhere
awk 'tolower($1)=="location:"{print $2}'
```

### awk-gensub
**ERROR.** `gensub()` only exists in GNU awk. Use `sub()`/`gsub()` or `sed -E`.

### grep-p
**ERROR.** `grep -P` (Perl regular expressions) does not exist in macOS grep. Use `grep -E` or `sed -E`.

### sed-r
**WARN.** Use `sed -E` for extended regular expressions; `-E` is the form every macOS version supports.

### sed-i
**WARN.** `sed -i` edits files in place, and its syntax differs between macOS and Linux. Labels should not need to edit files.

### readlink
**ERROR.** `readlink -f` and `realpath` are missing on older macOS. Use the zsh `:A` modifier: `${path:A}`.

### date-d
**ERROR.** `date -d` only exists on Linux. On macOS use `date -j -f <input format> <string> +<output format>`.

### head-negative
**ERROR.** `head -n -1` (a negative count) only works on Linux. To drop the last line, use `sed '$d'`.

### tac
**ERROR.** `tac` does not exist on macOS. Use `tail -r` to reverse lines.

### curl-option
**ERROR.** The label uses a curl option that is newer than the curl in macOS 10.14 (7.54): `--fail-with-body`, `--retry-all-errors`, `--no-progress-meter` or `%{json}`. Remove it or use an older equivalent.

### base64
**WARN.** `base64 -d` is not accepted on older macOS. Use `base64 -D`.

---

## Behavior and safety

### exit
**ERROR.** Do not call `exit` in a label. Use `cleanupAndExit` so Installomator can clean up and log the reason:

```sh
cleanupAndExit 95 "Could not determine the download URL" ERROR
```

### eval
**ERROR.** Do not use `eval` or `source` in a label. Never run text downloaded from a vendor as code.

### local
**WARN.** `local` only works inside a function. Remove it at label level.

### curl-fail
**INFO.** `curl` without `-f`/`--fail` treats an HTTP error page as content, so a 404 page can end up parsed as a version number or URL. Add `-f`, for example `curl -fsL`.

### github-api
**INFO.** For apps released on GitHub, consider Installomator's `downloadURLFromGit` and `versionFromGit` instead of calling the GitHub API directly.

---

## Other pull request checks

These messages come from the pull request workflow itself rather than from `utils/lint_label.sh`. Each one fails its check.

### Line endings

This check looks at every text file the pull request changes outside `fragments/labels/` (labels get the same checks from Label lint). Images and other binary files are skipped.

**"The file does not end with an LF control character."**
The last line of the file has no newline after it. Add one. An editor with EditorConfig support does this automatically, because the repository's `.editorconfig` sets `insert_final_newline = true`.

**"The file contains CRLF line endings; use LF only."**
The file was saved with Windows line endings. Change your editor's line-ending setting to LF (Unix) and save the file again. On Windows, `git config core.autocrlf input` stops Git from converting line endings to CRLF when it checks files out.

### Generated files

**"Installomator.sh is generated by utils/assemble.sh and must not be edited in a pull request."** (the same message appears for `Labels.txt`)

`Installomator.sh` and `Labels.txt` are built from the files in `fragments/` and regenerated by the maintainers, so changes made directly to them are overwritten. Put your change in the matching fragment instead (labels go in `fragments/labels/<label>.sh`), and restore the two generated files to their state on Installomator's `main` branch. For example, if `upstream` is your Git remote for Installomator/Installomator:

```sh
git fetch upstream
git checkout upstream/main -- Installomator.sh Labels.txt
git commit -m "Revert generated files"
```

Running `utils/assemble.sh` locally to test is fine; just do not commit the regenerated files. The only pull requests allowed to change them are the automated `auto/assemble-*` pull requests opened from the Installomator repository itself.

### Unexpected file in fragments/labels

**"Unexpected file in fragments/labels (labels must be fragments/labels/&lt;label&gt;.sh)"**

Only label files belong in `fragments/labels/`, and each must be named `<label>.sh` using letters, digits, `.`, `_` and `-`. Remove or move the file the message names. The other labels in the pull request are still linted, so their results are shown as well.

### Expected a pull request merge commit

The check could not find the test merge of your branch into `main` that GitHub normally prepares for a pull request. This is rare. Update your branch from `main`, resolve any merge conflicts, and push again.
