# Tulips

Fifteen tulips, brought up by the rain.

Original animation and Python source: **@ascthitics** (`tulips.py`).

> The source file says: "Free to read, run and learn from. Please don't
> repost the animation; credit @ascthitics if you share something you made
> with it."
>
> So keep this for your own use, or get the author's OK before publishing
> it on a public GitHub Pages site. The credit is already built into the
> page itself (title and on-screen handle).

## What is in this folder

- `index.html` - the whole animation in one self-contained web page.
  This is the file GitHub Pages serves. No Python runs in the browser.
- `tulips.py` - the original source, included for credit and reference.
  GitHub Pages does not execute it.

## Publish on GitHub Pages

`index.html` is about 45 MB because all 450 frames are packed inside it.
That is over GitHub's 25 MB limit for uploading files in the web browser,
so push it with Git instead:

```bash
cd tulips-github-pages
git init
git add .
git commit -m "Tulips page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/tulips.git
git push -u origin main
```

1. Create a new public repository on GitHub, for example `tulips`
   (empty, no README), then run the commands above.
3. In the repository, open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**,
   branch `main`, folder `/ (root)`, then **Save**.
5. After a minute or two the site is live at
   `https://YOUR-USERNAME.github.io/tulips/`

## Run it locally instead

Open `index.html` in any up-to-date browser. It needs WebGL2, which
current Chrome, Edge, Firefox and Safari all have.
