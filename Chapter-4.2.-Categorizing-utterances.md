# 4.2. Categorizing utterances

## 4.2.1. Definition of assertive actions

The InfinIta annotation procedure considers only utterances that realize actions in which knowledge is at stake, i.e. participants take an epistemic stance. Knowledge is considered here as composed of propositional descriptions of states of affairs in the world that can be assessed as to their truth. Important actions in this domain are the following: interrogative actions by which participants seek to obtain knowledge, assertive actions by which participants share their own knowledge with others, replies by which participants acknowledge knowledge asserted by others. In these kinds of actions, since knowledge is at stake, procedures of knowledge acquisition become relevant. 

Within this domain, the InfinIta annotation procedure focuses on assertive actions. Clearly interrogative actions (especially constituent questions) or replies that lack any assertive commitment by the speaker (e.g. a reply such as stand alone _ah_) are not annotated.

Assertive actions are actions in which a speaker presents (and can be held accountable for presenting) an explicit verbal content as a piece of knowledge, with at least a minimal degree of confidence about its being true. Assertive actions include a wide range of semantic types (including descriptions, narrative reports of experience, predictions, explanations, hypotheses, assessments, expressions of opinion, deontic utterances in a declarative form) and can occur in various sequential positions.


## 4.2.2. Challengeability test
In order to decide if a given utterance is assertive or not, the annotator can imagine an interlocutor’s challenging response. If it is possible to react by referring explicitly to _truth_ and to _sources of knowledge_ (also: _information sources_, _evidence_), the utterance is likely to be assertive:

- Case A: It is unclear which information sources the speaker has for p. If the action can be challenged by claiming it is not true (“non è vero”, “A me non sembra”) or by requesting _evidential specificaton_ (“Come lo sai?”, “Perché lo pensi/supponi?”), it is likely to be assertive.
- Case B: The speaker presents p and his/her sources are explicitly indicated or inferable from the context. If the action can be challenged by claiming it is not true (“non è vero”, “A me invece non sembra”) or by questioning the sources' reliability (“How should she know?” / “Rumours can be false” / “Your sight could have fooled you” / “That’s no sound reasoning” etc.), it is likely to be assertive.

In the following interaction between a mother (Valeria) and her son (Luca, who participates only non verbally), the test fails because the point of the mother’s discourse is not to share knowledge (which can be “known” or “supposed” as a result of some socially agreed-upon procedure of knowledge acquisiton), but to make her son perform a series of actions. 

###### Example “scarpe” (TIGR ev-5)
![“scarpe”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-7-1024x218.png)

If Luca wanted to challenge his mother’s requests, he could do so by referring for example to conflicting desires (“Non voglio”) or obstacles (“Adesso non posso”) or by requesting a justification (“Perché?”), while it would be irrelevant to refer to knowledge, truth or sources. 

## 4.2.3. Discriminating assertive and non assertive actions in context

### Constituent questions

Interrogative actions in which the speaker requests information and cannot be held accountable for having explicitly claimed any proposition to be true, or at least possibly true, will not be annotated. The set of clearly interrogative, non assertive utterances includes first and foremost constituent questions (=wh-questions), by which speakers ask the interlocutor to identify a participant or circumstance of a given state of affairs. In Italian, constituent questions have an easily recognizable interrogative morpho-syntax, namely the use of, usually sentence-initial, interrogative pronouns. That syntax signals an unknowing stance regarding the identity of the referent in focus and therefore constituent questions will not be annotated:

###### Example “e a PLACE6, dove sta=dove dove abiti?” (TIGR ev-4)
![“e a PLACE6, dove sta=dove dove abiti?”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-9-zona.png)

A well-known property of this question type is that, while focusing on the constituent, speakers presuppose the remaining information about the state of affairs in question. In "e a PLACE6, dove sta=dove abiti?", for example, Marcella presupposes that it is true that Carola lives at PLACE6, i.e. present that information as known to themselves and to the interlocutor. The InfinIta annotation procedure ignores the speaker’s knowing stance with regard to that information. It focuses on the main explicit component of the action, which the speaker most clearly can be held accountable for. In these cases, the most prominent function of the action is to request information and the utterance is therefore not annotated.

### Polar (yes/no) questions

