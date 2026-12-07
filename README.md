# Korean History Games

A small collection of browser games for teaching Korean history in elementary school classrooms. Each game takes students to a different period, from the Neolithic age to the Goryeo dynasty, and lets them learn by doing instead of only reading.

**Play now:** https://9556rlawjddls-lab.github.io/Korean-history-games/

## Games

| Game | Period | What students do | Link |
| --- | --- | --- | --- |
| 빗살무늬 토기 만들기 (Make Comb-pattern Pottery) | Neolithic | Shape clay, carve patterns with shells, bones and stones, then fire the pot | [Play](https://9556rlawjddls-lab.github.io/Korean-history-games/bitsalmunui/) |
| 첨성대에서 별따기 (Catch Stars at Cheomseongdae) | Silla | Collect as many stars as possible in one minute at Cheomseongdae, the Silla observatory | [Play](https://9556rlawjddls-lab.github.io/Korean-history-games/cheomseongdae/) |
| 몽골의 침입을 막아라! (Stop the Mongol Invasion!) | Goryeo | Make choices, fight the Mongol army and sail a Goryeo ship to Ganghwa Island | [Play](https://9556rlawjddls-lab.github.io/Korean-history-games/ganghwado/) |

All in-game text is in Korean.

## How to use

### In class (students)

1. Open the main page on a tablet, Chromebook or PC: https://9556rlawjddls-lab.github.io/Korean-history-games/
2. Tap a game card and press the start button.
3. Follow the on-screen instructions. The games work with touch and mouse.

Tips for teachers:

- Share the main page link (or a QR code of it) so students can choose a game, or share a single game link to keep the whole class on the same activity.
- No sign-up, login or installation is needed, and no student data is collected or saved.
- Landscape orientation is recommended on tablets.

### Run locally

The games are plain HTML files with no build step and no external libraries.

```sh
git clone https://github.com/9556rlawjddls-lab/Korean-history-games.git
cd Korean-history-games
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. You can also open any `index.html` file directly.

## Project structure

```text
.
├── index.html               # Game menu (landing page)
├── bitsalmunui/index.html   # Make Comb-pattern Pottery
├── cheomseongdae/index.html # Catch Stars at Cheomseongdae
├── ganghwado/index.html     # Stop the Mongol Invasion!
└── .nojekyll                # Serve files as-is on GitHub Pages
```

## Deployment

The site is published with GitHub Pages from the root of the `main` branch. Any change pushed to `main` goes live within a minute or two.

To add a new game, create a new folder with an `index.html` file and add a card for it in the root `index.html`.

## Privacy

The games run entirely in the browser. They do not use cookies, analytics, accounts, API keys or any server, and they do not store anything students enter.
