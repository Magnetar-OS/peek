# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.5.4] - 2026-12-26

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `ea55b48`).
- Built with Rust 1.101.0, now the minimum supported version (was 1.100.1).
- Built on zbus 6.9 and sevenz-rust2 0.30.
- peek-engine 4.0.1 carries the new minimum Rust version and sevenz-rust2 0.30.

## [2.5.3] - 2026-12-22

### Fixed

- The Open button no longer sticks out of the top of the window at the
  Spacious density.

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `b126d48`).
- SVG previews render with resvg 0.51, which loads the system fonts only
  when a document has text. Audio tags are read with lofty 0.26 and 7z
  archives with sevenz-rust2 0.29. Built on zbus 6.8. peek-engine 4.0.0
  carries the moves: its picture error exposes the SVG parser's error, so
  the new resvg is a breaking change for the crate.

## [2.5.2] - 2026-11-28

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `009fb9d`).
- Built with Rust 1.100.1, now the minimum supported version (was 1.100.0).
- 7z and xz archives open with sevenz-rust2 0.27 and lzma-rust2 0.26;
  peek-engine 3.0.4 carries the move.

## [2.5.1] - 2026-11-20

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `be7937d`).
- Built with Rust 1.100.0, now the minimum supported version (was 1.99.1).
- SVG previews render with resvg 0.50. Built on zbus 6.4. peek-engine
  3.0.3 carries the resvg move and no longer depends on tokio, which it
  never used.

## [2.5.0] - 2026-11-09

### Changed

- Markdown headings are set at sizes that step down by level, instead of
  body-size text behind their `#` marks, and the header calls a `.md` file
  Markdown rather than plain text.
- The scroll wheel turns pages on PDFs and comics instead of zooming them.
  Zoomed in, it scrolls down the page first and turns it at the edge.
  Ctrl+wheel zooms any image, page or video; plain wheel still zooms images.

### Fixed

- A fitted image, page or video fills its panel with even margins. The panel
  was sized for one margin under the content and laid out with two, so the
  content shrank inside it and a PDF page sat in a band of empty panel.
- Archives, folders, fonts, metadata cards and audio files open in a panel
  sized to what they show, rather than a full-height column that was mostly
  empty. Cards and audio take a narrower panel.
- Audio without cover art shows a track card: the type icon, the title, the
  artist and album, then the details. It was a bare list of fields.
- Video no longer flashes the panel background between frames. Frames from
  720p up are uploaded to the GPU off the main thread, and a frame drawn before
  its upload finished drew nothing; each frame now replaces the one on screen
  only once it is resident.

## [2.4.0] - 2026-11-09

### Added

- Peek starts at login on COSMIC (`/etc/xdg/autostart`), so the file
  manager's space bar finds the previewer already running. It shows nothing
  until a file is sent to it.

### Changed

- The cosmic-files patch in `contrib/` is rebased onto cosmic-files master.

## [2.3.4] - 2026-11-07

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `dd108aa`).
- Built on zbus 6, as libcosmic now is. peek-engine 3.0.2 is on crates.io with
  sevenz-rust2 0.25.

## [2.3.3] - 2026-11-01

### Changed

- peek-engine 3.0.1 is on crates.io with the raised requirements: lzma-rust2
  0.25, pulldown-cmark 0.13.6 and tokio 1.54. 3.0.0 had been published with
  the old ones.

## [2.3.2] - 2026-11-01

### Changed

- Built on the latest releases of its dependencies: lzma-rust2 0.25 and
  pulldown-cmark 0.13.6 in peek-engine, and tokio 1.54.

## [2.3.1] - 2026-11-01

### Fixed

- The header and transport buttons keep a header bar's size at Spacious
  interface density, where they used to grow by 8px each and squeeze the
  file name to a few characters at the panel's narrowest.
- Every icon button has a tooltip naming what it does, which is also its
  accessible name.

## [2.3.0] - 2026-11-01

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `95236a9`).
- Open runs the file's application as its own unit of the user's systemd
  session, through libcosmic's new launcher.
- `peek-engine` 3.0.0 (prepared, not yet published): SVG is rendered with
  resvg 0.49, and `picture::Error::Svg` carries resvg 0.49's `usvg::Error`,
  which makes it a major version.
- `peek-engine` 2.1.0, on crates.io since 2026-10-21: archives are read with
  zip 9, sevenz-rust2 0.24 and lzma-rust2 0.23, and the minimum supported Rust
  version is 1.99.1. No API change; a minor version because the minimum Rust
  version rose.

## [2.2.4] - 2026-10-21

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `430f3d4`) with
  Rust 1.99.1.

## [2.2.3] - 2026-10-13

