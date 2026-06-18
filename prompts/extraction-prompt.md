# Part 1: The Extraction Prompt

Open a fresh Claude chat with no Skills or Projects loaded. Paste the prompt below, then paste your writing samples immediately after.

**Sample requirements:**

- Minimum 2,000 words (3,000 to 5,000 is ideal)
- Use finished or near-finished pieces, not outlines, notes-to-self, or drafts someone else heavily edited
- Grab variety within one format: for a blog voice, pull an explainer, an opinion piece, and a personal reflection. For docs, pull a how-to, a reference page, and a troubleshooting section
- The more these read like you on a good day, the sharper the fingerprint

---

```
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
```

---

After Claude returns the fingerprint, follow up with this:

> "Now write a Voice Skill file using this fingerprint. The Skill should encode all the rules above in the instruction section, and include a short passage from the samples as the example anchor."

Claude will generate a complete, loadable Skill file. The blank version of that file lives in [`../templates/voice-skill-template.md`](../templates/voice-skill-template.md) if you would rather fill it in by hand.
