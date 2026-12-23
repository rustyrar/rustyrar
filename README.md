<p align="center"><img src="assets/logo.png" width="104" alt="RustyRAR logo"></p>

<h1 align="center">RustyRAR</h1>

<p align="center"><b>A fast, memory-safe archive manager for Windows and Linux.</b><br>
Written in Rust.</p>

<p align="center">
  <img src="assets/hero.png" alt="RustyRAR browsing a ZIP archive with compression ratios, archive scope filters, and action toolbar">
</p>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [RustyRAR-v0.3.1-windows-x64-setup.exe](../../releases) | Run installer → launch RustyRAR |
| **Linux x64** | [RustyRAR-Linux-x64.run](../../releases) | `chmod +x` → run installer |

> [!IMPORTANT]
> RustyRAR is published only here on GitHub Releases. The installer runs per-user without requiring administrator privileges, adds Start Menu shortcuts, registers **"Open with RustyRAR"** in Windows Explorer, and supports **in-app one-click updates**.

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>8+</h3>archive formats<br><sub>ZIP, RAR, 7Z, TAR, GZ, ZST</sub></td>
    <td align="center" width="25%"><h3>1 MB</h3>buffered ZIP I/O<br><sub>+ Rayon &amp; multi-threaded Zstd</sub></td>
    <td align="center" width="25%"><h3>AES-256</h3>encrypted archives<br><sub>create &amp; extract safely</sub></td>
    <td align="center" width="25%"><h3>0</h3>ads, popups, or telemetry<br><sub>free and open source</sub></td>
  </tr>
</table>

## Standalone Extraction Box

Right-click any archive in Windows Explorer and choose **Extract Here**, **Extract to Folder**, or **Compress with RustyRAR** to launch a compact, WinRAR-style progress box without opening the full window — complete with **Elapsed time**, **Time left (ETA)**, live **Speed**, **Background**, **Pause / Resume**, and **Cancel**.

<p align="center">
  <img src="assets/extract-box.png" width="44%" alt="RustyRAR standalone compact extraction progress window">
  &nbsp;&nbsp;
  <img src="assets/extract-done.png" width="44%" alt="RustyRAR standalone extraction completed window">
</p>

## Why RustyRAR

- **Clean, non-freezing UI.** Compression, extraction, previews, and integrity checks run off the UI thread with instant **Pause / Resume** and cooperative **Cancel**.
- **Built-in one-click updates.** RustyRAR checks GitHub Releases silently on startup, notifies you in the title bar when a new version is available, and updates itself in-place from **Settings -> Updates**.
- **Supported archives only.** The disk browser hides unrelated files (images, videos, etc.) so folders stay focused on archives you can open and extract.
- **Quick Look preview.** Inspect text, source code, images, or binary hex dumps right inside an archive before extracting.
- **Drag and drop both ways.** Drop archives to open them, drop files/folders to compress them, or drag selected archive entries straight out to Windows Explorer.
- **Zip-Slip protection.** Every extracted path is strictly sanitized against `..`, drive letters, UNC paths, NUL bytes, Windows reserved device names, and escaping symlinks.
- **Native Windows shell integration.** Reversible per-user (HKCU) right-click menu entries (**Open with RustyRAR**, **Extract Here**, **Extract to Folder**, **Compress with RustyRAR**) plus registration inside Windows' native **Open with...** dialog.

## Supported Formats

| Format | Browse & Preview | Extract | Create | AES-256 Encryption |
| --- | :---: | :---: | :---: | :---: |
| `.zip` | Yes | Yes | Yes | Create & Extract |
| `.7z` | Yes | Yes | Yes | Create & Extract |
| `.rar` | Yes | Yes | Extract-only* | Extract |
| `.tar` | Yes | Yes | Yes | - |
| `.tar.gz` / `.tgz` | Yes | Yes | Yes | - |
| `.tar.zst` / `.tzst` | Yes | Yes | Yes | - |
| `.gz` | Yes | Yes | Yes | - |
| `.zst` | Yes | Yes | Yes | - |

<sub>*RAR creation uses a proprietary format; use `.7z` or `.zip` when creating archives.</sub>

## Desktop vs CLI

Both executables share the same Rust engine (`rustyrar-core`):

- **`rustyrar-desktop.exe`** — Visual desktop explorer, preview pane, drag-and-drop, standalone extraction box, themes (Light / Dark / Soft Gray), and built-in updater.
- **`rustyrar.exe`** — Fast, zero-dependency terminal CLI for scripts and automation.

```powershell
rustyrar.exe list bundle.zip
rustyrar.exe create backup.zip .\folder --level maximum --password "secret"
rustyrar.exe extract bundle.7z --to-folder
rustyrar.exe extract bundle.rar --here
rustyrar.exe test bundle.zip
```

## Privacy

RustyRAR runs 100% offline with zero accounts, analytics, or telemetry. It connects online only to check GitHub Releases for updates (and to download the official installer when you click **Update now**).

## License

MIT