### Fixed

- `magnetar-peek` says why and exits with status 1 when the compositor does
  not offer the layer-shell protocol to it. It started, stayed resident,
  showed nothing and logged nothing. This is what happens to the Flatpak on
  COSMIC, which withholds layer-shell from sandboxed applications, and on any
  compositor without the protocol.
- Flatpak: a setting changed in the panel is kept. The sandbox could read
  the settings and not write them, and on a system where Peek had never run
  it could not open them at all. Its own settings directory is now the one
  host path it may write to.

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `a6ac45c`).
- Flatpak: the manifest no longer asks to talk to
  `org.freedesktop.portal.OpenURI`, which is not a bus name; "Open" reaches
  the portal without it. `packaging/flatpak/README.md` lists what the sandbox
  changes, first of all that the Flatpak cannot show a preview on COSMIC.

## [2.2.2] - 2026-10-03

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `5a8bd94`).

## [2.2.1] - 2026-09-30

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `6af8b70`).
- The Flatpak manifest builds. Built for the first time, at user scope
  against the 26.08 runtime, it needed four things: the checkout's `target`
  directory and flatpak-builder's own working directories are left out of
  the source copy instead of being copied into the build; the build accepts
  the SDK's compiler being a patch release behind the one the workspace
  pins; `poppler-data` is built, so PDFs in CJK encodings keep their text;
  and the man pages and example plugins are installed as the packages
  install them. Poppler's headers and introspection data are no longer
  shipped.
- `peek-engine` 2.0.1 (prepared, not yet published) carries the fix below.

### Fixed

- A long EPUB chapter or DOCX/ODT document is read up to a size ceiling, and
  when that ceiling fell inside a character the chapter was skipped or the
  document failed to preview at all. The text up to the cut is shown, as it
  already was for plain text files, and the preview says there is more. A
  document cut inside a tag is shown the same way rather than reported as
  damaged.

## [2.2.0] - 2026-09-29

### Added

- The settings panel has a switch for answering the space bar in Nautilus
  (`nautilus_previewer`), which could only be set by editing the config
  file.

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `03d7dcb`).
- `peek-engine` 2.0.0 (prepared, not yet published): breaking API changes.
  `preview::Reason` gains `Missing` and loses the unreachable `NoCodec`;
  `media::Error` loses the never-built `Undecodable`; `FontSpecimen` gains
  `weight`, `stretch` and `italic`. New: `preview::missing`,
  `meta::missing_card`, `picture::decode_bytes`, `text::load_with_fallback`
  and `plugin::Registry::syntax_for`.
- `.tar.xz` archives are listed by a pure-Rust decoder, so the packages no
  longer depend on `xz` / `liblzma`. A stream whose header asks for more than
  256 MiB of decoder memory is refused instead of allocated.

### Fixed

- A comic book (CBZ) whose page claims to be small but inflates to gigabytes
  is refused instead of being read into memory. Before, such a file could
  exhaust memory in the previewer or in `peek-thumbnailer` when a file manager
  thumbnailed its folder.
- The index sheet (<kbd>G</kbd>) is drawn in the same column the arrow keys
  and the backdrop blur assume, so <kbd>↑</kbd>/<kbd>↓</kbd> move by one
  visible row.
- A command plugin receives the right file when its name contains `%o`, `%s`
  or `%i`; the placeholders are no longer substituted inside the file name.
- Word documents with custom tab stops no longer preview with stray tabs at
  the start of each paragraph.
- Text and Markdown files over 4 MB are no longer reported as containing
  invalid text when the preview limit falls inside a multi-byte character.
- `nautilus_previewer = false` is honoured: Peek no longer takes
  `org.gnome.NautilusPreviewer` from GNOME's previewer when the setting is
  off, and turning it off while Peek is running gives the name back at once.
- Arrowing onto a file that was deleted after it was selected stops the
  previous file's audio or video and says the file no longer exists, under
  its name, instead of showing an empty card while the old track plays on.
- Opening the index sheet on a large folder decodes at most one thumbnail
  per processor core at a time. Before, every cell (up to 250) started
  decoding at once, which could hold gigabytes of image buffers in a camera
  folder.
- A compressed file that is not a tarball (`access.log.gz`, a `.xz` disk
  image) shows its details instead of "The file could not be decoded", and
  so do RAR, ISO, `.deb` and `.rpm` files, which Peek does not list. Those
  four can now be claimed by a plugin.
- `.tar.lzma` archives are listed. They are LZMA-alone streams, not xz, and
  were handed to the xz decoder, which rejects them.
