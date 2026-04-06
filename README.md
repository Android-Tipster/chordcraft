# ChordCraft

> AI-powered songwriting assistant for musicians and composers

**Live:** https://android-tipster.github.io/chordcraft

ChordCraft gives songwriters four AI-powered tools in one clean interface. Bring your own Anthropic API key (stored only in your browser, never sent anywhere).

## Tools

**Chord Analyzer** - Paste any chord progression and get: key and mode, Roman numeral analysis, emotional character, chord-by-chord breakdown, and 3 concrete directions to take the progression.

**Song Builder** - Describe a song concept and receive a complete structural blueprint: section-by-section chord progressions, emotional arc, arrangement notes, dynamic suggestions, and production ideas.

**Lyric Workshop** - Stuck on lyrics? Provide a mood and theme, get back: concrete images and metaphors, multiple angles to approach the section, line options, rhyme pairs, and two full draft passes you can reshape.

**Genre Lab** - Deep-dive into any genre or fusion. Get characteristic chord progressions, scales, rhythm patterns, production techniques, lyrical style, key artists to study, and specific advice for blending genres.

## Setup

1. Get an API key from [console.anthropic.com](https://console.anthropic.com)
2. Open ChordCraft, paste your key into the key field, click Save
3. Use any of the four tools

Your key is stored in `localStorage` and never leaves your browser. All API calls go directly from your browser to Anthropic.

## Stack

- Vanilla HTML/CSS/JavaScript (no build step, no dependencies)
- Anthropic Claude Haiku (fast, cheap: roughly $0.001-0.003 per generation)
- GitHub Pages (static hosting)

## Revenue Path

- Free: unlimited with your own API key
- Future Pro tier: hosted key, no setup required, $6/month
- Annual: $49/year
