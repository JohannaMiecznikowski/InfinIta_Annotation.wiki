# 4.1. Delimiting utterances
## 4.1.1. Definition

An utterance is the verbal component of a social action of a certain kind: an action that co-participants can react to by performing similar actions, thus giving rise to adjacency pairs (minimal sequences) and longer sequences. In the resultative sense of the word (It. *enunciato*), an utterance is a segment of discourse that can be remembered, cited, transcribed and analyzed.

To function as elementary actions in sequences, utterances respond to criteria of completeness that help addressees, and analysts, recognize utterance boundaries in a bottom-up way:

- They are delimitated by prosodic boundaries, especially by completed intonation countours and pauses.
- they do not syntactically project further words to come.

Sequential criteria, on the other hand, regard the relation between the utterance and its context:
- Utterances are _turn constructional units_ (TCUs), i.e. units that actually constitute a turn at talk (after which somebody else starts talking) or could constitute a turn at talk.
- Pragmatically, they are interpretable as an action that makes certain kinds of further actions relevant.
- Semantically, they respond to criteria that depend on the type of action.

Ideally, an utterance respects all criteria equally, but it happens frequently that an utterance lacks some of the properties listed above. Annotators should always consider all criteria jointly. In what follows, the criteria are illustrated using examples that can be categorized as assertive actions (to understand how to recognize these, see the page Categorizing aIctions).

## 4.1.2. Completeness criteria
### Prosodic boundaries
In the transcripts of the TIGR corpus, intonation marks ( . ; , ? – ) signal the final tones of prosodic units as heard by transcribers (see Transcription conventions). Utterances are typically delimited by a final tone and we therefore expect to find an intonation mark at their end. The lack of an intonation mark at a given point in the transcript usually indicates that there is no utterance boundary at that point. Utterances can consist of several prosodic units, however, and therefore some intonation marks signal intermediate prosodic boundaries rather than the end of an utterance. Intonation marks that have a clear preference for utterance-final position are the period, which marks falling intontation ( . ), and the question mark, which indicates intonation rising to high pitch ( ? ).

In the following example, the period ( . ) marks the final tone of the entire utterance (falling intonation, in this case), whereas the comma ( , ) marks an intermediate final tone that just delimits the initial prepositional phrase “su dieci patate”:

###### Example “su dieci patate, una l’ha pelata lei.” (TIGR ev4)
![“su dieci patate, una l’ha pelata lei.”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-dieci-patate.png)


When it is not clear, on the grounds of the transcript alone, if an intonation mark signals an utterance final prosodic boundary or an intermediate prosodic boundary, the annotator should listen to the audio recording and/or watch the video recording to get a fuller understanding. Moreover, prosodic criteria should always be considered jointly with other criteria to decide if a given segment of talk has utterance status or not. 

### Syntactic completion

In talk, a syntactic structure is completed

- when all obligatory positions it projects are filled or,
- if a position is empty, its content is easily inferred and subsequent talk is unlikely to add fitting verbal material.

In the example “su dieci patate, una l’ha pelata lei.” (see preceding section), the preposition “su” projects a slot that must be filled by a subsequent noun phrase (NP); the syntactic structure is not completed until [“dieci patate”]NP has been pronounced. Similarly, “una l”ha” requires a main verb and the syntactic structure is completed after “pelata” has been pronounced.
Empty slots whose fillers are routinely inferred are for example zero subjects in Italian: 

###### Example “oggi facciamo le signore-” (TIGR ev4)
![“oggi facciamo le signore-”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-facciamo-le-signore.png)

The verb “facciamo” projects a first person plural subject referring to the speaker + further people. That subject is not expressed, but can be inferred; in Italian, this is the most common way to construct pronominal subjects (pro-drop phenomenon). Moreover, even if the speaker had chosen to use an explicit subject pronoun *noi* in this context, its most probable position would not have been utterance final (a marked position that would suggest contrastive focus here), but before the verb; so no fillable position is left open after “signore-” has been pronounced. For both reasons – inferability and the fact that the time window to fill the empty position has passed – the syntactic structure “oggi facciamo le signore-” can be considered concluded.

