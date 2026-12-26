---
name: "script-photos"
description: "Use when the user gives a video script and wants real photos for editing. Finds and downloads photos for each script line, numbered in script order. Photos only, no video or AI images."
---

# Script Photos

Turn a video script into a folder of real photos, named in script order, ready to drop on an editing timeline.

**Deliver photos only.** No video clips, no AI-generated images, no editing, no captions.

## 1. Read the script and list the shots

Go line by line. Make a shot for each thing a viewer could be shown: a person, place, product, company, event or object. Skip lines with nothing to show, or use one concrete scene for them ("I was exhausted" becomes "tired student at desk").

For each shot write 2 or 3 search queries, most specific first, in English, 2 to 4 words each. Use the full proper name when the script names something ("Nuremberg Castle", not "castle"). Resolve "he", "it" and "there" from context. If the script is in Tamil, German or another language, translate the queries only.

Save as `shots.json`, in script order:

```json
[
  {"name": "Nuremberg Castle", "queries": ["Nuremberg Castle", "Kaiserburg Nürnberg"]},
  {"name": "Tired student", "queries": ["student sleeping desk", "tired student library"]}
]
```

Don't stop to ask about the list. Default to 3 photos per shot unless the user says otherwise.

## 2. Download

Save this as `get_photos.py` and run `python3 get_photos.py shots.json photos 3`. It needs only Python 3 and no API key. It searches Wikimedia Commons, then Openverse, and skips images under 1000 px wide.

```python
import json, re, sys, time, urllib.parse, urllib.request
from pathlib import Path

UA = {"User-Agent": "script-photos/1.0 (personal video editing helper)"}
EXT = {"image/jpeg": ".jpg", "image/png": ".png", "image/webp": ".webp"}

def get(url):
    with urllib.request.urlopen(urllib.request.Request(url, headers=UA), timeout=40) as r:
        return r.read(), r.headers.get_content_type()

def api(base, **params):
    return json.loads(get(base + "?" + urllib.parse.urlencode(params))[0])

def clean(s):
    return re.sub(r"\s+", " ", re.sub(r"<[^>]+>", "", s or "")).strip()

def commons(q):
    d = api("https://commons.wikimedia.org/w/api.php", action="query", format="json",
            generator="search", gsrnamespace=6, gsrlimit=15, gsrsearch="filetype:bitmap " + q,
            prop="imageinfo", iiprop="url|size|mime|extmetadata", iiurlwidth=1920)
    for p in sorted(d.get("query", {}).get("pages", {}).values(), key=lambda p: p.get("index", 0)):
        i = (p.get("imageinfo") or [{}])[0]
        if i.get("mime") not in EXT or i.get("width", 0) < 1000:
            continue
        m = i.get("extmetadata", {})
        v = lambda k: clean(m.get(k, {}).get("value"))
        yield {"url": i.get("thumburl") or i["url"], "page": i["descriptionurl"], "title": p["title"],
               "by": v("Artist") or "unknown", "license": v("LicenseShortName") or "check page"}

def openverse(q):
    d = api("https://api.openverse.org/v1/images/", q=q, page_size=15,
            license_type="commercial,modification")
    for i in d.get("results", []):
        if (i.get("width") or 0) < 1000:
            continue
        yield {"url": i["url"], "page": i["foreign_landing_url"], "title": i.get("title") or "",
               "by": i.get("creator") or "unknown",
               "license": f"{i['license']} {i.get('license_version') or ''}".strip()}

def main(shots_file, out="photos", per_shot=3):
    out = Path(out); out.mkdir(parents=True, exist_ok=True)
    credits, seen, missing = [], set(), []
    for n, shot in enumerate(json.loads(Path(shots_file).read_text(encoding="utf-8")), 1):
        slug = re.sub(r"[^\w]+", "-", shot["name"].lower()).strip("-")[:40]
        got = 0
        for q in shot["queries"]:
            for source in (commons, openverse):
                if got >= per_shot: break
                try: found = list(source(q))
                except Exception as e: print(f"  {source.__name__} failed: {e}"); continue
                for c in found:
                    if got >= per_shot: break
                    if c["page"] in seen: continue
                    try: data, mime = get(c["url"])
                    except Exception: continue
                    if mime not in EXT: continue
                    got += 1; seen.add(c["page"])
                    f = f"{n:02d}_{slug}_{got}{EXT[mime]}"
                    (out / f).write_bytes(data)
                    credits.append(f"{f} | {c['title']} | {c['by']} | {c['license']} | {c['page']}")
                    time.sleep(0.5)
        print(f"{n:02d} {shot['name']}: {got} photo(s)")
        if not got: missing.append(shot["name"])
    (out / "credits.txt").write_text("\n".join(credits) + "\n", encoding="utf-8")
    if missing: print("NO PHOTO FOUND:", ", ".join(missing))

if __name__ == "__main__":
    main(sys.argv[1], *(sys.argv[2:3] or ["photos"]), per_shot=int(sys.argv[3]) if len(sys.argv) > 3 else 3)
```

**If the network blocks the sites** (403 or proxy error), don't retry other routes. Tell the user these hosts need allowing in their network settings: `commons.wikimedia.org`, `upload.wikimedia.org`, `api.openverse.org`, `live.staticflickr.com`. Or they can run the skill in Claude Code on their own computer. Meanwhile, if an image search tool is available, show photos for each shot in the chat, in script order, and say these are previews whose usage rights haven't been checked.

## 3. Check the photos

Look at the downloaded photos. Delete wrong subjects, drawings, maps, logos, scans and anything blurry, and remove their lines from `credits.txt`. For a shot left empty, try new queries once in a separate folder, then move the good ones in under that shot's number and add their credit lines. Never swap in a photo of a different person, place or product: report the gap instead.

## 4. Deliver

In a chat, zip the `photos` folder and send that one file. On the user's computer, leave the folder beside the script and say where it is.

Reply briefly with:

- how many photos, for how many shots
- any shot with no good photo
- which photos need a credit (every CC BY or CC BY-SA one), pointing to `credits.txt`

A free licence covers the photo's copyright, not the consent of people shown in it. Mention this only if the video is an ad or sponsored.
