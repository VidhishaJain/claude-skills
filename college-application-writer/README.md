# College Application Writer

A Claude Skill that works like a study abroad consultant. It turns a college, master's or scholarship application question into a paste-ready answer that is true, fits the programme, sounds like me and holds up in an interview. It is not for job applications.

The full instructions include my personal details, so this folder documents the design only.

## How it works

1. **Intake:** the exact question, the word or character limit, the programme, and the other questions in the same application so stories and figures don't repeat
2. **Gather:** reads what is already known (my CVs, earlier answers, an evidence bank of my work) before asking me anything
3. **Understand the programme:** reads the programme's own website for its selection criteria and the modules or features that connect to my plan, and flags any mismatch before drafting
4. **Test my thinking:** says whether my idea for the answer holds and why, then asks 3 to 5 focused questions at a time, pushing for specific moments instead of summaries, and suggests two or three angles to choose from
5. **Outline, then draft:** for anything over about 250 words, we agree the outline first
6. **Check:** a full sanity check, a panel reader test, a fact check, a limit check run in code, and the [Humanizer](../humanizer/)

## Design choices

- **One position, re-angled each time.** A default core story of what I want to do and why, rebuilt for each programme: law, policy, business and technical programmes each get a different lead. One application's framing is never pasted into another.
- **Built for the question type.** Personal statements, study plans, "why this programme", career plans, leadership examples and short answers each test something different, so each gets a different build.
- **Evidence with limits.** Each piece of work in the evidence bank carries what it proves and what can't be claimed about it, so modelled figures are never described as real results. Evidence is spread across my work, and no client is ever named.
- **My voice.** The voice rules come from my own drafts and edits: open with a real moment, tell it in order, name feelings plainly, spell out every connection to the course. No neat kicker lines, no abstract lines that say nothing, no acronyms a reader can't decode.
- **Draft only.** It never opens, fills in or submits a portal form.
- **No drafting from thin material.** If my answers are generic, it asks another round of questions first.
- **Within the limit.** Words and characters are counted in code, aiming for 90 to 100 percent of the limit, and it uses the stricter count when the portal is unclear.
- **Revisions stay narrow.** It changes only what I ask for, reruns the checks and returns the full answer with its new counts.

## Author

Vidhisha Jain · [LinkedIn](https://www.linkedin.com/in/vidhishajain1805)
