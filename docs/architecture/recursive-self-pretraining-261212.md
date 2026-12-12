# Candidate Architecture: Recursive Self-Pretraining

**Status:** Candidate — postulated design, nothing built yet
**Date:** 2026-12-12 (gatherers, cost, and phone sections added later the same day)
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

---

## 1. The pieces

**The gatherers (historian / worker-bee angels).** Upstream of everything: angels that go out and collect everything the principal has ever made or said (Gmail, Facebook messages and posts, Substack, every other platform, AI chat histories from Claude, Grok, ChatGPT and Gemini, local files) and run it all through Porter, so each item is hashed, preserved in Asterisms with provenance, digested, given a sidecar, and assigned a fate. See section 0.

**The seed.** An open-weight model sized for the home cards (today, roughly a 14B model quantized on the 16 GB RTX 5070 Ti, roughly 30B on the 24 GB RX 7900 XTX). It is downloaded, not trained from scratch. A strong candidate is a Qwen-class model that has already had QLoRA passes on the BOBA corpus and core documents (and possibly reinforcement training on personal material), with those adapters merged into the weights before the first cloud cycle. A from-scratch model on a few-thousand-dollar budget would see roughly a hundredth of the tokens current open models were trained on, and better curation has shown several-fold gains, not hundredfold. *(Inferred; the numbers are December 2026 landscape and will age fast.)*

**Continued pretraining.** The seed keeps training on raw text, the same way it was first trained, rather than starting over from random weights. Everything it already knows is inherited. Cloud GPUs can do this once a year or so; the result runs at home.

**The curator.** A large, capable model, usually a frontier or large open model, rented or accessed by API. It works against the real data: the principal's corpus and a general-text pool.

**The core documents.** The Building Our Better Angels core documents serve as the constitution. They generate and grade the example conversations that rebuild the assistant layer each cycle, and they set the rules for any annotation the curator adds.

**The adapter layer.** QLoRA adapters (or whatever replaces them) for fast tracking of current priorities between slow cycles.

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
- Hardware sizes, budgets, costs, phone sizing, and token comparisons are **inferred** from the December 2026 landscape; check before relying on them.
- The gatherer design points in section 0 and the failure modes in section 4 are **suspected**: patterns worth tracking, not yet observed here.