In the vast majority of cases, utterances are syntactically completed. But this criterion is neither sufficient nor strictly necessary to assign a segment of discourse the status of an utterance. First and foremost, points of syntactic completion can be reached before an utterance ends. In the example “su dieci patate, una l’ha pelata lei.” cited earlier, a point of possible syntactic completion is reached after “su dieci patate,” (where, moreover, we find a comma signaling intonation rising to medium high pitch); for pragmatic and semantic reasons, that point should however not be considered the end of the utterance (see below). More rarely, some stretches of discourse that are not completed syntactically nevertheless function as utterances in context (see below).

## 4.1.3. Sequential criteria

### Turn construction

When turn-taking takes place, i.e. the current speaker A stops speaking and somebody else B takes the turn, the last segment of A’s turn should usually be considered an utterance, except if A stops speaking so early that it is impossible to interpret that segment.

This example shows an utterance that constitutes a single turn:

###### Example “ma quindi ↑tu hai ancora l’abbonamento dell’autobus;” (TIGR ev4)
![“ma quindi ↑tu hai ancora l’abbonamento dell’autobus;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-abbonamento-autobus.png)

The following example shows an utterance that is the last turn constructional unit (TCU) of a multi-unit turn:

###### Example “comparatistica, (-) uno,” (TIGR ev4) 
![“comparatistica, (-) uno,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-comparatistica-uno.png)

The last example of this section shows two segments that have been abandoned too early to be interpretable. One (“°h no io devo:;”) is produced by Marica at the end of a multi-unit turn; the other (“dovresti averlo-“) occupies Alessandro’s turn entirely. Despite their position right before a turn transition (to Marcella), neither should be annotated as an utterance:

###### Example “io devo”/”dovresti averlo” (TIGR ev4) 
![“io devo”/”dovresti averlo”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-4-768x196.png)

In long turns, annotators can use their intuition as to where a turn transition could have occurred (“transition relevant places”, TRP) to help delimitate utterances within the turn. 

### Conditional relevance and discourse coherence

Utterances as verbal actions form sequences. It can therefore be assumed that coparticipants group constituents in utterances in such a way as to maximize the congruity with expectations raised by preceding turns (conditional relevance) and, more generally (also within turns) the possibility to establish discourse relations with preceding talk. This criterion should be adopted by annotators, too.

In the following example, an utterance by Luciano has been annotated, which answers a clarification question asked by Adriana ("cos'è che hai pesato?"). The annotated utterance spans over two intonation units in Luciano's turn, which are also both syntactically complete: (a) "quello della coop," and (b) "gli ho chiesto i gamberetti". But (a) alone would not be a relevant answer to Adriana's question; the requested information is given only in (b). So it is more plausible, in this context, to consider the entire structure (a)+(b) as one utterance.

###### Example “quello della coop, gli ho chiesto i gamberetti."
!["gamberetti"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev7_13_12_238_gamberetti.png)

In the following example, the participants are jointly narrating how they fetched a pet rabbit (named “garrupina”) some years earlier. They agree that it was Marica who took the rabbit out of its cage, but at line 1367 Alessandro points to an unclear point in the story by stating that the cage was locked (“ma era chiuso”) and by asking about the key (“la chiave dove l’hai presa?”). The transcriber did not mark any prosodic boundary between the two parts of Alessandro's turn at line 1367. Both turn parts are syntactically complete, however, and form a coherent sequence of actions that are functionally different: an assertive action (“ma era chiuso”) that prepares a question (“la chiave dove l’hai presa?”). The relevance of the question depends on the acceptance of the pre-sequence’s content. The segment “ma era chiuso” should therefore be given utterance status. This interpretation is confirmed by Marica’s challenging reaction in the next turn (“ma ↑come era chiuso;”), which specifically targets that assertive utterance.

###### Example “ma era chiuso” (TIGR ev5)
![“ma era chiuso”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-era-chiuso.png)

Let’s reconsider the example “su dieci patate…”, which is repeated here for convenience:

###### Example “su dieci patate, una l’ha pelata lei.” (TIGR ev4) 
![“su dieci patate, una l’ha pelata lei.”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-dieci-patate.png)


