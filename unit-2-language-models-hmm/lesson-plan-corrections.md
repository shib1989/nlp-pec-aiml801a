# NLP Unit 2: lesson-plan corrections used in the decks

Each item: what the plan said, what the deck uses, and why. Checked on 18 Dec 2026.


These are places where the lesson plan's numbers or formulas are wrong or incomplete. The decks use the corrected version and say so in the speaker notes.

1. **Lecture 13, P("I like eat pizza").** The plan uses P(I) = 1/3 as the first factor. With the sentence-start marker, the bigram first factor is P(I | <s>) = 1, so the answer is 0.222, not about 7.3%.
2. **Lecture 13, Add-One (Laplace).** V must be the whole vocabulary size. The plan uses only the 4 listed words {eat, pizza, pasta, sushi}. With V of at least 8, eat→pizza is 2/11 = 0.18 and eat→sushi is 1/11 = 0.09.
3. **Lecture 13, Witten-Bell.** The unseen share is T/(N+T), not T/(Z+T). Each unseen word then gets T / (Z·(N+T)).
4. **Lecture 14, Katz backoff.** The plan shows only the first branch of the rule. Backoff without a discount gives chances that add up to more than 1 (our deck: 1.0 + 0.25 = 1.25). Katz shrinks the seen chances (C*) and shares the saved part with a weight α.
5. **Lecture 15, WSJ perplexities.** Jurafsky & Martin (2nd ed., Ch. 4.4) give unigram 962, bigram 170, trigram 109. The plan lists 74 / 137 / 962.
6. **Title slides.** They read "Shibdas Bhattacharya, Assistant Professor", not "Prof.".


Each change below was made in the decks because the lesson plan's text or numbers were wrong or missing. Numbers were computed with Python (make_visuals_b.py).

1. **L16, example sentence:** the plan's "The cat sat mat" drops "on the". In Penn tags "sat" is VBD, not VB. The decks use a toy sentence instead, "the bus stops" (DT NN VB).
2. **L16 and L19, determiner tag:** the plan writes DET. The Penn Treebank tag is DT.
3. **L17, missing tables:** the plan gives no π, A or B numbers. A small toy HMM was made (3 tags, 6 words, every row adds to 1). Forward on "the bus stops" gives P = 0.098334, which matches the sum of the 4 possible tag paths.
4. **L18, trellis values:** the plan's trellis values (DET .25 → .010 → .002 and so on) come from no stated A/B tables. They were replaced with a trellis computed from the toy HMM. The best path is DT NN VB, with chance 0.07776.
5. **L19, Brill tagger:** the plan lists Brill's rules as hand-written. Brill's tagger learns its rules from tagged text (transformation-based learning, Brill 1995; J&M 2nd ed. 5.6).
6. **L19, accuracy table:** the plan gives rules 95%, HMM 96%, CRF 97%, BERT >97.5%. J&M report about 92% for the most-frequent-tag baseline and about 97% for modern taggers (HMM, CRF, BERT), with humans agreeing about 97%. The decks use those figures.
7. **L19, Jelinek quote:** the quote is shown as "credited to Fred Jelinek, IBM, 1980s", because its exact wording differs between sources.

