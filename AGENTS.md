# AGENTS.md

## JSON data files (`data/*.json`)

After editing any file in `data/`, validate it before committing:

```bash
python3 -c "import json; json.load(open('data/people.json'))" && echo "valid"
```

A trailing comma after the last element in an array or object is a common mistake that breaks the page silently.

## Local preview

Run `make serve` (a plain `python3 -m http.server 8000`) and open http://localhost:8000. Run it in the background; do not add a `.claude/launch.json`.

## Publication videos (`pubs/*.mov`)

`pubs/` is a symlink to `../pubs` (a separate git repo, `/Users/taiya/github/pubs`). If it is missing or dangling, clone it next to this repo and re-create the link:

```bash
git clone git@github.com:taiya/pubs.git ../pubs   # https: https://github.com/taiya/pubs.git
ln -s ../pubs pubs
```

**Changes inside `pubs/`:** the site repo does not track `pubs/` (it is a symlink), so edits there are never seen by the site repo's git. When asked to change files in `pubs/`, treat it as if it were part of this repo: after making the change, commit and push it from inside the pubs repo (`cd pubs && git add <files> && git commit && git push origin main`), without waiting to be asked separately. Commit only the files you changed.

The small teaser videos there (`<key>.mov`, one per publication) all use this format; convert anything new to match:

- Container: `.mov`
- Video codec: H.264 (`libx264`), pixel format `yuv420p` (HEVC is not portable across browsers)
- Resolution: 384×216 (16:9)
- Frame rate: 30 fps
- Audio: none
- Typical size: ~20 KB to 2 MB; duration ~2 to 42 s

Conversion command:

```bash
ffmpeg -i in.mov -an -vf "scale=384:216,fps=30" -c:v libx264 -pix_fmt yuv420p -crf 23 -movflags +faststart out.mov
```

Check a file with:

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate -of csv=p=0 file.mov
# expected: h264,384,216,30/1
```

### Tools used for conversion

- `ffprobe` / `ffmpeg` (found at `/opt/miniconda3/bin`; any ffmpeg with `libx264` works). Install with `brew install ffmpeg` if missing.
- Batch pattern used to normalize the folder: for each `pubs/*.mov`, run `ffprobe` and compare against `h264,384,216,30/1`; for mismatches, re-encode to a temp file with the command above, then `mv` it over the original (the `pubs` repo is under git, so `git checkout` restores originals).

```bash
cd pubs
for f in *.mov; do
  s=$(ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate -of csv=p=0 "$f")
  if [ "$s" != "h264,384,216,30/1" ]; then
    ffmpeg -v error -y -i "$f" -an -vf "scale=384:216,fps=30" -c:v libx264 -pix_fmt yuv420p -crf 23 -movflags +faststart /tmp/conv.mov && mv /tmp/conv.mov "$f"
  fi
done
```
