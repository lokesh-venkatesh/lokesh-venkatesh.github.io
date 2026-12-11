Your website is built using **Jekyll**, a Ruby-based static site generator that GitHub Pages natively supports. Because it uses Jekyll, you write your content in Markdown (`.md`) and Jekyll automatically compiles it into a full HTML website whenever you push changes to GitHub.

---

## 1. Understanding Your Current Setup

Looking at your directory structure:

* **`_config.yml`**: The master settings file for your site (title, description, theme, navigation links, plugins).


* **`index.md`, `about.md`, `cv.md**`: Your current standalone pages. Each file starts with "Front Matter" (metadata wrapped between `---` lines) that tells Jekyll which layout to use and what the page title is.


* **`_layouts/` & `_includes/**`: The HTML templates that control how your pages look (`_layouts`) and reusable snippets like your header, footer, or navigation bar (`_includes`).


* **`assets/` & `files/**`: Where your CSS stylesheets, images, and downloadable PDFs (like papers or your CV) live.


* **`Gemfile`**: Lists the Ruby dependencies (Jekyll and themes/plugins) needed to run the site locally.


* **`_site/`**: The auto-generated output folder. **Never edit files inside `_site/**`—Jekyll overwrites this folder every time it builds. (Notice it is greyed out in VS Code, meaning `.gitignore` properly excludes it from being uploaded to GitHub).



---

## 2. How to Edit and Preview Locally

Before changing anything major, set up your local preview loop so you can see edits instantly without waiting for GitHub to rebuild:

1. **Install dependencies** (if you haven't run this on your current machine):
Open the terminal in VS Code (`Ctrl + ~` or `Cmd + ~`) and run:
```bash
bundle install

```


2. **Start the local server**:
```bash
bundle exec jekyll serve --livereload

```


3. **Preview**: Open `[http://127.0.0.1:4000](http://127.0.0.1:4000)` in your browser. As you save changes to your `.md` or CSS files, the browser will refresh automatically.
4. **Publish**: Once you are happy with your changes, commit and push them to GitHub (`git add .`, `git commit -m "Update site"`, `git push`). GitHub Pages will automatically rebuild and deploy `lokesh-venkatesh.github.io` within a minute or two.



---

## 3. Structuring Your Mixed-Purpose Content

Jekyll handles mixed content cleanly using **Pages**, **Posts** (for blogs), and **Collections** (for structured academic items like publications or resources).

### A. Academic Profile & CV

* **Homepage (`index.md`)**: Keep this focused as your main landing page—bio, research interests, affiliations, and contact/social links.


* **CV (`cv.md`)**: You can either maintain a Markdown version of your CV here or link directly to a PDF stored in `files/cv.pdf`.


* **Publications**: For a growing list of papers, create a `publications.md` page, or set up a Jekyll Collection (`_publications/`) so each paper has its own metadata (authors, venue, year, PDF link, BibTeX) and renders automatically in a clean list.

### B. Blog & Personal Writing

Jekyll has built-in blogging support using a `_posts/` folder:

1. Create a folder named `_posts` in your root directory.
2. Create files using the strict naming convention `YYYY-MM-DD-title-of-post.md` (e.g., `2026-12-09-my-first-post.md`).
3. Add Front Matter at the top of each post:
```yaml
---
layout: post
title: "Your Post Title"
date: 2026-12-09
categories: [personal, reflections]
---
Write your content here in Markdown...

```


4. Create a `blog.md` page in the root directory that loops through `site.posts` to display a chronological index of your writing.

### C. Resources, Notes, & Projects

* **Simple approach**: Create a `resources.md` or `projects.md` page in the root folder and organize links, guides, and tools using Markdown headings and bullet points.
* **Scalable approach**: Create a `resources/` folder containing multiple Markdown files (e.g., `resources/reading-list.md`, `resources/coding-setup.md`). Any `.md` file with Front Matter will automatically become a webpage at `lokesh-venkatesh.github.io/resources/reading-list/`.



---

## 4. Customizing Your Design & Styling

To change how the site looks and feels without starting from scratch:

1. **Update Navigation**: Check `_includes/` (likely `header.html` or `nav.html`) or `_config.yml` to see how your top navigation menu is generated. Add links to your new `Blog`, `Publications`, and `Resources` pages there.


2. **Tweak Styling (CSS)**: Look inside `assets/` for `.css` or `.scss` files. You can adjust fonts (e.g., importing a clean Google Font like Inter or Newsreader in `_includes/head.html`), max-width for readability, spacing, and color schemes directly in your stylesheet.


3. **Switch to an Academic Theme (Optional)**: If you want a complete visual overhaul tailored specifically for academics with built-in support for publications, talks, teaching, and blogs, you can migrate your `.md` files into a popular Jekyll academic template like **al-folio** or **AcademicPages**.

If you want to share what's currently inside your `_config.yml` and `_layouts/` folder, I can give you exact code snippets to add a blog section, navigation links, or a custom CSS refresh!