As observed earlier, the highlighted segment includes two syntactically complete structures that also have a certain prosodic autonomy: “su dieci patate,” and “una l’ha pelata lei.” The annotator must decide if this is one single utterance or if the two segments form separate utterances. The first segment on its own does not constitute either a plausible continuation of Carola’s prior talk or a plausible reaction to Marica’s preceding turn (“allora mi ha obbliGAto”). In contrast, the entire highlighted utterance “su dieci patate, una l’ha pelata lei.” continues a topic introduced in Carola’s turn “no ha dato un contributo;”. Supposing that speakers strive for cohesion and coherence (in this case: with regard to preceding talk by the same speaker), the annotator should give utterance status to the entire segment.

## 4.1.4. Special cases 
### Utterance-final ellipsis and word truncation 

The next example illustrates the ellipsis of an utterance final element and shows how the lack of one element can be acceptable in context, without compromising the status of the discourse segment in question as an utterance. 

> Cercasi esempio

Utterance final truncated words are similar to syntactic ellipsis. In the following example, “pau:;” is easily understood as an instance of the word *paura* and the entire segment “ho pau:;” should be annotated as an utterance. N.B. This particular speaker often omits utterance final morphemes and that kind of truncation is therefore a rather unmarked choice in her case). 

###### Example “ho pau:;” (TIGR ev4) 
![“ho pau:;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-ho-pau1.png)

### Prosodically integrated elements at the right periphery 

A sentence that is syntactically complete may be followed by one or more elements, usually noun phrases or prepositional phrases, which are co-referential with complements and adjuncts of the sentence. This phenomenon is called right dislocation. The elements at the right periphery should be considered part of the utterance

- on prosodic grounds: they are usually prosodically fully integrated into the utterance or preceded only by a slighly rising contour without pause ( , );
- because of their highly conventional character: right-dislocation is a routine procedure that serves functions (among others) at the level of information structure;
- on pragmatic and semantic grounds:  right-dislocated elements have recognizable functions within the utterance to which they belong, but are hardly interpretable when considered as stand-alone nominal utterances without verbal predicate.

In the example “su dieci patate, una l’ha pelata lei“, the subject pronoun “lei”, even if not strictly necessary to reach syntactic completion, is part of the utterance because it is prosodically fully integrated, serves a specific focusing function and would be more difficult to interpret if it was treated as a stand-alone utterance.

In the next example, the clause “cos’è la comparatistica” is co-referential with the pronoun “l’” in an immediately preceding clause that is syntactically complete. “Cos’è la comparatistica” must be considered part of the utterance "me l'ha spiegato [...]" because it is prosodically integrated and expresses the verb's complement in an unmarked, common way. Inversely, if "cos'è la comparatistica" were interpreted as a separate utterance, it would acquire an interrogative meaning (Marcella asking  Marica what comparatistica is), which is incongruous here. 

###### Example “me l’ha spiegato cos’è la comparatistica eh,” (TIGR ev4) 
!["me l'ha spiegato"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-spiegato-cos-e-la-comparatistica.png)


### Increments

Sometimes speakers add increments to a segment of discourse that could have utterance status on its own, considering prosodic, syntactic and sequential criteria. Often the reason for such increments is the lack of turn transition. When at a transition relevant place (TRP) nobody else starts speaking, the current speaker may choose to continue speaking by incrementing the last utterance produced. Being preceded by a prosodic boundary, increments are different from elements at the right utterance periphery. But they are similar to the latter in other respects: (a) it is possible to construe a relation of syntactic dependence between them and preceding constituents; (b) it is more relevant, sequentially and considering discourse coherence, to interpret them as utterance parts than as separate utterances. In virtue of these criteria, increments should be annotated as belonging to the utterance they expand.

Consider the example “comparatistica, (-) uno,”, which is repeated here for convenience. It shows the beginning of a list of subjects that responds to the question “cosa abbiamo studiato,” and stretches beyond the cited passage. After the first list item (“letteratura medievale?”), clearly marked as a list item by rising intonation ( ? ), the structure is interrupted by a long pause (nearly 3 seconds) suggesting an utterance boundary. The following utterance, which presents the second list item, has reached syntactic and prosodic completeness after the head noun “comparatistica”, but is incremented by an attribute (“uno”) that expands the noun phrase: 

###### Example “comparatistica, (-) uno,” (TIGR ev4) 
![“comparatistica, (-) uno,”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-comparatistica-uno.png)

So annotators should annotate one utterance "comparatistica, (-) uno," rather than two separate utterances.

### Self-repair

