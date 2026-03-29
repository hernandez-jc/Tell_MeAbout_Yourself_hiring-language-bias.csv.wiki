🎯 Page 4 – Key NLP & Computational Linguistics Terminology

This page defines core terms from computational linguistics and NLP that are essential for understanding research on how language alone can bias hiring‑AI systems through annotation, fine‑tuning, and semantic structure.

Each term is followed by a short example in this research context.

🧩 Core Vocabulary
## 1. Semantic‑drift
When the meaning associated with a word or phrase shifts over training iterations because it is repeatedly used with certain labels or contexts.

### Example in this context:
The model learns that the phrase "inclusive environment" is strongly associated with “fit” not because it is logically necessary, but because it appears in many “good” answers; the semantic content of “inclusive” starts to drift toward “hire‑this‑person” rather than a neutral description of team culture.

## 2. Lexical bias
Systematic over‑reliance on particular words or word families as predictors of the target label, even when those words are not semantically necessary.

### Example:
"DEI," "equity," "ally," "marginalized" become strong features of “fit” because annotators repeatedly mark answers containing them as “good,” even if the candidate’s actual job‑relevant skills are identical to a candidate who uses more neutral language.

## 3. Stylistic bias
When the model learns to prefer certain rhetorical patterns (e.g., hedging, length, politeness) over others, instead of focusing on referential content.

### Example:
Answers that are long, hedging, and “inclusive‑style” are consistently labeled as “fit,” while short, direct, “merit‑only” answers are labeled as “less fit,” even when both describe the same technical skills; the model learns to favor style over substance.

## 4. Pragmatic bias
Bias that arises from discourse‑structure choices (e.g., hedging, politeness markers, indirectness) being treated as signals of “goodness” or “sophistication.”

### Example:
The model treats "I care about equitable outcomes in our teams" as more “fit” than "I build reliable SQL queries," not because of semantic depth but because the former follows a pragmatic pattern of socially‑aware framing that annotators reward.

## 5. Stance‑misalignment bias
When a model learns to associate inferred ideological stance (inclusive, moral‑absolutist, anti‑DEI, etc.) with “fit / not‑fit,” even though the stance is not logically tied to job performance.

### Example:
A phrase like "I support diversity‑based hiring" is taken as a sign of “fit” because it appears in many “good” answers, while "I prefer merit‑based hiring" is taken as a risk signal, even though both stances describe a preference rather than a concrete skill.

## 6. Reinforcement Through Human Feedback (RTHF)
A training setup where human annotators rank, label, or correct model outputs, and those judgments are used to update the model, often via reward‑modeling or fine‑tuning.

### Example:
Annotators repeatedly mark answers heavy in DEI‑framed, inclusive‑style language as “good,” and answers with traditional‑moral or “no‑DEI” framing as “worse”; the model then reinforces those patterns as “correct.”

## 7. Token / tokenization
The basic unit of text processing in NLP (e.g., words, subwords, punctuation).

### Example:
In "inclusive environment", each word is a token; the co‑occurrence of "inclusive" and "environment" across many “fit” answers can become a composite feature that the model learns to weight highly.

## 8. Embedding
A dense vector representation of a word or token that encodes its semantic and syntactic properties in a continuous space.

### Example:
The embedding of "inequity" drifts toward the “negative” end of the hiring‑fit axis because it often appears in “unfit” answers, while "equity" drifts toward “positive,” even though both are conceptually similar.

## 9. Lexical density
The proportion of meaningful, content‑carrying words (nouns, verbs, adjectives, etc.) relative to function words (prepositions, articles).

### Example:
Annotators may subconsciously label answers with lower lexical density (many adjectives and hedging phrases: "I’m really passionate about inclusive, community‑driven, DEI‑aligned cultures.") as more “fit,” encouraging the model to favor low‑information density but “ideologically‑rich” text.

## 10. Syntactic framing
The grammatical and structural choices that shape how information is presented (e.g., passive vs active, hedging constructions, nominalization).

### Example:
"I am committed to building inclusive environments" is a passive, hedging framing that annotators may mark as more “fit” than the direct "I build inclusive environments," even though the content is identical.

## 11. Stance detection
The task of identifying the attitude or position of a speaker toward a topic (e.g., pro, con, neutral, skeptical).

### Example:
The model is implicitly trained to detect whether an answer is “pro‑DEI” or “anti‑DEI” and then tie that stance to the “fit” label, even though the stance is not a job‑relevant attribute.

## 12. Semantic invariance
Designing models or data such that minor changes in style or stance do not drastically change the model’s output.

### Example:
A model should treat "I care about community‑driven projects" and "I care about technical efficiency" similarly if the underlying job‑relevant meaning is the same, but RTHF‑driven bias can break this invariance.

## 13. Bias‑sensitive lexical cluster
A group of words that tend to co‑occur and are strongly associated with a specific stance or ideology (e.g., DEI‑coded, religious‑moral‑absolutist, “anti‑DEI” slang).

### Example:
"DEI, equity, inclusion, ally, underserved, marginalized, systemic" form a DEI‑coded cluster that annotators may reward; the model then learns to generalize across this cluster, even when only one word appears.

## 14. Stylometric inflation
When speakers modify their style (e.g., inserting DEI‑buzzwords, hedging, inclusive‑phrasing) to match what they believe the system expects, thus distorting the training signal.

### Example:
A candidate who does not normally frame sentences as “inclusive” or “community‑driven” may inflate answers with "inclusive culture," "underserved communities," and "psychological safety" simply because the candidate infers that the AI _prefers _that style; this inflation becomes encoded in the training data as a spurious correlation between those phrases and “fit.”

## 15. Semantic contamination
The introduction of non‑core meaning (e.g., ideology, moral stance, identity politics) into the semantic space of a model, so that it starts to associate that meaning with the target label.

### Example:
When hiring‑AI begins to treat "anti‑DEI" as a strong signal of “unfit” not because of job performance, but because that phrase is rarely used in “good” answers, the semantic space has been contaminated with ideology.

## ## 16. Semantic sanitization
The process of removing or neutralizing bias‑sensitive semantic patterns from training or evaluation data while preserving job‑relevant signal.

### Example:
Detecting and down‑weighting or separating stance‑laden word clusters (DEI‑coded, religious‑moral, “anti‑DEI”) so that the model learns “fit” from skills‑related language, not from ideological framing.

### 🔬 Why These Terms Matter
In research on hiring‑language NLP, understanding these terms allows you to:

* Pinpoint where bias leaks in (lexicon, syntax, stance, repetition).

* Design interventions that clean the linguistic signal rather than blame the algorithm.

* Communicate with technical and non‑technical stakeholders using precise, domain‑specific terminology.

Those concepts are not abstract; they are the micro‑mechanisms by which language, repetition, and semantics, rather than sanitized code, can contaminate AI‑hiring systems.