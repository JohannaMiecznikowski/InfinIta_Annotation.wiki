# 4.3. Utterance components

## 4.3.0. Terminological premise

This section refers several times to *propositional complements*. This is a structure with the following properties:

 1. Syntactically, the structure is the *complement* of some predicate (typically, the subject or object of a verb).
 2. Semantically, that complement is a proposition in the sense of an entity about which it is relevant, in context, to say that it is true or false. 

Often propositional complements are expressed by subordinate clauses with an infinitive (*ricordo [di averlo fatto]p*) or with a finite verb (e.g. *mi sembra [che sia controproducente]p*, *pensi [che sia magra]p*). Another frequent syntactic realization of propositional complements are anaphoric encapsulators (*[lo]p pensi veramente?*, *[l']p ha detto*). The propositions - indexed as "p" in the examples - are *embedded* under the predicate of the superordinate clause (in the examples: *ricordo*, *mi sembra*, *pensi*, *ha detto*). 

## 4.3.1. Introduction

When a lexical predicate that is part of the utterance’s propositional content instantiates an evidential frame with scope over an embedded propositional complement, two distinct assertive actions will be annotated: utterance as a whole and the utterance component containing the embedded proposition. The two values of the feature action-status (“utterance”, “utterance-component”) are used to distinguish the two actions. This procedure makes it possibile to associate distinct evidential resources to the embedded component and to the utterance as a whole.

The situation of double annotation differs from cases of propositional embedding that either do not instantiate an evidential frame (then a single assertive action whose content is the utterance as a whole will be annotated) or in which the embedding predicate functions as a propositional operator rather than as part of the propositional content (then a single assertive action whose content is the embedded proposition will be annotated).

The three cases of propositional embedding are discussed in the following order on this page:

- Identification of a single assertive action whose content p is the entire utterance
- Double annotation of an utterance and of an utterance component as realizing two distinct assertive actions
- Identification of a single assertive action whose content p is the embedded proposition

##  4.3.2. Identification of a single assertive action whose content p is the entire utterance

When a propositional complement is embedded under a predicate that is itself part of the utterance’s propositional content and does not instantiate an evidential frame, the entire utterance is annotated as a single assertive action. The feature action-status is assigned the value “utterance”. In the p field, the annotator will insert the complex proposition (superordinate structure + embedded proposition).

Structures with propositional complements can be classified as non-evidential on lexical-semantic grounds, i.e. when the embedding predicate does not denote a process of knowledge acquisition, and/or on pragmatic grounds, i.e. when the construction does not suggest the speaker’s assertive commitment to p.

Consider the following example:

###### Example "lampadario" (ev6b)
!["lampadario"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev6b_29_2_977_lampadario.png)

The highlighted utterance contains a propositional complement clause ("che sia un coso gigante"), which is embedded under the evaluative predicate "è bello".  Rebecca is both committed to the truth of the embedded proposition and to the truth of the assessment "è bello". However, it would not make sense to annotate two separate actions. Pragmatically, the embedded proposition is presupposed, rather than asserted, i.e. the speaker does not claim that the luster is big, but takes that for granted, as an already known and accepted proposition. At the lexical-semantic level, the predicate "è bello" denotes an evaluation, rather than a process of knowledge acquisition. The entire structure is used to perform one single assessment and, if present, information sources will regard that assessment as a whole.

The next example regards a pet rabbit which, according to the speaker’s sister, the speaker damaged (“conCIAto”) while applying a medical procedure. The annotated utterance (which is visible here in the "proper unit" field) consists in a matrix clause that denotes a speech event in the past and an embedded complement clause that contains the reported discourse:

###### Example “mi diceva che glielo avevo conCIAto.” (TIGR ev-4)
 ![“mi diceva che glielo avevo conCIAto.”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-8-conciato.png)

Annotation: <action.action-status=”utterance”/> <proper-unit="<<laughing> perché> [((laughs))] (0.27) [mi diceva che] glielo avevo conCI[Ato."> <p=”mi diceva che glielo avevo conciato”/>

Speech act verb constructions with present or past reference can instantiate a hearsay frame. However, in this case, the pragmatic conditions for such a use are not fulfilled:

- The verb is used in the imperfect (“diceva”), a narrative tense that does not suggest strong relations between the past event and the present moment of speaking.
- Within the story told, remembering what the sister said provides detail information that specifies the immediately preceding, more generic reference to the sister’s behaviour (“si era (.) anche arrabbiata”). This discourse relation of specification is established not with the mere content of what the sister said, but with the entire speech event, implying the speaker’s assertive commitment to the entire utterance rather than to the embedded content.
- The narrative context suggests a divergence of perspectives between the sister and the speaker.
- Since the embedded proposition evaluates an action realized by the speaker herself that can be considered to be situated within her own epistemic territory, it is unlikely that she recurs to hearsay information at its regard.

These various elements support an interpretation of the speech event in the past as an action of the storyline, while it seems unlikely that the speaker is committed to the truth of the embedded proposition and refers to the speech event as a source. The utterance is therefore annotated as a whole (<p=”mi diceva che glielo avevo conciato”/>). Its information source is, in this case, the speaker’s direct involvement in the speech event as an addressee, as underlined by the explicit pronoun “mi”.

## 4.3.3. Double annotation of an utterance and of an utterance component as realizing two distinct assertive actions

When a lexical predicate that is part of the utterance’s propositional content instantiates an evidential frame with scope over an embedded propositional complement, the utterance component containing the embedded proposition will be annotated as an assertive action alongside with the utterance as a whole. 

The embedded proposition is annotated as follows:
- select just the propositional complement with the mouse;
- report the entire utterance text in the "proper unit" feature;
- assign  the value “utterance-component” to the "action status" feature;
- write the embedded proposition in the "p" field.
- At least one evidential resource will be associated later in the annotation process, namely the embedding lexical predicate in the superordinate clause.

The entire utterance is annotated as follows: 
- select the superordinate clause with the mouse (the annotation must not overlap with the character string of the propositional complement);
- report the entire utterance text in the "proper unit" feature;
- assign  the value “utterance” to the "action status" feature;
- write the the complex proposition (superordinate clause + embedded clause) in the "p" field;
- Optionally, indicate evidential resources later in the annotation process.

Consider the following excerpt of a discussion between a mother (Valeria) and her son (Luca) about where to put the recording device. 

###### Example “Metterlo in tasca” (TIGR ev-5)
![“Metterlo in tasca”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev5_04_05)075_metterlo_in_tasca.png)

Luca’s mother tries to pin the recording device to her son's belt, whereas Luca himself finds that uncomfortable and tries to convince her to put it into his pocket. He argues that one of the researchers told him that was possible. Luca twice reports the researcher’s discourse, using the construction “ha detto”, which is part of both utterances’ propositional, directly challengeable content. He anticipates the discourse by means of a cataphoric pronoun (“l’”) and then makes it explicit by means of a complement clause (“che posso metterlo in tasca”). 

Please note that the propositional complement "l'" has been delimited as "l'ha" in this example: this is due to the fact that the level of granularity in this annotation procedure are _tokens_ (roughly: words) and that Inception does not treat the apostrophe as a token delimitator. So "l'" is not delimited as a token and cannot be selected separately with the mouse.

Luca asserts not only the entire utterances, but also, in both cases, the embedded reported discourse: he himself claims that it is possible for him to put the device into his pocket. The information source of the utterances that were assigned the action-status “utterance” is Luca’s direct involvement in the speech event as an addressee: Luca is certain that these things have been said to him by the researcher because he witnessed that discourse personally. No evidential resource is used to communicate this source. On the other hand, the information source of the embedded assertions expressed by utterance components, namely that it is possible to put the device into the pocket, is a reliable hearsay source: Luca is certain that he can put the device into his pocket because the researcher said so.

In the next example, Marica tells about two identical brooches Marcella and herself used to have and how Marcella used hers a lot and then lost it: 

###### Example “dopo lei ho visto che la utilizzava tanTISsimo; no?” (TIGR ev-4)
![“dopo lei ho visto che la utilizzava tanTISsimo; no?”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_lei-ho-visto-che-la-utilizzava-tantissimo-768x145.png)

Annotation 1: <action.action-status=”utterance”/> <p=”dopo lei ho visto che la utilizzava tantissimo”/> <p-form=”verbclause”/><br>
Annotation 2: <action.action-status=”utterance-component”/> <p=”lei la utilizzava tantissimo”/> <p-form=”complclause”/>

The perception predicate “ho visto” in the matrix clause of the highlighted utterance is part of the assertion’s propositional content, and so is the content of the embedded complement clause. Both informations are important for the storyline because they jointly explain why Marica decided to give Marcella her own brooch to replace the lost one: Marcella had used her brooch a lot and Marica knew about that at the time by direct observation. Simultaneously, the knowledge thus acquired by Marica in the past is still valid in the present (an interpretation that is compatible with the passato prossimo chosen here). The construction instantiates an evidential frame of direct experience, which underlines the certainty of the embedded p=”la utilizzava tanTISsimo” and functions as a booster together with the superlative “tantissimo”, the focus accent “TIS” within the latter and the confirmation-seeking final discourse marker “no?”. Double annotation allows to represent both assertive actions in their own right and to represent the fact that the matrix clause is an evidential resource for the embedded clause.

## 4.3.4. Identification of a single assertive action whose content p is the embedded proposition

Syntactic embedding structures in which the asserted information is the embedded proposition and the superordinate clause mainly functions as a semantic/pragmatic operator will be classified as “utterances” and p will be identified with the embedded proposition. When the superordinate clause indicates an information source for p, that source will be annotated as a lexical evidential resource; otherwise (when it has an epistemic meaning without evidential components) it will be ignored.

The following example is taken from an interaction between a tutor in architecture and a student. The participants discuss the student's building project, which is pinned to a wall, while the tutor is drawing corrections and alternative ideas on a semi-transparent tracing paper put over the original project:

###### Example “ma mi sembra che te:, quello l'hai imparato bene;” (TIGR ev-17c)
![“ma mi sembra che te:, quello l'hai imparato bene;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17c_00_19_58_081_imparato_bene.png)

At the beginning of the excerpt, the tutor formulates a general rule regarding the creative process in architecture. The main content is not expressed verbally, but can be inferred from an action (not described in the transcript) that is performed jointly by the participants simultaneously with the spoken discourse and during the 3.43 seconds long pause: together, they take down the current tracing paper and replace it by a new one. The content of the maxim therefore is inferable as being roughly 'in architecture, you constantly review and change your drawings'. In the highlighted utterance, the tutor asserts that the student has learnt enough, up to now, to know that maxim by herself; this might even be one reason for the tutor to leave the main part of the maxim implicit. The asserted content p is expressed by a complement clause ("che te quello l'hai imparato bene"). P is embedded under the evidential predicate "mi sembra", which here indicates an inference based on direct perception. The tutor directly experiences the student's skills when changing the tracing paper, infers the student's experience and expertise from that, and uses the evidential marker to make the process of knowledge acquisition explicit. This information however remains in the background. One single action is therefore annotated, whose content is the embedded proposition. 

In the next example, too, an evidential construction (“si vede che”) is used to indicate the speaker's sources as background information that accompanies the main asserted content (“vi comportate bene”). 

###### Example “si vede che vi comportate ↑bene;” (TIGR ev-4)
![“si vede che vi comportate ↑bene;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-3-vi-comportate-bene.png)

Annotation: <action.action-status=”utterance”/> <properunit="si vede che vi comportate ↑bene;"/> <p=”vi comportate bene”/> <p-form=”complclause”/>

The source of knowledge here is an inference: from the fact that a friend has offered dinner to Marica and a group of other people ("ieri ci ha offerto la cena a tutti"), Marcella concludes that the group must have been behaving well ("↑bene", such as to merit the dinner as a reward). The presence of an inferential process is made explcit by "si vede che", which has no visual component here. When used with this meaning, "si vede" cannot bear focus accent and cannot be challenged (A: si vede che p – ?B: no, non si vede). A single assertive action is annotated and "si vede che" will be annotated as a lexical evidential resource within that action.

In the next example, the superordinate clauses (“credo che”) behaves similarly to the preceding lexical evidential constructons and is therefore not considered to be part of the propositional content. It will be categorized as expressung a quite generic 'subjective' and 'índirect' source of knowledge.

###### Example “credo che fosse un’ex segretaria, che <<all> poi è andata in ↑pensione e ha cominciato a fare la cuoca;>” (TIGR ev-4)
![“credo che fosse un’ex segretaria, che <<all> poi è andata in ↑pensione e ha cominciato a fare la cuoca;>”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-6-cuoca.png)

Annotation: <action.action-status=”utterance”/> <p=”era un ex segretaria che poi è andata in pensione e ha cominciato a fare la cuoca”/> <p-form=”complclause”/>

In the last example of this chapter, the participants are observing that one of them, Marica, looks like the actress Angelina Jolie. The highlighted utterance “↑ma è vero che ci somigli un po’.” contains a main clause (“è vero…”) and an embedded clause introduced by the complementizer *che*, which expresses a proposition and has subject function in the main clause. The construction “è vero”, which states the truth of the embedded proposition, does not indicate a process of knowledge acquisition. Both the main clause and the embedded clause have the same information source, which in this case is probably (comparative) direct perception, but is not marked explicitly. "È vero" here is simply ignored, i.e. it appears in the annotated text and in the "proper unit" field, but neither in p nor as an evidential resource.

###### Example “↑ma è vero che ci somigli un po’.” (TIGR ev-4)
!["è vero che ci somigli un po'"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-ci-somigli-un-po.png)

Annotation: <action.action-status=”utterance”/> <properunit="↑ma è vero che ci somigli un po’."/> <p=”che ci somigli un po’”/>

