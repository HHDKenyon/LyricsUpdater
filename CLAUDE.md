# CLAUDE.md — LyricsUpdater

This file provides guidance for AI assistants working in this repository.

## Project Overview

**LyricsUpdater** is a single-file Python CLI utility that automatically fetches song lyrics from the Genius API and embeds them into audio file metadata. It recursively scans a folder for audio files, reads their title/artist tags, queries Genius for matching lyrics, and writes those lyrics back into the file's metadata.

Supported audio formats: **MP3**, **FLAC**, **WMA**

## Repository Structure

```
LyricsUpdater/
├── LyricsUpdater.py    # Entire application — single file
├── .gitignore          # Standard Python ignores
├── .gitattributes      # text=auto line ending handling
└── CLAUDE.md           # This file
```

There are no subdirectories, modules, packages, tests, or build scripts.

## Technology Stack

| Dependency     | Purpose                                          |
|----------------|--------------------------------------------------|
| Python 3.6+    | Language (uses f-strings, so 3.6 minimum)        |
| `lyricsgenius` | Genius API wrapper for fetching lyrics           |
| `mutagen`      | Audio metadata read/write (MP3, FLAC, WMA)       |

No `requirements.txt`, `setup.py`, or `pyproject.toml` exists. Dependencies must be installed manually:

```bash
pip install lyricsgenius mutagen
```

## Running the Application

```bash
python LyricsUpdater.py
```

The script prompts interactively:
1. Paste the folder path containing audio files
2. Choose whether to overwrite existing lyrics (`yes`/`no`)

It then walks the folder recursively and processes every `.mp3`, `.flac`, and `.wma` file found.

## Code Architecture

The entire application lives in `LyricsUpdater.py` (74 lines) with three functions:

### `get_lyrics(song_title, artist)` — lines 12–19
Queries the Genius API. Returns the lyrics string or `None` on failure/not found.

### `embed_lyrics(file_path, lyrics, file_type)` — lines 21–35
Writes lyrics into the file's metadata using format-specific tags:
- **MP3**: `USLT` ID3 frame (Unsynchronized Lyrics), UTF-8 encoded, language `eng`
- **FLAC**: Vorbis comment tag `lyrics`
- **WMA/ASF**: Tag `WM/Lyrics`

### `process_folder(folder_path, overwrite)` — lines 37–69
Main loop. Uses `os.walk` for recursive traversal. Reads format-specific metadata tags to extract title and artist, checks for existing lyrics, calls `get_lyrics`, then `embed_lyrics`. Prints status messages throughout.

### `__main__` block — lines 71–74
Collects user input and invokes `process_folder`.

## Metadata Tag Names by Format

| Field           | MP3 (EasyID3) | FLAC (Vorbis) | WMA (ASF)     |
|-----------------|---------------|---------------|---------------|
| Song title      | `title`       | `title`       | `Title`       |
| Artist          | `artist`      | `artist`      | `WM/ARTISTS`  |
| Existing lyrics | `USLT`        | `lyrics`      | `WM/Lyrics`   |

Note the case difference for WMA — `Title` (capital T) and `WM/ARTISTS` differ from the lowercase keys used by EasyID3 and FLAC. This is already handled in the code at lines 52–56.

## Known Limitations and Issues

- **Hardcoded API key**: The Genius API key is embedded directly in the source at line 10. It should be moved to an environment variable or config file before any public/production use.
- **No dependency file**: There is no `requirements.txt`. Running the script requires manually installing `lyricsgenius` and `mutagen`.
- **No tests**: There are no unit or integration tests in this repository.
- **No input validation**: Folder paths are passed directly to `os.walk` with no validation.
- **Print-only feedback**: The application uses `print()` statements instead of the `logging` module.
- **No docstrings**: Functions have no docstrings.

## Development Conventions

- **Language**: Python 3.6+
- **Naming**: `snake_case` for all functions and variables
- **String formatting**: f-strings (not `.format()` or `%`)
- **File type detection**: Based on file extension (`.mp3`, `.flac`, `.wma`) via `str.endswith()`
- **Error handling**: Try/except in `get_lyrics`; other functions have none
- **Style**: No formatter or linter is configured — follow the existing minimal style

## Git Workflow

The default branch is `master`. No CI/CD pipelines or GitHub Actions workflows are configured.

When working on this repository under the AI-assisted workflow, develop on the branch named `claude/add-claude-documentation-jjfi0` and push to that branch.

```bash
git add <files>
git commit -m "Descriptive commit message"
git push -u origin claude/add-claude-documentation-jjfi0
```

## Commit History Summary

| Hash    | Date       | Change                                         |
|---------|------------|------------------------------------------------|
| 6c65004 | 2025-01-02 | Fix WMA tag name differences (Title, WM/ARTISTS) |
| 844946e | 2025-01-01 | Add WMA support                                |
| 32b63a3 | 2025-01-01 | Add FLAC support and interactive user input    |
| fac1e0c | 2025-01-01 | Rename Testing.py → LyricsUpdater.py          |
| c302c77 | 2025-01-01 | Initial commit                                 |