- Comic pages are rendered again at full resolution when the overlay learns
  the display's scale factor or size, instead of staying at the 1× size on a
  HiDPI display. Photos are no longer decoded a second time when that
  happens, which also stopped animated images restarting.
- Changing the accent colour or the frosted setting no longer restarts a
  playing video or re-decodes the file on screen. Switching between light
  and dark re-highlights source text, and nothing else.
- Changing the largest panel size in the settings file re-renders the SVG
  or page on screen, the way moving the slider in the panel already did.
- Video posters are scaled to at most 1600 pixels on their longer edge, as
  intended: a 4K video's poster was the full 33 MB frame and an 8K video had
  none. Anamorphic video (a DVD's 720 stored columns shown at 16:9) gets a
  poster in its displayed shape.
- Matroska files preview and play. `.mkv` and `.mka` were detected as
  `application/x-matroska`, which nothing claimed, so they showed only the
  metadata card.
- 8K video plays. Playback frames wider than 6400 pixels were dropped, so
  the panel stayed on the poster; frames now pass up to the GPU's 8192-pixel
  texture limit, and anything larger is scaled to it.
- A font, camera raw or comic page refused for its size says "The file is
  too large to preview" rather than calling it an image.
- `magnetar-peek --help` and `--version` name the command as installed
  (they said `peek`, which is a different program), and the help lists every
  key, including <kbd>F</kbd>, <kbd>G</kbd>, <kbd>K</kbd>, Page Up/Down and
  <kbd>Ctrl</kbd>+<kbd>C</kbd>.
- "Open With → Peek" on a file in a mounted network share, or reached
  through a symlinked folder, previews it and its real neighbours, the same
  as the command line. Before, a share's `smb://` URI was dropped and a
  symlinked path built the arrow-key neighbourhood around the link.
- A font specimen is drawn in the face the file holds. Previewing
  `Inter-Bold.ttf` after `Inter-Regular.ttf` drew the bold specimen in the
  regular face, and previewing a font of the interface's own family could
  change the overlay's own text.
- A `text` plugin rule highlights files that already read as text, when
  Peek knows no syntax for their extension — the case the plugin guide and
  the shipped example were written for, which never took effect because
  plugins were consulted only for files with no previewer. The example no
  longer claims `justfile`, a file name no rule can match.
- A comic page, camera-raw preview, EPUB cover or album cover too large to
  decode is refused from its header, like an image file, and a comic or raw
  file refused that way says it is too large rather than damaged.
- Audio claimed by a plugin's `media` rule shows its embedded cover art,
  as built-in audio formats do.
- The overlay keeps answering keys while a file on a slow network mount is
  being opened. Reading a file's details and listing its folder used to run
  on the interface thread, so each arrow press could freeze it; the file now
  opens first and the rest of its folder joins the arrow keys when listed.

## [2.1.0] - 2026-09-22

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `03c8f93`).

## [2.0.0] - 2026-09-21

### Changed

- **The command and the package are `magnetar-peek`.** Arch, Debian and Fedora
  all ship an unrelated `peek` (a GIF recorder, 1.5.x) under that package and
  command name. Sharing it meant `pacman -S peek` installed the other program,
  `pacman -Syu` replaced this one with it, and the two could not be installed
  together. The package replaces this project's own `peek` 1.0.1 and earlier
  on upgrade and leaves the GIF recorder alone. A keyboard shortcut bound to
  `peek` needs changing to `magnetar-peek`; logs are now under
  `journalctl --user -t magnetar-peek`.

### Fixed

- The package declares `xz`, which the binaries link directly. It was
  already present on any Arch system, so nothing failed to start.

## [1.0.1] - 2026-09-16

### Fixed

- The Arch package is valid. The v1.0.0 pacman package carried a tar entry
  with an empty name, so the repository refused it and Peek never reached
  `pacman -S`. The package is now built one directory tree at a time.

## [0.1.0] — 2026-09-08

### Added

- **The engine is a published library.** `peek-engine` — type detection and
  preview rendering, with no UI dependencies — is on crates.io, so a second
  frontend links it rather than reimplementing it. Its two C-library clusters
  are behind default-on features: `pdf` (poppler, cairo) and `media`
  (GStreamer). With both off the crate builds anywhere a Rust toolchain does,
  and detection still works — `Kind` names a PDF as a PDF, and `load` falls
  back to the metadata card rather than pretending the file is unknown.
- `LICENSE`, the GPL-3.0 text the manifests have been declaring all along.
- **A plugin system.** One TOML file in `~/.local/share/peek/plugins/` adds a
  file type — either declaratively, by routing it to a previewer peek already
  has, or by naming a command that renders it. Plugins are consulted only for
  files that would otherwise show the metadata card, so installing one can add
  previews but never change or break an existing one.
