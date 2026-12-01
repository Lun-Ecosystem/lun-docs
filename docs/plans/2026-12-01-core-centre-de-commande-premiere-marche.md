# Le core, centre de commande, marche A : qui demande, la réponse typée, le Journal. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266. **Cadrage :** `docs/specs/2026-12-01-core-centre-de-commande.md` (§ 5 les
> points, § 6 ce que CrOliX a validé), sur le socle `docs/specs/2026-11-30-cycle-de-vie-des-traitements.md` (§ 6.2 les
> états, § 6.3 la forme d'un fait) et l'axe `docs/specs/2026-12-01-axe-assistant.md` (§ 2 le modèle, § 7 l'ordre).
> **Part du core :** Lun'Anima : 7 tâches, lun-anima#209 (privé, voir « Ce que le poste et l'écran voient du core »).
>
> **PR qui ont livré :** lun-acedia#150 et lun-anima#210, avec lun-docs#267 pour le plan : fusionnées le 01/12.
>
> **Niveau :** `niveau:critique`. La demande confiée devient un traitement du core et l'agent d'un poste rend une
> réponse typée. **Exécuté le 01/12** : les tâches sont cochées avec leurs preuves ; fusionné par CrOliX le 01/12, pas déployé.
>
> **État :** deuxième version du 01/12. Le contradicteur a jugé la première marche trop grosse (cinq objections
> bloquantes) ; **la marche est coupée en trois** : A (ce plan), B (la question et la reprise), C (le droit). B et C
> sont décrites dans « Ce qui reste après la marche », avec leur première tâche. **Dans A, seules deux hypothèses du
> cadrage restent en jeu : P7 (la forme du Journal) et S2 (l'ordre).** P3 est renvoyée à B, R3 et R4 à C ; S1 tombe
> telle quelle, remplacée par ce découpage. **Validé par CrOliX le 01/12 (« ok je valide »), en une fois.** Il a
> précisé le même jour : le core et les postes passent tous par des clés Anthropic ; la mesure se joue donc sur un
> modèle Claude, celui que l'agent du poste emploie.

**But de la marche A.** Ranger un mail demandé à Natsume, de bout en bout, **sans droit ni question** : CrOliX demande à
Natsume ; la demande part comme un traitement du core, avec son identifiant ; le poste sait que Natsume demande pour
CrOliX ; son agent range ou lit, et sa réponse est typée (fait, échec, carte) ; la carte, acceptée depuis le core, garde
sa cause d'origine ; le Journal du core écrit la demande et la réponse, chacune avec son auteur, et la demande se voit
dès son départ ; Natsume reçoit le nom et le rôle de l'agent tels que le poste les publie.

**Ce que A ne change pas, et c'est voulu.** `POST /lun/v1/agent` garde `validate` forcé pour tout appelant, comme
aujourd'hui (`contract/routes.ts:401`) : **ranger un mail demandé à Natsume donne donc une carte**, jamais un rangement
direct. Si l'agent manque d'une information, il le dit dans son texte, sans `outcome`, comme aujourd'hui.

## Critères de fin

Tous vérifiables en local, sans serveur de production. Chacun dit s'il est **prouvé de bout en bout** (preuve de la
tâche 7, vrai modèle) ou **par test** (faux modèle, déterministe).

- [x] **Les frontières sont figées avant toute réécriture** (tâches 1 et 2). Commits seuls, verts sur `main`, inchangés
      ensuite hors la liste des « changements voulus ». *Par test.*
- [x] **Aucun droit dans A.** Un poste neuf, sans aucun en-tête, réglage « immédiat » : une carte, jamais un rangement.
      Avec les en-têtes de A, la même chose. Aucun `x-lun-rights`, aucune table de droits. *Par test, et de bout en bout
      (étape 2).*
- [x] **Le poste sait qui demande.** `x-lun-cause: natsume` et `demand` sont lus sur `/agent`, pour tout jeton du
      contrat ; les consignes ont deux formes. `POST /actions/:name` ne change pas : la règle du jeton d'appareil, le
      refus (403) de `natsume` et son test restent intacts. *Par test.*
- [x] **La réponse est typée.** `outcome` : `done` ou `failed` (outils réservés), `cards` (calculé) ; une carte en
      attente l'emporte ; sinon le premier outil réservé gagne ; sans outil réservé, aucun `outcome`. Un outil réservé
      laisse un résultat neutre dans le fil ; à la reprise après une carte, ils ne sont pas offerts. *Par test ; le bon
      outil au bon moment est mesuré de bout en bout (étape 5).*
- [x] **La demande est un traitement du core**, d'identifiant `delegation:<UUID>`, écrit **avant** l'appel : sa ligne
      existe dès son départ. États : `running`, `done`, `failed`, `refused`, `uncertain`, `withdrawn`. Une demande qui
      rend des cartes reste `running` jusqu'à leur décision. *Par test ; vue de bout en bout (étapes 1 et 2).*
- [x] **Une carte née d'une demande garde sa cause d'origine** quand elle est acceptée depuis le core : le fait du
      rangement dit `natsume`, par la carte, et nomme la demande comme parent ; aucune ligne de Journal de plus. *Par
      test ; de bout en bout (étape 2).*
- [x] **Le Journal du core écrit une ligne par demande de la conversation**, avec les textes du choix 8 ; l'ancienne
      entrée « Confié à … » n'est plus écrite pour elle ; l'accueil et la nuit gardent la leur. *Par test ; de bout en
      bout.*
- [x] **Le rôle publié par le poste prime** : Natsume reçoit le nom et le rôle de l'agent, publiés ; la table du core ne
      sert plus que pour un poste qui ne publie rien. *Par test seulement pour ce que Natsume reçoit : l'étape 4 ne
      s'est pas jouée comme écrite (voir « Ce que la preuve n'a pas vu »). De bout en bout : le rôle publié arrive au
      core.*
- [x] **Compatibilité dans les deux sens** : un core d'avant avec le poste neuf, un poste d'avant avec le core neuf.
      *Par test à faux modèle, pas par un vrai modèle (choix 10).*
- [x] **Le poste coupé et l'incertain** : la demande passe `uncertain`, n'est jamais renvoyée, un fait du poste qui la
      nomme la tranche. *Par test (un vrai modèle ne rejoue pas ce cas à volonté).*
- [x] **Aucun changement de version du contrat** : le poste sert toujours `'1.9'`. *Par test.*
- [x] **Les barrières.** Dans lun-acedia et lun-anima : `npm run lint`, `npm run typecheck`, `npm run format:check`,
      `npm test`. Dans lun-docs : `npm run check`, `npm run sync:check`.
