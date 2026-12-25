# Privacy Policy

Article to Storyboard, a Claude plugin by Digital Craft Workshop.

Effective: December 25, 2026

**Short version:** the plugin doesn't send Digital Craft Workshop anything. It has no server, account, analytics or tracking.

The plugin is a set of Markdown instructions that Claude follows in your session. It contains no scripts, hooks or MCP servers. It does tell Claude to use the tools in your session, and this page lists what for.

## What it reads

- The article you give it: a link, a file or pasted text.
- Your request, such as the length, the angle you pick and the style you want.

It doesn't ask for personal data, passwords or API keys. An article can still contain personal data, such as names, and Claude reads that along with the rest of the text.

## What it requests from the web

This happens only when you give it a link.

- Claude fetches the page at that link with its web fetch tool.
- If that returns only a summary and the article may be a Substack post, Claude can run a `curl` command that downloads the post from the same site's public API (`/api/v1/posts/<slug>`). It uses the result as article text.

The site you link to receives those requests, as it would for any visit, and handles them under its own privacy policy. The plugin doesn't tell Claude to add your files or your prompt to them.

## What it saves

- One storyboard Markdown file in your current working directory. It holds the script, the image prompts, notes and the article's title and source (the link, the file path or "pasted text").
- Possibly a scratch file with the narration lines, used to count words with a shell command.

If Claude can't write files where you run it, it prints the storyboard in the chat instead.

## Who processes the text

Claude does. Your request, the article and the storyboard are processed like anything else in your session, under Anthropic's terms and the privacy settings of your own Claude account. See [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy).

## What Digital Craft Workshop receives

Nothing from the plugin: no articles, storyboards, prompts or usage data. So there is nothing for us to sell or share.

If you contact us, we receive what you send. Issues on GitHub are public, so leave private text out of them. GitHub also shows us total visit and download counts for this repository.

## How long data is kept

We hold no data from the plugin. The storyboard and any scratch file are on your side, and you can delete them at any time. Your Claude account settings and Anthropic's policy decide how long the session is kept.

## Changes

If the plugin starts handling data differently, we will update this file and its date. Earlier versions stay in the repository's [history](https://github.com/DannyRusnok/article-to-storyboard/commits/main/PRIVACY.md).

## Contact

info@digitalcraftworkshop.com
