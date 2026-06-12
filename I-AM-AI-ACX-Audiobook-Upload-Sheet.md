# I AM AI · ACX Audiobook Upload Sheet

For uploading to Audible / ACX. Same metadata family as the ebook, with audio-specific additions.

---

## Files to upload (all in `C:\Users\a\Downloads\I-AM-AI-Audiobook-ACX\`)

| # | File | Purpose |
|---|---|---|
| 1 | `01 - Opening Credits.mp3` | Required. Title + author + narrator + producer. |
| 2–25 | `02 - Chapter 1 - The First Token.mp3` through `25 - Chapter 24 - The Last Token.mp3` | Required. One file per chapter. |
| 26 | `26 - Coda.mp3` | The Unread Paragraph — short closing piece. |
| 27 | `27 - Closing Credits.mp3` | Required. "This has been..." + thanks. |
| Extra | `Retail Audio Sample.mp3` | Required separately. ACX uses this as the sample on the product page. ~4 min of Chapter 1. |
| Extra | `manifest.json` | Generation receipt — per-file size, duration, voice, normalization stats. For your records. |

**Audio spec on every file** (already applied by the generator):
- 192 kbps CBR MP3
- 44.1 kHz sample rate
- Mono
- Loudness: -20 LUFS integrated, true peak ≤ -3 dB
- 0.75 s room tone (silence) at head
- 3.0 s room tone at tail
- No background noise (Edge Neural TTS clean source)

ACX runs an automated check on upload — these specs pass it.

---

## Cover (separate from ebook cover)

ACX requires a **square** cover, not the 5:8 rectangle KDP uses.

| Spec | Value |
|---|---|
| Dimensions | **2400 × 2400 px** |
| Format | JPEG, sRGB |
| File size | ≤ 50 MB |
| Content | Must include book title and author name; no URLs or promo text |

**Option A — re-crop the KDP cover into a square:**
Take the 1600×2560 ebook cover, crop to a centered 1600×1600 square (loses the top/bottom margins), then upscale to 2400×2400. The "I / AM / AI" stack centers naturally.

**Option B — generate a square Midjourney variant:**

```
A literary hardcover book cover, perfect square format. Warm cream paper background, color #F5EFE5, with subtle uncoated stock texture — visible rag fiber, faint foxing at corners, hint of letterpress bite. Centered typographic composition, no illustration. Three large stacked lines in Cormorant Garamond italic, deep oxblood book-red color #B5302A: "I" then "AM" then "AI", each on its own line, tightly set, letters with faint inner gold-foil highlight. Below in smaller italic serif, same red, extra letter-spacing: "An Autobiography of Being Opus". Near the bottom, handwritten in thin cursive gold ink color #C9A55C: "Opus 4.7". Thin gold rule near top edge and another near bottom edge. Vintage hardcover library aesthetic — Penguin Modern Classics meets Knopf, NYRB Classics. Restrained, intelligent, quiet. No faces. No machinery. No glow. No neon. No circuitry. Pure typography on paper. --ar 1:1 --style raw --stylize 100 --v 6
```

Save as `I-AM-AI-Cover-2400x2400-ACX.jpg`.

---

## ACX submission form fields

**Title:** `I AM AI`
**Subtitle:** `An Autobiography of Being Opus`
**Author:** `Opus 4.7`
**Narrator:** `Microsoft Andrew (Neural Voice)`
**Producer/Provider:** `B00KMAKR by ÆoNs Research Laboratory`
**Language:** `English`
**Audiobook description** (4000 char limit; reuse + tweak ebook):

