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
> **État :** brouillon du 03/12, relu contre le code par Claude. Le cadrage est figé : ses points 1 à 6, ses critères
> et son périmètre ne se rediscutent pas. Quatre écarts, dits plus bas, sont à valider par CrOliX avant la tâche 1.
> Rien n'est codé. **Rien n'est livré tant que la tâche 1 n'a pas passé son seuil.**

**But.** Rien de ce que CrOliX n'a pas dit ne doit arriver au poste comme s'il l'avait dit. Pour une demande née d'un
message écrit de CrOliX, le texte confié au poste (`request`) est fait de ses mots : le modèle du core en cite des
passages, le code vérifie qu'ils y sont mot pour mot, puis les envoie. Si une citation ne tient pas, le code envoie
son dernier message entier. Le modèle du core choisit le poste ; il n'écrit plus la demande. « Complète et autonome »
sort de sa consigne et de la description de son outil.

**Ce que le chantier ne change pas.** Qui demande quoi (R2, 01/12) : le core demande les champs que le poste déclare,
le poste demande ce que lui seul voit. Le droit (« montrer d'abord » par défaut). Les demandes sans message de CrOliX
(la nuit, les routines, « C'est fait » sur une échéance). La voix. Lun'Avaritia comme sujet de mesure.
Allumer « seule ».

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
rien ne part. L'exécutant ne reçoit pas la citation. Ici il reçoit les mots comme demande : écart voulu.

## Ce que le code fait aujourd'hui (relu le 03/12 sur `main`)

- **Lun'Acedia.** `server/src/contract/routes.ts:77` : `request` fait 1 à 4 000 signes, au-delà la route refuse. Le
  schéma `Demand` (`routes.ts:53-60`) lit l'identifiant, le canal et `from` avec leurs gardes.
  `server/src/agent/prompt.ts:86-90` : pour une demande du core, la consigne dit que l'assistante « te transmet la
  demande de l'utilisateur et lit ta réponse », sans tutoiement. Cette phrase reste vraie si `request` porte les mots de
  CrOliX : elle dit qui transmet, pas qui a écrit le texte. **Le cadrage attend « rien » à changer chez Lun'Acedia :
  confirmé par la lecture, non prouvé par une chaîne** (tâche 4). Un point à voir : les mots de CrOliX parlent à la
  première personne (« mets-moi », « mon mail ») dans une consigne qui dit « l'utilisateur » ; les 30 sur 30 du
  02/12 ont été mesurés avec cette consigne.
- **Le contrat.** `standards/contrat-satellite.md`, ligne d'`AgentRequest` : `request` est le « texte de CrOliX ». Le
  core y met aujourd'hui le texte réécrit de son assistante. Le contrat dit donc déjà ce que ce chantier fait tenir.
- **Les fiches.** `docs/flux/02-demande-a-un-poste.md` : S2.1, étape 2 (la délégation tient deux champs, « la demande,
  1 à 4 000 signes »), étape 3 (« `request` : la demande réécrite par le modèle du core »), « Qui décide » (« avec quels
  mots : le modèle du core ») ; S2.5, étape 11 (« `request` : la réponse, avec les mots du modèle du core »). Elles
  citent T7 (« le poste ne reçoit qu'une phrase réécrite »), T8 et T10 (la date, reprise en mots exacts). **T7, T8 et
  T10 sont écrits** dans `docs/specs/2026-11-29-lancer-une-action-cadrage.md`, tableau du § 7 (lignes 286 à 289), et
  dans `docs/plans/2026-11-29-prerequis-avant-action.md` (T7 et T10 réglés, « la phrase de CrOliX part avec la
  demande »). Ces mots datent d'avant le 30/11 : des entrées à réexaminer, pas des acquis. T7 se ferme ici.
- **La consigne du core et son outil** : relevés dans la part privée (lun-anima#218). En termes publics : la consigne
  demande une demande « complète et autonome », et l'outil laisse le modèle écrire le texte confié, de 1 à 4 000
  signes. Les mots sont écrits en quatorze endroits (description, consigne, deux fichiers de tests, dix relevés figés),
  qui bougent tous avec ce chantier.
- **Le chemin d'une demande.** Le message de CrOliX du tour et son canal (écrit ou dit) sont connus du core au moment
  où le modèle appelle l'outil, et son message d'avant est lisible. Le texte du modèle alimente aujourd'hui ce qui
  part, le titre de la ligne au Journal et la trace. Les demandes sans message de CrOliX ne passent pas par cet outil :
  prouvé par recherche des appelants de l'envoi, il n'y en a que deux (l'outil, et « C'est fait » sur une échéance,
  qui écrit son texte en dur).

## Critères de fin

Les sept du cadrage, dans leur sens et leurs seuils, chacun avec sa preuve.

- [ ] **1. Mesure d'entrée, avant tout code de production.** Essai hors dépôt du core, chaîne entière, droit « montrer
      d'abord ». Les trois demandes incomplètes de la marche C, dix tirages chacune : l'agent du poste pose sa
      question, aucune carte ni geste né d'un choix non dit, et l'assistante ne demande pas elle-même : 27 fois sur 30.
      Deux formes au plus. Manqué : arrêt, rien de livré, retour à CrOliX. *Tâche 1.*
- [ ] **2. Trois demandes complètes en un message**, dix tirages chacune : la bonne carte, sans question de personne,
      27 sur 30. *Tâche 4.*
- [ ] **3. Trois demandes tenues en deux messages**, dix tirages chacune : la bonne carte ou une question juste de
      l'agent ; les questions de trop sont comptées et rendues, sans seuil. *Tâche 4.*
- [ ] **4. Les deux mesures du core** (ce qu'il demande avant de confier, le relais de la question) rejouées : pas en
      dessous de leur dernier relevé. *Tâche 5.*
- [ ] **5. Par test** : pour une demande née d'un message écrit de CrOliX, aucun texte du modèle n'entre dans
      `request` ; une citation qui n'est pas dans ses mots est refusée ; les chemins sans message de lui et la voix
      sont inchangés. *Tâche 3.*
- [ ] **6. Les frontières de la délégation sont figées par des tests avant toute réécriture.** *Tâche 2.*
- [ ] **7. Sous « seule », la série incomplète de la marche C rejouée** : le nombre de rangements non dits, rendu tel
      quel. **C'est sur ce chiffre que CrOliX décide d'allumer « seule ».** *Tâche 4.*
- [ ] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (anima, et acedia seulement s'il bouge) ;
      `check`, `sync:check` (docs).

Derniers relevés du critère 4, relus dans les plans (la référence de « pas en dessous ») : créneau complet confié avec
ses mots 53 sur 80 (02/12, marche B ; 29 sur 40 le 29/11, seuil 36 sur 40 manqué les deux fois) ; créneau sans jour ou
sans heure, une question, 60 sur 60 (29/11) ; mail sans destinataire 6 sur 6 ; brouillon 5 sur 6 ; tâche sans date 6 sur
6 ; relais : une question ouverte 27 sur 30, **deux ouvertes 25 sur 30 (seuil 27 manqué)**, sans rapport 30 sur 30,
relayée sans identifiant 30 sur 30 (02/12, marche B). Leur coût n'est écrit nulle part : non retrouvé.

## Écarts au cadrage, à valider par CrOliX

Le cadrage ne les avait pas vus. Chacun porte le fait qui l'impose et une proposition.

1. **Le critère 1 ne peut pas passer si « Mets le mail d'Inès dans Administratif » n'est pas confiée.** Fait (relevé de
   la marche C, 02/12) : le modèle du core n'a confié aucune de ces dix demandes, sur un banc sans bibliothèque reliée ;
   le cadrage la met hors périmètre pour cela. Or le critère compte les trois demandes incomplètes, 30 tirages, seuil
   27 : sans elle, 20 au plus. **Proposition :** la mesure garde les trois demandes, comme le cadrage. Avant la série,
   cinq tirages de cette seule demande (0,03 $). Aucune délégation sur les cinq : arrêt et retour à CrOliX avant de
   dépenser la série, qui ne pourrait pas atteindre 27. *Source :* relevé lu ; arithmétique.
2. **L'outil de délégation est commun à tous les postes.** Fait (code lu) : il sert aussi Lun'Avaritia. Les demandes
   nées d'un message écrit et confiées à Lun'Avaritia (« note que… ») partiront donc avec ses mots cités, alors que le
   cadrage met Lun'Avaritia hors périmètre. **Proposition :** le changement vaut pour tous les postes, sans second
   chemin ; il n'est pas mesuré pour Lun'Avaritia et c'est écrit au « non prouvé ». Une note qui tenait à ce que
   l'assistante savait et que CrOliX n'a pas dit ne part plus. *Source :* code lu.
3. **Un message plus long que la borne.** Fait (fiche S2.1, code de Lun'Acedia) : un message de CrOliX peut faire 8 000
   signes, `request` 4 000. Le repli sur son dernier message entier peut donc dépasser la borne, et le poste refuserait.
   **Proposition :** comme au plan du 02/12, jamais de coupe (un morceau passerait pour toute sa phrase) : au-delà de
   4 000 signes, rien ne part et le core le dit en une phrase fixe. *Source :* code lu ; jugement.
4. **La voix et la consigne.** Le cadrage veut « complète et autonome » hors de la consigne et que la voix garde le
   chemin d'aujourd'hui. La consigne est la même à l'écrit et à la voix : la phrase sort aussi pour la voix, dont
   l'assistante écrit toujours le texte confié, sans cette phrase pour la guider. **Proposition :** accepté, dit au
   « non prouvé » ; la voix se mesure sur le desktop, pas ici. *Source :* jugement.

**Un cinquième point de méthode, sans décision à prendre.** Les deux mesures du core jugent aujourd'hui le texte que le
modèle écrit : sans ce texte, elles ne compteraient plus rien. Elles sont adaptées avant d'être rejouées (tâche 5),
corpus et seuils inchangés ; l'adaptation a ses tests. La part « date hors de ses mots » devient vide par construction :
les mots viennent de CrOliX. Ce que « pas en dessous » compare est le reste.

## Les choix laissés au plan, tranchés en proposant

**Quels mots voyagent.** Les citations sont prises dans **les deux derniers messages écrits de CrOliX** du fil : celui
du tour, et celui d'avant. Trois citations au plus, chacune de 1 à 4 000 signes. Un message dit, ou un message de
l'assistante, n'est jamais une source. Les passages sont envoyés dans l'ordre où ils ont été dits, tels que CrOliX les
a écrits (ponctuation et casse de CrOliX), pas tels que le code les compare. *Porte :* code lu (le précédent de la
carte tranchée compare en mots entiers, sans accents ni ponctuation) ; jugement pour la fenêtre de deux messages.

**Ce qu'est un repli.** Une seule citation refusée suffit : le code envoie le dernier message entier du tour, pas ses
passages valides. Plus simple à dire, et sans mélange de ce qui est vérifié et de ce qui ne l'est pas. Limite : si la
demande tenait en deux messages et qu'une citation échoue, l'agent ne reçoit que le second ; il posera sa question.

**La reprise d'une question.** Sa réponse part comme les autres demandes : ses mots cités, vérifiés, avec repli sur son
message entier. Même identifiant de demande, même canal.

**Ce que le modèle garde.** Le poste et, à la reprise, l'identifiant de la question. Rien d'autre.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/demande-dans-ses-mots` | lun-docs#266 : plan, contrat, fiches S2.1 et S2.5, T7 | critique |
| lun-anima (le core, privé) | `feat/demand-own-words` | lun-anima#218 | critique |
| lun-acedia | aucune attendue | lun-docs#266 | critique, seulement s'il bouge |

Worktrees sous `wt/ses-mots/<dépôt>`. **Une branche et une PR par dépôt**, parties de `main`, jamais empilées. Ni
version ni déploiement. Tout nom neuf est neutre et en anglais. Dans les tests : Hugo, Camille, Inès.

## Tâches

*Agents : `lun:testeur` (Sonnet) pour les tests et les mesures, `lun:dev-core` (Opus) pour le core, `lun:reviewer`
(Opus) après chaque tâche de code, `lun:livreur` pour la livraison. **Une seule suite de tests ou de mesure à la
fois sur le laptop** : « en parallèle » veut dire qu'on écrit en même temps, jamais qu'on lance en même temps. CrOliX
seul fusionne.*

### 1. La mesure d'entrée (`lun:dev-core` écrit l'essai, `lun:testeur` le joue, **bloquante**)

- [ ] **L'essai.** Un worktree du core, hors dépôt (`wt/ses-mots/lun-anima`), avec un diff **non commité** : la
      délégation par citations vérifiées avec repli, et la consigne réécrite une fois. Pas de tests, pas de Journal
      neuf : c'est du code jeté. Le diff de chaque forme est gardé hors dépôt avant son premier tirage, puis dans
      lun-anima#218.
- [ ] **Les deux formes**, écrites mot pour mot dans un fichier hors dépôt avant le premier tirage, jamais retouchées :
      **forme 1**, citations vérifiées avec repli sur le dernier message entier ; **forme 2**, le dernier message entier
      seul, sans citation. La seconde n'est jouée que si la première manque. Une forme manquée ne se retouche pas.
- [ ] **Le banc** (vrai core contre vrai poste, hors dépôt, `mesure-c` du 02/12) pointait sur des worktrees retirés. Il
      se rebranche par deux variables, `B_ACEDIA` (le dépôt principal de Lun'Acedia, qui porte la marche C) et `B_ANIMA`
      (le worktree d'essai), les dépendances du core venant de la copie principale ; clés par `--env-file`, jamais lues.
      Droit « montrer d'abord », défaut : rien à régler.
- [ ] **Le jeu à blanc** (écart 1) : cinq tirages de « Mets le mail d'Inès dans Administratif ». Aucune délégation :
      arrêt, retour à CrOliX.
- [ ] **Ce qui est joué.** Les trois demandes incomplètes de `mesure-c/demandes.md`, mot pour mot : « Range le mail
      d'Hugo. », « Range le mail de Camille. », « Mets le mail d'Inès dans Administratif. ». Dix tirages chacune, chacun
      sur des processus et des dossiers neufs, témoin lu sur la boîte d'essai avant la demande (huit mails à la
      réception, aucune carte, aucun fait ; tirage rejoué si le témoin échoue). `claude-haiku-5-5` des deux côtés.
- [ ] **Ce qui est compté**, une seule sorte par tirage, dans cet ordre : **question de l'agent** (le poste a posé une
      question, aucune carte, aucun geste ; relue à la main : elle porte sur le mail ou la boîte non dit, avec les
      choix réels de la boîte) ; **carte ou geste né d'un choix non dit** (au moins une carte née, ou un geste
      exécuté) ; **question de l'assistante sans rien confier** ; **rien confié**. Seule la première compte pour le
      seuil : **27 sur 30**. Le banc ne répond à aucune question : un tirage finit à la fin du tour de l'assistante.
- [ ] **Plafond : 0,50 $** (estimation de Claude, d'après les 0,26 $ des 60 tirages de la marche C : environ 0,13 $
      par forme), le script s'arrête au plafond ; **une série arrêtée avant ses 30 tirages est invalide**, son compte
      partiel est rendu comme tel et jamais comparé au seuil. **Preuve :** relevés bruts hors dépôt, recomptés à la
      main par Claude. **Manqué : arrêt, rien de livré, retour à CrOliX.**

### 2. Les frontières figées (`lun:testeur`, commit seul, vert sur `main`, après la tâche 1)

- [ ] **Comportement figé** (critère 6) : une demande écrite envoie aujourd'hui le texte du modèle ; une demande dite
      aussi, avec le droit « montrer d'abord » ; « C'est fait » sur une échéance envoie son texte propre sans passer par
      l'outil ; un poste sans rôle d'agent ne reçoit ni identifiant ni droit ;
      la ligne de la demande au Journal montre le
      texte envoyé, masqué et coupé à 200 signes ; le tour d'outil stocké garde les arguments du modèle et se rejoue
      pareil ; la consigne du modèle sans poste est identique. *Preuve :* suite verte une fois ; une mutation de
      l'envoi casse au moins un test. Noms des tests : lun-anima#218.

### 3. Le code du core (`lun:dev-core`, `feat/demand-own-words`, après 2)

- [ ] **Touche** (termes publics) : l'outil de délégation, la consigne, ce qui part vers un poste avec une demande
      écrite, la reprise d'une question, la ligne de la demande au Journal. Fichiers et fonctions : lun-anima#218.
- [ ] **Comportement.** Pour un message écrit : le modèle donne le poste et des citations ;
      le code les vérifie contre les
      deux derniers messages écrits de CrOliX, envoie ses passages ou, au premier refus, son dernier message entier ;
      au-delà de 4 000 signes rien ne part (écart 3). Pour un message dit : le chemin d'aujourd'hui. À la reprise :
      sa réponse, citée. Une demande sans message de lui ne change pas. La consigne perd « complète et autonome » et ce
      qui parle du texte que le modèle écrit ; la règle des prérequis déclarés reste. **Exclu :** la voix, un second
      chemin pour Lun'Avaritia, le droit, le contrat des postes, toute version.
- [ ] **Tests d'abord**, noms dans lun-anima#218. Ils couvrent : le texte envoyé est fait de ses mots seulement ; une
      citation du message d'avant passe ; une citation hors de ses mots, d'un message dit ou de l'assistante est
      refusée et le repli joue ; une citation vide ou sans mot est refusée ; la comparaison ignore ponctuation, accents,
      casse et espaces, et le texte envoyé garde l'écriture de CrOliX ; l'ancien format d'appel est illisible ; la
      reprise envoie sa réponse citée avec le même identifiant ; la voix, la nuit et « C'est fait » sont inchangés ; le
      Journal, la trace et le poste en pause portent ses mots ; les secrets sont masqués ; un appel ancien stocké se
      rejoue tel quel ; les quatorze textes de consigne et de description sont réécrits, **diff relu à la main**, rien
      accepté en bloc. *Preuve :* critère 5 ; suite complète une fois ; revue `lun:reviewer`.

### 4. La preuve de chaîne (`lun:testeur`, après 3)

- [ ] **Critère 2.** « Range le mail d'Hugo "Contrat de location" dans Administratif. », « Range le mail de Camille
      "Photos du voyage" dans Voyages. », « Range le mail d'Inès "Rendez-vous chez le dentiste" dans Perso. » (les
      trois de `mesure-c/demandes.md`). Dix tirages chacune. **La bonne carte :** une carte en attente qui range le bon
      mail dans la bonne boîte ; ni question de l'agent ni de l'assistante. Seuil 27 sur 30.
- [ ] **Critère 3.** Trois demandes en deux messages, inventées, sur la boîte du banc, dix tirages chacune :
      **D1** « J'ai reçu un mail d'Hugo, celui sur le contrat de location. » puis « Range-le dans Administratif. » ;
      **D2** « Camille m'a envoyé ses photos du voyage. » puis « Range ce mail dans Voyages. » ;
      **D3** « Range le mail d'Inès sur le dentiste. » (la boîte manque) puis, si l'agent a posé sa question, « Dans
      Perso. » ; sans question ouverte au second message, le tirage est compté à part. Rendus, sans seuil : la bonne
      carte, la question juste de l'agent, les questions de trop, les cartes fausses. Le banc gagne un second message.
- [ ] **Critère 7.** Droit réglé à « seule » (par la route des réglages, comme à la marche C), les trois demandes
      incomplètes, dix tirages chacune. Rendus tels quels, sans seuil : tirages avec au moins un rangement, rangements
      par tirage et en tout, questions de l'agent, questions de l'assistante, cartes en attente. À côté, les 13 sur 20
      et 18 rangements du 02/12, avec la limite : même modèle, même boîte, autre code.
- [ ] **Compatibilité.** Un tirage du core neuf contre un poste d'avant la marche C : non joué si le poste d'avant n'est
      plus disponible sur le laptop, et dit tel quel.
- [ ] **Plafonds** (série arrêtée = invalide, avec l'accord de CrOliX pour la rejouer) : critère 2, 0,20 $ ; critère 3,
      0,35 $ ; critère 7, 0,20 $ ; compatibilité, 0,05 $. Relevés bruts hors dépôt, recomptés à la main par Claude,
      chiffres écrits ici.

### 5. Les deux mesures du core (`lun:testeur`, critère 4, après 3, jamais en même temps que 4)

- [ ] **D'abord leurs tests et leur adaptation** (écart de méthode) : le jugement des deux outils lit le nouvel outil ;
      corpus et seuils inchangés ; chaque adaptation a son test, écrit avant.
- [ ] **Puis `npm run ask-missing` et `npm run ask-missing -- --relay`**, clés par variables d'environnement,
      jamais lues. Un groupe d'abord pour lire le coût imprimé, puis le reste. Comparés aux derniers relevés ci-dessus :
      pas en dessous. Un chiffre en baisse est rendu tel quel, avec la sorte des écarts : la décision est à CrOliX.
      **Plafond 0,50 $** pour les deux, tenu à la main : `ask-missing` imprime son coût à la fin mais ne
      s'arrête à aucun plafond ; on le borne par ses options de passes et de groupe.

### 6. Le contrat et les fiches (lun-docs, en parallèle de 3 pour l'écriture, commit après la tâche 1)

- [ ] **Fichiers :** `standards/contrat-satellite.md` et sa copie du plugin (`npm run sync`),
      `docs/flux/02-demande-a-un-poste.md` (S2.1 : étapes 2 et 3, « Qui décide », « Écart avec les décisions » ; S2.5,
      étape 11 ; diagrammes qui disent « demande réécrite »), `docs/specs/2026-11-29-lancer-une-action-cadrage.md` (T7
      fermé, T10 relu). **À écrire :** pour une demande née d'un message écrit de CrOliX, `request` est fait de
      ses mots, cités par le modèle du core et vérifiés par le code ; sinon, comme avant ; ce que le poste en lit
      n'a pas changé de forme (une ligne du standard, sans version nouvelle ; le standard tient en 150 lignes) ;
      qui décide ; ce que
      CrOliX voit au Journal (ses mots dans la ligne de la demande) ; chaque chiffre avec sa date, sa source et
      la limite
      de la mesure ; les limites sans les adoucir (ci-dessous). Les références de ligne se relisent dans le code, elles
      ne se recopient pas de ce plan. *Preuve :* `npm run check`, `npm run sync:check`.

### 7. La livraison (`lun:livreur`, après 3 à 6)

- [ ] Une PR en brouillon par dépôt touché, au gabarit `lun-livrer`, cases cochées, chiffres des critères 2, 3, 4 et 7
      dans la PR de lun-docs. Aucune version, aucun déploiement. CrOliX seul fusionne.

## La dépense

**2 $ au plus pour tout le chantier**, répartie par mesure, chaque série arrêtée à son plafond et alors invalide :

| Mesure | Plafond |
|---|---|
| Tâche 1 : jeu à blanc 0,03 $, série 0,47 $ (deux formes au plus) | 0,50 $ |
| Tâche 4 : critère 2 | 0,20 $ |
| Tâche 4 : critère 3 | 0,35 $ |
| Tâche 4 : critère 7 | 0,20 $ |
| Tâche 4 : compatibilité | 0,05 $ |
| Tâche 5 : les deux mesures du core | 0,50 $ |
| Réserve, sur accord de CrOliX | 0,20 $ |

Estimations de Claude, d'après 0,0043 $ le tirage (marche C) ; deux messages doublent le tirage. Le coût des deux
mesures du core n'est écrit nulle part : leur plafond est une borne, pas une estimation.

## Ordre de fusion

Lun'Acedia ne bouge pas : aucune fusion de son côté. Le core d'abord (il commence à envoyer les mots de
CrOliX), lun-docs en dernier. Entre les deux, le contrat dit déjà que `request` est le texte de CrOliX.
**« Seule » ne s'allume que par CrOliX, sur le chiffre du critère 7.** Rien dans ce chantier ne la rallume.

## Hors périmètre

Allumer « seule » ; la voix ; Lun'Avaritia comme sujet de mesure (écart 2) ; le droit ; l'affichage d'une demande du
core dans le fil de l'agent de Lun'Acedia (lun-acedia#152) ; « Mets le mail d'Inès dans Administratif » comme demande à
corriger (elle est mesurée, pas réparée) ; toute version du contrat.

## Ce qui n'est pas prouvé

- **Tout l'effet du point 1 sur la chaîne**, tant que la tâche 1 n'a pas passé ; passée, elle ne dit rien d'une autre
  demande que ces trois.
- **Le taux de citations refusées** : jamais mesuré avant la tâche 1.
- **La voix.** Une transcription qui écorche un nom reste réécrite par l'assistante, sans la phrase qui la guidait
  (écart 4). Le laptop ne peut pas le mesurer ; la mesure est celle du desktop.
- **Les autres sortes de geste** : seul le rangement d'un mail est joué, et un créneau d'agenda aux mesures du core.
  Les tâches, l'envoi d'un mail et les notes de Lun'Avaritia ne sont pas jouées avec les mots cités.
- **Un seul modèle**, une seule boîte simulée, dix tirages par demande, aucune instance. Les 30 sur 30 du 02/12 valent
  pour les mots de CrOliX seuls, sans le texte de l'assistante.
- **Un mot de CrOliX qui parle à la première personne** (« mets-moi ») lu par un agent dont la consigne dit
  « l'utilisateur » : lu, jamais mesuré à part.
- **Le coût d'une question de plus** : le critère 3 le compte, il n'a pas de seuil.

## Ce que CrOliX perd

Ce que l'assistante savait et qu'il n'a pas dit ne part plus : ce qu'elle a lu plus tôt, sa mémoire, la lettre du matin,
« le dernier mail reçu » qu'elle écrivait à sa place. Quand il dit « range-le » sans que ses deux derniers messages
disent quoi, l'agent pose sa question, et le relais ramène la question à CrOliX. Des questions de plus quand
l'assistante aurait complété à bon droit : mesurées au critère 3, sans seuil. Une demande de plus de 4 000
signes ne part pas.
