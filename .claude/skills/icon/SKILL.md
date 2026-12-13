---
name: icon
description: Create or replace a publication teaser video (pubs/<key>.mov) from a source video URL/file and a time range, in the site's required format, and wire it into data/pubs.json. Use when asked to make, cut, add, or fix a teaser/icon video for a paper.
---

# Publication teaser video

Teasers live in `pubs/` (a symlink to the separate repo `../pubs`, see `AGENTS.md` for how to re-clone it) and are shown on the site via the `icon` field of the entry in `data/pubs.json`.

## Ask the user first
Before doing anything, ask the user (use the question tool or a plain question) for every input not already stated in the request. Never guess or pick defaults:
- **Paper**: which publication. Look up candidates in `data/pubs.json` and offer the matching entry's exact `key`; if several or none match, ask. Do not invent a key.
- **Source video**: URL or local file to cut from.
- **Time range**: start and end (e.g. 00:02 to 00:06).
- **Existing teaser**: if `pubs/<key>.mov` already exists, ask whether to replace it.
- **Wiring**: always set `"icon": "/pubs/<key>.mov"` on the entry (see "Wire into the site"). Only ask if the entry already has a different `icon`.

## Rules
1. **Name**: `pubs/<key>.mov`, where `<key>` is exactly the `key` field in `data/pubs.json` (e.g. `sabour2025orbit.mov`). Never rename a key to match a file; if a key and file disagree, ask which to change.
2. **Location**: write the final file to `/Users/taiya/github/pubs/` (i.e. `pubs/`). Download sources to a temp/scratch directory, never into `pubs/`. Only download the URL the user gave.
3. **Format** (must match all existing teasers): container `.mov`, H.264 (`libx264`), `yuv420p`, 384x216 (16:9), 30 fps, no audio, CRF 23, `+faststart`. Never HEVC.
4. **Clip**: trim exactly to the requested range.

## Titles (corner labels)

When the user asks for titles/labels on the video (e.g. "left: OmniSAM, right: Ours"), use this style — matches the established look of `rong2026nexels.mov`:

- **Font**: Helvetica Neue, size 22px at 384×216 (matches nexels style; ~30px rendered height)
- **Color**: white, no background box
- **Position**: left label at `x=5:y=2`, right label at `x=w-tw-5:y=2`
- **Filter**: `drawtext` (requires system ffmpeg, not homebrew; see note below)

```bash
ffmpeg -v error -y -i intermediate.mp4 \
  -vf "drawtext=text='<LeftLabel>':x=5:y=2:fontsize=22:fontcolor=white:fontfile=/System/Library/Fonts/HelveticaNeue.ttc,
       drawtext=text='<RightLabel>':x=w-tw-5:y=2:fontsize=22:fontcolor=white:fontfile=/System/Library/Fonts/HelveticaNeue.ttc,
       fps=30" \
  -an -c:v libx264 -pix_fmt yuv420p -crf 23 -movflags +faststart /Users/taiya/github/pubs/<key>.mov
```

## 360° / little-planet teasers

For equirectangular (2:1) source videos, the "little world" / tiny-planet effect looks best as two circular spheres side by side on a black background.

**Tool split**: homebrew ffmpeg (`/opt/homebrew/bin/ffmpeg`) has `v360`; system ffmpeg has `drawtext`+`geq`. Always two-pass.

**Pass 1** — layout (homebrew):
```bash
/opt/homebrew/bin/ffmpeg -v error -y -i left.mp4 -i right.mp4 \
  -filter_complex "
    [0:v]v360=e:sg:pitch=-90,scale=176:176[L];
    [1:v]v360=e:sg:pitch=-90,scale=176:176[R];
    [L][R]hstack=inputs=2[w];
    [w]pad=384:216:16:20:black[out]
  " -map [out] -an -c:v libx264 -pix_fmt yuv420p -crf 18 /tmp/pass1.mp4
```
- Each sphere: 176×176, centered at (104,108) and (280,108) in the 384×216 frame.

**Pass 2** — circular mask + labels (system ffmpeg):
```bash
# Two-circle geq mask: blackens everything outside both spheres
# Left center=(104,108) right center=(280,108) radius=88
ffmpeg -v error -y -i /tmp/pass1.mp4 \
  -vf "geq=lum='if(gt(min(pow(X-104\,2)+pow(Y-108\,2)\,pow(X-280\,2)+pow(Y-108\,2))\,pow(88\,2)*0.98)\,0\,lum(X\,Y))':cb='if(gt(min(pow(X-104\,2)+pow(Y-108\,2)\,pow(X-280\,2)+pow(Y-108\,2))\,pow(88\,2)*0.98)\,128\,cb(X\,Y))':cr='if(gt(min(pow(X-104\,2)+pow(Y-108\,2)\,pow(X-280\,2)+pow(Y-108\,2))\,pow(88\,2)*0.98)\,128\,cr(X\,Y))',
  drawtext=text='<LeftLabel>':x=5:y=2:fontsize=22:fontcolor=white:fontfile=/System/Library/Fonts/HelveticaNeue.ttc,
  drawtext=text='<RightLabel>':x=w-tw-5:y=2:fontsize=22:fontcolor=white:fontfile=/System/Library/Fonts/HelveticaNeue.ttc,
  fps=30" \
  -an -c:v libx264 -pix_fmt yuv420p -crf 23 -movflags +faststart /Users/taiya/github/pubs/<key>.mov
```

## Convert
```bash
ffmpeg -v error -y -ss <start> -to <end> -i <source> -an \
  -vf "scale=384:216,fps=30" -c:v libx264 -pix_fmt yuv420p -crf 23 \
  -movflags +faststart /Users/taiya/github/pubs/<key>.mov
```
(`-ss`/`-to` before `-i` is fine here because the video is re-encoded.) If the source is not 16:9, crop to 16:9 first (e.g. `crop=ih*16/9:ih,`) instead of stretching.

## Verify
```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,duration -of csv=p=0 pubs/<key>.mov
# expect: h264,384,216,30/1,<requested duration>   and no audio stream
```
Make sure the local server is up. Check with `curl -sI http://localhost:8000/ | head -1`; if it does not answer `200`, start it yourself with `make serve` as a background command (repo root, do not wait for it), then re-check until it answers. Never leave the user with a link to a dead server.

## Give the user the preview links
Every time the video or the entry changes (including redos), end your message with clickable localhost links so the user can preview it:
- Direct video: `http://localhost:8000/pubs/<key>.mov`
- On the site, in context: `http://localhost:8000/?q=<url-encoded paper title or key>#pubs_list` (tell the user to hard-refresh to bypass cached files).

## Wire into the site
Set `"icon": "/pubs/<key>.mov"` on the entry in `data/pubs.json`. Edit that line only (text-level; do not reformat the file; it uses 2-space indent) and check the file still parses as JSON.

## Review, then commit and push (two repos)
Do not commit or push automatically. When the video and `data/pubs.json` change are done, show the user the result (path, size, duration, format check; offer to preview it in the browser) and ask whether they are happy and want it committed and pushed. Only on a yes, commit and push **both** repos (each has its own `origin`; run `git push origin main` in each and check the result):
- `pubs/` repo (`/Users/taiya/github/pubs`): `git add <key>.mov`, commit, push.
- Site repo (this one): `git add data/pubs.json`, commit, push. Commit only that file, but the push also sends any earlier local commits.
Finish by checking both are in sync (`git status -sb` shows no ahead/behind) and tell the user.
If the user wants changes (different range, replace, etc.), redo the video and ask again.
