# NLP Unit 4: lesson-plan corrections used in the decks

Each item: what the plan said, what the deck uses, and why. Checked on 18 Dec 2026.


Every number below was recomputed in Python. Tree facts follow WordNet 3.0 as NLTK reports it.

| Lecture | Lesson plan says | Corrected to | Why |
|---|---|---|---|
| L29 | Homograph test: "can they be replaced without changing pronunciation" | Two questions: same spelling? (homograph) same sound? (homophone) | Homographs can differ in sound (lead/lead, tear/tear), so the plan's test is unclear. |
| L30 | lift / elevator is an absolute synonym | Taught as near-absolute | The pair differs by region (Indian/British vs American English), so it is not perfect in every context. |
| L30 | wheel is a meronym of car | Slide uses engine, door, window, horn; notes say wheel is a part of "wheeled vehicle" | In WordNet 3.0, wheel is listed as a part one level above car. |
| L31 | sim(dog, cat) ≈ 0.82 | Values given per measure: path 0.2, Wu-Palmer 0.857, Leacock-Chodorow 2.03 | The plan names no measure for 0.82. |
| L31 | LCS of dog and cat is mammal; Wu-Palmer = 0.87 | LCS is carnivore (depth 12); Wu-Palmer = 2 × 12 ÷ (14 + 14) = 0.857 | WordNet 3.0: dog → canine → carnivore; cat → feline → carnivore. |
| L31 | LCH(car, automobile): path 1, −log(2/34) … = 3.53 | Same synset, so 0 steps (len = 1); D = 19; −ln(1/38) = 3.64 | car and automobile are in one synset; WordNet 3.0 noun depth is 19. |
| L31 | Resnik example without counts | Made-up class counts, N = 10,000: IC(carnivore) = 5.06 bits, IC(canine) = 6.38 bits | Stated on the slide as a toy corpus. |
| L32 | Co-occurrence table with counts that cannot be traced to J&M | Replaced with a 7-sentence class corpus (ilish, rui, train, bus); window 2; cosines 0.67, 0.71, 0.00 | Every count can now be checked by hand. |
| L32 | Exit-ticket corpus not computed | rosogolla–sandesh 0.5, train–bus 0.5, rosogolla–train 0.0 | Computed in Python, window 2. |

Note: NLTK's WordNet data could not be downloaded in this build environment, so the Python on the slides uses small hierarchies copied from WordNet 3.0's structure. The lab notes give the real NLTK calls.


These are places where the lesson plans give a wrong or missing number or fact. The slides use the corrected version. Every number on the slides was computed in Python (stdlib only).

| # | Lecture | What the lesson plan says | What the slides use | Why |
|---|---|---|---|---|
| 1 | L33 | The Shakespeare incidence matrix and its answer to "Brutus AND Caesar AND NOT Calpurnia" | Four local Hooghly news lines (D1–D4). "howrah AND rain AND NOT train" gives D4 | The plan's matrix rows do not match the real plays. In Manning et al. (2008, Ch. 1) the answer is {Antony and Cleopatra, Hamlet}. The local example also follows the deck standard. |
| 2 | L35 | Common words like "the" get an IDF near 0 in the scikit-learn demo | Our IDF is log10(N/df), so a word in every document gets 0. scikit-learn's default IDF is ln((1+N)/(1+df)) + 1, so it never goes below 1 | scikit-learn smooths the IDF by default (smooth_idf=True). Slide 16 shows both values. |
| 3 | L34, L35 | Homework says TF-IDF and cosine come "from Unit II/III" | TF-IDF is taught in L35. Cosine is taught in L32 | No earlier unit teaches them. |
| 4 | L36 | Cosine for query (1,1,0): Doc1 = 0.96, Doc2 = 0.62 | Doc1 = 0.866, Doc2 = 0.588 | 3/(√2·√6) = 0.866 and 3/(√2·√13) = 0.588. The order stays the same. The vectors are raw counts, not TF-IDF, and the slides say so. |
| 5 | L36 | BM25F adds proximity | BM25 is named as a tuned TF-IDF (k1 ≈ 1.2–2.0, b = 0.75). Proximity is a separate signal | BM25F adds field (zone) weights. It does not add proximity. |
| 6 | L37 | Feedback reliability order: Explicit > Pseudo > Implicit | Explicit > Implicit > Pseudo | Manning et al. (2008, §9.1) put implicit feedback above pseudo feedback. |
| 7 | L37 | ILO 4.17 names Precision@K but never defines it | P@K = (relevant results in the top K) / K, with a worked example: P@5 = 0.60, P@10 = 0.50 | The definition was missing. |
| 8 | All | The title slide | "Shibdas Bhattacharya, Assistant Professor" | The deck standard. |

Other numbers that were computed and are not from the plan:
- L33: scanning 10 million pages at 1 ms each = 10,000 s ≈ 2.8 h.
- L34: binary-search look-ups, short list first = 63 comparisons, long list first = 13,691 (counted in Python, seed 1).
- L34: the df values for kolkata, rain, howrah and ferry are made up for the example. The slide says "Suppose".
- L37: AP = 0.646. MAP with a second query of AP 0.5 = 0.573. Rocchio new query = (1.975, 1.125, 0).

