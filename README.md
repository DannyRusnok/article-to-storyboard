# Article-to-Storyboard

A Claude Code skill that turns one article into a 30-60 second reel script and a scene-by-scene storyboard. By Digital Craft Workshop.

Give it a link, a file or pasted text. It saves one Markdown file in your project with the script, a shot and an image prompt for every scene, and notes on what it changed.

## Install

In your terminal:

```bash
claude plugin marketplace add DannyRusnok/article-to-storyboard
claude plugin install article-to-storyboard@article-to-storyboard
```

Or inside a Claude Code session:

```
/plugin marketplace add DannyRusnok/article-to-storyboard
/plugin install article-to-storyboard@article-to-storyboard
```

Start a new session after installing.

## Use

Three prompts to start with:

```
Make a reel storyboard from this post: https://example.com/p/my-post
```

```
Turn drafts/my-article.md into a 30 second video script and storyboard. Just run it, no questions.
```

```
Script this article as a reel. It isn't published anywhere, so don't promise a link: [paste the text]
```

You can also call it directly with `/article-to-storyboard:article-to-storyboard` followed by a link or a file path.

It pitches three angles and waits for you to pick one. Say "just run it" and it takes the one it recommends. The default is 45 seconds, and you can ask for another length, a different close or your own style line.

For each article it:

1. Reads the full text.
2. Pitches three story angles.
3. Writes the narration and counts the words scene by scene.
4. Checks the hook and runs a dramaturg pass on its own draft.
5. Writes `storyboard-<slug>.md`.

## Example output

This is from a real run on my post [7 Things That Break When You Turn Newsletter Posts Into Reels on a Local GPU](https://danielrusnok.substack.com/p/newsletter-to-reel-local-gpu-7-failures), with "just run it, no questions". The [full file is in examples/](examples/storyboard-example.md).

> **Length:** 45 s · 7 scenes · 117 / 114 narration words
> **Angle:** mystery-reveal, "Nothing Looked Broken"

| # | Narration | Words | Card |
|---|---|---|---|
| 1 | My script just gave up on a finished video. | 9 | On the GPU under my desk |
| 2 | The clip was on disk the whole time. But ComfyUI, my render tool, remembers about ten jobs. Newer ones had pushed mine out. | 23 | none |
| 3 | Another failure: five-minute clips crept past twenty minutes. Nothing in the log said why. A restart brought the times back. | 20 | none |
| 4 | Once, I fixed a bug, rendered again, and got the same broken clip. The cache missed my code change and served the old file. | 24 | none |
| 5 | Then there is the crown. My prompt mentioned candle flicker, and the video model set it on fire. I caught it for seven cents. | 24 | Seven cents. Caught in time. |
| 6 | Now no render starts until I approve the stills. | 9 | none |
| 7 | All seven failures are on Substack, link below. | 8 | All seven, link below |

One scene from the storyboard:

> ### Scene 2
> - **Narration:** The clip was on disk the whole time. But ComfyUI, my render tool, remembers about ten jobs. Newer ones had pushed mine out.
> - **Shot:** A short shelf full of film reels, with one reel pushed off the end and lying unnoticed.
> - **Card:** none
> - **Energy:** medium
> - **Image prompt:** A short wooden shelf holding a tight row of exactly ten small metal film reels, one more reel fallen below it and lying in a patch of light, home office wall, vertical 9:16, shelf in the middle of the frame, calm top and bottom fifths, no text, painterly digital illustration, muted teal and warm orange palette, soft window light, film grain

## What it doesn't do

It stops at the plan. You still record the voice, make the images, add captions and edit the reel.

Tested in Claude Code. I haven't tested it on claude.ai or Claude Desktop.

## What it reads and sends

The plugin is one skill made of Markdown files. It has no server, scripts, hooks or tracking, and it sends nothing to Digital Craft Workshop.

- It reads the article you give it. If you give it a link, Claude fetches that page. For a Substack post it may also run a `curl` command that downloads the post's text from the same site's public API.
- Claude processes the article like anything else you put in a session.
- It saves one Markdown file in your project, and may use a scratch file and a shell command to count words. The files stay on your side until you delete them.

The details are in the [privacy policy](https://github.com/DannyRusnok/article-to-storyboard/blob/main/PRIVACY.md).

## Help

If something breaks, [open an issue](https://github.com/DannyRusnok/article-to-storyboard/issues) with the prompt you used and what happened. If a link comes back as a summary or stops early, paste the full text instead.

## Want the rest done too?

Reel Pipeline Studio is my paid app that takes a topic or an article to a finished reel. You can [try the editor in your browser](https://reelpipelinestudio.com/try?utm_source=github&utm_medium=readme&utm_campaign=studio&utm_content=article-to-storyboard-skill) on a sample reel, with nothing to install.
