# Output template for storyboard-<slug>.md

Use this layout. Replace everything in angle brackets. Keep the section order, because people scan the file top-down: settings, then the script they will record, then the storyboard they will generate from, then the notes.

````markdown
# Storyboard: <article title>

- **Source:** <URL, file path, or "pasted text">
- **Length:** <seconds> s · <scenes> scenes · <final words> / <target words> narration words
- **Angle:** <archetype>, "<working title>"
- **Close rule:** <link close (platform) | standalone close>
- **Style lock:** `<style line>`

## Script

| # | Narration | Words | Card |
|---|---|---|---|
| 1 | <hook narration> | <n> | <card text> |
| 2 | <narration> | <n> | none |
| … | … | … | … |
| <last> | <close narration> | <n> | <card text> |
| | **Total** | **<n>** | |

## Storyboard

### Scene 1 (hook)
- **Narration:** <unchanged>
- **Shot:** <one sentence>
- **Card:** <text or none>
- **Energy:** <low | medium | high>
- **Image prompt:** <subject, setting, vertical composition>, <style lock line>

### Scene 2
<same fields>

<… one block per scene; for a screenshot scene write "Image prompt: use the real screenshot of <what>" …>

## Recurring elements

<Each person or object that appears in more than one scene, with the exact description reused in every prompt. Write "none" if nothing recurs.>

## Notes from the checks

**Angles pitched:** <archetype 1> "<title>", <archetype 2> "<title>", <archetype 3> "<title>". Chose <n> because <one sentence>.

**Hook check:** <pass/fail summary, e.g. "7/7 pass" or "failed 2 and 6">. Alternatives considered:
1. <alt hook>
2. <alt hook>
3. <alt hook>

**Dramaturg notes applied:**
- Scene <n>: <issue> → <fix>
- <or "no notes">

**Word count:** <first draft total> → <final total> (target <target>).

## Still to do

- Record the narration and time one scene; adjust the word budget if your voice runs faster or slower than 2.7 words per second.
- Generate one image per scene from the prompts above. <If any scene says "use the real screenshot", list those screenshots here.>
- Add the cards and captions, then edit.
````
