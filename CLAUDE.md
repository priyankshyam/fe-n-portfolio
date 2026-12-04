# House rules for Claude Code

- Never invent a number. If a value is not reported in the paper, leave it blank and say "not reported".
- Every extracted value carries its DOI, an evidence quote from the paper, and a confidence level.
- Units: magnetization in emu/g and coercivity in kOe, with SI in brackets (A m2/kg, kA/m). Temperatures in °C.
- Never use em dashes in any text, page or commit message.
- Palette: white ground, iron ink #161a20, magnet red #d7262e, magnet blue #1f5fd1, steel grey #56606c; dark background #0d1117. Type: Archivo 800 for headings, Inter for text.
- The site is plain HTML, CSS and JavaScript in `docs/`. No build step, no server.
- Never read, copy or commit anything from `private/`. Unpublished lab data stays on the owner's machine.
- Propose a plan before writing code. Keep each pull request to one feature.

## Site style

- Every page links `docs/style.css` and loads Archivo 800 and Inter from Google Fonts. Put shared styles there, not inline.
- Light theme by default; dark theme follows the visitor's system setting using the dark background above.
- Voice: first person, plain and short. Explain the science for a curious non-specialist, without hype.
- Name the phase α″-Fe16N2 (alpha double prime, U+2033). In HTML write `<span class="chem">α″-Fe<sub>16</sub>N<sub>2</sub></span>` so it never breaks across lines.
- Never invent personal details (bio, affiliation, links). Leave a visible placeholder and a `TODO(Priyank)` comment instead.
- Every page works on a phone and respects `prefers-reduced-motion`.
- Pages that are not built yet get a short "Coming soon" stub so links never 404.
