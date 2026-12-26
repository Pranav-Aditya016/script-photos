# script-photos

A Claude skill that turns a video script into a folder of real photos, numbered in script order and ready for your editing timeline.

Photos only: no video clips and no AI-generated images.

## What you get

```
photos/
  01_nuremberg-castle_1.jpg
  01_nuremberg-castle_2.jpg
  02_tired-student_1.jpg
  credits.txt
```

`credits.txt` lists the title, author, licence and source page of every photo.

## Install

**Claude Code**

```
git clone https://github.com/Pranav-Aditya016/script-photos.git ~/.claude/skills/script-photos
```

**Claude app:** download `SKILL.md` and upload it as a skill.

## Use

Paste your script and say:

> Get me photos for this script

Claude lists the people, places, products and events in the script, downloads 3 photos for each, then checks them and removes wrong matches.

## Requirements

- Python 3. No packages and no API key.
- Network access to `commons.wikimedia.org`, `upload.wikimedia.org`, `api.openverse.org` and `live.staticflickr.com`. In the Claude app you may need to allow these in your settings.

## Limits

- Photos come from Wikimedia Commons and Openverse. Coverage is thinner for brand-new products, film stills and very recent news.
- Images under 1000 px wide are skipped.
- Check each photo's licence before you publish. CC BY and CC BY-SA photos need a credit.
- Early version: the file naming and credits were tested with sample data, not yet with live downloads. Please open an issue if something breaks.

## Licence

MIT for the skill. Each photo keeps its own licence.
