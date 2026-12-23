# Write Like Me: three free skills for people who write with AI

Your AI drafts are fine. They just don't sound like you, and now and then they make something up.

These three skills fix those two problems, one draft at a time. They are plain instruction files. No account, no code, nothing sent anywhere. They work in Claude, and in ChatGPT or any assistant that reads the open [Agent Skills](https://agentskills.io) format.

| Skill | Say this | You get |
|---|---|---|
| **write-like-me** | "Learn my voice" + three things you wrote | A voice card under 1,400 characters, every rule backed by a count or a quote from your own writing |
| **edit-in-my-voice** | "This sounds like AI, make it sound like me" + a draft | The same draft in your voice. Every number, name, price and date untouched |
| **check-my-claims** | "Check my claims" + a draft and your notes | A table of every claim your notes don't back up, with the smallest fix for each |

## Why these three

Most "brand voice" prompts ask the AI to describe you in adjectives. "Warm, authentic, engaging" fits everyone and changes nothing. `write-like-me` counts instead: how long your sentences run, how you open, how you stop, which words are yours. It writes rhythm as a proportion ("about one sentence in four is short"), because an order like "use short sentences" makes every sentence short.

Most "humanizer" prompts rewrite freely, and a free rewrite is where invented details creep in. `edit-in-my-voice` locks the facts first and edits second.

And nothing catches a made-up statistic like checking the draft against what you actually know. `check-my-claims` uses your notes only, never the model's own beliefs.

## Install

**Claude (desktop or web).** Download this repository as a ZIP, unzip it, and zip each folder inside `skills/` on its own. In Claude open Customize, then Skills, and upload each zip. Code execution must be on in your settings.

**Claude Code, Cursor, Codex and other coding agents.**

```
npx skills add mobaby1214/write-like-me-skills
```

**ChatGPT.** Open a Project, paste the text of [`chatgpt/project-instructions.txt`](chatgpt/project-instructions.txt) into its instructions, and start a chat in that Project. If your plan has Skills, you can upload the folders in `skills/` instead.

**Anything else.** Open a `SKILL.md`, copy everything under the second `---`, and paste it at the top of a chat.

## A two-minute first run

1. Say "learn my voice" and paste three things you wrote yourself, about 300 words in total.
2. Correct the card once. Save it.
3. Next time a draft comes back sounding like a brochure, say "make it sound like me" and paste the draft.
4. Before you publish anything with numbers in it, say "check my claims" and paste your notes.

There is a worked run on a made-up coach in [`example/`](example/).

## What to expect

- Tested on Claude Sonnet and Claude Haiku: both caught all six planted errors in the test draft, flagged nothing that was true, and kept every fact through the edit.
- On a small, fast Gemini model the claim check still found all six errors but mislabelled some, and the edit borrowed a line from the writing samples. Use a full-size model for anything you will publish.
- The voice card is counted by the model, so its numbers are close, not exact. For exact counts, the [free browser tool](https://heistbrain.com/tools/write-like-me.html?utm_source=github&utm_medium=referral&utm_campaign=free_skills&utm_content=readme-tool) counts your samples on your own device.
- These skills advise. Read the piece out loud before you post it.

## Who made this

[Heist](https://heistbrain.com/?utm_source=github&utm_medium=referral&utm_campaign=free_skills&utm_content=readme-made-by). Heist keeps your voice and your facts in one place, drafts from them inside Claude or ChatGPT, and schedules and publishes what you approve. These skills are the part of that method you can use by hand, free, without an account.

If pasting your voice card into every chat gets old, [that is the part Heist does for you](https://heistbrain.com/?utm_source=github&utm_medium=referral&utm_campaign=free_skills&utm_content=readme-bottom).

## License

MIT. Use them, change them, share them.
