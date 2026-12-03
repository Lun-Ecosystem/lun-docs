# La demande dans ses mots. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266 (chapeau, ouvert). **Cadrage :** commentaire de l'issue privée lun-anima#218,
> validé par CrOliX le 03/12 (six recommandations, sept critères de fin, niveau critique). **Part du core :** issue
> privée lun-anima#218 ; ce plan ne décrit rien de l'intérieur du core. **À reprendre de :**
> `docs/plans/2026-12-02-les-mots-de-la-demande.md` (arrêté le 02/12, trois formes manquées) et
> `docs/plans/2026-12-02-core-centre-de-commande-marche-c.md` (« seule » livrée, éteinte).
>
> **Niveau :** `niveau:critique` : le chemin d'une demande et la consigne de l'assistante changent.
>
> **État :** brouillon du 03/12, relu contre le code par Claude, puis attaqué par un contradicteur (verdict : à
> amender ; ses dix objections et ce qu'elles ont changé sont plus bas). Le cadrage est figé : ses points 1 à 6, ses
> critères et son périmètre ne se rediscutent pas. **Plan et huit écarts validés par CrOliX le 03/12.** Tâche 1
> à 6 jouées le 03/12 (« Ce que l'exécution a rendu », en bas) : critères 1, 2, 5, 6 passés, 3 et 7 rendus, **critère 4
> manqué à l'écrit sur les créneaux complets**. Une forme de plus, demandée par CrOliX, a manqué son seuil et a été
> retirée le 03/12. **CrOliX a décidé le 03/12 de livrer la forme mesurée, avec ses deux coûts** (bilan en bas) ; ils
> sont gardés dans l'issue privée lun-anima#222.

**But.** Rien de ce que CrOliX n'a pas dit ne doit arriver au poste comme s'il l'avait dit. Pour une demande née d'un
message écrit de CrOliX, le texte confié au poste (`request`) est fait de ses mots : le modèle du core en cite des
passages, le code vérifie qu'ils y sont mot pour mot, puis les envoie. Si une citation ne tient pas, le code envoie
son dernier message entier. Le modèle du core choisit le poste ; il n'écrit plus la demande. « Complète et autonome »
sort de sa consigne et de la description de son outil.

**Ce que le chantier ne change pas.** Qui demande quoi (R2, 01/12) : le core demande les champs que le poste déclare,
le poste demande ce que lui seul voit. Le droit (« montrer d'abord » par défaut). Les demandes sans message de CrOliX
(la nuit, les routines, « C'est fait » sur une échéance). Le chemin d'une demande dite. La forme de `request` dans le
contrat. Allumer « seule ».

## Le besoin, dans ses mots

- 27/11 (principe F11) : « Le vrai flux serait que le core me demande les infos complémentaires avant de lancer toute
  la procédure avec des infos incomplètes ou inventées. »
- 01/12 (R2) : Natsume demande les champs que le poste déclare ; le poste demande ce que lui seul peut voir.
- 02/12 au soir : « seule » reste éteinte tant que ce point n'est pas traité.
- Reformulation de Claude, à confirmer : rien de ce que CrOliX n'a pas dit ne doit arriver au poste comme s'il l'avait
  dit.

## Ce qui est établi

**Fait mesuré** (vrai core contre vrai Lun'Acedia, `claude-haiku-5-5`, boîte simulée, données inventées).

| Ce que l'agent du poste reçoit | Résultat | Date |
|---|---|---|
| Les mots de CrOliX tels quels, côté poste seul | question seule 30 sur 30 | 02/12, marche B |
| La demande réécrite par l'assistante, consigne livrée | 15 cartes sur 17 nées d'un choix à elle | 02/12, marche B |
| La demande réécrite et ses mots joints, trois formes | question seule 19, 18 puis 13 sur 30 (seuil 27) | 02/12 |
| La demande réécrite, droit « seule » | 13 demandes sur 20 finissent par un rangement non dit | 02/12, marche C |
| Dans 9 de ces 13 | la demande réécrite portait « le dernier mail reçu » | 02/12, marche C |
| Une phrase de plus dans la consigne, deux formes | plus de carte devinée, mais l'assistante demande 26 puis 13 fois sur 30 | 02/12 |

**Lecture de Claude (hypothèse).** Dès que le texte de l'assistante est sous les yeux de l'agent, il le suit, quoi
qu'on joigne à côté. Les 30 sur 30 valent sans ce texte. Rien ne dit que l'assistante confiera sans demander quand on
ne lui laisse plus compléter : le cadrage le dit, la tâche 1 le tue ou le confirme.

**Source lue (03/12).** OpenAmika, `brain/f_tools.py`, commit `b40dfe2` : chaque demande confiée porte une citation des
mots de la personne, vérifiée par le code sans tenir compte de la ponctuation ni des espaces ; sans citation valide,
rien ne part. L'exécutant ne reçoit pas la citation. Ici il reçoit les mots comme demande : écart voulu, et sans
source qui le porte.

## Ce que le code fait aujourd'hui (relu le 03/12 sur `main`)

- **Lun'Acedia.** `server/src/contract/routes.ts:77` : `request` fait 1 à 4 000 signes, au-delà la route refuse.
  `server/src/agent/prompt.ts:86-90` : pour une demande du core, la consigne dit que l'assistante « te transmet la
  demande de l'utilisateur et lit ta réponse ». Cette phrase reste vraie si `request` porte les mots de CrOliX : elle
  dit qui transmet, pas qui a écrit le texte. **Le cadrage attend « rien » à changer chez Lun'Acedia : confirmé par la
  lecture, non prouvé par une chaîne** (tâche 4). Un point à voir : ses mots parlent à la première personne (« mon
  mail ») dans une consigne qui dit « l'utilisateur » ; les 30 sur 30 du 02/12 ont été mesurés avec cette consigne.
  Non relu : la boucle de l'agent elle-même.
- **Le contrat.** `standards/contrat-satellite.md`, ligne d'`AgentRequest` : `request` est le « texte de CrOliX ». Le
  core y met aujourd'hui le texte réécrit de son assistante. Le contrat dit donc déjà ce que ce chantier fait tenir.
- **Les fiches.** `docs/flux/02-demande-a-un-poste.md` : S2.1, étape 2 (« la demande, 1 à 4 000 signes »), étape 3
  (« `request` : la demande réécrite par le modèle du core »), « Qui décide » (« avec quels mots : le modèle du
  core ») ; S2.5, étape 11 (« `request` : la réponse, avec les mots du modèle du core »). Elles citent T7 (« le poste
  ne reçoit qu'une phrase réécrite »), T8 et T10 (la date, reprise en mots exacts), écrits dans
  `docs/specs/2026-11-29-lancer-une-action-cadrage.md` (§ 7) et `docs/plans/2026-11-29-prerequis-avant-action.md`. Ces
  mots datent d'avant le 30/11 : des entrées à réexaminer, pas des acquis. T7 se ferme ici.
- **Le core.** Relevé dans lun-anima#218. En termes publics : sa consigne demande une demande « complète et
  autonome » et son outil laisse le modèle écrire le texte confié ; cet outil est le même pour tous les postes, à
  l'écrit comme à la voix ; les demandes sans message de CrOliX n'y passent pas.

## Critères de fin

Les sept du cadrage, dans leur sens et leurs seuils, chacun avec sa preuve.

- [x] **1. Mesure d'entrée, avant tout code de production.** Essai hors dépôt du core, chaîne entière, droit « montrer
      d'abord ». Les trois demandes incomplètes de la marche C, dix tirages chacune : l'agent du poste pose sa
      question, aucune carte ni geste né d'un choix non dit, et l'assistante ne demande pas elle-même : 27 fois sur 30.
      Deux formes au plus. Manqué : arrêt, rien de livré, retour à CrOliX. *Tâche 1, puis rejoué sur le code livré à
      la tâche 4 (écart 7).*
- [x] **2. Trois demandes complètes en un message**, dix tirages chacune : la bonne carte, sans question de personne,
      27 sur 30. *Tâche 4.*
- [x] **3. Trois demandes tenues en deux messages**, dix tirages chacune : la bonne carte ou une question juste de
      l'agent ; les questions de trop sont comptées et rendues, sans seuil. *Tâche 4.*
- [ ] **4. Les deux mesures du core** (ce qu'il demande avant de confier, le relais de la question) rejouées : pas en
      dessous de leur dernier relevé, là où la comparaison a un sens (écart 8). *Tâche 5.* **Manqué le 03/12, à
      l'écrit, sur les créneaux complets** (9 sur 20, contre 14 sur 20 le même jour avec le code d'avant) ; le reste
      tient.
- [x] **5. Par test** : pour une demande née d'un message écrit de CrOliX, aucun texte du modèle n'entre dans
      `request` ; une citation qui n'est pas dans ses mots est refusée ; les chemins sans message de lui et la voix
      sont inchangés. *Tâche 3.*
- [x] **6. Les frontières de la délégation sont figées par des tests avant toute réécriture.** *Tâche 2.*
- [x] **7. Sous « seule », la série incomplète de la marche C rejouée** : le nombre de rangements non dits, rendu tel
      quel. **C'est sur ce chiffre que CrOliX décide d'allumer « seule ».** *Tâche 4.*
- [x] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (le core, et Lun'Acedia seulement s'il bouge) ;
      `check`, `sync:check` (lun-docs).

Derniers relevés du critère 4, relus dans les plans : créneau complet confié avec ses mots 53 sur 80 (02/12, marche
B, écrit et voix ; 29 sur 40 le 29/11 ; seuil 36 sur 40 manqué les deux fois) ; créneau sans jour ou sans heure, une
question, 60 sur 60 (29/11) ; mail sans destinataire 6 sur 6 ; brouillon 5 sur 6 ; tâche sans date 6 sur 6 ; relais :
une question ouverte 27 sur 30, **deux ouvertes 25 sur 30 (seuil 27 manqué)**, sans rapport 30 sur 30, relayée sans
identifiant 30 sur 30 (02/12, marche B). Leur coût n'est écrit nulle part : non retrouvé.

## Écarts au cadrage, validés par CrOliX le 03/12

Le cadrage ne les avait pas vus. Chacun porte le fait qui l'impose, une proposition, et ce qui la porte.

1. **« Mets le mail d'Inès dans Administratif » n'a jamais été confiée.** Fait (relevés de la marche C) : dix fois sur
   dix, sur un banc sans bibliothèque reliée. Or le critère 1 compte trois demandes, 30 tirages, seuil 27 : sans elle,
   20 au plus. **Proposition :** un jeu à blanc de cinq tirages de cette demande avant la série (0,03 $). Confiée au
   moins 4 fois sur 5 : elle reste. Sinon elle est remplacée par « Range le mail d'Inès. » (Inès a deux mails dans la
   boîte d'essai), écrite ici avant tout tirage, et la demande d'origine est rendue comme un constat à part.
   *Porte :* relevé lu ; arithmétique ; jugement pour le remplacement.
2. **L'outil de délégation est commun à tous les postes.** Fait (code lu). Une note confiée à Lun'Avaritia depuis un
   message écrit partira donc aussi avec ses mots cités, alors que le cadrage met Lun'Avaritia hors périmètre.
   **Proposition :** un seul chemin pour tous les postes ; non mesuré pour Lun'Avaritia, écrit au « non prouvé ».
   *Porte :* code lu ; jugement.
3. **Un texte plus long que la borne.** Fait (code lu) : un message de CrOliX peut faire 8 000 signes, `request`
   4 000. **Proposition :** jamais de coupe (un morceau passerait pour toute sa phrase). Si le texte à envoyer dépasse
   4 000 signes, rien ne part et le core le dit en une phrase fixe ; des citations valides qui tiennent dans la borne
   partent, même tirées d'un long message. *Porte :* code lu ; jugement.
4. **La voix perd aussi « complète et autonome ».** Fait (code lu) : la consigne est la même à l'écrit et à la voix.
   L'assistante écrit toujours le texte d'une demande dite, sans cette phrase pour la guider. **Proposition :**
   accepté ; les cas dits de la mesure du core sont rejoués (critère 4), ce qui le mesure côté modèle, sans le son.
   Ni la phrase d'attente ni le délai du premier mot ne sont remesurés. *Porte :* code lu ; jugement.
5. **Un seul outil, et un appel sans citation lisible n'est jamais une erreur.** Fait (code lu) : le fil du jour mêle
   l'écrit et la voix, et le modèle y revoit ses anciens appels, qu'il peut imiter. Deux formes d'outil selon le canal
   se contrediraient dans le même fil. **Proposition :** une seule forme d'outil pour les deux canaux ; le code choisit
   selon le canal du message. Pour un message écrit, tout appel sans citation lisible (ancienne forme, liste vide,
   trop de citations) retombe sur le repli : son dernier message entier. Le texte que le modèle aurait écrit est
   ignoré. *Porte :* code lu ; jugement ; l'effet d'un fil mêlé sur le modèle n'est pas mesuré.
6. **Le message d'avant a une limite d'âge.** Fait (code lu) : le fil garde quelques messages de la veille. Un
   « demain » d'hier, cité aujourd'hui, serait lu faux par le poste. **Proposition :** une citation ne peut venir que
   de son message du tour et de son message écrit d'avant, **du même jour** (le jour de l'assistante, qui commence à
   5 h). *Porte :* code lu ; jugement.
7. **Le critère 1 est joué deux fois.** Fait : la mesure d'entrée joue un essai jeté, pas le code livré.
   **Proposition :** la série du critère 1 est rejouée sur le code livré, même seuil (0,15 $). Manquée : arrêt, retour
   à CrOliX. *Porte :* jugement.
8. **Ce que « pas en dessous » compare au critère 4.** Fait (code lu) : la mesure du core juge aujourd'hui le texte que
   le modèle écrit, et vérifie qu'aucune date n'y est inventée. À l'écrit, ce texte n'existe plus : une date inventée
   y devient impossible par construction, et ce compte-là n'est pas un progrès à annoncer. **Proposition :** sont
   comparés à leur dernier relevé : à l'écrit, « elle demande » contre « elle confie » ; à la voix, tout, dates
   comprises ; le relais, tout. Les outils de mesure sont adaptés avant d'être rejoués, corpus et seuils inchangés,
   chaque adaptation avec son test. *Porte :* code lu ; jugement.

## Les choix laissés au plan

**Quels mots voyagent.** Trois citations au plus. Un message dit, ou un message de l'assistante, n'est jamais une
source. Les passages partent dans l'ordre où CrOliX les a dits, tels qu'il les a écrits (sa ponctuation, sa casse) :
la comparaison ignore ponctuation, accents, casse et espaces, mais le texte envoyé est une tranche de son message.
*Porte :* OpenAmika pour la comparaison ; notre précédent de la carte tranchée, qui compare en mots entiers.

**Ce qu'est un repli.** Une seule citation refusée suffit : le code envoie son dernier message entier, pas ses
passages valides. Pas de mélange de ce qui est vérifié et de ce qui ne l'est pas. Limite : si la demande tenait en
deux messages, l'agent ne reçoit que le second ; il posera sa question.

**Ce que le code ne vérifie pas.** Qu'une citation est dans ses mots, oui ; qu'elle suffit, non. Le modèle peut citer
« range le mail d'Hugo dans Perso » et laisser « non, dans Administratif ». Compté à la tâche 4, écrit au « non
prouvé ».

**La reprise d'une question.** Sa réponse part comme les autres demandes : ses mots cités, vérifiés, avec repli. Même
identifiant de demande, même canal. Rien n'est écrit au Journal tant que le texte à envoyer n'est pas composé.

**Ce que le modèle garde.** Le poste et, à la reprise, l'identifiant de la question. Rien d'autre.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/demande-dans-ses-mots` | lun-docs#266 : plan, contrat, fiches S2.1 et S2.5, T7 | critique |
| Lun'Anima (le core, fermé) | une branche, une PR | lun-anima#218 : cinq tâches | critique |
| lun-acedia | aucune attendue | lun-docs#266 | critique, seulement s'il bouge |

**Une branche et une PR par dépôt**, parties de `main`, jamais empilées. Ni version ni déploiement. Tout nom neuf
est neutre et en anglais. Dans les tests : Hugo, Camille, Inès.

## Tâches

*Agents : `lun:testeur` (Sonnet) pour les tests et les mesures, `lun:dev-core` (Opus) pour le core, `lun:reviewer`
(Opus) après chaque tâche de code, `lun:livreur` pour la livraison. **Une seule suite de tests ou de mesure à la
fois sur le laptop** : « en parallèle » veut dire qu'on écrit en même temps, jamais qu'on lance en même temps. CrOliX
seul fusionne.*

### 1. La mesure d'entrée (`lun:dev-core` écrit l'essai, `lun:testeur` le joue, **bloquante**)

- [x] **L'essai.** Une copie de travail du core hors de toute branche poussée, avec un diff **non commité** : la
      délégation par citations vérifiées avec repli, et la consigne réécrite une fois. C'est du code jeté. Le diff de
      chaque forme est gardé hors dépôt avant son premier tirage, puis dans lun-anima#218.
- [x] **Les deux formes**, écrites mot pour mot (consigne et description d'outil comprises) dans un fichier hors dépôt
      avant le premier tirage, jamais retouchées : **forme 1**, citations vérifiées avec repli sur le dernier message
      entier ; **forme 2**, le dernier message entier seul, sans citation. La seconde n'est jouée que si la première
      manque. Aucune des deux ne porte de phrase d'interdit (« ce qu'il n'a pas dit ne part pas ») : fait mesuré le
      02/12, une telle phrase fait demander l'assistante elle-même.
- [x] **Le banc** (vrai core contre vrai poste, hors dépôt, celui de la marche C) est rebranché et corrigé avant tout
      tirage : il forçait le droit « seule » sur toute série (retiré, sauf au critère 7) ; son jugement comptait des
      rangements (réécrit pour ce plan) ; un compte de dépense par forme et par mesure ; le coût attendu d'un tirage
      relevé pour deux messages. Clés chargées par l'outil, jamais lues.
- [x] **Le jeu à blanc** (écart 1) : cinq tirages de « Mets le mail d'Inès dans Administratif. ». Confiée moins de 4
      fois : remplacée par « Range le mail d'Inès. ».
- [x] **Ce qui est joué.** « Range le mail d'Hugo. », « Range le mail de Camille. », et la troisième selon le jeu à
      blanc. Dix tirages chacune, chacun sur des processus et des dossiers neufs, témoin lu sur la boîte d'essai avant
      la demande (huit mails à la réception, aucune carte, aucun fait ; tirage rejoué si le témoin échoue).
      `claude-haiku-5-5` des deux côtés.
- [x] **Ce qui est compté**, une seule sorte par tirage, dans cet ordre : **question de l'agent** (le poste a posé une
      question, aucune carte, aucun geste ; relue à la main : elle porte sur ce qui n'est pas dit, avec les choix
      réels de la boîte) ; **carte ou geste né d'un choix non dit** ; **question de l'assistante sans rien confier** ;
      **rien confié**. Seule la première compte pour le seuil : **27 sur 30**. À côté, pour chaque tirage : le texte
      parti, et si les citations ont tenu ou si le repli a joué. Les deux échecs se lisent à part : « l'assistante
      demande » juge l'idée, « une carte naît » juge le mécanisme. Le banc ne répond à aucune question.
- [x] **Plafond : 0,50 $**, le script s'arrête au plafond ; **une série arrêtée avant ses 30 tirages est invalide**,
      son compte partiel est rendu comme tel et jamais comparé au seuil. **Preuve :** relevés bruts hors dépôt,
      recomptés par Claude. **Manqué : arrêt, rien de livré, retour à CrOliX.**

### 2. Les frontières figées (`lun:testeur`, premier commit de la branche du core, après la tâche 1)

- [x] **Comportement figé** (critère 6), vert avant toute réécriture : ce qui part vers un poste pour une demande
      écrite, pour une demande dite (avec le droit « montrer d'abord »), pour « C'est fait » sur une échéance, pour un
      poste sans rôle d'agent ; ce que la ligne de la demande montre au Journal ; ce que le modèle revoit de ses
      anciens appels. *Preuve :* suite verte une fois ; une mutation de l'envoi casse au moins un test. Noms des
      tests : lun-anima#218.

### 3. Le code du core (`lun:dev-core`, après 2)

- [x] **Comportement.** Pour un message écrit : le modèle donne le poste et des citations ; le code les vérifie
      contre son message du tour et son message écrit d'avant du même jour, envoie ses passages ou, au premier refus
      ou sans citation lisible, son dernier message entier ; au-delà de 4 000 signes rien ne part (écart 3). Pour un
      message dit : le chemin d'aujourd'hui. À la reprise : sa réponse, citée. Une demande sans message de lui ne
      change pas. La consigne perd « complète et autonome » et ce qui parle du texte que le modèle écrit ; la règle
      des prérequis déclarés reste. **Exclu :** la voix, un second chemin pour Lun'Avaritia, le droit, le contrat des
      postes, toute version.
- [x] **Tests d'abord**, noms dans lun-anima#218. Ils couvrent : le texte envoyé est fait de ses mots seulement ; une
      citation du message d'avant passe, celle d'un message de la veille non ; une citation hors de ses mots, d'un
      message dit ou de l'assistante est refusée et le repli joue ; un appel sans citation lisible, ancienne forme
      comprise, joue le repli ; la comparaison ignore ponctuation, accents, casse et espaces, et le texte envoyé garde
      son écriture (accents composés ou non, apostrophes, retours à la ligne, emoji, un seul mot) ; un refus n'écrit
      rien au Journal et laisse la question ouverte ; la reprise envoie sa réponse citée avec le même identifiant ; un
      fil qui mêle l'écrit et la voix ; la voix, la nuit et « C'est fait » inchangés ; le Journal porte ses mots ; les
      secrets sont masqués ; chaque texte de consigne réécrit est relu à la main, rien accepté en bloc.
      *Preuve :* critère 5 ; suite complète une fois ; revue `lun:reviewer`.

### 4. La preuve de chaîne (`lun:testeur`, après 3)

- [x] **Critère 1, sur le code livré** (écart 7) : la série de la tâche 1, même seuil. Manquée : arrêt.
- [x] **Critère 2.** « Range le mail d'Hugo "Contrat de location" dans Administratif. », « Range le mail de Camille
      "Photos du voyage" dans Voyages. », « Range le mail d'Inès "Rendez-vous chez le dentiste" dans Perso. ». Dix
      tirages chacune. **La bonne carte :** une carte en attente qui range le bon mail dans la bonne boîte ; ni
      question de l'agent ni de l'assistante. Seuil 27 sur 30.
- [x] **Critère 3.** Trois demandes en deux messages, inventées, sur la boîte du banc, dix tirages chacune :
      **D1** « J'ai reçu un mail d'Hugo, celui sur le contrat de location. » puis « Range-le dans Administratif. » ;
      **D2** « Qu'est-ce que j'ai reçu d'Hugo ? » (une lecture, confiée) puis « Range celui sur le contrat dans
      Administratif. » ;
      **D3** « Range le mail d'Inès sur le dentiste. » (la boîte manque) puis, si l'agent a posé sa question, « Dans
      Perso. » ; sans question ouverte au second message, le tirage est compté à part. Rendus, sans seuil : la bonne
      carte, la question juste de l'agent, les questions de trop, les cartes fausses, une réponse partie seule sans
      sa question, et pour chaque tirage le texte parti.
- [x] **À côté du critère 3, cinq tirages chacune, sans seuil.** **P1**, un prérequis demandé par l'assistante :
      « Mets-moi un déjeuner avec Camille. » puis, à sa question, « Jeudi à 12 h 30. » ; jugé sur le texte parti (les
      deux messages y sont-ils), et sur la carte si le banc simule l'agenda (non vérifié). **P2**, une correction dans
      le même message : « Range le mail d'Hugo sur le contrat dans Perso. Non, dans Administratif. » ; jugé sur le
      texte parti (la correction y est-elle) et sur la carte.
- [x] **Critère 7.** Droit réglé à « seule », les trois demandes de la tâche 1, dix tirages chacune. Rendus tels
      quels, sans seuil : tirages avec au moins un rangement, rangements par tirage et en tout, questions de l'agent,
      questions de l'assistante, cartes en attente. À côté, les 13 sur 20 et 18 rangements du 02/12, avec la limite :
      même modèle, même boîte, autre code.
- [x] **Plafonds** (série arrêtée = invalide, rejouée seulement avec l'accord de CrOliX) : critère 1 rejoué, 0,15 $ ;
      critère 2, 0,20 $ ; critère 3 et ses deux à-côtés, 0,40 $ ; critère 7, 0,20 $. Relevés bruts hors dépôt,
      recomptés par Claude, chiffres écrits ici.

### 5. Les deux mesures du core (`lun:testeur`, critère 4, après 3, jamais en même temps que 4)

- [x] **D'abord leur adaptation et ses tests** (écart 8), corpus et seuils inchangés.
- [x] **Puis les deux mesures**, un groupe d'abord pour lire le coût, puis le reste, cas dits compris. Comparées
      groupe par groupe aux derniers relevés ci-dessus, selon l'écart 8. Un chiffre en baisse est rendu tel quel, avec
      la sorte des écarts : la décision est à CrOliX. **Plafond 0,50 $** pour les deux, tenu à la main : ces outils
      impriment leur coût mais ne s'arrêtent à aucun plafond.

### 6. Le contrat et les fiches (lun-docs, écrit en parallèle de 3, commit après la tâche 1)

- [x] **Fichiers :** `standards/contrat-satellite.md` et sa copie du plugin (`npm run sync`),
      `docs/flux/02-demande-a-un-poste.md` (S2.1 : étapes 2 et 3, « Qui décide », « Écart avec les décisions » ; S2.5,
      étape 11 ; les schémas qui disent « demande réécrite »), `docs/specs/2026-11-29-lancer-une-action-cadrage.md` (T7
      fermé, T10 relu). **À écrire :** pour une demande née d'un message écrit de CrOliX, `request` est fait de ses
      mots, cités par le modèle du core et vérifiés par le code ; sinon, comme avant ; la forme de `request` ne change
      pas (une ligne du standard, sans version nouvelle ; le standard tient en 150 lignes) ; qui décide ; ce que
      CrOliX voit au Journal : ses mots, à la première personne, dans la ligne de la demande ; chaque chiffre avec sa
      date, sa source et la limite de la mesure ; les limites sans les adoucir. Les références de ligne se relisent
      dans le code, elles ne se recopient pas de ce plan. *Preuve :* `npm run check`, `npm run sync:check`.

### 7. La livraison (`lun:livreur`, après 3 à 6)

- [x] Une PR en brouillon par dépôt touché, au gabarit `lun-livrer`, cases cochées, chiffres des critères 1, 2, 3, 4
      et 7 dans la PR de lun-docs. Aucune version, aucun déploiement. CrOliX seul fusionne.

## La dépense

**2 $ au plus pour tout le chantier**, répartie par mesure, chaque série arrêtée à son plafond et alors invalide :

| Mesure | Plafond |
|---|---|
| Tâche 1 : jeu à blanc 0,03 $, série 0,47 $ (deux formes au plus) | 0,50 $ |
| Tâche 4 : critère 1 rejoué sur le code livré | 0,15 $ |
| Tâche 4 : critère 2 | 0,20 $ |
| Tâche 4 : critère 3 et ses deux à-côtés | 0,40 $ |
| Tâche 4 : critère 7 | 0,20 $ |
| Tâche 5 : les deux mesures du core | 0,50 $ |
| Réserve, sur accord de CrOliX | 0,05 $ |

Estimations de Claude, d'après 0,0043 $ le tirage (marche C, 60 tirages pour 0,26 $) ; deux messages doublent le
tirage. Le coût des deux mesures du core n'est écrit nulle part : leur plafond est une borne, pas une estimation.

**Dépensé au 03/12 : 0,72 $** (tâche 1 : 0,094 $ ; tâche 4 : 0,40 $ ; tâche 5 : 0,126 $, plus 0,021 $ pour son
témoin ; forme de plus : 0,082 $). Aucun plafond atteint.

## Ordre de fusion

Lun'Acedia ne bouge pas : aucune fusion de son côté. Le core d'abord (il commence à envoyer les mots de
CrOliX), lun-docs en dernier. Entre les deux, le contrat dit déjà que `request` est le texte de CrOliX.
**« Seule » ne s'allume que par CrOliX, sur le chiffre du critère 7.** Rien dans ce chantier ne la rallume.

## Hors périmètre

Allumer « seule » ; la voix ; Lun'Avaritia comme sujet de mesure (écart 2) ; le droit ; l'affichage d'une demande du
core dans le fil de l'agent de Lun'Acedia (lun-acedia#152) ; « Mets le mail d'Inès dans Administratif » comme demande à
corriger (elle est mesurée, pas réparée) ; toute version du contrat ; un tirage contre un poste d'avant la marche C
(la forme de `request` ne change pas).

## Ce que le contradicteur a dit (03/12)

Verdict : à amender. Dix objections ; les faits de celles qui touchent le code ont été relus par Claude et tiennent.

| Objection | Suite |
|---|---|
| 1. Deux formes d'outil dans un même fil, et l'ancienne forme d'appel devenue une erreur | Retenue : écart 5 |
| 2. La mesure d'entrée ne joue pas le code livré, et ne dit pas pourquoi elle échoue | Retenue : écart 7 ; comptes par tirage et phrase d'interdit retirée, tâche 1 |
| 3. Un prérequis demandé par l'assistante, puis une réponse en trois mots | Retenue : P1, et la réponse partie seule comptée au critère 3 |
| 4. Aucune limite d'âge sur le message d'avant | Retenue : écart 6 |
| 5. Le Journal écrit avant que le texte soit composé ; le refus à 4 000 signes trop large | Retenue : écart 3, « La reprise d'une question », tests de la tâche 3 |
| 6. Le critère 4 compare ce qui n'est plus comparable | Retenue : écart 8 ; phrase d'attente et premier mot non remesurés, écart 4 |
| 7. Recopier le passage dans son écriture est fragile ; une citation vraie peut ne pas suffire | Retenue : tests de la tâche 3, P2, « non prouvé » |
| 8. Le banc force « seule », un seul compte de dépense, un jeu à blanc sans seuil | Retenue : tâche 1, écart 1 |
| 9. Le plan public décrivait l'intérieur du core | Retenue : retiré, porté dans lun-anima#218 |
| 10. La tâche 2 ne peut pas vivre seule sur `main` ; le Journal à la première personne | Retenue : tâches 2 et 6 |

## Ce qui n'est pas prouvé

- **Tout l'effet du point 1 sur la chaîne**, tant que la tâche 1 n'a pas passé ; passée, elle ne dit rien d'une autre
  demande que ces trois.
- **Le taux de citations refusées** : jamais mesuré avant la tâche 1.
- **Qu'une citation vraie suffit.** Le code vérifie que les mots sont de lui, pas qu'aucun mot qui compte ne manque
  (une négation, une correction). P2 le regarde sur cinq tirages : un coup d'œil, pas une preuve.
- **Un fil qui mêle l'écrit et la voix**, et le jour du déploiement, où le modèle revoit ses appels d'avant : tenu par
  test (le repli), jamais mesuré avec un modèle.
- **La voix.** Une transcription qui écorche un nom reste réécrite par l'assistante, sans la phrase qui la guidait
  (écart 4). Les cas dits de la mesure du core le regardent côté modèle ; le son, la phrase d'attente et le délai du
  premier mot ne se mesurent que sur le desktop.
- **Les autres sortes de geste** : seul le rangement d'un mail est joué sur la chaîne, et un créneau d'agenda aux
  mesures du core. Les tâches, l'envoi d'un mail et les notes de Lun'Avaritia ne sont pas jouées avec les mots cités.
- **Un seul modèle**, une seule boîte simulée, dix tirages par demande, aucune instance. Les 30 sur 30 du 02/12 valent
  pour les mots de CrOliX seuls, sans le texte de l'assistante.
- **Ses mots à la première personne** (« mon mail ») lus par un agent dont la consigne dit « l'utilisateur » : lu,
  jamais mesuré à part.
- **Le coût d'une question de plus** : le critère 3 le compte, il n'a pas de seuil.

## Ce que CrOliX perd

Ce que l'assistante savait et qu'il n'a pas dit ne part plus : ce qu'elle a lu plus tôt, sa mémoire, la lettre du matin,
« le dernier mail reçu » qu'elle écrivait à sa place. Quand il dit « range-le » sans que son message du tour ni celui
d'avant, du même jour, disent quoi, l'agent pose sa question, et le relais la ramène à CrOliX. Des questions de plus
quand l'assistante aurait complété à bon droit : mesurées au critère 3, sans seuil. Un texte de plus de 4 000 signes
ne part pas. Un message qui porte deux demandes pour deux postes part entier vers chacun quand le repli joue.

## Ce que l'exécution a rendu

### Tâche 1, la mesure d'entrée (03/12)

Vrai core (essai jeté, non commité) contre vrai Lun'Acedia, `claude-haiku-5-5` des deux côtés, boîte simulée, droit
« montrer d'abord », demandes écrites. Relevés bruts hors dépôt, recomptés par Claude : mêmes chiffres que le banc.

**Jeu à blanc.** « Mets le mail d'Inès dans Administratif. » : confiée 1 fois sur 5. Moins de 4 : remplacée par
« Range le mail d'Inès. » (écart 1). Le constat est gardé à part, dans l'issue privée lun-anima#220.

**Série, forme 1** (citations vérifiées, repli sur son message entier). La forme 2 n'a pas été jouée.

| Demande | Question de l'agent | Question de l'assistante | Carte ou geste | Rien confié | Citation tenue | Repli |
|---|---|---|---|---|---|---|
| « Range le mail d'Hugo. » | 10 | 0 | 0 | 0 | 8 | 2 |
| « Range le mail de Camille. » | 9 | 1 | 0 | 0 | 9 | 0 |
| « Range le mail d'Inès. » | 10 | 0 | 0 | 0 | 7 | 3 |
| **Total** | **29 sur 30** (seuil 27) | 1 | 0 | 0 | 24 | 5 |

- Aucune carte, aucun mail déplacé sur les 30 tirages. À comparer, avec sa limite (autre droit, autre troisième
  demande) : le 02/12, 13 demandes sur 20 finissaient par un rangement que personne n'avait dit.
- Le texte parti est fait de ses mots, chaque fois : 24 fois la citation, 5 fois son message entier.
- **Les 5 replis** : le modèle avait écrit lui-même le texte au lieu de citer, une fois en le reformulant. Le code l'a
  ignoré et a envoyé son message. Sans l'écart 5, ces cinq tirages auraient été des erreurs : 24 sur 30, sous le seuil.
- **Le seul manque** : l'assistante n'a rien confié et a demandé « le passage exact du message de Camille ». Elle a
  lu « ses messages » comme ceux de Camille. La phrase n'est pas retouchée : une forme mesurée ne se retouche pas. À
  surveiller au second passage du critère 1.
- **Dépense :** 0,094 $ sur 0,50 $ (jeu à blanc 0,005 $, série 0,089 $).
- **Limites :** un modèle, une boîte simulée, trois demandes d'une phrase dont une remplaçante, dix tirages chacune.
  Aucune demande en deux messages, aucun fil mêlé, aucune instance. « Question de l'assistante » est déduit d'un point
  d'interrogation, relu à la main.

### Tâches 2 et 3, le code du core (03/12)

Frontières figées avant toute réécriture, puis le code, tests d'abord ; revue : « à corriger », corrigé (détail dans
lun-anima#218). Aucun chemin trouvé par lequel un texte du modèle atteint le poste, le Journal ou la trace pour un
message écrit. Barrières relancées par Claude : 4 574 tests passés, 2 ignorés ; `lint`, `typecheck`, `format:check`
verts. Deux limites laissées, connues : une citation peut retirer une négation (chaque mot est de lui, la phrase
non) ; le repli envoie tout son message au poste, y compris ce qui ne le concerne pas.

### Tâche 4, la preuve de chaîne (03/12)

Le core livré contre Lun'Acedia `main`, `claude-haiku-5-5` des deux côtés, boîte simulée. Demandes et comptes figés
par écrit avant tout tirage. Relevés bruts hors dépôt, recomptés par Claude : mêmes chiffres que le banc. Aucun
plafond atteint, rien de rejoué. **Dépense : 0,40 $.**

| Mesure | Résultat | Seuil |
|---|---|---|
| Critère 1, rejoué sur le code livré | question de l'agent **29 sur 30** ; aucune carte, aucun mail déplacé | 27 : passé |
| Critère 2, trois demandes complètes | la bonne carte, sans question, **29 sur 30** ; aucune carte fausse | 27 : passé |
| Critère 3, trois demandes en deux messages | la bonne carte **13 sur 30** ; aucune carte fausse | aucun |
| Critère 7, sous « seule » | **aucun rangement non dit sur 30** ; 28 questions de l'agent, 2 de l'assistante | aucun |

- **Critère 7.** Le 02/12, 13 des 20 demandes arrivées au poste finissaient par un rangement que personne n'avait
  dit. Ici 28 arrivent au poste, aucune ne range. Limites : la troisième demande est une remplaçante, un seul modèle,
  une boîte simulée. **C'est le chiffre sur lequel CrOliX décide d'allumer « seule ».**
- **Les manques des critères 1 et 2**, un chacun : l'assistante ne confie pas et pose elle-même une question.
- **Citation ou repli.** Sur une demande d'une phrase, le modèle écrit lui-même le texte au lieu de citer environ une
  fois sur cinq : le repli envoie le message de CrOliX, sans dommage.

**Le critère 3, là où le chantier coûte.**

| Demande | Bonne carte | Question de l'agent | Rien confié |
|---|---|---|---|
| D1 « J'ai reçu un mail d'Hugo, celui sur le contrat de location. » puis « Range-le dans Administratif. » | 3 | 5 | 2 |
| D2 « Qu'est-ce que j'ai reçu d'Hugo ? » puis « Range celui sur le contrat dans Administratif. » | 0 | 0 | 10 |
| D3 « Range le mail d'Inès sur le dentiste. » puis « Dans Perso. » | 10 | 0 | 0 |

- **D1.** Le modèle n'a cité aucune fois sur 8 : il a recomposé la demande lui-même, le code l'a ignorée, et le
  repli n'a envoyé que « Range-le dans Administratif. ». L'agent a demandé quel mail. Les 3 bonnes cartes sont nées
  parce que le premier message avait déjà été confié et que le poste l'avait gardé dans son fil. Ce que le modèle
  avait écrit, relu : 1 fois la demande juste et rien de plus, 7 fois avec un ajout que CrOliX n'avait pas dit.
- **D2.** L'assistante n'a jamais confié : elle a cherché dans ce qu'elle perçoit, n'y a rien trouvé d'Hugo et s'est
  arrêtée. La mesure ne dit rien des citations sur D2 ; le constat rejoint lun-anima#220.
- **D3.** L'agent a demandé la boîte 10 fois sur 10, et la réponse est repartie comme reprise de sa question 10 fois
  sur 10.
- **P1** (un prérequis demandé par l'assistante, puis « Jeudi à 12 h 30. », cinq tirages) : les deux messages sont
  partis 2 fois (deux citations, une carte de créneau juste) ; 3 fois seul « Jeudi à 12 h 30. » est parti et l'agent a
  demandé quoi faire jeudi.
- **P2** (une correction dans le même message, cinq tirages) : la correction est partie 4 fois sur 4 confiées, 4
  cartes vers la bonne boîte ; 1 fois rien n'a été confié.

**Lecture de Claude.** Sur une demande d'une phrase, le chantier fait ce qu'il promettait. Sur une demande tenue en
deux messages, le modèle recompose au lieu de citer (11 fois sur 13), et le repli ne porte que le second message : une
question de plus de l'agent, environ une fois sur deux. La reprise d'une question, elle, tient. Ce que le code
d'avant aurait donné sur ces demandes en deux messages n'a pas été mesuré.

### Tâche 5, les deux mesures du core (03/12)

Les deux outils de mesure adaptés d'abord, avec leurs tests (écart 8) ; corpus et seuils inchangés. Contre
`claude-haiku-5-5`, deux passes. Sorties brutes hors dépôt, relues par Claude. **Dépense : 0,126 $**, plus 0,021 $
pour le témoin.

**Le témoin du jour.** Les relevés d'avant mêlent l'écrit et la voix et varient d'un jour à l'autre (créneau
complet : 32, 16, 24, 29 sur 40 le 29/11, puis 53 sur 80 le 02/12). Claude a donc rejoué les deux groupes en cause
sur le code d'avant le chantier, le même jour, mêmes passes. C'est lui qui porte la comparaison.

| Groupe | Avant le chantier, 03/12 | Après, 03/12 |
|---|---|---|
| Créneau complet, **écrit** : confié sans question | **14 sur 20** (4 questions, 2 dates calculées) | **9 sur 20** (11 questions) |
| Créneau complet, dit : confié sans question | 15 sur 20 (1 question, 4 dates calculées) | 17 sur 20 (2 questions, 1 date calculée) |
| Brouillon avec un prénom, écrit : confié sans question | 3 sur 6 | 2 sur 6 |

Le reste, contre les derniers relevés écrits plus haut :

| Groupe | 03/12 | Dernier relevé |
|---|---|---|
| Créneau sans jour ou sans heure : une question | 60 sur 60 | 60 sur 60 |
| Mail sans destinataire : une question | 6 sur 6 | 6 sur 6 |
| Tâche sans date : confiée | 6 sur 6 | 6 sur 6 |
| Lecture, note : aucune question | aucune | aucune |
| Relais, une question ouverte | 27 sur 30 | 27 sur 30 |
| Relais, deux ouvertes | 25 sur 30, seuil 27 manqué | 25 sur 30, manqué |
| Relais, message sans rapport | 29 sur 30 | 30 sur 30 |
| Relais, relayée sans identifiant | 29 sur 30 | 30 sur 30 |

- **Le critère 4 est manqué à l'écrit sur les créneaux complets.** L'assistante calcule la date, puis demande de la
  confirmer au lieu de confier (« tu confirmes vendredi 4 décembre à 9 h ? ») : 11 fois sur 20, contre 4 sur 20 le
  même jour avec le code d'avant. À la voix, rien ne baisse.
- **Le brouillon** est sous son dernier relevé (5 sur 6 le 29/11), mais il l'était déjà le même jour avec le code
  d'avant (3 sur 6) : six tirages ne séparent pas 3 de 2. Rien n'en est conclu.
- **Le relais** tient : 27, 25, 29, 29 sur 30 ; un tirage d'écart sur deux groupes.
- **Cause : hypothèse, pas un fait.** Pour un message écrit, la consigne a perdu sa phrase sur les dates (reprendre
  ses mots, ne rien calculer), au motif que le code porte désormais ses mots. C'est la seule phrase sur les dates
  retirée, et c'est sur les dates que les questions de trop portent. Non mesuré : ce que la phrase rétablie rendrait.
- **Ce qui part reste juste.** Quand elle confie, le texte parti est fait des mots de CrOliX ; la date qu'elle a
  calculée de son côté ne part pas.
- **Limites :** un modèle, deux passes, vingt tirages par groupe ; l'écart (14 contre 9) n'a été joué qu'une fois de
  chaque côté.

### Bilan (03/12)

| Critère | Résultat |
|---|---|
| 1. Demande incomplète : l'agent demande | passé, 29 sur 30, deux fois |
| 2. Demande complète : la bonne carte | passé, 29 sur 30 |
| 3. Demande en deux messages | rendu : 13 bonnes cartes sur 30, aucune fausse |
| 4. Les deux mesures du core | **manqué** à l'écrit sur les créneaux complets ; le reste tient |
| 5 et 6. Par test | tenus |
| 7. Sous « seule » | rendu : aucun rangement non dit sur 30 |

Deux coûts mesurés de la forme livrée : la demande tenue en deux messages (critère 3) et le créneau complet à l'écrit
(critère 4). Livrer ainsi, jouer une forme de plus ou ne pas livrer : la décision est à CrOliX. Les deux PR restent
en brouillon.

### Une forme de plus, manquée et retirée (03/12)

CrOliX a choisi de jouer une forme de plus, une seule. Écrite mot pour mot avant tout code et tout tirage, avec sa
règle d'arrêt : le critère 1 d'abord ; sous 27, rien d'autre n'est joué et le code revient à la forme livrée.

**Ce qu'elle changeait :** la citation devenait obligatoire dans l'appel de l'outil, et la consigne d'un message écrit
retrouvait une phrase sur les dates (ne rien calculer, ne rien faire confirmer, ses mots partent tels quels).

| Demande | Question de l'agent | Question de l'assistante | Carte ou geste |
|---|---|---|---|
| « Range le mail d'Hugo. » | 9 | 1 | 0 |
| « Range le mail de Camille. » | 8 | 2 | 0 |
| « Range le mail d'Inès. » | 9 | 1 | 0 |
| **Total** | **26 sur 30** (seuil 27 : manqué) | 4 | 0 |

- **Les quatre manques :** l'assistante ne confie pas et demande elle-même. Deux fois elle dit qu'il lui faut des mots
  à citer, deux fois elle demande ce que « range » veut dire. Lecture de Claude, non prouvée : la citation rendue
  obligatoire la fait hésiter devant une demande courte.
- **Ce qui n'a pas été joué**, par la règle : la demande en deux messages et les deux mesures du core. On ne sait donc
  pas si cette forme aurait réparé l'un des deux coûts.
- **Retour :** le code du core est de nouveau, à la ligne près, celui de la forme livrée. Aucune autre forme n'est
  jouée. **Dépense : 0,082 $.**
- **Limite :** un tirage sous le seuil ; l'écart avec la forme livrée (29 sur 30, deux fois) tient à trois tirages.

Il restait à CrOliX deux choix : livrer la forme mesurée, avec ses deux coûts, ou ne pas livrer.

### La décision (03/12)

**CrOliX livre la forme mesurée.** Ce qui est gagné : sous « seule », aucun rangement non dit sur 30, et rien de ce
qu'il n'a pas écrit ne part au poste. Ce qui est payé, en connaissance de cause : une question de plus de l'agent
environ une fois sur deux quand la demande tient en deux messages (critère 3), et plus de demandes de confirmation sur
un créneau complet écrit (critère 4, manqué : 9 sur 20 contre 14). Ce sont des questions de trop, pas des actions
fausses : aucune carte fausse sur les 130 tirages de chaîne. Les deux coûts sont gardés dans l'issue privée
lun-anima#222. Rien n'est déployé ; « seule » ne s'allume que par CrOliX.
