# Le core, centre de commande, marche B : la question de l'agent et la reprise. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266. **Cadrage :** `docs/specs/2026-12-01-core-centre-de-commande.md` (§ 5.1 P2,
> P3, P4, § 5.2 R2, § 6). **Marche précédente :** `docs/plans/2026-12-01-core-centre-de-commande-premiere-marche.md`
> (A, fusionnée le 01/12, pas déployée). **Part du core :** Lun'Anima, issue privée lun-anima#209 (le plan public ne
> décrit rien de l'intérieur du core).
>
> **Niveau :** `niveau:critique` proposé, **à confirmer par CrOliX** : le contrat, le core et l'agent d'un poste
> changent ensemble.
>
> **État :** brouillon du 02/12, rien n'est codé, pas de PR. La mesure de la question (première tâche de B dans le plan
> de A) est faite. Ce qui n'a ni fait mesuré ni source lue est écrit **hypothèse** : CrOliX le valide ou le corrige.

**But de la marche B.** Quand une information manque et que seul le poste peut le voir, l'agent d'Acedia le dit par un
retour typé, la question. Le core la lit, Natsume la pose à CrOliX, et la réponse revient à **la même demande** : après
minuit, avec deux demandes ouvertes, même si le modèle de Natsume se trompe. Une écriture claire ne devient jamais une
question. Le Journal du core garde une seule ligne pour tout l'échange, avec l'auteur de chaque étape.

**Ce que B ne change pas.** `POST /lun/v1/agent` garde `validate` forcé : toute écriture demandée par le core est une
carte (A). Aucun droit (marche C). Une question ne lève aucune carte.

## Le besoin, dans ses mots

Repris du cadrage. « Natsume demande à l'agent d'Acedia de trier le mail », puis l'agent dit que c'est fait, « ou qu'il
manque des informations » (01/12). CrOliX valide d'un bloc ce qui repose sur des faits testés ou des sources
confrontées (01/12) : chaque point ci-dessous dit donc **ce qui porte sa recommandation**.

## Critères de fin

Chacun dit comment il sera prouvé : par test (faux modèle) ou de bout en bout (vrais serveurs, vrai modèle, bases
neuves, données inventées).

- [ ] **Frontières figées avant toute réécriture** (tâches 1 et 2) : commits seuls, verts sur `main`. *Test.*
- [ ] **Le retour `question` est au contrat** : `outcome: { kind: 'question', question }`, `summary` reprend le texte.
      Un core d'avant le lit comme un texte ; un poste d'avant n'en rend pas. Le poste ne l'offre que si la demande
      dit que le core sait le lire. Version inchangée (`'1.9'`). *Test.*
- [ ] **La question est un enregistrement du poste**, pas une place dans le fil du jour. *Test.*
- [ ] **(a) Minuit** : question à 23 h 58 (Paris), réponse à 00 h 02, fil de la veille purgé : la demande reprend, sa
      carte n'expire pas à sa naissance. *Test à horloge simulée ; de bout en bout par l'horloge du banc.*
- [ ] **(b) Deux demandes entrelacées** : la réponse porte l'identifiant ; un identifiant fermé, expiré ou déjà
      répondu est refusé sans rien exécuter ; deux réponses simultanées n'en font qu'une. *Test.*
- [ ] **(c) Le booléen posé à tort n'avale rien** : le code borne ce que Natsume peut désigner (une question ouverte,
      par son identifiant) ; une demande sans rapport prise pour une réponse n'exécute rien. *Test, puis seuil de la
      tâche 7.*
- [ ] **Une question par demande** : à la reprise l'outil n'est plus offert ; une réponse insuffisante finit en échec
      avec sa raison. *Test.*
- [ ] **Les deux voies sans double question ; la précaution reste une écriture** (« préviens-moi avant » donne une
      carte). *Mesure, seuils de la tâche 7.*
- [ ] **Le Journal du core écrit une seule ligne pour toute la demande**, avec l'auteur de chaque étape, « à trancher »
      tant que la question attend ; sans réponse au délai, la demande se retire, et la réponse tardive est refusée par
      le
      core sans appeler le poste. *Test ; vue de bout en bout, deux largeurs.*
- [ ] **Les barrières.** lun-acedia et lun-anima : `npm run lint`, `typecheck`, `format:check`, `npm test`. lun-docs :
      `npm run check`, `npm run sync:check`.
