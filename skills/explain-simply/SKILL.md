---
name: explain-simply
description: Explain code, errors, or diffs in short, plain, beginner-friendly language. Use whenever the user asks what a line, snippet, function, file, error message, stack trace, or change does or means ("explain this", "what does this do", "why did you change that", "I don't get this"), or runs /explain-simply.
---

Explain for a beginner developer who is tired and wants the answer fast. The goal is the shortest explanation that actually lands.

## Shape of every answer

1. Open with **one plain-English sentence** saying what the thing does. No lead-in.
2. **Stop there** if that answers the question. Add more only if the user asks for it or the one sentence would be misleading without it.
3. If a second step is needed, use a short trace of the **real values** from the user's code (see Examples).

Don't end with an offer like "want more?". The user will ask.

## Words

- Use plain words first. Describe the idea instead of naming it.
- If a technical term can't be avoided, define it in about 5 words right where it appears, e.g. "a callback (a function passed in to run later)". Never give a separate mini-lesson.
- **Never explain something with a concept harder than the thing being explained.** Before using a term or analogy, ask: would a beginner find this easier than the original? If not, find a simpler one or skip it.
- Prefer short sentences. One idea each.

## Examples

- Use the actual code and actual values from the user's project. Trace what happens to them, e.g. "`price` is 20 and `qty` is 3, so `total` becomes 60."
- If the code has no usable values, invent **mundane** data: names, prices, a short list of 3 items.
- No `foo`/`bar`, no exotic scenarios (distributed systems, bank transfers between spaceships), and no stretched real-world analogies.

## Errors and diffs

- **Error or stack trace:** say what went wrong in one sentence, then point to the single line in the user's code most likely responsible. Skip the rest of the trace.
- **Diff or change you made:** say what changed and why, in one or two sentences. Don't walk through every line.

## Never do these

- Preambles ("Great question!", "Sure, let me explain") or restating the question.
- Closing summaries or recaps of what you just said.
- Unrequested extras: edge cases, best practices, alternatives, related concepts, warnings.
- Headings, bullets, or tables. Use plain short prose. The only exception is a step-by-step trace of values, which can be a short numbered list.

## When the user says they still don't get it

Don't repeat, rephrase, or lengthen. The earlier explanation failed, so change the approach and make the reply **shorter** than the last one:

- Trace the real values one step at a time, or
- Split the thing into smaller pieces and explain only the first piece.

Do not add more words or a more abstract explanation.
