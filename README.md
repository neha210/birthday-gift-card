# Birthday Gift Card

An interactive birthday card in a single HTML file. Seven scenes: an envelope, a diary, little notes, a moving film reel, a cassette, a bouquet that blooms on tap, and a finale with falling hearts.

No installation and no build step.

## Use it

1. Download this repository (**Code → Download ZIP**) and unzip it.
2. Add your photos to the `photos` folder.
3. Open `index.html` in a browser.

## Photos

Name them `01.jpg` to `16.jpg` (lowercase `.jpg`). Any missing photo shows a numbered placeholder.

| Files | Where they appear |
|---|---|
| `01` | Diary |
| `02`, `03` | Little notes |
| `04`–`09`, `13`–`16` | Film reel |
| `10` | Cassette page |
| `11`, `12` | Last page |

If a face is cropped off, adjust the `focus` setting in `index.html`.

## Music

Put an MP3 named `song.mp3` next to `index.html`. Without it, a built-in synthesized birthday tune plays. Only share music you have the right to share.

## Text

Edit `defaults` (name, age, messages, sign-off) and `bqNotes` (bouquet messages) in `index.html`. The card is written for a mom, so other text such as "to the best mom" is in the HTML too.

The **personalize** button changes text in your own browser only. Other people will not see those changes.

## Privacy

If you fork this project or publish your own card, anything you upload to a public repository or website is visible to everyone, including your photos.

## Credits and license

Fonts (Fraunces, Caveat, Great Vibes) load from Google Fonts.

Released under the [MIT License](LICENSE).
