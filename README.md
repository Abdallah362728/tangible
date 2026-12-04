# Tangible

Teachers photograph a textbook page; the school 3D printer makes the object for tomorrow's class.

**Live demo:** https://tangible-eta.vercel.app. It is made to be opened on a phone. On a computer it shows inside a phone frame.

> Hackathon prototype with sample data. There is no backend: the camera, voice input and printer are simulated.

## The demo flow

1. **Photograph a page.** The camera shows a textbook page with a contour map.
2. **Say what you need.** Tap the mic (simulated) or type a request, for example "make the steep side easy to feel and mark the summit".
3. **Check the 3D model.** A relief model built from the contour lines. "Contour layers" switches between stepped layers and a smooth surface.
4. **Print for tomorrow.** Pick the number of copies and the size, see the print time, filament and cost, then get the activity sheet.
5. **Share** the model with the department library.

In the library, "Cut-away Earth" opens a second example: a model of the Earth's layers.

## Project structure

It is a single static page with no build step.

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and JS in one file |
| `contour-map.jpg` | The textbook photo used in the camera screen |
| `icon.svg`, `icon.png` | Favicon and home-screen icon |

Libraries are loaded from a CDN: three.js r128 with OrbitControls, and the Inter fonts.

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

To try it on your phone, open `http://<your-computer-ip>:8000` with the phone on the same Wi-Fi.

## Where things are in `index.html`

- `LES`: the lesson data (`relief` and `earth`): legend, checklist, sizes, print times and the activity sheet
- `interpret()`: turns the spoken or typed request into model settings (keyword matching)
- `start3d()` / `apply3d()`: the three.js scene. `hRaw()` is the terrain height field and `terr()` makes the contour steps
- `est()`: the print time, filament and cost estimate
- `scr(id)`: screen navigation. `t-*` screens are tabs and `f-*` screens are flow steps

## Deploying

Every push to `main` deploys to https://tangible-eta.vercel.app automatically. **That link is in the jury QR code**, so check your change locally before you push to `main`. For bigger changes, work on a branch and open a pull request: Vercel gives every branch its own preview link.
