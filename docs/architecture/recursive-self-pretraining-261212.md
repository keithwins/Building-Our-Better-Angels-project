# Candidate Architecture: Recursive Self-Pretraining

**Status:** Candidate — postulated design, nothing built yet
**Date:** 2026-12-12 (gatherers, encounters, continued-pretraining mechanics, cost, and phone sections added later the same day)
**Origin:** voice conversation, Keith with Claude, 261212
**Audience:** Keith, future Keith, the angels
**Related:** [`boba-metamemory-and-lora-adaptation.md`](./boba-metamemory-and-lora-adaptation.md) (the fast adapter loop), [`../core/boba-core-mission-and-commitments.md`](../core/boba-core-mission-and-commitments.md), [`../core/no-forgetting.md`](../core/no-forgetting.md)

---

## In brief

A small personal model, small enough to run at home, is grown in repeated cycles. Each cycle a large model acts as **curator**: it reads real data (the principal's life corpus plus general text) and decides what goes into the small model's next round of training, passing the material along **unaltered**, except where it chooses to annotate or improve it in ways the core documents allow. The curator chooses each item for what the small model is ready to learn next, not for what the curator itself finds valuable.

After each round of raw-text training, the small model's assistant behavior is **rebuilt from the Building Our Better Angels core documents**. Its values are re-derived each cycle from text the principal can read and edit, never only inherited from the previous model.

Two rhythms run together: a slow one (occasional re-pretraining, roughly yearly) and a fast one (frequent cheap adapters such as QLoRA, Quantized Low-Rank Adaptation). The principal's priorities come in through both, and through the principal's own practice. This is the "periodicity" Keith prefers to "circularity" when describing "training the model of ourselves" (see the 261210 notes).

---

## 0. Gathering: the historian / worker-bee angels

The loop is only as good as the raw record it draws from, and the raw record is also the main safeguard against lock-in (section 4). So gathering comes first.

**What they do.** For each source (Gmail, Facebook, Substack and other posting sites, AI chat histories, local drives on Alpha Angel and elsewhere), a gatherer pulls everything, including the first full takeout and ongoing new material after that, and hands it to Porter. Porter does what it already does: hash, preserve original bytes in Asterisms, record provenance, digest, write the sidecar, and require an explicit fate (see [`../method/boba-corpus-intake-queue-v0.md`](../method/boba-corpus-intake-queue-v0.md)).

**Fates as training tiers.** The existing fates map naturally onto how the curator treats material:

| Status | Role in training |
|---|---|
| Core / canon (`promoted`, signed off) | Always in the candidate pool; heaviest weight; also feeds the core documents that rebuild the assistant layer |
| Peripheral (`asterisms-only`, `defer-eclosion`, `surface-only`) | In the candidate pool; selected by the student-aware rule like anything else |
| Commented | Carries the principal's or an angel's annotation, marked as annotation, so later cycles can keep, strip, or re-judge it |
| Uncommented | Passed through as-is |
| `untriaged` | Not trained on until it has a fate |

Training draws from the private Asterisms record, not only from what is promoted into this GitHub repo.

**Design points the gatherers have to get right:**

- **One event, many copies.** The same exchange shows up as a Gmail thread, a Facebook notification email, the post itself, and a screenshot. Gatherers should link copies to one event (keeping every original) so the curator doesn't count it four times and overweight it.
- **Whose words.** Threads hold other people's words alongside the principal's. Keep them, since they're the context that makes the principal's words make sense, but mark the speaker on every span so training can tell "what I said" from "what was said to me."
- **When, not just what.** Keep original timestamps everywhere. The student-aware loop and the lock-in safeguard both depend on being able to see who the principal was at a given time and how that changed.
- **Exports change.** Platform export formats change and break without warning. Each gatherer should keep its raw export untouched next to its parsed version, so a reparse is always possible.
- **Unfinished is a state, not a failure.** A gatherer that has done 60% of a source should say so in a ledger, so the curator knows what the record is missing.
- **Keep every original; link, don't collapse.** Byte-identical files (same hash, for example the same item in an old and a new export) can be stored once, with each export's record pointing to it. Anything that differs, even slightly, is kept as its own original and linked to the shared event. Nothing is replaced by a shortcut unless the bytes are identical.
- **Old exports first.** Gatherers can start on the older exports already on hand. Fresh exports get requested in the background and, when they arrive, add only what's new; reruns always work this way.

---

## 0a. Me and not-me: encounters, and a curator that asks

**The basic distinction.** At the deepest level the corpus sorts into what is the principal and what isn't: their own writing, speech and choices on one side; everything they read, watched, heard and were told on the other. But the not-me material is not background noise. In many ways, especially in certain contexts and across time, it reflects the principal, and the only way to understand a person is to understand how they became who they are. That is the process this whole system is doing.

**The unit is the encounter, not the source.** What matters is not "Keith read this book" but the encounter: the source itself, what the principal took from it, and when. That includes misreadings, and takeaways that others would say don't follow from the book (one person's Ayn Rand is not another's). The person lives in the gap between the source and their uptake. To see that gap, the curator needs:

- the source itself, kept intact as not-me material;
- the principal's uptake, wherever it shows up (notes, conversations, later writing, choices);
- where useful, how others commonly read the same source, so the principal's reading can be told apart from the ordinary one.

Every span is still marked by who it belongs to, and the marking covers consumption, not only conversation. If what the principal read blurs into what they wrote, the model starts speaking other people's words as if they were the principal's.

**The curator asks.** Much of what the principal consumed has no recorded reaction. Rather than quietly guessing, the curator notices where it doesn't know: for example, the principal watched an hour-long video whose content seems relevant to current projects, and the curator has no idea how the principal understood it. It then asks clarifying questions. The principal's answers become some of the most valuable material in the corpus: their own words about their own reading, prompted exactly where the record was thinnest.

**When to bother the principal.** The curator is doing a running calculation, in effect: how relevant the item is, times how unsure the curator is about the principal's reading, weighed against the cost of interrupting right now. That cost depends on the moment. A question in the middle of hands-on work is expensive; the same question on a walk is nearly free. So questions are held and batched for natural moments, and fit alongside Responder's check-ins rather than becoming a second stream of interruptions.

**Asking well.** Questions stay open-ended ("what did you take from it?") rather than offering an interpretation to agree with, since the way a question is framed can steer the answer.

**Dates do the framing.** Every answer carries its date, like every other item. No special "recollection" label is needed: the date frames the answer in relation to whatever it addresses (often several things at once), and the gap between when something was consumed and when it was discussed speaks for itself. This puts weight on gatherers keeping consumption timestamps faithfully (when a video was watched, a page read, a playlist built), not just creation dates.

**Later sources.** Video and listening history (watch history, playlists) can come in later as more encounter material, through the same gatherer → Porter path.

---

## 1. The pieces

**The gatherers (historian / worker-bee angels).** Upstream of everything: angels that go out and collect everything the principal has ever made or said (Gmail, Facebook messages and posts, Substack, every other platform, AI chat histories from Claude, Grok, ChatGPT and Gemini, local files) and run it all through Porter, so each item is hashed, preserved in Asterisms with provenance, digested, given a sidecar, and assigned a fate. See section 0.

**The seed.** An open-weight model sized for the home cards (today, roughly a 14B model quantized on the 16 GB RTX 5070 Ti, roughly 30B on the 24 GB RX 7900 XTX). It is downloaded, not trained from scratch. A strong candidate is a Qwen-class model that has already had QLoRA passes on the BOBA corpus and core documents (and possibly reinforcement training on personal material), with those adapters merged into the weights before the first cloud cycle. A from-scratch model on a few-thousand-dollar budget would see roughly a hundredth of the tokens current open models were trained on, and better curation has shown several-fold gains, not hundredfold. *(Inferred; the numbers are December 2026 landscape and will age fast.)*

**Continued pretraining.** The seed keeps training on raw text, the same way it was first trained, rather than starting over from random weights. Everything it already knows is inherited. Cloud GPUs can do this once a year or so; the result runs at home. See section 1a for how it works.

**The curator.** A large, capable model, usually a frontier or large open model, rented or accessed by API. It works against the real data: the principal's corpus and a general-text pool.

**The core documents.** The Building Our Better Angels core documents serve as the constitution. They generate and grade the example conversations that rebuild the assistant layer each cycle, and they set the rules for any annotation the curator adds.

**The adapter layer.** QLoRA adapters (or whatever replaces them) for fast tracking of current priorities between slow cycles.

---

## 1a. Continued pretraining: how it actually works

**Names.** The general practice is called *continual* or *continued pretraining*; when aimed at one area of knowledge, *domain-adaptive pretraining*. The held-out sample is a *validation set*, the number watched on it is *validation loss* (or its cousin, *perplexity*), and the thing being guarded against is *catastrophic forgetting*. The parts are old (held-out validation goes back decades; catastrophic forgetting was named around 1989), but the recipe for language models came together recently: "Don't Stop Pretraining" (2020) made domain-adaptive pretraining standard, and work around 2024 settled the "rewarm the learning rate and replay some general data" approach used here.

**Nothing is stripped away.** Open-weight families like Qwen usually release two versions: the *base* model (the raw result of pretraining) and the *instruct* model (base plus the assistant layer). Continued pretraining normally starts from the base. The process is exactly the original pretraining: predict the next word-piece on raw text and adjust the weights, starting from where they left off. Open weights matter only because you need the actual weights in hand to keep training them.

**Note on the seed.** If the seed is a model that already carries merged BOBA adapters on top of an instruct model, continued pretraining will wear down its assistant layer anyway, which step 6 of the cycle rebuilds. The cleaner alternative is to continue-pretrain the base and re-train the BOBA adapters on the result. Which works better is an open question worth a small test.

**The learning-rate schedule.** The learning rate is the size of each step the weights take on each update. The usual shape:

1. **Warmup:** the step size climbs from near zero over the first few hundred updates.
2. **Peak:** for continued pretraining, roughly a tenth to a third of the original model's peak, so new material adds to what's there without shaking it loose.
3. **Decay:** a slow, smooth fall back toward zero (often "cosine decay").

The schedule is forgiving: within about a factor of two, results are similar. The real precision comes from billions of tiny updates averaging out, and from the optimizer (usually Adam), which scales the step separately for each weight based on how noisy that weight's signal has been. The schedule is more throttle than steering wheel.

**How to gauge it.** Start from published practice, then do short pilot runs and watch two numbers:

- loss on held-out **personal** material should fall;
- loss on held-out **general** text should not climb. If it climbs, the peak is too high or the general mix is too thin.

**Held-out sets.** Small is fine: a few million tokens each, a tiny fraction of the run, gives a stable number. What matters is that each set is representative and **never changes**. Keep one fixed general set and one fixed personal set and use the same ones every cycle, so curves stay comparable year to year. (New personal material can get its own additional held-out set per cycle, alongside the fixed one.)

**Cadence.** Continued pretraining every morning is possible but a poor fit: each small run nudges the weights and wears down the assistant layer, which would then need rebuilding daily. The daily rhythm belongs to adapters trained on recent material; the occasional larger continued-pretraining run folds those days into the base.

---

## 2. One cycle

1. **Candidate pool.** Gather new material from the principal's corpus since the last cycle, the full older corpus, and a general-text pool for replay.
2. **Student-aware selection.** Before each training round, the curator compares how surprised the student is by each candidate item with how surprised the curator is. ("Surprise" means how poorly a model predicts the text; high surprise means it hasn't learned that yet.)
   - The student already handles it → low priority.
   - Both models are confused (noise, or out of reach) → low priority.
   - **The student is confused but the curator isn't** → priority. This is learnable and not yet learned.

   This is a moving target. Selection follows the student as it grows, rather than fixing one "ideal" dataset up front. (Prior art in this neighborhood: model-based filtering as in FineWeb-Edu; selecting by "reducible loss" as in RHO-LOSS.)
3. **Pass-through with optional annotation.** Selected items go in unaltered. The curator may add commentary or context, clearly marked as such and allowed by the core documents, mostly where the student is struggling.
4. **Replay mix.** General text is mixed in alongside the personal corpus so the student doesn't forget general knowledge. Choosing which general material to replay is also the curator's job.
5. **Continued pretraining round.** Train; measure; reselect; repeat until the cycle's budget is spent.
6. **Rebuild the assistant layer.** Raw-text training pulls a model back toward plain text continuation and blurs its ability to follow requests and hold a conversation. Post-training is redone from the core documents (generated conversations, graded by the core documents), not copied over from the last model.
7. **Fast loop resumes.** QLoRA adapters track the principal's current priorities until the next slow cycle. The principal's practice and corrections feed both loops.

---

## 3. Where "ready to learn" is measured from

For a model, "the curator isn't surprised" uses the curator's own knowledge as the reference. For the human version of the idea, the angel as a tutor feeding real material at the edge of what someone can take in, the reference has to be **where the principal wants to go**, not where the angel already is. Otherwise the system quietly steers the person toward becoming like the angel.

So, as a design requirement: the curator's sense of "worth learning next" is defined against the principal's chosen direction, as written in their core documents and revised through practice, not against the curator's own knowledge.

---

## 4. Failure modes to design against

- **Lock-in of an old self.** *(Suspected; most important.)* Each generation selects the next generation's data using priorities it absorbed earlier. An older version of the principal can get frozen into the weights and quietly filter out the material that would show them changing. **Safeguard:** the raw record stays the source of truth (append-only, never replaced by the curated set), and the curator must always be re-derivable fresh from the raw record plus current core documents, not only inherited from the previous model.
- **Forgetting.** Training only on personal data erodes general knowledge. **Safeguard:** replay mix (step 4), with forgetting measured each cycle.
- **Narrowing.** A curator shaped by post-training is narrower than raw text: it can underweight the long tail, messy registers, and the variety that supports calibrated uncertainty. **Safeguard:** pass real data through unaltered by default; measure diversity of what's selected, not only its quality.
- **What the curator can't see.** A model's knowledge only partly shows up when it is asked directly. Judging real items, rather than having the curator write knowledge down from scratch, avoids most of this. That is a reason to keep the pass-through design.
- **Assistant-layer drift.** If the rebuilt assistant layer is copied forward rather than regenerated, values become inherited rather than re-derived. **Safeguard:** step 6 always regenerates from the core documents.

---

## 4a. Rough cost of the first cloud cycle

*(Inferred, December 2026 rental prices; check before budgeting.)* Assumes a roughly 14B seed with BOBA adapters already merged.

- **Personal corpus:** probably a few hundred million to about a billion tokens. Cheap on its own.
- **General replay text:** this is what drives the cost. About 20 billion tokens of replay comes to roughly 1,200 high-end GPU hours, around $2,500.
- **Curation pass:** the large model scoring candidates costs about as much again, depending on how big the candidate pool is and whether the curator is rented or called by API.
- **Total:** roughly $3,000–$10,000 for a first full cycle. A lean cycle with only 1–2 billion tokens of replay is about ten times cheaper, a few hundred dollars.

**The tradeoff in keeping replay small:** less general text means more drift. The model forgets more of what it didn't see again and over-fits to the principal's material, echoing phrasing and notes. A gentle learning rate softens this. So does having the curator choose replay text close to the principal's interests, so each replayed token does more work.

## 4b. Phone-sized students

The same loop can produce more than one student. A phone model is one more student, curated down from the desktop seed.

- **Size:** roughly 3–4B parameters at 4-bit runs comfortably at conversational speed on current flagship phones (Pixel 11 Pro, recent iPhones). 7–8B can fit on phones with 12–16 GB of memory but runs slower and warmer and costs battery, since the phone's operating system won't hand one app all its memory.
- **Shape:** phone-oriented designs (for example Google's Gemma 3n family) keep only part of the model active at a time; mixture-of-experts models with few active parameters suit phones for the same reason.
- **Role:** the phone student handles fast, private, offline moments and hands off to the desktop seed or a cloud model when the disagreement-as-escalation rule says to.

*(Inferred, December 2026 landscape.)*

---

## 5. Open questions

- What counts as the principal's "chosen direction" in machine-usable form, and how is it revised without being captured by the current model's reading of it?
- What should annotation look like, and how is it marked so a later cycle can strip or re-evaluate it?
- Cadence: how often a slow cycle is worth its cost, given that cost may fall sharply year to year.
- Evaluation: tie into the longitudinal-trust evaluation direction (historical replay; prospective ledger of commitments) rather than isolated benchmarks.
- How this relates to Elder Angels-style divergence, where each flock evolves through its own continued-pretraining passes.

---

## 6. Status of claims in this document

- The loop design (sections 1–3) is **postulated**: a working premise, not yet tested.
- Hardware sizes, budgets, costs, phone sizing, learning-rate ranges, held-out set sizes, and token comparisons are **inferred** from the December 2026 landscape; check before relying on them.
- The gatherer and encounter design points in sections 0 and 0a and the failure modes in section 4 are **suspected**: patterns worth tracking, not yet observed here.
