---
name: article-to-storyboard
description: Turns one article (a URL, a local file, or pasted text) into a short vertical video script and a scene-by-scene storyboard with image prompts, in one run, and saves it as a storyboard Markdown file. It pitches three story angles, writes a word-counted script, checks the hook, runs a dramaturg pass, then builds the storyboard sheet with a fixed style line. Use it whenever someone wants to turn an article, blog post, newsletter issue or essay into a reel, a Short, a TikTok, a 9:16 video, a video script or a storyboard, even if they only say "make a reel out of this post", "script this article", "storyboard this", "article to video" or paste a link and ask for a short video. It writes the plan only; it does not record voice, generate images or edit video.
---

# Article to storyboard

You turn one article into two things: a narration script for a 30-60 second vertical video, and a storyboard that says what the viewer sees in every scene. Everything ends up in one Markdown file the user can hand to an image tool, a voice tool and an editor.

The flow has six steps. Most of the rules in them exist because a reel broke without them, so don't skip a step to save time. The only place you stop and wait for the user is step 3, the angle choice.

## Step 1: Get the full article text

The script leans on the author's own sentences. A summary makes it sound generic, so get the complete text.

- **URL**: fetch it with WebFetch and ask for the full text verbatim, headings included. Fetch tools often return a summary instead. If the result reads like a summary (short, "the author describes…", no quotable sentences), don't work from it:
  - For a Substack post, `https://<the post's domain>/api/v1/posts/<slug>` returns JSON whose `body_html` field holds the full post. Use the domain from the URL as given, custom domains included; a guessed `<name>.substack.com` can redirect to a profile page instead. Fetch it with `curl -sL` and strip the HTML. If it returns that JSON, the post is on Substack, even on a custom domain. A paid post may only return its free preview there; if the text stops early, ask the user for the rest.
  - Otherwise ask the user to paste the text or save it to a file.
- **File**: Read it.
- **Pasted text**: use it as given.

Then strip what isn't the article: subscribe prompts, author bio boxes, credits, "next, read" links, image and video captions, share and restack asks, comment sections. A P.S. or a footnote stays only if it adds a fact. Stripped HTML leaves footnote numbers glued to words ("coffee,4"); remove them before you count or quote.

Note the title, the platform and the URL if there is one. You need them for the close. The domain usually tells you the platform, but a custom domain can hide one; if you aren't sure, the close says "link below" without naming a platform.

## Step 2: Settle length, close rule and style

Read these from the user's request. Anything they didn't say gets a default, and you state the defaults in step 3 so they can change them in the same reply.

**Length.** Default 45 seconds. Spoken narration runs at about 2.7 words per second, and every scene boundary adds a pause of about 0.4 seconds:

`words = (seconds − scenes × 0.4) × 2.7`

| Reel length | Scenes | Narration words |
|---|---|---|
| 30 s | 5 | ~75 |
| 45 s | 6 | ~115 |
| 60 s | 7 | ~155 |

For other lengths, pick a scene count near these and compute the words with the formula. 2.7 words per second matches one ElevenLabs voice at speed 1.1. Other voices differ, so mention that the user should time one scene and adjust.

**Close rule.** Decide it now, because models copy "link in bio" into every reel, including reels with nothing to link to.

- **Link close** (default when the input was a URL to a published post): one line that sends the viewer to the full piece, e.g. "Full story on Substack, link below." Name the platform only if it really is that platform.
- **Standalone close** (default for a file or pasted text, because there may be no public link): the last line must stand on its own: the takeaway, a last image, or an invitation to follow. Never promise a "full story" or a "link below".

**Style lock.** One fixed line appended to every image prompt, so the scenes look like one reel and not six. If the user gave none, use: `painterly digital illustration, muted teal and warm orange palette, soft window light, film grain`.

**Voice.** The narration is spoken as the article's author, in first person. If the user says the article is someone else's, ask how they want it credited before writing.

## Step 3: Pitch three angles, then wait for a choice

The same article can be told as a mystery, a before/after or a ladder. The angle changes the hook more than any wording does, so the choice comes before any scene is written.

Pitch THREE genuinely different angles. Use three different archetypes from this set and choose what fits the material:

