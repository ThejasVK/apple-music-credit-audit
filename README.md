# Apple Music Credit Audit

**Apple Music credited a 15th-century Sanskrit hymn to "French Carol, 18th Century." I investigated whether it was one typo or a system problem.**

![Suprabhatam in Apple Music, credited to Bharat Kumar Jain and French Carol, 18th Century](screenshots/suprabhatam-apple-music.jpg)

## The finding

On Dec 10, 2026, Apple Music showed Sri Venkateswara Suprabhatam, sung by M. S. Subbulakshmi, as:

> Written By: Bharat Kumar Jain, French Carol, 18th Century

The Suprabhatam was composed around 1420–1432 CE by Prativadi Bhayankaram Annan (Annangaracharya), a Sri Vaishnava scholar and disciple of Manavala Mamunigal. Its opening verse is older still, taken from Valmiki's Ramayana.

"French Carol, 18th Century" is not a person. It is a description of "Angels We Have Heard on High," a traditional French carol. Somewhere in the metadata pipeline, that description was stored as a writer entity, and it is now credited as the writer of unrelated songs across languages and centuries.

## Verified examples

All re-verified live on Shazam (Apple's catalog) on Dec 10, 2026. Full data in [`data/findings.csv`](data/findings.csv).

| Song | Artist | Credited writer | Correct credit |
|---|---|---|---|
| Sri Venkateswara Suprabhatam | M. S. Subbulakshmi | Bharat Kumar Jain, French Carol, 18th Century | Prativadi Bhayankaram Annan (~1430) |
| Bella ciao (Live à L'Olympia) | Yves Montand | French Carol, 18th Century | Traditional Italian partisan song |
| Silent Night | Danny Gokey & Kari Jobe | French Carol, 18th Century | Franz Gruber (music), Joseph Mohr (lyrics), 1818 |
| La Cucaracha | Katyna Ranieri | French Carol, 18th Century, Lila Downs, Paul Cohen, Wieloszyns | Traditional Mexican folk song |
| Oh Happy Day | The Edwin Hawkins Singers | French Carol, 18th Century, Joel Rocher, Martha E. Haislip | Edwin Hawkins, after Philip Doddridge's hymn |

## Root cause analysis

This is a data bug, not an app bug. The app faithfully displays bad data. Tracing the credit chain:

1. **Label layer — correct.** Saregama, which released the Suprabhatam recording, credits Music: Traditional, Lyrics: Traditional. Gaana lists the same.
2. **Lyrics/publishing layer — where it breaks.** The wrong names do not come from the label. They enter downstream, where lyrics and writer registrations are matched to tracks. A descriptor string became a writer entity; a modern name appears registered against traditional devotional works.
3. **Display layer — no cross-check.** Apple displays the lyrics-layer writer without validating it against the label credit. Apple's own Style Guide says unknown authorship should be Anonymous or Traditional, known authors should be named, and inaccurate credits should be omitted. This example breaks all three rules, and nothing caught it.

Error taxonomy found so far:

- **Descriptor-as-person:** "French Carol, 18th Century" treated as a human writer
- **Modern name on a traditional work:** a contemporary name registered against centuries-old devotional compositions
- **Wrong-work matching:** same title, different song attached
- **Wrong artist page:** recordings appearing under an unrelated artist
- **Label-delivered error:** the label itself sends bad metadata

## How credits get corrected today

- **Expanded credits (View Credits):** delivered by the label/distributor; fixed by metadata redelivery via iTunes Connect or Transporter, up to five business days to reflect.
- **Lyrics and the "Written By" line:** artists/labels request changes in Apple Music for Artists; Musixmatch also distributes lyrics to Apple Music and Shazam, so corrections there can propagate. Listeners can Report a Concern in-app or use Apple's feedback form.
- **Wrong artist page:** Apple Music for Artists support, "Artist Catalog Issues."

A listener has no direct edit path, which is why pattern-level reporting matters more than single-typo reports.

## Proposed fixes

1. **Block descriptor strings from becoming writer entities.** Strings like "French Carol, 18th Century," "Traditional," or "Anonymous" are attributes, not people. Entity resolution should reject them as person records.
2. **Authority list for known traditional authors.** Annangaracharya, Tulsidas, Kabir, Meera, Surdas: known works credit the real author by name, per Apple's own style guide.
3. **Cross-check before display.** Compare the lyrics-layer writer against the label-delivered credit. Flag mismatches for review instead of displaying them.
4. **Confidence threshold.** If the writer match is weak, show nothing. A missing credit is better than a wrong one.
5. **In-context reporting.** A "report wrong credit" action on the lyrics screen, where users actually see the error, feeding a review queue with track ID and screenshot attached.

## Methodology

- Started from a single observed error (screenshot, Dec 10, 2026)
- Searched the catalog for the same credited string to test whether it was isolated or systemic
- Verified each example on the live catalog page, not just search snippets; unverified leads are labeled as such in the data file
- Compared label credits, lyrics-layer credits, and reference sources for correct authorship
- Classified each error by root-cause category before proposing fixes

## About

I'm Thejas Vijaykumar Koiloorkar, a Business & Data Analyst (Stevens M.S. Information Systems) working across business analysis, data, and product. I find problems like this everywhere I look, and I trace them to root cause instead of just reporting symptoms.

- Portfolio: https://thejasvk.github.io/Homerun/
- LinkedIn: https://www.linkedin.com/in/thejasvk

## Disclaimer

Independent investigation based on publicly visible catalog data, Dec 2026. Credit lines may change as corrections are made. No individual is accused of wrongdoing; where a modern name appears on a traditional work, the identity behind the registration is unconfirmed, and the finding is reported as a data pattern, not a claim about a person.
