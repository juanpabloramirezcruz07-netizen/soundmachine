# SOUNDMACHINE website

A one-page static site: plain HTML, no build step, no server code. It works on any web host.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The whole site: text, layout, animations, the German and Spanish translations, and the editable lists of links, releases, shows and videos |
| `media/` | Short black-and-white loops from live sets (MP4, no sound), each with a `.jpg` still shown before it plays |
| `images/` | Live photos, plus `share.jpg` for link previews on WhatsApp, Instagram and Facebook |
| `images/covers/` | Put release cover art here (square JPG or PNG, about 1000 × 1000 px) |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |

Upload everything in this folder, keeping the same structure. `index.html` must stay at the top level.

## Edit the content

Open `index.html` in a text editor (TextEdit in plain-text mode, VS Code, or similar) and search for `EDIT YOUR CONTENT HERE`. Everything you are likely to change is in that block. Save the file and reload the page to check it.

### Music links (Music section)

The Music section, and its links in the menu and footer, stay hidden until you add at least one link or release.

```js
const LISTEN = {
  spotify: 'https://open.spotify.com/artist/…',
  bandcamp: 'https://soundmachinemx.bandcamp.com',
  soundcloud: 'https://soundcloud.com/…',
  apple: '',
  youtubeMusic: ''
};
```

An empty `''` hides that button. Links must start with `https://`.

Add each release inside `const RELEASES = [ … ];`, newest first, one per line, each ending with a comma:

```js
const RELEASES = [
  { title: 'Datos humanos', type: 'EP', year: 2027, cover: 'images/covers/datos-humanos.jpg', links: { spotify: 'https://…', bandcamp: 'https://…' } },
];
```

`cover` is optional. Without it the site draws a black cover with the title and a lime square.

### Shows

Add a line to `const SHOWS`:

```js
{ d: '2027-03-14', event: 'Festival name', place: 'Stage, City', note: 'Datos humanos' },
```

Use the date format `YYYY-MM-DD`. Shows from today on appear as upcoming; past ones move to Recent by themselves. With no upcoming shows, the site says booking is open. `STAGES` is the short list of places you have played, shown beside the dates.

### Videos

- `CLIPS` are the silent loops in the Watch grid. `size: 'wide'` spans two columns, `size: 'tall'` is for vertical video, `dim: true` darkens a bright clip so its caption reads. `yt` adds a button that opens the full set from YouTube.
- `VIDEOS` is the Full recordings list. Entries with `yt` (a YouTube video id, the part after `v=` or `youtu.be/`) play on the page; entries with `url` open in a new tab.

To add a new loop, export a short clip (8–12 s, no sound, about 960 px wide, under 3 MB), put it in `media/` with a `.jpg` still, and add a line to `CLIPS`.

## Languages

The site is in English, German and Spanish. The globe button in the header opens a menu that lists each language in its own name: English, Deutsch, Español.

- **First visit:** the page opens in the visitor's browser language if it is German or Spanish, and in English otherwise.
- **After a choice:** the browser remembers the visitor's pick on later visits.
- **Links in one language:** `https://soundmachinemx.com/?lang=es` always opens in Spanish and `?lang=de` in German. Use these when you send the site to a Spanish- or German-speaking promoter.

English is written in the page itself. The German and Spanish versions are in the `TRANSLATIONS` block of `index.html`, one line per text:

```js
'Book a show': ['Contratar un show', 'Show buchen'],
```

The English on the left must match the page word for word. If you change an English sentence in the page, change it on the left of its line too, or that sentence will show in English in all three languages. A new text with no line, such as a new show or video title, also stays in English until you add one.

The Spanish uses the wording of the Exploraciones Sonoras application (the five movements, the concept and the rider terms) where the two say the same thing.

## Motion

The dot-matrix logo, the Datos humanos waveform, the loops and the small scan effects run only while they are on screen. Visitors who ask their phone or computer to reduce motion see a still version, and anyone can switch motion off with the **Motion** button in the footer (also in the header on wide screens).

## Where it's hosted

The live site is https://soundmachinemx.com, served by GitHub Pages from this repository's `main` branch. The domain is registered at GoDaddy, whose DNS points to GitHub Pages (four A records for `@`, and a CNAME for `www`). To update the site, change the files here: GitHub republishes within a minute or two.

If you move the site to another domain, change `canonical`, `og:url` and `og:image` in `index.html` to the new address.

## Checks

- **YouTube link:** the press kit gives `youtube.com/soundmachinemx`. If that doesn't open your channel, replace it in `index.html` with the address from your channel page, for example `https://www.youtube.com/@soundmachinemx`.
- **Drive videos:** the five Drive excerpts only play for visitors if each file is shared as "Anyone with the link".
- **Public contact details:** the email and phone/WhatsApp number appear on the page, so anyone who visits can see them.

## Notes on the content

All text comes from the SOUNDMACHINE press kit (EPK and one-sheet) and the Exploraciones Sonoras application. Two details differ between these documents:

- Soundcheck: 30 min, from the one-sheet (the larger EPK says 45–60 min)
- Table: about 180 × 80 cm, from the Exploraciones Sonoras application (the one-sheet says 180 × 100 cm, the larger EPK 180–240 cm)

Change them in the Technical rider section of `index.html` if needed.
