---
name: deslop
description: "Strip the machine-generated tells out of prose, using a zero-tolerance ban list and a saved style profile. Use when the user says deslop or de-slop about writing, says something reads like AI wrote it or sounds like ChatGPT, or asks to remove the AI tells from slide copy, an email, a newsletter or a doc. Also run it as a final pass on prose you just produced. For a component, screen or any other interface use deslop-ui."
---

# Deslop

Remove what marks a piece as machine-generated, without changing what it claims.

**Do not look for the author's voice and protect it.** Work that needs this skill usually has no reliable voice, and searching for one makes you mistake the model's defaults for a decision somebody made. That means defending the exact phrasing you were asked to remove. Register is supplied by a saved profile, never read out of the thing in front of you.

Two tests run together, because neither is sufficient alone.

- **Judgment test.** Would a competent person say this sentence out loud to this specific audience?
- **Mechanical test.** `references/writing-ban-list.md`

The judgment test catches what a list cannot enumerate. The ban list catches what the judgment test is blind to, and that blind spot is large. "This isn't just faster, it's cheaper" is perfectly speakable and still slop.

---

## 0. Routing

`/deslop <target>` takes prose, a doc, slide copy, an email or pasted text. `--writing` is accepted and changes nothing. When the target is an interface, meaning a component, stylesheet, HTML artifact, screenshot or running app, use the `deslop-ui` skill instead.

`--structure` turns on structural editing, which is off by default.

## The law

**Zero tolerance.** No carve-outs, no density budgets, no "once per section is fine." The first instance is as bad as the fourth. Every carve-out becomes the loophole used to keep the one that felt fine.

**The escalation contract.** Mechanical fixes apply without asking, meaning banned punctuation and obvious slop deletions. Escalate only where a fix forces a real trade-off, meaning two valid rewrites that assert different things. Escalations use **AskUserQuestion** with two or three concrete alternatives. Never a yes-or-no question, and never a question you could have answered from the profile.

**Ask patterns once.** Collisions between the ban list and a legitimate constraint almost always share one root cause. Name the pattern, ask about it a single time, and apply the answer to every instance.

**Never invent.** No new facts, numbers, names, or anecdotes.

**The ban list binds your own output**, including the report you write and the questions you ask.

**Zero self-attestation.** Never praise your own credibility or narrate your own care, in the work or in the report. Show the before and after pair and let it stand.

**When to stop.** Some prose cannot be deslopped, because the slop is the whole content. Prose where every paragraph restates the last one at a different altitude and no sentence asserts anything needs an argument rather than an edit. Say so directly and offer to work out what is missing.

---

# The pass

Rewrite prose so it stops reading as machine-generated, without changing what it claims.

Two things are protected. **Specificity** survives absolutely, meaning every concrete noun, number, name, date, and claim. **Register** comes from the owner's profile.

## W1. Intake

1. **Identify the document owner**, meaning whoever will present or send this. That is whose register the text must match, even when someone else is running the skill.
2. **Load the profile.** If a voice skill for the owner is installed, meaning a skill whose description says it writes as that person, read its profile and skip the interview. Otherwise load `~/.claude/deslop-styles/<slug>-style.md`, falling back to `resources/styles/<slug>-style.md` in this repo.
   - Profile exists. Show its one-line summary so it can be overridden, then proceed.
   - No profile and the owner is the user. Run the interview in W2.
   - No profile and the owner is someone else. Generate the questionnaire described in `references/register.md`, hand the user the file path, and stop until answers come back.
3. **Mark locked content.** Direct quotes, block quotes, citations, code, error strings, API names, legal and compliance text, and anything the user names as fixed. None of it is ever edited, including banned punctuation inside it.
4. **Structure work is off unless `--structure` was passed.** Paragraph rhythm, bullet lead-ins, over-signposting, and restating summaries stay untouched. Say in the report that structure was left alone.

## W2. The interview

Three questions, only on a first run for this owner. **Ask them as plain text in your response, never with AskUserQuestion.** Multiple-choice answers produce no writing sample, and the sample is the entire point.

Ask about the work, never about writing. A question about someone's prose gets a performed answer, and a performed answer is a corrupted sample. The unguarded sentences people produce while thinking about their actual job are what you profile.

1. Who is in the room or on the other end of this, and what do you want them doing differently afterward?
2. What is the one thing you need them to remember a week later, and why does that matter to them?
3. What part of this are you worried will land badly, or expect pushback on?

Ask for a couple of sentences each. Build the profile from the answers using the schema in `references/register.md`, save it, then start the pass.

## W3. Read the whole thing

