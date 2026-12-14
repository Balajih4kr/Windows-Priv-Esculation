# Windows Privilege Escalation Blog

A Windows privilege escalation & security research blog built with the
[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) Jekyll theme and
hosted for free on **Vercel**.

## Folder structure

```
blog/
├── _config.yml                     # site settings (title, url, avatar...)
├── vercel.json                     # Vercel build config
├── .ruby-version                   # pins Ruby for the Vercel build
├── assets/img/avatar.png           # sidebar avatar
├── _tabs/                          # sidebar nav pages (About, Tags, ...)
└── _posts/
    └── windows-priv/               # 👈 all your Windows-priv posts go here
        └── 2026-12-15-intro-to-windows-priv.md
```

## Your workflow: edit locally → push → auto-deploy

1. Write or edit a post inside `_posts/windows-priv/`.
2. Commit and push:

   ```bash
   cd /home/balaji/blog
   git add .
   git commit -m "Add new windows-priv post"
   git push
   ```

3. Vercel detects the push and rebuilds the site automatically. Your changes go
   live in ~1 minute.

## One-time setup

### 1. Set your details

In `_config.yml`, update `title`, `tagline`, `social.name`, `social.email`,
and the `github.username`. After your first Vercel deploy, set `url:` to your
real Vercel URL (e.g. `https://windows-priv.vercel.app`).

### 2. Push to GitHub

```bash
cd /home/balaji/blog
git init -b main
git add .
git commit -m "Initial blog"
git remote add origin https://github.com/USERNAME/windows-priv-blog.git
git push -u origin main
```

### 3. Connect the repo to Vercel

1. Go to <https://vercel.com> → **Add New… → Project**.
2. Import your `windows-priv-blog` GitHub repo.
3. Vercel auto-detects **Jekyll** (settings come from `vercel.json`):
   - Build Command: `bundle exec jekyll build`
   - Output Directory: `_site`
4. Click **Deploy**. Your blog goes live at `https://<project>.vercel.app`.

From then on, every `git push` to the repo redeploys automatically.

## Writing new posts

Create a file in `_posts/windows-priv/` named `YYYY-MM-DD-title.md`:

```markdown
---
title: "Service-based Privilege Escalation"
date: 2026-12-20 10:00:00 +0530
categories: [Windows, Privilege Escalation]
tags: [windows, privesc, services]
---

Your content here...
```

## Local preview (optional)

Requires Ruby dev headers:

```bash
sudo apt install ruby-dev build-essential
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.
# Windows-Priv-Esculation
