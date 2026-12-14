# DropTrakr Landing

The marketing page for DropTrakr, a price tracker that watches the price of a
product and alerts you when it reaches your target.

It is one static page: `index.html` with its styles and script inline, plus the
logo and icons. There is no build step and no dependency.

## Live page

https://droptrakr-landing-kppk6f.freebuff.site

## See it on your computer

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8080
# then open http://localhost:8080
```

## The "Open app" buttons

Four buttons carry `data-app-link`. The small script at the end of `index.html`
sets where they point:

```js
var APP_URL = '';
if (!APP_URL) {
  APP_URL = ['localhost', '127.0.0.1'].indexOf(location.hostname) !== -1
    ? '/'
    : 'http://localhost:3000/';
}
```

- Served by the app itself, the buttons stay on the same address (`/`).
- On a separately hosted copy they fall back to `http://localhost:3000/`, which
  only works on the machine that runs the app.

To share the page with other people, set `APP_URL` to the public address of the
app. Until the app has one, the buttons cannot open it for visitors.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and script |
| `logo.png` | DropTrakr logo |
| `favicon.ico` | Browser tab icon |
| `apple-touch-icon.png` | Home screen icon on iOS |
