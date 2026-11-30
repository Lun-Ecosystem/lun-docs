# L'axe présence et émotion

> Cadrage de lun-docs#258, second axe. **État : validé par CrOliX le 01/12, sans avoir été contesté.** Rien n'est
> codé. Le socle commun et l'emboîtement avec l'axe assistant sont dans
> `2026-11-30-cycle-de-vie-des-traitements.md`, appelé ici « socle ». Les mots, les états et la forme d'un fait y
> sont définis.
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé.

## 1. Ce que cet axe couvre

- **Dedans** : ce que Natsume dit, entend, remarque et ressent. Au core : la conversation, la parole qu'elle
  commence d'elle-même, la présence du bureau, l'émotion, le tempérament, l'humeur. Dans Lun'Luxuria : l'écoute, le
  tour parlé, la voix, la coupure, la sourdine.
- **Sa référence** : OpenAmika, lue deux fois dans son code (socle § 2). Les assistants vocaux de la veille
  appuient peu : ils n'ont ni journal, ni proposition durable.
- **Ce qu'il reçoit de l'autre axe** : des faits, par la porte d'attention ; et ce qui attend, d'où vient l'humeur.
- **Ce qu'il ne touche pas** : les postes, le contrat, le Journal, les cartes.

## 2. Ce que le relevé a trouvé

Relevé sur `main`, dans le core et dans Lun'Luxuria.

- **Ce que Natsume commence n'a pas de retour.** Une annonce d'urgence, un rappel, une parole spontanée partent du
  core vers le corps, qui les dit ou non. Rien ne revient.
- **Une phrase est écrite, puis jetée** : le réglage « parole spontanée », coupé sur le poste, n'est jamais
  transmis. Le core paie la phrase, le poste la jette.
- **Une réponse finie se modifie** : quand CrOliX la coupe, son texte est remplacé par ce qui a été entendu.
- **Natsume ne sait pas pourquoi elle a été coupée**, ni qu'une liaison perdue a fait manquer ses paroles. À la
  reprise de la liaison, le fil n'est pas relu.
- **La sourdine se décide à deux endroits**, et « rien n'est dit » n'est pas tenu : une réponse retenue se relâche
  en sourdine. Posée pendant une absence, elle n'arrive au core qu'au retour.
- **Les états du poste voyagent en drapeaux dans un battement** : présent, occupé, en sourdine. L'un d'eux, le
  micro forcé, ne part jamais.
- **L'émotion d'une phrase est produite, puis jetée** : le modèle la choisit, le core la transmet, le corps la
  reçoit, et rien ne la lit. Ni la voix, ni la scène, ni le fil. Elle n'est gardée nulle part.
- **La liste des émotions n'a aucun écran** : elle ne s'écrit que par un script.
- **Le tempérament** s'écrit la nuit, une pesée par semaine. Chaque version s'ajoute, aucune ne se modifie. Il ne
  se lit sur aucun écran.
- **L'humeur** est une tension calculée à chaque tour depuis ce qui attend. Elle n'est jamais écrite, et ne touche
  ni l'émotion ni le corps.
- **La porte d'attention décide deux fois** pour la même arrivée, à l'arrivée et à l'envoi.

Un contradicteur a classé 38 incohérences de cet axe : le modèle en supprime 7, 27 restent des défauts ordinaires,
4 sont hors sujet. **Le modèle fait moins ici que sur l'axe assistant.**

## 3. Le modèle

Il ne s'applique pas en entier. Une partie y gagne, une partie n'a rien à y gagner.

### 3.1 La parole est un traitement du core

| État | Pour une parole |
|---|---|
| en cours | Écrite par le core, remise au corps |
| incertain | Le corps n'a rien renvoyé : liaison perdue |
| fait | Dite, en entier ou jusqu'à une coupure, avec la raison de la fin |
| retiré | Jamais dite, avec la raison : sourdine, absence, réglage, phrase plus récente, rien à dire |
| échoué | Le modèle ou la voix a raté |

- **Le core tient ce traitement ; le corps rend des signaux**, avec l'identifiant de la parole : elle a commencé,
  elle est finie, elle a été coupée à tel endroit, elle n'a pas été dite et pourquoi. Le dernier signal est la
  transition finale.
- **Une parole dite est définitive.** Couper l'interrompt ; se reprendre est une parole neuve, reliée à la
  première.
- **Rien ne ralentit le premier mot** : les signaux partent pendant et après la parole, ils ne s'attendent jamais.
- **Ce que le poste ne dira pas, le core le sait avant d'écrire** : le réglage du poste remonte au core.
- Les états sont ceux du socle (socle § 6.2) ; une parole n'en emploie que cinq.

