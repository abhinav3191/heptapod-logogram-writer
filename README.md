# Heptapod logogram writer

**Try it live: [heptapod-logogram-writer.pages.dev](https://heptapod-logogram-writer.pages.dev/)**

A fan-made web tool inspired by the film Arrival (2016). Type a sentence and it becomes an ink logogram. Saved pictures hide the sentence, so friends can read it back on the site.

Everything runs in the visitor's browser. There is no server, build step or API key.

## Put it online (Cloudflare Pages)

1. Push this folder to a GitHub repository.
2. In Cloudflare: Workers & Pages > Create > Pages > Connect to Git, then pick the repository.
3. Framework preset: None. Build command: leave empty. Build output directory: `public`.
4. Save and Deploy. Later pushes to `main` go live by themselves.

## Files

- `public/index.html`: the whole app
- `public/bg-*.jpg`: background artwork for wide, square and phone screens
- `public/_headers`: security headers for Cloudflare

## Credits

Unofficial fan project, not connected to the makers of Arrival. Background artwork used with the artist's permission; it is not covered by any licence to reuse this code. Inspired by the logograms shared by [Wolfram Research](https://github.com/WolframResearch/Arrival-Movie-Live-Coding) and by [Text2Logogram](https://github.com/MatheusCavini/Heptapod-B_Generator_Text2Logogram). No code or images from either are used.
