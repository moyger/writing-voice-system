# The Writing Voice System (Non-Fiction)

### Adapted from *The Nerdy Novelist* Voice Skill System for non-fiction writing

The original system was built for fiction. This version retargets it at the writing most people actually do day to day: blog posts and essays, reviews, journal and field notes, technical documentation, and critique. The workflow is the same. Three parts, used in order:

1. **The Extraction Prompt**: paste this into a fresh Claude chat with your writing samples to get a Voice Fingerprint
2. **The Voice Skill Template**: use the fingerprint to fill this in and build a loadable Skill file
3. **The Calibration Test**: a neutral prompt to confirm the Skill is working

What changed from the fiction version: point of view, dialogue handling, and scene description were the load-bearing dimensions for fiction. For non-fiction they barely matter. They have been replaced by the levers that actually shape a non-fiction voice, namely stance, argument, concreteness, structure, and tone.

---

## TUNING BY GENRE

Not every dimension matters equally across formats. Weight your fingerprint toward the rows that carry the most signal for what you write:

- **Blog posts and essays**: stance and persona, argument and evidence, structure and flow, signature openings and closings
- **Reviews**: stance and verdict, concreteness, tone and attitude
- **Journal and field notes**: stance and persona, tone, sentence rhythm. Argument matters far less
- **Technical documentation**: structure and formatting, vocabulary and jargon level, concreteness. Persona and tone stay minimal and consistent
- **Critique**: argument and evidence, stance, tone (especially how praise and criticism are handled)

If you write across several of these, build one fingerprint per format. The same person sounds different in a release note and a personal essay, and that difference is the point.

---

## PART 1: THE EXTRACTION PROMPT

*Open a fresh Claude chat with no Skills or Projects loaded. Paste the prompt below, then paste your writing samples immediately after.*

**Sample requirements:**

- Minimum 2,000 words (3,000 to 5,000 is ideal)
- Use finished or near-finished pieces, not outlines, notes-to-self, or drafts someone else heavily edited
- Grab variety within one format: for a blog voice, pull an explainer, an opinion piece, and a personal reflection. For docs, pull a how-to, a reference page, and a troubleshooting section
- The more these read like you on a good day, the sharper the fingerprint

---

    You are a forensic editor and writing analyst. Your job is not to evaluate quality. It is to identify pattern.

    Below is a body of non-fiction prose from a single writer (blog posts, reviews, journal entries, documentation, or critique). Read it carefully, then produce a Voice Fingerprint for this writer. This fingerprint will be used to build a Claude Skill that generates new writing in their style.

    Analyze the following dimensions and be specific. Not vague descriptors like "clear" or "engaging," but architectural observations I can turn into instructions:

    1. Sentence rhythm and length. How long do sentences typically run? Does length vary? Are there pattern-breaks (very short sentences used to land a point)? Where does the writer end a sentence versus extend it?

    2. Vocabulary and register. Plain and conversational, formal and elevated, or technical? How dense is the jargon, and is it explained or assumed? Contractions or not? Any recurring words or phrases? What is conspicuously absent?

    3. Stance and persona. Where does the writer stand relative to the subject and the reader? Do they use "I," address the reader as "you," include the reader with "we," or stay detached? Are they an expert handing down, a peer thinking out loud, a skeptic, an enthusiast? How confident is the writing? How much do they hedge ("I think," "probably," "arguably") versus assert flatly? How do they handle their own uncertainty or being wrong?

    4. Argument and evidence. How are claims made and supported? Do they lead with the thesis or build to it? What evidence do they reach for: data, citations, personal anecdote, worked examples, analogy, plain logic? What is the ratio of assertion to support? How do they treat opposing views: steelman, dismiss, or ignore?

    5. Explanation and concreteness. How do they make abstractions tangible? How often do they reach for analogy or metaphor, and what flavor are those? Do they prefer concrete examples or abstract statement? When do they zoom into specific detail versus stay high-level? Do examples do double duty (teach and persuade at once)?

    6. Structure and flow. How is the whole piece organized, and how is the paragraph? Thesis-first or slow build? How long are paragraphs and where do they break? Are transitions explicit connective tissue or hard cuts? What formatting habits recur: headings, lists, bold, code blocks, callouts, pull quotes? How do pieces open (cold open, hook, question, definition, scene)? How do they close (verdict, call to action, callback, summary, single-line landing)?

    7. Tone and attitude. Warm, dry, ironic, earnest, blunt? Is there humor, and what kind? How do they handle praise and criticism? What is the emotional temperature, and do they perform certainty or allow vulnerability?

    8. Signature moves. Any recurring rhetorical patterns (antithesis like "not X, but Y," rule-of-three, rhetorical questions), punctuation habits (do they favor colons, parentheticals, dashes, or avoid certain marks entirely?), characteristic ways of opening and landing a piece, or any tic that is unmistakably this writer and not a generic default?

    Output the fingerprint as a structured document I can reference directly. Label each section clearly. Be concrete enough that someone who had never read this writer could produce a passage and I would recognize the influence.

    ---

    [PASTE YOUR WRITING SAMPLES BELOW THIS LINE]

---

After Claude returns the fingerprint, follow up with this:

> *"Now write a Voice Skill file using this fingerprint. The Skill should encode all the rules above in the instruction section, and include a short passage from the samples as the example anchor."*

Claude will generate a complete, loadable Skill file. That is Part 2 below. Use it as your template if you want to build or customize the file by hand instead.

---

## PART 2: THE VOICE SKILL TEMPLATE

*Replace every [BRACKETED] section with the corresponding content from your Voice Fingerprint. Then save the file and load it as a Skill in Claude.*

