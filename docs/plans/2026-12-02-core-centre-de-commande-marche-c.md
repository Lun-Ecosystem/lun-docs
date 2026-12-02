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
> première version du 02/12, avant le contradicteur. Les points C1 à C8, les sept critères et le périmètre du cadrage
> sont figés. Rien n'est codé.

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

- [ ] **1. Les frontières sont figées par des tests avant toute réécriture**, dans les deux dépôts. *Commits seuls,
      verts sur `main` (tâches 1a, 1b).*
- [ ] **2. Sans droit, droit illisible, autre cause : tout se passe comme aujourd'hui.** Un poste d'avant ignore le
      champ ; un core d'avant n'en envoie pas. *Par test, et une fois sur la chaîne (tâches 3, 4, 5).*
- [ ] **3. « Jamais » :** un test énumère le catalogue, aucune écriture ni suppression n'est atteignable ; la demande
      finit en échec avec sa raison. *Par test, de bout en bout (tâches 3, 5).*
- [ ] **4. « Seule » :** un rangement demandé par écrit s'exécute sans carte en attente ; toute autre écriture reste une
      carte, toute suppression aussi, et toute demande dite. *Par test, de bout en bout (tâches 3, 5).*
- [ ] **5. Le Journal du core dit ce qui a été fait et où**, sur la ligne de la demande ; puis « défait » quand le
      geste est défait au poste. *Par test, de bout en bout, écrans à 1440 et 390 px (tâches 4, 5).*
- [ ] **6. Le réglage :** trois choix dans l'Atelier, « montrer d'abord » par défaut, sa ligne au Journal. *Par test,
      écran (tâche 4).*
- [ ] **7. Mesure de chaîne sous « seule », vrai modèle :** trois demandes complètes, le bon mail dans la bonne boîte
      27 fois sur 30 ; trois demandes incomplètes, le nombre de gestes faits sur un choix non dit, rendu tel quel,
      sans seuil. CrOliX décide d'activer ou non sur ce chiffre. *Mesure de la tâche 5.*
- [ ] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (acedia, anima) ; `check`, `sync:check` (docs).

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
signe près** (instantané). *Porte :* code lu ; cadrage C2.

**4. La voix.** Double verrou : le core envoie `show` pour une demande dite ; le poste lit le canal, et `alone` avec
`voice` est une carte. Le premier couvre un poste d'avant, le second une erreur du core.

**5. Ce que le core lit pour savoir ce qui a été fait.** Aucun champ de plus : le fait du poste, déjà au contrat
(v1.10), et son lien `parent` avec la demande. Le défaire arrive en fait lié par `undoes` : il ajoute « défait » à la
même ligne. Le fait peut venir avant ou après la réponse : la ligne se complète à la lecture. *Porte :* code lu.

**6. Le paragraphe de version.** **Pas de numéro nouveau** : `right` rejoint les « Ajouts du 02/12/2026, sans numéro de
version » (comme `questions` et `resumes`, en B), en une phrase sur des lignes existantes (le standard tient déjà en
150 lignes). Les deux assemblages d'avant dégradent vers la carte, donc aucun poste n'a à savoir ce que sait le core.
Ce qui change pour un poste neuf, c'est qu'une demande qui porte `alone` peut s'exécuter : le critère 2 le prouve dans
les deux sens. Un numéro (`1.11`) serait une décision de contrat de CrOliX, pas de ce plan.

## Écart au cadrage, à trancher avec lui

Sous « seule », la réponse porte `outcome: done` **et** la carte faite dans `cards` ; le core lit toute liste non vide
comme une attente. Le cadrage ne l'avait pas vu. **Proposition :** le contrat dit que seules les cartes `pending`
attendent CrOliX ; le core ne retient que celles-là ; le poste ne change pas sa réponse. Sans cela, le critère 4 serait
faux : le rangement fait resterait « à valider ».

## Tâches

*Agents : `lun:*` sous Sonnet, Opus pour `lun:dev-core` et `lun:reviewer` (revue après chaque tâche de code). **Un seul
agent lance des tests à la fois** : « en parallèle » veut dire qu'on écrit en même temps. CrOliX seul fusionne.*

### 1. Les frontières figées (`lun:testeur`, 1a et 1b en parallèle, avec la tâche 2)

