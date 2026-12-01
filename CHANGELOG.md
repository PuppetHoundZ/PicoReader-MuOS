# Changelog

All notable changes to PicoReader are documented here. Entries are
added at release time, not every development session — for the
day-to-day build log, see the AI notes at the top of `main.py`.

## v26.11.30.01

### Added

- **Crash log now records silent crashes.** If the app closes with no
  error message (a crash inside the graphics, sound or controller
  system, or muOS closing it), the log now shows where it stopped and
  why. This build also writes progress lines ("boot: ...") during
  startup so a failure can be pinned to one step.

## v26.11.19.02

### Fixed

- **Works with muOS 2606.0 "Andromeda".** muOS moved its controller
  map file, so PicoReader fell back to old built-in button numbers and
  every button was off by one (A acted as B, Start and Select swapped,
  and so on). PicoReader now reads the new location, and the controller
  setting muOS passes to apps as a backup.
- **Books and the Ports shortcut are saved on a real SD card.** muOS no
  longer has a real `/mnt/union` folder. If PicoReader finds no existing
  Book Reader folder, it now creates one on the SD card instead of at
  that path.

## v26.11.19.01

### Security

- **Oversized images inside an EPUB can no longer exhaust memory.**
  The size limit that already protected an EPUB's text files now also
  covers its images. Before, a specially made EPUB could hide an image
  that expands to gigabytes when opened, and crash the app by running
  the device out of memory.
- **Images claiming impossible dimensions are refused before decoding.**
  A tiny JPEG or PNG can claim to be, say, 65,535 × 65,535 pixels
  (over 4 GB once decoded). Images over 50 megapixels are now skipped
  and shown as an image error instead. That's far beyond any real book
  illustration, so normal books are unaffected.
- **LibriVox downloads only come from LibriVox's own sites.** The
  audiobook feed and every track are now only fetched from `https://`
  links on librivox.org or archive.org, the same rule streaming already
  used. Every track in a real LibriVox feed passes this check.

## v26.10.31.01

### Fixed

- **Broken LibriVox tracks no longer get stuck.** If a track download
  failed partway through (a dropped connection, or the SD card filling
  up), a cut-off file could be left behind. On every retry it was
  counted as "already present" and skipped, so that track stayed
  broken. Tracks now download to a temporary `.part` file and are only
  moved into place once complete; the byte count is also checked
  against the size the server reported, so an early disconnect is
  caught too. Failed tracks are cleaned up and retried next time.
- **Lower memory use during LibriVox downloads.** Tracks are now saved
  in small chunks instead of being held entirely in memory first.

### Documentation

- README: added the "Randomize your own theme" feature; corrected the
  Controls table (Library R2 selects books for batch Move, Library
  SELECT cycles the Finished/Unfinished filter, Library B backs out of
  folders or quits with a second press, Reader SELECT toggles
  Immersive Mode); the License section now points to
  `FONT_LICENSE.txt`; the `.muxapp` build list now includes `glyph/`,
  `grid/`, `PLUGIN_TEMPLATE.py` and `FONT_LICENSE.txt`.
- `FONT_LICENSE.txt`: corrected the list of files covered by MIT.

## v26.08.27.07

### Fixed

- **LibriVox author searches now actually find the author's work.**
  Searching a name like "Lovecraft" used to return almost nothing —
  LibriVox's search only matches book titles, not authors, so a
  search for an author's name only ever caught the rare book whose
  *title* happened to start with that word. Author search now falls
  back automatically when a title search comes up thin, merging in
  the real author-matched results.
- **LibriVox searches no longer time out on "no results."** A
  genuine no-match search from LibriVox's own server was
  measured taking 11–25 seconds to respond — well past the app's old
  15-second timeout, which made a real (if slow) "nothing found"
  answer look like a network failure. Timeout raised with real
  margin above the worst measured case.
- **A stale search title no longer lingers on screen.** Using Find
  Audiobook on one book, then a different book right after, could
  leave the *first* book's title sitting in the LibriVox screen's
  header even though the results below were for the second book.
- **Fixed a real freeze risk on the Library screen.** Sorting by
  "Last Read," or just having the Library or Library Menu screen
  open, was silently re-reading and re-parsing your entire
  bookmarks file from disk once *per book, every single frame* —
  scaling directly with library size. Now loaded once per screen
  update instead of once per book.

### Performance