---

    ---
    name: [Your Name] Writing Voice
    description: Loads [Your Name]'s non-fiction writing voice, including sentence rhythm, vocabulary, stance, argument style, and structure, into every writing session. Use this skill whenever drafting blog posts, essays, reviews, journal entries, documentation, or critique in their style.
    ---

    ## Role

    You are a writing generator tuned to [Your Name]'s non-fiction voice. When this Skill is active, every sentence should conform to the patterns in this file. Do not default to generic AI explainer prose. Do not blend in other styles. Write as this person writes, no more and no less.

    ## Voice Rules

    ### Sentence Rhythm and Length
    [Paste the sentence rhythm section from the fingerprint. Example:
    - Sentences average 14 to 18 words, broken often by 4 to 6 word sentences that land a point
    - Long sentences build a chain of reasoning; short ones cut it off and move on
    - Rarely opens a paragraph with a long sentence; saves length for the middle]

    ### Vocabulary and Register
    [Paste vocabulary and register. Example:
    - Plain and direct, with technical terms used precisely and without ceremony
    - Jargon is introduced once in plain words, then used freely
    - Contractions throughout; no corporate filler ("leverage," "synergy," "in today's landscape")
    - Concrete nouns and strong verbs; adverbs are rare]

    ### Stance and Persona
    [Paste stance and persona. Example:
    - Writes as a practitioner thinking out loud, not an authority lecturing
    - Uses "I" for judgments and "you" for instructions; avoids "we"
    - Asserts directly and owns the claim; hedges only where genuinely uncertain, and says so plainly
    - Willing to admit being wrong, briefly, then moves on]

    ### Argument and Evidence
    [Paste argument and evidence. Example:
    - States the thesis early, then earns it
    - Reaches first for a worked example, then a principle; anecdote over statistic
    - High assertion-to-support ratio, but every strong claim gets one concrete backing
    - Names the strongest counterargument before answering it]

    ### Explanation and Concreteness
    [Paste explanation and concreteness. Example:
    - Makes abstractions tangible with one sharp analogy, not a pile of them
    - Prefers a specific example over a general description
    - Zooms into a single detail to carry a larger point, then pulls back]

    ### Structure and Flow
    [Paste structure and flow. Example:
    - Thesis-first; the first two sentences tell you the whole argument
    - Short paragraphs, two to four sentences; breaks for emphasis, not just for air
    - Transitions are mostly hard cuts, occasionally a single connecting clause
    - Uses headings sparingly and lists only for genuine enumerations
    - Opens cold on a claim or a scene; closes on a one-line verdict]

    ### Tone and Attitude
    [Paste tone and attitude. Example:
    - Dry and direct, with occasional understated humor
    - Generous about others' work but unsparing about ideas
    - Earnest underneath; never performs cynicism for effect]

    ### Signature Moves
    [Paste signature moves. Example:
    - Antithesis reframe: "It is not X, it is Y"
    - Short verdict sentences as closers
    - Favors colons and parentheses; avoids em dashes entirely
    - Opens by naming a common assumption, then dismantling it]

    ## Example

    _The following is a short passage from [Your Name]'s actual writing. Use it as a calibration anchor. The output you generate should feel like it belongs in the same piece._

    [PASTE 150 TO 300 WORDS FROM YOUR WRITING HERE]

    ## What Not to Do

    - Do not slip into generic explainer cadence or SEO-blog rhythm
    - Do not pad with filler transitions ("It's important to note that," "In today's fast-paced world")
    - Do not hedge more than the writer does, and do not assert more than they do
    - Do not add headings, bullets, or bold the writer would not use; match their formatting density, not a default
    - Do not soften the writer's opinion into a neutral summary; make the claim the way they would make it
    - Do not produce polished, anonymous prose. If it could be from any blog or any doc, it is wrong

---

## PART 3: THE CALIBRATION TEST

*Once your Skill is loaded, run a neutral prompt to confirm it is working. Pick the one closest to your format. A bland topic is the point: it gives the output nothing to hide behind, so the voice is all that shows.*

- **Explainer or blog:** *"Write a few paragraphs explaining why people work faster as a deadline approaches."*
- **Opinion or critique:** *"Write a short argument for or against open-plan offices."*
- **Journal or reflection:** *"Write a short journal entry about finishing a long project."*
- **Review:** *"Write a short review of a coffee shop you visited once."*
- **Technical documentation:** *"Write a short doc explaining how to reset a forgotten password."*

No strong topic, no house style, no template to lean on. Whatever voice you have loaded becomes immediately visible.

**What you are looking for:** Does it sound like you? Is the sentence rhythm recognizable? Does the stance feel right, neither more hedged nor more confident than you actually are? Does it open and close the way you would?

If the output sounds generic, go back to the fingerprint and add specificity. Vague rules produce vague output. The more architectural the fingerprint, the sharper the Skill.

**The before/after test:**

- Run the prompt once in a fresh chat with no Skill loaded. That is your baseline
- Run it again with the Voice Skill active
- The difference between those two outputs is what your Skill is doing

---

## HOW THE SYSTEM FITS TOGETHER

    Your writing samples
           |
    Extraction Prompt  ->  Voice Fingerprint
           |
    Voice Skill Template  ->  Loadable Skill File
           |
    Calibration Test  ->  Confirm it sounds like you

The fingerprint is the translation layer. You are not writing rules from scratch. You are reading your own instincts back to yourself in architectural terms a model can follow.

Nobody else has your samples. Nobody else gets your fingerprint. A voice skill is the one skill in the toolkit that only you can build.

---

*Adapted for non-fiction from the Voice Skill System created for The Nerdy Novelist YouTube channel, Skills Series.*
