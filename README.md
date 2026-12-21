# Kate Lee — five-page academic website

This revision keeps the existing HTML/CSS layout and includes your existing profile photograph in the ZIP. The main menu is now Home, Publications, Presentations, Academic Leadership & Service, and Supervision.

## Update your existing GitHub Pages repository

1. Download and extract the ZIP. The files must remain together if you preview the site locally. The supplied photograph is already in the extracted folder.
2. Open your existing repository (klee61/jklee.github.io as of this revision). Back up any changes you have made since the files were prepared.
3. Upload the five HTML files directly to the repository root. Replace existing index.html, publications.html, service.html and students.html. Add presentations.html.
4. The style.css bundled here is a copy of your current stylesheet; you can keep your existing version if unchanged. Keep 20190208_114912.jpg in the repository root. The archive includes a copy of your current photograph; if the same photo already exists in GitHub, it does not need to be uploaded again. .nojekyll is optional for static HTML.
5. Commit the changes. The Pages settings and website URL need not change. Existing older pages (research.html, teaching.html, news.html, bio.html, contact.html) are no longer in the new five-page navigation; keep them as an archive or remove them separately if desired.

## Edit individual pages

- index.html: homepage introduction and research areas.
- publications.html: existing 14 selected publications, not a full bibliography. Copy an article block to add an entry.
- presentations.html: 13 conference entries, grouped by invitation type. Copy a block for another presentation.
- service.html: leadership and professional service.
- students.html: existing student list and new prospective-student information.

## Add presentation slide links

Choose files you intend to make public. For example, to attach slides to the MATRIX 2023 talk:
1. Create a folder named slides in the repository.
2. Upload the PDF there as matrix-high-dimensional-data-2023.pdf.
3. In presentations.html, find the matching commented link:

```html
<!-- <div class="paper-links"><a href="slides/matrix-high-dimensional-data-2023.pdf">Slides (PDF)</a></div> -->
```

4. Remove the outer comment marks to activate it:

```html
<div class="paper-links"><a href="slides/matrix-high-dimensional-data-2023.pdf">Slides (PDF)</a></div>
```

Alternatively, use an external public URL. The suggested PDF filename for each talk is in its corresponding commented link. Links are inactive until the actual slide files or URLs are supplied, so the initial site has no missing slide downloads.

## Design and maintenance

All pages use the same style.css and profile sidebar. For changes to common navigation or profile details, update all five HTML files. The body content is editable below the EDIT THIS PAGE comment. Links are relative so the website works both locally and at a GitHub Pages project URL.

Publication and student details are retained from the current repository. The event list and new text follow your supplied content, with minor formatting and spelling edits. No live repository changes were made.
