# GitHub Pages — replace your existing portfolio (click by click)

You said you already have a repository with your earlier HTML portfolio. Keep using that same repository; do not create a new one.

## 1. Make a backup

1. Sign in at https://github.com/.
2. Open the repository that currently hosts your portfolio.
3. Click the green **Code** button → **Download ZIP**.
4. Save that backup on your computer before changing anything.

## 2. Download and extract this new project

1. Download `jaimin-bhojani-aditivasa-inspired-portfolio.zip` from this chat.
2. In Windows Downloads, right-click the ZIP → **Extract All…** → **Extract**.
3. Open the extracted `jaimin-portfolio` folder.
4. You should see `index.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `README.md`, `GITHUB-STEP-BY-STEP.md` and the `assets` folder.

## 3. Replace your current website files

1. In GitHub, open your existing portfolio repository.
2. Click **Add file** → **Upload files**.
3. From the extracted project folder, select `index.html`, `favicon.svg`, `robots.txt`, `sitemap.xml` and `README.md`.
4. Drag the `assets` folder into the upload area too. It contains the profile and travel placeholders required by the page.
5. Upload `GITHUB-STEP-BY-STEP.md` if you want the guide stored in the repository.
6. Confirm that `index.html` and `assets/` are being uploaded to the same published folder as your old `index.html` (usually the repository root).
7. Scroll down to **Commit changes**.
8. Enter a message such as `Replace old portfolio with new APM portfolio`.
9. Select **Commit directly to the main branch** (or the branch your site currently uses) and click **Commit changes**.

If the website is published from `/docs` or another folder instead of the root, upload the files into that same configured publishing folder. Do not change Pages settings unless necessary.

## 4. Check GitHub Pages

1. In the same repository, open **Settings** → **Pages**.
2. Confirm the existing source, branch and folder settings are still selected.
3. Open the deployment entry in the **Actions** tab if you need to see whether publishing completed.
4. After the deployment finishes, open your usual portfolio URL.
5. Press **Ctrl + F5** to force-refresh the browser.

## 5. Personalise the site before sharing it

Open the local `index.html` with Notepad or Visual Studio Code and replace the following placeholders:

- `YOUR-GITHUB-USERNAME`
- `YOUR-LINKEDIN-USERNAME`
- `YOUR-EMAIL@example.com`
- `ADD DATES`
- `ADD COMPANY NAME`

Then upload the updated `index.html` again and commit it.

Replace `assets/profile-placeholder.svg` with your own photo. Replace `assets/travel-01.svg`, `travel-02.svg`, and `travel-03.svg` with your own photographs. If you use JPG/WebP filenames, update the related `src` values in `index.html` to match exactly. GitHub filenames are case-sensitive.

Replace the sample work-story outlines with real projects, your contribution, decisions, and verified outcomes. The current outlines are prompts, not claims that you completed those projects. Remove any details you cannot substantiate.

## 6. Test laptop, desktop, tablet and phone layouts

In Chrome:
1. Open your live website.
2. Press **F12** to open Developer Tools.
3. Click the phone/tablet icon (Device Toolbar).
4. Try widths such as 360px, 390px, 430px, 768px, 1024px, 1366px and 1920px.
5. Check the menu, section links, case-study expanders, portrait and travel images, contact links, and theme switch.
6. Also open the website on your own phone and one laptop if available.

The layout includes responsive CSS breakpoints and fluid sizing, but real-device testing is still important after you add your final images and content.

## Troubleshooting

- **404 page:** make sure Pages remains enabled and the new `index.html` is in the configured publishing folder.
- **Images missing:** confirm the `assets` folder is at the same level relative to `index.html`, and filenames match exactly.
- **Old website still visible:** check the Pages deployment in Actions, wait for it to finish and press Ctrl + F5.
- **Links still point to placeholders:** search `index.html` for `YOUR-` and replace every occurrence.
- **Do not delete your backup** until the new site works correctly.