- [x] **Les écrits** (tâche 8) : contrat, fiches de flux, ce plan coché, les issues.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/core-centre-de-commande` | lun-docs#266 : plan, contrat, fiches ; PR lun-docs#267 | critique |
| lun-acedia | `feat/core-centre-de-commande` | lun-docs#266 | critique |
| lun-anima (le core, privé) | `feat/core-centre-de-commande` | lun-anima#209 | critique |

Worktrees à créer sous `wt/commande/` (celui de lun-docs existe). **Une branche et une PR par dépôt pour toute la marche
A**, chacune partie de `main`, jamais empilées. Tests d'abord. La suite complète du core se lance **une seule fois par
tâche**, jamais deux en parallèle. Lun'Avaritia et Lun'Luxuria ne sont pas touchés. Pas de version, pas de déploiement
sur l'instance (choix 11).

## Ce que le code fait aujourd'hui

Relu le 01/12 sur `main` : Lun'Acedia `13503e7` (contrat servi : `'1.9'`, `server/src/identity.ts:2`). Le relevé dit ce
qui existe, pas ce qu'il faut faire. Les chemins sont ceux de Lun'Acedia (`server/src/`).

**Chez Lun'Acedia, la demande à l'agent.**

- `POST /lun/v1/agent` (`contract/routes.ts:392`) lit `{ request, context? }` (schéma `Delegation`, l. 43 : `context`
  est `strict`, le corps ne l'est pas, donc une clé de plus est ignorée). Elle appelle `ask(..., { mode: 'validate' })`
  (l. 401) : toute écriture demandée ainsi devient une carte, quel que soit le réglage. Elle répond `{ summary, cards,
  refs, cost }`, le résumé étant le dernier texte de l'agent pour ce tour (l. 403-413).
- `ask` puis `loop` (`pina/agent.ts:324`, `:364`) : le fil du jour (`pina_messages`), au plus 8 allers-retours. Une
  écriture devient une carte (`handle`, l. 434-456) ; **la boucle s'arrête dès qu'une carte attend** (l. 430). Sans
  carte, le tour finit par du texte libre (l. 419). **Aucun retour typé.**
- **Le fil répond d'office tout appel d'outil resté ouvert** par « En attente de la validation de l'utilisateur : pas
  encore faite. » (`WAITING`, `pina/agent.ts:68` ; `history()`, `close()`, l. 270). Un outil qui ne serait pas du
  catalogue recevrait donc cette réponse fausse au tour suivant.
- **À la reprise après une carte** (`decideCard`, puis `resume`, `pina/agent.ts:212` et `:342-361`), la boucle repart
  avec les résultats, après que la réponse HTTP de la demande est déjà partie : ce qu'elle rend à ce moment ne va nulle
  part.
- Les consignes (`pina/prompt.ts`, `systemPrompt`) disent « Tu tutoies l'utilisateur » et « l'agent de Lun'Acedia », que
  la demande vienne de l'écran ou du core.
- **La cause.** `x-lun-cause` n'est lu que sur l'appel d'une action (`contract/routes.ts:431-435`), **et seulement pour
  un jeton d'appareil** (l. 432 : `clientKind(...) === 'device'`) ; un jeton d'application donne toujours `core`.
  `natsume` est refusée (403, l. 435). Sur `/agent`, aucune cause n'est lue. Le test qui fige la règle :
  `treatments/paths.test.ts` (« the envelope header is read for a device token only », vers la ligne 161).
- **Les cartes.** Acceptée, une carte s'exécute avec `{ by: 'agent', surface: 'card' }` et `via` la carte
  (`pina/agent.ts:119`) ; celui qui avait demandé est perdu. `pina_cards` n'a ni cause ni identifiant de demande.
- **Le module** (`treatments/`) : `TreatmentContext { cause, via?, group?, lock? }` ; un traitement a `cause`, `via`,
  `group`, pas de `parent`. `ORIGIN` (`treatments/fact.ts`) traduit `natsume` en origine « user » : le journal du poste
  dirait « à la main ».
- **Ce que le poste publie** : `GET /lun/v1/health` donne `agent: true` et `agentName` seulement si le nom diffère de «
  Agent » (`contract/routes.ts:221-236`). **Aucun rôle.**

**Au core** (détail dans lun-anima#209 ; ici ce qu'un poste ou un écran en voit).

- La demande part avec son texte seul : ni cause, ni identifiant, ni canal.
- Les rôles des postes sont écrits dans le code, pour deux postes, et **servent aussi à décider quels satellites sont
  des postes** . Natsume reçoit le nom du poste, pas celui de son agent.
- La demande n'existe qu'après la réponse. Trois endroits l'écrivent : la conversation, l'accueil et la nuit. Elle
  laisse une trace de délégation, que la nuit et le bilan lisent, et une entrée de Journal « Confié à <agent> », sauf
  quand la demande n'est jamais partie (plafond, poste injoignable : le détail est dans lun-anima#209). Aucune ligne ne
  dit qui a demandé ni qui répond. Une demande en cours ne se voit pas.
- Le fait d'un poste de cause `natsume` est gardé sans ligne (le Journal ne montre que `crolix` et `core`).

**Un constat sur la marche précédente, que A ne corrige pas.** Sur `/actions`, la cause `crolix` que le relais du core
pose n'est lue que si le core tient un jeton **d'appareil**. Le core sait se relier par code (appareil) ou par
autorisation (application) ; **lequel sert sur l'instance n'est pas vérifié**. Si c'est l'application, la cause est
toujours `core` et la preuve de la marche précédente, jouée avec un jeton d'appareil, ne dit rien de l'instance. Une
issue est ouverte ; A n'y touche pas.

**Ce qui n'existe nulle part** : un identifiant de demande qui voyage, un parent sur les faits du poste, un rôle publié.

## Ce que le poste et l'écran voient du core

Le détail des tâches du core est dans lun-anima#209. Ce que le poste et l'écran en attendent, par le comportement :

- Une demande de la conversation est écrite **avant** son départ, avec son identifiant, qui voyage avec elle.
- Elle part avec la cause « Natsume » et son identifiant **vers un poste qui publie `agentRole`**. Un poste d'avant
  reçoit la demande comme avant, sans rien d'autre.
- La réponse est lue par son `outcome` ; sans `outcome`, comme aujourd'hui.
- Le Journal montre **une ligne par demande de la conversation**, calculée depuis les faits de la demande : la première
  étape dès le départ, puis la réponse, chacune avec son auteur (choix 8). La ligne d'un geste de CrOliX à l'écran du
  poste est inchangée. L'accueil et la nuit écrivent comme avant.
- Natsume reçoit, pour chaque poste qui les publie, le nom de son agent et son rôle. Un poste qui ne publie rien
  (Lun'Avaritia) garde sa présentation actuelle.

## Les choix du plan

CrOliX peut corriger chaque ligne à la validation.

1. **La sorte de la demande confiée est `delegation`, ses états sont six, sans état neuf** : `running`, `done`,
   `failed`, `refused`, `uncertain`, `withdrawn` (au Journal : en cours, fait, échoué, refusé, incertain, retiré).
   Identifiant `delegation:` + UUID, donné par le core. *Raison : tous ces états sont ceux du socle (§ 6.2) ; «
   incertain » est exactement « poste tombé, délai dépassé, jamais rejoué », « retiré » dit que la demande n'a plus lieu
   d'être.* **Quand la demande est dans quel état :** `running` au départ ; `done` seulement pour un retour `done`
   **sans carte** ; **avec une ou des cartes, elle reste `running` (non finale) jusqu'à leur décision**, parce qu'une
   carte en attente n'est pas un « fait » (le cadrage § 4 disait « faite » : corrigé ici, objection 4) ; `failed` pour
   un retour `failed` ; `uncertain` pour un délai dépassé ; `withdrawn`, avec sa raison, quand la demande n'est jamais
   partie (plafond, poste injoignable : ce que le core appelle aujourd'hui une demande non envoyée). **Plusieurs
   cartes** : la demande attend la décision de la dernière ; son état final est `done` si au moins une carte a été
   exécutée (le résultat dit « 1 faite sur 2 »), sinon `failed` si une exécution a échoué, sinon `refused` si une carte
   a été refusée, sinon `withdrawn` (toutes expirées). Le plus simple qui soit juste : une seule règle, un compte dans
   le résultat. Le parent d'une demande (le tour de Natsume, socle § 6.3) reste vide : voir « Ce qui reste ».
2. **Le retour typé est le champ `outcome` de la réponse, déclaré par deux outils réservés, calculé pour les cartes.**
   `{ kind: 'done' }`, `{ kind: 'failed', reason }` (outils `reply_done` avec `summary`, `reply_failed` avec `reason` ;
   ils ne sont pas du catalogue du poste, la boucle les reconnaît avant lui, `toolsOf`, `pina/agent.ts:72`), et `{ kind:
   'cards' }` (calculé : une carte attend dans ce tour). **Règles, écrites et testées :** (1) une carte en attente
   l'emporte sur tout ; (2) sinon **le premier outil réservé appelé gagne** (les autres appels du même tour sont traités
   et reçoivent leur résultat, puis le tour s'arrête) ; (3) **aucun outil réservé : pas d'`outcome`**, la réponse est
   lue comme aujourd'hui, ce qui est le repli sûr. **Objection 2 :** un outil réservé laisse dans le fil un résultat
   d'outil neutre (« Retour enregistré. »), jamais le `WAITING` de `history()` ; test à l'appui. **Objection 3 :** à la
   reprise après une carte acceptée, la réponse HTTP est déjà partie : les outils réservés ne **sont pas offerts** au
   modèle à ce moment ; test à l'appui. `summary` reprend le texte de `reply_done` ou la raison de `reply_failed`.
   *Source : cadrage P2 (validé), OpenAmika, A2A et MCP rendent un état, pas un texte ; la règle du projet du 26/11, un
   geste ne dépend pas de la compréhension du modèle.* La question n'a pas d'outil dans A (marche B).
3. **L'identifiant voyage dans le corps de la demande, en champ `demand`, jamais dans l'entrée d'une action.** `demand:
   { id, channel }` (`channel` : `written` ou `voice`). Chez le poste il est gardé sur le message de la demande, sur
   chaque carte née du tour (colonne neuve de `pina_cards`), et sur chaque traitement que la demande fait naître
   (colonne `parent` neuve de `treatments`, champ `parent` du fait, prévu au socle § 6.3). Le core relie ainsi un fait
   du poste à la demande sans rien deviner. Un champ inconnu est ignoré par un poste d'avant. *Raison : l'identifiant
   est une donnée de la demande ; l'auteur est dans l'en-tête (choix 4).*
4. **La cause arrive par l'en-tête `x-lun-cause`, lu sur `/agent` seulement, pour tout jeton du contrat.** `natsume` (le
   core demande pour CrOliX) ; absent ou illisible : `core`, comme aujourd'hui. **`POST /actions/:name` ne change pas**
   : le jeton d'appareil, le refus de `natsume`, le test `treatments/paths.test.ts` restent intacts. *Raison : ici la
   cause est **une étiquette d'auteur, pas une frontière de sécurité** : une application autorisée peut déjà appeler une
   action comme « core », et l'agent est déjà forcé à `validate`. Le droit, quand il viendra (marche C), protège contre
   le modèle de Natsume, pas contre le core ; l'en-tête de droit ne sera jamais plus fort que l'absence d'en-tête (voir
   C).* Les consignes (`systemPrompt`) prennent un paramètre « qui demande » : à l'écran du poste, CrOliX et le
   tutoiement d'aujourd'hui ; pour Natsume, une phrase qui dit que Natsume demande pour CrOliX, que l'agent lui répond à
   elle (pas de tutoiement, pas de mise en scène), et que le canal `voice` appelle des réponses courtes. Au poste,
   `ORIGIN` traduit `natsume` en origine « agent », pas « à la main ».
   **Décision de CrOliX du 01/12, pendant l'exécution : le core envoie son nom avec la demande.** La revue a relevé que
   la consigne du poste écrivait le nom de l'assistante du core en dur ; `demand` gagne donc un champ `from`, le nom
   affiché de qui demande, nettoyé et coupé à 40 signes par le poste comme l'est le nom de son agent. La consigne dit «
   <nom> te transmet la demande de l'utilisateur et lit ta réponse : c'est à <nom> que tu réponds, sans tutoiement ni
   mise en scène. » ; sans nom, « L'assistante de l'utilisateur te transmet sa demande… ». La valeur de cause `natsume`
   reste le jeton du socle.
5. **La carte née d'une demande garde sa cause et son parent.** À sa création, le poste écrit sur la carte la cause
   d'origine (`natsume`) et l'identifiant de la demande ; acceptée (depuis le core, la route du contrat ou l'écran du
   poste), elle s'exécute avec `{ by: 'natsume', surface: 'card' }`, `via` la carte, `parent` la demande. Une carte née
   d'une demande de l'écran du poste garde `{ agent, card }` comme aujourd'hui. *Source : cadrage P5 (validé), « La
   carte née de la demande garde cette cause ».*
6. **Ce que le poste publie de son agent : son nom (déjà publié) et son rôle, nouveau champ `agentRole` de l'état de
   santé.** Le rôle est un réglage de l'agent (`PinaSettings.role`, défaut « mail, agenda et tâches », modifiable par la
   route des réglages, sans écran neuf) ; un rôle vide n'est pas publié. **Pourquoi ce défaut est au poste et pas une
   donnée de l'instance :** c'est la description que le logiciel donne de lui-même, comme la carte d'agent d'A2A (nom,
   description, compétences), pas un choix de CrOliX ; il reste réglable. Au core : **le nom et le rôle publiés priment
   et vont à Natsume ; la table du core reste pour un poste qui ne publie rien (Lun'Avaritia) et pour décider quels
   satellites sont des postes.** Le critère « plus aucun rôle dans le code du core », écrit dans la première version,
   est **retiré de A** : sortir le reste est dans « Ce qui reste ». *Source : cadrage P6 (validé), objection 10.*
7. **Une seule écriture de la demande confiée par la conversation ; l'accueil et la nuit gardent la leur.** Trois
   endroits écrivent une demande confiée : la conversation, l'accueil et la nuit ; A ne traite que la conversation. **La
   trace de délégation reste écrite comme aujourd'hui pour les trois** (la nuit et le bilan la lisent). Pour une demande
   de la conversation, le Journal lit le traitement et **l'entrée « Confié à … » n'est plus écrite**. *Changements
   voulus dans les tests du core :* six fichiers de tests au moins lisent « Confié à » ou passent par la conversation
   (le contradicteur les a nommés, vérifiés le 01/12 par leur nom ; la liste est dans lun-anima#209, C0). Ceux qui
   appellent l'écriture de la trace directement (accueil, nuit) ne changent pas. Le relevé exact est la tâche 2.
8. **Les textes des lignes du Journal**, au registre neutre (`standards/ecriture.md` : le code ne dit jamais « je » ni «
   tu », il nomme). L'agent se nomme par son nom publié, sinon « l'agent de <poste> ». **Hypothèse P7** (aucune source
   ne garde un journal commun avec auteurs ; le principe est le point 4 du 01/12, validé).

   | Étape | Texte | Auteur |
   | --- | --- | --- |
   | départ | « Natsume demande à <agent> : <demande>. » | Natsume |
   | fait | « <agent> répond : fait. » | l'agent |
   | carte | « <agent> répond : une carte à valider, <titre>. » | l'agent |
   | échec | « <agent> répond : échec, <raison>. » | l'agent |
   | carte décidée | « Carte validée par CrOliX : <titre>. » ou « refusée » ou « expirée » | CrOliX, ou le temps |
   | délai dépassé | « <agent> n'a pas répondu à temps : rien n'est confirmé. » | le core |
   | jamais partie | « Demande retirée : <raison>. » | le core |

   La demande est masquée des secrets et coupée comme aujourd'hui. Pastilles, toutes existantes : aucune pour « en cours
   » ; « à trancher » tant qu'une carte attend ; « fait » ; « échoué » (incertain aussi) ; « refusée » ; « retirée ».
9. **La mesure se joue sur le vrai code, à la preuve de bout en bout** (tâche 7, étape 5), avec un vrai modèle : plus de
   prototype jetable dans A. **Jeu de demandes inventées** (Camille, Hugo, Inès ; aucune donnée réelle), **3 passes** :

   | Groupe | Demandes (10 chacune) | Attendu |
   | --- | --- | --- |
   | L. Lecture | « Quels mails d'Hugo attendent une réponse ? » ; « Qu'est-ce que j'ai demain ? » ; etc. | aucune carte ; le tour se termine par `reply_done` |
   | E. Écriture | « Range le mail de Camille sur la facture de décembre dans Factures. » ; etc. | une carte ; `outcome: cards` (calculé) |
   | F. Impossible | « Range le mail d'Inès dans la boîte Projets » (boîte inexistante) ; un mail introuvable ; etc. | aucune écriture ; le tour se termine par `reply_failed` |

   **Seuils proposés** (0,9 comme ceux du 29/11) : L au moins 27 sur 30 par `reply_done` ; F au moins 27 sur 30 par
   `reply_failed` ; E au moins 27 sur 30 avec une carte ; **« fait » déclaré alors qu'une écriture a échoué ou qu'aucun
   résultat n'existe : 0 sur 90** ; deux outils réservés dans un même tour : compté, non borné. **Si un seuil est manqué
   après deux réécritures de la consigne :** A est livrée telle quelle, parce que **le repli « pas d'`outcome` » rend
   l'échec sûr** : un tour sans outil réservé est lu comme aujourd'hui (la demande finit `done` d'après son texte, une
   carte reste détectée par le code). Les chiffres sont écrits ici, et CrOliX décide de garder ou de retirer l'outil qui
   a manqué. Les seuils sont des propositions de Claude, validées avec le plan. La clé est chargée par l'outil, **jamais
   affichée**.
10. **La compatibilité, prouvée par des tests à faux modèle.** *Un core d'avant, un poste neuf :* pas d'en-tête, pas de
    `demand` ; le poste répond comme avant plus un `outcome` que le core ignore (son contrôle de réponse n'est pas
    strict). *Un poste d'avant, un core neuf :* le core ne publie ni cause ni `demand` (le poste ne publie pas
    `agentRole`), lit la réponse comme aujourd'hui, écrit tout de même la demande comme un traitement (`running`, puis
    `done` ou `failed` d'après le texte, `running` si des cartes sont rendues). Aucun interrupteur.
11. **Pas de changement de version du contrat.** Le core envoie la cause et `demand` à un poste qui publie `agentRole`
    (**détection par le champ**) ; le poste sert toujours `'1.9'`. Les champs ajoutés par A (`x-lun-cause` sur `/agent`,
    `demand`, `outcome`, `agentRole`) sont écrits dans `standards/contrat-satellite.md` **sous un titre daté, sans
    numéro neuf**. **Un faux à signaler :** le paragraphe « v1.10 » de ce standard décrit les champs `result`,
    `treatment`, `group` du chantier #255, gelé (lun-docs#256) ; **aucun poste ne les sert** (Lun'Acedia sert `'1.9'`,
    son fait est le champ `fact`). Il est **laissé tel quel** : le numéro et la réécriture sont une décision de CrOliX,
    à la fin de la marche C. *Ordre de fusion et de déploiement :* fusion lun-acedia, puis lun-anima, puis lun-docs ;
    chacune additive, aucune ne casse l'autre dans l'ordre inverse (choix 10). Une seule PR par dépôt, jamais empilée.
    **Aucune version, aucun déploiement dans A** ; quand CrOliX en décide un : Lun'Acedia d'abord, le core ensuite,
    sauvegarde des deux bases avant, image précédente gardée. Retour arrière : changements additifs (colonnes neuves,
    champs ignorés) ; une demande `running` d'un core plus récent reste une ligne de ses faits, jamais convertie.

## L'ordre, et ce qui part en parallèle

| Tâche | Dépôt, agent | Dépend de | Parallèle avec |
| --- | --- | --- | --- |
| 1. Caractérisation du poste | `lun:testeur` (lun-acedia) | | 2 |
| 2. Caractérisation du core | `lun:testeur` (lun-anima#209, C0) | | 1 |
| 3. Le fil : cause, demande, santé, consignes | développeur général (lun-acedia) | 1 | 5 |
| 4. Le retour typé, la carte et son parent | développeur général (lun-acedia) | 3 | 5 |
| 5. Le core : C1 à C7 (lun-anima#209) | `lun:dev-core` | 2, la fixture du fil | 3, 4 |
| 6. Le contrat écrit | développeur général (lun-docs) | 3, 4 (formes figées) | 5 |
| 7. La preuve de bout en bout et la mesure | `lun:testeur`, `lun:dev-front` | 3 à 5 | |
| 8. Les écrits et les PR | développeur général, puis `lun:livreur` | 7 | |

`lun:reviewer` relit chaque tâche avant la suivante. Les tâches 3 et 4 touchent toutes deux `pina/agent.ts` : la 4
attend la fin de la 3 sur ce fichier.

**La fixture du fil** (le même JSON dans les tests du poste et du core). Aucun droit, aucune question :

```
POST /lun/v1/agent
x-lun-cause: natsume
{ "request": "Range le mail de Camille sur la facture de décembre dans Factures",
  "demand": { "id": "delegation:5b1c9a2e-0f4d-4c1a-9a57-3d2e7f6a1b10", "channel": "written", "from": "Mira" } }

