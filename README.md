# Hamza Khalid — Personal Developer Portfolio

A responsive, premium personal portfolio built with plain HTML, CSS and JavaScript. It supports dark/light themes, mobile navigation, scroll-reveal animations and GitHub Pages deployment.

## 1. Personalize before publishing

Search the project for `TODO` and review these items:

- **Profile photo:** Add your professional portrait as `assets/profile.jpg` (square or portrait image, JPG/PNG/WebP). The site automatically shows an HK placeholder if the image is missing.
- **CV:** Add your latest resume as `assets/Hamza-Khalid-CV.pdf`. The download button points to this exact path.
- **Email:** Replace `hamza.khalid.dev@gmail.com` in `index.html` with your preferred public contact email if different.
- **LinkedIn:** Verify the profile URL `https://www.linkedin.com/in/hksunny86/`. Replace it if your public LinkedIn URL differs.
- **Experience:** Review job titles, dates and descriptions. The earlier roles are intentionally generalized because exact dates were not supplied.
- **Education:** Add your degree and institution details if you want them shown; this first version leaves education out rather than publishing unverified details.
- **Skills:** Keep only tools you can confidently discuss in an interview. AWS, PostgreSQL, Redis and testing tools are not presented as proven hands-on skills unless you confirm them.

## 2. Run locally

No build tools or dependencies are required. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## 3. Publish using GitHub Pages

1. Create a GitHub repository named `hksunny86.github.io` (for a user site), or choose another repository name.
2. Upload the contents of this folder to the repository root. Ensure `index.html` is at the root, not inside another nested folder.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for the GitHub Pages deployment to complete. Your user-site URL will be `https://hksunny86.github.io/`.

If you use a project repository instead, GitHub Pages will publish at `https://hksunny86.github.io/REPOSITORY-NAME/`.

## 4. Optional Git workflow

```bash
git init
git add .
git commit -m "Create personal developer portfolio"
git branch -M main
git remote add origin https://github.com/hksunny86/hksunny86.github.io.git
git push -u origin main
```

## 5. Notes

- The site is static and does not require a backend.
- Theme preference is saved in the visitor's browser local storage.
- Contact links use `mailto:` and external profile links.
- Project descriptions are high-level to avoid disclosing confidential client information.
- Before publishing, confirm all public details, especially email, LinkedIn URL, education and employment dates.
