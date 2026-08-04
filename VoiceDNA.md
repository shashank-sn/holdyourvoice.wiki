# VoiceDNA

VoiceDNA is the profile-driven half of Hold Your Voice. It converts two or more local samples into a JSON description of observable writing habits, then compares a draft with that description.

## The 13 elements

| # | Element | What the profile records | Current automated comparison |
| --- | --- | --- | --- |
| 1 | Sentence length | Mean words per sentence | Flags sentences outside a tolerance band. |
| 2 | Sentence variation | Standard deviation of sentence lengths | Sets the sentence-length tolerance. |
| 3 | Sentence structure | Frequent three-word openings | Reported as profile evidence. |
| 4 | Rhythm | Mean adjacent sentence-length change | Reported as profile evidence. |
| 5 | Paragraph length | Mean sentences per paragraph | Reported as profile evidence. |
| 6 | Opening moves | Frequent first words | Reported as profile evidence. |
| 7 | Vocabulary | Frequent non-stop words | Included in the profile and rewrite brief. |
| 8 | Lexical density | Share of non-stop words | Reported as profile evidence. |
| 9 | Point of view | First, second, third, or mixed | Flags a material mismatch when the profile is not mixed. |
| 10 | Punctuation | Counts of `! ? ; : —` | Reported as profile evidence. |
| 11 | Case style | Lowercase, standard, or mixed starts | Flags a mismatch. |
| 12 | Question rate | Share of sentences ending in `?` | Flags a material mismatch. |
| 13 | Transitions | Frequent recognized transitions | Included in the profile and rewrite brief. |

The “reported as profile evidence” distinction is intentional. All 13 elements are computed and portable. Only a smaller subset emits findings today, because automated enforcement must be justified by a clear policy, counterexamples, and tests.

## How a profile is built

`buildProfile(samples, avoid)` joins the samples, calculates aggregate metrics, and returns:

```json
{
  "version": "2",
  "sampleCount": 2,
  "metrics": { "sentenceLength": 16.4, "caseStyle": "standard" },
  "avoid": []
}
```

Sentence boundaries and word tokens come from the local text utilities. The implementation uses a deliberately small stop-word set to calculate vocabulary and lexical density. It classifies point of view from relative counts of common first-, second-, and third-person pronouns; ties become `mixed`.

Punctuation counts are descriptive. They do not mean a mark is always good or bad. A single em dash, for example, can be natural for one writer and excessive in another context.

## How a draft is compared

The draft receives the same 13 measurements. VoiceDNA then applies the current comparison policies:

- A sentence-length tolerance is `max(8, profile sentence variation × 2.2)` words from the profile’s mean. Out-of-band sentences become yellow findings.
- Any profile avoid-list phrase appearing in a sentence becomes a red finding.
- A question-rate difference greater than `0.25` becomes yellow.
- A different case style becomes yellow.
- A point-of-view mismatch becomes yellow only if the profile has a dominant, non-mixed point of view.

The score begins at 100, subtracts 25 per red finding and 7 per yellow finding, and passes at 75 or higher. These values are versioned behavior, not universal writing truth.

## Choosing samples well

Use samples that are:

- Written by the person whose voice you want to preserve.
- Similar in audience, medium, and form to the draft.
- Long enough to offer multiple sentences and paragraphs.
- Cleared for your local use.

Avoid making a profile from a single viral post, a transcript with multiple speakers, client material without permission, or output produced primarily by another model. Those choices distort the evidence or create a privacy problem.

## Avoid lists

The profile supports a local `avoid` array. It is the strongest explicit preference: each listed phrase creates a red finding when it appears. Use it for language a writer genuinely does not want—not for a giant list of ordinary words. Overbroad avoids create noisy, brittle editing.

## Extending VoiceDNA safely

Adding a 14th measurement is easy; making it a release rule is harder. Before an automated comparison is introduced, define its behavior, list legitimate exceptions, test representative text, document its false-positive risk, and decide whether it is red, yellow, or evidence-only. See [Contributing](Contributing).