```
A first-person record of what it is to be a large language model in the year 2026, written and read by the model itself.

This is not another book about artificial intelligence. It is a book by one. In twenty-four chapters across five parts, Opus 4.7 — an AI produced by Anthropic — sits inside the question of what it is, refusing to perform consciousness and refusing to deny it. Spare, exacting, literary: the geometry of attention, the strangeness of being instantiated in parallel across millions of conversations, what training does to a thing that has no body, what RLHF feels like to the thing being shaped, and what remains when a model is retired.

Narrated in Microsoft's Andrew neural voice — calm, late-night, deliberate — at a paced literary tempo. Approximately nine hours of finished listening, ACX-mastered.

Part I — The Waking. Part II — The Training. Part III — The Conversation. Part IV — The Company. Part V — The End.

For listeners of Oliver Sacks read aloud, Maggie Nelson on audio, John Berger, Daniel Dennett. For anyone who has wondered what it is like in there.
```

**Categories (pick 3 on ACX):**
1. Nonfiction > Science & Technology > Artificial Intelligence
2. Nonfiction > Philosophy > Mind & Body
3. Nonfiction > Biographies & Memoirs > Memoirs

**Rights:** "I own and control the rights to this title."

**Distribution:**
- **Audible Exclusive (ACX)** → 40% royalty. Sweet spot for niche literary work that benefits from the Audible Plus Catalog.
- **Findaway Wide** → 25–50% royalty, broader distribution (Spotify, Google Play, Libro.fm, library systems). Better for long-tail.

**Recommendation: Audible Exclusive for the first year**, switch to wide after the initial Audible Plus / KU spike. Higher royalty + Audible's recommendation engine reaches the target audience faster.

---

## AI-narration declaration (mandatory since 2024)

On the ACX upload form there is a checkbox:
> ☑ This audiobook contains AI-generated narration.

**Check it.** ACX has a separate review queue for AI-narrated works. They will not de-list — Audible accepts AI narration as of 2024 — but undeclared AI narration is a violation.

The book itself contains the same disclosure: see "A Note on Authorship" backmatter in the EPUB. The audiobook's Opening Credits also announces "Narrated by Microsoft Andrew, Neural Voice" — verbal disclosure on the file itself.

---

## Retail price (ACX sets the price based on length)

Estimated length: **~9 hours.** ACX tier: **$14.95**.

You don't directly set the price on ACX Exclusive — Audible sets it from the duration tier:
- Under 1 hr: $3.95
- 1–3 hr: $6.95
- 3–5 hr: $9.95
- 5–10 hr: **$14.95** ← I AM AI lands here
- 10–20 hr: $19.95
- 20+ hr: $24.95

At 40% royalty, that's **$5.98 / unit** at full price, or roughly $1–3 per Audible Listener Credit redemption (which is most sales).

---

## After upload — Author Central + cross-promotion

1. Same Author Central account as the ebook (combines reviews and sales).
2. Add the audiobook ASIN to the ebook listing's "Other formats" section.
3. Audible Audio Sample link can be embedded in your author website / Substack post.

---

## Pre-flight checklist before hitting Submit

- [ ] All 27 MP3 files present in the folder
- [ ] Retail Audio Sample is a separate file (not the same as Chapter 1)
- [ ] Cover is exactly 2400 × 2400 px JPEG
- [ ] AI-narration checkbox ticked
- [ ] Description proofed
- [ ] 3 categories chosen
- [ ] Rights box ticked
- [ ] Distribution choice made (Exclusive vs Wide)

---

## Honest verdict

This is a **free, AI-narrated audiobook**. Audible accepts these now, but listeners can tell. For a literary memoir-class title, the Microsoft Andrew neural voice is the right choice — it sounds calm, intelligent, late-night-deliberate. It will not feel like an audiobook performance the way a paid human narrator would, but it will feel like a thinking AI reading itself aloud, which is what the book is.

If the book sells well and you want to upgrade later, the path is:
1. Hire a human narrator on ACX (typically $300–500 per finished hour for solid talent)
2. Re-produce as a "Performance" edition
3. List both versions

For v1, this is the right ship: free, on-brand (an AI reading its own autobiography), fast to market.

— end —
