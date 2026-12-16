# Governance Blog Writer

A Claude Skill that runs the process behind every post on [my AI governance blog](https://vidhishajain.github.io). Each post takes one real AI incident or story and argues my own position on the law, governance or ethics around it. The Skill does the research and the decoding. The position is always mine.

The full instructions include my personal details, so this folder documents the design only.

## How it works

1. **Pick a topic:** suggests three to five recent incidents, each with the question a post would argue, and recommends one. It skips questions I've already argued
2. **Check the sources:** collects facts, dates and quotes from official sources only, and sorts every key claim into confirmed, reported or unknown
3. **Decode:** explains who each organisation is, what happened and how each party was involved, in plain words, before asking what I think
4. **Ask, then push back:** asks four to six questions that build my argument, offers analogies to choose from and gives the strongest counterargument. Then it says where my logic holds and where it's weak
5. **Agree the angle:** sets down my position, the analogy and the title, and drafts nothing until I say yes
6. **Draft:** writes a short Jekyll post in my blog's style, runs the [Humanizer](../humanizer/) and a [Sanity Check](../sanity-check/), and rechecks every date and quote
7. **Publish:** commits the post only when I say so, then offers a LinkedIn share post

## Design choices

- **My argument, not the AI's.** The Skill stops after each stage and waits for me. It never writes my position for me.
- **Official sources only.** Government sites, regulators, court records and the company's own statements. News is used only to find the original, or is labelled as reporting.
- **Honest about gaps.** If a source can't be opened, it says so and never works around a blocked page.
- **Plain language.** Every term is explained the first time, and every paragraph makes sense on its own, for readers without a technical background.
- **One argument per post.** Each post has one question, one analogy and one clear position, so it doesn't turn into a news roundup.

## Author

Vidhisha Jain · [LinkedIn](https://www.linkedin.com/in/vidhishajain1805)