### 3.2 L'émotion voyage avec sa phrase

- **L'émotion d'une phrase est une donnée de la parole** : un seul message par phrase porte le texte et l'émotion.
- **Elle se garde dans le résultat de la parole.** Aujourd'hui elle est jetée.
- La voix et la scène qui s'en servent sont du produit, pas du modèle (§ 7).

### 3.3 Les modes

- **Présent, absent, occupé, en sourdine, micro ouvert** : un état courant, où la dernière valeur l'emporte. Ce ne
  sont pas des traitements : rien ne commence, rien ne finit.
- **Un seul endroit du poste écrit chaque mode**, et chaque changement est un fait qui monte tout de suite.
- **La sourdine se décide à un seul endroit.** Une parole qu'elle écarte finit « retirée », avec sa raison. Une urgence
  n'est pas écartée : elle se dit malgré la sourdine.

### 3.4 Ce qui n'y gagne rien

- **Le tour parlé, ses essais, sa retenue, sa reprise, le haut-parleur** : des automates en mémoire, à la
  milliseconde. Ils restent locaux et ne rendent que leurs signaux. Un fait par fragment coûterait du délai et du
  bruit.
- **La trace de la porte d'attention** : une ligne par décision, jamais modifiée. Elle suit déjà la règle.
- **Le tempérament** : des versions qui s'ajoutent. Il suit déjà la règle.
- **L'humeur** : une vue, calculée. Elle suit déjà la règle.

## 4. Ce que fait OpenAmika

Lu dans son code le 01/12, ses deux plus gros fichiers par plages.

- **Deux processus.** Le cerveau garde l'état du tour ; la couche de voix émet des signaux, qui portent tous
  l'identifiant du tour. Un signal dit que la voix a commencé ; un autre, que la voix est réellement finie, ce qui
  n'est pas la fin du texte.
- **Une parole coupée reste**, avec le texte qu'elle avait écrit, marquée « coupée ». Au tour suivant, l'assistante
  lit ce qu'elle s'apprêtait à dire, et à peu près où elle a été coupée : un repère estimé, pas le texte joué.
- **Une parole jamais commencée disparaît** de l'historique, sans raison gardée. Quand elle n'a pas pu prendre la
  parole d'elle-même, son journal de réflexion le note, et elle le sait.
- **Un résultat à rapporter se remet en file** s'il n'a pas pu être dit : six essais, quinze minutes au plus.
- **Elle ne garde en mémoire que les tours dits en entier**, ni coupés ni jetés.
- **L'émotion va par phrase**, écrite par le modèle. Le visage change au début de cette phrase.
- **Pour parler d'elle-même** : quelqu'un de connecté, aucun tour en cours, la voix réellement finie, un silence de
  30 ou 90 secondes, et pas plus de deux prises de parole de suite sans réponse. Sinon elle abandonne.
- **Sa mémoire de la relation** : des faits avec leur citation exacte, corrigés par un fait neuf, jamais effacés.
- **Ce qu'elle n'a pas** : une humeur calculée, une présence plus riche que « connecté », une raison gardée pour
  une parole jetée, le texte réellement joué.

## 5. Ce que CrOliX verra changer

- **Ce que Natsume n'a pas pu dire se sait** : une parole écartée par la sourdine, jetée par un réglage ou perdue
  avec la liaison laisse un fait. Elle le sait, et CrOliX peut le lire.
- **Une urgence qui n'a pas pu être dite ne se perd pas** : la porte d'attention reprend la main.
- **Une réponse coupée garde son texte**, avec l'endroit où elle a été coupée.
- **Le core n'écrit plus une phrase que le poste jettera.**
- **La sourdine tient** : rien n'est dit, y compris une réponse retenue.

## 6. L'ordre

