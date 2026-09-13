# Chapter 5.1. Form of the propositional content p

## 5.1.1. Overview

We describe the syntactic form of the propositional content p using predefined categories ("tags"). These can be chosen from a dropdown menu of the p-form feature.

###### Table 5.a. Tag set to annotate the feature p-form
Code	| Full name |	Description |
| ---------- | --------- | ---------- |
verbclause |	Verbal clause |	Main clause with finite  verbal predicate |
verblessclause |	Verbless clause |	Main clause without any verbal predicate |
complclause |	Complement clause |	Subordinate clause introduced by the complementizers _che_ or (rarely) _come_ |
infclause |	Infinitive clause |	Subordinate clause with infinitival predicate |
smallclause |	Small clause |	Predication realized by the subject/object of a main verb and a noun/adjective phrase.|
np |	Noun phrase |	Noun phrase expressing a propositional content |
encaps |	Encapsulator|	Full noun phrase or pronoun standing in an anaphoric/cataphoric relation with a preceding/following proposition|
zeroanaph|	Zero anaphora|	Empty position projected by a syntactic structure, which refers back to an antecedent proposition|
resppart|	Response particle|	Response particle that follows a preceding propsition|

In section 5.1.2. below, we explain these categories in greater detail and illustrate them with examples.

## 5.1.2. How to annotate p-form
### Verbal clause

We annotate the form of p as a verbal clause when the structure is a main clause containing a finite verb. This is the case in some examples discussed in previous chapter, such as the following  (finite verbs are signaled by the abbreviation "fv"):