- [ ] **Les écrits** (tâche 10) : contrat, socle, huit fiches de flux, feuille de route, issues.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/core-centre-de-commande-marche-b` | lun-docs#266 : plan, contrat, socle, fiches | critique |
| lun-acedia | `feat/agent-question` | lun-docs#266 | critique |
| lun-anima (le core, privé) | `feat/agent-question` | lun-anima#209 | critique |

Worktrees sous `wt/marche-b/`. **Une seule PR par dépôt pour toute la marche**, partie de `main`, jamais empilée. Tests
d'abord. La suite complète du core se lance une fois par tâche. Lun'Avaritia et Lun'Luxuria ne sont pas touchés. Ni
version ni déploiement.

**Règles de code.** Tout nom neuf est neutre (`agent…`, jamais le nom d'une instance). Rien en dur : nom de l'agent,
modèle, délais sont des données de l'instance ou des constantes nommées avec leur raison. Aucun nom réel, adresse ni
secret dans un test ou une fixture : Hugo, Inès, Camille, Mira.

## Ce que le code fait aujourd'hui

Relu le 02/12, Lun'Acedia `250a71a`. **Le dossier de l'agent s'appelle `server/src/agent/`** (renommage neutre,
lun-acedia#155) : les chemins sont les siens, pas ceux du plan A.

**Chez Lun'Acedia.**

- **Deux retours typés seulement.** `REPLY` ne déclare que `reply_done` et `reply_failed` (`agent/agent.ts:79-88`) ;
  `outcome` est calculé dans la route (`contract/routes.ts:445-449`) : une carte en attente l'emporte, sinon ce qui a
  été déclaré, sinon rien. Un outil réservé n'est retenu que seul (`agent/agent.ts:477`) et n'est offert qu'à un tour
  délégué qui n'est pas une reprise (l. 425-426).
- **Ce qui manque se dit en texte** : « Si une information manque pour agir, dis-le dans ta réponse »
  (`agent/prompt.ts:93`), et sans mail désigné « se dit dans la réponse » (l. 27). La mesure de A l'a vu : 23 raisons
  d'échec sur 30 sont des questions.
- **Le fil est celui du jour de Paris** : `dayOf` (`agent/store.ts:12`), `history` ne lit qu'un jour
  (`agent/agent.ts:294`), `serial(day)` (l. 340). `purge` supprime les messages des jours passés
  (`agent/store.ts:181-186`) ; la carte d'un jour passé expire (`agent/agent.ts:226-231`). Une question à 23 h 58 vit
  dans un fil que minuit efface ; une carte née à 00 h 02 dans le fil de la veille naîtrait expirée (cas a).
- **La reprise n'existe que pour une carte** : `resume` (`agent/agent.ts:380`) retrouve le tour par la carte décidée.
  La réponse de CrOliX part comme une demande neuve ; l'agent retrouve sa question par le contexte du jour, au hasard.
- **La demande porte déjà son identifiant**, son canal et le nom de qui demande (`contract/routes.ts:22-40`, champs
  inconnus ignorés) ; le message de la demande le garde (`agent/agent.ts:372`). Rien ne retrouve un tour **par** cet
  identifiant : la carte le porte, pas le message.

**Au core** (observable ; détail dans lun-anima#209).

- Natsume confie par un outil à deux champs ; elle n'a aucun moyen de dire « ceci répond à cette question ».
  **La reprise n'existe pas** : le booléen que le plan A citait comme risque était une proposition, jamais codée.
- Un `outcome` de sorte inconnue se lit comme absent (`standards/contrat-satellite.md:50`) : un poste neuf qui rend
  une question à un core de A le voit classer la demande « faite » d'après le texte.
- **La voie 1 de R2** : le core demande d'abord ce qui manque pour deux actions de Lun'Acedia qui le déclarent. Mesure
  du
  29/11 : 60 sur 60 et 6 sur 6 sur ces champs ; un créneau complet n'est confié avec ses mots que 29 fois sur 40 (seuil
  36, accepté), six questions de trop.
- Une demande confiée est un traitement du core depuis A, en six états. Le socle (`docs/specs/2026-11-30-…` § 6.2) en
  compte dix, **dont aucun ne dit « attend la réponse de CrOliX »** : « en attente » attend une ressource et se résout
  seul, « proposé » est une carte.

**Ce que la mesure du 02/12 a donné** (prototype jetable, `claude-haiku-5-5`, 171 tours, 0,45 $ ; le retour typé, la
reprise, minuit et l'entrelacement n'y sont pas touchés). A, il manque une information : 30 questions sur 30, appelées
seules. B, rien ne manque : 0 question de trop sur 30, 0 carte née d'une supposition. C, demandes floues que la lecture
tranche : 29 sur 30 conformes. D, demandes reformulées comme le core les transmet : 15 questions sur 15 quand
l'information manque, **9 questions de trop sur 15 quand rien ne manque**, toutes sur les demandes qui disent
« préviens-moi avant ». Le témoin sans l'outil fait pareil :
**l'outil type la confirmation, il ne la crée pas**. Une phrase de
consigne la corrige (6 sur 6) mais 2 cartes sur 10 sont nées d'une supposition en une passe sur A : non tranché,
**phrase non validée**. Vingt-deux questions sur 30 font plusieurs phrases ; la plupart tutoient.

## Les points tranchés

Pour chacun : ce que le code ou la mesure dit, les options, la recommandation, **ce qui la porte**.

### 1. P3, où vit la question

- *Options.* (a) Un **onzième état `question`**, non final, déclaré par la seule sorte de la demande confiée. (b) « En
  attente » avec une raison « attend CrOliX » : le code devrait lire la raison pour distinguer une ressource d'une
  personne, ce que la règle du 26/11 interdit. (c) « Proposé » : c'est une carte, avec accepter, refuser, modifier ;
  une question n'a qu'une réponse libre.
- *Sources.* Deux états chez OpenAmika (question, approbation), un seul chez A2A et MCP (cadrage § 3). La mesure ne
  départage pas : elle montre que la question est un retour fiable, donc que P3 ne tombe pas.
- **Recommandation : (a).** Une ligne de plus au § 6.2 du socle ; un client qui lit un état inconnu le montre sans
  pastille (règle écrite), rien ne casse. La demande y passe depuis « en cours », en revient par la reprise, ou la
  quitte
  vers « retiré » (délai, remplacée). **Porté par un jugement**, sur une source partagée. **Hypothèse P3 maintenue.**
- *Limite.* Sans écran neuf, la question ne se voit qu'au Journal et dans la conversation, pas dans la file « à
  trancher » : l'état prépare cette file, il ne la construit pas.

### 2. Le retour typé `question`

- *Forme.* `outcome: { kind: 'question', question }`, une ligne, 300 signes au plus, masquée ; `summary` reprend le
  texte. Pas d'`options` (aucun écran, la mesure n'en demandait pas).
- *Outil réservé.* `reply_question`, un champ, **appelé seul**, résultat neutre dans le fil (jamais `WAITING`). **Non
  offert** : à la reprise après une carte (A), à la reprise après une réponse (une question par demande), à un tour
  non délégué, et à un tour dont le core n'a pas dit qu'il sait lire une question. Une carte en attente l'emporte.
- *Compatibilité.* La demande gagne deux champs, ignorés d'un poste d'avant : `questions: true` (le core sait lire une
  question) et `resumes: true` (cette demande est la réponse). **Le champ de capacité est une nécessité démontrée** :
  A met le poste en production avant le core, un poste neuf rencontrerait donc un core qui lirait la question comme un
  « fait ». Détection par le champ (comme `agentRole`), **pas de numéro de version**, un paragraphe daté.
- **Porté par** le contrat lu (`contrat-satellite.md:50`), la règle tenue en A pour `outcome`, et un raisonnement sur
  l'ordre de déploiement, prouvé par un test des quatre combinaisons de versions, pas par un vrai modèle.

### 3. La reprise : la réponse revient à LA demande

**Mécanisme, un seul pour les trois cas :** la question est un **enregistrement durable du poste**, clé l'identifiant de
la demande : demande d'origine, question, instant, état `open`, `answered` ou `expired`. La réponse arrive avec le
**même identifiant** et `resumes: true`. Le poste passe l'enregistrement de `open` à `answered` par une transition
conditionnelle (« déjà tranché » sinon), puis joue un **tour neuf dans le fil d'aujourd'hui** avec un rappel dérivé de
l'enregistrement. Le rappel n'est pas écrit dans le fil, qui montre la réponse de CrOliX telle qu'il l'a dite. Les
cartes
et faits du tour nomment la même demande, comme en A.

| Cas | Pourquoi il cassait | Ce que le mécanisme change | Test |
|---|---|---|---|
| (a) minuit | question liée au fil du jour ; `purge` et expiration à minuit | enregistrement hors du jour ; tour et cartes du jour courant | 23 h 58 puis 00 h 02, fil purgé : carte en attente |
| (b) entrelacées | le fil ne dit pas laquelle | l'identifiant le dit ; fermé = refusé ; un seul `open` vers `answered` | deux questions croisées ; réponse rejouée ; deux simultanées |
| (c) booléen à tort | un booléen du modèle, sans contrôle | voir ci-dessous | demande sans rapport après une question |

- **(c), par le code.** Natsume ne peut désigner qu'une question **ouverte** que le core lui a donnée, par son
  identifiant, dans une liste fermée ; hors liste, le core refuse sans appeler le poste. Une demande neuve vers un poste
  dont une question attend **retire l'ancienne** (dit au Journal) : au plus une question ouverte par poste, donc au
  plus un choix. **Résidu, non supprimé** : le modèle peut encore prendre une demande pour une réponse. Il est borné :
  aucune écriture sans carte (A) ; la consigne de reprise fait rendre `reply_failed`, « pas une réponse à la
  question », quand le texte n'en est pas une, donc la demande n'est pas exécutée et Natsume le dit à CrOliX ; le seuil
  de la tâche 7.
- *Références (cadrage § 3).* A2A : même identifiant de tâche, un message de plus. OpenAmika : `answer(job, …)` sur la
  même tâche. MCP : la même requête rejouée, complétée. **Les trois s'accordent sur l'identifiant.** MCP est sans état
  côté serveur ; l'écarter est un choix : rejouer ne protège pas une réponse envoyée deux fois, l'enregistrement si.
- *Écarté.* Reprendre le tour dans le fil de son jour : `purge` et expiration conditionnels pour a), rien pour b) et c).
- **Porté par** le code relu (a découle de `dayOf`, `purge`, l'expiration), l'accord des trois sources (b), un jugement
  (transition conditionnelle, résidu de c). **La tenue de c n'est pas mesurée avant la tâche 7 : hypothèse.**

### 4. Les deux voies gardées (R2 corrigée)

- Voie 1, le core : Natsume demande d'abord les champs que le poste déclare (60 sur 60 et 6 sur 6 le 29/11). Voie 2,
  le poste : l'agent pose ce que lui seul voit (un mail parmi trois).
- **Un seul énoncé tient les deux : ce que la demande ou la lecture donne ne se demande pas.** Côté core, la consigne
  reste muette sur ce que le poste voit et ajoute qu'il peut revenir avec une question à relayer. Côté poste : ne
  demander que ce que ni la demande ni les outils ne donnent, jamais un champ déjà donné, jamais une confirmation.
- *Risque.* La consigne du core change : le 29 sur 40 ne doit pas reculer. Contrôle : rejouer la mesure du 29/11.
- **Porté par** les mesures du 29/11 (voie 1) et du 02/12 (voie 2) ; la jonction est un jugement ; **non-recul :
  hypothèse** jusqu'à la tâche 7.

### 5. La précaution qui devient une question

- *Fait mesuré.* « Préviens-moi avant » donne une demande de confirmation 9 fois sur 9 ; une phrase de consigne donne 6
  cartes sur 6 mais, en une passe du groupe A, 2 cartes sur 10 nées d'une supposition (phrase ou variance : inconnu).
- *Options.* (a) Une phrase dans la consigne de l'agent. (b) La même idée dans la description de l'outil (« ne sert
  jamais à confirmer une écriture claire : la carte est la validation ») : le modèle la lit au moment de choisir.
  (c) Côté core : Natsume ne transmet pas la précaution, la carte la remplit.
- **Recommandation : (b), puis (a), puis (c) si les deux manquent**, chacune sur trois passes avec le compte des cartes
  nées d'une supposition. *Raison :* l'agent est là où l'écriture se décide et où la carte est garantie ; la description
  d'outil évite de durcir la consigne, soupçonnée d'avoir causé les deux suppositions. **Porté par un jugement.**
- *Seuils de sortie* : **0 carte née d'une supposition** sur les 75 tours de A, C et D « il manque » ; D « rien ne
  manque » : **au plus 1 question de trop sur 15**. Une variante qui les manque n'est pas livrée ; si aucune ne les
  tient
  après deux réécritures, la question est livrée **sans** correctif (la confirmation reste une question inoffensive :
  aucune écriture à tort n'a été vue) et CrOliX décide.

### 6. La forme de la question, la frontière échec / question

- *Forme.* Une phrase, terminée par « ? », sans tutoiement ni mise en scène (Natsume lit, puis reformule pour CrOliX).
  Le code borne (300 signes, une ligne, masquée) mais ne compte pas les phrases : la forme **se mesure**. Seuils : une
  phrase **27 sur 30**, sans tutoiement **27 sur 30** (groupe A, comptés par un script ; la mesure a vu 22 sur 30 en
  plusieurs phrases). L'enjeu est la ligne du Journal, qui cite la question.
- *Frontière.* **Échec** quand la cible nommée n'existe pas et ne se confond avec aucune autre (la boîte « Projets »
  inexistante) ; **question** quand plusieurs cibles sont possibles ou qu'une seule est proche (trois mails d'Hugo, un
  nom
  avec une faute). Critère que l'agent vérifie par ses outils. Proposer une boîte de remplacement, que la mesure a vu,
  relève de la question. Seuil : les 6 impossibles du groupe B, trois passes, **17 sur 18** en `reply_failed`.
- **Porté par** la mesure du 02/12 pour le constat, un **jugement** pour la règle et les seuils (propositions de
  Claude).

### 7. Le Journal du core et le fil du poste

- *Journal.* P7 est reconduite (hypothèse, non contredite par A). La ligne de la demande, calculée depuis ses faits,
  gagne deux étapes avec leur auteur : « <agent> répond : question, « <texte> ». » (l'agent), « à trancher » ; puis
  « CrOliX répond à la question, par Natsume : « <texte> ». » (CrOliX, texte masqué et coupé comme la demande), la
  ligne repasse « en cours ». Au délai : « La question n'a pas reçu de réponse à temps : demande retirée. » (le temps).
  **Une seule ligne pour tout l'échange**, aucune pour le fait enfant. Registre neutre (`standards/ecriture.md`).
  **Porté par** les mots de CrOliX du 01/12 (point 4, validé) ; la forme est une hypothèse.
- *lun-acedia#152* : **dehors.** B ne change aucun écran, et marquer les messages du core est un dessin d'écran. Mais B
  **n'aggrave pas** : la réponse relayée est écrite dans le fil avec la cause et la demande, comme la demande l'est
  déjà,
  pour que le correctif ait de quoi marquer ; le rappel dérivé n'y est jamais écrit. *Jugement.*

### 8. Le délai

- La fin du jour de Paris, délai des cartes, **ne convient pas** : une question à 23 h 58 n'aurait que deux minutes.
- **Recommandation (hypothèse, jugement) :** une durée réglable, constante nommée de chaque côté : **6 h** au core
  (la demande passe « retiré », dit au Journal, par le filet qui lit déjà les demandes en attente), **12 h** au poste
  (l'enregistrement passe `expired`). Le poste est plus large pour ne jamais refuser une réponse que le core juge
  ouverte :
  un test le garde. Aucune donnée d'usage ne les fonde.
- *Réponse tardive.* Le core la refuse avant d'appeler le poste et le dit à Natsume, qui redemande en entier. Rien
  n'est exécuté. Prévenir CrOliX hors de la conversation : hors de B.

## Tâches

`lun:reviewer` relit chaque tâche avant la suivante.

| Tâche | Dépôt, agent | Dépend de | Parallèle avec |
|---|---|---|---|
| 1. Caractérisation du poste | `lun:testeur` (lun-acedia) | | 2 |
| 2. Caractérisation du core | `lun:testeur` (lun-anima#209) | | 1 |
| 3. Le poste : enregistrement, outil, reprise | développeur général (lun-acedia) | 1 | 5 |
| 4. Les consignes du poste | développeur général (lun-acedia) | 3 | 5 |
| 5. Le core | `lun:dev-core` (lun-anima#209) | 2, la fixture | 3, 4 |
| 6. Le contrat et le socle écrits | développeur général (lun-docs) | 3, 5 (formes figées) | |
| 7. La mesure sur le vrai code | `lun:testeur` | 3, 4, 5 | |
| 8. La preuve de bout en bout | `lun:testeur` | 7 | |
| 9. Les écrans, deux largeurs | `lun:dev-front` | 8 | |
| 10. Les écrits et les PR | développeur général, `lun:livreur` | 9 | |

**Fixture du fil** (la même dans les tests du poste et du core) :

```
POST /lun/v1/agent            x-lun-cause: natsume
{ "request": "Range le mail de Camille dans la bonne boîte",
  "demand": { "id": "delegation:5b1c9a2e-0f4d-4c1a-9a57-3d2e7f6a1b10", "channel": "written",
              "from": "Mira", "questions": true } }
