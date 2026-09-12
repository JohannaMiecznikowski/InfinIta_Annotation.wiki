# 1.1. Research goals of the InfinIta project 
The annotation described in this manual is part of a research project on "The categorization of information sources in face-to-face interaction: a study based on the TIGR-corpus of spoken Italian" ([InfinIta, SNF grant no. 192771](https://data.snf.ch/grants/grant/192771), Università della Svizzera italiana, 2020-2025). 

The starting point of the project was the following question: How relevant is the category of information source for speakers of languages such as Italian, in which evidentiality is not encoded by a specific grammatical category? The project assumed, as a working hypothesis, that the communicative relevance of information source in assertions and conjectures is high even in languages that do not force speakers to express it systematically by grammatical evidential markers. This hypothesis was put to empirical test in a videocorpus of spoken Italian (the TIGR corpus). Evidential distinctions were expected to be communicated by a large range of means, including not only explicit grammatical and lexical markers within the utterance, but also preceding or following utterances or more implicit strategies that depend on the utterance’s semantic content, on its wider co-text and on the situational context. The project team assumed that when one or more such means were employed in an assertion or conjecture to categorize the utterance’s information source or to show a source in the interactional situation, this could be considered evidence compatible with the central hypothesis. Further evidence in favor would be conversational sequences of repair in which interlocutors ask speakers to provide evidential details (“How do you know?”). On the contrary, when the information source of an utterance is indeterminate and such evidential indeterminacy remains unchallenged in interaction, is was assumed that this indicated the category's low relevance for participants in that moment. 

In order to answer the project’s central question, it was therefore necessary to assess the degree of evidential specificity vs. evidential indeterminacy in the corpus data and to look for conversational repair and negotiation targeting information source. These goals were pursued in two PhD theses (Battglia 2025 and Geddo 2025) and a series of articles, adopting a variety of qualitative methods and annotation-based methods. The present annotation adds further annotated-based evidence to assess the degree of specificity and explicitness of evidential means in various contexts. 

# 1.2. Annotation goals

The annotation described in this manual aims at describing the form and function of evidential resources in spoken Italian in a set of utterances that represent typical contexts of evidential markers, namely assertions and conjectures, and is variegated as to a series of situational parameters. The utterances to be annotated are a sample of the TIGR corpus of spoken Italian, a corpus that was collected within the InfinIta project and specifically designed to vary the situational parameters in question (see [Chapter 2](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-2.-Data)).

# 1.3. Annotation workflow

The data sample (see [Chapter 2](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-2.-Data)) is annotated by several annotators in three phases. All phases consist in cycles of collaborative work during which the agreement between annotators is monitored by calculating _inter-annotator agreement_, disagreement is discussed and annotations are improved. The output of each phase is a set of _curated_ documents in which disagreements have been resolved; this set of documents is the input of the next phase. By separating phases, disagreement about the aspects annotated in each of them can be monitored separately.

The goal of the first phase is to identify utterances (or, in some cases, utterance components) by which speakers perform weak or strong assertive actions and the propositional content p is reformulated. Agreement is measured on the _Action status_ feature using the Krippendorff's Alpha (unitizing) measure. In the second phase, the formulation of the propositional content p is checked and revised and the form of p is classified. Agreement is measured on the _p_form_ feature using the Fleiss' Kappa (coding) measure. In the third phase, which responds to the main goal of the InfinIta annotation module, the identified utterances are annotated as to their evidential properties. 

In all phases, annotators must attribute values to several features. The conceptual architecture of the annotation scheme, with all its features, is presented in chapter 3. How to annotate each feature is described in detail in the following chapters:

 - Phase 1: Identification of utterances
   - Delimit utterances (see chapter 4.1.), decide if they belong to the family of assertive actions (see chapter 4.2.), and decide if they have embedded utterance parts that should be identified as such (see chapter 4.3.).
   - Rewrite the propositional content of each identified utterane and describe its form (see chapter 5).
 - Phase 2: Classify the form of p (see chapter 5).
 - Phase 3: Classification of evidential resources. For each semiotic type of evidential resource
   - decide if it is present or not; if it is present,
     - describe its form (see chapter 6.1.);
     - classify the type of information source using a set of conceptual features (see chapter 6.2.).

# 1.4. Annotation tool

The annotation is performed in the annotation tool Inception. A user guide can be found here: https://inception-project.github.io/releases/35.3/docs/user-guide.html. 

An annotation project in Inception is prepared by defining an _annotation scheme_. The scheme defines one or more _layers_ and, for each layer, a set of _features_ to which _values_ must be attributed during the annotation process. The annotation is carried out by one or more _annotator_ and the program provides support for the calculation of _inter-annotator agreement_ and _curation_, to the end of establishing one version of the annotated document in which only the most agreed upon annotations are retained. Annotations can be _queried_ in Inception or be exported for further query and statistical analysis.

The InfinIta annotation scheme includes only one layer ("action") and a set of features that take strings of characters (text) as their values. An overview of the scheme can be found in chapter 3 of this guide.
 
The first annotation step is to delimitate a _unit_ to be annotated at a given layer (in the InfinIta case, "action"). This is done by selecting a stretch of text with the mouse. The selected text is automatically registered as a value of the layer's "Text" feature. Annotation  units for string features in Inception are necessarily continuous. A further constraint is that, in order to properly calculate inter-annotator agreement, they should not be _stacked_, i.e. within one layer (in this case, "action") an annotator should select units that do not overlap wth each other.