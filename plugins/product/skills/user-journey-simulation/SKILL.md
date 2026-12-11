---
name: user-journey-simulation
description: Simulate realistic users walking through an app end to end, step by step, with what each one thinks, fears and feels, then turn the friction into ranked, located fixes. Use when asked for a user journey, persona walkthrough, UX audit, "how would a real user experience this", or pre-launch / pre-pilot product review.
---

# User journey simulation

Walk the product the way a specific, believable person would, one screen at a time, and write down what they see, what they think in their own words, how they feel, and what the product should change. End with a short, ranked list of fixes that point at real screens or files.

The output is a product simulation, not user research. Every reaction is a hypothesis to test with real people. Say so in the document.

## When to use

- Before a launch, pilot or beta, to find where people will quit.
- After a big flow change (sign-up, checkout, onboarding, payouts).
- When the team is too close to the product to see its jargon and friction.
- When entering a new market, language or audience.

## Inputs to gather first

Do not start writing until you know these. Ask once, in one message, only for what you can't find yourself.

1. **What the product is** and its promise in one sentence.
2. **Who the sides are.** A marketplace has at least two (buyer and seller, client and pro, rider and driver). A tool may have an admin and an end user. Simulate every side that has its own flow.
3. **Where and for whom.** Country, city, language, culture, income, device, connectivity, literacy with apps. These change everything: date formats, payment habits, trust signals, what "normal" costs.
4. **The real product surface.** Read the actual screens: source code for each screen, copy strings, routing and gating logic, screenshots, a running build, or a staging URL. Never simulate from a feature list or a spec alone; the friction lives in the real copy and the real order of steps.
5. **The goal of the review.** Launch readiness, a specific funnel, a specific market. This decides what you rank highest.

If the repo is available, map the flow from code: the router or navigation stack, which screen follows which, what is required before the next screen unlocks, and every user-facing string on the path. Note file paths as you go; the fixes table needs them.

## Method

### 1. Build personas from the market, not from a template

Write one persona per side (two at most per side). Each persona is a specific person with a specific job to be done, not a segment. Fill this table:

| Field | What to write |
| --- | --- |
| Who | Age, job, household, where they live (a real neighbourhood if you know the city) |
| Phone and connection | Device age, OS, data plan, signal at the place they'll use the app |
| The problem today | The concrete trigger that brings them to the app, and how they solve it today without you |
| What they trust | Channels, signals and payment methods they already rely on |
| What they fear | The specific bad outcome they are guarding against |
| Payment or money habits | How they pay or get paid today, and what feels normal |

Ground the persona in local reality. Use the local payment rails, messaging apps, documents, slang, price levels and common scams. A persona who could live anywhere will find nothing.

Pick personas who are plausible early adopters but not enthusiasts: people who will give the app one chance and leave at the first real doubt.

### 2. Walk the journey screen by screen

For each persona, go from first hearing about the product to the moment they would come back (or not). Include the steps outside the app: how they hear about it, the visit, the payment landing, the follow-up weeks later.

For every step, write one row:

| Column | What to write |
| --- | --- |
| # | Step number |
| Step | Short name ("Sign-up", "Choose a pro") |
| What the app does | What is actually on screen, quoting real copy where it matters |
| What they think | An inner monologue in their own voice and language, in quotes. Include the questions they would ask a friend. |
| Mood | One or two words: Curious, Wary, Drop-off risk, Reassured, Anxious, Delighted |
| Product note | What to change, keep or measure, in one or two sentences |

Rules for the walk:

- **Follow the real order of screens.** If the app asks for an ID number before the person has seen a price, that is the finding.
- **Quote the actual UI text.** Jargon, English words in a non-English app, legal phrasing, internal terms (OTP, SLA, brief, proxy, milestone) are findings on their own.
- **Write thoughts in the persona's language and register.** If the product is in Portuguese, the thoughts are in colloquial Portuguese. Keep the product notes in the team's working language.
- **Mark the drop-off moments explicitly.** If a reasonable person would close the app here, say "Drop-off risk" and say why.
- **Note what works, too.** Strong screens tell the team what to protect and what to lead marketing with.
- **Check formats and inputs:** dates, times, currency, phone numbers, addresses, postcodes, names, document numbers, keyboards. These are cheap to fix and feel broken when wrong.
- **Check money moments hardest:** what the person pays or earns, when, what is held, what is refundable, and whether that is visible before they commit.
- **Look for the off-platform escape.** Where would the two sides swap phone numbers and leave? Why would they stay?

### 3. Summarise each journey in two sentences

Above each table, describe the emotional arc: where the mood dips, where it recovers, where it peaks. This is what most readers will remember.

### 4. Rank the fixes

Collect every product note into one table, ordered by impact on the review's goal (usually: where people quit first, weighted by how cheap the fix is).

| Priority | Change | Who it helps | Effort | Where in the app |
| --- | --- | --- | --- | --- |
| 1 | The concrete change, as an instruction | Which side | Tiny / Small / Medium / Large, or "Policy", "Legal", "Vendor" | Screen names and file paths |

Lead with the few changes that are small in code and sit on the biggest drop-off moments. Put operations and policy items after code changes, clearly labelled.

### 5. List questions to test with real people

End with five or so questions the simulation cannot answer, phrased so a pilot or interview can answer them ("Do clients finish sign-up when the ID is asked at payment instead of at the start?").

## Output format

Write a document (a shareable doc if the environment offers one, otherwise Markdown) with these sections, in this order:

1. **Title**: "<Product> user journey simulation: <who> in <where>"
2. **Summary**: the headline in two or three sentences, a line saying this is a simulation and not research, then the top three to five things that matter most, each one bold sentence plus one line.
3. **Personas**: one table, one column per persona.
4. **One journey section per persona**: the arc in two sentences, then the step table.
5. **Prioritized feedback**: the ranked table.
6. **Questions to test**: the list.
7. **Scope note**: what version, branch or build was read, and what was not covered.

See `references/template.md` for a skeleton to fill.

## Quality bar

Before you hand it over, check:

- Every step quotes or paraphrases something real on screen, not something you assume is there.
- Every persona has at least one moment where they nearly quit, or you explain why they don't.
- Each fix names where it lives (screen, component or file) so an engineer can start without asking.
- The top of the ranked list fits on one screen and could be done in a week.
- Nothing claims to be what real users said.

## After the document

If asked to act on it, turn the top-ranked fixes into tasks or code changes, one per row, and keep the document as the reason for each change.