1. **La première marche : une parole de bout en bout.** Une annonce d'urgence : écrite par le core, remise au
   corps, dite, et le signal de fin revient. Puis ses autres fins : coupée (par « Faire taire » ou par la voix de
   CrOliX) ; jetée (une urgence qui attendait derrière une réponse qu'on fait taire, ou que la liaison perdue vide) ;
   jamais reçue (aucun corps abonné), ou liaison perdue. La sourdine n'écarte pas une urgence : elle se dit malgré
   elle. La preuve, au banc de présence, sans oreille, puis les fins lues au core.
2. **La réponse coupée** : le texte gardé, la coupure en fait (point 5 du § 8).
3. **Ce que Natsume commence d'elle-même** : le rappel, la parole spontanée, le résultat qui revient ; le réglage du
   poste connu du core.
4. **Les modes** : présent, absent, occupé, sourdine. Un seul écrivain, un fait par changement.
5. **L'émotion** : gardée dans le résultat de la parole.
6. **La mémoire de la relation** : à relever, puis à cadrer.

Les étapes 2, 3 et 4 ne dépendent pas l'une de l'autre. La durée n'est pas estimée : c'est le travail du plan.

## 7. Ce que cet axe ne règle pas encore

- **Les manques de produit** : l'émotion à la voix et à la scène ; un écran pour la liste des émotions ; un écran
  pour lire le tempérament ; un lien entre l'humeur et l'émotion.
- **La mémoire de la relation** et ce que le compagnon garde seul sur le poste : non relevés comme traitements.
- **Laquelle des deux décisions de la porte d'attention fait foi**, à l'arrivée ou à l'envoi.
- **Les 27 défauts ordinaires** de cet axe : à trier au plan.

## 8. Ce qui a été tranché

**Le 01/12, CrOliX a validé les trois recommandations ci-dessous** (« Ok je valide »). Chaque point dit ce
que les sources lues en disent, ce que notre contexte y ajoute, et la recommandation retenue. La numérotation
suit celle du socle.

**5. Une réponse coupée.**

- *La question.* Garder le texte écrit et noter où elle a été coupée, ou ne garder que ce qui a été entendu ?
- *Les sources.* OpenAmika garde le texte écrit, marque le tour « coupé », et donne au tour suivant un repère
  estimé. Elle ne met pas ce tour dans sa mémoire durable. Les assistants vocaux lus nomment la fin par sa cause,
  sans garder de texte.
- *Notre contexte.* Lun'Luxuria renvoie déjà le texte réellement entendu, ce qu'OpenAmika n'a pas. OpenAmika est la
  référence de CrOliX pour la présence. Garder les deux ne coûte rien quand les faits s'ajoutent.
- **Recommandation : garder les deux.** Le texte écrit reste ; « entendu jusqu'à… » est un fait de plus. Natsume
  relit ce qu'elle a dit comme dit, et la suite comme ce qu'elle allait dire. La partie non dite ne nourrit pas la
  mémoire durable.

**6. Une parole jamais dite.**

- *La question.* En garder un fait avec sa raison, ou la laisser disparaître ?
- *Les sources.* OpenAmika la retire de l'historique, sans raison gardée ; mais elle note qu'elle n'a pas pu
  parler, et remet en file un résultat à rapporter. Un assistant lu choisit entre se taire, garder le résultat et
  le livrer plus tard. Un autre impose une cause à toute fin de session.
- *Notre contexte.* Une urgence qui n'a pas été dite doit se savoir : le panneau est le miroir de Natsume.
  Aujourd'hui le core paie des phrases que le poste jette.
- **Recommandation : garder un fait, avec sa raison, hors du fil de la conversation.** Comme chez OpenAmika, elle
  ne doit pas croire l'avoir dit. Une urgence non dite retourne à la porte d'attention. Une parole spontanée que le
  poste ne dira pas n'est plus écrite.

**7. Quelles paroles au Journal.**

- *La question.* Toutes, seulement celles que Natsume commence d'elle-même, ou aucune ?
- *Les sources.* Home Assistant enregistre tout et filtre à l'affichage. OpenAmika sépare l'historique de la
  conversation du fil de ce que l'assistante fait. Aucun projet lu ne met chaque réponse dans son journal
  d'activité.
- *Notre contexte.* Le fil montre déjà les réponses. Le Journal est celui des actes ; tout y mettre le noierait.
- **Recommandation : au Journal, ce que Natsume commence d'elle-même** (une urgence annoncée, un rappel, une parole
  spontanée, un résultat rapporté) **et ce qui n'a pas été dit.** Les réponses restent dans le fil. Tous les faits
  sont gardés ; c'est l'affichage qui filtre.

## 9. Non vérifié

- Ce document n'a pas été contesté : les trois contradicteurs ont lu une version où cet axe tenait en un
  paragraphe.
- OpenAmika : ses deux plus gros fichiers lus par plages ; ses tests, non lus ; rien n'a été lancé.
- L'émotion dans notre code : ce qu'elle devient quand un message est retiré ou rejoué n'a pas été suivi.
- Ce que les signaux d'une parole coûtent au délai du premier mot : non mesuré.
- La mémoire de la relation dans notre code : non relevée.
- Les deux relevés du 01/12 ont été lus par Claude ; le code qu'ils citent, non.
