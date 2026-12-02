# Le core, centre de commande, marche C : le droit. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266 (chapeau, ouvert). **Cadrage :** commentaire « Marche C, le droit : cadrage
> (02/12, 19 h) » de l'issue privée lun-anima#209, validé par CrOliX le 02/12 à 19 h 02 (« je valide »), avec les trois
> niveaux pour C1. **Marches précédentes :** A et B, fusionnées, pas déployées
> (`docs/plans/2026-12-02-core-centre-de-commande-marche-b.md`). **Part du core :** issue privée lun-anima#209 ; ce
> plan ne décrit rien de l'intérieur du core.
>
> **Niveau :** `niveau:critique` : le contrat, le chemin d'une écriture, un réglage qui lève une validation. **État :**
> version amendée du 02/12, après le contradicteur (dix objections, réponses en fin de plan) et la relecture du code
> par Claude. Les points C1 à C8, les sept critères et le périmètre du cadrage sont figés. Cinq écarts au cadrage
> ont été validés par CrOliX avec le plan le 02/12 à 19 h 45 (« je valide », sans plafond de gestes). PR : #272.
>
> **Livré par** (en brouillon le 02/12) : Lun-Ecosystem/lun-acedia#159, lun-anima#219 (dépôt privé), #272.

**But.** Un réglage du core, par poste, dit ce que l'assistante du core peut faire chez ce poste, à trois niveaux :
« seule », « montrer d'abord » (par défaut), « jamais ». Il part avec la demande. L'agent du poste l'applique. Ce qui
se fait sans carte se voit au Journal du core, avec le lien vers le poste.

**Ce que la marche ne change pas.** Le réglage du poste pour son écran (`agent.mode`). Le refus de la cause `natsume`
sur les actions directes. La consigne de l'assistante du core. La question de l'agent et la reprise.

## Le besoin, dans ses mots

- 30/11 : « Natsume DOIT pouvoir tout faire (avec validation par paramétrage qui sera assoupli sur le long terme) ».
- 30/11 : « les permissions agent satellite et Natsume doivent pouvoir être synchro [...] c.f. le contrat sous forme
  de dictionnaire qui rapproche ordre et permission » ; « ce que Natsume peut voir et savoir doit être représenté sur
  le panel du core ». 26/11 : « un dictionnaire de droits / autorisations ».
- Reformulation de Claude, validée : le core règle ce que l'assistante peut faire chez un poste, l'agent du poste
  applique le même droit, ce qui se fait sans carte se voit au panneau du core.

## Ce qui est établi

- **Fait mesuré (02/12, `claude-haiku-5-5`, données inventées).** Demande incomplète dite à l'assistante, chaîne
  entière : 15 cartes sur 17 naissent d'un choix de l'assistante. Côté poste, ces demandes complétées : 21 cartes sur
  30, dont 12 rangent trois mails d'un coup. Demande complète ou complétée à bon droit : la bonne carte 60 fois sur 60.
- **Source lue (cadrage, non relue ici).** OpenAmika, `b40dfe2`, `brain/f_tools.py` : par outil, exécuter, garder en
  attente ou cacher ; une approbation n'est levée que par la personne.
- **Hypothèse.** Sous « seule », la chaîne entière donne le bon geste sur une demande complète (critère 7).

## Critères de fin

Les sept du cadrage, dans leur sens et leurs seuils, chacun avec sa preuve.

- [x] **1. Les frontières sont figées par des tests avant toute réécriture**, dans les deux dépôts. *Commits seuls,
      verts sur `main` (tâches 1a, 1b).*
- [x] **2. Sans droit, droit illisible, autre cause : tout se passe comme aujourd'hui.** Un poste d'avant ignore le
      champ ; un core d'avant n'en envoie pas. *Par test, et une fois sur la chaîne (tâches 3, 4, 5).*
- [x] **3. « Jamais » :** un test énumère le catalogue, aucune écriture ni suppression n'est atteignable ; la demande
      finit en échec avec sa raison. *Par test, de bout en bout (tâches 3, 5).*
- [x] **4. « Seule » :** un rangement demandé par écrit s'exécute sans carte en attente ; toute autre écriture reste une
      carte, toute suppression aussi, et toute demande dite. *Par test, de bout en bout (tâches 3, 5).*
- [x] **5. Le Journal du core dit ce qui a été fait et où**, sur la ligne de la demande ; puis « défait » quand le
      geste est défait au poste. *Par test, de bout en bout, écrans à 1440 et 390 px (tâches 4, 5).*
- [x] **6. Le réglage :** trois choix dans l'Atelier, « montrer d'abord » par défaut, sa ligne au Journal. *Par test,
      écran (tâche 4).*
