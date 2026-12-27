# Double pendulum garden

A hundred double pendulums released from almost the same angle, each a millionth of a radian apart. They swing as one for several seconds, then the tiny gap grows exponentially and they fan out into chaos.

Open `index.html` in a browser, or visit the GitHub Pages site. It uses the same theme, fonts and header as charlysotelo.github.io, and shares its saved light or dark theme.

## What you can do

- Drag on the field to pick a starting pose.
- Change the number of pendulums, the gap between neighbours, the starting angles, gravity, playback speed and trail length.
- Try the presets: "Orderly swing" stays nearly regular, "Near upright" falls apart within seconds.
- Watch the log chart: a straight climb is exponential divergence.

## Physics

- Two 1 m massless rods, two 1 kg bobs, no friction; angles measured from straight down.
- Full nonlinear equations of motion, integrated with classic fourth-order Runge–Kutta at a fixed 1 ms step, independent of the frame rate.
- The energy drift readout shows the worst relative energy error across all pendulums (about 10⁻⁹ after 40 s at the default settings).

It's a single static HTML file with no build step. `.github/workflows/pages.yml` deploys it to GitHub Pages on every push to `main`.
