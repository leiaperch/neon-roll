<p align="center"><a href="https://leiaperch.github.io/neon-roll/"><img src="docs/images/track.jpg" alt="Une piste verte qui serpente entre des blocs violets sous un ciel bleu" width="100%"></a></p>

<h1 align="center">SILLON</h1>

<p align="center">Un jeu de rythme pour téléphone où la musique dessine le niveau.<br>
<a href="https://leiaperch.github.io/neon-roll/">Jouer dans le navigateur</a> · <a href="https://www.altaxia.fr/projets/sillon/">Page du projet</a> · <a href="README.md">Read in English</a></p>

Une bille avance seule dans le sillon d'un disque, et on la dirige d'un doigt : éviter les obstacles, franchir les trous, ramasser les diamants et les trois couronnes.

Les pistes et la musique sont produites par le code. Il n'y a ni modèle importé, ni fichier audio.

<p align="center">
<img src="docs/images/menu.jpg" alt="Pochette du disque avec la liste des pistes" width="31%">
<img src="docs/images/brief.jpg" alt="Fiche de la première piste : tempo, durée et record" width="31%">
<img src="docs/images/play.jpg" alt="La bille face à une barre balayeuse" width="31%">
</p>

## Le disque

Onze pistes, de la plus lente à la plus rapide. Le tempo fixe la vitesse de la bille, donc la difficulté monte avec lui.

| Face | Piste | Genre | BPM | Durée |
|---|---|---|---|---|
| A | Marée Basse | Beach house | 108 | 1:11 |
| A | Boule à Facettes | Future house | 125 | 1:01 |
| A | Sous-sol, 4 h | Techno mélodique | 126 | 1:01 |
| A | Grand Angle | EDM | 132 | 0:58 |
| A | Atelier | Techno indus | 134 | 0:57 |
| B | Ascension | Trance | 136 | 0:56 |
| B | Guimauve | Future bass | 145 | 0:53 |
| B | Cartouche 03 | Chiptune | 148 | 0:52 |
| B | Contrecoup | Hardstyle | 152 | 0:51 |
| B | Grand Format | Big room | 156 | 0:49 |
| B | Roulement | Hard dance | 162 | 0:47 |

| | |
|---|---|
| ![Marée Basse, une plage en fin de journée](docs/images/beach-house.jpg) | ![Guimauve, tout en rose et violet](docs/images/future-bass.jpg) |

## Fonctionnement

- **La mélodie écrit le niveau.** Chaque accent du lead devient une porte, et la porte se déplace d'une colonne à chaque fois. Deux notes rapprochées donnent deux esquives rapprochées. Voir [`composer.js`](src/composer.js).
- **La musique sert d'horloge.** Une ligne du niveau dure une croche. La position de la bille se lit sur l'horloge audio, donc les obstacles tombent sur le temps quel que soit le nombre d'images par seconde.
- **Le son est synthétisé.** Les instruments sont calculés en mémoire, puis joués à travers un petit studio virtuel. Voir [`synth.js`](src/synth.js).
- **Chaque niveau est contrôlé.** Un validateur prouve qu'il existe un passage dans chaque piste, et un pilote automatique les joue.
- **Le jeu s'installe comme une application.** Ajouté à l'écran d'accueil, il tourne en plein écran et hors ligne.

## Lancer le projet

```bash
npm install
npm run dev
```

Le serveur écoute aussi sur le réseau local : l'adresse affichée s'ouvre depuis un téléphone. Pour contrôler les onze pistes :

```bash
npm run validate
```

L'écriture d'une piste est expliquée dans les [notes de conception](docs/notes.md).

Fait avec three.js, Web Audio et Vite, sans moteur de jeu.

## Droits

Conçu et codé par Altaxia, musique comprise. Ce dépôt n'a pas de licence libre. Le code peut être lu et le jeu lancé ; pour réutiliser quelque chose, merci de demander.