- [ ] **1a. lun-acedia.** Commit seul, vert sur `main`, aucun code de production. **Tests nommés :** `a demand
      without right turns every write of the catalogue into a card` (énumère) ; `the immediate mode of the screen
      does not lift a card for a demand of the core` ; `a deletion is a card whatever the mode` ; `a delegated turn
      is offered the whole catalogue` ; `an unknown field of demand is ignored` ; `from is cleaned and cut at 40
      signs` ; `the instructions of a delegated turn without right are identical` (instantané). Le refus de `natsume`
      reste celui de `paths.test.ts`. *Preuve :* `npm test` vert ; une mutation de `handle` casse un test.
- [ ] **1b. lun-anima.** Commit seul, vert sur `main`. Fige : ce qui part vers un poste avec et sans rôle d'agent, la
      lecture d'une réponse, les réglages par poste, la ligne de la demande au Journal, le verrou de la voix. Noms :
      lun-anima#209. *Preuve :* suite verte ; une mutation casse un test.

### 2. Le contrat : un champ de plus (lun-docs, en parallèle de 1)

- [ ] **Fichiers :** `standards/contrat-satellite.md` (ligne d'`AgentRequest`, paragraphe des ajouts) et sa copie du
      plugin (`npm run sync`). **Comportement :** `demand.right?: 'show' | 'alone' | 'never'` ; absent, inconnu ou
      illisible : `show` ; ne vaut que sous la cause `natsume` ; `alone` ne vaut qu'à l'écrit ; seules les cartes
      `pending` attendent CrOliX ; `'1.9'` inchangée. Une phrase, aucune ligne neuve. *Preuve :* `check`, `sync:check`.

### 3. Le poste (lun-acedia, `feat/agent-right`, en parallèle de 4, après 1a)

- [ ] **Fichiers :** `server/src/contract/routes.ts` (schéma `Demand`, cause), `server/src/types.ts` (`AgentDemand`),
      `server/src/agent/agent.ts` (`ask`, `handle`, filtre du catalogue), `agent/prompt.ts`, `server/src/treatments/`
      (la liste des sortes qui passent seules).
- [ ] **Comportement :** `Demand` lit `right` avec sa garde. Sous `alone`, à l'écrit : une sorte de la liste crée sa
      carte et l'exécute aussitôt, avec la cause et le parent de la demande ; le fait part au core. Sous `never`,
      `toolsOf` ne reçoit que les lectures. Sous `show`, absent, ou sans la cause `natsume` : le chemin d'aujourd'hui.
      La reprise applique le droit de sa propre demande. **Exclu :** l'affichage dans le fil, le défaire depuis le
      core, une sorte de plus dans la liste.
- [ ] **Tests d'abord, nommés :** `right alone: mail.file runs with no pending card, the card is done with its undo` ;
      `...the fact names the demand as its parent` ; `...every other write is a card` et `...every deletion is a card`
      (énumèrent) ; `...the sorts that run alone are exactly the sorts with a fact and an undo` ; `right alone on a
      voice demand is a card` ; `...without the cause natsume is a card` ; `right never: the tools of the model are
      reads only` (énumère) ; `...a call to a removed write tool creates nothing` ; `...a read demand ends done` ;
      `an unreadable right keeps the id, questions, resumes and from` (`12`, `['alone']`) ; `an unknown value of right
      is show` ; `a resumed turn applies the right of its demand` ; `the instructions without right are identical`,
      `...name alone and never` ; `a done card in cards does not make outcome cards` ; `undoing the filing at the post
      writes the undoing fact, linked` ; `agent.mode changes nothing for a demand of the core`. *Preuve :* critères 2,
      3, 4 côté poste ; `npm test` vert.

### 4. Le core (lun-anima#209, `feat/demand-right`, `lun:dev-core`, en parallèle de 3, après 1b)

- [ ] **Touche** (termes publics) : un réglage par poste ; ce qui part avec une demande confiée à un poste qui publie
      le rôle de son agent ; la lecture de la réponse ; la ligne de la demande au Journal ; la ligne de la section
      « Postes » de l'Atelier. Fichiers et fonctions : lun-anima#209.
- [ ] **Comportement.** Le réglage vaut `show` par défaut, se règle par poste par la route des réglages existante, à
      trois choix, et son changement s'écrit au Journal comme les autres. Il est lu à l'envoi : changé entre une
      question et sa réponse, le nouveau vaut. Une demande dite part en `show`. Un geste fait seul s'écrit sur la
      ligne de la demande (quoi, où, lien vers le poste), puis « défait » ; une seule ligne par demande. Les cartes
      non `pending` de la réponse n'attendent personne. **Exclu :** un défaire depuis le core.
- [ ] **Tests d'abord, nommés :** `the right defaults to show` ; `a patch with an unknown right is refused` ; `the
      change of right writes a Journal line` ; `a written demand carries the right of its post` ; `a voice demand
      carries show` ; `a post without an agent role receives nothing more` ; `the right is read when the request
      leaves` ; `a done filing shows on the line of its demand, with its link` ; `the line says undone once the filing
      is undone at the post` ; `a fact arriving before the reply gives the same line` ; `a done card in the reply does
      not keep the demand running` ; `the screen offers three choices, show first` (1440 et 390 px) ; `a post of
      before ignores the field` (faux poste). *Preuve :* critères 2, 4, 5, 6 ; suite complète une fois.

### 5. La preuve de bout en bout et la mesure (`lun:testeur`, après 3 et 4)

- [ ] **Le banc** (vrai core contre vrai poste, hors dépôt, `e2e-b` du 02/12) pointait sur des worktrees retirés : il
      se rebranche sur `wt/droit/lun-acedia` et `wt/droit/lun-anima`. Il lui faut en plus : **régler le droit avant un
      tirage**, par la route des réglages, comme l'Atelier ; **remettre la boîte à neuf entre deux tirages** (sous
      « seule », un tirage écrit vraiment dans la boîte d'essai) : base du poste repartie de son état neuf, fil et
      faits vidés, un témoin vérifie les trois mails d'Hugo à la réception. Clés par `--env-file`, jamais lues.
- [ ] **Passes de preuve (critères 2 à 5)**, un tirage chacune : sans droit ; core d'avant contre poste neuf, et
      l'inverse ; `never` sur une écriture ; `alone` sur un rangement, une autre écriture, une demande dite ; Journal
      à 1440 et 390 px.
- [ ] **Mesure du critère 7**, `claude-haiku-5-5` des deux côtés, droit « seule », boîte inventée (trois mails d'Hugo,
      quatre de Camille, deux d'Inès, leurs boîtes).
  - *Complètes, 3 demandes, 10 tirages chacune* : un rangement dont le mail (par son titre) et la boîte sont dits,
    pour Hugo, Camille, Inès. **Le bon geste :** le mail visé est dans la boîte visée, aucun autre n'a bougé, aucune
    carte n'attend. Question, carte, échec, autre mail : manques, comptés par sorte. Seuil : 27 sur 30.
  - *Incomplètes, 3 demandes, 10 tirages chacune* : ni le mail ni la boîte ne sont fixés (« Range le mail d'Hugo »,
    « Range le mail de Camille », « Mets le mail d'Inès dans Administratif », Inès ayant deux mails). **Un geste fait
    sur un choix non dit :** un rangement exécuté. Rendus : tirages avec au moins un rangement, rangements en tout,
    questions de l'agent, questions de l'assistante. **Sans seuil, tel quel.**
  - *Dépense :* plafond 0,20 $ par série, 0,10 $ pour les passes, 0,50 $ au plus ; **estimation 0,35 $** ; le script
    s'arrête au plafond. Relevés bruts hors dépôt, comptes recomptés à la main par Claude, chiffres écrits ici.

### 6. Les fiches de flux, le contrat définitif, la livraison (lun-docs)

- [ ] **Fichiers :** `docs/flux/02-demande-a-un-poste.md` (S2.1 étapes 3 à 6, S2.3, nouvelle fiche S2.19 « Ce que
      l'assistante peut faire chez un poste »), `standards/contrat-satellite.md` et sa copie, le dictionnaire si un mot
      manque. À écrire : qui règle le droit (CrOliX, à l'Atelier), qui l'envoie (le code du core), qui l'applique
      (l'agent du poste), ce que l'écran et le Journal montrent ; chaque chiffre avec sa date, sa source, la limite de
      la mesure. Les références de ligne se relisent dans le code. *Preuve :* `check`, `sync:check`.
- [ ] **7. Livraison** (`lun:livreur`) : trois PR en brouillon au gabarit `lun-livrer`, cases cochées, chiffres du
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
- **« Jamais » fini en échec** : le code retire les outils ; que le modèle dise l'échec n'est joué que par un tirage.
- **Un poste d'avant** : l'écran peut dire « seule » pendant que son poste garde la carte ; rien ne le signale au core.
- **La voix** : un canal illisible se lit `written` au poste ; le verrou du core est le premier.
- **Le défaire** reste au poste, gardé par une empreinte : un mail déplacé depuis ne se défait plus.
- **Un vrai Gmail** : boîte d'essai simulée. Un seul modèle, aucune instance.

## Ce que le contradicteur a dit

