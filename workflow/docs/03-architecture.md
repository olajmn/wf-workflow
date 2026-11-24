# 03 — Architecture

How the system is put together, and the rules that keep its parts apart. What it does is in `02-product.md`; why it was built this way is in `05-decisions.md`.

<!--
Prompt for the AI: write this file together with the developer, once there are choices to build on; until then, only § 1 and Open decisions.
Ask, one at a time, and write only what the answers and the code give:
1. The principle: how the project answers `global-standards/STELLATA.md`, with its words as headings: what the hall is, what the porticos are, and which side is the front; each part's level, a three, a six or a nine, and relative to what; and the folder each part is in. Before the parts are settled, it says so (`global-standards/FORM.md` § 1).
2. Rules at the boundaries: the rules that keep the parts apart, stated so they can be checked, each naming its folders. Patterns that have held up: the UI decides nothing; one way in, and one module that touches storage; with a model, code owns state and identity and the model only assists, and a role is not a model. Keep only those that apply.
3. Principles: what holds for the whole design, such as start simple.
4. Open decisions: what is not chosen yet, and what it depends on.
Keep this order, so § 1 is the principle (`COLLABORATION.md` and `CONVENTIONS.md` point to it). Intent, not proof: verify against the code when it matters. When written, remove this comment.
-->