In Italian, polar questions (yes/no questions) are not syntactically marked. Sometimes they have a recognizable interrogative intonation contour. Besides intonation, context plays a crucial role for their interpretation, especially epistemic access, primacy and responsibility (Stivers, Mondada, Steensig 2011): polar questions are likely to be formulated by speakers who do not have knowledge about the topic at talk and addressed to speakers who possess more knowledge. If, on these grounds, the annotator concludes that the speaker does not assert a piece of information, but is attempting to obtain information by means of a polar question, he/she will NOT annotate the utterance. 

Because of the speaker’s lack of assertive commitment, it is usually inappropriate to respond “non è vero”/”a me invece non sembra” to a polar question. However, differently from constituent questions, polar questions tend to pass the [challengeability test](#422-challengeability-test) when it comes to requesting evidential specification: it is possible to respond “perché lo pensi” to a polar question. Such a reaction retrospectively displays an interpretation of the utterance as weakly asserting an answer to the question (_yes_ or _no_, depending on how the question is phrased); the interrogative element of the utterances is then interpreted as a request for confirmation (see the next section), rather than as a request for information. The test shows that polar questions and confirmation requests are pragmatically quite similar. Despite this affinity, the annotator should treat polar questions as simple information requests if 
- contextual factors and intonation suggest that the speaker takes an _un-knowing stance_ (or _K- stance_, as opposed to _K+ stance_);
- the speaker does not add any linguistic means that are typical for confirmation requests (see the next section); 
- and co-participants do not give clear signs of interpreting the utterance as a weak assertion.

Polar questions can be found for example in interviews, such as the following, where the interviewer is asking for an information that regards the interviewee personally and immediately obtains an answer:

###### Example "insegnato" (TIGR ev14)
![“insegnato”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev14_07_31_540_insegnato.png)

In the next example from a table conversation, Alessandro asks if a certain dish is spicy (“è piccante?”). He prepared the dish, but does not underline he tried it and, rather, politely attributes the knowledge to assess its taste to his interlocutors. He pronounces the utterance with markedly rising intonation and does not add any linguistic structures that suggest assertive commitment and/or knowing stance. Marcella responds negatively, adding an evidential specification immediately afterwards (“io l’ho assaggiata prima,”), which confirms she possesses the necessary knowledge to answer Alessandro’s question. Her turn is interpretable both as a disconfirmation and as simply a negative answer to an information request. Based on intonational factors and on the particular asymmetry of epistemic access – through tasting – that Alessandro and Marcella jointly enact, “è piccante?” has been considered a polar question and therefore has not be annotated. 

###### Example “è piccante?” (TIGR ev-4)
![“è piccante?”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-12-768x129.png)

In the next example, Carola addresses Marica an utterance (“hai fatto vedere, cosa ho:; (.) dove siamo andate ieri; con; (-) i ↑WAFles;”) that does not have a markedly interrogative intonation contour, but should be interpreted as a polar question for two reasons. On one hand, the agent of the described action is Marica, the addressee, who therefore has more knowledge than Carola with respect to that action. So it is more likely for Carola to ask Marica about what she (Marica) did than to inform Marica about what she (Marica) did. On the other hand, the polar question allows Carola to check if the news she is about to tell is likely to be known to the co-participants or not, and in this way to prepare the news she is about to tell. The utterance "hai fatto vedere, cosa ho:; (.) dove siamo andate ieri; con; (-) i ↑WAFles;" can fulfill this checking function if it is interpreted as a polar question. An assertive interpretation of the turn is not completely incompatible with that checking function, but would display Carola’s conviction that the news is already known and suggest that she does not want to tell it, which hardly fits a context in which she herself takes the initiative to bring up the topic. All in all, the interpretation as a polar question seems more straightforward here and that’s why this utterance has not been annotated as an assertive action. 

###### Example “hai fatto vedere, cosa ho:; (.) dove siamo andate ieri;” (TIGR ev-4)
![“hai fatto vedere, cosa ho:; (.) dove siamo andate ieri;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-10.png)

### Confirmation requests

Confirmation requests are weak assertions that the speaker requests the interlocutor to confirm. They will be annotated as assertive actions.

The request component of these actions is similar to the request component of questions and can be more or less explicit. The examples below show three common formats: the construction *(è) vero che* (example “vero che noi possiamo stare sedute“), the use of an evidential resource that suggests the speaker's partial knowledge of the information (example “ma quindi ↑tu hai ancora l’abbonamento dell’autobus;“), and the use of utterance final particles such as *no* or *vero*. 

The following interview excerpt shows a confirmation request marked by _no_,which has been annotated as an assertive utterance. _No_ is utterance final, even if in this particular case it is followed by an increment (see chapter 4.1.4., _Increments_). If the interviewer did not add this discourse marker, her utterance could be interpreted as a yes/no question, mainly because of context: mountain rescue is a topic about which the interviewee - being directly involved - can be supposed to have more knowledge than the interviewer and so it would be natural for the interviewer to take a completely unknowing stance. The marker _no_, however, shows that the interviewer has some reasons of her own to believe that the activities of the mountain rescue were halted during the pandemic. So she is requesting Monica to confirm that assumption, rather than asking her interlocutor in a neutral way to decide between _yes_ and _no_. 
 
###### Example "soccorso alpino" (TIGR ev8)
![“soccorso alpino“](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev8_10_14_688_soccorso_alpino.png)

The second example is a conversation that took place at the beginning of a gathering at Marcella’s home. Marica is an old friend of Marcella’s, whereas Carola meets Marcella for the first time. Upon Carola’s request, Marica assures her that she need not help the host (Marcella) and Marica’s partner Alessandro who prepared some dishes, but may sit down at the table; the permission she gives to Carola (“sì”, “sì=sì tranquilla.”) is based on a reasoning about Marcella’s usual behaviour, reported at the beginning of the excerpt. Marica has more knowledge on the topic than Carola, but Marcella has even more because she knows what needs to be done in that moment and she knows her own intentions, so Marica addresses her a request for confirmation (marked). 

###### Example “vero che noi possiamo stare sedute-“ (TIGR ev-4)
![“vero che noi possiamo stare sedute-“](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Examle-vero-che-noi-possiamo-stare-sedute-768x632.png)

N.B. The content of Marica’s utterance contains the possibility modal *potere* in the first person plural, which here denotes the absence of obstacles to Marica’s and Carola’s planned actions. Marica describes a segment of social reality (what is appropriate for Marica and Carola to do) and asks Marcella to confirm her description. This linguistic format warrants the annotation as an assertive action. The meaning of the possibility verb *potere* makes this utterance semantically and pragmatically similar to a permission request (‘please allow us to sit down’). In the InfinIta annotation procedure, however, whenever modal verbs are compatible with an assertive reading, such a reading will be chosen and the similarity to requests will be considered a pragmatic extension. An interpretation of modal verbs as direct indicators of requests for action or permission will be chosen only if the assertive reading is highly implausible (see the section Action and permission requests below). 

### Declarations of ignorance
Declarations of ignorance, both in the first part of an adjacency pair (typically with an explicit proposition in their scope, p.es. *non so dove sia andato*) and in a second pair part (as a response to a question, e.g. *non lo so*), will not be annotated. 

### Action requests, offers, requests for permission 
To ask an interlocutor to perform an action, most often speakers use imperatives (see the “scarpe” example above) or polar questions staging the interlocutor as an agent (“mi passi il sale”, “mi puoi passare il sale”). The interrogative format is also commonly used for requests for permission, by which a speaker announces his/her own planned action and asks the interlocutor to not impede it ("posso passare?"). Utterances expressing such actions will not be annotated.

On the other hand, non interrogative utterances with possibility and necessity modals, which often function as indirect requests, will usually be annotated as assertive actions (e.g. "dobbiamo partire", "conviene aspettare"). Their use as requests depends on the primary assertive action accomplished and they can usually be called into question referring to truth and (indirect) sources ("no, non è vero", "perché pensi che conviene aspettare?"). 

### Wishes, desires
These actions are not annotated because their point is not to share knowledge about the world, but rather to express the speaker's wish of how things should be or should have been. The scope of wishes, desires, regrets etc. is an imagined state of affairs, not a proposition that can be true or false. Sources are irrelevant.

Also possibility and necessity modals can have an optative meaning, i.e. express a wish, especially when in the first or second person of the conditional form ("potrei magari invitare i miei amici". In that case, don’t annotate. In Italian, proposals are often formulated as questions with action verbs in the first person of the indicative present ("ti verso un bicchiere d'acqua?", "Andiamo al cinema?") or the first person plural imperative ("su, andiamo"). Then don’t annotate.

### Promises, threats
When making a promise or threat, speakers commit to performing some action in the future. If a promise or threat becomes true depends mainly on the speaker's will and capacity. Promises can be questioned by challenging the speaker's sincerity and capacity ("Non mi fido", "Non dici sul serio", "Non fare promesse che non puoi mantenere", "Io saprò impedirlo"), rather than by questioning truth and information sources. So this class of actions should not be annotated.

When speakers talk about their own future actions, a promise interpretation is sometimes available. When non-verbal actions are performed simultaneously with talk, also announcements of immediately following actions can count as promises. Then don't annotate, either.

### Performative formulas vs. descriptions of on-going action
Performative formulas ("dichiaro la seduta chiusa") are not annotated. In contrast, descriptions of on-going actions, for example in a context of instruction ("come vedete, taglio la carne e la metto da parte") should be annotated.

### Affective stance: assessments and descriptions of inner states vs. response cries, affective action encouraging/discouraging responses and affective back-channels

Assessments attribute an evaluative, axiological predicate to some entity. Their truth can be challenged. They are considered to belong to the class of assertive actions and are therefore annotated:

###### Example “era bellissima.” – “molto bella.” (TIGR ev-4)
![“era bellissima.” – “molto bella.”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-9-1024x302.png)

Exclamations with evaluative predicates introduced by che (e.g. "che bello", "che schifo") are considered to be challengeable assessments: it is possible to react saying "no, non è bello", "ma no, non fa schifo". These assessments are therefore annotated as belonging to the assertive family in the larger sense.

Approving responses such as *top*, *easy*, *ci sta* are considered to be assessments when they can be plausibly analyzed as describing some entity, usually after a first pair part that has been annotated as an assertive action.

Evaluative predicates with a first person singular experiencer (e.g. "mi piace") will be annotated when they can plausibly be analyzed as descriptions that inform the addressee about the speaker’s inner state and could be challenged by negation (mostly by the speaker him/herself, given the epistemic authority the speaker has when it comes to his/her inner states).

Response cries (*aia*, *uffa*, etc.) are not annotated.

Affective back-channels such as *ci sta*, *brava* are not annotated when they express alignment or disalignment with a preceding action proposal (meaning ‘go ahead’, ‘let’s go aheaed’, ‘stop’).

*Adoro* is a minimal affective response using an evaluative predicate with a first person singular experiencer. It originally described the speaker’s inner state, but the objectless construction has been conventionalized recently as an affective discourse marker and in that use is difficult to challenge using negation (?non adoro / ?non adori). We encountered at least one ironical self-repair (“in realtà non so se adorerei”, event 6a), which shows that the constrction’s descriptive meaning is still transparent. However, considering the generally high degree of conventionalization of objectless *adoro* as a discourse marker, we do not consider it a description of an inner state and therefore do not annotate it.

### Non-affective minimal responses: back-channels vs. response particles and descriptions of inner states

Minimal answers (_mhm_ etc., see “mh” in the “era bellissima” example above) are not annotated because they merely signal the reception of an information p without committing the speaker to have accepted p, let alone to have said p him/herself. They are different from response particles such as *sì*, *certo* and *no* (see section 4.1.4., _Response particles_), which can be considered to stand for assertive actions. 

The discourse marker _ah_ should not be annotated when it stands alone because it only expresses that the speaker acquired information, whereas it does not, in itself, express an assertive action. For example, in the excerpt “e a PLACE6, dove sta=dove dove abiti?”, which is here repeated for convenience,  there are two instances of _ah_ and neither should be annotated. 

###### Example “e a PLACE6, dove sta=dove dove abiti?” (TIGR ev-4)
![“e a PLACE6, dove sta=dove dove abiti?”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-9-zona.png)

_Ho capito_ should be annotated as a description of an inner state.

N.B. Some particles can both stand alone and function as utterance initial discourse markers. In the second case, if the utterance they introduce is assertive, they should be included in the annotated unit (see 4.1.5., _Discourse markers_).
