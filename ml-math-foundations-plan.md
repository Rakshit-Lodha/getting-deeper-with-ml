# Foundations Restart: Math for LLMs (Interleaved Build Version)

**Goal:** Replace intuition-and-analogy with real mathematical foundations, so you can reconstruct the mechanics of an LLM (not just describe them) and hold up under questioning.

**Why this version:** Pure math with no building doesn't hold your attention — and that's real data, not a flaw. You learn by making things (Maya, the eval harness). So every week pairs the math with a small build. Same depth, same topics, but the math now has a reason to exist because you're constructing something with it. A plan you'll actually do beats a purer plan you'll abandon.

**Design constraint:** Anti-fragile, not intense. This paused once when life got loud. You're now starting a demanding job AND doing weekend MBA classes — so this is deliberately NOT a 4am-daily crunch. The unit of work is a week, not a day. ~4–6 hrs/week: one protected weekend block + one or two short weekday sessions. Miss a week, resume — the arc doesn't break. (The last attempt died from a burst of intensity that wasn't survivable, not from being too slow.)

---

## The setup

- **Environment:** Local Python + Jupyter on your machine. (Quick one-time setup below.)
- **Split:** Even — math practice and building both matter each week.
- **Four layers, all free:**
  - **3Blue1Brown** — watch first. The mental picture.
  - **Khan Academy** — the math exercises. Autograded practice.
  - **The weekly build** — code it yourself in Jupyter. Where it becomes concrete.
  - **Claude (me)** — you summarize back + I check + I supply the LLM connection and help debug the build.
- **Anti-resource-shopping rule:** This is the spine. Don't add Serrano-paid / Imperial / textbooks. Adding resources is feeling productive without doing the hard part.

**One-time setup (do once, ~20 min):**
- Install Python 3 + `pip install numpy matplotlib jupyter`
- `jupyter notebook` to launch; one notebook per week.
- If setup fights you, ping me — don't let it eat a whole session.

---

## Phase 1 — Linear Algebra

**Week 1 — Vectors, span, independence [DONE]**
- 3B1B Ch. 1–2 + our conversations. Khan check: "Vectors and spaces" (linear combinations, span, independence).
- *Build (small, retro):* in NumPy, make two vectors, add them, scale them, plot with matplotlib. Confirm "king − man + woman" style arithmetic visually.
- *LLM connection:* a word embedding is just a vector.

**Week 2 — Matrices as transformations [CURRENT]**
- 3B1B Ch. 3–4 → Khan "Matrix transformations" exercises.
- *Build:* write a function that takes where î and ĵ land (a 2x2 matrix) and transforms any vector by hand (no `np.dot` yet — do the "recipe on new basis" arithmetic yourself). Then check it against NumPy's matrix-vector multiply. Plot a shape before/after transformation.
- *LLM connection:* attention is Q·Kᵀ — matrices multiplied. Know what shape comes out and why.

**Week 3 — Dot products, geometry of similarity**
- 3B1B Ch. 9 → Khan dot-product exercises.
- *Build:* code cosine similarity from scratch. Make ~5 toy word vectors, compute which pairs are most "similar." This is a hand-built mini version of what attention does.
- *LLM connection:* attention scores ARE dot products measuring query–key similarity. The most important intuition in this phase.

**Week 4 — Determinants, rank, eigenvectors/eigenvalues**
- 3B1B Ch. 5–6, 13–14 → Khan determinants + eigen- exercises.
- *Build:* use NumPy to find eigenvectors of a small matrix; visualize how they don't change direction under the transformation. Learn solidly, don't over-grind — lighter relevance to attention.

**End of Phase 1 checkpoint:** On a whiteboard from memory, write the shapes of Q, K, V and explain why Q·Kᵀ produces an attention score matrix.

---

## Phase 2 — Calculus

**Week 5 — Derivatives, the gradient idea**
- 3B1B Essence of Calculus Ch. 1–3 → Khan Differential Calculus (limits, derivatives, rules).
- *Build:* code numerical differentiation (slope of a function via tiny steps). Plot a function and its derivative.
- *LLM connection:* "learns by gradient descent" stops being a slogan.

**Week 6 — Partial derivatives, gradients, gradient descent [LEAN ON CLAUDE]**
- 3B1B Calculus Ch. 4 → Khan multivariable (partial derivatives, gradient).
- *Build:* code gradient descent on a simple function (e.g. minimize x²+y²). Watch the loss drop each step, plot the path downhill. **This is the single most satisfying build in the plan — it's training, in miniature.**
- *Khan gap:* gradient-as-steepest-descent for ML optimization is thin on Khan; lean on me.

**Week 7 — Chain rule and backpropagation**
- 3B1B chain rule → Khan chain rule exercises.
- *Build:* code the chain rule for a 2-function composition and verify against numerical gradient. This is the seed of backprop.
- *LLM connection:* backprop IS the chain rule across layers.

**End of Phase 2 checkpoint:** Explain why the chain rule is needed to train a deep network — what breaks without it.

---

## Phase 3 — Probability & Statistics

**Week 8 — Probability basics, distributions**
- Khan Statistics & Probability (random variables, distributions).
- *Build:* code softmax from scratch — turn a list of scores into a probability distribution. Plot how "temperature" changes the distribution's shape.
- *LLM connection:* the model's final layer is a distribution over the vocabulary; temperature/top-p operate on it.

**Week 9 — Expectation, variance, loss as measurement**
- Khan expected value / variance.
- *Build:* code cross-entropy loss. Feed it a confident-correct vs confident-wrong prediction, watch the loss respond.
- *LLM connection:* cross-entropy measures the model's surprise at the true next token.

**Week 10 — Maximum likelihood, the statistical view [LEAN ON CLAUDE]**
- Khan (partial) + me for gaps.
- *Build:* tie it together — a tiny script that predicts the next character from toy data by maximizing likelihood. The seed of a language model.
- *LLM connection:* training an LLM is MLE over text. Linear algebra moves the data, calculus optimizes, probability defines "good."

---

## The bridge (already earned by here)

- **Karpathy's `minbpe`** — BPE tokenizer from scratch.
- **Karpathy's "Let's build GPT" / nanoGPT** — single-head attention by hand. Every weekly build above (matrix transform, cosine similarity, gradient descent, chain rule, softmax, cross-entropy) shows up here, assembled into a working transformer you write yourself.

---

## Rules to keep this alive

- **Protect one weekend block** the way you protect pull day. Around MBA classes, this is the keystone — guard it.
- **NOT a 4am daily crunch.** You have a new job + weekend MBA. Humane pace is the design, not a compromise. Intensity is what killed it last time.
- **A missed week is not a failed plan.** Resume at the same spot. Failure = skipped week → skipped month → quiet abandonment. Defense = resuming, not perfection.
- **The build is the fuel; the math is the point.** Do both, but if a week gets loud, do the Khan exercises + a shrunk build rather than skipping to keep momentum.
- **Keep the summarize-back loop.** It's how Weeks 1–2 actually landed. Every week: explain it back to me, I find the gap.