- [example "su dieci patate, una l’ha pelata lei." (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-dieci-patate.png): "[...] una l'[ha pelata]fv lei"
- [example "oggi facciamo le signore." (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-facciamo-le-signore.png): "oggi [facciamo]fv le signore"
- [example "lampadario" (TIGR ev6b)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev6b_29_2_977_lampadario.png): "[è]fv  bello che sia un coso gigante"
- [example "mi diceva che glielo avevo conCIAto.” (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-8-conciato.png): "mi [diceva]vf [...]"

Here's a further utterance, which contains the finite verb "son":

###### Example “ci son le telecamere,” (TIGR ev-4)
![“ci son le telecamere,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_ci-son-le-telecamere-768x98.png)

Annotation: <action.action-status=”utterance”/> <action.p=”ci son le telecamere”/> <action.p-form=”verbclause”/>

### Verbless clause

Spoken utterances often lack a verb (for spoken Italian see Cresti 1998: _enunciati nominali_; Giordano & Voghera 2009, Sammarco 2021: _frasi senza verbo_; Cresti & Moneglia 2005: _verbless utterance_). Then usually a predicative relation can be inferred easily, for example because a relevant semantic relation was used in the immediately preceding co-text and can be re-used in the current utterance.

Consider this example (cf. also [chapter 4.1.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-4.1.-Delimiting-utterances)):

###### Example “comparatistica, (-) uno,” (TIGR ev4) 
![“comparatistica, (-) uno,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-comparatistica-uno.png)

The utterance "dopodiché- comparatistica, (-) uno," does not contain any verb. Since however "comparatistica uno" continues a list of subjects that was opened by "abbiamo avuto lezione di", a similar predicate can be considered relevant for the current utterance.

Verb ellipsis is common also in answers to questions:

###### Example “molto larghe,” (TIGR ev-5)
![“molto larghe,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_molto-larghe.png)

Annotation: <action.action-status=”utterance”/><action.p=”molto larghe”/> <action.p-form=”verblessclause”/>

Valeria's question "ti vanno larghe" (referring to her son's shoes) contains a construction with a finite verb: "ti vanno". The highlighted answer by Luca, on the other hand, contains only adjective clauses. They however fit the syntactic pattern established by the question, making it superfluous for Luca to explicitly utter a verb.

### Complement clause

Some examples of this category can be found in the preceding chapters of this annotation guide:

- [example “vero che noi possiamo stare sedute-“ (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Examle-vero-che-noi-possiamo-stare-sedute-768x632.png): "[che noi possiamo stare sedute]complclause"
- [example "ma mi sembra che te:, quello l'hai imparato bene;” (TIGR ev17c)"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17c_00_19_58_081_imparato_bene.png): "[che te quello l'hai imparato bene]complclause"
- [esempio "Metterlo in tasca" (TIGR ev5)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev5_04_05_075_metterlo_in_tasca.png): "[che posso metterlo in tasca]complclause"
- [example “dopo lei ho visto che la utilizzava tanTISsimo; no?” (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-la-utilizzava-tantissimo.png): "[che la utilizzava tanTISsimo]complclause"
- [example “si vede che vi comportate ↑bene;” (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-3-vi-comportate-bene.png): "[che vi comportate bene]complclause"
- [example “↑ma è vero che ci somigli un po’.” (TIGR ev4)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-ci-somigli-un-po.png): "[che ci somigli un po']complclause"

N.B. On the pragmatic level, some of the listed complement clauses are annotated as utterance components, i.e. actions that are distinct from the assertion of the entire embedding utterance. More often, they constitute the propositional content of one single utterance, while the embedding predicate will be simply annotated as an evidential resource or will be ignored (see [chapter 4.3.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-4.3.-Utterance-components)). 

### Infinitive clause

P is expressed as an infinitival subordinate clause. The verb is an infinitive, the subject is zero, and the clause can either be introduced by _a_ / _di_ or lack an introducing element. 

In the following example, the form of p is an infinitive clause that is the object of the evidential predicate "ricordo" and is introduced by "di". The subject of the infinitive clause is co-referential with the subject of the main clause, "io":

###### Example “io ricordo di averla presa,” (TIGR ev-4)
![“io ricordo di averla presa,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev4_00_21_50_104_ricordo_di_averla_presa.png)

Annotation: <action.action-status=”utterance”/> <p=”io ricordo di averla presa”/> <p-form=”verbclause”/><br> <p=”l’ho presa”/> <p-form=”infclause”/>

For convenience, we also range constructions with modal verb + infinitive in this category. 

Consider the following example with epistemic _dovere_:

###### Example “deve aver chiesto di avere una figlia un po’ specia:[le.]” (TIGR ev-4)
![“deve aver chiesto di avere una figlia un po’ specia:le.”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev4_00_38_31_113_figlia_un_po_speciale.png)

Annotation: <action.action-status=”utterance”/> <action.p=”ha chiesto di avere una figlia un po’ speciale”/> <action.p-form=”infclause”/>

Carola has just told a childhood story about her insisting with her mother to fix a chocolate easter bunny's ears. As a concluding comment, she presents her behavior as very unusual and pities her mother. She then jokingly offers a possible explanation of her character and behavior: surely, before she was born, her mother had asked to have a daughter that would be 'a bit special'. This hypothesis is evidentially marked by "deve", which expresses an inferential source. The propositional content has the form of an infinitive clause and is directly embedded under "deve", without any introducing element: "[aver chiesto di avere una figlia un po' speciale"]inf. The zero subject of the infinitive clause is co-referential with the subject of "deve" and refers to Carola's mother.

Another modal verb that can have evidental readings in combination with an infinitive is _sembrare_. Consider this weak assertion by a student during an interaction with his professor:

###### Example “mi sembra di averlo:, <<dim> (capito giusto),>" (TIGR ev17d)
!["mi sembra di averlo capito giusto"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev17d_01_07_05_108_capito_giusto.png)

The highlighted utterance illustrates the _sembrare_ + experiencer + _di_ + infinitive construction. The propositional content of the utterance is 'I have understood it correctly'; the verb is an infinitive ("aver capito") and the zero subject is co-referential with the experiencer "mi" expressed in the main clause.

### Small clause

"Small" clauses are embedded clauses that attribute a nominal/adjectival predicate to a subject, but lack a copula, i.e. a verb to express the predicative relation. This category is well-established in approaches inspired by Generative Grammar, while it differs slightly from the way structures with nominal predicates are analyzed in the Italian grammatical tradition. 

The most frequent small clause construction that is relevant here is the evidential use of _sembrare_ with a nominal predicate. It is illustrated by the following example taken from a restoration class that takes place hands-on in a small church. The professor observes an area of a fresco retouched by the student Daniele and assesses it as being a little too dark:

###### Example “mi sembra:: un po' TANto scuro. o sbaglio.” (TIGR ev9)
!["tanto scuro"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev9_01_52_06_033_tanto_scuro.png)

"Mi sembra" here indicates an inferential source with a strong perceptual component, roughly meaning 'from what I can see, I conclude that...'. Semantically, it is external to the propositional content. In this case, this becomes evident if we consider the addition of "o sbaglio" ('or am I mistaken'): the possible error does not regard the perceptual evidence or the fact that an inference is drawn from it, but the question if the area in question is a little too dark or not. The syntactic analysis of the propositional content as a small clause well accounts for the separation between the propositional content ('the area is a little too dark') and the expression of the source. It postulates both a zero subject and a zero verb:

- mi sembra [[0]NP [0]V [un po' tanto scuro]AdjP]smallclause

and is semantically equivalent (and structurally similar) to a construction with a _che_-complement clause:

- mi sembra [che [0]NP [sia]V [un po' tanto scuro]Adj]complclause.

Small clauses also occur as objects of evidential verb forms, a syntactic structure that is described as "complemento predicativo dell'oggetto" in the Italian grammatical tradition. Consider the following construction found in an interview with a teacher:

###### Example “che ritengo::: (.) buono: e ottima:le,” (TIGR ev16)
!["che ritengo buono e ottimale" (TIGR ev16)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev16_00_03_32_675_buono_e_ottimale.png)

The propositional content p is '(this method) is good and optimal' and "ritengo" is used evidentially to mark this statement as a personal opinion - a stabilized result of personal repeated experience and inference. Syntactically, p is embedded as an object under the construction "ritengo". The relative pronoun "che" is simultaneously object of the verb "ritengo" and subject of the small clause, which in the following analysis is represented by doubling that constituent (NP with index i):

- [che='il metodo']NPi [0]NP [ritengo]V [[0='il metodo']NPi [0]V [buono e ottimale]AdjP]smallclause.

As in the _sembrare_ construction discussed above, this analysis underlines the similarity of the construction with the embedding of a _che_-complement clause:

- [0]NP [ritengo]V [che [il metodo]NP [sia]V [buono e ottimale]AdjP]complclause.

Another verb that can take object small clauses is _vedere_, as in this case, where an interviewee expresses her opinion about the Italian politician Mario Draghi:

###### Example “lo vedo una persona seria")
!["persona seria" (TIGR ev3](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev3_00_32_40_943_persona_seria.png)

The propositional content p is 'Mario Draghi è una persona seria' and "vedo" has a similar evidential meaning as "ritengo" in the previous example. Here's a possible syntactic analysis representing p as a small clause:

- [0]NP [lo]NPi [vedo]V [[0]NPi [0]V [una persona seria]NP]smallclause.

### Noun phrase

In rare cases, the propositional content p could be expressed by a noun phrase.

### Encapsulator

Encapsulators are anaphrical or cataphorical noun phrases that refer to entire propositions or larger portions of discourse. They can be full noun phrases (e.g. "questo fatto", "questa idea") or pronouns (e.g. "ciò", "tutto questo", "lo"). 

Encapsulators can express the propositional content of an utterance component, as in this example (for technical reasons, the entire first part of the utterance was selected in Inception, but the 'component' that expresses p is just the pronoun "l'"):

###### Example “[eh me l'ha detto]” (TIGR ev4)
!["eh me l'ha detto" (TIGR ev4](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_eh-me-lha-detto.png)

Annotation: <action.action-status=”utterance-component”/> <action.p=”è marica la responsabile di tutto questo”/>
<action.p-form=”encaps”/>

The pronoun "lo" refers back to the proposition "è Marica la responsabile di tutto questo", uttered in the immediately preceding co-text. 

Encapsulators occur also in utterances annotated as single utterances:

###### Example “Malesia" (TIGR ev11)
!["Malesia" (TIGR ev11)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev11_01_00_21_270_Malesia.png)

"Lo" refers back to the proposition 'all'interno della malesia delle filippine non ci sono quattro lingue nazionali'. It represents the propositional content of what was annotated as a single utterance, without double annotation, because the only asserted content is about the languages of Malaysia and not about the speaker's thinking; "non penso" merely provides evidential background information. N.B. This is a case of negation raising: 'non penso p' is semantically equivalent to 'penso non p'. The polarity inversion appears in the way p is made explicit.

### Zero anaphora

This category is quite similar to the encapsulator category. The only difference is that the encapsulator is a zero pronoun, i.e. has no surface form. It can however be inferred based on the embedding verb's valence and argument structure.

In the following example, "immagino" is used as an evidential construction with scope over a zero anaphora:

###### Example “eh ma im- (-) im[magino;]” (TIGR ev-4)
![“eh ma im- (-) immagino;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_eh-ma-immagino-768x92.png)

Annotation: <action.action-status=”utterance”/> <action.p=”mi fa ancora male”/> <action.p-form=”zeroanaph”/>

_Immaginare_ generally requires an object. In the highlighted utterance, the object has no surface realization, but can be inferred based on the verb's valence. Semantically, it refers back to an antecedent proposition ("mi fa ancora male") uttered by the interlocutor in the preceding turn. 

The next utterance shows Marica's protest against the accusation "è Marica la responsabile di tutto questo" we saw earlier in this chapter. A zero subject is used to refer to the rejected proposition:

###### Example “[non è vero.]” (TIGR ev-4)
![“[non è vero.]”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_non-e-vero.png)
Annotation: <action.action-status=”utterance”/> <action.p=”marica non è la responsabile di tutto questo/> <action.p-form=”zeroanaph”/>

Note that "non è vero" is not considered an evidential construction. It will be ignored in the annotation, except for the polarity inversion caused by it, which appears in the way p is made explicit.

### Response particle

Italian terminology: _profrasi_ (Bernini 2010), _segnali discorsivi di accordo/disaccordo_; _conferma/mancata conferma_ (Bazzanella 2010), _particelle di replica_ (Andorno 2016)

###### Example “sì;” (TIGR, ev-5)
![“sì;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_si.png)
Annotation: <action.action-status=”utterance”/> <action.p=”le scatole con tutte le mie cose vecchie le mie agende sono giù”/> <azione.p-form=”resppart”/>

###### Example “esatto.” (TIGR ev-4)
![”tua mamma ha ceduto”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Esempio_esatto-768x76.png)
Annotation: <action.action-status=”utterance”/> <action.p=”tua mamma ha ceduto”/> <action.p-form=”resppart”/>

# Chapter 5.2. Making p explicit

The propositional content p of an assertive action can take different forms and annotators’ interpretations at this regard may diverge. Divergent interpretations may influence the annotation of information sources as well. It is important to make p explicit in order to detect sources of disagreement and develop intersubjectively valid procedures to identify p. Therefore, the procedure requires annotators to rewrite p in a dedicated field by formulating a declarative sentence with the following properties, which may require a transformation of the original utterance:

 - contains a verbal predicate;
 - does not contain hesitations or self repair;
 - does not contain annotators' comments;
 - does not contain final question tags (e.g. final _vero_, _no,_);
 - does not contain any evidential marking;
 - does not contain any epistemic modal marking;
 - may contain non epistemic modal verbs (e.g. deontic _devo_), whereas epistemic modal verbs need to be considered epistemic modal marking and will therefore be canceled;
 - may contain non evidential instances of the conditional form (e.g. _se piovesse non usciremmo_ > [se piovesse non usciremmo]p), whereas the reportive conditional will be considered an evidential marker and will therefore be canceled (e.g. _secondo lui sarei ingrata_ > [sono ingrata]p;
 - likewise, does not contain epistemic/evidential instances of the future and imperfect;
 - does not contain discourse markers.