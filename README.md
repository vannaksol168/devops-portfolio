# DevOps Field Notes

A buildless, responsive portfolio in plain HTML and CSS. There are no dependencies, external fonts, API keys, or build commands.

## Edit in VS Code
1. Extract the ZIP and open the extracted folder with **File → Open Folder**.
2. Edit `index.html` for the text and links, or `styles.css` for colors and layout.
3. Open `index.html` in a browser to preview it. The VS Code terminal can also serve it with `python -m http.server 8000` if Python is installed; then visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a new repository (for example, `devops-portfolio`). Use a public repository for a public GitHub Pages site on GitHub Free.
2. Commit the files in this folder directly at the root of the `main` branch. Include the hidden `.nojekyll` file.
3. Open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then **Save**.
4. When the deployment succeeds, **Settings → Pages** shows the published URL. The normal project-site pattern is `https://USERNAME.github.io/REPOSITORY/`.

[Official GitHub Pages instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
