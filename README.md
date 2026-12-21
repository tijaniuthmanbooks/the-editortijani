# Tijani Uthman, book editor website

Static website. Upload every file in this folder to the root of your GitHub repository and connect the repository to Vercel (framework: Other, no build command).

## Add or edit blog posts (the CMS)
1. Go to https://app.pagescms.org and sign in with GitHub.
2. Choose this repository. The "Blog posts" collection appears (it is set up in `.pages.yml`).
3. Click New, write the post, add a cover image and Save.
4. GitHub rebuilds the blog pages automatically (about one minute) and Vercel publishes them.

Posts are saved in `content/blog/`. Images go in `blog-images/`.

## Before launch
- Replace `https://YOUR-DOMAIN.com` with your real domain in all files, then submit `sitemap.xml` in Google Search Console.
