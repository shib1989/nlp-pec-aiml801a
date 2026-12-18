# NLP Unit 3: lesson-plan corrections used in the decks

Each item: what the plan said, what the deck uses, and why. Checked on 18 Dec 2026.


Points where the slides differ from the lesson plans, and why.

1. **L20, BoW and TF-IDF "from Unit II".** The plan says BoW and TF-IDF were covered in Unit II. They were not. The slides teach bag of words from scratch in L20. TF-IDF appears only as a one-slide preview ("weighted counts, lecture 35").
2. **L21–L24, numbers.** The plans give no worked numbers. The slides use small toy examples, and every number was computed and checked in Python:
   - L21: six fish-stall reviews; "great fish" gives 0.0093 vs 0.0023 (positive).
   - L22: ten college emails with TP 3, FN 2, FP 1, TN 4.
   - L23: six Puja / local-train posts; "train late today" is labelled negative.
   - L24: a six-word board lexicon, plus real VADER scores.
3. **L22, the 1% spam figure.** The plan's "only 1% of emails are spam" is not a real figure. The slides say "suppose", and the notes say it is a thought test.
4. **L23, two meanings of "opinion mining".** The plan uses "opinion mining" in two ways:
   - as another name for all of sentiment analysis;
   - as the polarity sub-task.

   The slides follow ILO 3.7: opinion mining is the polarity part (positive / negative / neutral), and emotion analysis is the other part. One note line mentions the wider use.
5. **L24, SentiWordNet.** WordNet is taught in L30. So the slides only say SentiWordNet is "built on a large English dictionary of word meanings (lecture 30)". They use no WordNet terms and give no SentiWordNet numbers.
6. **L24, VADER in Colab.** `nltk.download('vader_lexicon')` may be blocked on some networks. The slide code uses `pip install vaderSentiment` instead. Both give the same scores.
7. **L24, bridge to L25.** The bridge says only "groups of words act as one unit". NP and VP are not named, because grammar is taught in L25.
8. **Read more.**
   - J&M 2nd ed. (2009) has no text-classification or sentiment chapter. So the slides cite:
     - Manning, Raghavan & Schütze, *Introduction to Information Retrieval* (2008): Ch. 13 for Naive Bayes, Ch. 8 for evaluation;
     - J&M 3rd ed. draft (online), naming the chapter by topic only;
     - Bing Liu, *Sentiment Analysis and Opinion Mining* (2012).
   - Please check the Bing Liu chapter numbers before class.


1. **L25, "sat on the mat".** The lesson plan lists it under VP → V NP. It is VP → V PP with PP → P NP, because "on the mat" starts with a preposition. The deck teaches VP → V PP and says so in the notes. MCQ 2 uses this.
2. **L26, worked sentence.** The plan traces "the cat sat". The deck uses "the train left" (a local Howrah trip hook). The steps are the same. The shift-reduce trace shows each tag reduce as its own step (9 steps).
3. **L27, VP probabilities.** The plan gives VP → V NP 0.7 and VP → V NP PP 0.3. That leaves nothing for VP → V, which L25 and L26 use. The deck uses 0.6 / 0.3 / 0.1, so the three VP rules sum to 1.
4. **L27, tree numbers.** The plan gives no grammar or tree probabilities. A full PCFG was built and checked with NLTK (InsideChartParser and ViterbiParser): tree 1 (I used the telescope) = 0.005625, tree 2 (the man had it) = 0.00225, ratio 2.5. "I saw the man" = 0.045.
5. **L27, local and failure examples (new, computed).** With nouns at 0.25 each: "I booked the ticket with the app" gives 0.0014 (joins booked) vs 0.00056. "I booked the seat with the window" gets the same scores, so a plain PCFG picks the wrong reading.
6. **L28, labels.** The plan uses "dobj". Universal Dependencies now calls it obj; the deck uses obj and notes that spaCy's English models still print dobj and prep, and that UD writes "sat on the mat" as obl + case.
7. **L28, local examples (new).** "Riya booked a cheap ticket", "Dada bought fresh hilsa", and the Bengali word-order pair "Riya bhaat khay" / "bhaat Riya khay".

