# Problem 14 video: Curves, Trigonometry, and Color Schemes

Demo drawing: **jellyfish** (the source is in `video_demo.txt`; it isn't one of the
built-in examples). Target length: about 1:45, with roughly 240 words of narration
and room for pauses. The hard limit is 2:00.

## Before you record

1. Run `gleam dev` and open http://localhost:8000, or open your deployed site.
2. In the Drawing menu, choose **+ New drawing…** and name it `jellyfish`.
3. Select all the starter code in the editor, then paste everything from
   `video_demo.txt`.
4. Set Shape to **0**, Speed to **1×**, and Colors to **Classic**.
5. Zoom the browser to about 110–125% so the code is readable, and scroll the
   editor to the top.
6. Do one practice run. The full drawing takes about 11 seconds to animate.

## Timeline of the drawing (at 1× speed)

| Time      | What appears                                     | Shapes used            |
|-----------|--------------------------------------------------|------------------------|
| 0–2 s     | The big bell                                     | `Arc` (180° → 360°)    |
| 2.4–4.2 s | Two nested domes inside the bell                 | `Arc`                  |
| 3.8–4.8 s | Eyes, then the smile                             | `Circle`, `Arc`        |
| 4.8–6.6 s | Scalloped rim, left to right                     | `Curve`                |
| 6.6–10 s  | Nine tentacles, one after another                | `Curve` + `sin`        |
| 9–11.4 s  | Bubbles                                          | `Circle` + `cos`       |

## Outline and narration

**0:00–0:15 · Intro** (app open on jellyfish, canvas empty or finished)
> "Hi! For my Animator extension, I added curves. Before, every drawing had to be
> made from straight lines, and since the language only has integers, drawing
> anything round was basically impossible."

**0:15–0:45 · New shapes** (press ↺ Reset and narrate while it draws)
> "So I added three new shapes that work anywhere a Line does. The bell you see
> drawing right now is an Arc, which is part of a circle between two angles in
> degrees. The eyes are Circles, which take a center and a radius. And this wavy
> rim and all the tentacles are Curves, which are Bézier curves that bend toward a
> control point. You can see they're traced like a pen, just like lines."

**0:45–1:05 · Code features** (scroll to `draw` and `ribs`, then point at each line)
> "In the code, the new shapes are normal records. Here I build the bell with
> labelled arguments, and then the other functions read its fields, like
> bell.radius and bell.center.y, so the domes, the face, and the rim all fit the
> bell."

**1:05–1:30 · sin and cos** (point at `sin(t * 8 + i * 25, 70)`, then drag Shape slowly from 0 to 100)
> "I also added integer sine and cosine. sin of an angle and a scale gives you the
> scale times the sine, rounded, so everything stays an integer. Each tentacle gets
> its own phase, so when I drag the slider, they ripple like they're in a current,
> and the bubbles, which are spread out using cos, float up."

**1:30–1:50 · Color schemes** (Colors: Rainbow → Sunset → Mono; optionally Reset once on Rainbow)
> "Last, there's a Colors menu. Rainbow and Sunset color the paths from first to
> last, so you can see the order the drawing is built in: bell first, bubbles last.
> Switching doesn't restart the animation, and your choice is remembered. That's my
> extension. Thanks for watching!"

## Recording tips

- Keep the mouse still while you're talking about the canvas, and move it slowly
  when you point at code.
- If you're running long, cut the "Code features" section first. Shapes, sin/cos,
  and colors are the essential parts.
- Export as MP4. Upload it to Google Drive, then go to **Share → General access →
  Anyone with the link (Viewer)** and copy the link.
