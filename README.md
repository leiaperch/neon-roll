<p align="center"><a href="https://leiaperch.github.io/neon-roll/"><img src="docs/images/track.jpg" alt="A green track winding between purple blocks under a blue sky" width="100%"></a></p>

<h1 align="center">SILLON</h1>

<p align="center">A rhythm game for phones where the music draws the level.<br>
<a href="https://leiaperch.github.io/neon-roll/">Play in the browser</a> · <a href="https://www.altaxia.fr/projets/sillon/">Project page</a> · <a href="README.fr.md">Lire en français</a></p>

"Sillon" is French for the groove of a record. A ball rolls along it on its own, and you steer it with one finger: avoid the obstacles, clear the gaps, pick up the diamonds and the three crowns.

The tracks and the music are both made by the code. There is no imported model and no audio file. The interface is in French.

<p align="center">
<img src="docs/images/menu.jpg" alt="Record sleeve with the list of tracks" width="31%">
<img src="docs/images/brief.jpg" alt="Card of the first track: tempo, length and best score" width="31%">
<img src="docs/images/play.jpg" alt="The ball facing a sweeping bar" width="31%">
</p>

## The record

Eleven tracks, from the slowest to the fastest. The tempo sets the speed of the ball, so the difficulty rises with it.

| Side | Track | Genre | BPM | Length |
|---|---|---|---|---|
| A | Marée Basse | Beach house | 108 | 1:11 |
| A | Boule à Facettes | Future house | 125 | 1:01 |
| A | Sous-sol, 4 h | Melodic techno | 126 | 1:01 |
| A | Grand Angle | EDM | 132 | 0:58 |
| A | Atelier | Industrial techno | 134 | 0:57 |
| B | Ascension | Trance | 136 | 0:56 |
| B | Guimauve | Future bass | 145 | 0:53 |
| B | Cartouche 03 | Chiptune | 148 | 0:52 |
| B | Contrecoup | Hardstyle | 152 | 0:51 |
| B | Grand Format | Big room | 156 | 0:49 |
| B | Roulement | Hard dance | 162 | 0:47 |

| | |
|---|---|
| ![Marée Basse, a beach at the end of the day](docs/images/beach-house.jpg) | ![Guimauve, all in pink and purple](docs/images/future-bass.jpg) |

## How it works

- **The melody writes the level.** Each accent of the lead becomes a gate, and the gate moves one column each time. Two quick notes make two quick dodges. See [`composer.js`](src/composer.js).
- **The music is the clock.** One row of the level lasts one eighth note. The ball's position is read from the audio clock, so obstacles land on the beat at any frame rate.
- **The sound is synthesised.** Instruments are computed in memory, then played through a small virtual studio. See [`synth.js`](src/synth.js).
- **Every level is checked.** A validator proves there is a way through each track, and an autopilot plays them.
- **It installs like an app.** Once added to the home screen, the game runs full screen and offline.

## Run it

```bash
npm install
npm run dev
```

The server also listens on your local network, so you can open the address it prints on your phone. To check the eleven tracks:

```bash
npm run validate
```

How to write a track is explained in the [design notes](docs/notes.md) (in French).

Built with three.js, Web Audio and Vite, without a game engine.

## Rights

Designed and coded by Altaxia, music included. This repository has no open source licence. You are welcome to read the code and play; please ask before reusing it.
