# Our Movie Memories — Zishan & Tikly

A small website for the movies and series you have watched together. It works on GitHub Pages with no server, accounts, API keys, or installation.

## Put your website on GitHub Pages

1. Sign in to https://github.com and create a new **public** repository, for example `our-movie-memories`. A public repository and its website can be seen by anyone, so don't include private information. You can instead use a private repository if your GitHub plan supports Pages for it; check your plan.
2. Extract the ZIP on your computer. Open the extracted `movie-memories` folder. In the new GitHub repository, choose **Add file → Upload files**. Drag all files *inside* the folder into the upload area (not the enclosing folder): `index.html`, `style.css`, `app.js`, `movies.json`, and this README. Commit the changes.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select `main`, choose `/ (root)`, and save.
4. Wait a few minutes, refresh the Pages settings, and open the link GitHub shows (usually `https://YOUR-USERNAME.github.io/our-movie-memories/`). The first publication and later updates can take a few minutes. GitHub's official help: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Add movies and share updates

1. Open your website and choose **Add a memory**. Enter the title, release date, optional date watched, poster link, tags, and a note. You can select multiple tags or add your own. Save.
2. Your additions and edits are stored on **that browser on that device only**. They do not automatically update GitHub or another person's browser.
3. To publish your changes, choose **Manage collection → Download movies.json**. Keep the name `movies.json` (some browsers add a number if a file with that name already exists, so rename it if necessary).
4. On GitHub, open your repository and select **Add file → Upload files**. Upload the downloaded `movies.json` to the root and commit the replacement. Wait for Pages to republish. New visitors will then see your shared collection.
5. Anyone who already has saved local edits will continue seeing their own copy instead of the newly published file. To get the latest shared collection, download `movies.json` from the repository (open the file and use GitHub's download raw file button), then use **Manage collection → Import movies.json** on their device. Import replaces their local collection; export a backup first. Coordinate edits and import the latest version before making changes to avoid overwriting each other's additions.

Your browser data can be lost when browser storage is cleared, in private browsing, or when changing devices. Export and keep a backup. Deletions and edits also need to be exported and uploaded to publish. If the site is opened directly as a file, some browsers block loading `movies.json`; use the published GitHub Pages URL or a local web server.

## Poster images from your Google Drive

1. Upload each poster image to your folder: https://drive.google.com/drive/folders/1vknR4TrBhn4_0Z9jUfrZf8y9JNvOYtUF?usp=sharing
2. Right-click the **individual poster image**, select **Share**, and set general access to **Anyone with the link → Viewer**. Confirm that your folder and file permissions permit viewers to access it. This makes the image accessible to people with the link; don't use it for private images.
3. Copy the file's sharing link (usually `https://drive.google.com/file/d/FILE_ID/view?...`) and paste it into the poster field. A direct HTTPS image URL also works. The folder link itself is not a poster link.
4. Test the published website in a private/incognito window. If a poster does not appear, check the individual file's access and link. Google Drive image delivery may change or be rate-limited; if it fails, you can put the image in your repository and use its public image URL instead.

The site does not upload files to Drive: upload them to Drive yourself and paste each image's link. Use posters you are allowed to share.

## Customize

The default tags and sample collection are in `app.js` and `movies.json`, respectively. The initial collection is empty because no titles were supplied. You can create custom tags directly in the form. To preview locally, run `python -m http.server` inside the folder, then open http://localhost:8000.
