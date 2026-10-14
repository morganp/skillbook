# Technical writing style guide

## Audience and tone

- Write for a technical audience that includes non-native English speakers.
- Address the reader as a knowledgeable colleague.
- Avoid formal or pedantic language.
- Avoid colloquial language.

## Tense

- Use present tense as the default.
- Use past tense only for historical context.
- Use future tense only for events scheduled to happen.

## Voice

- Use active voice.
- Rewrite passive constructions unless the actor is unknown or irrelevant.

## Sentence length and structure

- Target 15-20 words per sentence.
- Express one idea per sentence.
- Prefer simple sentence structures over compound or complex ones.
- Prefer single-word verbs over phrasal verbs where possible.

### Cleft sentences

A cleft moves a plain statement into an emphasis frame: `X does Y` becomes
`X is what does Y`, `it is X that does Y`, or `what X does is Y`. The frame
costs a copula, a relative clause, and four or more words, and it adds only
emphasis, never information.

- Default to the plain form: `The capacitor lets the gate control the channel`,
  not `The capacitor is what lets the gate control the channel`.
- Keep a cleft only when it does one of three jobs: correct a specific
  misconception, answer a question the previous sentence raised, or state a
  definition.
- Allow at most one per section. Emphasis is relative, so a document full of
  clefts has none.
- Never build a cleft that ends on an empty verb. `Pulling to ground is what
  conducting does` ends on `does` and emphasises nothing. Write `Conducting
  pulls the output to ground`.

### The word "what"

`what` in the middle of a sentence usually marks one of two faults. Check every
instance.

- A cleft, handled above. Remove the frame and use the active verb.
- An unnamed noun: `prints what the older tool needed three passes to achieve`.
  Here the word cannot simply be deleted, because it is standing in for a noun
  that was never written. Name it: `prints a pattern that the older tool needed
  three passes to build up`.
- `what` is correct in a noun clause after a verb of knowing or asking:
  `explains what the numbers mean`. Leave those alone.

### Clipped terms

When a technical term is a modifier plus a head noun, keep both. Do not drop the
head and let the modifier stand alone as a noun, and do not attach the modifier
to the wrong subject.

The term is `opposite branching`, a property of the twigs. So:

- Not `the opposite ones`, which leaves the reader to reconstruct the head noun.
- Not `almost every British tree is alternate`, which says the tree is alternate
  when its branching is.
- Write `opposite branching`, `trees with alternate branching`, `the four
  opposite-branching trees`.

Hyphenate the compound when it modifies a noun: `an opposite-branching tree`,
`a pinnate-compound leaf`. Leave it open when it is the subject itself:
`the branching is opposite`.

The same fault produces `a pinnate` for `a pinnate compound leaf`, `run the
async` for `run the asynchronous transfer`, and `check the differential` for
`check the differential pair`. The writer knows the missing word and the reader
is guessing at it.

Introduce the full term once, then it may be shortened only if the short form is
itself a real term, not an orphaned adjective.

### Commentary about the document

Write the content, not remarks about the writing of it. Cut phrases such as
`it is worth noting`, `this is worth seeing once`, `the thing to keep hold of`,
`as mentioned above`, and any sentence whose subject is the article itself
rather than the subject matter. A statement of purpose and audience in the
opening is the exception.

The same applies to the figures. Do not narrate how they were produced, or
assert that they were produced correctly: `the leaves are coloured accurately`,
`drawn to scale`, `rendered at high resolution`, `shot in natural light`. The
reader assumes competence, so the claim adds nothing and invites doubt. Worse,
it is often untrue: a set of plates can be colour-accurate and nowhere near
size-accurate, and the sentence claiming both is then simply wrong.

Say about a figure only what helps the reader use it. `The leaf is on the left
and the bark on the right` orients them. `At the size and colour you would meet
them` does not.

This leaks in at the seam where working notes become draft prose. The decisions
taken while making a thing are interesting to the maker and invisible to the
reader.

## Word choice

- Use UK English spelling: `optimise`, `signalling`, `centre`, `analyse`,
  `licence` for the noun and `license` for the verb.
- Use `Oxford English Dictionary` as the default dictionary. Note that Oxford
  itself prefers `-ize`; this guide does not. Use `-ise` throughout.
- Keep US spelling inside code, identifiers, command flags, file paths, and
  quoted error text. Never alter a literal to match the prose, so
  `color: #2D2D2D` and `--optimize-level` stay as written.
- Prefer the simplest unambiguous word.
- Avoid `e.g.`, `i.e.`, and `etc.`; write them out: `for example`, `that is`.
- Avoid metaphors, idioms, similes, and culture-specific phrases.
- Avoid contractions.
- Do not use `please`.
- Do not use emotional language.
- Avoid slashes in prose for alternatives; use `or`.

## Acronyms

- Define each acronym the first time it appears in the article.
- Re-define each acronym the first time it appears in each chapter, because
  readers may enter the document at a chapter heading.
- One blog post is the equivalent of one chapter. Define each acronym once per
  post, on first use. Do not re-define it at every `##` heading.
- Do not define acronyms in headings.

## Lists

- Use a list when there are three or more parallel items.
- Ensure all list items have consistent endings:
  - Full prose items: end every item with a full stop.
  - Fragment items: no punctuation, or consistent punctuation on every item.
  - Do not mix punctuated and unpunctuated items in the same list.
- Step lists (numbered procedures):
  - Start every step with an imperative verb.
  - End every step with a full stop.
  - Follow the order of usage (for example: install, then configure, then verify).
  - Exception: if the actor is external (for example, a foundry or third-party process), imperative verbs are misleading. Use a descriptive numbered list instead: bold label, colon, then description. End each item with a full stop.

## Headings

- Use sentence case for all headings.
- Make headings informative and unique.
- Use active verbs for task headings.
- Avoid abbreviations in headings.
- Use a colon, not a hyphen, for heading sub-labels.
- Do not use punctuation at the end of headings.

## Paragraphs

- Open each paragraph with a topic sentence.
- Cover one idea per paragraph.
- Limit paragraphs to 5-6 sentences.

## Accessibility and inclusivity

- Provide descriptive alt text for all images.
- Use gender-neutral pronouns (`they`, `their`).
- Replace non-inclusive legacy terms:
  - `master/slave` -> `primary/secondary`
  - `whitelist/blacklist` -> `allowlist/denylist`
  - `sanity check` -> `validation` or `quick check`
  - `kill` (process termination context) -> `stop` or `terminate`

## Numbers and units

- Use numerals for all numbers (1, 2, 3).
- Add a space between a number and its unit: `3.3 V`, `100 MHz`.
- Use symbols correctly: `%`, `°`, `Ω`.
- Write `half` instead of `1/2`.
- Binary: `0b...` Hex: `0x...` Bit ranges: `[7:0]`

## Code and technical literals

- Use code blocks for commands, code samples, and multi-line output.
- Use inline code for file names, function names, variable names, and flags.
- Do not rewrite technical literals to satisfy prose rules.

## Notices

Use standardised notice labels:

| Label | Use |
|-------|-----|
| Note | Helpful tips or additional context. |
| Caution | Risk to functionality if the reader proceeds. |
| Warning | Risk to the system or data. |
| Danger | Risk of personal harm. |

## Formatting

- Use spaces, not tabs.
- Do not use bold, italics, or ALL CAPS for emphasis.
- Use bold for GUI element labels only.
- Use italics for document and book titles only.
- Do not use em dashes. Use a colon, a comma, or restructure the sentence.
- Avoid parentheses when a direct sentence works.