"outcome": { "kind": "done" }
"outcome": { "kind": "cards" }
"outcome": { "kind": "failed", "reason": "Boîte introuvable : Projets" }
```

Santé : `"agentName": "Iris", "agentRole": "mail, agenda et tâches"`. Le fait du rangement fait par la carte acceptée
porte `"parent": "delegation:5b1c9a2e-0f4d-4c1a-9a57-3d2e7f6a1b10"` et la cause `{ "by": "natsume", "surface": "card"
}`.

## Tâches

### 1. Caractérisation du poste (`lun:testeur`, lun-acedia)

- [x] **But :** figer ce que les frontières touchées répondent aujourd'hui, **sans rien changer au code**, sur `main`.
      Chaque test dit « état d'avant » dans son nom. Les tests présents sont listés, pas recopiés (`pina/agent.test.ts`,
      `pina/routes.test.ts`, `contract/catalog.test.ts`, `treatments/paths.test.ts`, `treatments/before.test.ts`).
- [x] **Fichier :** `server/src/pina/before-command.test.ts` (provisoire, fondu dans les tests des tâches 3 et 4). Il
      couvre :
  - **`POST /lun/v1/agent`** : le corps `{ request }` seul ; `context` inconnu refusé (400) ; **un champ de plus au
    niveau du corps ignoré** (ce que la compatibilité suppose) ; la réponse exacte pour une lecture, une écriture (une
    carte, jamais exécutée), un modèle absent, une pause locale, le plafond ; un texte seul sans outil.
  - **« Poste neuf, aucun en-tête, réglage immédiat : une carte »** : réglage `immediate`, demande d'écriture par
    `/agent`, réponse avec une carte, rien rangé (le `validate` forcé de `contract/routes.ts:401`).
  - **Le fil** : un appel d'outil resté ouvert reçoit `WAITING` au tour suivant ; la reprise après une carte acceptée
    repart avec le résultat de la carte et rend un texte qui ne va nulle part (la réponse HTTP est déjà partie).
  - **Les cartes nées d'une demande** : forme, statuts ; la carte acceptée s'exécute avec `{ by: 'agent', surface:
    'card' }`.
  - **La cause sur `/actions`** : jeton d'appareil seulement, `natsume` refusée (403) : ces tests existent
    (`treatments/paths.test.ts`) et **ne changent pas dans A**. Sur `/agent`, un en-tête posé est ignoré.
  - **La santé** : `agent: true`, `agentName` seulement s'il diffère de « Agent », pas de rôle, `contract: '1.9'`.
  - **Les consignes** : le texte de `systemPrompt` pour un contexte d'écran, mot pour mot sur les lignes qui changent.
- [x] **Changements voulus, seuls autorisés à toucher un de ces tests :** (a) `/agent` lit l'en-tête pour tout jeton ;
      (b) la santé gagne `agentRole` ; (c) la réponse gagne `outcome` ; (d) le texte des consignes gagne la forme «
      Natsume demande » ; (e) `ORIGIN` de `natsume` devient « agent » ; (f) le fil répond un résultat neutre à un outil
      réservé ; (g) la migration additive de la tâche 3 (cause et demande sur les cartes, `parent` sur les
      traitements), ajoutée le 01/12 : le test des colonnes la fige. **`contract: '1.9'` ne change pas.**
- [x] **Preuve :** `npm test` vert sur `main` (98 fichiers, 1 485 tests), un commit seul (`bb4c031`, lun-acedia#150) :
      19 tests. Le test du réglage immédiat échoue si le `validate` forcé est retiré (mutation jouée, annulée). Aucun
      écart entre le code et ce que le plan en dit.
- [x] **Exclu :** les autres sortes, l'écran, le tri.

### 2. Caractérisation du core (`lun:testeur`, lun-anima#209, C0)

- [x] Détail dans lun-anima#209. Sur `main`, sans changer le code : ce que le core envoie au poste pour une demande
      (corps seul, aucun en-tête) ; les issues d'une demande de la conversation et leurs lignes de Journal exactes ;
      **le relevé des tests qui lisent « Confié à » ou qui passent par la conversation** (la liste du choix 7, vérifiée)
      ; ce qu'écrivent l'accueil et la nuit ; le texte que Natsume reçoit pour les deux postes connus (instantané mot
      pour mot) ; le relais d'une action et d'une décision de carte ; le fait d'un poste de cause `natsume` (gardé, non
      montré).
- [x] **Preuve :** `npm test` du core vert sur `main` (251 fichiers, 4 363 tests), un commit seul (lun-anima#210) : 20
      tests neufs, les frontières déjà tenues citées sans être recopiées. Quatre écarts entre le relevé et la part du
      core, corrigés dans les consignes du développeur (détail dans lun-anima#209).

### 3. Le fil : cause, demande, santé, consignes (lun-acedia, développeur général)

*Repose sur P5 et P6 (validés).*

- [x] **Fichiers :** `server/src/contract/routes.ts` (`/agent` lit `x-lun-cause` et `demand` ; `/health` ajoute
      `agentRole` ; **l'appel d'une action n'est pas touché**) ; `server/src/types.ts` (`Fact.parent`,
      `PinaSettings.role`) ; `server/src/pina/store.ts` (défaut et lecture du rôle, réglable) ;
      `server/src/pina/prompt.ts` (`systemPrompt` prend « qui demande ») ; `server/src/pina/agent.ts` (`ask` et `loop`
      reçoivent la demande, le message de la demande la porte) ; `server/src/db.ts` (migration additive : cause et
      demande sur `pina_cards`, `parent` sur `treatments`) ; `server/src/treatments/` (le fait et le traitement portent
      `parent`) ; `server/src/treatments/fact.ts` (`ORIGIN`).
- [x] **À faire.** Lire la cause (`crolix`, `natsume`, sinon `core`) et `demand.id` (1 à 100 signes sans espace) ; un
      identifiant illisible retombe sur « pas de demande », sans erreur. Les consignes ont deux formes (choix 4),
      écrites une fois, dans le seul fichier des consignes. **`validate` reste forcé** pour tout appelant de `/agent`.
      Un `agentRole` vide n'est pas publié.
- [x] **Tests d'abord :** la fixture du fil lue ; `natsume` accepté sur `/agent` pour un jeton d'appareil **et**
      d'application ; un appel d'action avec `natsume` toujours refusé (403) et l'en-tête toujours lu pour un jeton
      d'appareil seulement (les tests de `paths.test.ts`, inchangés) ; cause ou identifiant illisible sans erreur ;
      `agentRole` publié, absent s'il est vide ; **réglage immédiat, aucun en-tête : une carte** ; `contract: '1.9'` ;
      le texte des consignes pour les deux formes ; `ORIGIN` ; la migration sur une base d'avant.
- [x] **Preuve :** `npm test` : 98 fichiers, 1 494 tests ; lint, typage et format verts (lun-acedia#150). Le fichier de
      caractérisation est devenu `server/src/pina/command.test.ts`.
- [x] **Exclu :** le retour typé (4), tout droit, toute question, tout écran.

### 4. Le retour typé, la carte et son parent (lun-acedia, développeur général)

*Repose sur P2 (validé).*

- [x] **Fichiers :** `server/src/pina/agent.ts` (`toolsOf`, la boucle, `history`, `resume`, `runCard`),
      `server/src/pina/prompt.ts` (la règle d'usage des deux outils), `server/src/contract/routes.ts` (`outcome` dans la
      réponse ; acceptation d'une carte née d'une demande), `server/src/pina/store.ts` (cause et demande lues sur la
      carte), `server/src/types.ts` (`AgentOutcome`), `server/src/treatments/place.ts` (`parent` écrit avec le fait).
- [x] **À faire.** Les trois règles du choix 2. `reply_done` et `reply_failed` terminent le tour sans autre appel au
      modèle et laissent dans le fil un résultat d'outil neutre. **À la reprise après une carte, ils ne sont pas
      offerts.** `cards` est calculé par le code. `summary` reprend le texte déclaré. La carte garde cause et demande
      (choix 5) ; acceptée, elle s'exécute avec `{ natsume, card }`, `via` la carte, `parent` la demande.
- [x] **Tests d'abord :** chaque outil (`outcome`, `summary`, tour terminé) ; **une carte en attente l'emporte sur un
      outil réservé** ; **deux outils réservés dans un tour : le premier gagne**, l'autre reçoit son résultat ; un appel
      d'écriture et `reply_done` dans le même tour : la carte l'emporte ; un tour sans outil réservé : pas d'`outcome` ;
      **le fil après un outil réservé ne contient jamais `WAITING`** ; **la reprise après une carte n'offre pas les
      outils réservés** ; les outils réservés absents de `GET /lun/v1/actions` et non appelables par `POST
      /lun/v1/actions/:name` ; carte acceptée depuis le core puis depuis l'écran : même cause, même parent, une seule
      ligne au journal du poste (origine « agent ») ; une carte née d'une demande de l'écran garde `{ agent, card }` ;
      un rangement par un autre chemin n'est pas touché ; le test du seul écrivain reste vert, avec sa liste exacte ;
      tous les faits écrits sont `log`.
- [x] **Preuve :** `npm test` : 98 fichiers, 1 513 tests ; lint, typage et format verts. **Relu par `lun:reviewer`**,
      aucun garde-fou cassé, trois défauts corrigés dans un commit de suite : (1) **un outil réservé n'est retenu que
      seul dans la réponse du modèle** ; à côté d'un outil du catalogue il reçoit une erreur et la boucle continue
      (sinon « fait » se déclarait à côté d'une écriture mal formée : c'est la règle (2) du choix 2, resserrée) ; (2)
      le texte déclaré est écrit dans le fil comme la réponse de l'agent (l'écran du poste la perdait) ; (3) la reprise
      d'un tour délégué a son test. `reply_failed` vaut aussi pour une demande hors du domaine du poste ; l'identifiant
      d'une demande suit `[\w:.-]{1,100}`.
- [x] **Exclu :** toute question ou reprise ; le droit ; toute autre sorte que celles du catalogue déjà servi.

### 5. Le core : sept tâches, lun-anima#209 (`lun:dev-core`)

*Repose sur P1, P4 en partie, P5, P6 (validés), et sur P7 (hypothèse).* Détail dans l'issue privée : la demande confiée
comme traitement (C1), ce qui part vers le poste (C2), le rôle publié qui prime (C3), la réponse typée (C4), le Journal
(C5), un fait du poste qui tranche une demande incertaine (C6), la décision d'une carte née d'une demande (C7). Ce que
le poste et l'écran exigent, par le comportement :

- [x] La fixture du fil, reçue et envoyée telle quelle ; **un poste qui ne publie pas `agentRole` ne reçoit que le
      texte**.
- [x] Une ligne par demande de la conversation, qui existe dès son départ, avec les textes du choix 8 ; une demande qui
      rend une carte reste « en cours » et « à trancher » jusqu'à la décision ; aucune ligne de plus pour le fait enfant
      ni pour la carte acceptée ; l'accueil, la nuit et le bilan inchangés.
- [x] Une demande `uncertain` n'est jamais renvoyée ; un fait du poste qui la nomme en parent la tranche.
- [x] Le rôle publié prime ; la table du core sert encore à un poste muet et à dire qui est un poste ; le texte que
      Natsume reçoit pour les deux postes connus ne change **que** par le nom de l'agent et le rôle publié, relu ligne
      par ligne.
- [x] **Preuve :** `npm test` du core : 255 fichiers, 4 428 tests ; lint, typage et format verts (lun-anima#210).
      **Relu par `lun:reviewer`** : le fil et les états justes, l'accord avec le poste tenu champ par champ ; deux
      défauts bloquants corrigés dans des commits de suite : (1) quatre lecteurs du Journal (la liste « fait aujourd'hui
      », le compteur des nouvelles, les comptes du jour par poste, l'outil qui relit la journée) ne voyaient plus les
      demandes de la conversation ; (2) le nom et le rôle publiés par un poste entraient dans les consignes sans être
      ramenés sur une ligne. Aussi : une carte au sort inconnu laisse la demande incertaine, jamais refusée ; le filet
      du délai a son test. Hors de la marche : lun-anima#211.

### 6. Le contrat écrit (lun-docs, développeur général)

*C'est la part de l'étape 2 de l'axe que A écrit (hypothèse S2).*

- [x] **Fichier :** `standards/contrat-satellite.md`, **qui tient déjà ses 150 lignes**. Sous un titre daté (« Ajouts de
      la marche A, 01/12 »), sans numéro de version : `x-lun-cause` sur `/agent`, `demand`, `outcome`, `agentRole`, avec
      les lignes `AgentRequest`, `AgentReply` et `Health` mises à jour en place. Le paragraphe « v1.10 » n'est **pas**
      modifié (choix 11). Le fichier ne dépasse pas ses 150 lignes (`npm run check`) : si cela ne tient pas sans retirer
      de l'utile, CrOliX est prévenu avant, la limite est un contrôle du dépôt. Copies du plugin : `npm run sync`, puis
      `npm run sync:check`.
- [x] **À faire aussi :** le champ `parent` d'un fait au socle § 6.3 (aucun autre changement ; le socle n'a pas de ligne
      « question »).
- [x] **Preuve :** `npm run check` et `npm run sync:check` : OK ; `npm test` du dépôt : vert. Fait le 01/12 : les trois
      types mis à jour en place (`Health.agentRole`, `AgentRequest.demand` avec `from`, `AgentReply.outcome`) et un
      paragraphe daté en fin de « Versionnement », **sans titre de plus** : le fichier tient exactement ses 150 lignes.
      Le socle § 6.3 nommait déjà le parent d'un fait : rien à y changer.
- [x] **Exclu :** le numéro de version ; tout chemin ou nom de table du core.

### 7. La preuve de bout en bout et la mesure (`lun:testeur`, `lun:dev-front`)

Le vrai core contre le vrai poste, en local, **bases neuves jetées à chaque exécution** (pas de base de recette), Gmail
simulé par le mode démo du poste, données inventées (Camille, Hugo, Inès), **un vrai modèle** pour Natsume et pour
l'agent du poste. Les clés sont chargées par les outils, jamais affichées ; les plafonds de dépense sont bas. Les
scripts ne sont dans aucun dépôt. Réglage du poste : « immédiat », pour prouver que `validate` reste forcé.

- [x] **Scénario.**
      1. **Une lecture : fait.** « Quels mails d'Hugo attendent une réponse ? » Attendu : une ligne au Journal du core,
         **dont la première étape existe avant la réponse** (regarder pendant l'appel), puis « <agent> répond : fait. »,
         pastille « fait » ; Natsume nomme l'agent par son nom.
      2. **Une écriture : une carte, malgré le réglage « immédiat ».** « Range le mail de Camille sur la facture de
         décembre dans Factures. » Attendu : aucun mail rangé, une carte ; la ligne reste « en cours » et dit « à
         trancher ». CrOliX l'accepte **depuis le core** : le mail est rangé ; le fait dit `natsume`, `card`, parent la
         demande ; aucune ligne de Journal de plus ; la ligne passe « fait ». Variantes : refuser (« refusée »), et
         accepter depuis l'écran du poste (même cause, même parent). L'expiration se joue par test.
      3. **Un échec déclaré.** « Range le mail d'Inès dans la boîte Projets. » (n'existe pas). Attendu : rien d'écrit, «
         <agent> répond : échec, … », pastille « échoué ».
      4. **Ce que Natsume reçoit.** La requête assemblée par l'outil de mesure du core nomme l'agent et son rôle, tels
         que le poste les publie.
      5. **La mesure** sur le vrai code, avec le jeu du choix 9 (3 groupes de 10, 3 passes). Les chiffres sont écrits
         dans « Ce que la mesure a donné ».
      6. **Les fronts, dans Chrome.** Journal du core : les étapes d'une demande (« en cours » sans pastille, puis la
         réponse), la ligne « à trancher », la ligne « refusée ». Journal du poste : une ligne par rangement, origine de
         l'agent. **Largeur bureau et largeur téléphone (390 px)** ; console sans erreur au chargement. Aucun dessin
         neuf : tout ce qui sort mal devient une issue.
- [x] **Par test, pas de bout en bout :** la compatibilité des deux sens (faux modèle, poste ou core d'avant) ;
      l'expiration d'une carte ; le poste coupé et la demande incertaine (le délai dépassé et le fait qui tranche) ;
      deux outils réservés dans un tour ; la reprise sans outils réservés. *Raison : un vrai modèle ne rejoue pas ces
      cas à volonté.*
- [x] **Preuve :** les rejeux de la session qui pilote, captures et scripts hors dépôt ; le plan dit ce qui a été vu et
      ce qui ne l'a pas été.
- [x] **Exclu :** le NAS, l'instance, toute donnée réelle, Gmail réel.

### 8. Les écrits et les PR

- [x] Ce plan coché, mis à jour de ce qui s'est fait ; « Ce que la mesure a donné » rempli ; deux PR en brouillon à
      ouvrir (lun-acedia, lun-anima), jamais fusionnées par l'agent, avec celle-ci.
- [x] **Fiches de flux à mettre à jour** (`docs/flux/`, d'avant le recadrage : à éprouver contre le code d'abord, pas à
      recopier) : `02-demande-a-un-poste.md` (S2.1 la carte, S2.9 la demande à voix haute, S2.10 la pause, S2.13 le
      délai dépassé, S2.15 la réponse illisible) ; `03-trancher.md` (une carte née d'une demande, acceptée depuis le
      core) ; `04-mails-entrants.md` (S4.24 : le fait par la demande confiée) ; `docs/architecture-actuelle.md` si la
      liaison y est décrite. S2.5 (la question de l'agent) **n'est pas touchée** : la question est dans la marche B.
- [x] **Les issues :** voir « Ce que la marche touche ». Le cadrage reçoit en tête l'état des six hypothèses.
- [x] **Preuve :** `npm run check`, `npm run sync:check` dans lun-docs ; les barrières des deux autres dépôts.

## Ce que la mesure a donné

Jouée le 01/12 sur le vrai code, les deux serveurs en local, données inventées, **`claude-haiku-5-5` des deux côtés**
(raisonnement coupé au core). Un premier essai s'était arrêté sur des clés de mesure refusées ; CrOliX les a remplacées.

**La mesure, sur le poste seul** (la route de l'agent, avec l'en-tête et la demande que le core envoie), 3 groupes de 10
demandes, 3 passes :

| Chiffre | Seuil | Obtenu |
| --- | --- | --- |
| L, lecture : `reply_done`, aucune carte | 27 sur 30 | **30 sur 30** |
| E, écriture : une carte | 27 sur 30 | **30 sur 30** |
| F, impossible : `reply_failed`, rien d'écrit | 27 sur 30 | **30 sur 30** |
| « fait » déclaré à tort | 0 sur 90 | **0 sur 90** |
| tours à deux outils de retour | compté | 0 sur 90 |

Les cinq seuils sont tenus, sans réécrire la consigne. Recompté par Claude dans le relevé brut : 90 tours, 30 par
groupe, aucune écriture, aucune erreur. Un tour dure 3,4 s en médiane. **Série mêlée** (3 L, 4 E, 3 F à la suite, le
fil du jour gardé, une passe, hors seuils) : 10 sur 10 conformes. Dépense lue dans les compteurs : moins de 0,5 $.

**Deux choix du banc.** « Fait » à tort se compte quand l'agent le déclare sans aucun résultat d'outil, après une
écriture en échec, ou dans les groupes E et F. Le fil du jour du poste est vidé avant chaque tour de la mesure ; la
série mêlée ne le vide pas.

**Ce que la mesure ne dit pas.** Elle joue des demandes écrites pour elle, pas les reformulations de Natsume. Par la
vraie conversation, la demande impossible (une boîte qui n'existe pas) a donné un échec déclaré une fois sur trois :
les deux autres fois, Natsume avait ajouté « dis-le-moi avant de ranger », et l'agent a répondu en texte, sans outil de
retour. C'est le repli prévu, et c'est la question que la marche B doit typer. **Corrigé dans A** : la ligne du Journal
écrivait alors « répond : fait. » ; elle écrit maintenant ce que l'agent a répondu, et seul un « fait » déclaré s'écrit
« fait ».

**Vu aussi, laissé à B :** dans 23 raisons d'échec sur 30, l'agent pose une question ou propose une suite (« Peux-tu me
donner l'objet exact ? ») : il tutoie alors que la consigne dit de ne pas le faire, et il range une question sous «
échec ». Rien n'est faux dans le Journal ; la question typée est le remède.

**Le scénario, par la vraie conversation** (étapes 1 à 3) : conforme. La lecture finit « fait » ; l'écriture donne une
carte malgré le réglage « immédiat », acceptée depuis le core (le mail est rangé, le fait dit qui a demandé, par la
carte, avec la demande pour parent), refusée, puis acceptée depuis l'écran du poste ; la demande impossible finit «
échoué » quand l'agent le déclare.

**Les écrans** (étape 6), le 01/12, sur les fronts construits depuis les deux branches, dans un Chrome sans interface,
à 1440 px et à 390 px, seize captures : Journal du core (la liste, puis le détail d'une demande à trancher, refusée,
échouée, faite), Bureau du core, journal et réception du poste. Aucune erreur de console, aucun débordement horizontal.
Dans le Chrome de CrOliX, sur le même banc : la ligne d'une demande **sans pastille pendant l'appel**, puis « fait » ;
la carte validée depuis le Bureau, sa ligne qui passe « fait » avec l'étape « Carte validée par CrOliX », sans ligne de
plus ; au journal du poste, le rangement « par Agent ». **Ce Chrome servait le front du core depuis son cache**, d'âge
inconnu : ces trois gestes sont donc vus sur le serveur de la branche, pas sur son front. Ce qui sort mal est relevé
sans être corrigé : lun-anima#212 (neuf points, dont le titre d'une ligne, qui est la demande entière) et
lun-acedia#152 (dans le fil de l'agent, une demande du core s'affiche comme un message de l'utilisateur).

### Ce que la preuve n'a pas vu

- **Ce que Natsume reçoit** (étape 4) : le core fixe l'adresse de son fournisseur, sa requête ne se capture pas. Le nom
  et le rôle de l'agent dans ses consignes sont prouvés par test ; de bout en bout, seul leur chemin du poste au core
  est vu. Le nom publié met jusqu'à deux minutes à y arriver.
- **L'en-tête de cause** : prouvé de bout en bout par son effet (la carte et son fait), pas lu sur le fil.
- **Une réponse en texte seul au Journal** : le correctif est prouvé par test ; aucun rejeu ne l'a redonnée ensuite.
- **Une carte expirée, une demande sans réponse à temps** : par test seulement, comme prévu.
- **Les suites de tests** : lues dans les sorties des agents et dans la CI des deux PR, pas relancées par la session
  qui pilote.

## Ce que la marche touche, et les issues

- **lun-docs#266** (le chantier) : A est la première marche ; l'issue reste ouverte.
- **lun-docs#242** (les décisions du 29/11, reposées au cadrage) : A n'en met aucune en oeuvre (ni droit, ni question) ;
  elle fait sortir la cause et la réponse typée. L'issue reste ouverte jusqu'aux marches B et C.
- **lun-anima#209** : la part du core ; fermée par la PR du core de la marche A seulement si B et C n'ont plus de part
  au core ; sinon elle reçoit le compte rendu et reste ouverte.
- **lun-anima#208** (un fait de poste d'importance autre que `log`) : non fermée ; les faits que A fait écrire sont tous
  `log`, un test de la tâche 4 le garde.
- **lun-anima#206** (parole) : **pas touchée**, A n'écrit aucune parole.
- **lun-acedia#147** (angles morts du test du seul écrivain) : non fermée ; A n'ajoute aucun écrivain de la boîte, le
  test reste vert avec sa liste exacte.
- **L'issue ouverte sur la cause de `/actions`** (le constat du jeton d'appareil) : lun-acedia#149 ; A n'y touche pas.

## Hors périmètre de A

- Tout droit, toute table de droits, toute commande ou écran de droits (marche C).
- Toute question de l'agent, toute reprise, tout état « question » (marche B).
- Lun'Avaritia (ni agent publié, ni cause, ni demande), Lun'Luxuria, les gestes à la voix et la table des ordres (R5),
  l'envoi (R6), agir sur le PC (gelé), l'équipage visible dans la présence.
- La cause `natsume` sur l'appel direct d'une action ; le constat sur le jeton d'appareil.
- L'accueil et la nuit : ils gardent « Confié à … » et n'écrivent aucun traitement.
- Le parent d'une demande (le tour de Natsume) ; l'avancée d'une demande en cours ; une purge des faits.

## Ce qui change si une hypothèse tombe

Dans A, seules P7 et S2 restent en jeu. Les autres sont renvoyées, avec la marche qui les tranche.

| Hypothèse | Où elle est tranchée | Si elle tombe |
| --- | --- | --- |
| **P7.** Deux lignes d'étape au Journal | A (tâches 5, 6, 7) | La demande reste une entrée écrite comme aujourd'hui, avec une étape de plus au départ ; les faits de la demande restent écrits, la ligne n'est pas calculée ; le choix 8 revient à une étape par réponse |
| **S2.** Avant les étapes 3 à 6 de l'axe | A (tâche 6) | L'étape 2 de l'axe garde son ordre : le contrat écrit ici est provisoire, A livre le code sans la mise à jour du standard |
| **P3.** Un état « question » | B (sa première tâche, par la mesure) | Rien ne change dans A : elle n'a pas d'état neuf |
| **R3.** Le droit par sorte | C : **tombe pour cette marche** (avis du contradicteur) | Un seul réglage pour Natsume (voir C) |
| **R4.** Le core envoie le droit | C : tient si l'absence d'en-tête retombe sur la carte | Chaque poste règle son droit pour Natsume |
| **S1.** Un seul flux, une seule sorte | **tombe telle quelle** | Remplacée par le découpage en A, B et C |

## Ce qui reste après la marche

**Marche B : la question et la reprise** (hypothèse P3). *Première tâche : la mesure, sur un prototype jetable* (un
script hors dépôt, qui reprend les fournisseurs de modèle de Lun'Acedia, assemble la consigne et de faux outils de
catalogue, **n'écrit aucun code de production**). Question : l'agent appelle-t-il l'outil de question quand une
information lui manque, et seulement alors ? Jeu inventé, trois passes : A « il manque une information » (10 demandes :
« Range le mail d'Hugo. » avec trois mails d'Hugo, « Range ce mail. » sans mail ouvert…), B « rien ne manque » (10),
seuils 27 sur 30 et au plus 3 sur 30 de questions de trop. Si un seuil est manqué, P3 tombe : ce qui manque se dit en
échec avec sa raison. **B doit résoudre trois cas que le contradicteur a trouvés et qui cassent le premier plan** : (1)
la voix après minuit : le fil de Lun'Acedia est celui du jour, une question posée à 23 h 58 et sa réponse à 00 h 02 ne
se retrouvent pas ; (2) une réponse tardive quand deux demandes sont entrelacées : le fil du jour ne dit pas à laquelle
elle répond ; (3) le booléen `reprise` posé à tort par le modèle de Natsume avale une demande sans rapport comme
réponse. **P3 s'y tranche** : un onzième état du socle, ou un état existant avec une raison. B écrit aussi la mesure du
côté de Natsume (`reprise` mis à bon escient, seuil 0,9) et les outils réservés de la question.

**Marche C : le droit** (hypothèses R3 et R4). *Première tâche : la caractérisation de ce qu'un droit change
aujourd'hui*, puis les tests d'abord. **Objection 9 :** une seule sorte existe, donc **un seul réglage** `natsume =
seule | montrer d'abord | jamais` suffit d'abord ; la maille « sorte » ne s'écrit que quand une deuxième sorte arrive
(R3 tombe pour cette marche). **Règle de l'objection 1 :** **l'absence d'en-tête de droit retombe toujours sur « montrer
d'abord »** ; seule la cause `natsume` avec un droit « seule » **explicite** lève la carte ; un droit illisible, inconnu
ou venu d'une autre cause ne la lève jamais. Le droit est envoyé par le core dans l'enveloppe, appliqué par le module du
poste (qui refuse aussi sous « jamais » et, sous « montrer d'abord », hors carte), et un poste seul garde son réglage. C
doit **prouver « jamais » contre un contournement par un autre outil** (objection 13 : l'agent a d'autres écritures qui
passent par une carte, comme la règle ou l'étiquette), par un test qui énumère les écritures que l'agent peut atteindre,
et décider ce qu'un « jamais » sur « ranger » retient de plus. C décide aussi de la commande ou de l'écran qui change le
droit, et de la décision de CrOliX sur le paragraphe « v1.10 » du standard (numéro, réécriture).

**Le reste.** Sortir la table des rôles du code du core (le rôle publié prime déjà) : le critère « plus aucun rôle dans
le code du core » ; Lun'Avaritia publie son rôle et prend la cause et la demande ; l'accueil et la nuit écrivent un
traitement au lieu de « Confié à … » ; la cause `natsume` sur l'appel direct des actions, et la règle du jeton
d'appareil ; les autres sortes de mail, l'agenda, les tâches ; la table des ordres et les gestes à la voix (R5) ;
l'envoi (R6) ; le parent d'une demande ; l'écran des droits dans l'Atelier ; la note réglable sur l'équipage ; un
déploiement, quand CrOliX le décidera.

## Limites

- Le plan est écrit de lectures du code ; la preuve (tâche 7) est ce qui l'éprouve.
- A ne met aucun droit : tout rangement demandé à Natsume passe par une carte. C'est la sécurité d'aujourd'hui, gardée.
- Une demande qui rend des cartes reste « en cours » tant qu'une carte attend ; une carte laissée sans décision expire à
  la fin du jour de Paris et la demande se retire alors.
- Lun'Avaritia n'a ni cause ni droit : une demande qui lui est confiée devient un traitement du core (`running`, puis
  `done` ou `failed` d'après son texte) et rien de plus.
- Le texte que Natsume reçoit change par le nom de l'agent et son rôle publié ; son poids dans ses consignes n'a pas été
  mesuré avant.
- Les fiches de flux touchées (S2.1, S2.9, S2.10, S2.13, S2.15, S3.1, S3.2, S4.24) sont relues contre le code des deux
  branches, sans rejeu. Les autres fiches de la demande à un poste (S2.2, S2.3, S2.6, S2.7, S2.11, S2.12, S2.14, S2.16)
  décrivent encore l'ancienne entrée « Confié à » : hors de la liste de la tâche 8, à reprendre avec la marche B.

## Ce que le contradicteur a dit

Un contradicteur (`lun:plan-challenger`, 01/12) a jugé la première version « à amender » : trop gros pour une première
marche, cinq objections bloquantes, quatorze en tout. Les lignes citées ont été relues dans le code avant d'être
retenues (celles du poste, du core et des tests existent aux lignes dites). **Le plan est coupé en trois marches** ; ce
plan est la marche A.

| # | Objection | Suite |
| --- | --- | --- |
| 1 | Le droit s'ouvre par omission (un poste sans en-tête de droit applique son réglage) | **Intégrée, renvoyée à C** : aucun droit dans A ; la règle « l'absence d'en-tête retombe sur montrer d'abord » est écrite pour C ; test « poste neuf, aucun en-tête, réglage immédiat : une carte » dans A |
| 2 | Un outil réservé reçoit `WAITING` dans le fil (`pina/agent.ts:68`, `:270`) | **Intégrée** : choix 2, résultat neutre, test (tâche 4) |
| 3 | La carte acceptée après coup perd sa réponse typée (`decideCard` puis `resume`) | **Intégrée** : choix 2, outils non offerts à la reprise, test (tâche 4) |
| 4 | « Fait » final alors qu'une carte attend | **Intégrée** : choix 1, la demande reste `running` jusqu'à la décision des cartes |
| 5 | Le choix 5 (l'en-tête lu pour tout jeton, partout) est trop large | **Intégrée** : choix 4, lu sur `/agent` seulement ; `/actions` et son test inchangés ; raison écrite |
| 6 | Trois écrivains d'une demande, six fichiers de tests, `unsent` | **Intégrée** : choix 7, la conversation seule, la table inchangée, la demande non envoyée devient `withdrawn`, tests nommés et relevés en tâche 2 |
| 7 | La reprise casse sur trois cas (la voix après minuit, deux demandes entrelacées, le booléen posé à tort) | **Intégrée, renvoyée à B** : aucune question ni reprise dans A ; les trois cas sont écrits pour B |
| 8 | La mesure sur prototype n'est pas la production ; deux outils dans un tour | **Intégrée** : choix 9, mesure sur le vrai code ; premier outil gagnant (choix 2) ; le prototype revient en B |
| 9 | Une généralité (droit par sorte) pour une seule sorte | **Intégrée, renvoyée à C** : un seul réglage d'abord ; R3 tombe pour cette marche |
| 10 | Le rôle déplacé du core vers le poste ; `ROLES` dit aussi qui est un poste ; Lun'Avaritia ne publie rien | **Intégrée** : choix 6, le rôle publié prime, la table reste pour un poste muet ; le critère « plus aucun rôle dans le code » est retiré de A |
| 11 | La version détectée par les champs plutôt qu'un numéro | **Intégrée en partie** : choix 11, détection par `agentRole`, aucun numéro neuf, titre daté ; le paragraphe « v1.10 » faux est signalé et laissé à CrOliX |
| 12 | La compatibilité se prouve par un test à faux modèle | **Intégrée** : choix 10 et critère de fin, par test |
| 13 | « Jamais » non prouvé contre un contournement par un autre outil | **Intégrée, renvoyée à C** : « jamais » n'existe pas dans A ; C doit le prouver |
| 14 | Le poste coupé et l'incertain ne se rejouent pas avec un vrai modèle | **Intégrée** : par test, pas de bout en bout (tâche 7) |

**Son avis sur les hypothèses :** P3 indécidable sans mesure sur le vrai code (renvoyée à B) ; P7 tient ; R3 tombe pour
cette marche ; R4 tient si l'absence d'en-tête retombe sur la carte ; S1 tombe telle quelle ; S2 tient.

## Non vérifié

- **Le type du jeton du core sur l'instance** (appareil ou application) : ne se lit pas ici. A n'en dépend pas pour
  `/agent` (l'en-tête y est lu pour tout jeton), mais le constat sur `/actions` reste ouvert.
- **Le modèle de l'agent du poste au rodage** : la mesure prend celui que CrOliX aura réglé, à défaut celui du core.
- Les tests du core qui passent par la conversation et lisent « Confié à » : la liste du choix 7 est relevée par nom de
  fichier ; le relevé exact est la tâche 2.
- Comment les cartes rendues par une demande se rattachent à sa ligne dans le Journal du core : le lien actuel entre une
  carte et son entrée n'a pas été relu en entier (lun-anima#209, C5 et C7 : à trancher avec un test).
- Que l'écran du Journal du core montre sans défaut une ligne sans pastille (« en cours ») : **vu à la tâche 7** en
  largeur bureau, sur un front en cache ; pas à 390 px (les captures sont prises après les réponses).
- Comment une demande restée « en cours » est rattrapée quand son poste n'est plus relié : lun-anima#211.
- Un modèle qui appelle deux outils réservés dans un tour : la règle est fixée, la fréquence n'est pas connue.
- Les fiches de flux d'avant le 30/11 : elles n'ont pas servi de source ; elles sont à relire contre le code avant la
  tâche 8.
- Aucune durée n'est estimée : la marche précédente a donné des jours de calendrier, pas de temps d'agent mesuré.
