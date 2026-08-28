@[toc]

# 1.1. Research goals of the InfinIta project 
SNF grant no. 192771

# 1.2. Annotation goals

[...]

# 1.3. Annotation workflow

The data are annotated by several annotators in three phases. All phases consist in cycles of collaborative work during which the agreement between annotators is monitored by calculating _inter-annotator agreement_, disagreement is discussed and annotations are improved. The output of each phase is a set of _curated_ documents in which disagreements have been resolved; this set of documents is the input of the next phase. By separating phases, disagreement about the aspects annotated in each of them can be monitored separately.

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