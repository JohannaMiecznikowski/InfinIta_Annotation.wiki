# 3. Annotation scheme

## 3.1. Conceptual architecture
#### Diagram: Conceptual architecture of the annotation scheme
![](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/65b682a699d0100975626c6d?mode=render =600)
## 3.2. Scheme components
The conceptual architecture summarized in the [diagram](https://osf.io/8cvzx/wiki/Chapter%203.%20Annotation%20scheme/#Diagram_Conceptual_architecture_of_the_annotation_scheme_5) above is implemented in Inception using the following components:
- one single annotation layer ("action");
- a set of string features, i.e. features that take strings of characters as their values;
- values to be attributed to features
  - via free text fields that allow to comment on a resource or report elements of the transcript text in normalized form;
  - via tagsets that are specifically tailored to one feature;
  - via tagsets that can be used across features;
- conditions of visualisation that influence the set of features visible to the annotator and the order in which tags appear in dropdown menus.

## 3.3. Features to describe utterances

Utterances of the assertive family are identified by selecting a stretch of transcript text in the "action" layer and by categorizing it either as an "utterance" or as an "utterance component". Chapter 4 of this guide explains how to delimit an utterance, how to decide if it is assertive, and how to distinguish between utterance and utterance component.

#### Table: Features to describe utterances
Name |Mandatory |Values | Input method
---|---|---|---|
_Text_ |yes |Free text |Select a passage in the document |
_Proper unit_ |yes |Free text |Copy-paste text from "text" field and/or from transcripts opened in separate editor|
_Action status_ |yes |_Utterance_, _Utterance component_ |Binary tagset |

The optional "proper unit" feature is part of a work-around to deal with two cases in which it is difficult to produce continuous, non stacked annotations (cf. chapter 1.4.). To minimize the risk of stacked annotations, sometimes only part of the utterance should be annotated directly in the text, whereas the entire utterance text is reported using the optional "proper unit" feature. More details are given in chapters 4.1. and 4.3.

## 3.4. Feature to describe the propositional content

The propositional content of an annotated utterance is reformulated as an affirmative sentence in a free text field.

## 3.5. Features to describe the form of evidential resources

### 3.5.1. Basic semiotic classification

We assume that participants can use one or more resources, or to indicate their sources of knowledge for a given propositional content p ("source packages" = _sp_, combining various formal and conceptual features). These resources can be of different semiotic types. The semiotic type is annotated using a predefined tagset.

The semiotic type influences how a resource becomes manifest in interaction and how speakers relate them to the propositional content. _Verbal_ evidential means become manifest in discourse and are related to a content p by syntactical relations, discourse cohesion, concomitance and/or adjacency. _Multimodal_ means mainly become manifest to interlocutors through the visual and tactile perception of bodily conduct and are related to a content p by temporal concomitance or adjacency. Evidential _implicit conent_ (entailments and implicatures) do not become manifest in discourse and are related to a content p merely by a mental process of inferencing.

In this annotation, only resources that become manifest simultaneously with the annotated utterance are taken into consideration. When it comes to verbal means, this implies that textual strategies such as argumentation and evidential framing (cf. Miecznikowski 2016, Battaglia 2025) are not annotated. Also, only implicit evidential content is taken into consideration that interlocutors are likely to infer on the basis of the propositional content alone.

#### Table: Features to categorize the semiotic type of evidential resources
Name|	Description|
---|---|
_implicit_|The propositional content constrains the range of possible information sources. |	
_multimodal_	|The speaker makes a gesture and/or bodily displays attention towards an element of the situation and this procedure is interpretable as the speaker's gaining information about the content p.|
_verbal_| The speaker signals a source type by using a  morpheme, lexical expression or construction that bears a morpho-syntactic relation to p.|

The annotation interface lists one possible implicit resource / _sp_, four possible verbal _sp_ and one possible multimodal _sp_. The presence or absence of each _sp_ must be annotated by choosing one of the two boolean values "yes" vs. "no". The "yes" choice makes further features appear.

### 3.5.2. Further categorization of implicit evidential content

The list of possible evidential entailments and implicatures is long. The InfinIta annotation considers only two types based on particularly clear, and frequent, semantic _triggers_ in the utterance's propositional content: 

#### Table: Features to categorize the triggers of implicit evidential resources
Name|Value|	Description|
---|---|---|
_trigger_|_non_factual_|  The state of affairs described by p is non factual (future, irrealis). It is impossible for the speaker to experience, or have experienced, that state of affairs directly, and hence non-factuality entails evidential indirectness (cf. 6.2.).
_trigger_| _s_role_in_event_| The speaker is a participant in the state of affairs described by p (typically an agent, patient, beneficiary or experiencer). This can trigger various evidential directness implicatures (cf. 6.2.) |

### 3.5.3. Further categorization of the form of multimodal evidential resources

The form of multimodal evidential resources are described in a free text field. Moreover, the _form_ feature must be assigned one of two values, depending on whether or not a particularly obvious bodily movement is carried out by the speaker to signal a particular zone of the environment or carry out a conventional gesture.

#### Table: Features to describe the form of multimodal evidential resources
Name |Values |Description|
---|---|---|
_description_ | Free text| Describe the bodily resources  used by the speaker to display a way of acquiring knowledge
_form_|_no_highlight_| A relevant object in the situational context is evidently in the speaker's perceptual field, but the speaker does not make specific evident movements to display his or her attention towards it
_form_|_yes_highlight_| The speaker either makes a specific movement to signal his or her attention towards a relevant object in the situation (e.g. turning the head, pointing, walking towards the objet, showing it to H) or makes a conventional gesture to stage knowledge acquisition (e.g. air quotes or a thinking posture)

### 3.5.4. Further categorization of the form of verbal evidential resources

Verbal evidential resources are reported in the _unit_ field and categorized morpho-syntactically attributing one of four values i the _form_ field.

#### Table: Features to describe the form of verbal evidential resources
Name |Values |Description|
---|---|---|
_Unit_|Free text | Report the lexical unit or construction. In the case of affixes, write their name _cond_ ('conditional'), _EF_ ('epistemic future')
_Form_| _ctp_| Complement taking predicate, mostly constructions with evidential verbs with scope over the utterance part expressing p, including raising verbs such as _sembrare_
_Form_| _morph_ | Grammatical affix, mainly the conditional form and the epistemic future
_Form_| _sat_| Adverb or discourse marker without syntactic government relations with the utterance part that expresses p (_satellite_)
_Form_| _v_mod_ | modal verb (_dovere_, _potere_)

## 3.6. Features to describe the conceptual content of evidential resources

We assume that evidential resources instantiate evidential frames (Miecznikowski 2020, Battaglia & Miecznikowski in press). An evidential frame describes how the speaker has acquired the piece of knowledge p, detailing the type of process, aspectual properties, the possible extension of the experiencer to further people besides the speaker, and the temporal coordinates of the process. Evidential resources can be more or less specific. The annotation scheme therefore allows annotators to choose features at various levels of specificity. 

#### Diagram: Conceptual features of evidential frames (also see the [mindmeister version](https://mm.tt/map/2810235297?t=GqQhfpjHwF))
![Conceptual features](https://mfr.osf.io/export?url=https://osf.io/download/bmqk6/?direct=%26mode=render&format=2400x2400.jpeg)