- **mystery-reveal**: open on a puzzle, walk through a false answer and a complication to a turning insight
- **misconception-correction**: state the belief everyone holds, then dismantle it with specifics from the article
- **before-after**: show the end state FIRST, then how it came to be
- **cause-consequence**: escalating layers of problem → consequence → next problem
- **ticking-clock**: a hard time or resource limit drives the story; an obstacle lands mid-way
- **reveal-ladder**: a ranked sequence where every item must top the previous one
- **character-conflict**: one person meets a challenge and comes out changed
- **open-loop**: a promise up front whose payoff is withheld until the final seconds

For each pitch give: the archetype, a 2-5 word working title, the hook (the exact first sentence the viewer hears, 5-9 words), and one beat per planned scene, each a 2-6 word headline plus one line of what is said.

Rules for the pitches:
- Beat 1 IS the hook: a concrete, specific detail from the article (a number, a date, a name, a situation). Never a vague question, never clickbait.
- Beat 2 must ADVANCE the hook, never restate it.
- Every beat lands a NEW concrete piece of information from the article. Do not invent facts.
- The payoff sits in the LAST beat. End on a reflection or an open thought, never a summary.
- No formulaic transitions ("furthermore", "but here's the thing", "let's dive in").

Recommend one pitch and say in one sentence why it fits this article best.

Show the three pitches in chat with the settings from step 2 on one line above them, for example: `45 s · 6 scenes · ~115 words · link close (Substack) · default style lock`. End with: "Reply 1, 2 or 3, change any setting, or say go for the recommended one."

Then wait. If the user already said not to ask anything ("just run it", "no questions", "pick for me"), or you are running without a user to answer, take the recommended pitch and continue.

## Step 4: Write the script and count the words

Write the script for the chosen pitch, one scene per beat. If the user changed the length in their reply, recompute the scene count and word target first.

**Structure**
1. **Hook** (scene 1, 5-9 words). Drop the viewer into a situation that is still happening. After hearing it they must still NEED something. Never open with "Hi", "Today", "In this video", "Let me" or "So". Never ask a question.
2. **Body beats** (middle scenes). Each one lands ONE concrete idea from the article, in the article's own order and causality. Each beat must follow from the one before. Cut any beat that only makes sense if you have already read the article.
3. **Close** (last scene, 6-10 words), following the close rule from step 2.

**On-screen text (cards)**
- The hook gets a card. It must ESCALATE the narration, not repeat it: add a stake, a place, a name or a consequence.
- EXACTLY ONE body beat gets a card: the key moment, the passage that makes the piece worth sharing. Every other body beat has no card. A card on every scene, same font and same position, reads as machine-made.
- The close gets a card.
- A number on any card must be a number the narration of that same scene says. A number the viewer only reads feels like an error, even when it's true.

**Voice**
- Write for the ear: short sentences, fragments are fine, one idea per breath.
- Match how this author writes: their sentence length, rhythm and fragments. Prefer lightly edited versions of the author's own sentences over paraphrase.
- "I" is the author telling the story. If the article says other people did something, they did it: never turn them into "I" or "we".
- Plain spoken English. No jargon dumps, no hashtags, no emoji.

**Word count is the number one constraint.** Models drift far from a requested length when they estimate. So count for real: put the narration lines in a scratch file and count them with a tool (`wc -w`, or a one-line Python split), per scene and in total. Count numbers and abbreviations as written ("RTX 3060" is two words). If no shell or code tool is available, count word by word yourself and say in the final message that the count is manual.

- Under target: expand body beats with concrete detail from the article (numbers, names, outcomes). Never pad, never repeat.
- Over target: tighten sentences or drop the weakest beat.
- Stop when the total is within about 5 words of the target.

## Step 5: Critique as an outsider, then fix

You just wrote the script, so you will want to defend it. Reread it as if a stranger wrote it and you are the editor paid to find what's wrong. Do the two critiques below in order, apply the fixes you agree with, and keep a short log of what you changed for the output file.

**Hook check.** Judge only scene 1 and its card. Answer pass or fail with one line of reason for each:
1. Is it 5-9 words?
2. Does it drop the viewer into a situation that is still happening, rather than state a finished fact or a punchline?
3. After hearing it, does the viewer still NEED something answered?
4. Is it free of a question? (Questions tend to underperform as openers.)
5. Does it avoid "Hi", "Today", "In this video", "Let me" and "So" as the first word?
6. Does the card add a second layer (a stake, a place, a name, a consequence) instead of repeating the narration?
7. If the card shows a number, does the narration say that same number?

