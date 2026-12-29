# Amish Mishra's Personal Website

Source for [amish-mishra.github.io](https://amish-mishra.github.io), built with Jekyll.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

The local site is available at `http://localhost:4000`.

## Writing blog posts

Add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`, following
the placeholder post as an example. Set `layout: post`, a title, and an
optional description in its front matter, then write the article below it.
Posts automatically appear on the blog page, newest first. Posts dated in
the future are not published until their date.

Preview with `bundle exec jekyll serve`, then commit and push the post to
the branch used to publish the site. Replace or remove the placeholder
post when your first article is ready.

## Repository layout

- `_pages/`: Public website pages
- `_posts/`: Blog posts
- `_layouts/`: Jekyll page layouts
- `_includes/`: Shared head, navigation, and footer components
- `_sass/` and `css/`: Stylesheets
- `assets/`: Images and favicon files
- `_config.yml`: Site-wide identity and deployment settings

The CV source remains private to the public website through `_config.yml` exclusions.
