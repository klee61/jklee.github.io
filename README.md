# Kate Lee – academic website (multi-page)

## Preview
Extract all files from the ZIP into one folder. Open `index.html` in your browser. Every navigation item opens a separate HTML page. No software, JavaScript, or Jekyll build required.

## Publish / replace the previous version
1. Back up your existing GitHub Pages repository if applicable.
2. Open your `YOUR-USERNAME.github.io` repository, select Add file > Upload files, and upload the **extracted files**, not the ZIP. Keep everything at the repository root. The new index.html replaces the old single-page file; confirm the commit contains all the HTML pages and style.css.
3. Commit changes. If needed, enable Settings > Pages > Deploy from a branch > main > /(root) > Save. If already configured, no settings change is needed.
4. Visit your existing GitHub Pages address. See https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site for official instructions.

## Edit
Open the relevant file on GitHub, click the pencil, edit the content below the `EDIT THIS PAGE` comment, and commit.

| File | Content |
|---|---|
| index.html | Home: About and recent news |
| research.html | Research themes |
| publications.html | Selected papers |
| students.html | Current/past students and prospective supervision |
| teaching.html | Courses |
| news.html | News archive |
| service.html | Academic service |
| bio.html | Academic biography and education |
| contact.html | Contact |
| style.css | Design shared by every page |

The navigation and profile sidebar are deliberately ordinary HTML and repeated in each page so links work locally and without scripts. If you change the navigation, profile details or sidebar links, make the same change in all nine HTML files. News highlights on the home page and news archive are also separate; edit both when needed. For routine page content, edit only that page.

### Profile photo and CV
Upload your own `profile.jpg` and/or `cv.pdf` to the repository root. In each HTML file, remove the comment markers around the optional image and/or CV link. No photo or CV is currently supplied. Only upload material you intend to make public.

### Publications
Copy an existing `<article class="publication">` block and replace the title, authors, venue and URLs. Add a year heading if required.

### Before publishing
Content is retained from the previous site, not independently re-verified in this layout update. Check publication details, affiliation, teaching, student status, academic background, service and profile links before publishing. The reference site's layout inspired this original design; its code and personal content were not copied. No repository has been created or updated by this revision.
