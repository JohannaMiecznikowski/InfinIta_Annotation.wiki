## 6.2.1. Introductory remarks
An overview of all conceptual features is provided in the [diagram](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/Conceptual_features.png) included in [Section 3.6.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-3.-Annotation-scheme#36-features-to-describe-the-conceptual-content-of-evidential-resources).

There are four conceptuaL features (visualized as clouds in the diagram): basic process structure, experiential details (which closely interact with the process's 'basic structure'), experiencer, space/time. Each feature can be given the "unspecified" value or can be described by choosing one or more tags (= predefined value labels). To be considered evidential, a resource must have a tag other than "unspecified" in at least one of the four features. 

The annotation tags of the four features are ordered hierarchically, by increasing specificity. To choose a level of specificity,  annotators should follow the instructions given in [Section 6.1.1.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.1.-Identification-and-formal-classification-of-evidential-resources#611-introduction), especially condition 3, which requires annotators to describe "the contribution of the sp ['source package'] in question itself and not of concomitant evidential strategies". This instruction regards the identification of evidential resources per se (as laid out in sectin 6.1.1.), but should also guide the choice of conceptual features. 

Contextual effects can originate in different ways: 
- Coherence relations with other propositions in the co-text (_textual evidential strategies_, Miecznikowski 2016). For example, a generic hearsay marker may be further specified in preceding or following utterances that provide details about the author or the circumstances of the disourse from which p is taken (narrative "framing"). Another frequent phenomenon is the presence of arguments in utterances that precede or follow the utterance expressing p: they suggest that p is inferable from premises and therefore favor an evidential interpretation of p as inferred.  
- Sequential relations between turns. Turns containing p that immediately react to an interlocutor's turn may suggest that the latter plays a role as an element of p's source, either in a "hearsay" basic process structure (A: "Ho finito" - B: "ah, hai finito"), or as a "discourse reception" detail of an inferential basic process structure (A: "Ho finito" - B: "ci hai messo poco allora").
- Multimodally signaled, or inferable, relations between p and the situational spatio-temporal context.

Textual strategies and sequential relations are not annotated. As a consequence, in this annotation the contextual effects in question are ignored. The role of the situational context, on the other hand, is annotated in the multimodal source package. No contextual effect among those mentioned above should, however, influence the attribution of (more or less specific) conceptual feaures  to verbal strategies.

For example, a construction such as _secondo me_ is quite specific when it comes to defining who the experiencer is: the 1st person sg. effectively rules out all kinds of intersubjective readings, leaving "speaker-only" as the only compatible value; therefore the Experiencer feature should be assigned that value rather than a more generic value such as "speaker" (compatible also with 'exclusive we'). It is less clear what the basic structure of the process of knowledge acquisition is: _secondo me_ seems to be mostly inferential, but it is often combined with argumentation and the overall inferential interpretation could be due to the contribution given by argumentation (as a textual evidential strategy) and not to _secondo me_ in itself. It is not clear if _secondo me_ rules out other basic process structures such as direct knowledge, a question that can be assessed by looking at corpus examples and by considering imaginary examples ("[looking at a painted area:] Secondo me questo è verde") or hearsay ("Secondo me andrà malissimo - qua da noi lo dicono tutti"; "secondo me è andato malissimo - l'hanno detto in tanti"). It seems prudent to consider the "basic structure" "unspecified", rather than choosing the "inference" tag.

Another example of a generic verbal marker that happens to be specified in context is _ah_, which essentially signals that an information has just been acquired by the speaker alone in situ (in the situation itself). The sequential context may enforce a hearsay reading (as in the example "ah, hai finito" cited earlier), which however will be ignored in the annotation. Multimodal means may suggest that the information has been perceived by the senses, e.g. [comparing two images to'spot the difference' between them:] "ah è qui la differenza". In that case the visual nature of the process of knowledge acquisition can be annotated in the multimodal sp.

## 6.2.2. Basic structure of the process of knowledge acquisition
### 6.2.2.1. Focus on the entire process
Focus on the entire process includes the process and its resulting state. This large focus allows speakers to specify how they acquired their knowledge. 

To register these source properties, the annotation scheme offers, first of all, subcategories of the Focus-on-process node. They implement the well-known hierarchical classification of "types of evidence" proposed by Willett (1988). The scheme distinguishes between direct and indirect knowledge (depending on whether the experiencer participates in some way in the state of affairs described by the proposition p); within indirect knowledge, it further distinguishes between report/hearsay (p is part of a discourse authored by a speaker S[i] and heard or read by the speaker S[0], see Battaglia & Miecznikowski in press) and inference (p is derived from premises by reasoning). Within hearsay, the annotator has the possibility to specify if S[i] is an individual or a group. "Group" can be used for well-defined specific groups ("I medici dicono che [...]"), but also for less well-defined communities  (as in "Tutti dicono che [...]", "corrono voci [...]"). 

The "indirect" tag is suitable for resources that exlude direct knowledge, but are compatible with both hearsay and inference. This applies for example to indirectness entailments triggered by non factuality (see [Section 6.1.2.1.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.1.-Identification-and-formal-classification-of-evidential-resources#6121-indirectness-entailment)).

More properties of the process of knowledge acquisition can be described by the feature family "Experiential details" (see [Section 6.2.3.](#623-experiential-details) below).

### 6.2.2.2. Focus only on the resulting state
Speakers may claim current knowledge, suggesting a source that produced it, without however giving any details about that source. We range in this category both knowledge markers and markers of remembering.

Some recurrent verbal knowledge markers are:
- _so/sappiamo che_ (complement taking predicate ctp);
- _eh_, _infatti_ (satellite) in the sense of 'I know that (in virtue of my sources, independently of what you are saying)' ;
- _visto che_ (ctp), a marker of common ground meaning 'as we all know'.

Recurrent verbal markers of remembering are:
- _ricordo che_ (ctp);
- _ti ricordi_ (ctp) used to check if the speaker's memory is shared by the interlcutor.

Evidential resources that focus on the resulting state can express information about the experiencer. This can be done by means of the person of a verb, e.g. in constructions with _sapere_, _ricordare_. EXP infrmation can also be part of the resource's core meaning: markers of common ground such as _visto che_, for example, imply that EXP extends to the interlocutor (sp-...-experiencer = "participants" or "participants_group").

As to the temporal coordinates of the process of knowledge acquisition, focus on a resulting state entails that the process from which the state results has already taken place. The annotator will therefore assign sp-...-spatio-temporal = "past". A possible pragmatic effect of the "past"-feature is that the speaker claims to be knowledgeable independently of what the interlocutors is currently saying or showing, as illustrated by _eh_ and _infatti_.

## 6.2.3. Experiential details

### 6.2.3.1. Combination with basic structures 
This feature allows to annotate details of the source when the entire process is focalized. When only the resulting state is focalized, those process details should be annotated as "unspecified".

When the basic structure of the source is direct perception, all values of experiential details are possible except discourse reception. When the basic structure is hearsay/report, discourse reception or one of its more specific values (heard, read) should be annotated. When the basic structure is inference, all values are possible except "agency". 

Some values of the _experiential details_ feature are compatible with more than one type of basic structure. Sensory and internal perceived stimuli can be part of both direct perception (the experiencer perceives the state of affairs described by p) and inference (the speaker infers p based on perceived information and additional premises). Discourse reception (hearing, reading) can be part of a hearsay frame (what is heard/read is a discourse containing p) or of inference (the speaker infers p on the basis of a premise taken from a discourse + additional premises).

### 6.2.3.2. Agency

This value describes a situation in which the speaker knows about p because he or she is, or was, involved in the state of affairs described by p as an agent or co-agent (together with other participants). This is a subtype of  "direct" knowledge. In Italian, this source type is usually not marked explicitly, but can be inferred via a directess implicature (see [Section 6.1.2.2.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.1.-Identification-and-formal-classification-of-evidential-resources#6122-directness-implicature)). 

Direct involvement as an agent is most clear when the speaker mentions him/herself as an agent or patient of an action verb. An example is an interviewee reporting "ho studiato in particolare il tedesco, il francese e l'inglese" (cf. the excerpt of event 10 cited [here](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.1.-Identification-and-formal-classification-of-evidential-resources#example-ho-studiatoin-particolare--il-tedesco---il-francese-linglese-tigr-ev-10) in Section 6.1.2.2.). Not necessarily, though, a participant's agency is signaled by an action verb. The interviewer of event 10, for example, produces the following utterance:

###### Example "è un tema che ci impegna tutti in questo periodo" (ev-10)
![Example "è un tema che ci impegna tutti in questo periodo" (ev-10)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev10_00_00_10_743_un_tema_che_ci_impegna_tutti.png)

It triggers a directness implicature because the construction with _impegnare_ entails actions by human actors. Differently from the semantically inverse verb _occuparsi di_, which puts the agent at the center of attention, the verb _impegnare_ assigns a central role to the object the agent deals with. Nevertheless, agency remains relevant, independently from the particular perspective the verbal predicate gives to the process. Similarly to the transaction frame described by C. Fillmore, which can be expressed by a cluster of verbs (_buy_, _sell_ _cost_ etc.), _impegnare (y, x)_ and _occuparsi, di (x, y)_ share the same cognitive frame.

### 6.2.3.3. Internal perception

Internal perception refers to human interoception, in particular proprioception (the perception of the position and orientation of the proper body in space) and visceroception (sensations about one's inner organs). It could be useful to include also emotional states and intuitions.

### 6.2.3.4. Sensory perception

External stimuli perceived by the senses. Sensorial perception may be marked generically ("sens") or particular senses may be annotated ("see", "hear", "taste", "smell", "touch"). 

### 6.2.3.5. Discourse reception

This feature allows to describe indirect processes of knowledge acquisition with a hearsay basic structure or an inferential basic structure within which at least one premise has a hearsay source. It can be annotated generically ("disc") or be specified as to the modality of receiving a discourse ("disc_hear" vs. "disc_read").

When the information source is inference, a _disc_ value should be marked only when the annotated evidential resource strongly requires premises to be attributed to someone else. Examples are confirmation questions with verbs of saying such as 'mi stai dicendo che p?', which present H an inference drawn based on what H has just said. According to [Miecznikowski, Bazzanella & Gili Fivela 2009](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/References#miecznikowski-johanna-bazzanella-carla--gili-fivela-barbara-2009-words-in-context-agreeing-and-disagreeing-with-allora-lanalisi-linguistica-e-letteraria-xvi-20081-205218), also inferential _allora_ has a strong preference for contexts in which the premise is contained in someone else's discourse, mostly the interlocutor's ('A: q - B: p allora / allora p').

### 6.2.3.6. Unspecified

_Experiential details_ will be "unspecified" in the following cases:
- The basic structure of the process of knowledge acquisition is unspecified.
- The basic structure is "focus on resulting state".
- The basic structure is inference and the evidential resource does not specify how the speaker has acquired the premises of the reasoning. This applies to many inferential connectives (e.g. _quindi_, _dunque_) and connective constructions ( e.g. _vuol dire che_). As connectives, they presuppose that at least one premise is made explicit in preceding discourse, but - differently from _allora_ discussed in the preceding section - are indifferent as to that discourse's source. 
- The basic structure is "direct", but it is unclear how exactly the speaker is involved in the state of affairs described by p. 

The latter solution may be chosen for example in the case of directness implicatures regarding non dynamic states of affairs (states) in which the speaker is a central participant, for instance in the following utterances:

###### Example "mi chiamo pietro grassi" (TIGR ev-10)
![Example "mi chiamo Pietro Grassi" (TIGR ev-10)](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev10_00_00_21_041_mi_chiamo_abito.png)

## 6.2.4. Experiencer

### 6.2.4.1. General remarks
The _experiencer_ feature describes the extension of the experiencer in the process of knowledge acquisition. Within the InfinIta theoretical framework, the experiencer of an evidential frames by definition includes the speaker. The experiencer set can however extend to other people in various ways. To describe this phenomenon, in the existing literature mostly the category pair subjectivity (speaker only) vs. intersubjectivity (speaker + others) is used. The InfinIta annotation offers the possibility to make finer distinctions, especially regarding the inclusion or exclusion of the interlocutor from the experiencer set.

### 6.2.4.2. +/- H included in EXP
The annotation scheme makes a basic distinction between experiencer sets that exclude vs. include the interlocutor (= hearer = H). When H is included, a value of the "participants" branch in the feature hierarchy must be chosen. "Participants" refers in this case to the participants in the on-going interaction. When H is excluded, a value of the hierarchy's "speaker" branch must be chosen. If the basic distinction between H exclusion vs. inclusion cannot be made, "unspecified" must be chosen.

### 6.2.4.3. +/- Extension to a wider group
In both cases - exclusion and inclusion of H - the experiencer set can be extended to third parties that are not present in the on-going interaction. If this is the case, one of the "group" values should be chosen ("speaker_group", "participants_group"). If the experiencer set does not include third parties, one of the "only" values must be chosen ("speaker_only", "participants_only").

### 6.2.4.4. Indicators

#### 6.2.4.4.1. Personal deixis and quantifiers

Important indicators of the extension of the experiencer set are pronouns, verb endings and quantifiers. These means are relevant in verbal resources, e.g. _vedo che_, _secondo me_, where the 1st person sg. suggests "speaker_only", or _tutti sanno che_, where the 3rd person plural in combination with the quantifier _tutti_ points to "participants_group". They are also relevant in directness implicatures based on agency (see [Section 6.2.3.2.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.2.-Conceptual-classification-of-information-sources#6232-agency)). In "ho studiato il tedesco, il francese e l'inglese", we infer that the speaker knows about his language learning because he was directly involved as an agent, and this direct, involvement-based knowledge is limited to himself ("speaker_only"). In "questo tema ci impegna tutti", the directness implicature based on agency extends to the collective agent, which in this case includes H ("participants_group"). 

Some pronouns and verb endings are ambiguous and need to be disambiguated in context. In particular, 1st person plural deictic means can either be of the so-called 'exclusive _we_' type (H is excluded) or of the 'inclusive _we_' type (H is included, as in the directness implicature in the "questo tema ci impegna tutti" example). 

Another well-known ambiguity exists in the case of 2nd person sg deixis, which can refer to H (as in "Cosa fai oggi?" or have a generic/impersonal reading ("Come fai a spiegarlo a un bambino?" meaning 'Come uno fa a spiegarlo a un bambino?'). When a verb of thinking or perception in the 2nd person is referred exclusively to H (and not at all to the speaker S), in the InfinIta framework it cannot be considered an evidential resource. An invented example might be "attraverso le cuffie tu adesso senti che il ritmo degli stimoli cambia", said by a researcher as part of an explanation given to a person in an experimental setting. The researcher him/herself knows the stimulus properties by various means, but does not hear the stimuli that the person perceives through his/her headphones. So "senti" does not encode his/her own source for p (p = 'il ritmo degli stimoli cambia'). When a verb of thinking or perception is used with an impersonal meaning of the 2nd person sg., it can be evidential, including the speaker in a wider experiencer set, e.g. in "A PLACENAME senti benissimo che sono cambiate le condizioni climatiche" (p = 'sono cambiate le condizioni climatiche', EXP = "participants_group"). 

As described in Miecznikowski, Battaglia & Geddo (2023), 2nd person deixis, moreover, can give rise to evidential implicatures regarding the involvement of the speaker. In the InfinIta annotation, these are considered to be quite conventionalized and will therefore be taken into account, even if, as all implicatures, they depend to some extent on context. Examples include _vedi_ referred to a source accessible to H, but also to S ("qui vedi che il vetro è rotto"), and the imperative _guarda_ ("guarda qua, il vetro è rotto"). The speaker has visual access, even slightly before the hearer, and invites the hearer to share that access. Note that the speaker might have additional sources, beyond the visual access indicated to the interlocutor. What counts, anyway, is that visual access is part of the speaker's sources, differently from the headphones example above. In such occurrences of _vedi_, _guarda_ and similar 2nd person forms, EXP will receive the "participants_only" value.

## 6.2.5. Spatio-temporal relation between the process of knowledge acquisition and the speech event

This feature is used to register the fact that some evidential resources clearly situate the experience of knowledge acquisition either in the past (value: _past_) or in the context of the current interaction (value: _situ_), with possible further details as to the iteration of the experience (_past_single_ vs. _past_rep_) or even spatial and temporal coordinates (_past_single_coord_, _past_rep_coord_, _situ_coord_). A value should be chosen only if the resource is incompatible with the opposite value. 

Typical examples of resources that obligatorily require the experience of knowledge acquisition to take place _in situ_ are the epistemic future, the reportive conditional, the change-of-state token _ah_, forms of perception verbs such as _vedi_ or _guarda_ used as intersubjective evidential resources, as mentioned in the previous section, or inferential constructions with verbs in the present tense such as _vuol dire che_, _significa che_. Another set of _in situ_ markers are inferential uses of _quindi_, _allora_ and _dunque_. The three connectives have temporal, causal and inferential readings. When used inferentially, they specifically indicate inferences made (by S + possibly H or others) in the moment of speaking, based on premises in the preceding co-text (see [6.2.3.5.](Chapter-6.2.-Conceptual-classification-of-information-sources#6235-discourse-reception) and [6.2.3.6.](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/wiki/Chapter-6.2.-Conceptual-classification-of-information-sources#6236-unspecified) above). Inferential _quindi_, _allora_ and _dunque_ should therefore be annotated _situ_.

Knowledge acquisition in the past, on the other hand, can be signaled by evidentially used verb forms in a past tense, e.g. a _passato prossimo_ form ('ha/hanno detto che p', 'ho avuto l'impressione che p', 'abbiamo visto che p'). Also evidential expressions that indicate the state of knowing or remembering should be attributed the property 'past': the current state of knowledge is the result of a process of knowledge acquisition in the past. 

When a resource is compatible with both current and past experiences of knowledge acquisition, the value of the feature should be left _unspecified_. This is the case of for example of adverbs such as _evidentemente_: 'evidentemente non aveva paura di niente (lo so perché ho visto come si comportava' = knowledge inferred in the past and still considered valid, vs. 'evidentemente non ha paura (guarda come si comporta)' = inference _in situ_. 