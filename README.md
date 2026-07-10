# toaiff

A tiny command-line wrapper around [XLD](https://tmkk.undo.jp/xld/index_e.html)'s
`xld` CLI for batch-converting lossless audio (FLAC, WAV, ALAC/M4A, APE, WV) to
AIFF — useful for DJ libraries where hardware/software expects AIFF or WAV
instead of FLAC.

It uses `xld` rather than `ffmpeg` because it copies tag metadata (title,
artist, etc.) into the AIFF by default, the same way the XLD app does.

## Requirements

- macOS
- [XLD](https://tmkk.undo.jp/xld/index_e.html) installed (provides the `xld`
  command-line tool, typically at `/usr/local/bin/xld`)

## Install

```sh
git clone <this-repo> ~/code/toaiff
ln -s ~/code/toaiff/toaiff ~/bin/toaiff   # assumes ~/bin is on your PATH
```

## Usage

```
toaiff [options] <file|folder> [file|folder ...]

Options:
  -o, --output DIR     Write output preserving folder structure under DIR
                        (default: alongside each source file)
  -d, --delete         Delete the source file after a successful conversion
      --keep           Keep the source file (default)
  -r, --recursive      Recurse into subfolders when given a directory (default)
      --no-recursive   Only look at top-level files when given a directory
  -n, --dry-run        List what would be converted without doing it
  -h, --help           Show usage
```

### Examples

Convert a single file in place:

```sh
toaiff song.flac
```

Convert every lossless file in a folder (recursively), leaving originals alone:

```sh
toaiff "~/Music/USB/House Tech House"
```

Preview what would happen without converting anything:

```sh
toaiff -n ~/Music/USB
```

Build a separate AIFF library, mirroring the source folder structure:

```sh
toaiff -o ~/Music/AIFF-Library ~/Music/USB
```

Convert and delete the originals once conversion succeeds:

```sh
toaiff --delete song.flac
```

## Behavior notes

- Re-running `toaiff` on the same folder is safe: it skips any file whose
  `.aiff` output already exists.
- `.m4a` files are only converted if they're actually ALAC (lossless) — lossy
  AAC `.m4a` files are skipped with a message, since re-encoding lossy audio
  as AIFF doesn't recover lost quality.
- Any file/folder named `_originals` is ignored, so you can use that as a
  manual archive folder without it being reprocessed.
- Exits non-zero if any file failed to convert.
