# Setup

1. Create or open the public repository named `davydashiel` under the `davydashiel` GitHub account.
2. Upload the contents of this folder to the repository root, preserving `.github/workflows/`, `scripts/`, `assets/`, and `data/` directories.
3. Commit to the `main` branch.
4. In the repository, open **Settings → Actions → General** and ensure GitHub Actions are enabled and workflow permissions allow read and write access.
5. Open **Actions → Update Contribution Graph & Stats** and run **Run workflow** once if it does not start automatically.
6. Wait for the workflow to finish. It fetches current public GitHub data and replaces the placeholder dashboard SVGs.

The workflow uses `GITHUB_TOKEN`; no personal access token is required for public repository statistics. Private repository metrics are disabled intentionally.

The profile uses these confirmed details:
- GitHub username: `davydashiel`
- Portfolio: `https://davydashiel.vercel.app`
- Projects: `AirBridge`, `Davy-portfolio`
- Languages shown as skills: Python, HTML, CSS, JavaScript

All numerical statistics are fetched by GitHub Actions. No statistics from the original template author's account are retained.
