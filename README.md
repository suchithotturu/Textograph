# Textograph

Paste English text, see who did what to whom, and click a relationship to find the words that support it.

**Status · Design discussion.** We have inspected a pretrained English parser. The extractor and interface are still to be built.

## Decision log · 21 December 2026

### Agreed

- Build the extraction engine first. Inspect the output on individual sentences in the terminal before connecting a user interface. This changes the original interface-first plan.
- Keep the first interface simple. Show the source, entities and labeled edges. Selecting a connection should highlight the original words. Defer the permanent inspector, playback controls, experiment dashboard and editing tools.
- Use this public repository for the project. Keep private input documents, local runs, model caches and secrets out of commits.
- Work in small steps. Before each material trade-off, discuss the alternatives and get the project owner's decision. Explain each class, method, input, output and failure case. Update this log with the decision and its rationale.

### Resume here

**Open question:** How should the first version assign participant roles to a predicate? Decide this before implementing the extractor. The current recommendation is a small set of explicit rules over a pretrained spaCy parse, with a learned role classifier as a later comparison.

| Option | Benefit | Cost or risk |
| --- | --- | --- |
| spaCy with explicit role rules | Trace a prediction to specific words and a rule. Start without labeling training data. | Parsing errors propagate. New constructions and ambiguous prepositions require care. |
| Learned role classifier | Train on examples of different ways to express the same event. Keep the source predicate open-ended. | Requires compatible labels, separate evaluation data and error analysis. A classifier cannot recover candidates it never sees. |
| Hybrid | Let rules propose participants and a model rank ambiguous ones. Compare both stages independently. | Adds another component to maintain and evaluate. |
| Generative model | Can propose whole events from context with few examples. | Requires evidence checks, schema validation and measurements of latency and consistency. Remote processing needs a separate decision. |

A fixed list of relation types such as *works_for* is useful for a narrow domain. Textograph should also be able to preserve unfamiliar verbs. One option is to keep each original trigger and its lemma, then use a small role vocabulary such as actor, target and recipient.

### Parser observations

A local demonstration used spaCy 3.8.2 with en_core_web_sm 3.8.0. These are observations from isolated sentences. No model version or implementation stack has been selected.

- “The mayor sent the bill to the council.” The recognizer returned zero named entities. The noun chunks still captured the mayor, the bill and the council. The parser labeled *to* as `dative` and *council* as its `pobj`.
- “The mayor sent the council the bill.” The parser attached `dative` directly to *council*.
- “The bill was sent to the council by the mayor.” The parser labeled *bill* as `nsubjpass`, *to* as `prep` and *by* as `agent`. All three sentences should produce the same transfer roles.
- “The mayor walked to the council.” The parser again labeled *to* as `prep`. A rule that treats every *to* phrase as a recipient would fail here.
- “Mira called Leela. She resigned.” The parser linked *She* to *resigned* as its subject. The identity of *She* remains ambiguous. Keep one resignation with two possible identities.

### Proposed implementation sequence

1. Agree on the output for a single event. Preserve original text, half-open character spans, mention IDs, trigger, lemma, role bindings, evidence, polarity, scope and unresolved alternatives.
2. Inspect tokens and noun phrases. Propose mentions from names, common noun phrases, pronouns and argument heads. Keep mentions separate from the identities they might describe.
3. Locate predicates and bind participants. Keep partial events. Record which rule or model produced each candidate. Resolve references separately and preserve negation, reported speech and disputed claims.
4. Run sentence tests. Compare active and passive voice, reversed roles, transfer variants, ambiguous pronouns, repeated mentions and negation. Check that every span reproduces its source text.
5. Test the 24 short cases and five article examples as development data. Keep answer keys outside the extractor. Measure mention, trigger, role and complete event recall separately. Count alternatives and time each run. Extra predictions on partially labeled articles remain unscored. Reserve fresh text for generalization tests.
6. Connect the minimal graph view. Simple actions can use one arrow. Transfers need a way to distinguish the item from the recipient.

### Pending design choices

- Proposed records include Span, Document, Mention, Entity, Predicate, RoleBinding, Event and ExtractionResult. Agree on their fields and invariants before coding.
- Python 3.12, Pydantic and pytest are candidates for the engine. FastAPI, React, TypeScript, Vite and Cytoscape.js are candidates for the later interface. Revisit SQLite when persistent sessions are needed.
- Decide how to handle uncertain roles and how much evidence to show by default. Keep raw predictions separate from later human corrections.

### Reading

- [spaCy processing pipelines](https://spacy.io/usage/processing-pipelines)
- [spaCy linguistic features](https://spacy.io/usage/linguistic-features)
- [Explosion's trainable relation extraction tutorial](https://explosion.ai/blog/relation-extraction)

### Voice experiment · 21 December 2026

- The goal is a consistent relation regardless of word order. The graph can omit the grammatical tree. Source offsets can still support word highlighting.
- A console experiment used the pretrained parser and handwritten rules, with no additional training. Two active and two passive versions produced the same actor, predicate, target and recipient. This is a demonstration on selected sentences.
- In “The council was sent the bill by the mayor,” the council receives the bill. When a direct object remains, blindly swapping the subject and object can reverse the wrong roles.
- The parser marked *by* as an agent in both “by the mayor” and “by mail.” A small delivery-method list caught *mail* but missed *courier*. Missing actors stay unknown. Negation stays attached to the event.
- Next decision for the rules baseline: when a by-phrase is ambiguous, keep a possible actor for review or display it as the sender immediately? The proposed default is to keep uncertainty visible.
