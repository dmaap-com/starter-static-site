# Static site starter for Dmaap

Plain HTML and CSS, served over HTTPS by [Dmaap](https://dmaap.com). A starting point for a landing page, a portfolio or the output of a site generator. No build step and no server code.

[![Deploy on Dmaap](https://app.dmaap.com/button.svg)](https://app.dmaap.com/new?repo=https://github.com/dmaap-com/starter-static-site)

## Deploy it

**With the button above.** It deploys this repository into your own Dmaap account. Sign in (or sign up) with your e-mail address, check what will be created, and click *Deploy*. Your site gets an address like `https://web-starter-static-site.dmaap.app`.

**From your AI coding tool.** Clone this repository, open the folder in Claude Code, Codex, Cursor or VS Code, and paste:

```text
Read https://app.dmaap.com/docs/deploy-with-ai.md and deploy this project on dmaap.com
```

It asks for your e-mail address and the code Dmaap mails you, and puts the app online without leaving the chat. Nothing to install.

**As your own copy.** Click *Use this template* on GitHub to make a repository of your own, change it, and deploy that. Or deploy the folder with the `dmaap` command:

```sh
curl -fsSL https://app.dmaap.com/install.sh | sh     # Windows: powershell -c "irm https://app.dmaap.com/install.ps1 | iex"
dmaap login
dmaap up -p mysite -s web
```

## Look at it on your computer

Open `index.html` in a browser. Or serve the folder, so that links like `/` work:

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## What is in it

| File | What it does |
|---|---|
| `index.html` | The page |
| `styles.css` | The styles, with a dark version for people whose system is set to dark |
| `favicon.svg` | The icon in the browser tab |

Dmaap finds `index.html` at the top of the folder and serves the files as they are. Add pages as more `.html` files and link to them.

Every file in the folder is served to anybody, so don't keep anything private in it.

## Using a site generator

Let the generator write its output into `dist`, `build`, `out` or `public`, with an `index.html` in it, and add a `package.json` with a `build` script. Dmaap runs the build and serves that folder. For another folder, set it in `platform.json`:

```json
{ "deploy": { "staticDir": "site" } }
```

See [Build settings](https://app.dmaap.com/docs/build-settings).

## Next steps

- **Your own domain:** [Custom domains](https://app.dmaap.com/docs/custom-domains).
- **Deploy on every push:** connect your repository, see [Deploy from GitHub](https://app.dmaap.com/docs/deploy-github).
- **Need server code?** Start from the [Next.js](https://github.com/dmaap-com/starter-nextjs), [Flask](https://github.com/dmaap-com/starter-python-flask) or [Go](https://github.com/dmaap-com/starter-go) starter instead.

## License

MIT.
