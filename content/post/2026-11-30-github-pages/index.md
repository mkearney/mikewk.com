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
cover: share.png
coverAlt: "A browser window at your-username.github.io showing a personal home page with placeholders like {your name} and {your role}"
build:
  publishResources: false
---

This site is hosted for free by a GitHub feature called Pages. The only thing I pay for is the domain name. I turned the site into a template called [mysite](https://github.com/mkearney/mysite), so you can have your own copy running in about 20 minutes. You do the whole thing in a browser, with no software to install.

## Make a copy

Sign in to [GitHub](https://github.com), or make a free account. Then go to [github.com/mkearney/mysite](https://github.com/mkearney/mysite). That's a repo, short for repository: a project folder that GitHub stores with a history of every change.

Click "Use this template," then "Create a new repository." Name it `YOUR-USERNAME.github.io`, with your actual username, and that becomes your site's address. Any other name works, but then the site lives at `YOUR-USERNAME.github.io/whatever-you-named-it`. Leave it Public, since free accounts only get Pages on public repos, and click Create repository.

## Turn on Pages

The template comes with a script that GitHub runs on its own servers every time you change something (GitHub calls this Actions). It turns your text files into web pages and saves them to a branch called `gh-pages`. That's a separate part of the repo that holds only the finished site.

The first build starts as soon as your copy exists. Watch it in the Actions tab, where a yellow dot turns into a green check after about a minute. Then click Settings, then Pages. Set Source to "Deploy from a branch," pick `gh-pages` under Branch, and click Save. A minute later, the top of that page says your site is live.

![A personal home page full of placeholders in curly braces, like {your name} and {your role}](template.png "Your site, before you put your name on it.")

## Put your name on it

Almost everything on the site comes from one file, `site.toml`. Each setting looks like `title = "Jane Smith"`, with the value in quotes. Lines that start with `#` are notes to you, and the site ignores them.

Click `site.toml`, then the pencil icon to edit it. Replace every `{placeholder}`, braces included, with your own text. Links are the exception. Their placeholder is `url = "#"`, so swap in real addresses.

Two settings need a little thought. The `brand` line is the text in the top left corner, so use your domain or just your name. The first link is the green button. Point it wherever you most want people to go, like your resume or `mailto:you@example.com`. Each `[[projects]]` block near the bottom becomes a card, so copy one to add a project or delete one to remove it.

When you're done, click "Commit changes," then click it again in the box that pops up. A commit is a saved snapshot of your files, and every one starts a new build. If the Actions tab shows a red X instead of a green check, the build failed. The usual cause is a stray quote mark, and the error message names the line. Your old site stays up until you fix it.

For your photo, open `static/img` and click "Add file," then "Upload files." Pick a square image, since the site crops it to a circle. Then set `avatar = "img/me.jpg"` in `site.toml`, using your file's exact name. Capital letters count, so `Me.JPG` won't match `me.jpg`.

Your About page is `pages/about.md`. The `.md` means it's in Markdown, a way of formatting plain text. A line starting with `#` is a heading, `*this*` is italics, and `[text](https://example.com)` is a link.

## Write posts

Posts go in the `posts/` folder, one Markdown file each. Open the folder and click "Add file," then "Create new file." Name it with the date first, like `2027-01-15-first-post.md`, and start it like this:

```text
---
title: "Your title"
date: 2027-01-15
---

Your first paragraph goes here.
```

The lines between the dashes, called front matter, set the title and date. Add `tags: ["cooking", "travel"]` there to group posts by topic, or `draft: true` to keep a post hidden until it's ready.

For images, upload them to `static/img` like your photo. Then put `![A short description](/img/photo.jpg)` where you want the image to show up.

To delete the four placeholder posts, open each one and pick Delete file from the "..." menu at the top right. Write your own post first, though. GitHub removes a folder once it's empty, and then you'd have to type `posts/` in front of your next file name to bring it back.

## Change the look

Colors are set at the top of `static/css/main.css`. The green comes from the six lines that start with `--accent`, three for light mode and three for dark. Change all six, or the old green comes back when someone hovers over a button.

## Use your own domain

Your own domain is easier to remember than a `github.io` address. A `.com` costs about $10 to $20 a year from a registrar like Namecheap or Cloudflare. Connecting it takes four steps.

First, add a file to the `static/` folder named `CNAME`, in capitals with no extension. Put your domain on its only line, like `yourname.com`, and commit it. The build replaces the `gh-pages` branch every time, so your domain has to live in your own files or it gets wiped.

Second, go to Settings, then Pages. Type your domain under Custom domain and click Save.

Third, add DNS records at your registrar. DNS is the internet's address book. It tells browsers which server to ask for a given domain. You need these five records:

```text
Type    Host   Value
A       @      185.199.108.153
A       @      185.199.109.153
A       @      185.199.110.153
A       @      185.199.111.153
CNAME   www    YOUR-USERNAME.github.io
```

The `@` means the bare domain, `yourname.com`, and `www` covers `www.yourname.com`. The `www` value is your username plus `.github.io`, with no repo name on the end. GitHub redirects one address to the other, so both work.

In your Namecheap Domain List, click Manage next to your domain, then open Advanced DNS. New domains come with two parking records, a CNAME for `www` and a URL Redirect for `@`. Delete both, then click Add New Record for each line above.

On Cloudflare, open your domain's DNS Records page and click Add record for each line. Cloudflare sets new records to Proxied, shown as an orange cloud. Click the cloud so it turns gray and says DNS only. GitHub needs your domain to point straight at its servers, with no proxy in between.

Fourth, wait. GitHub checks your records on its own, usually within 20 minutes and sometimes an hour. Until then the Pages settings say "DNS check in progress." That's normal, so leave your records alone. Once the check passes, GitHub gets a free certificate for HTTPS, the lock icon in the address bar. When the Enforce HTTPS box stops being grayed out, check it.

## Edit on your own computer

Once you're changing a bunch of files at a time, it's faster to work on your own computer. [GitHub Desktop](https://desktop.github.com) is a free app that downloads your repo and sends your changes back up. On your repo's page, click the green Code button, then "Open with GitHub Desktop."

To preview while you work, run `python3 build.py --serve` in the repo folder and open `http://localhost:8000`. It rebuilds each time you save, so you just refresh the page. It needs Python 3.12 or newer, and the one that comes with a Mac is too old. Get a current one from [python.org](https://www.python.org/downloads/).

Anything you send back up gets built the same way, and the site updates a minute later.