Self-correction that immediately follows a possible point of utterance conclusion and has a clear retrospective revising function is included in the annotation of that utterance.

The following conversation between Mattia (father), Valeria (mother) and Luca (son) illustrates this case. In the first turn of the excerpt, Mattia asks a constituent question (“dove”) that creates the expectation of an answer about a place:

###### Example “al campo: lì, eh=di PLACENAME2 lì al- (-) al COso; lì: a:” (TIGR ev5) 
![“al campo: lì, eh=di PLACENAME2 lì al- (-) al COso; lì: a:”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/image-11.png) 

Luca produces a turn that contains several prepositional phrases and adverbs referring to places. In the first part of the turn, three points of possible syntactic completion are reached after the constituents “al campo”, “lì” and “eh=di PLACENAME2”). These constituents are likely to form one single utterance because this interpretation yields an informative answer to Mattia’s question, given in the form of a prepositional phrase (PP, an instance of a verbless clause, see 5.1.). Moreover, this utterance integrates “di PLACENAME2”, which is perfectly congruent and relevant as a specification of the preceding “al campo: lì,”, but would be hardly interpretable as a separate utterance in this context. In the subsequent development of Luca’s turn, the repeated use of the structure “lì + a + NP” introduces several instances of self-repair that recycle the utterance-initial preposition *a* and reformulate – and ultimately abandon – the NP in its scope. The repairing segments do not give any autonomous contribution to the sequential development of talk apart from their retrospective correcting function and should therefore not be annotated as utterances on their own.

### Response particles

Italian has several response particles (*sì*, _no_, *certo*, *infatti*, *esatto*, _eh_ etc.) that can either constitute utterances on their own (It. *profrase*) or function as utterance initial discourse markers. They are annotated as autonomous utterances if they have a certain prosodic autonomy and express an assertive action.

This is the case of the annotated instances of *sì* and *no* in the following two examples. They either have a falling intonation contour ( ; or . ) or gain prosodical salience by vowel stretching ( : ). As to their pragmatic function and sequential properties, they can be paraphrased by 'è vero' or 'non è vero' and could be challenged by asking about truth and sources ('ma non è vero', 'come lo sai?'). 

###### Example “no; adesso è scaduto;” (TIGR ev4) 
![“no; adesso è scaduto;”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-autobus-no.png)

###### Example “gruppo di studio” (TIGR ev4) 
![“gruppo di studio”](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/brat-gruppo-di-studio.png)

In contrast, the two instances of *no* in the selected utterances below are not followed by a prosodic boundary and should be considered utterance initial discourse markers. They mark mild disaffiliation within a playful discussion among friends:

###### Example “no ormai anche carola l’ha capito” (TIGR ev4)
!["no ormai anche carola l'ha capito"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev4_00_20_328_no_ormai.png)

