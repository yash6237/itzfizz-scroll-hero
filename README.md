# Itzfizz - 3D Scroll Hero

A scroll-driven 3D hero recreation for the Itzfizz web development assignment.

- Local server: `python -m http.server 8000` from this folder, then open `http://127.0.0.1:8000`
- GitHub repository: https://github.com/yash6237/itzfizz-scroll-hero
- GitHub Pages: https://yash6237.github.io/itzfizz-scroll-hero/
- Reference: https://paraschaturvedi.github.io/car-scroll-animation/

## Behaviour

- Pinned 220vh hero with a 100vh sticky track.
- Procedural Three.js sports car with body, cabin, wheels, lights, spoiler, underglow, contact shadow, ceiling beams, halo and animated light bars.
- Scroll progress drives car position, camera parallax, wheel rotation, neon trail and a progress bar; the car turns to face the scroll direction.
- WELCOME ITZFIZZ letters reveal and reverse with scroll as the car reaches them.
- Four compact impact cards sit in a staggered left-side column with subtle accent lines.
- Cinematic fog, grid road, particles, soft top/bottom veil blending and a light connector between the stats and the car.

## Stack

HTML, CSS, JavaScript, React 18, Tailwind CSS, GSAP 3, ScrollTrigger and Three.js r128.

## Run locally

Serve this folder with any static file server. For example:

`python -m http.server 8000`

Then open `http://127.0.0.1:8000` in a browser.
