# 3d

Technical 3D: a two-stroke AM6 engine and a planetary gearbox modelled and rendered in Blender, plus real-time WebGL where light is traced exactly through glass.

## Pieces

### AM6 Engine — [`am6-engine/`](am6-engine/)

A 50 cc two-stroke AM6 motorcycle engine modelled part by part in Blender: crankcase, cylinder and head, crank and rod, clutch, gearbox, stator, carburettor and kick starter, with every part in place and moving as it would in a running engine. Rendered as studio photographs, plus a directed sequence of the engine at work.

![AM6 engine, three-quarter view](am6-engine/1-hero-three-quarter.jpg)

| | |
|---|---|
| ![Low profile](am6-engine/2-low-profile.jpg) | ![Clutch side](am6-engine/3-clutch-side.jpg) |
| ![Top three-quarter](am6-engine/4-top-three-quarter.jpg) | |

Watch the engine at work: [`am6-engine-sequence.mp4`](am6-engine/am6-engine-sequence.mp4) (30 s).

### Planetary Gearbox — [`planetary-gearbox/`](planetary-gearbox/)

A planetary gear stage modelled and rendered in Blender: a hero still, a close-up and a short animation of the gears running.

![The gearbox](planetary-gearbox/planetary-gearbox-hero.png)

### Glass Prism — [`prism/`](prism/)

One flint-glass prism and a lamp throwing white light at it. Each of about 100,000 photons is traced through the glass on an exact ray, refracted by its own wavelength, so the beam splits into a spectrum where it leaves the glass and nothing ever clips through a surface. Click (or tap, or press Space) to fire a pulse of light; hold to keep firing. Raw WebGL, no library.

![The prism](prism/stills/whole.png)

## Viewing

```sh
git clone https://github.com/lawyki/3d && cd 3d
python3 -m http.server 8000
# open http://localhost:8000/prism/
```

## License

- **Code** (HTML, CSS, JavaScript, shaders): [MIT](LICENSE-MIT).
- **Visual work** (the pages as designed works, stills, renders and video): [CC BY-NC 4.0](LICENSE-CC-BY-NC-4.0).

Details in [LICENSE](LICENSE).
