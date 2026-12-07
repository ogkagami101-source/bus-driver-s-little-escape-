# Rosa: Bus Driver's Little Escape

A static collection of browser games. There is no build step or package
installation. Keep the existing file and folder names as they are: some paths
contain spaces and are case-sensitive when published.

## Run locally

On Windows, double-click [`start-local-server.bat`](./start-local-server.bat)
and open <http://localhost:8000/>. Leave the server window open while playing.
Camera games need permission and a secure connection; `localhost` provides one.

## Publish on GitHub Pages

1. Create a GitHub repository for the site.
2. Upload the **contents of this folder** to the repository root. Include the
   `.github/workflows/deploy-pages.yml` workflow. GitHub Desktop or Git is
   recommended to preserve the folder structure and hidden workflow file.
3. In the repository, open **Settings → Pages** and set **Build and deployment
   → Source** to **GitHub Actions**.
4. Push the files to the `main` branch. The workflow deploys the site
   automatically; the published link appears under **Settings → Pages**.

The home page is [`index.html`](./index.html). GitHub Pages serves the site over
HTTPS, which is required for camera access.
