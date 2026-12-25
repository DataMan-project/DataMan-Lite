# DataMan Lite — Features and Settings

`com.dataman.filemanager.lite`  
**Platform:** Android 8.0+ (minSdk 26), targetSdk 34, compileSdk 34  
**UI languages:** English, Русский, Deutsch, Français, Español, 中文 (6 complete locales)

DataMan Lite is a lightweight version of the DataMan file manager for Android. It includes a two-pane file manager, built-in editors, an archiver, a viewer, search, cleaner, FTP/Wi-Fi transfer, themes, and mods. Lite omits heavier subsystems that require separate permissions or dependencies (Shizuku, Termux/terminal, Android system trash, grid mode, and others); see [Lite limitations](#18-lite-limitations-differences-from-full-dataman) for the differences.

This document describes features present in DataMan Lite.

## 1. Main screen and navigation

### Top bar

- **“..”** — go up one level.
- **Current folder path** — tap to enter a path, including paths in remote FTP/Wi-Fi trees.
- **🏠 Home** — open the Home page.
- **⚙ Settings** — open Options.
- **⟳ Refresh** — reload the current folder.
- In two-tree mode:
  - **“=”** — remember the current panel address for the second tree.
  - **“»” / “«”** — switch the active tree.
  - **“FTP”** — switch between the local tree and the server (while using the FTP client).
  - **“⇄ Wi-Fi”** — enter the neighboring device’s Wi-Fi tree (while using a Wi-Fi tree).

### Action bar

A vertical or horizontal row of buttons (a column in compact landscape): **Editor (✎)**, **Clear cache (🧹)**, **Search (🔍)**, **Sort (⇅)**, **Create (+)**, **Select (☑)**, **Rename (✏)**, **Move (✂)**, **Copy/Paste (📋)**, **Delete (🗑)**, **Quick jump (⭐)**, and **Cancel operation (✖)**. Wi-Fi and FTP buttons appear in the function row only when the corresponding feature is enabled in settings.

### Two trees (dual-pane mode)

- Enable **Options → Tree and panels → Two trees** (off by default; high memory use).
- Each panel has its own path. Switch panels with **“»” / “«”** or swipe if panel swiping is enabled.
- Copy or move between panels using the **Copy…** or **Move…** menus.
- **“=”** remembers the address in the second tree.

### Home page

Home opens at launch (on by default) or from the 🏠 button. Its section order is configurable with ▲/▼ arrows, and each section can be disabled. All seven sections are enabled by default:

1. **Recent files** — remembers 20 files by default (5/10/15/20 options); pin or remove individual entries, or clear the list. Files are not deleted.
2. **Storage** — internal storage, detected SD/USB volumes, and **All storage**; volumes show used and free space.
3. **Quick jump** — presets for DCIM, Documents (`Documents`), Downloads (`Download`), Videos (`Movies`), Music (`Music`), Pictures (`Pictures`), **Trash** (`DataMan/Trash`), and **TMP** (`DataMan/tmp`). Trash shows a quick-clean cross when nonempty; TMP shows a warning when temporary items are present.
4. **My folders** — user-added folders; each shows its path and size, with **⟳** to recalculate and **✕** to remove it from the list.
5. **Recent places** — history of opened folders; removing an entry does not touch the folder.
6. **Recently opened documents** — documents opened in the editor (5 remembered by default; 5/10/15/20 options), with pinning and removal.
7. **Functions** — Wi-Fi transfer (if enabled), FTP file transfer (if server or client is enabled), Duplicates (if enabled), Cleaner (if enabled), Settings (unless disabled), and **Download from the Internet…** (always available).

If all sections are disabled, Home displays a hint linking to section settings.

### Slide panel (instead of Home)

Enable **Slide panel instead of Home** (off by default; mutually exclusive with the regular Home page).

- Permanent **Quick jump** bar with eight items in a 2×4 grid: DCIM, Documents, Downloads, Videos, Music, Pictures, Trash, and TMP.
- Appearance: **Stylish** (cards and badges; default) or **Light** (accent headings).
- Function bar position: bottom (default) or top.
- Panel side: left (default) or right.
- Labels below quick-jump icons: off by default.
- Expand sections immediately: off by default (sections are collapsed until tapped).

### Quick jump (⭐)

A separate window listing Internal storage, Storage (`/storage`), detected SD/USB volumes, DCIM, Documents, Downloads, Videos, Music, Pictures, Trash, and TMP.

## 2. File list

- **List (rows)** display mode only.
- Rows show the name, file size, and date/attributes as applicable. Long names have an **ⓘ** button (on by default) to show the full name.
- Display options: bold text (off), file name on its own line (on), name colors by file type (off), hidden files (off), calculate selected size (on; files only, folder sizes are in Properties), open storage when USB is connected (off), and long-name button (on).
- File icons use photo/video thumbnails and APK icons by default; other files use letter/type icons. Lite has no separate icon switch.
- **Row swipes** are on by default, with a separate action for each direction. Defaults: right — Home; left — Home; up/down — None. Actions: None, Switch panel, Up one level, Home, Refresh, or Show/hide hidden files.
- **Swipe to switch panels** is on by default in Tree and panels settings.
- **Left-handed mode** (off) mirrors the control layout.

### Selection

Select files/folders with a long press or checkboxes. The **Select** dialog offers Select all, Select files, Select folders, Select by type, Invert selection, and Clear selection. The status line shows the selected count and, when enabled, the total size of selected files.

## 3. File and folder operations

### Context menu

The menu is opened by long-pressing a row or using its **Actions** button. Items depend on the selection and settings:

- **Open** — open a file/folder. With the archiver enabled, archives open in the built-in archiver; text in the editor; CSV in the table editor; `.dmm` in the mod installer.
- **Open as…** — text, video, music, image, or the system app picker.
- **Edit** — built-in text editor (also works in `Android/data` when the OS grants access).
- **View** — built-in viewer for supported types.
- **Share** — system Share menu for one or multiple files.
- **Install** — APK and XAPK/APKS.
- **Extract…** — a single ZIP/JAR when the archiver is enabled.
- **Send via…** — Wi-Fi or FTP client when an enabled transfer method exists.
- **Pack to ZIP…** — one or more objects.
- **Copy…** — see Copy and move below.
- **Restore / Empty trash** — inside `DataMan/Trash`.
- **Move** — put selected items into the move buffer.
- **Move to panel 1 / panel 2** — when invoked from Home.
- **Delete**, **Rename**, and **Select…** (in the tree).
- **Add desktop shortcut** — one object, when Desktop shortcuts is enabled.
- **Add to My folders** — one folder.
- **Remove from list** — for Home entries; the underlying file/folder is untouched.
- **Properties**.

### Copy and move

**Copy…** opens a dialog with:

- **Copy** — copy to the clipboard; use **Copy/Paste** in the destination folder to paste.
- **Copy path**, **Copy name**, or **Copy path and name**.
- **Copy to panel 1 / panel 2** — directly into an open panel in dual-pane mode.
- **Copy to the neighboring tree**.
- **Copy to another storage** — choose a volume.
- **Copy to DataMan/tmp**.

For **Move**, the first tap puts objects in the move buffer; another tap opens options: Move here; Move here with rename… (one object); Move to the neighboring tree (dual-pane mode); Move to folder… (folder picker); Move to another storage; Move to DataMan/tmp; or Cancel move.

When the destination already contains an object with the same name, the conflict dialog offers **Replace**, **Rename**, **Skip**, **Replace all**, **Rename all (+n)**, and **Skip all**. Long operations show a progress window with pause, resume, and cancel; progress is reported by files and bytes.

### Delete and trash

- With the built-in trash enabled (on by default), the delete dialog offers **Move to trash** (recoverable under `DataMan/Trash`) or permanent **Delete**.
- If trash is disabled, **Move to DataMan/tmp (instead of deleting)** is offered in place of Move to trash.
- Trash can also be emptied from Home.
- **Large deletion warning** is off by default. Select a threshold of 10/50/100/500/1000 MB; exceeding it displays a confirmation with the total size.
- Deleting or opening files in `Android/data` and `Android/obb` has separate warnings; actual access depends on OS restrictions.
- Lite does not include Android’s system trash. Only the built-in `DataMan/Trash` is available.

### Rename

Rename one object with the Rename button/menu. With two or more selected, batch modes are **Find and replace**, **Prefix**, **Suffix**, and **Numbering** (`Name(1).ext`, `Name(2).ext`, … from a chosen starting number); a preview is shown before applying.

### Create

The **Create** dialog has a name field and categories: **Text file** (`txt`, `md`, `log`, `csv`), **Programming file** (`kt`, `java`, `py`, `c`, `cpp`, `cs`, `sh`, `sql`, `go`, `rs`, `bat`), **Web programming file** (`html`, `css`, `js`, `php`, `json`, `xml`), and **Folder**. The create-folder button is also available in the archiver and folder picker.

### Properties, hashes, and paths

Properties for one file/folder show name, path, size, modification date, and permissions. For multiple objects they show count, total size, and common permissions. Storage-volume properties include state, removable/primary/emulated status, UUID, total, free, and used space.

**Hashes…** for a file supports MD5, SHA-1, and SHA-256, with progress, copying hashes, and checking an expected value (paste a hash with an algorithm prefix or as hex). Path actions are **Copy path**, **Copy name**, and **Copy path and name**.

### Cache

**Clear cache** shows the app-cache size/state and lets you open the cache folder or clear it. The cache is also used as a temporary copy for opening files in external apps.

## 4. Search and sorting

### Search by name

- Search-field history stores up to 20 queries and can be cleared.
- Options: **Search in subfolders** (up to 24 levels), **Regular expression** (case-insensitive), and type filter **All / Files / Folders**.
- Masks/globs such as `*.txt` are supported. Search can be cancelled; progress shows Found/checked; results are limited to 300.
- Long-press results to mark them and apply batch actions: Select all, Clear marks, Actions.

### Content search

Enabled with **Content search** (on by default; high load). It has a separate field and extension chips; `txt`, `md`, `log`, `json`, and `xml` are checked by default. **Search inside ZIP** also searches text inside ZIP archives (up to 100 archives, reading up to 200,000 bytes per entry).

Limits: 300 matches; content is read from at most 300 files out of the first 2,000 scanned. Search can be cancelled and shows progress; reaching a limit triggers a warning that results may be incomplete. ZIP matches identify the archive containing the result.

### Sorting

Sort by name (default), name Z–A, date newest/oldest first, size largest/smallest first, or type (extension). Folders are always grouped at the top.

## 5. Archives

### Reading and extraction

- **ZIP/JAR**, including multi-part ZIP; APK/XAPK/APKS open as ZIP containers; password-protected ZIP supports ZipCrypto.
- **7z**, including AES-encrypted archives with a password.
- **TAR**, **TAR.GZ/TGZ**, **TAR.BZ2/TBZ2**, and **TAR.XZ/TXZ**.
- **RAR is not supported**; its library was removed.
- Format detection uses extension and file signature.

### Creating archives

Supported formats: ZIP, JAR, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, and 7z. The packing window supports archive name, destination folder, include subfolders, compression level 0–9, and format. For ZIP/JAR, split volumes can be single-file or 1/5/10/25/50/100/250/500/700 MB, named like `Name.001.zip`; the volumes option is not shown for tar/7z. 7z supports a password (7z encryption); changing format resets the password. Password-protected multi-part ZIP is not supported and displays a message.

Compression levels: 0 means no compression; ZIP uses levels 1–9; 7z uses COPY at 0, LZMA at 1–3, LZMA2 at 4–6, and BZIP2 at 7–9. Progress is shown and can be cancelled; an unfinished archive is deleted on cancel.

**Options → Archiver and trash → Archiver** modes:

- **Minimum** (default) — simple packing window (archive name only, current folder, ZIP format); opens archives in the archiver for viewing, extraction, and editing.
- **Full** — extended packing window with formats, level, volumes, 7z password, and subfolders.
- **Off** — archives are not opened or packed, and archive entries are hidden.

### Archiver (view and edit)

View archive contents, enter folders, sort, show hidden files, preview files, and view object details. Extract the whole archive or selected entries using a destination folder picker, **Last time: …**, and conflict modes: Overwrite, Rename (keep both, suffix `_1`), Extract to a new folder, or Change location.

Edit mode supports adding files; copy/cut/paste; rename; delete; creating folders; saving/rebuilding the archive; and undo. Protected archives prompt for a password with show/hide; a wrong password prompts again. Archiver modes are **Off / Minimum (default) / Full**.

## 6. Text editor

### Opening and modes

Text files open directly, without an intermediate copy. CSV has a separate table editor; PDF/HTML/MD and other supported formats open in the viewer. The editor’s file-size limit is **16 MB**; larger files prompt to open in another app. Binary files show a warning and an **Open as text anyway** choice, unless **Always open as text** is enabled.

Read-only files are identified; use **Save as…** to save edits elsewhere. When editing a temporary cache copy, a warning is shown with a **Save to original** option.

The button panel has **Regular** (default), **Office**, and **Code** layouts. Use the mode button to cycle Regular → Office → Code; long-press it to choose a layout.

### Features and functions

- **File:** Save, Save as…, Share…; Open… from the menu with recent files; Print.
- **Edit:** undo/redo; copy/cut/paste; select all; find and replace (Find next, Previous match, Replace, Replace all); go to line.
- **View:** word wrap (on); syntax highlighting (on); font size A−/A+; scroll handle (thumb only, 5 mm by default; with track; off); handle side (right/left); To text; Markdown preview.
- **Office mode:** bold, italic, normal; font picker (monospace, serif, sans-serif, cursive); font size; left/center/right alignment; numbered and bulleted lists; horizontal line; character table; copy/apply format; statistics (lines, words, characters).
- **Code mode:** comment/uncomment; convert leading tabs to spaces and back; indent/outdent (4 spaces); duplicate/delete/move line; join lines; wrap in brackets; go to matching bracket; select all occurrences of a word; trim trailing/in-line spaces; sort lines; remove duplicates; toggle LF/CRLF; change case; File info.
- **Tabs:** always show tabs (on), arrows at tab edges (on), and Open documents list (on). The list supports save all, close one/all, Save and close, and Close without saving.
- **Recently closed documents** (on): 5 by default (5/10/15/20); reopen or forget an entry, or clear the list.
- **Document recovery** (on) offers to restore open documents and drafts after closing/killing the process.
- **Draft autosave** (off): intervals 1/5/7/10/15/20/30 minutes.
- **Navigation block** (off): movable round cursor dialog; arrows move the cursor, center has Quick actions, and the block can be moved.
- **Editor options (⚙)** (on): font size Small 12 / Regular 14 / Large 18; line spacing Tight / Normal / Loose; word wrap; handle side and style; button-panel position (No buttons / Right / Left / Bottom); panel mode (Regular / Office / Code); syntax highlighting; draft autosave; navigation block controls (on/off, Cursor/Scroll arrows, center Quick actions, block size).
- Closing with unsaved changes offers **Save**, **Don’t save**, or **Stay in editor**. Sharing with unsaved changes shows a warning.
- Bottom summary: cursor position (line/total lines) and statistics.

## 7. CSV/TSV editor

Opens `.csv` and `.tsv` with automatic delimiter detection. The table supports cell selection and **+ Row**, **+ Column**, **− Row**, and **− Column**; the menu can add/remove rows above/below the selected row and columns left/right of the selected column. At least one row and one column are required.

Side menu: New document, Create document, Open, Save, Save as, Share, Find and replace, Preview, Print, Recent documents, Options, Collapse, and Close. Creating/saving uses a folder and file-name picker; unsaved changes trigger a warning. **Edit as text** opens the current table in the text editor.

## 8. Built-in viewer

- **PDF:** PdfRenderer, zoom ±, print, and transition to Edit.
- **HTML:** WebView.
- **Markdown:** rendered as HTML, with word wrap, zoom, edit, and print.
- **CSV/TSV:** table view.
- **Text and code:** selected by extension, including `txt`, `log`, `json`, `jsonc`, `xml`, `ini`, `conf`, `cfg`, `properties`, `yaml/yml`, `toml`, `kt/kts`, `java`, `py`, `c/cpp/h`, `cs`, `js/ts`, `sh/bash/zsh/fish`, `gradle`, `pro`, `sql`, `bat/cmd/ps1`, `rb`, `php`, `go`, `rs`, `swift`, `dart`, `lua`, `pl/pm`, `r`, `scala`, `groovy`, `cmake`, `mk`, `makefile`, `dockerfile`, `cmakelists.txt`, `diff/patch`, `gitignore`, `gitattributes`, `editorconfig`, `env`, `htaccess`, `css`, and others. Features: zoom A−/A+, word wrap, edit, print, binary-file warning, and text-size limit.

**Open as…** offers text, video, music, image, or the system app picker (MIME type).

## 9. Installing APK / XAPK / APKS

- **APK:** install with the system installer; the Install unknown apps permission is required.
- **XAPK/APKS:** built-in installer unpacks the container, detects base and split APKs (and their installation order), checks ABI, and uses safe names; installation runs through `XapkInstallService`.
- **Xiaomi/HyperOS tip:** disable MIUI optimization in Developer options; otherwise installation may succeed but the app may not work.
- Opening an APK/XAPK from the file manager or externally offers installation; related MIME filters are registered in the manifest.

## 10. File transfer

### Wi-Fi (file transfer)

- `DMAN1` protocol over TCP and UDP, port **47890**; discover devices via local-network UDP announcements or enter an address manually.
- **Receive on this device:** generate a six-digit code with `SecureRandom` for the other phone to enter; received files are listed.
- **Send to another device:** search for devices or enter an address, enter the code, and select files.
- **View the remote device’s tree** (Wi-Fi tree) and work with its files in a separate panel.
- Files arrive in the receive folder (`DataMan/tmp` by default); a foreground service and notification are used.
- Off by default (**Wi-Fi: file transfer**). Disabling it stops the service. Works between DataMan devices on the same Wi-Fi network.

### FTP server (phone → computer)

Built-in FTP server with no external libraries; port **2121**, bound only to the local Wi-Fi address; **no TLS** (intended for a home network). Commands: USER/PASS, SYST, FEAT, OPTS UTF8, PWD/CWD/CDUP, TYPE, PASV/EPSV, PORT/EPRT, LIST, NLST, MLSD/MLST, RETR, STOR, APPE, DELE, MKD, RMD, RNFR/RNTO, SIZE, MDTM, NOOP, QUIT. `REST`/resume is unsupported; `AUTH` returns 534.

Login uses a configurable username (default `dataman`) and password. **Anonymous login** is on by default and read-only. The FTP window provides Start/Stop server, Copy address, Open server folder, Server settings (server folder defaults to the `DataMan` root; username, password, anonymous login, read-only mode), and a Last problem line.

Defaults: server off; **FTP: read-only** on. Server settings are read for each session/request, so changing them does not require a restart. A foreground service notification is shown while running.

### FTP client (phone → remote server)

Off by default. **Connection protection (encryption)** (TLS/FTPS) and **Router mode (passive)** are on by default. Server storage is a list of saved sites (address, port, login/password, path) with add/edit/delete/connect actions.

A full address can be entered in the address bar: `ftp://login:password@server:port/path`. The password is not saved; encode special characters `@ : /` as `%40 %3A %2F`.

Supports explicit FTPS (AUTH TLS, port 21) and implicit FTPS (port 990); MLSD/EPSV with fallback to LIST/PASV. In dual-pane remote mode: list and navigate folders; download/upload; create/delete/rename; copy and move between local and remote trees; show progress, pause/cancel, and use Replace all. **Send via… → FTP** uploads selected files to the connected server. The top-bar **FTP** button switches between the local tree and server.

### File receive folder

Default is **`DataMan/tmp`**. Options: `DataMan/tmp`, the `DataMan` folder, `Downloads`, or **Other…** (manual path). Used for Wi-Fi receiving, incoming files via Share (including Bluetooth), fallback downloads, and the default folder in Mods.

### Connect to computer

Built-in help in File transfer explains both FTP directions (computer → phone and phone → computer), network requirements, and steps for Windows/Explorer, an FTP client, and the phone. DataMan does not directly access Windows SMB shares or SFTP.

## 11. Download from the Internet

**Download from the Internet…** is in Home’s Functions section (moved there from Create…). The dialog accepts an HTTP/HTTPS link and optional file name, can paste a link from the clipboard, and can clear the field. The file is saved to the current local folder; if Home or a remote FTP/Wi-Fi panel is open, it goes to the last local folder, or to the receive folder if there is none. On completion, the app displays **Download complete** and the save path (status line and a toast on Home); the file appears in the destination and opens like a regular file.

## 12. Tools: cleaner and duplicates

### Cleaner

Cleans the last opened folder (shown in the window); it does not traverse subfolders. Sections: Empty folders; Large files (10 MB default threshold; options 1/5/10/25/50/100 MB); Service files (`.log` and `.cache`); Duplicates. Actions: Select all, Delete selected (with confirmation), and Select in FM (open the folder with found objects marked). Available when **Cleaner** is enabled (on by default).

### Duplicates

Recursively searches the current folder: first groups by name and size, then confirms matches with MD5. Files larger than 40 MB are skipped, with the skipped count reported. Results are grouped and labeled; actions are **Select duplicates in FM** and **Delete duplicates** (marked files, usually all but one per group). Available when **Duplicate search** is enabled (on by default), from Functions → Duplicates, and from Cleaner.

## 13. Shortcuts, widget, tile

- **Desktop shortcut** for a file/folder via its context menu (Desktop shortcuts on by default). Icon style: **Extension letters (diagonal)** (default) or **DataMan file-type icons**.
- **Dynamic app-icon shortcuts** (**App icon: stars**, off by default): Quick jump, My folders, Internal storage, DCIM, Documents, Downloads, Videos, Music, Pictures, Trash, and TMP. The launcher limits the number; `Android/data` is not included.
- **Quick jump widget** (on by default): 3/4/6 rows (6 default), show presets (on). Rows include My folders and Download, Documents, DCIM, Pictures, Music, Movies; tapping opens the folder.
- **Quick settings tile** (on by default) opens the file manager.
- **OS permission requests** has rows for file and shortcut access (relevant to MIUI/HyperOS).
- Some MIUI/HyperOS launchers require permission to create shortcuts; it can be requested from settings.

## 14. Mods and themes

**Mods** use `.dmm` packages; settings/theme packages use `.dtm`/`.dmm`. Package format: ZIP up to **8 MB**, containing `mod.json` plus `strings.xml` (language mod) or `settings.json` (settings package/theme).

`mod.json` fields: `app: "DataMan"`, `format: 1`, `type: "mod"` or `"settings"`, `kind: "lang"` or `"theme"`, `lang`, `name`, and `version` (for a language mod, the file-manager version). Packages install in private `filesDir/mods`. Language mods overlay built-in resources; themes set the accent and full light/dark palette. A version mismatch displays a warning; some strings may be missing.

Install from the Mods section (choose a source folder containing `.dmm`, tap Check, manage/delete installed mods), by opening `.dmm`/`.dtm` in the file manager, or by importing settings.

Appearance: theme **System default / Dark (default) / Light / Scheduled** (default 21:00–07:00; hours configurable); accent **Blue (default), Green, Orange, Custom**, or colors from installed theme mods; button fill **Colored** (default) or **Outline only**.

**Interface colors** provides fine tuning for 99 parameters across 13 groups: Window, Home, File list, Text, Buttons, Panel rows, Function buttons, Action buttons, Controls, Code highlighting, File type colors, Editor, Warnings and status. Each parameter has a 24-color palette and `#RRGGBB` field; changed values are marked with `*`. Use **Reset all colors** or **Export as appearance mod…** to save a `.dmm` in `DataMan/mods` (default name **My theme**; folder selectable). Import themes/settings from the Mods list or by opening `.dmm`/`.dtm` in the file manager.

## 15. Settings backup

**Export settings** to the `DataMan` folder (for example, `dataman-settings-YYYYMMDD-HHmm.dmm`) or use **Save to…** in the system file picker. The `.dmm` package contains `settings.json`; older `.json` files are supported for import.

**Import settings** from `DataMan` or the system picker (`.dmm`, `.dtm`, legacy `.json`). A foreign-format or corrupt file does not change settings and displays a message. Opening a settings-package `.dmm`/`.dtm` from the file manager offers import.

## 16. Log, diagnostics, and help

- **Log:** view, copy, save, open the log folder, or clear. Options: continuously write log to file (off), log memory usage (off), and Debug CSV log (logcat; off).
- **App status:** diagnostics screen with version, state, and environment information.
- **About DataMan** accordion sections: Connection; Connecting to a computer; Icons; File manager buttons; Appearance; Functions (including XAPK/MIUI note); Languages; About DataMan; From the author; Support/Donate; License; Third-party libraries.
- Links: project website, GitHub releases, Uptodown.

## 17. Complete list of settings and defaults

Settings open with ⚙ and are organized in accordion sections. All are collapsed initially; **Auto-collapse settings sections** is on by default (opening one section closes others).

### Appearance

- **Language:** English, Русский, Deutsch, Français, Español, 中文; language mods are also available. If the selected language is not saved, English is used.
- **Theme:** System default, Dark, Light, Scheduled (start 21:00, end 07:00; configurable).
- **Interface colors:** 99 parameters in 13 groups; reset all or export a `.dmm` theme.
- **Font size:** Regular; choices Small, Regular, Large, Extra large.
- **Left-handed mode:** off.
- **Auto-collapse settings sections:** on.

### Tree and panels

- **Two trees:** off; high memory use.
- **Swipe to switch panels:** on.
- **Column side:** Left (Left/Right).

### File list

- **Bold list text:** off.
- **File name on its own line:** on.
- **Name colors by file type:** off.
- **Row swipes:** on; each direction is configurable. Right/left default to Home; up/down default to None. Choices: None, Switch panel, Up one level, Home, Refresh, Show/hide hidden files.
- **Hidden files:** off.
- **Calculate selected size:** on; high load, files only.
- **Open storage when USB is connected:** off.
- **Content search:** on; high load.
- **Error notifications:** Popup with button (OS-like); choices Status line, Popup with button, System notification (short).
- **Warn about large deletion:** off; choices Off / 10 / 50 / 100 / 500 / 1000 MB.
- **Long-name button (ⓘ):** on.

### Home page

- **Open Home page:** on at startup.
- **Slide panel instead of Home:** off; mutually exclusive with regular Home.
- **Labels under quick-jump icons:** off (slide panel).
- **Panel sections expanded immediately:** off (slide panel).
- **Slide-panel appearance:** Stylish (cards/badges) or Light (accent headings); Stylish default.
- **Function bar position:** Bottom (Top/Bottom).
- **Slide-panel side:** Left (Left/Right).
- **Home sections and functions:** all seven sections on; reorder with ▲/▼. Wi-Fi, FTP, Duplicates, Cleaner, and Settings function rows can be disabled; Download from the Internet… has no toggle.
- **Counters on Home:** on (folder sizes/summary).
- **Remember documents opened in editor:** on; medium load.
- **Recently opened documents to remember:** 5 (5/10/15/20).
- **Recent files to remember:** 20 (5/10/15/20).
- **Clear recent files list:** action.
- **Trash cleanup on Home:** on; red cross shown for Trash.

### Widget and tile

- **Desktop widget:** on (Quick jump).
- **Widget rows:** 3 / 4 / 6.
- **Presets in widget:** on (Download, Documents, DCIM, Pictures, Music, Movies).
- **Quick settings tile:** on; opens the file manager.
- **App icon: stars:** off; dynamic app-icon shortcuts.

### Text editor

- **Editor options (⚙):** on.
- **Open documents list:** on.
- **Arrows at tab edges:** on.
- **Always show tabs:** on.
- **Find and replace:** on (search/replace/go-to-line panel).
- **Recently closed documents:** on; keep 5/10/15/20.
- **Document recovery:** on after process closure.
- **Always open as text:** off (otherwise binary-file warning is skipped).

### Archiver and trash

- **Archiver:** Minimum (Off / Minimum / Full).
- **Trash:** on; built-in `DataMan/Trash`.

### File transfer

- **Connect to computer:** built-in FTP help.
- **Wi-Fi: file transfer:** off; when enabled, the Wi-Fi file-transfer row appears; turning off stops the service.
- **File receive folder:** `DataMan/tmp` (`DataMan/tmp` / `DataMan` / `Downloads` / Other…).
- **FTP server:** off; when enabled, FTP file-transfer row appears.
- **FTP client:** off; when enabled, FTP client row appears.
- **FTP server defaults (FTP window):** port 2121, login `dataman`, folder `DataMan` root, no password; anonymous login on (read-only), read-only mode on.
- **FTP client defaults:** TLS on, passive mode on; saved server list.

### OS permission requests

- **Request file access:** request access to all files if not granted on first launch.
- **Request shortcut access:** launcher permission for creating shortcuts (MIUI/HyperOS).

### Network access rights

- **FTP: read-only:** on (safe mode; applies immediately, no restart).
- **Wi-Fi: read-only:** on (safe mode).

### Tools

- **Cleaner:** on.
- **Duplicate search:** on.
- **Desktop shortcuts:** on (context-menu item).
- **Shortcut icon style:** Extension letters (diagonal) or DataMan file-type icons; extension letters default.

### Mods

- **`.dmm` receive folder:** source folder for packages; defaults to the file receive folder.
- **Installed mods folder:** private `filesDir/mods`.
- **Mods in folder: Check:** scan the receive folder for `.dmm` and install.
- **Installed mods:** count or none; manage and remove.

### Backup

Export settings to `DataMan` or **Save to…**. Import settings from `DataMan` or **Choose file…**.

## 18. Lite limitations (differences from full DataMan)

- **No Shizuku / Shizuku+:** no Shizuku-based access to system sections or `Android/data`. Warnings/access checks for `Android/data` and `Android/obb` remain, but real access depends on OS permissions.
- **No Termux, terminal, console, or command execution.**
- **No Android system trash** (including system Trash for `Android/data`); only built-in `DataMan/Trash` remains.
- **No grid mode:** list only.
- **No file-icon style selector** (letters/thumbnails only) and **no button styles** other than the compact variant; these settings are absent.
- **No RAR** reading or writing.
- **No SMB/SFTP:** computer exchange uses FTP (server or client).
- **`Android/data` is removed from all quick-access points:** slide panel, Home, Quick jump window, launcher shortcuts, and widget.

## 19. Technical details

### Manifest permissions

- `MANAGE_EXTERNAL_STORAGE` (all-files access), `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` (legacy, up to Android 10/11).
- `REQUEST_INSTALL_PACKAGES` (APK/XAPK installation).
- `INSTALL_SHORTCUT` / `UNINSTALL_SHORTCUT` (desktop shortcuts).
- `INTERNET`, `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE` (FTP, Wi-Fi, downloads).
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `POST_NOTIFICATIONS` (Wi-Fi/FTP servers, notifications).
- `QUERY_ALL_PACKAGES` (identifying apps for file opening and installation).

### Network and storage

- `usesCleartextTraffic=false`; downloads use HTTP/HTTPS; FTP client uses FTPS/TLS by default; FTP server binds to a local address only.
- Mods/settings are stored in app-private `filesDir/mods`; public folders include `DataMan/Trash`, `DataMan/tmp`, and `DataMan/mods`.

[DataMan Lite 1.5 release](https://github.com/DataMan-project/DataMan-Lite/releases/tag/1.5)
