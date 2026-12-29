# SOUNDMACHINE website

A one-page static site: plain HTML, no build step, no server code. It works on any web host.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The whole site: text, layout and the editable lists of links, releases, shows and videos |
| `images/` | Live photos from the press kit, resized for the web, plus `share.jpg` for link previews |
| `images/covers/` | Put release cover art here (square JPG or PNG, about 1000 × 1000 px) |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |

Upload everything in this folder, keeping the same structure. `index.html` must stay at the top level.

## Add your music links (Listen section)

The Listen section, and its links in the menu and footer, stay hidden until you add at least one link or release.

1. Open `index.html` in a text editor (TextEdit in plain-text mode, VS Code, or similar).
2. Search for `EDIT YOUR CONTENT HERE`.
3. Paste your profile links between the quotes:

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

4. Add each release inside `const RELEASES = [ … ];`, newest first, one per line, each ending with a comma:

   ```js
   const RELEASES = [
     { title: 'Datos humanos', type: 'EP', year: 2026, cover: 'images/covers/datos-humanos.jpg', links: { spotify: 'https://…', bandcamp: 'https://…' } },
   ];
   ```

   `cover` is optional. Without it the site draws a black cover with the title and a red dot.

5. Save the file and reload the page to check it.

## Add a show

In the same place, add a line to `const SHOWS`:

```js
{ d: '2027-03-14', event: 'Festival name', place: 'City · Stage', time: '9:00 PM', note: 'Set name' },
```

Use the date format `YYYY-MM-DD`. Shows from today on appear as upcoming; past ones move to Recent by themselves. With no upcoming shows, the site says booking is open.

## Put it online

Any static host works. Three free options:

- **Netlify Drop:** go to app.netlify.com/drop and drag this whole folder onto the page. You get a link at once, and can add your own domain in the site settings.
- **Cloudflare Pages:** create a project, choose "Upload assets", and upload the folder.
- **GitHub Pages:** put the files in a repository, then turn on Pages in the repository settings.

To update the site later, edit the files and upload the folder again.

## Where it's hosted

The live site is https://soundmachinemx.com, served by GitHub Pages from this repository's `main` branch. The domain is registered at GoDaddy, whose DNS points to GitHub Pages (four A records for `@`, and a CNAME for `www`). To update the site, change the files here: GitHub republishes within a minute or two.

If you move the site to another domain, change `canonical`, `og:url` and `og:image` in `index.html` to the new address.

## Checks

- **Check the YouTube link.** The press kit gives `youtube.com/soundmachinemx`. If that doesn't open your channel, replace it in `index.html` (it appears twice) with the address from your channel page, for example `https://www.youtube.com/@soundmachinemx`.
- **Public contact details:** the email and phone/WhatsApp number from the press kit appear on the page, so anyone who visits can see them.

## Notes on the content

All text comes from the SOUNDMACHINE press kit (EPK and one-sheet). Two details differ between versions of the kit, and the site uses the one-sheet's figures:

- Soundcheck: 30 min (the larger EPK says 45–60 min)
- Table: about 180 × 100 cm (the larger EPK says 180–240 cm)

Change them in the Technical rider section of `index.html` if needed.