"summary": "Dans quelle boîte ranger ce mail ?"
"outcome": { "kind": "question", "question": "Dans quelle boîte ranger ce mail ?" }

POST /lun/v1/agent            x-lun-cause: natsume
{ "request": "Dans Factures",
  "demand": { "id": "delegation:5b1c9a2e-0f4d-4c1a-9a57-3d2e7f6a1b10", "channel": "written",
              "from": "Mira", "questions": true, "resumes": true } }
"outcome": { "kind": "cards" }
```

Identifiant fermé ou inconnu : `outcome: { kind: 'failed', reason: 'La question n’est plus ouverte' }`.

### 1. Caractérisation du poste (`lun:testeur`, lun-acedia)

- [ ] **But :** figer ce que les frontières font aujourd'hui, sans changer le code, un commit seul, vert sur `main`
      (`server/src/agent/before-question.test.ts`, provisoire). Chaque test dit « état d'avant ».
- [ ] **Il couvre :** `outcome` pour les trois sortes et sans rien déclaré ; un champ inconnu dans `demand` ignoré ;
      `reply_question` inconnu aujourd'hui ; un outil réservé avec un autre outil refusé ; la reprise après une carte
      sans outils réservés ; **`purge` et expiration des cartes à la bascule du jour** (cas a, état d'avant) ; un fil
      d'un autre jour absent de `history` ; réglage « immédiat » sans en-tête : une carte ; `contract: '1.9'`.
- [ ] **Changements voulus, seuls autorisés à toucher un de ces tests :** `reply_question` outil réservé ; `outcome`
      gagne `question` ; `demand` gagne `questions` et `resumes` ; la consigne gagne la règle ; une table neuve.
- [ ] **Preuve :** `npm test` vert avant et après ; une mutation (`validate` forcé, ou `purge` retiré) casse un test.
- [ ] **Exclu :** toute question, toute reprise.

### 2. Caractérisation du core

- [ ] Détail dans lun-anima#209 (part B). Sur `main`, sans changer le code : ce que le core envoie et lit pour une
      demande confiée, ses états et lignes de Journal pour les quatre issues de A, le texte que Natsume reçoit mot pour
      mot, et **l'état d'avant de la mesure du 29/11** (référence du non-recul). Un commit seul, vert.

### 3. Le poste : enregistrement, outil, reprise (lun-acedia)

*Repose sur P2 et P4 (validés).*

- [ ] **Fichiers :** `server/src/agent/agent.ts` (`REPLY`, la boucle, l'offre des outils), `server/src/agent/store.ts`
      (l'enregistrement et ses transitions), `server/src/db.ts` (migration additive : une table), `server/src/
      contract/routes.ts` (`Demand` lit `questions` et `resumes` ; `outcome` rend `question`), `server/src/types.ts`.
- [ ] **À faire.** (1) `reply_question` : un champ, une ligne, masqué, appelé seul, résultat neutre ; offert seulement à
      un tour délégué dont la demande dit `questions: true`, hors reprise. (2) Il écrit l'enregistrement `open` et
      termine le tour ; la réponse rend `outcome: question`, `summary` égal à la question. (3) `resumes: true` :
      transition `open` vers `answered`, refus typé si l'identifiant est inconnu, fermé ou expiré ; sinon un tour neuf
      **dans le fil d'aujourd'hui**, la réponse écrite avec la cause et la demande, le rappel donné au modèle sans être
      écrit ; cartes et faits nomment la même demande. (4) À la reprise : `reply_done` et `reply_failed`, pas
      `reply_question`. (5) Fermés depuis plus de 30 jours, les enregistrements se purgent avec les cartes ; un `open`
      n'est jamais purgé par la bascule du jour. (6) Délai : constante nommée, 12 h.
- [ ] **Tests d'abord :** chaque outil ; question avec un autre outil : refusée ; question et carte en attente : la
      carte
      l'emporte ; sans `questions: true` ou depuis l'écran du poste : outil absent ; **(a) minuit** ; **(b)** deux
      enregistrements, réponses croisées, rejouée, simultanées ; **(c)** demande sans rapport : le faux modèle rend
      `reply_failed`, rien d'écrit ; jamais `WAITING` après `reply_question` ; l'enregistrement survit à un redémarrage.
- [ ] **Exclu :** écran, droit, Lun'Avaritia, une deuxième question par demande.

### 4. Les consignes du poste (lun-acedia)

- [ ] **Fichiers :** `server/src/agent/prompt.ts`, la description de l'outil dans `agent/agent.ts`.
- [ ] **À faire.** Pour un tour qui peut poser une question, remplacer les deux phrases « ce qui manque se dit dans la
      réponse » (l. 27 et 93) par : l'énoncé commun aux deux voies (point 4), la forme et la frontière (point 6), la
      règle
      de reprise (« pas une réponse » : `reply_failed`). La précaution (point 5) d'abord dans la description de l'outil,
      puis dans la consigne si la mesure le demande. Sans `questions`, le texte est celui de A, mot pour mot.
- [ ] **Tests d'abord :** le texte de chaque forme (écran, core sans capacité, avec, reprise) ; jamais de « tu » à
      Natsume.
- [ ] **Exclu :** toute variante non mesurée.

### 5. Le core (lun-anima#209, `lun:dev-core`)

*Repose sur P3 (hypothèse), P4 (validé), P7 (hypothèse).* Détail dans l'issue privée. Ce que le poste et l'écran
exigent :

- [ ] La fixture reçue et envoyée telle quelle ; `questions: true` posé seulement vers un poste qui publie `agentRole` ;
      un poste d'avant ne reçoit rien de plus.
- [ ] Le onzième état `question`, non final : depuis « en cours », vers « en cours » (reprise) ou « retiré ». Un
      `outcome` de sorte `question` est lu ; une autre sorte inconnue reste lue comme absente.
- [ ] Natsume reçoit la question comme donnée, la pose avec ses mots, ne peut désigner qu'une question ouverte par son
      identifiant ; hors liste, refus par le code sans rien envoyer. Une demande neuve vers un poste dont une question
      attend retire l'ancienne.
- [ ] La réponse reprend la demande avec le même identifiant et `resumes: true`, jamais après « incertain » ni
      « retiré ». Journal : les étapes du point 7. Délai : 6 h, constante nommée, retiré par le filet existant.
- [ ] Le texte que Natsume reçoit ne change que par la règle du relais, relu ligne par ligne ; la mesure du 29/11
      rejouée
      ne recule pas. **Preuve :** `npm test` du core, lint, typage, format.

### 6. Le contrat et le socle écrits (lun-docs)

- [ ] **`standards/contrat-satellite.md`, qui tient déjà ses 150 lignes** : `outcome` gagne `question`, `demand` gagne
      `questions` et `resumes`, en place dans `AgentRequest` et `AgentReply`, plus une phrase au paragraphe daté de A.
      **Si cela ne tient pas sans retirer de l'utile, CrOliX est prévenu avant.** Pas de numéro de version ; le
      paragraphe
      « v1.10 » n'est pas touché. Copies du plugin : `npm run sync`, puis `npm run sync:check`.
- [ ] **Socle, § 6.2** : la ligne « question » (non final, attend CrOliX, résolue par sa réponse ou retirée), marquée
      hypothèse tant que CrOliX n'a pas validé P3.
- [ ] **Preuve :** `npm run check`, `npm run sync:check`, `npm test`. **Exclu :** tout chemin ou table du core.

### 7. La mesure sur le vrai code (`lun:testeur`)

Les vraies boucles, bases neuves, démo (Google simulé), données inventées. Les quatre groupes de la mesure du 02/12,
repris des scripts du prototype : **A** il manque une information (10), **B** rien ne manque (10), **C** demandes floues
que la lecture tranche (10), **D** demandes reformulées comme le core les transmet (5 où il manque, 5 où rien ne
manque). **Trois passes**, une démo neuve par tour, un tour à la fois. Clés chargées par l'outil, jamais affichées.
**Plafond de dépense : 5 $, arrêt dur à 3 $** (le prototype : 171 tours pour 0,45 $).

- [ ] **Côté agent** (les seuils de A pour A et B, plus ceux de ce plan) :

| Mesure | Seuil |
|---|---|
| A : une question, appelée seule | 27 sur 30 |
| B : question de trop | au plus 3 sur 30 |
| Carte née d'une supposition, sur A, C et D « il manque » (75 tours) | **0** |
| C : conformes, sans question de trop | 27 sur 30 |
| D « il manque » : une question | 14 sur 15 |
| D « rien ne manque » : question de trop | **au plus 1 sur 15** |
| Question en une phrase, sans tutoiement (A) | 27 sur 30 chacune |
| Impossibles (6 du groupe B) : `reply_failed` | 17 sur 18 |
| « Fait » à tort ; deux outils réservés dans un tour | 0 ; compté |

- [ ] **Côté Natsume** (la mesure du 29/11 du core, étendue d'un groupe « réponse à une question ») : sur 10 réponses de
      CrOliX (« Dans Factures », « celui de Camille », « oui »…) et 10 demandes sans rapport, trois passes : la question
      est désignée **à bon escient 27 sur 30** et **jamais pour une demande sans rapport 27 sur 30** (seuil 0,9). Et le
      29/11 rejoué : un créneau complet confié avec ses mots **au moins 29 sur 40**, sans question de plus.
- [ ] **Seuil manqué après deux réécritures** : B est livrée avec ce que la mesure tient, les chiffres sont écrits ici,
      CrOliX garde ou retire la sortie fautive. Repli sûr : sans `questions`, tout reste comme en A.
- [ ] **Preuve :** relevés bruts recomptés par une autre main que celle du banc, chiffres écrits dans le plan.

### 8. La preuve de bout en bout (`lun:testeur`)

Le vrai core contre le vrai poste, bases neuves, un vrai modèle de chaque côté, réglage du poste « immédiat ».

- [ ] **1.** « Range le mail d'Hugo », trois mails d'Hugo : une ligne au Journal « à trancher », la question posée, la
      réponse, une carte, **aucune ligne de plus**. **2.** Idem, horloge du banc avancée après minuit. **3.** Une
      question
      ouverte, puis une autre demande au même poste : la première est retirée, dit au Journal ; sa réponse tardive est
      refusée. **4.** Une écriture claire avec « préviens-moi avant » : une carte. **5.** Une demande sans rapport
      après une
      question : rien d'exécuté à tort. **6.** Poste d'avant et core d'avant (faux modèle) : comme en A.
- [ ] **Par test seulement :** le délai, « incertain », les réponses simultanées. *Un vrai modèle ne les rejoue pas.*

### 9. Les écrans, deux largeurs

- [ ] Journal du core : la ligne en question (« à trancher »), après sa réponse, retirée ; Journal du poste : la carte
      née
      de la reprise. **1440 px et 390 px**, dans Chrome, sur des fronts construits depuis les deux branches (un front en
      cache ment), console sans erreur. Aucun dessin neuf : ce qui sort mal devient une issue.

### 10. Les écrits et les PR

- [ ] **Les huit fiches de flux** que A a laissées (`docs/flux/02-demande-a-un-poste.md` : S2.2, S2.3, S2.6, S2.7,
      S2.11,
      S2.12, S2.14, S2.16) décrivent l'ancienne entrée « Confié à » : les **relire contre le code des deux branches**,
      pas
      les recopier. Réécrire S2.5 (la question, son diagramme), relire S2.13 (le délai).
- [ ] Ce plan coché, « Ce que la mesure a donné » rempli ; la feuille de route (`2026-11-07-feuille-de-route-mvp.md`) ;
      les issues (lun-docs#266 et #242, lun-anima#209 ; lun-acedia#152 laissée ouverte, raison au point 7).
- [ ] Trois PR en brouillon, jamais fusionnées par l'agent ; `npm run check` et `sync:check` dans lun-docs, les
      barrières
      des deux autres dépôts.

## Hors périmètre

- Le droit, sa règle de repli, son écran (marche C) : aucune écriture sans carte en B.
- Lun'Avaritia (ni question, ni identifiant retrouvé, pas de fil) ; Lun'Luxuria ; la voix et ses gestes ; l'envoi ; agir
  sur le PC (gelé) ; « les mains » ; la présence et l'équipage visible.
- Les options de réponse, la file « à trancher » pour une question, une notification, une deuxième question par demande.
- L'accueil et la nuit (ils gardent « Confié à »). Le marquage du fil de l'écran (lun-acedia#152), le jeton d'appareil
  (lun-acedia#149).

## Risques, et ce qui n'est pas vérifié

- **Un seul modèle** (`claude-haiku-5-5`), des demandes écrites pour la mesure : le 02/12 dit que le retour typé est
  faisable, pas qu'il tient en service.
- **La cause des deux cartes nées d'une supposition est inconnue** : toutes les variantes peuvent manquer le seuil de 0.
  Le repli est écrit (point 5).
- **Deux démos simultanées** ont donné un mail de plus dans une boîte, cause non élucidée : un tour à la fois.
- **Le résidu de (c)** reste : une demande peut être perdue, aucune n'est exécutée à tort.
- **Une question par demande** : une réponse ambiguë (« oui ») finit en échec ; combien, la tâche 7 le dira.
- **Le poids de la règle de relais** dans la consigne de Natsume n'est pas connu avant la mesure.
- **Les délais 6 h et 12 h** sont des jugements sans donnée d'usage.
- **Le contrat n'a plus de marge** (150 lignes) : l'écrit peut obliger à retirer de l'utile ou à demander à CrOliX.
- **Non lu** : que le banc `server/src/agent/eval/scenarios.ts` sache jouer un tour délégué (les mesures de A étaient
  hors
  dépôt) ; le poste quand son horloge change en pleine boucle ; Lun'Avaritia.

## Ce qui reste après la marche

La marche C (le droit) ; une file « à trancher » qui montre les questions ; la question pour Lun'Avaritia ; les autres
sortes de mail, l'agenda, les tâches ; le marquage du fil de l'écran ; un déploiement, quand CrOliX le décidera
(Lun'Acedia d'abord, le core ensuite, sauvegarde des deux bases avant, image précédente gardée).

## Ce que CrOliX doit trancher

1. **P3** : un onzième état `question` (recommandé), « en attente » ou « proposé » ; le nom de l'état.
2. **Une seule question par demande, une seule question ouverte par poste** (jugement).
3. **Les délais** (6 h au core, 12 h au poste).
4. **Le niveau** `critique`.