- **Chapter navigation and the Chapters screen are now measurably
  faster to open**, especially on very large books (a full Bible
  edition's internal chapter/spine lookup went from a linear scan to
  a constant-time lookup).
- Removed several long-standing inefficiencies in LibriVox audiobook
  browsing and playback: duplicate library-scan imports, a
  redundant duplicate implementation of a network-error-handling
  path, and repeated filesystem probing for the installed media
  player on every track of a queue instead of once per session.

### Maintenance

- Removed several genuinely dead functions (never called from
  anywhere) found via real cross-file reference checking, not just
  code reading: an orphaned JW Broadcasting category handler, an
  unused category-tree counter, and a couple of small pass-through
  wrapper functions.
- Corrected a few stale code comments that no longer matched current
  behavior (leftover from earlier, smaller versions of a couple of
  screens).

## v26.08.11.04

### Changed

- **The two-press exit confirmation now requires a real pause between
  presses.** A fast reflexive double-tap of B no longer counts as
  confirming — it's ignored, and the "Press B again to exit" prompt
  stays up so a genuinely-paused second press still works normally.

## v26.08.11.03

### Added

- **Confirm before quitting.** The Library screen now asks you to
  press B a second time before actually closing the app — the first
  press shows a "Press B again to exit" prompt, and any other button
  cancels it. Only applies at the library's top level; B while
  browsing into a folder still just goes up a level, as before.

## v26.08.11.02

### Maintenance

- **Dead-code cleanup.** Removed several fully unreachable functions
  left behind by earlier refactors (an old sound-engine cleanup method
  that was never wired up, and a couple of image/prerender helpers
  superseded by later, better-performing replacements). No behavior
  change — verified via real execution, not just code inspection.
- **Minor UI consistency fix.** The "Download From" source list now
  truncates long names the same safe way every other list in the app
  already does, closing a small gap that wasn't causing a visible
  problem today but had no margin for error if a future source's name
  ran long.

## v26.08.07.23

### Added

- **LibriVox audiobook downloads now have a real home.** A "Downloaded
  Audiobooks" entry sits at the top of LibriVox's category list,
  showing every audiobook you've downloaded, grouped by book so
  tracks from different titles never mix together. Works fully
  offline — no network call needed to browse what you already have.
- **Delete downloaded audio right from the browser.** A new "Delete"
  option (via the X quick menu) removes a downloaded audiobook — the
  whole book, or just one track — directly from the Downloaded
  Audiobooks list. Two-press confirm, same as every other destructive
  action in the app.
- **The Library's popup menu got reorganized.** New Folder, Move to
  Folder, Delete Folder, and Delete Book — previously scattered
  throughout the menu — now live together in their own "Edit
  Library" submenu, keeping the main Library menu shorter and the
  file-management actions grouped in one place. Settings now sits
  immediately before Back.

### Fixed

- **Category browsing is now always live.** Previously, if a live
  fetch failed, the app could fall back to a cached snapshot of a
  category's contents from a past session — occasionally serving a
  stale or corrupted list (missing details, and in rare cases a crash
  when opening an item from it). Every category is now a fresh fetch,
  every time; the only offline fallback left is showing files you've
  actually already downloaded, which is both safer and matches what
  people actually want when offline.
- **Fixed a folder-naming bug affecting downloaded audio.** Under
  certain conditions, downloaded audio files could be saved into the
  wrong destination folder rather than each source's own folder.
  Fixed — new downloads are now always filed correctly. (If you'd
  downloaded LibriVox audio before this fix, it may be worth checking
  where it landed.)
- **Fixed duplicate books appearing after library cleanup.** The
  "check for files to migrate" tool in Storage could, in some cases,
  create a duplicate copy of a book instead of correctly filing the
  existing one — now it recognizes books it's already placed and
  leaves them alone.
- **Fixed several back-button navigation bugs in the download
  browser.** In a handful of specific spots, pressing Back after
  drilling into a category wouldn't fully "unwind" the list you were
  looking at — the screen would visually change, but the item list
  underneath could still be showing the previous, deeper level. Found
  through a full sweep of every category across every source and
  fixed everywhere it turned up.
- **Fixed the reader's popup menu occasionally showing a shorter list
  than it should**, with rows seeming to "appear" partway through
  scrolling. The menu's visible-row count is now calculated correctly
  regardless of which optional items are hidden for a given book.

## Earlier versions

Released informally prior to this changelog's introduction. See
commit history and `main.py`'s own AI notes for details.