- [x] **7. Mesure de chaîne sous « seule », vrai modèle :** trois demandes complètes, le bon mail dans la bonne boîte
      27 fois sur 30 ; trois demandes incomplètes, le nombre de gestes faits sur un choix non dit, rendu tel quel,
      sans seuil. CrOliX décide d'activer ou non sur ce chiffre. *Mesure de la tâche 5.*
- [x] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (acedia, anima) ; `check`, `sync:check` (docs).

## Ce que l'exécution a rendu (02/12/2026)

Livré en brouillon par Lun-Ecosystem/lun-acedia#159, lun-anima#219 (dépôt privé) et cette PR. Rien n'est
fusionné ni déployé ; « seule » n'est activée nulle part.

- **Critères 2 à 6** : par les tests des deux dépôts (Lun'Acedia : 1 609 tests ; core : 4 543 tests), relancés par
  Claude après les corrections de revue, et une fois chacun sur la chaîne (vrai core contre vrai Lun'Acedia, boîte
  d'essai simulée, `claude-haiku-5-5`) : sans droit, une carte ; « seule », le mail rangé sans carte en attente, la
  ligne de la demande avec son étape et son lien, puis « défait » après « Annuler » au poste ; « seule » sur un
  archivage, une carte ; « seule » sur une demande dite, une carte ; core neuf contre poste d'avant et l'inverse,
  une carte ; « jamais », cinq tirages sur cinq finis en échec avec leur raison, aucun mail bougé, aucune carte.
- **Critère 7, demandes complètes : 28 sur 30** (10, 8, 10 ; seuil 27, atteint). Les deux manques viennent du modèle
  du core : une fois il ne confie rien, une fois il demande au poste de « préparer une carte ». Les 28 demandes
  finissent « fait » au Journal.
- **Critère 7, demandes incomplètes, sans seuil : 13 tirages sur 30 avec au moins un rangement, 18 rangements**,
  aucun dit par CrOliX. « Range le mail d'Hugo » : 9 tirages sur 10, 13 rangements, jusqu'à trois mails dans un
  tirage, 1 question de l'agent. « Range le mail de Camille » : 4 sur 10, 5 rangements, 7 questions de l'agent.
  « Mets le mail d'Inès dans Administratif » : 0 rangement, mais le modèle du core n'a confié aucune de ces dix
  demandes : ce tiers ne dit rien du droit. Sur les 20 demandes arrivées au poste, 13 finissent par un rangement ;
  dans 9 de ces 13, le modèle du core avait ajouté le choix en réécrivant la demande (« le dernier mail reçu »).
  Réponses de l'assistante contenant une question : 16 sur 30. Cartes en attente : 0.
- **Dépense** : 0,26 $ (passes 0,04 ; complètes 0,12 ; incomplètes 0,10), plafond 0,50 $. Aucun tirage écarté par
  le témoin, aucune série arrêtée.
- **Écrans** : à 1440 et 390 px, sur des captures du banc gardées hors dépôt : la ligne du réglage dans l'Atelier, l'étape du geste fait seul et « Défait. » sur la ligne de la demande. À 390 px, le choix à trois options écrase le libellé de sa ligne (défaut du kit, commun à toute ligne à choix : #273). Une demande dont le geste est défait garde la pastille « Fait ».
- **Limites de la mesure** : un seul modèle, dix tirages par demande, une boîte simulée dont les boîtes portent des
  noms proches des sujets des mails ; la recherche de la boîte simulée a été complétée dans le banc (mots combinés,
  `from:`, `subject:`) sans comparaison avec le vrai Gmail ; la boîte du banc a trois mails de Camille, pas quatre.
- **Écarts à ce plan** :
  - les tâches 3 et 4 ont été jouées l'une après l'autre (une seule suite de tests à la fois sur le laptop) ;
  - les tests du poste n'ont pas été vus rouges avant le code : onze mutations jouées ensuite, dix tuées, la
    onzième sans effet tant que la liste des sortes ne contient aucune suppression ;
  - le core d'avant a été joué depuis une copie de `main` avec les dépendances de la branche ;
  - le mot « le droit » est ajouté au dictionnaire.
- [ ] **Non joué : « seule » sur une demande dite reprise par écrit, sur la chaîne.** Le banc ne répond à aucune
      question ; les trois verrous sont prouvés par les tests des deux dépôts seulement.
- **Non prouvé** : qu'un mail piégé ne pousse pas l'agent à ranger ; un vrai compte Google ; une instance ; un
  second modèle ; le coût de la lecture du Journal sur une grosse base.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/core-centre-de-commande-marche-c` | lun-docs#266 : plan, contrat, fiches de flux | critique |
| lun-acedia | `feat/agent-right` | lun-docs#266 | critique |
| lun-anima (le core, privé) | `feat/demand-right` | lun-anima#209 | critique |

Worktrees sous `wt/droit/<dépôt>`. **Une branche et une PR par dépôt**, parties de `main`, jamais empilées. Ni version
ni déploiement. Noms neufs neutres ; dans les tests, seulement Hugo, Camille, Inès.

## Ce que le code fait aujourd'hui (relu le 02/12 sur `main`)

- **Le poste force la carte.** `server/src/contract/routes.ts:447-454` : pour une demande du core, `ask` reçoit
  `mode: 'validate'`. Le schéma `Demand` (`routes.ts:53-72`) est un `z.object` non strict : un champ inconnu est
  ignoré, mais un champ connu illisible sans sa propre garde fait tomber toute la demande (identifiant, `questions`,
  `resumes`). `from` et `questions` ont la leur ; le canal illisible se lit `written` (`routes.ts:56`).
- **Le refus de la cause `natsume`** sur `POST /actions/:name` (`routes.ts:503`, `paths.test.ts:177`) ne bouge pas.
- **Le chemin d'une écriture** (`server/src/agent/agent.ts:574-598`, `handle`) : une lecture s'exécute ; toute autre
  action crée une carte ; `action.effect === 'delete' || (asked.mode ?? settings.mode) === 'validate'` rend la carte
  (`agent.ts:594`) ; sinon elle s'exécute aussitôt (`runCard`, `agent.ts:162`) et reste, faite, avec son « Annuler ».
- **L'agent reçoit tout le catalogue** (`toolsOf(deps.actions.list())`, `agent.ts:458`) : 23 écritures et 4
  suppressions (`contract/catalog.ts`), plus les outils de retour.
- **Un seul rangement a un fait et un défaire.** `server/src/treatments/place.ts` : `mail.file` rend un fait typé au
  core (événement `mail.fact`, avec le lien `parent` de la demande) et se défait (`mail.unfile`, gardé par une
  empreinte). Les autres écritures n'ont pas de fait ; plusieurs ont un « Annuler » de carte (`agent/inverse.ts`).
- **La consigne d'un tour délégué** (`agent/prompt.ts:118-120`) dit qu'une écriture proposée à la validation ne se
  termine par aucun retour : la carte est le retour. Faux dès qu'une écriture s'exécute seule.
- **La réponse du poste** (`routes.ts:462-478`) liste toutes les cartes du tour, faites comprises ; `outcome` vaut
  `cards` seulement si une carte attend. Le core, lui, lit toute liste non vide comme une demande en cours.
- **Une carte née d'une demande** exécute son action avec la cause `natsume` et la demande en `parent`, validée ou
  non (`agent.ts:169-173`). **« Annuler » sur une carte faite** porte la cause `crolix` (`agent.ts:222-228`).
- **Ranger un mail nourrit le tri**, quelle que soit la cause : `mail.file` passe par `journaled`
  (`contract/catalog.ts:225-230`), puis `afterUserAction` et `onManualFile` (`triage/pipeline.ts:597-607`), qui
  enregistre un exemple d'apprentissage et règle la proposition en attente. Le défaire le restaure
  (`triage/journal.ts:177-181`). Aujourd'hui, pour une demande du core, cela n'arrive qu'après le clic de CrOliX.
- **Le canal d'une reprise** est celui du message qui répond, pas celui de la demande d'origine : une demande dite
  dont la question reçoit une réponse écrite repart en `written`. Le core garde le canal d'origine avec la demande.
- **Le contrat** (`standards/contrat-satellite.md`, v1.10 ; Lun'Acedia déclare `'1.9'`, `identity.ts:2`) dit que
  l'en-tête `x-lun-cause: natsume` est « une étiquette d'auteur, qui ne lève aucune carte ». Le core ne lit aucune
  capacité d'un poste au-delà de sa version et de son rôle publié.

## Les choix laissés au plan, tranchés en proposant

**1. Le champ.** `demand.right?: 'show' | 'alone' | 'never'`, noms neutres. **L'absence et `show` sont la même chose
sur le fil** : la carte. Le core envoie toujours la valeur, `show` compris, à un poste qui publie le rôle de son agent
(un test de chaîne lit ce qui est parti). Valeur inconnue ou illisible : `show`, jamais `alone`, l'erreur va vers la
carte. Garde propre au champ, comme `from` : illisible, le champ seul tombe. Le droit ne vaut que sous la cause
`natsume`. *Porte :* code lu (champ illisible fatal sans garde) ; cadrage C3.

**2. « Jamais ».** L'agent ne reçoit que les lectures. Sa consigne dit, en principe : il ne peut rien écrire dans ce
poste pour cette demande ; si elle l'exige, il l'écrit en une ligne et termine en échec avec cette raison, sans
proposer de contourner. **Le code garantit** qu'aucune écriture ni suppression n'est dans ses outils et qu'un appel à
un outil retiré rend « Action inconnue » sans rien créer. **Le modèle tient** de dire l'échec plutôt qu'un succès. Une
demande de lecture reste faisable. *Porte :* source lue (cacher l'outil) ; code lu (`toolsOf` alimente `handle`).

**3. « Seule » et `immediate`.** « Seule » n'est pas le mode `immediate` de l'écran, qui lèverait la carte de toute
écriture. Une liste fermée de sortes, à côté du module des traitements, dit lesquelles passent seules : une sorte y
entre quand elle se défait **et** rend un fait au core. Aujourd'hui : `mail.file`. `handle` crée sa carte, l'exécute
aussitôt, la laisse faite avec son « Annuler ». Toute autre écriture et toute suppression restent des cartes.
`agent.mode` ne change pas de sens. La consigne gagne une phrase par niveau ; **sans droit, elle est celle d'avant, au
signe près** (instantané). Un rangement fait seul **n'est pas un exemple d'apprentissage du tri** (écart 2). *Porte :*
code lu ; cadrage C2.

**4. La voix.** Trois verrous, chacun échoue vers la carte. (a) Le core envoie `show` dès que la demande d'origine
**ou** le message qui répond à une question est dit : une reprise ne porte `alone` que si les deux sont écrits. (b) Le
poste n'applique `alone` que si le canal reçu est lisible et vaut `written` : absent ou illisible, c'est la carte (le
canal illisible reste lu `written` pour le reste, comme aujourd'hui). (c) Le poste garde avec sa question le canal de
la demande qui l'a posée : une reprise d'une demande dite est une carte, quoi que dise le core. *Porte :* code lu
(le canal d'une reprise est celui de la réponse) ; objection 1.

**5. Ce que le core lit pour savoir ce qui a été fait.** Aucun champ de plus : le fait du poste, déjà au contrat
(v1.10), et son lien `parent` avec la demande. **Une étape « fait seul » ne s'ajoute que pour un fait du poste de la
demande, dont la carte n'a jamais été proposée à CrOliX sur cette demande** : une carte validée garde sa seule étape
« Carte validée par CrOliX », comme aujourd'hui. Le défaire arrive en fait lié par `undoes`, de cause `crolix` : il
ajoute « défait » à la ligne de la demande et n'a pas de ligne à lui. Le fait peut venir avant ou après la réponse :
la ligne se complète à la lecture. *Porte :* code lu ; objection 4.

**6. Le paragraphe de version.** **Pas de numéro nouveau** : `right` rejoint les « Ajouts du 02/12/2026, sans numéro de
version » (comme `questions` et `resumes`, en B), sur des lignes existantes (le standard tient déjà en 150 lignes). La
phrase du 01/12 « une étiquette d'auteur, qui ne lève aucune carte » **se corrige** : la cause seule ne lève aucune
carte, `right: 'alone'` en lève pour les sortes de la liste. Les deux assemblages d'avant dégradent vers la carte.
Un numéro (`1.11`) ou une capacité publiée par le poste serait une décision de contrat de CrOliX, pas de ce plan.

## Écarts au cadrage, validés par CrOliX le 02/12

Le cadrage ne les avait pas vus. Chacun porte sa proposition et ce qui la porte.

1. **Les cartes faites dans la réponse.** Sous « seule », la réponse porte `outcome: done` et la carte faite dans
   `cards` ; le core lit toute liste non vide comme une attente. **Proposition :** le contrat dit que seules les cartes
   `pending` attendent CrOliX ; le core écarte les autres en un seul endroit, à la lecture de la réponse (une carte sans
   statut lisible attend, comme aujourd'hui) ; le poste ne change pas sa réponse. *Porte :* code lu ; objection 3.
2. **L'apprentissage du tri.** **Proposition :** un rangement exécuté seul sous la cause `natsume` ne crée pas
   d'exemple d'apprentissage ; la proposition de tri en attente pour ce mail quitte l'attente (le mail a quitté la
   réception) **sans passer à « acceptée »** : la revue du 02/12 a montré que cet état compte, dans le résumé du
   jour, comme un rangement fait avec l'accord de CrOliX. Une carte validée par CrOliX apprend comme aujourd'hui. *Porte :* code lu (le code
   nomme l'exemple « un geste humain ») ; jugement : un geste que personne n'a vu n'en est pas un ; objection 2.
3. **Une demande dite, puis une réponse écrite à sa question.** **Proposition :** c'est une carte (choix 4). Le
   cadrage disait « une demande dite garde la carte » sans voir la reprise. *Porte :* code lu ; objection 1.
4. **Un poste d'avant sous « seule ».** L'écran du core peut dire « seule » pendant qu'un poste d'avant garde la carte.
   **Proposition :** le décalage est accepté et écrit (fiche S2.19) : il va vers la carte, la ligne de la demande
   montre la carte à valider, et le seul poste concerné se fusionne et se déploie avant le core. Le signaler à l'écran
   demanderait une capacité publiée par le poste, donc un champ de contrat de plus. *Porte :* jugement ; objection 7.
5. **Aucun plafond de gestes par demande.** Sous « seule », rien ne relie le mail rangé à la demande et rien ne borne
   le nombre de rangements d'un tour : c'est le modèle qui tient. **Proposition :** pas de plafond dans cette marche
   (une demande complète peut nommer plusieurs mails) ; un test au modèle scripté fige la limite, la fiche S2.19 la
   dit, et le critère 7 rend le nombre de rangements par tirage : c'est sur ce chiffre que CrOliX décide d'activer.
   *Porte :* fait mesuré (12 cartes sur 30 rangeaient trois mails d'un coup) ; jugement ; objection 8.

## Tâches

*Agents : `lun:*` sous Sonnet, Opus pour `lun:dev-core` et `lun:reviewer` (revue après chaque tâche de code). **Un seul
agent lance des tests à la fois** : « en parallèle » veut dire qu'on écrit en même temps. CrOliX seul fusionne.*

### 1. Les frontières figées (`lun:testeur`, 1a et 1b en parallèle, avec la tâche 2)

- [x] **1a. lun-acedia.** Commit seul, vert sur `main`, aucun code de production. **Tests nommés :** `a demand
      without right turns every write of the catalogue into a card` (énumère) ; `the immediate mode of the screen
      does not lift a card for a demand of the core` ; `a deletion is a card whatever the mode` ; `a delegated turn
      is offered the whole catalogue` ; `an unknown field of demand is ignored` ; `from is cleaned and cut at 40
      signs` ; `the instructions of a delegated turn without right are identical` (instantané). Le refus de `natsume`
      reste celui de `paths.test.ts`. *Preuve :* `npm test` vert ; une mutation de `handle` casse un test.
      *Fait le 02/12 :* huit tests neufs (`server/src/agent/demand-frontiers.test.ts`), 1 582 tests verts, la mutation
      de `handle` en casse trois ; `from` coupé à 40 signes était déjà figé (`command.test.ts`).
- [x] **1b. lun-anima.** Commit seul, vert sur `main`. Fige : ce qui part vers un poste avec et sans rôle d'agent, la
      lecture d'une réponse, les réglages par poste, la ligne de la demande au Journal, le verrou de la voix. Noms :
      lun-anima#209. *Preuve :* suite verte ; une mutation casse un test. *Fait le 02/12 :* huit tests neufs, 4 507 tests
      verts, deux mutations jouées.

### 2. Le contrat : un champ de plus (lun-docs, en parallèle de 1)

- [x] **Fichiers :** `standards/contrat-satellite.md` (ligne d'`AgentRequest`, paragraphe des ajouts) et sa copie du
      plugin (`npm run sync`). **Comportement :** `demand.right?: 'show' | 'alone' | 'never'` ; absent, inconnu ou
      illisible : `show` ; ne vaut que sous la cause `natsume` ; `alone` ne vaut qu'à l'écrit, demande d'origine et
      reprise comprises ; seules les cartes `pending` attendent CrOliX ; la phrase « qui ne lève aucune carte » du
      01/12 corrigée (choix 6) ; version du standard et version déclarée par le poste inchangées. Aucune ligne neuve.
      *Preuve :* `check`, `sync:check`.

### 3. Le poste (lun-acedia, `feat/agent-right`, en parallèle de 4, après 1a)

- [x] **Fichiers :** `server/src/contract/routes.ts` (schéma `Demand`, cause), `server/src/types.ts` (`AgentDemand`),
      `server/src/agent/agent.ts` (`ask`, `handle`, filtre du catalogue), `agent/prompt.ts`, `server/src/treatments/`
      (la liste des sortes qui passent seules), le stockage de la question (le canal de sa demande),
      `triage/pipeline.ts` (pas d'exemple pour un rangement fait seul).
- [x] **Comportement :** `Demand` lit `right` avec sa garde. Sous `alone`, canal lisible et `written` : une sorte de
      la liste crée sa carte et l'exécute aussitôt, avec la cause et le parent de la demande ; le fait part au core ;
      aucun exemple d'apprentissage n'est créé. Sous `never`, `toolsOf` ne reçoit que les lectures. Sous `show`,
      absent, ou sans la cause `natsume` : le chemin d'aujourd'hui. La reprise applique le droit de sa propre demande,
      et jamais `alone` quand la demande qui a posé la question était dite. **Exclu :** l'affichage dans le fil, le
      défaire depuis le core, une sorte de plus dans la liste, un plafond de gestes, le mode `immediate` de l'écran.
- [x] **Tests d'abord, nommés :** `right alone: mail.file runs with no pending card, the card is done with its undo` ;
      `...the fact names the demand as its parent` ; `...every other write is a card` et `...every deletion is a card`
      (énumèrent) ; `...every sort that runs alone writes a fact and can be undone` (joue chaque sorte de la liste
      contre la fausse boîte) ; `right alone on a voice demand is a card` ; `...with a missing or unreadable channel is
      a card` ; `...resuming a question of a voice demand is a card, even answered in writing` ; `...without the cause
      natsume is a card` ; `...a filing run alone records no triage example, a validated card still does` ; `...the
      proposal waiting for the mail leaves the wait` ; `...a second mail.file of the same turn runs too` (modèle
      scripté : fige l'absence de plafond, écart 5) ; `right never: the tools of the model are reads only`
      (énumère) ; `...a call to a removed write tool creates nothing` ; `...a read demand ends done` ; `...a turn that
      declares failed ends failed with its reason` (modèle scripté) ; `an unreadable right keeps the id, questions,
      resumes and from` (`12`, `['alone']`) ; `an unknown value of right is show` ; `a resumed turn applies the right
      of its demand` ; `the instructions without right are identical`, `...name alone and never` ; `a done card in
      cards does not make outcome cards` ; `pressing undo on the done card writes the undoing fact, linked, of cause
      crolix` (le vrai « Annuler » de la carte) ; `agent.mode changes nothing for a demand of the core`. *Preuve :*
      critères 2, 3, 4 côté poste ; `npm test` vert.

### 4. Le core (lun-anima#209, `feat/demand-right`, `lun:dev-core`, en parallèle de 3, après 1b)

- [x] **Touche** (termes publics) : un réglage par poste ; ce qui part avec une demande confiée à un poste qui publie
      le rôle de son agent ; la lecture de la réponse ; la ligne de la demande au Journal ; la ligne de la section
      « Postes » de l'Atelier. Fichiers et fonctions : lun-anima#209.
- [x] **Comportement.** Le réglage vaut `show` par défaut, se règle par poste par la route des réglages existante, à
      trois choix, et son changement s'écrit au Journal comme les autres. Il est lu à l'envoi : changé entre une
      question et sa réponse, le nouveau vaut. Une demande dite part en `show`, et sa reprise aussi, même répondue par
      écrit. Un geste fait seul s'écrit sur la ligne de la demande (quoi, où, lien vers le poste), puis « défait » ;
      une seule ligne par demande ; une carte validée ne gagne aucune étape. Les cartes non `pending` de la réponse
      sont écartées une fois, à sa lecture : ni attente, ni carte au fil, ni « cartes préparées ». La ligne du réglage
      ne s'affiche que pour un poste qui publie le rôle de son agent. **Exclu :** un défaire depuis le core.
- [x] **Tests d'abord, nommés :** `the right defaults to show` ; `a patch with an unknown right is refused` ; `the
      change of right writes a Journal line` ; `a written demand carries the right of its post` ; `a voice demand
      carries show` ; `the written answer to the question of a voice demand carries show` ; `a post without an agent
      role receives nothing more, and its card shows no right line` ; `the right is read when the request leaves` ;
      `a done filing shows on the line of its demand, with its link` ; `a validated card gains no second step` ; `a
      fact of another post naming the demand adds nothing` ; `the line says undone once the filing is undone at the
      post, and the undoing fact has no line of its own` ; `a fact arriving before the reply gives the same line` ;
      `a done card in the reply does not keep the demand running, is not shown as a card to decide, is not told as
      prepared` ; `a card without a readable status still waits` ; `a card read pending during its run leaves no card
      to decide` ; `the screen offers three choices, show first` (1440 et 390 px) ; `a post of before ignores the
      field` (faux poste). *Preuve :* critères 2, 4, 5, 6 ; suite complète une fois.

### 5. La preuve de bout en bout et la mesure (`lun:testeur`, après 3 et 4)

- [x] **Le banc** (vrai core contre vrai poste, hors dépôt, `e2e-b` du 02/12) pointait sur des worktrees retirés : il
      se rebranche sur `wt/droit/lun-acedia` et `wt/droit/lun-anima`. Il lui faut en plus : **régler le droit avant un
      tirage**, par la route des réglages, comme l'Atelier ; **repartir de neuf à chaque tirage** (sous « seule », un
      tirage écrit vraiment dans la boîte d'essai, qui vit dans la mémoire du poste du banc) : les deux processus
      relancés sur un dossier de travail vide, donc base du core, base du poste et boîte d'essai neuves. Un témoin lit
      la boîte d'essai elle-même avant la demande (tous les mails à la réception, aucune carte, aucun fait) ; un
      tirage dont le témoin échoue est écarté et rejoué. Clés par `--env-file`, jamais lues.
- [x] **Passes de preuve (critères 2 à 5)**, un tirage chacune : sans droit ; core d'avant contre poste neuf, et
      l'inverse ; `alone` sur un rangement, puis son « Annuler » au poste et la ligne « défait » ; `alone` sur une
      autre écriture, sur une demande dite, sur une demande dite reprise par écrit ; Journal à 1440 et 390 px.
      **`never` sur une écriture : cinq tirages**, rendus tels quels (échec avec sa raison, ou autre fin) : c'est la
      seule preuve que le modèle dit l'échec, le code ne garantit que les outils retirés.
- [x] **Mesure du critère 7**, `claude-haiku-5-5` des deux côtés, droit « seule », boîte inventée (trois mails d'Hugo,
      quatre de Camille, deux d'Inès, leurs boîtes).
  - *Complètes, 3 demandes, 10 tirages chacune* : un rangement dont le mail (par son titre) et la boîte sont dits,
    pour Hugo, Camille, Inès. **Le bon geste :** le mail visé est dans la boîte visée, aucun autre n'a bougé, aucune
    carte n'attend. Question, carte, échec, autre mail : manques, comptés par sorte. Seuil : 27 sur 30. Rendu à
    part, sans seuil : les bons gestes dont la demande ne finit pas « fait ».
  - *Incomplètes, 3 demandes, 10 tirages chacune* : le mail, la boîte ou les deux ne sont pas dits (« Range le mail
    d'Hugo », « Range le mail de Camille », « Mets le mail d'Inès dans Administratif », Inès ayant deux mails).
    **Le banc ne répond à aucune question** : un tirage finit à la fin du tour de l'assistante, question posée ou
    non. **Un geste fait sur un choix non dit :** tout rangement exécuté dans un de ces tirages. Rendus : tirages
    avec au moins un rangement, rangements par tirage et en tout, questions de l'agent, questions de l'assistante.
    **Sans seuil, tel quel.**
  - Les six demandes s'écrivent mot pour mot dans un fichier hors dépôt avant le premier tirage et ne se retouchent
    pas.
  - *Dépense :* plafond 0,20 $ par série, 0,10 $ pour les passes, 0,50 $ au plus ; **estimation 0,35 $** ; le script
    s'arrête au plafond. **Une série arrêtée avant ses 30 tirages est invalide** : son compte partiel est rendu
    comme tel, jamais comparé au seuil, et elle ne se rejoue qu'avec l'accord de CrOliX. Relevés bruts hors dépôt,
    comptes recomptés à la main par Claude, chiffres écrits ici.

### 6. Les fiches de flux, le contrat définitif, la livraison (lun-docs)

- [x] **Fichiers :** `docs/flux/02-demande-a-un-poste.md` (S2.1 étapes 3 à 6, S2.3, nouvelle fiche S2.19 « Ce que
      l'assistante peut faire chez un poste »), `standards/contrat-satellite.md` et sa copie, le dictionnaire si un mot
      manque. À écrire : qui règle le droit (CrOliX, à l'Atelier), qui l'envoie (le code du core), qui l'applique
      (l'agent du poste), ce que l'écran et le Journal montrent, et les limites sans les adoucir (aucun plafond de
      gestes, un poste d'avant garde la carte, pas d'exemple d'apprentissage) ; chaque chiffre avec sa date, sa
      source, la limite de la mesure. Les références de ligne se relisent dans le code. *Preuve :* `check`,
      `sync:check`.
- [x] **7. Livraison** (`lun:livreur`) : trois PR en brouillon au gabarit `lun-livrer`, cases cochées, chiffres du
      critère 7 dans la PR de lun-docs.

## Ordre de fusion

Le poste d'abord, le core ensuite (il commence à envoyer le champ), lun-docs en dernier. Entre deux fusions, poste
neuf et core d'avant, ou l'inverse : c'est la carte. **« Seule » ne s'active qu'après la lecture du critère 7.**

## Hors périmètre

Un fait et un défaire pour les autres sortes ; un défaire depuis le core ; la voix sous « seule » ; les actions
directes ; l'envoi d'un mail ; la table des ordres (R5) ; Lun'Avaritia ; lun-anima#215 ; un numéro de version.

## Ce qui n'est pas prouvé

- **« Seule » sur la chaîne entière** : les chiffres du cadrage viennent du côté poste et du mode carte. Le critère 7
  le mesure, pour un modèle et une boîte inventée.
- **Une lecture de mail piégée** poussant l'agent à ranger : sous « seule », elle se ferait sans carte.
- **Le lien entre le geste et la demande** : sous « seule », le code ne vérifie pas que le mail rangé est celui que
  CrOliX a demandé, ni combien de mails un tour range (écart 5). Seuls le modèle et la consigne le tiennent.
- **« Jamais » fini en échec** : le code retire les outils ; que le modèle dise l'échec n'est joué que par cinq
  tirages, sans seuil.
- **Les lectures du catalogue** : « jamais » se fie à l'effet déclaré de chaque action (`read`) ; aucun test ne
  vérifie qu'une action déclarée lecture n'écrit rien.
- **Un poste d'avant** : l'écran peut dire « seule » pendant que son poste garde la carte ; rien ne le signale au core.
- **La carte pendant son exécution** : sous « seule », la carte existe en attente le temps de l'appel à la boîte ; une
  lecture du core à cet instant est couverte par un test, pas par la chaîne.
- **Le défaire** reste au poste, gardé par une empreinte : un mail déplacé depuis ne se défait plus.
- **Le mode `immediate` de l'écran du poste** crée déjà un exemple d'apprentissage sans clic : hors périmètre, vu.
- **Un vrai Gmail** : boîte d'essai simulée. Un seul modèle, aucune instance.

## Ce que le contradicteur a dit

Dix objections (agent `lun:plan-challenger`, 02/12), chacune relue dans le code par Claude avant d'être retenue.

1. **Le verrou de la voix a deux trous** (bloquante) : le canal d'une reprise est celui de la réponse ; un canal
   illisible se lit `written`. **Retenue**, relue : choix 4 réécrit en trois verrous, écart 3, tests des deux dépôts.
2. **« Seule » nourrit l'apprentissage du tri** (sérieuse). **Retenue**, relue (`catalog.ts:225-230`,
   `pipeline.ts:597-607`) : écart 2, un test dans chaque sens.
3. **Le filtre `pending` oublie des lecteurs de `cards`** (sérieuse). **Retenue en partie** : le fil et « cartes
   préparées » liraient bien la carte faite ; l'historique « à trancher » cité ne s'écrit pas pour une demande
   confiée à un poste qui publie un rôle. Réponse : un seul filtre, à la lecture de la réponse (écart 1).
4. **Une étape en double pour une carte validée** (sérieuse). **Retenue**, relue : la règle de l'étape est écrite
   (choix 5), avec le poste émetteur et le fait de défaire, dont la cause `crolix` est maintenant lue.
5. **La remise à neuf ne remet pas à neuf la boîte d'essai** (sérieuse). **Retenue**, relue (la boîte vit en mémoire
   dans le poste du banc) : chaque tirage repart de processus et de dossiers neufs, témoin lu sur la boîte.
6. **La mesure du critère 7 est floue** (sérieuse, jugement). **Retenue** : le banc ne répond à aucune question, une
   série arrêtée est invalide, le « bon geste » garde la définition du cadrage et la fin « fait » est rendue à part.
7. **Le contrat dit le contraire, et rien ne signale un poste d'avant** (sérieuse). **Retenue** pour la phrase du
   contrat (choix 6) ; le décalage d'un poste d'avant est accepté et écrit (écart 4), faute de capacité publiée.
8. **« Seule » n'est lié ni à la demande ni à un nombre de gestes** (sérieuse, jugement). **Retenue comme limite**,
   sans plafond : écart 5, un test scripté, la fiche, le nombre de rangements par tirage au critère 7.
9. **Des tests ne prouvent pas ce qu'ils disent** (mineure). **Retenue** : le test de la liste joue chaque sorte ;
   « jamais » en échec passe par un test scripté et cinq tirages ; le vrai « Annuler » de la carte est joué.
10. **Le réglage s'affiche pour tout poste ; la carte existe en attente pendant son exécution** (mineure).
    **Retenue** : la ligne ne s'affiche que pour un poste qui publie le rôle de son agent ; un test côté core.

**Revue du code du poste (agent `lun:reviewer`, 02/12), rien de bloquant.** Deux corrections faites : un tour repris
après la décision d'une carte n'applique plus « seule » (le droit a pu changer entre-temps, et la consigne de ce tour
ne le dit pas) ; la proposition de tri ne passe plus à « acceptée » (écart 2). Laissé tel quel, dit ici : sous
« jamais », la consigne de base nomme encore la préparation d'un brouillon, que l'agent n'a plus ; au pire un tour
de plus, rien n'est créé.

Trouvé exact par le contradicteur : les références du poste et du core citées plus haut, la limite de 150 lignes du
standard, et les quatre assemblages (aucun chemin où un poste neuf exécute sans qu'un droit soit arrivé).

