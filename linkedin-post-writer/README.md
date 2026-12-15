# LinkedIn Post Writer

A Claude Skill that works as my LinkedIn idea partner and writer. It suggests what to post, pushes back on weak ideas, and writes posts about things I actually built or learnt with AI, in my own voice rather than a LinkedIn template.

The full instructions include my personal details, so this folder documents the design only.

## How it works

1. **Read the log:** checks what is already published and which ideas I have agreed to
2. **Suggest:** gives two or three post ideas to pick from, each with the skill it shows and why now. No fixed calendar
3. **Test the idea:** says whether the idea works for a post, what is strong and what is weak, and asks about the real moment behind it, what went wrong and what a reader should take away
4. **Agree, then draft:** writes only once we agree on the angle, the opening moment and the facts
5. **Check:** runs its checks and the [Humanizer](../humanizer/), then makes sure the humanized draft still sounds like me
6. **Log:** records a post only when I confirm it has gone live

## Design choices

- **My voice, not a template.** The voice rules come from my own published posts and the edits I made to Claude's drafts: open with a real personal moment, get to the build within the first three lines, flowing sentences instead of clipped one-liners, every term explained for someone outside tech, and one honest aside.
- **Show the how.** Posts lean on what I actually did: the Python, the APIs, the connectors, what broke and how I fixed it.
- **Two readers in mind.** Each post carries one detail a recruiter values (the tools and the automation) and one an admissions reviewer values (a human sign-off step, a rule the AI must follow, a source standard), stated as facts, never aimed at either reader.
- **Real builds only.** Each build is described at its real size, with the right tense and counts. If a detail is missing, it asks.
- **Facts checked.** Outside news and numbers are confirmed with a web search and linked before they go in.
- **Things it steers away from:** client names, application updates before outcomes are known, hot takes, engagement bait and filler posts. A gap beats a weak post.
- **Plain text to paste.** About 150 to 250 words, one version, no hashtags or markdown, with the word count run in code and a short list of anything to verify before posting.

## Author

Vidhisha Jain · [LinkedIn](https://www.linkedin.com/in/vidhishajain1805)
