# Council Script Notes

Cursor Agent skill that turns an existing Honolulu City Council verbatim transcript into chronological meeting notes.

This is step 2 of 2. Run [council-script](https://github.com/minbualoha/council-script) first so `transcript-*.txt` files already exist. This skill does **not** download videos and does **not** write a separate notes summary.

## Install

Copy or clone this folder into your Cursor personal skills directory:

```text
~/.cursor/skills/council-script-notes/
```

Or on Windows:

```text
C:\Users\<you>\.cursor\skills\council-script-notes\
```

## Use

In Cursor, ask for **council script notes** after the transcripts are saved.

Default save folder is in `SKILL.md`. Notes are written as `notes-YYYY-MM-DD-short-meeting-title.txt` next to the matching transcript.

## Contents

- `SKILL.md` — source rules, chronological numbering, and notes format
