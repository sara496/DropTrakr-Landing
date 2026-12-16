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
var APP_URL = 'https://droptrakr-app-0jjk8n.freebuff.site/';
```

They open the public copy of the app in a small app-style window. If the app
moves to a new address, change `APP_URL` in `index.html`.

## Live app

https://droptrakr-app-0jjk8n.freebuff.site

The public copy is the built app served as static files. Server-only routes
(Stripe checkout and the AI price advisor) are not part of it, so those
features do not work there. Browsing and Supabase sign-in do work.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and script |
| `logo.png` | DropTrakr logo |
| `favicon.ico` | Browser tab icon |
| `apple-touch-icon.png` | Home screen icon on iOS |
