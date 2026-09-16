## 6.1.1. Introduction

A resource (annotated as a _source package_ = _sp_, see [Section 3.5.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-3.-Annotation-scheme#35-features-to-describe-the-form-of-evidential-resources)) can be considered evidential if the following conditions hold:
1. The resource is not part of the explicitly stated propositional content of p.
2. The resource restricts the set of possible sources for p by specifying one or more of the conceptual features described in [Chapter 6.2](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.2.-Conceptual-classification-of-information-sources).
3. Condition 2 holds in virtue of the contribution of the _sp_ in question itself and not of concomitant evidential strategies that are either annotated in a different sp or are textual (argumentation, framing) and therefore not annotated.

Condition (1) can be checked by observing the reformulation of p as an affirmative sentence (see [Chapter 5.2.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-5.2.-Making-p-explicit)). Condition (2) requires a first hypothesis about which conceptual features could be relevant. Condition (3) requires the annotator to think about the general meaning of an evidential resource, beyond the current context. 

## 6.1.2. Implicit evidential content

Among several possible implicit strategies, one evidential indirectness entailment (from non factuality) and one evidential directness implicature (from the speaker's participation in an event) are annotated. If neiher of these two types of implicit contents is triggered by p, the annotator will choose _sp_implicit_ > _no_. 

### 6.1.2.1. Indirectness entailment

Non factual statements logically entail that the speaker cannot have experienced the described situations or events directly. Non factual statements describe states of affairs that have not yet taken place (future, e.g. p = "Mario verrà domani"), consider several possible worlds (e.g. conditional statements such as p = "se ieri non ha piovuto allora Silvia è partita in vacanza") or are counter-factual (e.g. irrealis conditional statements such as p = "se ci fosse stata pioggia, Mario non sarebbe partito").

The semantic property of non-factuality that characterizes the proposition p triggers an inference about the speaker's sources for p. This inference is automatic and cannot be canceled. 

Since the non factuality entailment depends on the propositional content p, it should be annotated independently of formal aspects. Consider the following excerpt from a tutoring encounter between Giada (student) and Lara (assistant), which regards a measure to be taken to reduce humidity in a building designed by Giada. An indirectness entailment has been annotated both in Giada's utterance, which contains lexical predicates and clues of a hypothetical/modal structure (the conditional form "sarebbe", an infinitive) and in Lara's confirming response expressed by a particle. Both utterances indeed have the same propositional content, roughly "[il muro] si può proteggerlo con l'impermeabilizzante", as registered in the "p" field (see section [5.2.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-5.-Propositional-content#52-making-p-explicit) for instructions as to how to rewrite p). 

##### Example "beh: sarebbe:- mh:- (1.41) già, (.) proteggerlo, con dell'impermeabilizzante." (TIGR ev-17b)
!["impermeabilizzante"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17b_00_13_32_232_impermeabilizzante.png)

Sometimes, the annotator will encounter utterances that regard what is generally the case and are superficially similar to utterances referring to a future possibility. When it comes to information sources, generalizations may be the result of empirical experience and do therefore not exclude directs sources _a priori_. When a generalizing interpretation is available, no indirectness entailment should therefore be annotated. The following example illustrates both cases: 

!["gettare_queste_pareti"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17b_00_11_41_280_gettare_queste_pareti.png)

Lara, the assistant, observes particular properties of Giada's building (lines 1-3) and formulates a prediction based on that observation: "quindi, (--) sarà fatto qualcosa, (.) all'esterno (-) della (.) della parete." (lines 6-7). The prediction regards an aspect of Giada's particular project that has not been designed yet. The content, being in the future, cannot be observed and an indirectness entailment should therefore be marked here. Lara then moves on to explain general principles, as indicated by the aspectual information "di base; non sempre." (l. 10) and confirmed by Giada's use of the impersonal construction "si rimette:" (l. 20). In this series of utterances, no indirectness entailment should be annotated because 'what is generally done' can be known by direct experience and is not necessarily inferred or learnt from others' discourses. 

The distinction between specific future reference and generalizing reference is often difficult to assess because some grammatical means are compatible with both contexts. The above example illustrates the polyfunctionality of the second person singular, which is first used to refer specifically to Giada's building (lines 1-3) and then used impersonally (lines 14, 18, 21), and the polyfunctionality of the connective _quindi_, which Lara uses both at l. 6 to introduce the prediction and at l. 9 to introduce the general principle. Similarly, modal verbs and conditional constructions are often compatible with both predictive and generalizing contexts. The annotator's judgment needs to be based on the content rather than on the presence of certain formal means. 

### 6.1.2.2. Directness implicature

States of affairs in which the speaker says to be participating, or to have participated as an agent, tend to trigger the inference that the speaker has experienced the state of affairs directly. Consider this example:

###### Example "ho studiato:in particolare::- il teDESco, (-) il francese, l'inglese," (TIGR ev-10)
!["tedesco francese inglese"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev10_00_00_51_627_studiato_tedesco_francese.png)

The interviewee attributes himself an agent role in the event described by p. The hearer, and analyst, can infer that he knows that he studied the three languages because he has directly witnessed his own studying. This inference could be canceled, for example if it turned out that the interviewee studied these languages in such early childhood that he cannot remember, or in cases of amnesia. In that case, the speaker's sources could be indirect: what other people told him ('così mi dicono') or his own reasoning (e.g. 'parlo bene il tedesco, per cui lo devo aver studiato'). The most probable source is direct experience, however, and this implicature can be assumed to hold as long as it is not explicitly blocked by contextual information.

More details about the kind of direct experience can be annotated using the corresponding conceptual features, as explained in [chapter 6.2](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.2.-Conceptual-classification-of-information-sources).

The InfinIta annotation only registers the most typical cases of directness implicatures, which are those in which the speaker has participated (or is currently participating) as an agent. 

!["due_problemi_abbiamo_risolto"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17b_00_11_10_520_due_problemi_abbiamo_risolto.png)

## 6.1.3. Verbal resources

### 6.1.3.1. Distinguishing epistemic modality and evidentiality
Condition (2) stated in [6.1.1. Introduction](#611-introduction) is difficult to assess in the case of verbal resources because it implies distinguishing two types of operators that both satisfy the first condition (not being part of the propositional content p) and both have epistemic functions: 
- epistemic modal operators (express the speaker's certainty/conviction about p and are not annotated);
- evidential operators (express the speaker's source for p, must be annotated).

Epistemic modal operators can trigger evidential implicatures and evidential operators can have epistemic modal "overtones". The distinction is therefore problematic, as shown also by the abundant literature on the subject. 

In the InfinIta annotation, we consider extra-propositional epistemic operators as purely epistemic-modal when they are _unspecified_ at all levels 1 of the [conceptual feature hierarchy](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Conceptual_features.png), i.e. do not clarifiy the basic structure of the evidential frame (process or resulting state), do not clarify any experiential details, do not give any information about the extension of the experiencer and do not clarify any temporal details about when p was acquired. 

We suppose that some adverbs and discoure markers should be considered purely epistemic modal according to this criterion, e.g. _forse_, _magari_, _boh_, _ovviamente_.

Some grammatical morphemes, adverbs, discourse markers and constructions with impersonal verb forms are unspecific when it comes to experiencer and time information, but restrict the basic structure of the frame and should therefore be annotated. Examples are the conditional form used to signal hearsay information (infelicitous with direct perception or inference), the epistemic future used to signal indirectness (infelicitous with direct experience), _probabilmente_ used to signal inference (infelicitous with direct experience or hearsay), _sembra che_ to signal indirectness (infelicitous with direct experience), _X sembra + infinitive_ to signal focus on process (without clear preferences for directness vs. indirectness; compatible with on-going acquisition of knowledge in the moment of the interaction and with source complements of the _da_ + NP type - suggesting that this construction focuses on the process of knowledge acquisition rather than only on that process's result).

Some markers and constructions are unspecified when it comes to classical evidential distinctions regarding the basic structure of the frame and its ramifications, especially the difference between direct experience, hearsay and inference. If however they specify either the experiencer, time, or both, they will be annotated. Various constructions with personal verb forms must be ranged into this category, because the personal deixis morphemes of verbs usually give some information at least about the experiencer. The first person singular forms _penso_ and _credo_, for example, suggest that EXP is the speaker alone. They will therefore be annotated, even if they convey little or no information about the source type.

### 6.1.3.2. Formal classification

As specified in [Chapter 3.5.4.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-3.-Annotation-scheme#354-further-categorization-of-the-form-of-verbal-evidential-resources), besides reporting the verbal evidential resource in a free text field, annotators will classify the resource as belonging to one of four formal categories: complement taking predicate (_ctp_), grammatical affix (_morph_), adverb or discourse marker without syntactic government relations with the utterance part that expresses p (satellite = _sat_), modal verb (v_mod).

## 6.1.4. Multimodal resources