N.B. In the first utterance annotated in this example, only the string "no ormai an[che ca]rola" has been selected in the document text because then a transcript line follows with overlapping talk by a different speaker. The "proper unit" feature has been used to register the entire utterance (see [_Other speakers'turns_](#Other_speakers_turns_198) below).

### Adverbial subordinate clauses

Adverbial subordinate clauses introduced by conjunctions such as containing a finite verb will be annotated as separate utterances in some cases.
Several factors may suggest their separation from the main clause:

- The main function of the conjunction is to establish a rhetorical relation, rather than a temporal or causal relation; as a consequence, both clauses' content is interpretable separately without significantly altering the propositional content.
- There is a prosodic boundary between them and the main clause.
- The subordinate clause stands alone as a turn.
- The subordinate clause contains an epistemic or evidential marker which has scope specifically over its content and thus signals the status of the clause as a separate (assertive) action.

Consider this interview excerpt:

###### Example "aumentano i casi" (TIGR ev16, 00:28:41.480)
!["aumentano i casi"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev16_00_28_41.480_aumentano_i_casi.png)

The excerpt shows an adverbial clause introduced by "perché", which has been annotated as an assertive utterance. It has much prosodic autonomy and justifies a preceding statement of ignorance ("non so [...] cosa prevedere"), which, as such, has not been annotated as an assertive utterance.

### Relative clauses

Like adverbial clauses, relative clauses with finite verbs often function as autonomous utterances. Several criteria may suggest to annotate a relative clause separately:
- The relative clause follows the main clause rather than being syntactically embedded in it.
- The relative clause is not "restrictive", i.e. is not necessary to determine the referent, but provides optional additional information.
- The relative clause is preceded by a prosodic boundary.
- It stands alone as a turn.
- It contains an epistemic or evidential marker which has scope specifically over its content and thus signals the clause's status as a separate (assertive) action.

In the following example, a relative clause introduced by "dove" has been annotated as a separate utterance in virtue of the fact that it is non-restrictive, is preceded by an - albeit minor - prosodic boundary and is marked as additional information by "anche":

###### Example "dottorato di ricerca" (TIGR ev16, 00:00:52.942)
!["dottorato di ricerca"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev16_00_52_942_dottorato_di_ricerca.png)

Note that, despite final falling intonation, the prepositional clause "in progettazione architettonica" has been considered an increment and annotated as part of the utterance.

## 4.1.5. Fine-tuning utterance boundaries

### Discourse markers and conjunctions
Initial and final discourse markers and conjunctions will be included in the utterance if they are prosodically and semantically integrated. Utterance initial conclusion markers such as _quindi_ and _dunque_ and conjunctions such as _e_ and _perché_ will usually be included in the annotated utterance. Turn-initial _allora_ with falling intonation ("allora.", "allora;") will usually not be annotated.

### Utterance initial and final prosodic phenomena
Include:

- utterance final intonation marks;
- utterance final hesitations (“eh:” etc., vowel stretching) if they are integrated into the utterance’s intonation contour, i.e. occur before an utterance final intonation mark in the transcript.

Exclude:

- utterance initial hesitations;
- utterance initial breathing;
- utterance final hesitations if they occur after the utterance’s intonation contour has been completed;
- breathing that follows the utterance;
- pauses that precede or follow the utterance.

### Transcribers’ comments

Transcribers’ comments with scope over the annotated utterance or part of it will be included in the annotation only if they precede it immediately or are placed within the utterance itself. This example illustrates the first case:

###### Example "mi diceva che glielo avevo conCIAto." (TIGR ev4)
!["conciato"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev4_18_53_630_conciato.png)

N.B. In this example, only the first word of the utterance ("perché") and the transcriber's comments that surround it have been selected in the document text because then a transcript line follows with overlapping talk by a different speaker. The "proper unit" feature has been used to register the entire utterance (see [_Other speakers' turns_](#Other_speakers_turns_198) below).

### Speaker names

Speaker names that precede an utterance will not be included in the annotation.

### Square brackets 

Square brackets signal the beginning and end of stretches of talk pronouned contemporarily by different speakers (overlap). As few square brackets as possible should be included in the annotation. This means that brackets that immediately precede or follow an utterance should not be included in the annotated character string. For example, in "mi diceva che glielo avevo conCIAto" ([here](#Example_mi_diceva_che_glielo_avevo_conCIAto_TIGR_ev4_182)) the annotated text in the transcript does not contain the closing square bracket after "((laughs))".

### Other speakers’ turns 
When an utterance has several parts that stretch over more than one line of the transcript, turns by other speakers may appear between the utterance parts, either in overlap or when interlocutors produce short reactions. Given the technical constraints of the annotation program Inception (see chapter 1.4.), in these cases only the first line(s) of the utterance should be selected in the text, until the speaker change or overlap takes place. Use the "proper unit" feature to report the entire utterance. Open the plain text transcripts in a separate editor, copy the text in question and re-compose it in the "proper unit" field. 

The result of this procedure is illustrated by the examples "no ormai anche carola l'ha capito"  ([here](#Example_no_ormai_anche_carola_lha_capito_TIGR_ev4_157)) and "mi diceva che glielo avevo conCIAto" ([here](#Example_mi_diceva_che_glielo_avevo_conCIAto_TIGR_ev4_185)). The screenshots show the "proper unit" feature as it appears when hovering over the annotated unit with the mouse.

### Timecode
If timecode occurs within the utterance, it should be included in the selection. The "proper unit" feature should be used to register the utterance without timecode stamps. The "((TC))" mark need not be eliminated.

###### Example "fare il meglio" (TIGR ev8)
!["fare il meglio"](https://github.com/JohannaMiecznikowski/InfinIta_Annotation/blob/main/Wiki%20images/ev8_16_2_244_fare_il_meglio.png)

