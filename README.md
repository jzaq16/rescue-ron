# Rescue Ron Automotive Lock Service

A professional static website for Rescue Ron, serving the San Jose area with automotive locksmith services.

## Project Structure

-   `index.html`: The main homepage file.
-   `styles.css`: Global styles and layout definitions.
-   `script.js`: Client-side interactivity (mobile menu, etc.).
-   `images/`: Directory for image assets.

## Local Development

You can run this project locally in two ways:

### 1. Simple Browser Open
Simply double-click `index.html` to open it in your web browser.

### 2. Local Server (Recommended)
To mimic a production environment, use a simple HTTP server:

```bash
# Using npx (no installation required)
npx serve .
```

Then visit `http://localhost:3000` (or the port shown in the terminal).

## Deployment

The project is hosted on **Vercel** and configured for **Continuous Deployment** via **GitHub**.

-   **Live Site**: [https://rescue-ron.vercel.app](https://rescue-ron.vercel.app)
-   **GitHub Repository**: [https://github.com/jzaq16/rescue-ron](https://github.com/jzaq16/rescue-ron)

### How to Update
Any changes pushed to the `main` branch on GitHub will automatically deploy to the live site.

1.  Make your changes.
2.  Commit and push:
    ```bash
    git add .
    git commit -m "Update message"
    git push origin main
    ```
3.  Vercel will detect the push and deploy automatically.
