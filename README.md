# The Writing Voice System (Non-Fiction)

A three-part system for capturing your own non-fiction writing voice and loading it back into Claude as a reusable Skill. Built for the writing people actually do day to day: blog posts and essays, reviews, journal and field notes, technical documentation, and critique.

This is a non-fiction adaptation of the Voice Skill System created for *The Nerdy Novelist*, which was built around fiction. The fiction levers (point of view, dialogue, scene description) have been replaced by the ones that actually shape a non-fiction voice: stance, argument, concreteness, structure, and tone.

## Why this exists

Most "write in my style" prompts produce a vague impression at best. The fix is to stop describing your voice in adjectives ("clear," "punchy") and start describing it in architecture: sentence rhythm, how you hedge, where your thesis lands, how you open and close. This system extracts that architecture from your own samples, encodes it as a loadable Skill, and gives you a neutral test to confirm it worked.

You are not writing rules from scratch. You are reading your own instincts back to yourself in terms a model can follow.

## How it works

```
Your writing samples
       |
Extraction Prompt  ->  Voice Fingerprint
       |
Voice Skill Template  ->  Loadable Skill File
       |
Calibration Test  ->  Confirm it sounds like you
```

1. **Extract.** Paste your samples into the [extraction prompt](prompts/extraction-prompt.md). Claude returns a Voice Fingerprint, an architectural breakdown of how you write.
2. **Encode.** Drop the fingerprint into the [skill template](templates/voice-skill-template.md) and save it as a Skill.
3. **Calibrate.** Run a neutral prompt from the [calibration prompts](examples/calibration-prompts.md) to confirm the output sounds like you.

## Quick start

1. Open a fresh Claude chat with no Skills or Projects loaded.
2. Copy [`prompts/extraction-prompt.md`](prompts/extraction-prompt.md), paste it, then paste 2,000 or more words of your finished writing below it.
3. When Claude returns the fingerprint, ask it to write the Skill file, or fill in [`templates/voice-skill-template.md`](templates/voice-skill-template.md) by hand.
4. Load the Skill, then run one prompt from [`examples/calibration-prompts.md`](examples/calibration-prompts.md) to test it.

The full walkthrough, including sample requirements and the genre tuning guide, lives in [`docs/the-writing-voice-system.md`](docs/the-writing-voice-system.md).

## Tune by genre

Not every dimension matters equally across formats. Build one fingerprint per format rather than one universal one. A release note and a personal essay should not sound the same, even from the same writer.

- **Blog and essays:** stance, argument, structure, signature openings and closings
- **Reviews:** stance and verdict, concreteness, tone
- **Journal and notes:** stance, tone, sentence rhythm (argument matters far less)
- **Technical docs:** structure and formatting, vocabulary and jargon level, concreteness
- **Critique:** argument and evidence, stance, how praise and criticism are handled

## Repo layout

```
writing-voice-system/
├── README.md                          this file
├── LICENSE
├── docs/
│   └── the-writing-voice-system.md    the full system, start here
├── prompts/
│   └── extraction-prompt.md           Part 1, paste-ready
├── templates/
│   └── voice-skill-template.md        Part 2, blank fillable Skill
└── examples/
    └── calibration-prompts.md         Part 3, neutral test prompts
```

## Credit

Adapted for non-fiction from the Voice Skill System created for *The Nerdy Novelist* YouTube channel, Skills Series.

## License

MIT. See [LICENSE](LICENSE).
