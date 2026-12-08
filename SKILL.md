---
name: flash-effect
description: Apply the "silhouette flash" effect to a video - the subject is turned into a solid white (or colored) cut-out for 1-2 frames at a transition, then the edit cuts to the next take. Also does a classic full-screen white flash. Use this skill whenever the user asks for a flash effect, flash transition, silhouette flash, white cut-out, subject flash, impact flash, or wants a punchy transition between two takes, even if they don't say "silhouette".
---

# Flash Effect (silhouette flash + full-screen flash)

## What the reference effect looks like
Measured from the reference tutorial (720x1280, 23.976 fps):
- Take A: person sits and talks, then stands up and walks away from the chair.
- At the end of take A the person becomes a **solid white silhouette** (pure white fill, background untouched) on **2 separate frames**, with **1 normal frame between them** (pattern: flash, normal, flash = about 0.08 s apart).
- Immediately after the second flash frame there is a **hard cut** to take B (no fade, no dissolve).
- The flash lasts about 3 frames in total (~0.13 s). It is a strobe, not a slow fade.
- A red silhouette also appeared in the tutorial's preview, so the fill color is changeable.

The flash goes on the **last frames of the outgoing clip**, right before the cut, not after it.

## Requirements
- FFmpeg + ffprobe on PATH
- Python 3 with: `pip install "rembg[cpu]" onnxruntime pillow` (subject masking; first run downloads a model)
- Only the flash frames get masked, so it is fast. This script was written to the measured reference but not run end to end on the user's machine, so run it on a short test clip first.

## Workflow
1. Get the input video and the **cut times** (seconds where take A ends / take B begins). If the user gives none, detect cuts:
   `ffmpeg -i in.mp4 -vf "select='gt(scene,0.35)',showinfo" -an -f null - 2>&1 | grep -o "pts_time:[0-9.]*"`
2. For each cut at time C, set the flash start `T = C - 3/fps` so the 3-frame pattern ends on the last frame of the outgoing clip.
3. Run the script below. Defaults: pattern `1,0,1`, color white.
4. Confirm: extract the frame at T (should show a white cut-out) and the frame at T+1/fps (normal).
5. Report the times and settings used.

## Script: silhouette_flash.py
```python
import argparse, subprocess, tempfile, os
from fractions import Fraction
from PIL import Image
from rembg import remove, new_session

ap = argparse.ArgumentParser()
ap.add_argument("inp"); ap.add_argument("out")
ap.add_argument("--times", type=float, nargs="+", required=True, help="flash start time(s) in seconds")
ap.add_argument("--pattern", default="1,0,1", help="1=silhouette frame, 0=normal frame")
ap.add_argument("--color", default="#FFFFFF")
a = ap.parse_args()

r = subprocess.check_output(["ffprobe","-v","error","-select_streams","v:0",
    "-show_entries","stream=r_frame_rate","-of","csv=p=0",a.inp]).decode().strip()
fps = float(Fraction(r))
pattern = [int(x) for x in a.pattern.split(",")]
session = new_session("u2net_human_seg")
tmp = tempfile.mkdtemp()
overlays = []

for T in a.times:
    for i, on in enumerate(pattern):
        if not on: continue
        t0 = T + i / fps
        fpng = os.path.join(tmp, f"f{len(overlays)}.png")
        opng = os.path.join(tmp, f"o{len(overlays)}.png")
        subprocess.run(["ffmpeg","-y","-loglevel","error","-ss",f"{t0:.4f}","-i",a.inp,
                        "-frames:v","1",fpng], check=True)
        img = Image.open(fpng).convert("RGB")
        mask = remove(img, session=session, only_mask=True).convert("L")
        layer = Image.new("RGBA", img.size, a.color)
        layer.putalpha(mask)
        layer.save(opng)
        overlays.append((opng, t0 - 0.5 / fps, t0 + 0.5 / fps))

cmd = ["ffmpeg","-y","-i",a.inp]
for p,_,_ in overlays: cmd += ["-i", p]
chain, last = [], "[0:v]"
for k,(p,s,e) in enumerate(overlays, 1):
    chain.append(f"{last}[{k}:v]overlay=enable='between(t,{s:.4f},{e:.4f})'[v{k}]")
    last = f"[v{k}]"
cmd += ["-filter_complex", ";".join(chain), "-map", last, "-map", "0:a?",
        "-c:v","libx264","-preset","medium","-crf","18","-pix_fmt","yuv420p","-c:a","copy", a.out]
subprocess.run(cmd, check=True)
```
Usage: `python silhouette_flash.py in.mp4 out.mp4 --times 1.04 --color "#FFFFFF"`
Red version: `--color "#FF2A2A"`. Single long flash: `--pattern 1,1,1`.

## Variant: full-screen flash (no masking)
```bash
ffmpeg -y -i in.mp4 -vf "eq=brightness='gte(t,1.0)*max(0,1*(1-(t-1.0)/0.30))':eval=frame" \
  -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a copy out.mp4
```
Sum extra `gte(t,T)*max(0,S*(1-(t-T)/D))` terms for more flashes. Keep `eval=frame`.

## Rules
- Use sparingly: one flash moment per cut, at most 3 flash frames, never more than 3 flashes per second (photosensitivity).
- Do not overwrite the original; write `<name>_flash.mp4`.
- If the mask looks bad (hair, chair merged with subject), retry with `new_session("isnet-general-use")` or tell the user.
- Output must keep the input resolution, fps and audio.
