# Deployment Guide: Dasymetric Gentrification Mapping

This project uses **Vue.js**, **Vite**, **Bootstrap**, **Leaflet**, **D3.js**, and **Turf.js**. It is deployed with **GitHub Pages** using **GitHub Actions**.

## Deployment URL

Expected GitHub Pages URL:

```text
https://avan-ramo.github.io/dasymetric-gentrification-mapping/
```

---

## GitHub Pages Setup

1. Go to the repository on GitHub:

```text
https://github.com/avan-ramo/dasymetric-gentrification-mapping
```

2. Open:

```text
Settings → Pages
```

3. Under **Build and deployment**, set **Source** to:

```text
GitHub Actions
```

4. Save the setting.

---

## Deployment Configuration

The deployment workflow is located at:

```text
.github/workflows/deploy.yml
```

Make sure the base path matches the repository name:

```yaml
VITE_BASE_PATH: "/dasymetric-gentrification-mapping/"
```

The Vite configuration reads this value from the environment:

```js
base: process.env.VITE_BASE_PATH || '/',
```

---

## Deploying Updates

After making changes locally:

```bash
git add .
git commit -m "Update project"
git push
```

Pushing to the `main` branch automatically triggers deployment.

---

## Local Development

Install dependencies:

```bash
npm install
```

Run locally:

```bash
npm run dev
```

Build locally:

```bash
npm run build
```

---

## Troubleshooting

### Site loads but assets are missing

Check that this line in `.github/workflows/deploy.yml` matches the repository name:

```yaml
VITE_BASE_PATH: "/dasymetric-gentrification-mapping/"
```

### Deployment fails

Check:

```text
GitHub → Actions
```

Open the failed workflow and review the error logs.

### Build fails locally

Run:

```bash
npm install
npm run build
```

---

## Tech Stack

- Vue 3
- Vite
- Bootstrap 5
- Leaflet
- D3.js
- Turf.js
- GitHub Actions
- GitHub Pages
