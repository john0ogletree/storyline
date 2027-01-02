# Storyline

A place to write a text update for Instagram at [john0ogletree.github.io/storyline](https://john0ogletree.github.io/storyline).

## In plain words

Storyline makes a picture with your words on it.
The picture is a tall story image (9:16). Your words stay inside the middle 4:5 area, so they also show in a feed post.
The numbers 9:16 and 4:5 describe the shape: width compared with height.
You can change the colours and letter style, add a footer, icons, a picture, and a watermark. Then you save the picture as a PNG file.
Everything runs in your browser. Nothing you type or add is uploaded to a server.

## Words used here

- **PNG:** a common picture file type. It keeps text and edges sharp, and it can keep a transparent background.
- **Canvas:** a blank drawing area in the browser. The script paints the words, picture, and background on it.
- **Web manifest:** a small setup file. It gives the page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Local storage (`localStorage`):** a small storage box inside the browser. It keeps data on this device only, not on a server.
- **Cookie:** a small file a website can ask your browser to store so it can remember you later. **Tracking:** tools that follow what you do across sites.
- **Service worker:** a small helper that saves copies of the page and its files in the browser for offline use.
- **Style sheet:** a file that tells web pages how to look. **Helper script:** a small set of instructions that the browser runs.
- **Content security policy:** a safety rule that limits which other sites the page may load files from.
- **Data URL:** a picture stored as text inside the page.
- **Handle:** the username a person uses on a social app.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen. **Share card:** the picture shown when a link is shared.
- **Install prompt:** the question a device shows when you choose to add a page to the home screen.
- **Pixel (px):** a tiny dot in a picture or on a screen.
- **API key:** a secret password that lets a page use an online service. This tool needs none.

## What this site is

The site uses five files: `index.html`, `storyline.js`, `sw.js`, `404.html`, and `manifest.webmanifest`.
Its styles come from [john0ogletree.github.io/css/kernel.css](https://john0ogletree.github.io/css/kernel.css) and [john0ogletree.github.io/css/storyline.css](https://john0ogletree.github.io/css/storyline.css). The Storyline page styles are in `storyline.css`.

The script draws the update on a canvas in the browser and makes the PNG files there. Nothing is uploaded, and there is no server.
The page loads the shared search box from `search.embed.js`. It highlights the words that match on the page.
There is no build step, no ready-made code packages, no cookies, no tracking, and no API keys.
The only requests to another site are for the shared style sheets, the shared helper script `site.js?v=1` from `john0ogletree.github.io/js`, the search box script from `john0ogletree.github.io/search`, the tab icon and home-screen icons from `john0ogletree.github.io/icon`, and install screenshots and share card from single-image repos under `john0ogletree.github.io`, the banner script from `john0ogletree.github.io/banner`, and the tip dialog from `john0ogletree.github.io/Tip` when someone taps the tip card.
A strict content security policy allows only those scripts, the page's own script, worker and web manifest, styles written inside the page for the tip dialog, images from `john0ogletree.github.io/icon` and single-image repos on the same origin, and pictures stored as text (data URLs), and one small line of code from the service worker that resets the banner.

The footer has an About this site note, the Updated date, a **Share this page** button, and links to `john0ogletree.github.io/Link-in-bio`, Updates, and the privacy policy at `john0ogletree.github.io/privacy`.
The shared helper script adds the **Auto**, **Light**, and **Dark** theme buttons. A visitor's theme choice stays in this browser only, in local storage (`localStorage`), and is never sent anywhere.

The tab icon and home-screen icons are in the `icon` repo at `john0ogletree.github.io/icon/storyline/`. The share card is in the `storyline-og` repo at `john0ogletree.github.io/storyline-og/og.png`.
They show the J ring around a laurel wreath with a sunny hill landscape. The tab icon follows the light or dark setting of the device. The home-screen icons stay black on white. The share card shows the mark in a white tile next to the page title.
The web manifest lets a visitor add the tool to a phone home screen and open it full screen. The install prompt shows a preview of the page.
A service worker keeps the page, its script, the shared style sheets, and the shared helper script in the browser, so the tool opens and works with no network.

## How to make a post

### 1. Write the update

The update has no character limit, so a pasted post stays whole. The counter shows how many characters the update has.
No line is cut. The text starts at 150 px and shrinks until all of it fits the safe zone. It can shrink below 1 px if there are very many line breaks.
When the fitted text is under 34 px on the 1080-wide canvas, about 12 px on a 390 px wide phone, a short note under the update field says the text is very small in the image.

The update text is not saved in the draft (the work in progress that the page remembers), so the field is empty when you come back.
When the update field has text, the page asks before it closes or reloads, so an update is not lost by accident.
The theme, font, weight, align, username, icons, backdrop, and box stay in the draft. A picture added with **Add a picture** is not saved in the draft.

A post header sits at the top of the 4:5 safe zone, above the small label and the words. All fields sit in one row: today's date in capital letters on the left, then the day and the percent of the year on the right. The row shrinks its text to fit the width. The date and the progress use the device clock and time zone. The header draws on the canvas, so it shows in both previews and in both saved PNG files, and it shows when the post has words.
The page opens with a studio bar that shows the current username.
Five starter cards show inside the preview until the post has words: **New post**, **Behind the scenes**, **A small win**, **Question for you**, and **Link in bio**.
One tap on a card fills the words and the whole look: theme, font, weight, align, backdrop, username, and icons.

### 2. Pick the look

- **Canvas:** 1080 × 1920 (9:16). The 4:5 feed safe zone is 1080 × 1350, centered. The top and bottom 285 px show only in a story. Text stays inside the safe zone, with 88 px side padding and 92 px top and bottom padding. The guide (the outline on screen that shows the safe zone) dims the top and bottom areas. The saved files have no guide.
- **Themes:** Night, Paper, Moss, Sun, Plum, and Remembrance.
- **Letter style:** three fonts already on your device, bold or regular weight, and left or center align.
- **Small label:** drawn above the update text in the top part of the safe zone. It shrinks to fit the width.
- **Highlight words:** drawn in the theme accent colour within each line.
- **Footer:** one optional text field for the whole post, such as a handle or a date. A leading `@` is added when it is missing. A long footer uses a smaller size so it stays inside the side padding. It also shows in the studio bar.
- **Footer icons:** You can add one or more platform icons: Instagram, TikTok, X, Threads, Facebook, Bluesky, GitHub, Twitch, YouTube, Snapchat, LinkedIn, Website, Cash App, Venmo, PayPal, Zelle, Ko-fi, Patreon, Substack, Spotify, Pinterest, Reddit, Discord, Telegram, WhatsApp, and Email. Tap the buttons to pick several, or **None** to clear them. The icons draw in the theme accent colour before the footer text, or alone. The icons live in the page, so the tool makes no new request.
- **Handles for each icon:** Tick **Use a different handle for an icon** to show a handle field for each selected icon. An empty field uses the footer text. Each icon with its own handle draws as an icon and handle pair. The footer wraps onto more lines when it does not fit one line.
- **Backdrop (the background behind your words):** Clean, Soft glow, Paper grain, or Soft edge. The glow, grain, and edge draw on the canvas and stay in the saved PNG files.

### 3. Add a picture (optional)

**Add a picture** opens the file picker (the window that lets you choose a file). **Change picture** or **Remove picture** replaces or clears it.
A picture file (JPEG, PNG, WebP, or another common type) up to 20 MB draws in a rounded card inside the 4:5 safe zone.
**Picture fit** has two choices. **Fill** is the default. A wide picture fills the full width of the safe zone as a card above the words. A picture taller than wide, such as a phone screenshot, sits beside the words: the picture takes one side and the words fill the other side, so the whole picture and the words show together. **Picture side** picks that side: **Left** is the default and **Right** puts the picture on the right. **Whole** keeps the picture's shape and shows the whole picture in a box above the words.
An above-the-words card takes up to 58% of the safe zone height and is centered.
The words keep a minimum size of 34 px on the canvas. When the words are long, the above-the-words card gets smaller first, down to 22% of the safe zone height. The words shrink to fit a narrow column, and a normal word does not break in the middle.
If the words still do not fit at the smallest card, they shrink more, and the editor shows its small-text note.
The picture fit and picture side choices stay in the draft and My look.

The picture shows in the preview, the shelf picture, the Share story image, and both PNG downloads.
It is never uploaded. It is not saved in the draft, My look, or the shelf. A starter card or an opened shelf post clears it.

### 4. Add a watermark (optional)

A watermark is a small mark or logo laid over the picture.
**Add watermark** opens the file picker. **Change watermark** or **Remove watermark** replaces or clears it.
An image file up to 5 MB draws as a layer over the background in the corner you pick: Top left, Top right, Bottom left, or Bottom right. It sits inside the 4:5 safe zone, so it shows in the story and the feed post.
The mark draws after the backdrop and behind the picture, the words, the small label, and the footer, so the words stay on top.
Size is Small, Medium, or Large. Opacity (how see-through it is) runs from 10% to 100%.
The mark is never uploaded. It stays in this browser in local storage (`localStorage`) under `storyline-watermark-v1`. The corner, size, and opacity stay in the draft and My look.

### 5. Preview and save

The **Story / Feed 4:5** switch under the frame changes only the preview. **Story** shows the 9:16 canvas with the guide and phone context. **Feed** shows the 4:5 crop without the guide or the phone context.
The bottom edge of the 4:5 box is also a drag control. Drag it down for Feed or up for Story, or tap it to switch.
The guide draws a soft outline, a small `4:5` label, and a drag control instead of a labelled box. A **Grid** button adds a rule-of-thirds grid (a grid that divides the picture into thirds to help place things). A **Zoom 2×** button doubles the preview.
Tap the small label, the footer, or the watermark in the preview to open its settings.

My look saves the theme, type, username, icons, backdrop, and watermark settings in `localStorage` under `storyline-look-v1`. My look can apply it again.
**Keep this post**, the download buttons, and the Share button add the post to **Your shelf**. The shelf is a local row of up to six recent posts, each with a small picture, the words, and the look. Tap a shelf card to open it in the editor, or use **Remove** or **Clear shelf**. The shelf stays in `localStorage` under `storyline-posts-v1`.

On a desktop or wide screen, the preview stays in view beside the editor.
On phones, the editor has three tabs: **Words**, **Look**, and **More**. A row of recent shelf thumbnails sits above them. The workspace keeps two columns on phones as on desktop: editor on the left, preview on the right. The field pairs and download buttons also stay in two columns at every width.

The **9:16 PNG** is the full picture. The **4:5 PNG** is the middle part only: it starts 285 pixels from the top and ends at 1635 pixels.
On a phone browser that can share files, a **Share 9:16 PNG** button opens the phone's Share menu with the story image. That makes it easy to save to Photos. Browsers that cannot share files hide that button, and the Download buttons stay as the fallback. If the browser stops the Share menu from opening, the story image downloads instead. Closing the Share menu does nothing.

### 6. The bottom dock

At the bottom of the page is a bar fixed at the bottom of the screen (the dock). A small round tip button sits above the deadline banner. The banner script from `john0ogletree.github.io/banner` adds the strip under it. The tip dialog script from `john0ogletree.github.io/Tip` loads only on the first tap of the card.
The page keeps clear space at the end for the dock. The service worker clears the banner's saved hide choice at the start of each visit, so the strip shows again.
The draft stays in this browser only, in local storage (`localStorage`).

## Share card

<img src="https://john0ogletree.github.io/storyline-og/og.png" width="520" alt="The share card for the page">

This is `og.png` in the `storyline-og` repo, 1200 × 630. It is the picture that other sites show when a link to john0ogletree.github.io/storyline is shared.

## Files

- `index.html` — the page.
- `storyline.js` — draws the update on the canvas, fits the text, draws the picture and watermark, saves the draft settings, and makes the PNG files.
- `sw.js` — keeps the page, its script, the shared style sheets, the shared helper script, and the search box script for offline use. It also clears the banner's saved hide choice. The page shows the work-in-progress notice under the header and in the footer. The saved copy is named `storyline-v42`. Change that name when the page changes in a way the old copy must not keep. The page loads the script as `storyline.js?v=42`. Raise that number with the saved copy name when a new script must show at once, because the browser can keep the old script for ten minutes. The page loads the shared style sheet as `kernel.css?v=14` and its page style sheet as `storyline.css`. The `?v=14` part is a version number. Raise it when a new look must show at once.
- `404.html` — the not-found page. It links back to `john0ogletree.github.io/Link-in-bio`, Updates, and the privacy policy.
- `manifest.webmanifest` — the web manifest. It gives the page its name, colours, icons, and screenshots for the home screen.

The site has no build step and no ready-made code packages.