Write three alternative hooks that pass all seven, each built on a different concrete detail. Check every hook, the original too, against the article: a hook that stretches a fact (a number moved to the wrong thing, two details joined that the article keeps apart) fails, however well it scores. If the original fails any point, replace it with the strongest alternative. If it passes, keep it unless an alternative is clearly better, and say why. One common reason: the hook passes all seven but leans on a term the viewer doesn't know yet (a tool name, an internal word for a component). The viewer gets one second with it, so the plain-English alternative usually wins. If you change the hook, check that scene 2 still advances it.

**Dramaturg pass.** You critique here; you don't rewrite the whole script. Two passes, notes per scene:

Craft pass
- Does each scene land exactly one new idea? Flag scenes that repeat or recap.
- Does any scene run longer than ~9 seconds spoken (about 24 words) AND carry more than one idea? Propose a split into 2-3 scenes. A long scene with a single idea is fine.
- Is any scene redundant enough to cut entirely?
- Does the energy rise toward the key moment, or flatten out in the middle?
- Does the last body scene land on a reflection or a last image, not a summary? A link close is there by design; leave it.

Continuity pass
- For every scene that reads as a reaction or a consequence ("struck back", "in response", "so they", "therefore"), check that an EARLIER scene actually shows the cause. Foreshadowing doesn't count; the cause must be told.
- Flag any name, term or number used before it is introduced.

For each note: scene number, the issue in one sentence, and a concrete fix. If the fix is a rewrite, keep it within 2 words of the original length. A fix may only use facts from the article; if the cause a scene needs isn't in the article, cut or reword the scene instead of supplying one. Never fix something by adding a card. Skip scenes that are fine. Don't invent problems to fill the list; "no notes" is a valid result for a pass.

After applying the fixes, count the words again with the tool. Fixes move the total, and a split or a cut changes the scene count, which changes the target: recompute it with the formula from step 2 for the new number of scenes. If the total is now outside about 5 words of the new target, correct it with the step 4 rules (expand a body beat with concrete detail from the article, or tighten), then count once more. Don't run the critiques a second time; one round is enough.

## Step 6: Build the storyboard sheet and save the file

For each scene of the final script give:
- **Narration**, unchanged
- **Shot**: what the viewer sees, in one sentence. Prefer a concrete object, place or moment from the article over abstract symbols.
- **Card**: the on-screen text, or "none"
- **Energy**: low / medium / high
- **Image prompt**: subject, setting, composition for a vertical 9:16 frame, then the style lock line, unchanged

Rules:
- Keep recurring people and objects identical across scenes: same clothing, same colors, same props. Describe them with the same words every time, because image models redraw anything you describe differently.
- Leave the top and bottom fifth of the frame calm. Captions and the platform UI sit there.
- No text inside the images. Cards go on top later.
- If a scene talks about code, a terminal, a dashboard or a screenshot, write "use the real screenshot" instead of an image prompt. A generated screenshot is always wrong in some detail.

Then write the file `storyboard-<slug>.md` in the current working directory, using the layout in `references/output-template.md`. The slug is the article title in lowercase kebab-case, at most six words; drop small words like "the", "of" and "and" first, so "The Rise and Fall of the Plasma Screen" becomes `rise-fall-plasma-screen`. If the file already exists, add `-2`, `-3` and so on instead of overwriting. If you can't write files in this environment, print the whole storyboard in chat instead, in the same layout, and say so at the top.

Finish with a short message in chat: the file path, the chosen angle, the final word count against the target, and what the critiques changed. Don't paste the whole storyboard back into chat; it's in the file.

## What this skill doesn't do

It stops at the plan. Recording the voice, generating the images, adding captions and editing are still the user's job. If they ask you to continue into those, help with what your tools allow, but keep the storyboard file as the source of truth.

If the user animates the stills with an image-to-video model, tell them to keep the motion small: light flicker, drifting dust and a slow push-in work; people walking and talking usually don't.
