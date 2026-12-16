# Claude Skills

Eight custom Skills I built for Claude to handle recurring work the same way every time. Each one writes down a standard I used to repeat in every conversation: how to ask questions, what to check, and what the AI must never do.

## The Skills

| Skill | What it does | In this repo |
|---|---|---|
| [AI Capability Assessment](ai-capability-assessment/) | Assesses how well someone uses AI from their own evidence and writes a capability portfolio with scores, growth and proof | Full Skill |
| [Sanity Check](sanity-check/) | Stress-tests any piece of work in eleven layers, logic first and wording last, and returns a verdict with fixes | Full Skill |
| [Humanizer](humanizer/) | Checks every draft against Wikipedia's "Signs of AI writing" guide and rewrites what reads as machine-made | Full Skill |
| [CV Writer](cv-writer/) | Tailors a CV to one job or programme, passes applicant tracking systems and never invents a fact | Design only |
| [LinkedIn Post Writer](linkedin-post-writer/) | Suggests post ideas and writes LinkedIn posts about AI builds in my own voice, with a log of what is published | Design only |
| [College Application Writer](college-application-writer/) | Drafts paste-ready answers to college and scholarship application questions, working like a study abroad consultant | Design only |
| [Compare Links](compare-links/) | Compares programmes, scholarships or jobs from official sources only and ranks them against a profile | Design only |
| [Governance Blog Writer](governance-blog-writer/) | Takes a blog post from a real AI incident to a published draft: official sources, a plain-language decode, questions that build my position, then the draft | Design only |

The AI Capability Assessment, Sanity Check and Humanizer are generic, so the full Skills are here for anyone to use. The other five contain my personal details, so their folders document the design, not the instructions.

## How a Skill works

A Skill is a folder with a `SKILL.md` file. The file starts with a name and a one-line description that tells Claude when to use it, followed by the instructions Claude follows once it does. Claude loads a Skill on its own when a request matches the description.

## Design choices across all eight

- **Intake first.** Each Skill asks only for what is missing before it starts, and reads what is already known before asking anything.
- **No invented content.** No Skill may add a fact, number, date or source it was not given or did not open. If a stronger claim needs a missing fact, it asks.
- **Official sources only** where facts matter. Aggregator sites are a last resort and are labelled when used.
- **Shared writing rules.** No em dashes, no filler, no AI-sounding vocabulary, plain words and short sentences.
- **A check before output.** Each Skill verifies its own work before handing it over: word counts run in code, facts checked against sources, files rendered and inspected.
- **Narrow permissions.** The Skills draft and recommend. They never submit, send or sign in on anyone's behalf.

## Status

Built September to December 2026, with the LinkedIn Post Writer and College Application Writer updated in December 2026. All eight are in use.

## Author

Vidhisha Jain · [LinkedIn](https://www.linkedin.com/in/vidhishajain1805) · [GitHub](https://github.com/VidhishaJain)
