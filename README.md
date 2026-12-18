# Love Heart 3D

**[▶ Open the live demo](https://soniyashaik29.github.io/love-heart-3d/)**

A 3D heart built entirely from the words **“I love you”** in **104 real languages**, all in shades of pink. Drag to spin it, scroll or pinch to zoom in until every word is sharp, and tap any word to see which language it is.

## Live demo

https://soniyashaik29.github.io/love-heart-3d/

Works on desktop and mobile. It needs an internet connection, because it loads three.js and the Fraunces font from CDNs.

## How to use

| Action | Desktop | Phone |
| --- | --- | --- |
| Spin the heart | Click and drag | Swipe |
| Zoom in or out | Scroll wheel, or the + and − buttons | Pinch, or the + and − buttons |
| See a word’s language | Click a word | Tap a word |

## Features

- A heart formed only from words (about 1,900 on desktop, 1,100 on phones), with no other shape underneath
- 104 languages and scripts, including Telugu, Hindi, Tamil, Japanese, Arabic, Swahili, Hawaiian and Quechua
- Sharp text when zoomed in
- Gentle heartbeat pulse and slow rotation (both reduced when the device asks for reduced motion)
- A single `index.html` file with no build step

## Run it locally

Open `index.html` in a browser.


## About the languages

There are roughly 7,000 living languages in the world. This project includes the 104 whose phrase could be written with confidence. The remaining languages are left out on purpose, because an invented phrase can be meaningless or offensive.

To add a language, add one line to the `W` array in `index.html`:



Please have a native speaker check any new phrase before you add it.

## How it works

- The heart is the implicit surface `(x² + 2.25y² + z² − 1)³ − x²z³ − 0.1125y²z³ = 0`.
- Words are placed at random points on that surface, kept apart by a spatial grid, and drawn as camera-facing sprites.
- Each language has one high-resolution text texture, tinted in one of four pinks.

## Built with

- [three.js](https://threejs.org) r128
- [Fraunces](https://fonts.google.com/specimen/Fraunces) for the title

## License

MIT
