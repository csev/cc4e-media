# CC4E media tree

Binary media for [C Programming for Everybody](https://www.cc4e.com), used with
`/Users/csev/htdocs/cc4e/media.env` (`MEDIA_ROOT` points here).

Course site: `/Users/csev/htdocs/cc4e`  
`lessons.json` `media` paths are relative to this directory.

## Layout

```text
cc4e-media/
  week01-history/
  week02-python/
  …
  week91-kr-08/
  captions/           # vtt/srt/txt next to the same relative path
  whisper/            # vocabulary, replacements, and description drafts
  media.yaml
  media.env
  README.md
```

Retired masters live beside this folder in `cc4e-media-archive/`.

`captions/` holds the transcript next to the same relative path (`.vtt`, `.srt`,
and `.txt`). `whisper/` holds the vocabulary and replacement files. Titles and
descriptions live in `media.yaml`.

Source `media.env` in this folder before running `tv`. Course tools still use
`/Users/csev/htdocs/cc4e/media.env`.

## Keeping this tree in sync

`media.yaml` in this folder is the publish surface for titles, descriptions,
and YouTube ids. After replacing a live file or editing a title:

```bash
source /Users/csev/htdocs/cc4e/media.env
cd /Users/csev/htdocs/cc4e

compare-media-root.py
compare-lessons.py
update-media-meta-from-fs.py          # dry-run; add --apply to write media.yaml
update-lessons-from-media-yaml.py --dry-run
# update-lessons-from-media-yaml.py   # copy media.yaml titles into lessons.json
```
