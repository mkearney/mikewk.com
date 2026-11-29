---
title: "Host a website for free with GitHub Pages"
author: kearneymw
date: 2026-11-30
categories:
  - web
tags:
  - GitHub
  - GitHub Pages
  - Markdown
build:
  publishResources: false
---

This site is hosted by GitHub, and it doesn't cost anything. A free GitHub feature called Pages serves it. The only part I pay for is the domain name. I turned the site into a template called [mysite](https://github.com/mkearney/mysite), so you can have your own copy running in about 20 minutes. You do the whole thing in a browser, with no software to install.

## Make a copy

First, sign in to [GitHub](https://github.com), or make an account if you don't have one (it's free). Then go to [github.com/mkearney/mysite](https://github.com/mkearney/mysite). That's a repo. A repo, short for repository, is a project folder that GitHub stores along with a history of every change to it. This one is set up as a template, which means you can stamp out your own copy with one button.

Click "Use this template" near the top right, then "Create a new repository." Name it `YOUR-USERNAME.github.io`, using your actual GitHub username. That name gets special treatment: the site will live at that exact address. Any other name works too, but the site ends up at `YOUR-USERNAME.github.io/whatever-you-named-it`. Each account gets one `github.io` repo.

Make sure the repo is set to Public. Free accounts can only use Pages with public repos, which is fine for a website. Click Create repository.

## Turn on Pages

As soon as your copy exists, GitHub starts building the site. The template comes with a small script that GitHub runs on its own servers every time you change something. This feature is called Actions. The script turns your text files into web pages and saves them to a branch called `gh-pages`. A branch is a separate line of history inside the same repo. This one holds only the finished site, so you never have to look at it.

You can watch the build in the repo's Actions tab. A yellow dot turns into a green check after about a minute. Once it does, click Settings along the top of the repo, then Pages in the left sidebar. Under "Build and deployment," set Source to "Deploy from a branch." Under Branch, pick `gh-pages`, leave the folder on `/ (root)`, and click Save.

Give it another minute and the top of that page will say your site is live, with a link. It looks like this:

![A personal home page full of placeholders in curly braces, like {your name} and {your role}](template.png "Your site, before you put your name on it.")

The curly braces are placeholders. Swapping them out is the next step.

## Put your name on it

Almost everything on the site comes from one file, `site.toml`. TOML is a plain text format for settings. Each line is a name, an equals sign, and a value in quotes, like `title = "Jane Smith"`. Lines that start with `#` are notes to you, and the site ignores them.

Click `site.toml` in your repo, then the pencil icon to edit it. Replace every `{placeholder}`, braces included, with your own text. The file covers your name, a one-line role, the paragraph under your name, the little labels under that, the buttons, your projects, and the links in the footer. When you're done, click "Commit changes." A commit is a saved snapshot of your files with a short note about what changed. Every commit kicks off a new build, and the site updates about a minute later.

Projects are the `[[projects]]` blocks near the bottom. Each one becomes a card with a name, a short summary, some tags, and links. Copy a block to add a project, or delete one to remove it. The first link is where the project's name points.

For your photo, open the `static/img` folder, click "Add file," then "Upload files." A square image works best, since the site crops it to a circle. Then change the `avatar` line in `site.toml` to match the file name, like `avatar = "img/me.jpg"`.

Your About page is `pages/about.md`. The `.md` means it's written in Markdown, a way of formatting plain text. A line starting with `#` becomes a heading, `*this*` becomes italics, and `[text](https://example.com)` becomes a link. That's most of what you'll need.

## Write posts

Posts live in the `posts/` folder, one Markdown file each. To write one, open the folder, click "Add file," then "Create new file." Name it with the date first, like `2027-01-15-first-post.md`, and start it with these lines:

```text
---
title: "Your title"
date: 2027-01-15
---

Your first paragraph goes here.
```

The part between the dashes is called front matter. It tells the site the post's title and date. Everything below it is the post. You can add `tags: ["cooking", "travel"]` to the front matter to group posts by topic, or `draft: true` to keep a post off the site until it's ready.

For images, upload them to `static/img` the same way you did your photo. Then put `![A short description](/img/photo.jpg)` in the post where you want the image to show up. The description is what screen readers say out loud, and what shows if the image doesn't load.

The template comes with four placeholder posts. To get rid of them, open each one, click the "..." menu in the top right, and pick Delete file.

## Change the look

The colors and fonts are set at the top of `static/css/main.css`. The green comes from the `--accent` line, which holds a color code like `#1c7650`. Swap in a different code and the buttons and links change with it. Search for "color picker" and you'll get a tool that gives you codes. The site also has a dark mode, which visitors turn on with the moon button in the top right. Its colors are a few lines further down the same file, with their own `--accent` line.

## Use your own domain

A `github.io` address works, but your own domain is easier to remember and looks better on a resume. You can buy one from a registrar like Namecheap or Cloudflare. A `.com` runs about $10 to $20 a year, which is a dollar or two a month. Connecting it takes four steps.

The first step is a file in your repo. Open `static/`, click "Add file," then "Create new file." Name it `CNAME`, in capital letters with no extension. Put your domain in it on one line, like `yourname.com`, and commit it. The build rebuilds the `gh-pages` branch from scratch every time, so your domain has to live in your own files or it gets wiped.

The second step happens in Settings, then Pages. Type your domain under Custom domain and click Save. That tells GitHub which site to show when someone visits your domain.

The third step happens at your registrar, and it's all DNS records. DNS is the internet's address book. It tells browsers which server to ask for a given domain. You need five records. Four are A records, which point a domain at a numeric address. The fifth is a CNAME record, which points one name at another name.

```text
Type    Host   Value
A       @      185.199.108.153
A       @      185.199.109.153
A       @      185.199.110.153
A       @      185.199.111.153
CNAME   www    YOUR-USERNAME.github.io
```

The `@` stands for the bare domain, `yourname.com`. The `www` record covers `www.yourname.com`. Its value is just your username plus `.github.io`, with nothing on the end. With both in place, GitHub redirects one to the other, so either address works.

On Namecheap, go to Domain List and click Manage next to your domain. Open the Advanced DNS tab. New domains come with two parking records: a CNAME for `www` and a URL Redirect for `@`. Delete both. Then click Add New Record once for each line above, and leave TTL on Automatic.

On Cloudflare, pick your domain and go to DNS, then Records. Click Add record for each line above. Cloudflare sets new records to Proxied, which shows as an orange cloud. Click the toggle so the cloud turns gray and says DNS only. GitHub needs your domain to point straight at its servers, and Cloudflare's proxy sits in between.

The fourth step is waiting. GitHub checks your DNS records on its own, which usually takes 5 to 20 minutes and sometimes an hour. The Pages settings will say "DNS check in progress" the whole time. That's normal, so don't start changing records. Once the check passes, GitHub gets a free certificate so your site can use HTTPS, the encrypted kind of connection with the lock icon in the address bar. When the Enforce HTTPS box stops being grayed out, check it.

## Edit on your own computer

Editing in the browser is fine for a few files. Once you're changing a bunch at a time, it's faster to work on your own computer. You'll need [git](https://git-scm.com/downloads) and Python 3.12 or newer. Copy your repo down, then start a preview:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
cd YOUR-USERNAME.github.io
python3 build.py --serve
```

Open `http://localhost:8000` in your browser. The preview rebuilds every time you save a file. When it looks right, send your changes back to GitHub:

```bash
git add .
git commit -m "Update the about page"
git push
```

`git add` picks up your changes, `git commit` saves a snapshot with a note, and `git push` sends it to GitHub. The first time you push, git may ask for a password. It wants a token, not your GitHub password. The easiest fix is to install [GitHub's command line tool](https://cli.github.com) and run `gh auth login` once. It signs you in through your browser and handles it from then on.

The push triggers the same build as before. A minute later, the site is updated.