- **Markdown is rendered** rather than shown as source: headings, emphasis,
  lists, quotes, tables, and syntax-highlighted code blocks, styled from the
  desktop's own syntax theme. No HTML and no browser engine.
- Fullscreen (<kbd>F</kbd> / <kbd>F11</kbd>), where the chrome yields and the
  file gets the display, and <kbd>Ctrl</kbd>+<kbd>C</kbd> to copy a path.
- An `animate` setting that turns the transitions off, for reduced motion.
- An index sheet (<kbd>G</kbd>): the whole selection as a thumbnail grid, with
  the cursor on arrows and Enter to dive in. Cells come from the same renderer
  `peek-thumbnailer` uses, so the grid and the file manager's icons cannot
  disagree.
- A settings panel in the overlay, reached from the header, so the settings no
  longer require writing RON into dotfiles.
- `just bench`, which times `preview::load` per previewer and reports the
  distribution as a table or as JSON. It reports rather than gates: decode
  time varies enough between machines that a threshold would be noise.
- Man pages for `peek` and `peek-thumbnailer`.
- `contrib/0001-cosmic-files-previewer-handoff.patch`: the cosmic-files change
  that makes the space bar reach an external previewer. Written against
  `089ad2b` and compiled there. It names the standard interface rather than
  peek, so it serves GNOME's sushi identically.
- A Flatpak manifest under `packaging/flatpak/`.
- New previewers: comics (CBZ), EPUB (cover, title, author, opening pages),
  DOCX and ODT text, and fonts as a specimen set in the font itself.
- `peek-thumbnailer`, a freedesktop thumbnailer built on the same engine, so
  the file manager's icon and the preview over it come from one decoder. It
  registers for documents, camera raw, video posters, audio cover art, and the
  image formats gdk-pixbuf installations commonly lack.
- A CI workflow: formatting, pedantic clippy, the test suite, and the desktop
  metadata validators on every push.
- Animated GIF, APNG, and animated WebP now play, at the frame timing browsers
  use; the header notes when an image is animated.
- Camera raw files (CR2, NEF, ARW, DNG, RAF, ORF, RW2, PEF and more) preview
  via the full-size JPEG the camera embedded, with EXIF orientation applied.
- The pointer joins the keyboard: scroll to zoom, drag to pan a cropped image,
  double-click to jump between the fitted view and 100%. Clicking the content
  no longer dismisses the preview; clicking outside the panel still does.
- Adjacent files decode ahead of the arrow keys, so holding one lands on
  finished previews instead of starting decodes.

### Changed

- Remote URIs (`smb://`, `sftp://`) now preview when GVFS has already mounted
  them, resolved through GIO. `peek` still never triggers a mount.
- Prose and source are now typeset differently: Markdown and extracted
  document text wrap in a proportional face with no line numbers, while source
  stays monospaced, numbered, and windowed.
- Text previews render a window around the scroll position instead of shaping
  the whole document, lifting the line ceiling from 4 000 to 100 000. Syntax
  highlighting is bounded by time rather than cut off: a pathological file
  continues as plain text instead of ending early.
- A short text file gets a panel sized to its content instead of floating in a
  full-height reading column.
- PDF documents are parsed once and held open on a worker thread; page turns
  cost only the rendering.
- Every string the overlay shows is now translatable: MIME type names and
  decode-failure reasons moved behind the Fluent catalogue. The technical
  error text still reaches the journal and `probe`.

[Unreleased]: https://github.com/Magnetar-OS/peek/compare/v2.5.4...HEAD
[2.5.4]: https://github.com/Magnetar-OS/peek/compare/v2.5.3...v2.5.4
[2.5.3]: https://github.com/Magnetar-OS/peek/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/Magnetar-OS/peek/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/Magnetar-OS/peek/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/Magnetar-OS/peek/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/Magnetar-OS/peek/compare/v2.3.4...v2.4.0
[2.3.4]: https://github.com/Magnetar-OS/peek/compare/v2.3.3...v2.3.4
[2.3.3]: https://github.com/Magnetar-OS/peek/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/Magnetar-OS/peek/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/Magnetar-OS/peek/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/Magnetar-OS/peek/compare/v2.2.4...v2.3.0
[2.2.4]: https://github.com/Magnetar-OS/peek/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/Magnetar-OS/peek/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/Magnetar-OS/peek/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/Magnetar-OS/peek/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/Magnetar-OS/peek/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/Magnetar-OS/peek/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/Magnetar-OS/peek/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/Magnetar-OS/peek/compare/v0.1.0...v1.0.1
[0.1.0]: https://github.com/Magnetar-OS/peek/releases/tag/v0.1.0
