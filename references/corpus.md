# Corpus

Match extraction depth to the task. Start with connected reading and a source-located comparative synthesis; maintain full article/section/paragraph/sentence JSONL when requested or useful for sustained retrieval. For a focused writing decision, paragraph locators and a small pattern record suffice. Do not rebuild an existing corpus without authorization.

Input roles: target_journal, preference, background. Inspect actual content, not just filenames. Identify duplicate versions by DOI/content and retain source records; do not delete duplicates. Mark source-specific strengths: whole architecture, methods, result presentation, discussion or figure design. A different article type may be an auxiliary example, not a core model.

Use lawful local full texts, with available PDF/DOCX/OCR tools. Preserve source file, locator/page, original heading, paragraph order and sentence order. Tables, captions, footnotes and bibliography must be distinguishable from narrative. Normalize extraction artifacts conservatively and keep raw extraction alongside normalized records. Check chemical notation, math, abbreviations, hyphens and reading order using original pages. Never let automatic PASS imply scientific verification.

Records follow records.md. Functional tags are extensible: background, gap, purpose, method, observation, interpretation, comparison, limitation, hypothesis, conclusion, transition. A sentence may have several. Retrieve paragraph context and neighboring reasoning, not only matching phrases.

Extract article architecture and paragraph argument sequence before deriving reusable rhetorical patterns. Patterns describe information order, domain register, tense, degree of detail, qualification, and micro-style features; do not produce fill-in sentence templates. Show source support and exceptions. Do not claim a whole journal has one voice based on a handful of examples.

journal_profile.md records:
- Official requirements with source and verification date, distinguished from preferences.
- Corpus scope, article types, sample limitations.
- Architecture alternatives and why one may fit the study.
- Section functions, evidence density, figures/SI practices.
- Expression and micro-style patterns (lexical choices, syntax, sentence-length rhythm, intra-paragraph logical flow, repetition control, and conciseness) with article/paragraph IDs and counterexamples.
- Unverified matters and provisional_outline.md.

Preference corpus (e.g., supervisor or research-group papers): analyze only when supplied. Identify concrete, section-specific organizational and micro-style habits across the six style dimensions below; compare with journal examples so journal conventions are not mislabeled as individual or group style. Do not use numerical style-blending weights. Skip incompatible habits and explain material conflicts. No preference input means continue with journal guidance.

## Micro-style and sentence-level craft

When analyzing target-journal examples and preference/research-group papers, study how published prose achieves clarity and domain authenticity so drafting anchors in real disciplinary writing rather than generic LLM academic prose. Examine six concrete dimensions with source locators:

1. **Lexical choices and domain register**: note characteristic domain verbs, restrained evaluative terms, and hedging/qualification phrasing used for observations versus interpretations. Avoid generic inflated LLM phrasing (e.g., *delve*, *underscore*, *pivotal*) without turning findings into a rigid vocabulary list or copying idiosyncratic rare words.
2. **Syntactic structures**: observe voice preferences (active vs. passive by section), verb-driven clauses vs. nominalization, and typical clause-embedding patterns. Extract transferable syntactic patterns; never reuse source sentences as fill-in templates.
3. **Sentence length and rhythm**: note how examples vary sentence length—such as short sentences for key claims or transitions paired with longer sentences for packed evidence—to break uniform medium-length LLM cadence. Do not impose mechanical word-count caps per sentence.
4. **Intra-paragraph logical layout**: analyze how consecutive sentences connect within a paragraph (e.g., given-to-new / topic-comment progression, parallel evidence building, implicit logical continuity) rather than defaulting to repetitive explicit linkers (*Furthermore*, *Moreover*, *In addition*). Keep actual layout governed by the current study's evidence chain.
5. **Cross-sentence lexical and syntactic repetition**: distinguish intentional repetition (maintaining exact terminology and entity identifiers across sentences for precision) from unintentional monotony (repeated sentence openings, identical clause frames, or mechanical parallelism). Do not replace precise technical terms with inaccurate synonyms merely to avoid repetition.
6. **Sentence redundancy and information density**: observe how examples express conditions, comparisons, and findings compactly while trimming filler phrases (e.g., *It is worth noting that...*). Learn conciseness without deleting essential experimental conditions, controls, uncertainty, or scientific qualifiers.

Learn clarity and craft from published prose without reproducing its grammatical defects or unsupported claims.

## Comparative synthesis that changes the writing

The author-facing outcome is an editorial reading of the examples, not an extraction report. Organize it around the manuscript's actual sections. For each relevant section explain its reader-facing job, the recurring information sequence, notable micro-style habits, a concrete source example with a locator, meaningful variation, and the resulting writing choice for this study. Keep the source audit available without letting it dominate the explanation. If project results have not yet been reviewed, make the proposed transfer conditional.

Identify a small set of primary comparators when the corpus supports this. Explain their fit by study design, contribution type and evidence organization, not merely journal, organism or topic. Different papers can model different sections. Name alternatives when their narrative differs; do not average incompatible structures into a generic outline.

Distinguish three levels: what a paper actually does; what recurs in this limited corpus; what is recommended for the current manuscript. A supplied analysis or chat transcript is useful editorial input, but is not proof that the underlying articles contain its quoted numbers, methods or claims. Label unverified examples and read original sources before treating them as verified corpus findings.

Translate habits into decisions, rather than vocabulary lists. For example, ask whether an Abstract leads with a problem or a discovery; whether an Introduction earns its rationale through a knowledge gap, a structural question or a documented extension of prior work; whether Results establish a representative case before comparing related cases; and which evidence belongs in SI.

Conditional natural-product example: where the actual papers support it, distinguish full de novo elucidation from differential comparison with an established analogue. Identify which observations establish composition, connectivity and configuration, and which differences need explicit proof. Do not turn an observed sequence of MS/NMR/correlation/configuration methods into a checklist of experiments the project must have performed. Likewise, a mechanism-rich activity paper is not an appropriate argument model for a study containing only endpoint screening.

Background papers require independently verified claim support. A stylistic example's DOI does not automatically validate any background assertion.

When the target journal is explicitly named, retrieve and preserve its official guidance according to [official-guidance-and-docx.md](official-guidance-and-docx.md) before treating submission requirements as current. Published examples inform rhetoric, style and architecture; they do not replace the official Aims and Scope or Guide for Authors.
