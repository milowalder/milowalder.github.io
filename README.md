# Milo Walder · Engineering portfolio

This static site includes six engineering projects, an interactive CVT assembly and a before-and-after garage slider. Open [index.html](index.html) in a browser to view the portfolio locally.

## GitHub Pages

1. Put `index.html`, `style.css`, `notebook.js` and the entire `assets` folder at the root of the repository on the `main` branch. Keep the folder structure intact.
2. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then select **Save**.
3. When the deployment finishes, use **Visit site**. Check the public visibility before sharing the link. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages)

## Editing

- The project headers and cover are in `index.html`.
- The labeled sections in `notebook.js` contain the project notes, galleries, CAD views and navigation. Search for `tradeSteps` to edit TradePocket.
- Layouts, typography and the font licenses are in `style.css`.
- The photos and drawings use relative paths. The site needs no build step, third-party services or API keys.

Use `#cvt-cover`, `#topology`, `#otv`, `#research`, `#garage` or `#tradepocket` after the website URL to open a project directly. The presentation is at `#pitch-night`.