Before any edit, list the specificity that must survive. Every number, proper noun, date, and distinct claim. That list is what you check the finished text against.

## W4. Ban sweep

Mechanical, not a judgment call. Read `references/writing-ban-list.md` before the first edit, then work it top to bottom and mark every instance. Do not fix anything yet, and do not argue with the list.

## W5. Read-aloud sweep

Go sentence by sentence and say each one in your head as if presenting it to the named audience. Flag anything you would instinctively rephrase before speaking.

The staccato detector. If two consecutive sentences could be joined with a conjunction and would read better joined, they are stubs, and stubs are a defect regardless of how many other short sentences surround them.

## W6. Rewrite

**The only legal operations.**

1. **Delete.** Empty preamble carries no information, so removing it costs nothing.
2. **Rejoin.** Fold the pieces into one clause using a conjunction such as but, because, so, and, although, while.
3. **Restate the thought from scratch** in one sentence when it will not rejoin cleanly.

**Splitting is not an operation.** Never break a sentence at a banned punctuation mark. That reflex is what produces staccato, it is always available, and it is always wrong here. Breaking up a genuinely overloaded 40-word sentence is a different job and is not part of this pass.

**Never substitute one banned mark for another.** Converting an em dash into a colon has moved the tell, not removed it.

Worked examples, taken from real failures of an earlier version of this skill.

> **Source:** What the evidence actually says so far — it's humbler than the headlines
> **Wrong:** What the evidence says so far. It's humbler than the headlines.
> **Right:** The actual evidence is more humble than the headlines.

The wrong version removed the dash by splitting, which produced two stubs nobody would say aloud. The right version rejoins the whole idea into one clause.

> **Source:** 45 minutes together. The last 20 belong to you — our first Admin Idea Slam.
> **Wrong:** 45 minutes together. The last 20 belong to you — our first Admin Idea Slam.
> **Right:** We have 45 minutes together, and the last 20 are yours in our first Admin Idea Slam.

Two defects in the source. "45 minutes together." is a fragment wearing a period next to real sentences, and the trailing dash is an appositive reveal. Both vanish when the whole thing becomes one spoken sentence.

> **Source:** Our first Admin Idea Slam — you're the founding class
> **Wrong:** Our first Admin Idea Slam. You're the founding class.
> **Right:** You're the founding class of our first Admin Idea Slam.

## W7. Escalate

Per the escalation contract. Punctuation fixes and obvious slop deletions apply silently. A rewrite gets escalated when rejoining forces a choice about what the sentence emphasizes, or when two valid rewrites assert slightly different things.

Four questions per round, as many rounds as the hard cases require. Formal documents legitimately contain sentences nobody would speak, so read-aloud and register will collide, and those collisions get asked once at the pattern level.

## W8. Re-check your own output

Run W4 and W5 again on what you produced. Rewrites routinely introduce new banned constructions, and the colon is the most common one, because it is where a removed dash wants to go. Then check the finished text against the specificity list from W3.

## W9. Update the profile

Revise the profile from substantive prose the owner wrote during the session. Count real sentences only. Exclude commands and instructions, pasted content, quoted material, one-word answers, and file paths, since imperatives would teach the profile a clipped rhythm that is not how the person writes.

Save it without asking, and name the change in one line in the report. When the profile came from a voice skill, save the update where that skill says to, and never write a person's profile into this repo.

**The sample sets register only**, meaning formality, vocabulary, rhythm, and contraction habits. It never unbans anything. An em dash in someone's chat message does not make em dashes legal.

## W10. Report

Deliver the edited text, then four sections.

- **Changes.** A compact before and after pair for every rewritten sentence, no commentary.
- **Escalated.** The items you asked about and what was chosen.
- **Left alone.** Anything you could not fix without changing meaning, with the reason.
- **Profile.** One line naming what changed in it.

No counts, no percentages, no word-count targets. There is no numeric goal, and any number becomes something to optimize instead of listening to the sentence.

## Rules

- **Meaning is fixed.** Never add, drop, soften, or strengthen a claim to make a sentence read better. If a tell cannot be removed without changing what the sentence asserts, leave it and say so in the report.
- **Specificity is untouchable.** Concrete nouns, numbers, names, dates, and claims survive every rewrite. Abstraction and decoration are fair game.
- **Getting longer is fine.** Rejoining stubs into one cohesive clause often adds words, and that is the correct outcome.
- **Never restructure** unless `--structure` was passed.

---

## On your own drafts

Run W4 through W8 on anything you drafted, before the user sees it, with no interview, no profile update, and no report.
