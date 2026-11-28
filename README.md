# My Book Shelf

A personal library you can actually look at: every book is a 3D object on a wooden bookcase. Track what you've read, what you're reading now, what's next, and who recommended it.

**Live demo:** [my-book-shelf-swart.vercel.app](https://my-book-shelf-swart.vercel.app)

## Features

- 3D books on a bookcase: hover to pull one out, click to turn it in your hand
- Tabs for All books, My reads, Reading now, To read and Recommended, with counts
- Genre tabs, search, and Shelf / Covers / List views
- Real covers from Open Library, or upload your own photo of the cover
- Star ratings, the year you finished, who recommended it and notes, on an index card
- A yearly reading goal
- One file (`index.html`), no build step, nothing to install

## Make it yours in 3 steps

1. Click **Use this template** at the top of this page, then **Create a new repository**.
2. Deploy it for free:
   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/saumya-garg/my-book-shelf)
   Or on [vercel.com/new](https://vercel.com/new), import your new repo, set **Framework Preset** to **Other**, leave the build settings empty, and click **Deploy**.
3. Open `index.html` and edit the top of the script:
   - `CONFIG`: your shelf's name and your reading goal
   - `BOOKS`: your books, one per line:
     `["Title", "Author", "Genre", year, pages, "#spineColour", "read|reading|tbr", rating 0-5, "Recommended by", yearFinished]`

   Or open your repo in Claude and say: *"Replace the books with this list: ..."*

## Good to know

- Changes you make on the site (ratings, notes, new books) are saved in that browser only. To make them permanent, open **Shelf tools** (the sliders icon), copy your shelf, and paste it into `BOOKS` in `index.html`.
- On a phone, open your link and choose **Add to Home Screen** to use it like an app.

Made with Claude by [@saumya-garg](https://github.com/saumya-garg).
