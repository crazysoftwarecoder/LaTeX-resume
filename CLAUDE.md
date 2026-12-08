# Resume Project Conventions

## US resume (AshwanthFernando-US.tex)
- The US resume must always be exactly 2 pages. Every edit (new job, new line, header change) must end with a 2-page PDF; if it goes over, tighten wording until it fits.
- Act as an expert hiring manager and L7 engineer with deep experience at SF and NY tech companies. Apply that judgment (what distinguishes a genuinely strong resume from an AI-generated-sounding one) to all advice and edits on the US resume.

## All resumes (US, Australia, and any new versions) - VERY IMPORTANT
- Never use em dashes (`—`, `---`, or `--` used as punctuation) in resume content. Use commas, colons, semicolons, parentheses, or separate sentences instead.
- Never use words/phrases commonly flagged as AI-generated writing, e.g.: "spanning", "leveraging", "seamless", "robust", "cutting-edge", "spearheaded", "delve", "landscape", "utilize", "empower", "streamline", "foster", "holistic", "synergy", "elevate", "unlock", "drive/driving impact", "passionate", "results-driven", "meticulous", "comprehensive", "innovative", "state-of-the-art", "best-in-class", "not just X but Y" constructions, and rule-of-three triplet phrasings.

## Page layout (all resumes) - VERY IMPORTANT
- Nothing may split across a page break: not a bullet, not a job, not a client block under Tentacle Software. The only allowed breaks are between whole jobs, or between whole client blocks inside the Tentacle Software umbrella entry.
- How it is enforced:
  - The preamble sets `\interlinepenalty`, `\clubpenalty` and `\widowpenalty` to 10000, so no paragraph or bullet breaks mid-text.
  - `twocolentry` takes an optional keep-together height in lines, `\begin{twocolentry}[N]{dates}`, which runs `\needspace{N\baselineskip}`. N must cover the whole job (header, description and all bullets).
  - Each `Client:` line is preceded by `\needspace{N\baselineskip}` sized to that client block.
  - When adding or lengthening an entry, set or update its N.
- Verify visually after every build: render with `pdftoppm -r 75 -png file.pdf out`, then look at every page and confirm that nothing is split. Text extraction alone is not enough. Do this before telling the user the work is done.
- The US resume must stay at 2 pages, and the Australia resume at 4. If keeping blocks whole pushes a resume over, tighten wording (fix one- or two-word trailing lines first) rather than loosening the guards.
- `AshwanthFernando-Global.pdf` is a copy of the US PDF; refresh it (`cp AshwanthFernando-US.pdf AshwanthFernando-Global.pdf`) after rebuilding the US resume.

## Private context
- Job-application workflow and stored answers live in `CLAUDE.local.md` (gitignored, never commit). The application log is `applications.md` (gitignored). This repo is public on GitHub.
