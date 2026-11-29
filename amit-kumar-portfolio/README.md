# Amit Kumar — Developer Portfolio

A responsive React portfolio website with a dark modern design.

## Run locally

1. Install Node.js (LTS): https://nodejs.org/
2. Open this folder in a terminal.
3. Install packages:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the localhost URL shown in the terminal.

## Personalize before publishing

In `src/main.jsx`, replace:
- `your.email@example.com` with your email address
- `https://github.com/yourusername` with your GitHub profile
- `https://www.linkedin.com/in/your-linkedin/` with your LinkedIn profile

You may also edit project descriptions and skills there. Do not add confidential client code, screenshots, names, or data.

## Publish free with GitHub Pages

1. Create or sign into a GitHub account.
2. Create a new **public** repository named `amit-kumar-portfolio` (or any name you prefer).
3. Upload the contents of this project folder to that repository (not the enclosing folder).
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **GitHub Actions**.
6. Add the workflow file below at `.github/workflows/deploy.yml` if it is not already present.
7. Commit/push. GitHub Actions will build and publish it.
8. Your site address will usually be `https://YOUR-USERNAME.github.io/amit-kumar-portfolio/`.

## Workflow

The included workflow uses GitHub Actions to build and deploy the Vite app to GitHub Pages.

## Free hosting caveat

GitHub Pages is free for eligible public repositories, but no provider promises free hosting forever. The GitHub Pages address is free; a custom domain generally requires a paid domain registration and renewals.
