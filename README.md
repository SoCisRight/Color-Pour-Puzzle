# Color Pour Puzzle

A web-based "Color Pour Puzzle" game where the core gameplay involves pouring colored liquids between bottles to sort them by color. 

- Fixed bottle capacity (4 units).
- Liquid stacking and merging.
- Specific pouring mechanics based on source and target bottle conditions.
- Win condition: Bottles either empty or filled with a single color.

## Setting Up Locally

1. Clone the repository: `git clone https://github.com/<your-username>/color-pour-puzzle.git`
2. Open the directory containing the project: `cd color-pour-puzzle`
3. Serve the directory locally (e.g., using python: `python3 -m http.server`)
4. Open the displayed URL in your browser.

## Deployment Workflow

This project is configured to be deployed automatically to GitHub Pages using GitHub Actions.

### Environment Setup

The deployment workflow utilizes environment variables. Please refer to `.env.example` to see which parameters might be used by the application in the future.

If you add logic in the future that requires these variables during build or deployment, ensure you define them securely in GitHub:
1. Go to your repository **Settings**.
2. Navigate to **Secrets and variables > Actions**.
3. Create a **New repository secret** or **New repository variable** with the names defined in `.env.example`.

### GitHub Actions Deployment

The workflow file is located at `.github/workflows/deploy.yml`.

How it works:
1. It triggers on every push to the `main` branch.
2. It fetches the project files.
3. It uploads the artifacts containing the static assets.
4. It sets up an environment referenced in the repository configuration (e.g., `github-pages`).
5. It deploys the static site to GitHub Pages.

Check the **Actions** tab on your GitHub repository to monitor the deployment progress.
