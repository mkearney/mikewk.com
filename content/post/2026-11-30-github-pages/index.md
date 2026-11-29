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

First, sign in to [GitHub](https://github.com), or make an account if you don't have one (it's free). Then go to [github.com/mkearney/mysite](https://github.com/mkearney/mysite). That's a repo, short for repository: a project folder that GitHub stores with a history of every change. It's set up as a template, so you can make your own copy with one button.

Click "Use this template" near the top right, then "Create a new repository." Name it `YOUR-USERNAME.github.io`, using your actual GitHub username. The site will live at that exact address. Any other name works, but the site ends up at `YOUR-USERNAME.github.io/whatever-you-named-it`. Leave the repo set to Public, since free accounts can only use Pages with public repos, and click Create repository.

## Turn on Pages

As soon as your copy exists, GitHub starts building the site. The template comes with a small script that GitHub runs on its own servers every time you change something (GitHub calls this Actions). The script turns your text files into web pages and saves them to a branch called `gh-pages`. That's a separate part of the repo that holds only the finished site.

You can watch the build in the repo's Actions tab. A yellow dot turns into a green check after about a minute. Once it does, click Settings along the top of the repo, then Pages in the left sidebar. Under "Build and deployment," set Source to "Deploy from a branch." Under Branch, pick `gh-pages`, leave the folder on `/ (root)`, and click Save.

Give it another minute and the top of that page will say your site is live, with a link. It looks like this:

![A personal home page full of placeholders in curly braces, like {your name} and {your role}](template.png "Your site, before you put your name on it.")

## Put your name on it

Almost everything on the site comes from one file, `site.toml`. TOML is a plain text format for settings. Each line is a name, an equals sign, and a value in quotes, like `title = "Jane Smith"`. Lines that start with `#` are notes to you, and the site ignores them.

Click `site.toml` in your repo, then the pencil icon to edit it. Replace every `{placeholder}`, braces included, with your own text. Links are the exception. Their placeholder is just a `#`, as in `url = "#"`, so swap in real addresses or those links won't go anywhere.

Two lines need a little thought. The `brand` line is the text in the top left corner. Use your domain, or your name if you don't have one yet. The first `[[buttons]]` block is the green button, so point it at the one place you most want people to go. That might be your resume, or `mailto:you@example.com` for email.

Projects are the `[[projects]]` blocks near the bottom, and each one becomes a card. Copy a block to add a project, or delete one to remove it.

When you're done, click "Commit changes," then click it again in the box that pops up. A commit is a saved snapshot of your files with a short note about what changed. Every commit kicks off a new build, and the site updates about a minute later.

If a build fails, the Actions tab shows a red X instead of a green check, and GitHub emails you. The usual cause is a stray or missing quote mark in `site.toml`. Click into the failed run and the error tells you which line. Your old site stays up in the meantime.

For your photo, open the `static/img` folder, click "Add file," then "Upload files." A square image works best, since the site crops it to a circle. Then change the `avatar` line in `site.toml` to match the file name, like `avatar = "img/me.jpg"`. Match it exactly, capital letters included, since `Me.JPG` and `me.jpg` count as different files.

Your About page is `pages/about.md`. The `.md` means it's written in Markdown, a way of formatting plain text. A line starting with `#` becomes a heading, `*this*` becomes italics, and `[text](https://example.com)` becomes a link.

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

For images, upload them to `static/img` the same way you did your photo. Then put `![A short description](/img/photo.jpg)` in the post where you want the image to show up.

The template comes with four placeholder posts. To get rid of them, open each one, click the "..." menu in the top right, and pick Delete file. Do this after you've written a post of your own. GitHub drops a folder once it's empty, and then there's no `posts` folder to click into. If that already happened, type `posts/` in front of the file name and GitHub makes the folder again.

## Change the look

Colors and fonts are set at the top of `static/css/main.css`. The green comes from six lines that start with `--accent`: three for light mode, then three more a little further down for dark mode. Each set has a main color, a darker one for hovering, and a pale one for backgrounds. Change all six. If you only change the main ones, the old green comes back whenever someone hovers over a button.

## Use your own domain

A `github.io` address works, but your own domain is easier to remember and looks better on a resume. You can buy one from a registrar like Namecheap or Cloudflare. A `.com` runs about $10 to $20 a year. Connecting it takes four steps.

The first step is a file in your repo. In the `static/` folder, create a new file named `CNAME`, in capital letters with no extension. Put your domain in it on one line, like `yourname.com`, and commit it. The build rebuilds the `gh-pages` branch from scratch every time, so your domain has to live in your own files or it gets wiped.

The second step happens in Settings, then Pages. Type your domain under Custom domain and click Save. That tells GitHub which site to show when someone visits your domain.

The third step happens at your registrar, and it's all DNS records. DNS is the internet's address book. It tells browsers which server to ask for a given domain. You need these five records:

```text
Type    Host   Value
A       @      185.199.108.153
A       @      185.199.109.153
A       @      185.199.110.153
A       @      185.199.111.153
CNAME   www    YOUR-USERNAME.github.io
```

The `@` stands for the bare domain, `yourname.com`. The `www` record covers `www.yourname.com`. Its value is your username plus `.github.io`, with no repo name on the end. With both in place, GitHub redirects one to the other, so either address works.

On Namecheap, go to Domain List and click Manage next to your domain. Open the Advanced DNS tab. New domains come with two parking records: a CNAME for `www` and a URL Redirect for `@`. Delete both. Then click Add New Record once for each line above, and leave TTL on Automatic.

On Cloudflare, pick your domain and go to DNS, then Records. Click Add record for each line above. Cloudflare sets new records to Proxied, which shows as an orange cloud. Click the toggle so the cloud turns gray and says DNS only. GitHub needs your domain to point straight at its servers, and Cloudflare's proxy sits in between.

The fourth step is waiting. GitHub checks your DNS records on its own, which usually takes 5 to 20 minutes and sometimes an hour. The Pages settings will say "DNS check in progress" the whole time. That's normal, so don't start changing records. Once the check passes, GitHub gets a free certificate so your site can use HTTPS, the encrypted kind of connection with the lock icon in the address bar. When the Enforce HTTPS box stops being grayed out, check it.

## Edit on your own computer

Editing in the browser is fine for a few files. Once you're changing a bunch at a time, it's faster to clone the repo, edit on your computer, and push. Cloning downloads a copy that stays linked to GitHub, and pushing sends your changes back up. If you've never done either, [GitHub Desktop](https://desktop.github.com) is a free app that does both with buttons. On your repo's page, click the green Code button, then "Open with GitHub Desktop."

To preview while you work, run `python3 build.py --serve` in the repo folder and open `http://localhost:8000`. The site rebuilds every time you save, so you just refresh the page. It needs Python 3.12 or newer. The `python3` that comes with a Mac is older than that, and it fails with a confusing error about f-strings. Get a current one from [python.org](https://www.python.org/downloads/).

Pushing runs the same build as before, and the site updates a minute later.
