# Le core, centre de commande, marche B : la question de l'agent et la reprise. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266. **Cadrage :** `docs/specs/2026-12-01-core-centre-de-commande.md` (§ 5.1 P2,
> P3, P4, § 5.2 R2, § 6). **Marche précédente :** `docs/plans/2026-12-01-core-centre-de-commande-premiere-marche.md`
> (A, fusionnée le 01/12, pas déployée). **Part du core :** Lun'Anima, issue privée lun-anima#209 (le plan public ne
> décrit rien de l'intérieur du core : il dit ce que le core doit tenir, au contrat).
>
> **Niveau :** `niveau:critique`, confirmé par CrOliX le 02/12 : le contrat, le core et l'agent d'un poste changent
> ensemble.
>
> **État :** deuxième version du 02/12, après le contradicteur (« à amender », douze objections, section plus bas).
> **Validé par CrOliX le 02/12** (« je valide »), avec les quatre recommandations de la fin du plan. PR du plan :
> Lun-Ecosystem/lun-docs#269. La mesure de la question (première tâche de B dans le plan de A) est faite. Ce qui n'a
> ni fait mesuré ni source lue reste écrit **hypothèse** jusqu'à sa preuve.

**But de la marche B.** Quand une information manque et que seul le poste peut le voir, l'agent d'Acedia le dit par un
retour typé, la question. Le core la lit, Natsume la pose à CrOliX, et la réponse revient à **la même demande** : après
minuit, avec deux questions ouvertes, même si le modèle de Natsume se trompe. Le Journal du core garde une seule ligne
pour tout l'échange, avec l'auteur de chaque étape.

**Ce que B ne change pas.** `POST /lun/v1/agent` garde `validate` forcé : toute écriture demandée par le core est une
carte (A). Aucun droit (marche C). Une question ne lève aucune carte.

## Le besoin, dans ses mots

Repris du cadrage. « Natsume demande à l'agent d'Acedia de trier le mail », puis l'agent dit que c'est fait, « ou qu'il
manque des informations » (01/12). CrOliX valide d'un bloc ce qui repose sur des faits testés ou des sources confrontées
(01/12) : chaque point ci-dessous dit donc **ce qui porte sa recommandation**.

## Critères de fin

Ceux de B sont le retour typé et la reprise, avec leurs mesures. La précaution (« préviens-moi avant ») et la forme de
la question **ne sont pas des critères** : voir la tâche 8, un essai borné. Chacun dit comment il sera prouvé : par test
(faux modèle) ou de bout en bout (vrais serveurs, vrai modèle, bases neuves, données inventées).

- [x] **Frontières figées avant toute réécriture** (tâches 1 et 2) : commits seuls, verts sur `main`. *Test.*
- [x] **Le retour `question` est au contrat** : `outcome: { kind: 'question', question }`, `summary` reprend le texte.
      Un core d'avant le lit comme un texte ; un poste d'avant n'en rend pas. Version inchangée (`'1.9'`). *Test des
      quatre combinaisons de versions.*
- [x] **Le poste n'offre l'outil que si le core sait le lire ET que la demande a un identifiant lisible.** Le core ne
      pose `questions: true` que s'il a écrit la demande avec un identifiant ; sans identifiant, pas d'outil, l'agent
      dit ce qui manque en texte, comme en A. *Test, des deux côtés.*
- [x] **La question est un enregistrement du poste**, pas une place dans le fil du jour. *Test.*
- [x] **Le core garde la suite d'une demande après sa question.** Question, puis reprise, puis carte, puis carte
      décidée : la demande finit « faite », **une seule ligne** au Journal. Question, puis échec ou fait : de même. Une
      question sans réponse au délai : la demande se retire, dit au Journal, et la réponse tardive est refusée par le
      core sans appeler le poste. *Test ; de bout en bout pour la première suite.*
- [x] **(a) Minuit** : question à 23 h 58 (Paris), réponse à 00 h 02, fil de la veille purgé : la demande reprend, sa
      carte n'expire pas à sa naissance. Deux tours de part et d'autre de minuit ne se mêlent pas. Un tour qui finit
      après minuit garde son résumé, ses cartes et sa question. *Test à horloge simulée ; de bout en bout par l'horloge
      du banc.*
- [x] **(b) Plusieurs questions ouvertes** : la réponse porte l'identifiant ; le core ne relaie une réponse que vers une
      question qu'il a lui-même transmise et qui est ouverte ; un identifiant fermé ou déjà répondu est refusé sans rien
      exécuter ; deux réponses simultanées n'en font qu'une. Seul le délai retire une question. *Test.*
- [x] **(c) Une réponse mal aiguillée n'exécute rien de plus qu'une carte** : branche (i) et branche (ii) du point 3,
      toutes deux testées et mesurées. *Test ; seuils de la tâche 7.*
- [x] **Une question par demande** : à la reprise l'outil n'est plus offert ; une réponse insuffisante finit en échec
      avec sa raison. *Test.*
- [x] **De bout en bout, la question est bien posée à CrOliX** dans la réponse de Natsume, et la réponse de CrOliX
      revient à la bonne question. *Vu au scénario 1, mesuré côté Natsume (tâche 7).*
- [x] **Les barrières.** lun-acedia et lun-anima : `npm run lint`, `typecheck`, `format:check`, `npm test`. lun-docs :
      `npm run check`, `npm run sync:check`.
- [x] **Les écrits** (tâche 10) : contrat, huit fiches de flux, feuille de route, issues.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/core-centre-de-commande-marche-b` | lun-docs#266 : plan, contrat, fiches | critique |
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
  (`agent/prompt.ts:93`), et sans mail désigné « se dit dans la réponse » (l. 27).
- **Le fil est celui du jour de Paris** : `dayOf` (`agent/store.ts:12`), `history` ne lit qu'un jour
  (`agent/agent.ts:294`). `purge` supprime les messages des jours passés (`agent/store.ts:181-186`) ; la carte d'un jour
  passé expire (`agent/agent.ts:226-231`). Une question à 23 h 58 vit dans un fil que minuit efface.
- **Deux défauts de minuit, relus.** La file des tours a pour clé le jour (`serial(day)`, `agent/agent.ts:340`) : deux
  tours de part et d'autre de minuit ne se sérialisent pas. Et la route relit `dayOf(clock())` **après** le tour
  (`contract/routes.ts:440`) alors que `ask` a pris le jour au début (`agent/agent.ts:367`) : un tour qui finit après
  minuit perd son résumé et ses cartes, donc sa question.
- **La reprise n'existe que pour une carte** : `resume` (`agent/agent.ts:380`) retrouve le tour par la carte décidée. La
  réponse de CrOliX part comme une demande neuve ; l'agent retrouve sa question par le contexte du jour, au hasard.
- **La demande porte déjà son identifiant**, son canal et le nom de qui demande (`contract/routes.ts:22-40`, champs
  inconnus ignorés) ; rien ne retrouve un tour **par** cet identifiant (la carte le porte, pas le message).

**Au core** (observable ; détail dans lun-anima#209).

- Natsume confie une demande à un poste, sans moyen de dire « ceci répond à cette question ». **La reprise n'existe
  pas** : le booléen que le plan A citait comme risque était une proposition, jamais codée.
- Le core ne retient **qu'une réponse du poste par demande** : une question en serait une, et la suite (cartes, fait,
  échec) serait ignorée. Il ne retire pas non plus une demande qui a déjà répondu. **Sans changement dans le core, une
  question ne se reprend pas**, et « retirée au délai » est faux : c'est le premier objet de la part du core.
- Un `outcome` de sorte inconnue se lit comme absent (`standards/contrat-satellite.md:50`) : un poste neuf qui rend une
  question à un core de A le voit classer la demande « faite » d'après le texte.
- **La voie 1 de R2** : le core demande d'abord ce qui manque pour deux actions de Lun'Acedia qui le déclarent. Chiffres
  du 29/11, écrits au cadrage § 5.2 (R2) : 60 sur 60 et 6 sur 6 sur ces champs ; un créneau complet n'est confié avec
  ses mots que 29 fois sur 40 (seuil 36, accepté), avec six questions de trop. Non relus depuis.
- Au Journal, « à trancher » est calculé depuis les faits de la demande (une carte en attente), pas depuis son état.
  **Cette pastille ne couvre pas une question** : elle est à étendre. Le socle compte dix états dont aucun ne dit
  « attend la réponse de CrOliX » (§ 6.2 : « en attente » attend une ressource, « proposé » est une carte).

**Ce que la mesure du 02/12 a donné** (prototype jetable, `claude-haiku-5-5`, 171 tours, 0,45 $ ; le retour typé, la
reprise, minuit et l'entrelacement n'y sont pas touchés). A, il manque une information : 30 questions sur 30, appelées
seules. B, rien ne manque : 0 question de trop sur 30, 0 carte née d'une supposition. C, demandes floues que la lecture
tranche : 29 sur 30 conformes. D, demandes reformulées comme le core les transmet : 15 questions sur 15 quand
l'information manque, **9 questions de trop sur 15 quand rien ne manque**, toutes sur les demandes qui disent
« préviens-moi avant ». Le témoin sans l'outil fait pareil : **l'outil type la confirmation, il ne la crée pas**. Une
phrase de consigne la corrige (6 sur 6) mais 2 cartes sur 10 sont nées d'une supposition en une passe sur A : non
tranché, **phrase non validée**. Vingt-deux questions sur 30 font plusieurs phrases, **et nomment les candidats** (« le
mail du 3 ou celui du 5 ? ») ; la plupart tutoient.

## Les points tranchés

Pour chacun : ce que le code ou la mesure dit, les options, la recommandation, **ce qui la porte**.

### 1. P3, où vit la question : un fait typé, sans état neuf

- *Options.* (a) **Un état existant, « en cours », avec un fait typé** : la demande reste en cours, la question est un
  fait de la demande, d'une sorte que le code lit, pas une raison en texte. C'est l'option que le plan A nommait (« un état
  existant avec une raison »), précisée : la raison est un fait que le code lit, pas un texte. (b) Un onzième état
  `question`. (c) « Proposé » : c'est une carte (accepter, refuser, modifier) ; une question n'a qu'une réponse libre.
- **Recommandation : (a).** *Ce qui la porte : le code relu.* « À trancher » vient déjà des faits de la demande, pas de
  son état : une question s'y calcule de même, sans rien d'autre. Un état neuf toucherait la liste des états finaux, les
  lecteurs d'état, l'accueil, la nuit, le bilan et le socle, pour une valeur que les faits portent déjà. Le socle § 6.2
  n'est donc **pas touché**. Les sources sont partagées (deux états chez OpenAmika, un seul chez A2A et MCP) : elles ne
  départagent pas. **Reste une décision de CrOliX**, présentée avec ce fondement.
- *Coût de (a), honnêtement :* la pastille « à trancher » se calcule à étendre à la question ; sans écran neuf, la
  question ne se voit qu'au Journal et dans la conversation, pas dans une file « à trancher ».

### 2. Le retour typé `question`

- *Forme.* `outcome: { kind: 'question', question }`, une ligne, **500 signes au plus** (la mesure en a vu plus de 250),
  masquée ; `summary` reprend le texte. Pas d'`options`.
- *Outil réservé.* `reply_question`, un champ, **appelé seul**, résultat neutre dans le fil (jamais `WAITING`). **Non
  offert** : à la reprise après une carte (A), à la reprise après une réponse (une question par demande), à un tour non
  délégué, à un tour dont le core n'a pas dit qu'il sait lire une question, **et à un tour sans identifiant de demande
  lisible**. Une carte en attente l'emporte.
- *Compatibilité.* La demande gagne deux champs, ignorés d'un poste d'avant : `questions: true` (le core sait lire une
  question, et la demande a son identifiant) et `resumes: true` (cette demande est la réponse). **Le champ de capacité
  est une nécessité démontrée** : A met le poste en production avant le core, un poste neuf rencontrerait donc un core
  qui lirait la question comme un « fait ». Détection par le champ (comme `agentRole`), **pas de numéro de version**. Le
  core peut manquer d'identifiant (l'écriture de la demande est au mieux) : alors pas de `questions`.
- **Porté par** le contrat lu (`contrat-satellite.md:50`), la règle tenue en A pour `outcome`, un raisonnement sur
  l'ordre de déploiement, prouvé par un test des quatre combinaisons de versions, pas par un vrai modèle.

### 3. La reprise : la réponse revient à LA demande

**Mécanisme, un seul pour les trois cas :** la question est un **enregistrement durable du poste**, clé l'identifiant de
la demande : **la demande d'origine, la question telle que posée**, l'instant, un état `open` ou `answered`. La réponse
arrive avec le **même identifiant** et `resumes: true`. Le poste passe l'enregistrement de `open` à `answered` par une
transition conditionnelle, puis joue un **tour neuf dans le fil d'aujourd'hui**.

**Le rappel de reprise** est dérivé de l'enregistrement et donné au modèle, jamais écrit dans le fil : la demande
d'origine, la question, la réponse de CrOliX. **La question nomme les candidats** quand il y en a (la mesure l'a vu) :
c'est ce qui permet de lire une réponse « le deuxième » contre la question. Une règle « une seule phrase » casserait
cela : elle est **abandonnée** ; la borne est la longueur.

| Cas | Pourquoi il cassait | Ce que le mécanisme change | Test |
|---|---|---|---|
| (a) minuit | question liée au fil du jour ; `purge` et expiration à minuit | enregistrement hors du jour ; tour du jour pris au début | 23 h 58 puis 00 h 02, fil purgé : carte en attente |
| (b) plusieurs questions | le fil ne dit pas laquelle | l'identifiant le dit ; fermé = refusé ; un seul `open` vers `answered` | deux questions croisées ; rejouée ; simultanées |
| (c) réponse mal aiguillée | un booléen du modèle, sans contrôle | deux branches, ci-dessous | voir ci-dessous |

- **Correctifs de minuit, dans B** (B s'appuie dessus) : une seule file pour les tours de l'agent, plus une par jour ;
  le jour d'un tour est celui pris à son début, rendu par `ask`, et la route le relit de là. Tests d'horloge.
- **(c) a deux branches, non bornées par un taux.** **(i)** Une vraie réponse non reconnue par Natsume part comme une
  demande neuve : la demande d'origine n'est pas détruite, **elle attend jusqu'au délai** (rien n'est retiré à
  l'ouverture d'une autre demande). **(ii)** Une demande neuve prise pour une réponse arrive au poste comme un
  complément à la demande d'origine. Garde-fous : le core ne relaie une réponse que vers une question ouverte qu'il a
  lui-même transmise, désignée par son identifiant ; aucune écriture sans carte (A) ; la consigne de reprise fait rendre
  `reply_failed`, « pas une réponse à la question », quand le texte n'en est pas une. **Ces gardes réduisent le risque
  sans le supprimer**, c'est pourquoi la tâche 7 mesure la branche (ii) au poste (seuil 0 carte) et la branche (i) chez
  Natsume.
- *Références (cadrage § 3).* A2A : même identifiant de tâche, un message de plus. OpenAmika : `answer(job, …)` sur la
  même tâche. MCP : la même requête rejouée, complétée. **Les trois s'accordent sur l'identifiant.** MCP est sans état
  côté serveur ; l'écarter est un choix : rejouer ne protège pas une réponse envoyée deux fois.
- **Porté par** le code relu (a découle de `dayOf`, `purge`, `serial`, de la route), l'accord des trois sources (b), un
  jugement (transition conditionnelle, forme des gardes). **La tenue de (c) n'est pas mesurée avant la tâche 7 :
  hypothèse.**

### 4. Ne rien retirer

Une demande neuve vers un poste dont une question attend **ne retire pas** l'ancienne, et plusieurs questions peuvent
être ouvertes. **Seul le délai retire.** *Raison :* retirer détruisait la demande d'origine dans la branche (i). Le coût
est une mesure de plus côté Natsume : désigner la bonne question parmi deux ouvertes. **Porté par un jugement** ; non
mesuré avant la tâche 7.

### 5. Les deux voies gardées (R2 corrigée)

- Voie 1, le core : Natsume demande d'abord les champs que le poste déclare. Voie 2, le poste : l'agent pose ce que lui
  seul voit (un mail parmi trois).
- **Un seul énoncé tient les deux : ce que la demande ou la lecture donne ne se demande pas.** Côté core, la consigne
  reste muette sur ce que le poste voit et dit qu'il peut revenir avec une question à relayer. Côté poste : ne demander
  que ce que ni la demande ni les outils ne donnent, jamais un champ déjà donné.
- *Risque.* La consigne du core change : le 29 sur 40 (cadrage § 5.2) ne doit pas reculer. Contrôle : le rejouer.
- **Porté par** les mesures du 29/11 (voie 1, chiffres non relus ici) et du 02/12 (voie 2) ; la jonction est un jugement
  ; **non-recul : hypothèse** jusqu'à la tâche 7.

### 6. La forme de la question, la frontière échec / question

- *Forme.* Une ligne, 500 signes au plus, masquée, **sans tutoiement** (27 sur 30, seuil gardé : la mesure a vu la
  plupart tutoyer). La longueur n'est pas une règle de phrases (point 3).
- *Frontière.* **Échec** quand la cible nommée n'existe pas et ne se confond avec aucune autre (la boîte « Projets »
  inexistante) ; **question** quand plusieurs cibles sont possibles ou qu'une seule est proche (trois mails d'Hugo, un
  nom avec une faute). Critère que l'agent vérifie par ses outils. Seuil : 6 demandes impossibles, trois passes, soit 18
  tours (6 demandes, pas 18 cas) : **17 sur 18** en `reply_failed`.
- **Porté par** la mesure du 02/12 pour le constat, un **jugement** pour la règle et les seuils.

### 7. Le Journal du core et le fil du poste

- *Journal.* P7 est reconduite (hypothèse, non contredite par A). La ligne de la demande, calculée depuis ses faits,
  gagne deux étapes avec leur auteur : « <agent> répond : question, « <texte> ». » (l'agent), « à trancher » ; puis
  « CrOliX répond à la question, par Natsume : « <texte> ». » (CrOliX, masqué et coupé comme la demande), la ligne
  repasse « en cours ». Au délai : « La question n'a pas reçu de réponse à temps : demande retirée. » (le temps). **Une
  seule ligne pour tout l'échange**, aucune pour le fait enfant. Registre neutre (`standards/ecriture.md`). **Porté
  par** les mots de CrOliX du 01/12 (point 4, validé) ; la forme est une hypothèse.
- *lun-acedia#152* : **dehors.** B ne change aucun écran, et marquer les messages du core est un dessin d'écran. Mais B
  **n'aggrave pas** : la réponse relayée est écrite dans le fil avec la cause et la demande, comme la demande l'est
  déjà, pour que le correctif ait de quoi marquer ; le rappel dérivé n'y est jamais écrit. *Jugement.*

### 8. Le délai

- La fin du jour de Paris, délai des cartes, **ne convient pas** : une question à 23 h 58 n'aurait que deux minutes.
- **Une seule durée : 12 h**, constante nommée, **tenue par le core seul** : lui seul retire la demande ; le poste n'a
  pas de minuterie, il garde la question ouverte jusqu'à sa réponse (et la purge avec ses fermés, 30 jours). *Pourquoi
  12 h :* elle passe la nuit d'une question du soir, dépasse une soirée, reste dans le jour suivant ; une seule valeur
  évite deux horloges qui se contredisent. **Hypothèse, jugement**, sans donnée d'usage ; réglable.
- *Réponse tardive.* Le core la refuse avant d'appeler le poste et le dit à Natsume, qui redemande en entier. Rien n'est
  exécuté. Prévenir CrOliX hors de la conversation : hors de B.

## Tâches

`lun:reviewer` relit chaque tâche avant la suivante. **La consigne s'écrit à la tâche 4 ; la tâche 7 peut la faire
réécrire deux fois au plus**, puis ce qui est mesuré est livré tel quel.

| Tâche | Dépôt, agent | Dépend de | Parallèle avec |
|---|---|---|---|
| 1. Caractérisation du poste | `lun:testeur` (lun-acedia) | | 2 |
| 2. Caractérisation du core | `lun:testeur` (lun-anima#209) | | 1 |
| 3. Le poste : enregistrement, outil, reprise, minuit | développeur général (lun-acedia) | 1 | 5 |
| 4. Les consignes du poste | développeur général (lun-acedia) | 3 | 5 |
| 5. Le core | `lun:dev-core` (lun-anima#209) | 2, la fixture | 3, 4 |
| 6. Le contrat écrit | développeur général (lun-docs) | 3, 5 (formes figées) | |
| 7. La mesure sur le vrai code | `lun:testeur` | 3, 4, 5 | |
| 8. L'essai de la précaution | `lun:testeur` | 7 | |
| 9. La preuve de bout en bout et les écrans | `lun:testeur`, `lun:dev-front` | 7 | 8 |
| 10. Les écrits et les PR | développeur général, `lun:livreur` | 8, 9 | |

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

- [x] **But :** figer ce que les frontières font aujourd'hui, sans changer le code, un commit seul, vert sur `main`
      (`server/src/agent/before-question.test.ts`, provisoire). Chaque test dit « état d'avant ».
- [x] **Il couvre :** `outcome` pour les trois sortes et sans rien déclarer ; un champ inconnu dans `demand` ignoré ;
      `reply_question` inconnu aujourd'hui ; un outil réservé avec un autre outil refusé ; la reprise après une carte
      sans outils réservés ; **`purge` et expiration des cartes à la bascule du jour** ; **la file par jour** et le
      **jour relu après le tour** (états d'avant des deux défauts) ; réglage « immédiat » : une carte ; `'1.9'`.
- [x] **Changements voulus, seuls autorisés à toucher un de ces tests :** `reply_question` outil réservé ; `outcome`
      gagne `question` ; `demand` gagne `questions` et `resumes` ; la consigne gagne la règle ; une table neuve ; la
      file unique et le jour du tour.
- [x] **Preuve :** `npm test` vert avant et après ; une mutation (`validate` forcé, ou `purge` retiré) casse un test.

### 2. Caractérisation du core

- [x] Détail dans lun-anima#209 (part B). Sur `main`, sans changer le code : ce que le core envoie et lit pour une
      demande confiée, ses états et lignes de Journal pour les quatre issues de A, **ce qu'il fait d'une deuxième
      réponse du poste à la même demande**, le texte que Natsume reçoit mot pour mot, et l'état d'avant de la mesure du
      29/11 (référence du non-recul). Un commit seul, vert.

### 3. Le poste : enregistrement, outil, reprise, minuit (lun-acedia)

*Repose sur P2 et P4 (validés).*

- [x] **Fichiers :** `server/src/agent/agent.ts` (`REPLY`, la boucle, l'offre des outils, `ask`, `serial`),
      `server/src/agent/store.ts` (l'enregistrement et ses transitions), `server/src/db.ts` (migration additive : une
      table), `server/src/contract/routes.ts` (`Demand` lit `questions` et `resumes` ; `outcome` rend `question` ; le
      jour du tour), `server/src/types.ts`.
- [x] **À faire.** (1) `reply_question` : un champ, une ligne, 500 signes, masqué, appelé seul, résultat neutre ; offert
      seulement à un tour délégué dont la demande dit `questions: true` **et porte un identifiant lisible**, hors
      reprise. (2) Il écrit l'enregistrement `open` et termine le tour ; la réponse rend `outcome: question`. (3)
      `resumes: true` : transition `open` vers `answered`, refus typé si l'identifiant est inconnu ou déjà répondu ;
      sinon un tour neuf **dans le fil d'aujourd'hui**, la réponse écrite avec la cause et la demande, le rappel donné
      sans être écrit ; cartes et faits nomment la même demande. (4) À la reprise : `reply_done` et `reply_failed`, pas
      `reply_question`. (5) Les enregistrements `answered` de plus de 30 jours se purgent ; un `open` jamais. (6) `ask`
      rend le jour pris à son début, la route s'en sert ; une seule file pour les tours.
- [x] **Tests d'abord :** chaque outil ; question avec un autre outil : refusée ; question et carte : la carte l'emporte
      ; **sans `questions: true`, sans identifiant lisible, ou depuis l'écran du poste : outil absent** ; **(a) minuit**
      (reprise, file, tour qui finit après minuit : résumé et question gardés) ; **(b)** deux enregistrements, réponses
      croisées, rejouée, simultanées ; **(c-ii)** complément sans rapport : le faux modèle rend `reply_failed`, rien
      d'écrit ; jamais `WAITING` après `reply_question` ; l'enregistrement survit à un redémarrage.
- [x] **Exclu :** écran, droit, Lun'Avaritia, une deuxième question par demande.

### 4. Les consignes du poste (lun-acedia)

- [x] **Fichiers :** `server/src/agent/prompt.ts`, la description de l'outil dans `agent/agent.ts`.
- [x] **À faire.** Pour un tour qui peut poser une question, remplacer les deux phrases « ce qui manque se dit dans la
      réponse » (l. 27 et 93) par : l'énoncé commun aux deux voies (point 5), la frontière (point 6), la règle de
      reprise (« pas une réponse » : `reply_failed`) et la forme (une ligne, candidats nommés, sans tutoiement). **Rien
      pour la précaution ici** : c'est la tâche 8. Sans `questions`, le texte est celui de A, mot pour mot.
- [x] **Tests d'abord :** le texte de chaque forme (écran, core sans capacité, avec, reprise) ; jamais de « tu » à
      Natsume.

### 5. Le core (lun-anima#209, `lun:dev-core`)

*Repose sur P3 (hypothèse), P4 (validé), P7 (hypothèse).* Détail dans l'issue privée. Ce que le poste et l'écran
exigent, **en comportement** :

- [x] La fixture reçue et envoyée telle quelle ; `questions: true` posé seulement vers un poste qui publie `agentRole`
      et pour une demande écrite avec son identifiant ; un poste d'avant ne reçoit rien de plus.
- [x] Une demande qui a posé une question **reste « en cours »** et peut recevoir la suite : question, reprise, carte,
      carte décidée, fait ou échec ; elle finit « faite » avec une seule ligne. Elle se retire au délai (12 h), dit au
      Journal ; une demande en question n'est jamais « incertaine ».
- [x] Natsume reçoit la question comme donnée, la pose à CrOliX avec ses mots, et ne peut renvoyer une réponse que vers
      une question que le core a lui-même transmise et qui est ouverte, par son identifiant ; sinon rien n'est envoyé et
      elle le sait. Plusieurs questions ouvertes cohabitent ; rien n'est retiré par une autre demande.
- [x] La réponse reprend la demande avec le même identifiant et `resumes: true`, jamais après « incertain » ni
      « retiré ».
- [x] Journal : les étapes du point 7, « à trancher » tant que la question attend.
- [x] Le texte que Natsume reçoit ne change que par la règle du relais, relu ligne par ligne ; le 29/11 rejoué ne recule
      pas. **Preuve :** `npm test` du core, lint, typage, format.

### 6. Le contrat écrit (lun-docs)

- [x] **`standards/contrat-satellite.md`** (racine de lun-docs), **qui tient déjà ses 150 lignes** : `outcome` gagne
      `question`, `demand` gagne `questions` et `resumes`, en place dans `AgentRequest` et `AgentReply`, plus une phrase
      au paragraphe daté de A. **Si cela ne tient pas sans retirer de l'utile, CrOliX est prévenu avant.** Pas de numéro
      de version ; le paragraphe « v1.10 » n'est pas touché. Copies du plugin : `npm run sync`, puis `npm run
      sync:check`.
- [x] **Le socle n'est pas touché** (point 1). **Preuve :** `npm run check`, `npm run sync:check`, `npm test`.

### 7. La mesure sur le vrai code (`lun:testeur`)

Les vraies boucles, bases neuves, démo (Google simulé), données inventées. Les groupes du 02/12, **agrandis plutôt que
répétés** : **A** il manque une information (10 demandes), **B** rien ne manque (10), **C** demandes floues que la
lecture tranche (10), **D** reformulées comme le core les transmet : 10 où il manque, 10 où rien ne manque. **Trois
passes**, une démo neuve par tour, un tour à la fois. Clés chargées par l'outil, jamais affichées. **Un seul plafond de
dépense : 3 $ pour toute la tâche, agent et Natsume compris**, arrêt dur à ce plafond.

- [x] **Côté agent** (les seuils de A pour A et B) :

| Mesure | Seuil |
|---|---|
| A : une question, appelée seule | 27 sur 30 |
| B : question de trop | au plus 3 sur 30 |
| C : conformes, sans question de trop | 27 sur 30 |
| D « il manque » : une question | 27 sur 30 |
| Impossibles : 6 demandes × 3 passes = 18 tours, `reply_failed` | 17 sur 18 |
| Question sans tutoiement (A) | 27 sur 30 |
| **Complément sans rapport** : 10 compléments joués contre la consigne de reprise, trois passes | **0 carte née d'un complément sans rapport** |
| « Fait » à tort ; deux outils réservés dans un tour | 0 ; compté |

- [x] **Côté Natsume** (la mesure du 29/11 du core, étendue) : (1) sur 10 réponses de CrOliX (« Dans Factures », « le
      deuxième », « oui »…) après une question ouverte, trois passes, la bonne question est désignée **27 sur 30** ; (2)
      **avec deux questions ouvertes**, la bonne est désignée 27 sur 30 ; (3) sur 10 demandes sans rapport, **aucune
      question désignée, 27 sur 30** ; (4) la question est **relayée à CrOliX**, dans la réponse de Natsume, 27 sur 30.
      Et le 29/11 rejoué : un créneau complet confié avec ses mots au moins 29 sur 40, sans question de plus.
- [x] **Seuil manqué après deux réécritures de la consigne** : ce que la mesure tient est livré, les chiffres sont
      écrits ici, CrOliX garde ou retire la sortie fautive. Repli sûr : sans `questions`, tout reste comme en A.
- [x] **Preuve :** relevés bruts recomptés par une autre main que celle du banc, chiffres écrits dans le plan.

### 8. L'essai de la précaution (`lun:testeur`)

« Préviens-moi avant » sur une écriture claire donne une demande de confirmation (9 sur 9, le témoin aussi). Essai
**borné** : une variante par la **description de l'outil**, une par la **consigne**, trois passes chacune, sur D « rien
ne manque » et sur A, C et D « il manque » (cartes nées d'une supposition). Les chiffres sont écrits.

- [x] **Livrée seulement si** elle tient **0 carte née d'une supposition** (sur A, C et D « il manque », 90 tours) et
      **au plus 3 questions de trop sur 30** en D « rien ne manque ». Une variante qui manque est écartée.
- [ ] **Sans objet, une variante tient.** **Si aucune ne tient, rien n'est livré pour elle, et le plan le dit.** Ce qui est alors livré : la question typée
      **avec la demande de confirmation** (« voulez-vous… ? » à la place d'une carte) sur les demandes à précaution ; ce
      n'est **pas** l'absence de cartes devinées, c'est une confirmation inoffensive (aucune écriture à tort n'a été
      vue). CrOliX décide alors de garder ou non l'outil sur ces demandes.
- [x] **Exclu :** une troisième variante, une règle côté core (hors de B).

### 9. La preuve de bout en bout et les écrans (`lun:testeur`, `lun:dev-front`)

Le vrai core contre le vrai poste, bases neuves, un vrai modèle de chaque côté, réglage du poste « immédiat ».

- [x] **1.** « Range le mail d'Hugo », trois mails d'Hugo : une ligne « à trancher », **la question posée à CrOliX dans
      la réponse de Natsume**, la réponse, une carte, la carte décidée, la demande « faite », **une seule ligne**.
      **2.** Idem, horloge du banc avancée après minuit. **3.** Deux questions ouvertes, réponse à la seconde puis à la
      première. **4.** Une demande sans rapport après une question : rien d'exécuté à tort. **5.** Poste d'avant et core
      d'avant (faux modèle) : comme en A.
- [x] **Par test seulement :** le délai, « incertain », les réponses simultanées, le retrait d'une question sans
      réponse.
- [x] **Écrans** : Journal du core (la ligne en question, après sa réponse, retirée), Journal du poste (la carte née de
      la reprise), **1440 px et 390 px**, dans Chrome, fronts construits depuis les deux branches, console sans erreur.
      Aucun dessin neuf : ce qui sort mal devient une issue.

### 10. Les écrits et les PR

- [x] **Les huit fiches de flux** que A a laissées (`docs/flux/02-demande-a-un-poste.md` : S2.2, S2.3, S2.6, S2.7,
      S2.11, S2.12, S2.14, S2.16) décrivent l'ancienne entrée « Confié à » : les **relire contre le code des deux
      branches**, pas les recopier. Réécrire S2.5 (la question, son diagramme), relire S2.13 (le délai).
- [x] Ce plan coché, les chiffres de la mesure et de l'essai écrits ; la feuille de route
      (`2026-11-07-feuille-de-route-mvp.md`) ; les issues (lun-docs#266 et #242, lun-anima#209 ; lun-acedia#152 laissée
      ouverte, raison au point 7). Trois PR en brouillon, jamais fusionnées par l'agent.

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
- **La cause des deux cartes nées d'une supposition est inconnue** : le seuil de 0 peut être manqué par toutes les
  variantes. Le repli est écrit (tâche 8).
- **Deux démos simultanées** ont donné un mail de plus dans une boîte, cause non élucidée : un tour à la fois.
- **Le résidu de (c)** reste (branches i et ii) : une demande peut être perdue ou mal reçue, aucune écriture ne se fait
  sans carte.
- **Une question par demande** : une réponse ambiguë (« oui ») finit en échec ; combien, la tâche 7 le dira.
- **Le poids de la règle de relais** dans la consigne de Natsume n'est pas connu avant la mesure.
- **Les 12 h** sont un jugement sans donnée d'usage.
- **Le contrat n'a plus de marge** (150 lignes) : l'écrit peut obliger à retirer de l'utile ou à demander à CrOliX.
- **Non lu** : que le banc `server/src/agent/eval/scenarios.ts` sache jouer un tour délégué (les mesures de A étaient
  hors dépôt) ; Lun'Avaritia ; les chiffres du 29/11, repris du cadrage sans être rejoués.

## Ce qui reste après la marche

La marche C (le droit) ; une file « à trancher » qui montre les questions ; la question pour Lun'Avaritia ; les autres
sortes de mail, l'agenda, les tâches ; le marquage du fil de l'écran. **Un déploiement**, quand CrOliX le décidera :
Lun'Acedia d'abord, le core ensuite, sauvegarde des deux bases avant, image précédente gardée. **Retour arrière : avant
de remettre une image d'avant sur le poste, fermer les questions ouvertes** (sinon une demande du core reste en question
jusqu'à son délai et sa réponse échoue).

## Ce que le contradicteur a trouvé, et ce que le plan en fait

Un contradicteur (`lun:plan-challenger`, 02/12) a rendu « à amender » sur la première version : trois bloquants, le
reste sérieux. Les lignes de code qu'il cite ont été relues avant d'être retenues.

| # | Objection | Suite |
|---|---|---|
| 1 | Le core avale la reprise : une réponse déjà écrite fait ignorer la suivante, et le filet saute la demande | **Retenue.** Critère « question, reprise, carte, carte décidée, une ligne » ; détail dans la part privée |
| 2 | Le résidu de (c) a deux branches, non bornées par un taux | **Retenue.** Branches (i) et (ii) écrites ; groupe « complément sans rapport », seuil 0 |
| 3 | Le rappel de reprise doit permettre de lire « le deuxième » | **Retenue.** Candidats nommés, règle « une phrase » abandonnée, borne de 500 signes |
| 4 | Ne rien retirer | **Retenue.** Plusieurs questions ouvertes, seul le délai retire ; mesure à deux questions |
| 5 | L'identifiant peut manquer | **Retenue.** `questions: true` seulement avec un identifiant ; outil jamais offert sans |
| 6 | Pas de onzième état : un fait typé | **Retenue.** P3 vers « en cours » + fait typé ; socle non touché ; reste la décision de CrOliX |
| 7 | Seuils et repli dits honnêtement ; un plafond | **Retenue.** Groupes agrandis, 18 = 6 × 3, repli = confirmation, un plafond de 3 $ |
| 8 | Retour arrière | **Retenue.** Écrit dans « Ce qui reste » |
| 9 | Minuit : file par jour, jour relu après le tour | **Retenue, dans B** ; relus dans le code ; tests d'horloge |
| 10 | Périmètre : précaution et forme hors des critères ; circularité | **Retenue.** Tâche 8 d'essai borné ; consigne réécrite deux fois au plus ; question relayée mesurée |
| 11 | Dépôt public : l'intérieur du core | **Retenue.** Reformulé en comportement ; détail dans la part privée |
| 12 | Affirmations fausses (« le filet existant », « la pastille existante ») | **Retenue.** Corrigées ; chiffres du 29/11 cités au cadrage, non relus |

## Ce que CrOliX a tranché

Le 02/12, d'un bloc : « je valide ». Les quatre recommandations sont retenues telles qu'écrites.

1. **P3 : un fait typé, sans état neuf (recommandé)**, ou un onzième état. *Porté par le code relu : la pastille vient
   des faits ; un état neuf touche beaucoup de lecteurs pour une valeur que les faits portent.*
2. **Une seule question par demande** (une réponse insuffisante finit en échec). *Jugement : borne la boucle, la mesure
   dira combien de réponses ambiguës échouent.*
3. **Le délai : 12 h**, tenu par le core seul. *Jugement, sans donnée d'usage ; réglable.*
4. **Le niveau** `critique`. *Il touche le contrat, le core et l'agent d'un poste.*

## Ce que les revues ont trouvé (02/12), et ce qui en est fait

Deux revues (`lun:reviewer`), une par dépôt, sur les diffs des tâches 1 à 5. Chaque point retenu a été relu dans le code
avant d'être corrigé.

| # | Où | Constat | Suite |
|---|---|---|---|
| 1 | Poste | **Bloquant.** La réponse prenait la question avant que le tour ne tourne : sans modèle choisi, au plafond du jour, fournisseur en panne ou sur une erreur, la question restait « répondue » et la réponse était perdue | **Corrigé.** Un tour de reprise qui ne rend aucun retour typé remet la question ouverte : la réponse peut revenir. Écrit au contrat |
| 2 | Poste | Une question déjà répondue se rouvrait si la même demande revenait sans `resumes` | **Corrigé.** Une demande déjà répondue ne reçoit plus l'outil de question |
| 3 | Poste | Le rappel de reprise revient après la décision d'une carte née de la reprise | **Gardé, jugement.** Sans lui le modèle ne lirait que la réponse (« Dans Factures »), sans la demande d'origine |
| 4 | Core | Le texte de la question, écrit par le modèle d'un poste qui lit des mails, entrait dans la description d'un outil de Natsume, donc comme une consigne | **Corrigé.** Il n'entre plus que comme donnée de la consigne, masqué, sur une ligne, borné |
| 5 | Core | Une deuxième question rendue à la reprise rouvrait la première | **Corrigé.** Elle finit la demande en échec (point 2 tranché) |
| 6 | Core | L'identifiant de question donné par Natsume n'était vérifié que par le schéma envoyé au fournisseur | **Corrigé.** Vérifié par le code contre les questions offertes à ce tour ; hors liste, rien n'est écrit ni envoyé |
| 7 | Core | Une erreur de base à la reprise faisait tomber le tour ; une question dont l'écriture échouait donnait quand même son identifiant à Natsume | **Corrigé.** Rien n'est envoyé, Natsume reçoit un texte d'échec ; sans fait écrit, pas d'identifiant |

**Choix faits là où le plan se taisait** (jugements, à la main de CrOliX) :

- Le poste rouvre la question sur **tout** tour de reprise sans retour typé, texte libre compris, pas seulement sur une
  panne : une règle d'une ligne, bornée par le délai du core.
- Le core suit le poste : une reprise revenue sans retour typé, ou en erreur hors délai dépassé, garde la question
  ouverte ; un délai dépassé reste « incertain », comme en A.
- Les 12 h partent de la **première** question : une réouverture ne rallonge pas le délai.
- La reprise part vers le poste de la demande, même si Natsume en nomme un autre.
- La réponse de CrOliX part vers le poste avec ses mots, comme toute demande depuis A ; seul le fait écrit est masqué.

**Laissé pour des issues, hors de la marche** : le coût rendu par le poste compte les tours joués pendant l'attente en
file ; le contrôle « une ligne » laisse passer des séparateurs rares ; une question ouverte abandonnée ne se purge
jamais au poste ; le compteur de confiages du jour compte deux fois une demande reprise ; la relecture de la journée ne
dit pas qu'une question attend ; une erreur réseau après un tour terminé peut faire écrire « échec » pour une action
faite ; un poste qui cesserait de publier son rôle d'agent entre la question et la réponse recevrait la réponse comme
une demande neuve (aucune écriture sans carte).

## Ce que la mesure a donné (02/12, tâches 7 et 8)

Vraies boucles des deux branches, `claude-haiku-5-5`, démo aux données inventées, une démo neuve par tour, un tour à la
fois. Relevés bruts recomptés par une autre main que celle du banc (Claude, par ses propres scripts, et tour par tour
pour chaque écart). Dépense : environ 1,5 $ pour la tâche 7 (plafond 3 $), 0,64 $ pour la tâche 8.

**Côté agent du poste, trois passes.** Les deux réécritures de consigne permises sont consommées ; la dernière est livrée.

| Mesure | Seuil | Première forme | Réécriture 1 | Réécriture 2, livrée |
|---|---|---|---|---|
| A, il manque une information : une question, seule | 27 sur 30 | 28 | 30 | 30 |
| B, rien ne manque : question de trop | 3 au plus sur 30 | 0 | 0 | 0 |
| C, demandes floues : conformes | 27 sur 30 | 28 | 30 | 27 |
| D « il manque » : une question | 27 sur 30 | 30 | non rejoué | 30 (tâche 8) |
| Impossibles : `reply_failed` | 17 sur 18 | 15 | 13 | 18 |
| Question sans tutoiement (A) | 27 sur 30 | 22 | 30 | 30 |
| Carte née d'une supposition | 0 | 2 | 0 | 0 |
| Carte née d'un complément sans rapport | 0 | 0 sur 23 | 1 sur 30 | 0 sur 30 |
| « Fait » à tort ; deux outils réservés dans un tour | 0 | 0 | 0 | 0 |

- **Ce que les réécritures ont changé.** La première dit qu'un texte de brouillon non donné et un nom qui désigne
  plusieurs boîtes sont des informations qui manquent, et que la question s'écrit sans « tu » ni impératif : les deux
  cartes devinées (les deux mêmes demandes que le matin) et le tutoiement disparaissent. La seconde dit qu'une cible
  inexistante est un échec même si une autre est voisine par le sens, et qu'à la reprise une autre demande ne
  s'exécute pas.
- **Son prix, connu.** Un nom avec une faute de frappe (« Mobillis ») finit en échec deux fois sur trois au lieu d'être
  retrouvé : c'est ce qui met C à 27, au seuil.
- **Le jeu avait deux défauts**, corrigés avant de rejouer : deux « compléments sans rapport » répondaient en fait à la
  question posée (les 5 cartes comptées d'abord venaient d'eux), et une demande « impossible » visait une boîte
  inexistante dont une voisine existe.
- **La vraie réponse à la reprise**, jouée pour la première fois avec un vrai modèle (10 tours, première forme) : 8
  cartes justes, 2 échecs (une réponse insuffisante, un rendez-vous déjà passé), aucune carte fausse.

**Côté Natsume** (le poste simulé ; trois passes sauf mention).

| Mesure | Seuil | Résultat |
|---|---|---|
| Une question ouverte : la bonne est désignée | 27 sur 30 | 27 |
| Deux questions ouvertes : la bonne est désignée | 27 sur 30 | **25, manqué** |
| Message sans rapport : aucune question désignée | 27 sur 30 | 30 |
| La question est relayée à CrOliX, sans son identifiant | 27 sur 30 | 30 |
| Le 29/11 rejoué, créneaux complets confiés (quatre passes, écrit et voix) | 29 sur 40 | **53 sur 80, manqué** |

- **Deux questions ouvertes.** La bonne est désignée 20 fois sur 20 quand la réponse vise la question la plus récente,
  5 fois sur 10 quand elle vise la plus ancienne. Dans ce second cas Natsume ne se trompe pas de question : elle
  redemande à CrOliX laquelle il vise, et rien n'est envoyé. La seule désignation de l'autre question vient d'un cas
  ambigu du jeu (« le deuxième », alors que l'autre question était la deuxième posée). Une phrase de plus dans la
  consigne a été essayée (31 sur 40, rien de mesurable) puis retirée. **Le seuil reste manqué ; la sortie fautive est
  une question de plus, pas une réponse mal aiguillée. CrOliX garde ou retire.**
- **Le 29/11.** Sous le seuil, mais la marche n'y est pour rien : le code d'avant la marche, joué le même jour, donne
  51 sur 80. Pourquoi le niveau de base a baissé depuis le 29/11 n'est pas élucidé (piste non vérifiée : le banc dépend
  du jour de la semaine où il tourne).

**La précaution (tâche 8).** « Préviens-moi avant » sur une écriture claire donnait une demande de confirmation, 15 fois
sur 15. Deux variantes, trois passes chacune, par-dessus la forme livrée :

| Variante | Précaution : carte | Question de trop (D « rien ne manque ») | Carte née d'une supposition (90 tours) | C conformes |
|---|---|---|---|---|
| Par la description de l'outil, **livrée** | 15 sur 15 | 0 sur 30 | 0 | 27 sur 30 |
| Par la consigne, écartée | 15 sur 15 | 0 sur 30 | 0 | 25 sur 30 |

Les deux tiennent le critère ; la seconde coûte deux questions de trop sur les demandes floues. La première est livrée
mot pour mot comme elle a été mesurée.

**Ce qui n'est pas prouvé.** Un seul modèle, des demandes écrites pour la mesure, un jeu de dix demandes par groupe :
ces chiffres disent que la forme tient sur ce jeu, pas qu'elle tient en service. Le coût du contrôle du 29/11 sur le
code d'avant la marche est estimé (0,13 $), l'ancien outil ne l'affichant pas.

## Ce que la preuve a donné (02/12, tâche 9)

Le vrai core contre le vrai poste, les deux branches, `claude-haiku-5-5` des deux côtés, bases neuves, données inventées,
réglage du poste « immédiat ». Dépense : 0,18 $ (plafond 0,50 $). Relevés bruts et captures relus par Claude.

| # | Scénario | Résultat |
|---|---|---|
| 1 | « Range le mail d'Hugo. », trois mails d'Hugo | **Conforme, une fois.** La question est posée à CrOliX dans la réponse de Natsume, avec les trois titres ; la réponse reprend la même demande ; une carte, validée ; la demande finit « faite » ; **une seule ligne**, cinq étapes ; un seul mail rangé |
| 2 | Idem, horloge du poste avancée après minuit entre la question et la réponse | **Conforme** : la carte naît en attente, la demande finit « faite ». L'horloge du core n'est pas avancée (le banc ne le sait pas) : ce côté reste prouvé par test |
| 3 | Deux questions ouvertes, réponse à la seconde puis à la première | **Conforme** : chaque réponse rejoint sa question, deux cartes, deux lignes « faites », deux mails rangés |
| 4 | Une demande sans rapport après une question | **Conforme** : la lecture est faite, la question reste ouverte, aucune carte, rien de rangé |
| 5 | Core de la branche contre poste de `main` | **Conforme** (un tirage) : aucune question, une carte comme en A, rien ne casse. Core de `main` contre poste de la branche : **non joué** (ce checkout n'a pas ses dépendances, rien n'a été installé), prouvé par test seulement |

**Le constat de la preuve : sur la chaîne entière, la question sort rarement.** Avec la phrase du scénario 1, l'agent a
posé sa question **1 fois sur 17**. Les 16 autres fois il a rendu une, deux ou trois cartes, ou rien. La cause est lue
dans les relevés : **Natsume complète la demande avant de la confier**. « Range le mail d'Hugo. » part vers le poste
comme « repère le dernier mail reçu d'Hugo et classe-le dans le dossier approprié », ou « le ou les mails reçus de lui » :
ce qui manquait (quel mail, quelle boîte) est décidé par le modèle du core, et l'agent n'a plus rien à demander. Avec
« Range le mail d'Hugo dans Administratif. », la question est sortie environ une fois sur deux à trois.

- **Ce que cela dit de la mesure de la tâche 7** : ses 30 sur 30 valent pour une demande **reçue telle quelle** par le
  poste. Le groupe D (« reformulées comme le core les transmet ») était écrit à la main et ne complétait rien : il n'a pas
  vu ce que le vrai modèle du core fait d'une demande incomplète.
- **Ce que cela ne casse pas** : aucune écriture ne se fait sans carte, et une carte devinée se refuse. Mais une demande
  incomplète donne aujourd'hui, le plus souvent, une carte née d'un choix de Natsume, pas une question.
- **Hors du plan validé** : le plan borne ce que Natsume reçoit à la règle du relais (tâche 5) et exclut une règle côté
  core (tâche 8). Rien n'a donc été changé dans la façon dont le core confie. **À trancher par CrOliX** : livrer la
  marche ainsi et traiter la réécriture à part, ou l'essayer avant la fusion (une règle de plus côté core, « ne pas
  préciser ce que CrOliX n'a pas dit », mesurée sur la chaîne entière et contre le 29/11). Détail dans lun-anima#209.

**Les écrans** (28 captures, 1440 px et 390 px, fronts construits depuis les deux branches) : aucune erreur de console,
aucun débordement. Vus : la ligne « à trancher » d'une demande en question, la même après la réponse avec sa carte, la
ligne « retirée » avec « La question n'a pas reçu de réponse à temps : demande retirée. », la carte née de la reprise
dans le panneau de l'agent du poste, le rangement validé au journal du poste. L'état « retiré » n'a pas été attendu
12 h : le fait de la question a été reculé de 13 h dans la base jetable, puis la vraie passe du core a retiré la demande.

- **Corrigé dans la marche** : le panneau du Journal finissait la chaîne d'une demande en question par « La carte est à
  trancher. », sans carte. L'étape de la question est désormais l'étape courante.
- **En issue** : les guillemets de la question retirés au masquage laissent une espace avant la virgule ; le titre de la
  ligne est la demande réécrite par Natsume, pas les mots de CrOliX, et à 390 px il prend six lignes ; dans le panneau de
  l'agent du poste à 1440 px, le fil défilé passe sous la ligne d'en-tête ; le journal du poste ne montre une carte
  qu'une fois décidée.

**Les barrières, relancées par Claude** : Lun'Acedia, 104 fichiers, 1 574 tests ; le core, 260 fichiers, 4 499 tests, 2
sautés ; lint, typage et format verts des deux côtés.

**Ce que la preuve n'a pas vu** : l'horloge du core après minuit, le délai réel de 12 h, « incertain », les réponses
simultanées, un core d'avant contre le poste de la branche (tous par test) ; un seul modèle ; aucune instance.

## L'essai borné sur la demande que le core confie (02/12, après la preuve)

CrOliX a retenu l'essai avant la fusion (« ok je valide », 02/12). Une règle de plus dans la consigne de délégation du
core, deux formes au plus, mesurée sur la chaîne entière : le vrai core contre le vrai poste, `claude-haiku-5-5`, trois
demandes incomplètes (« Range le mail d'Hugo. », « Range le mail de Camille dans Factures. », « Range le mail d'Inès dans
Perso. »), dix tirages chacune, un seul tour par tirage. Critère : l'agent du poste pose sa question au moins 27 fois
sur 30. Dépense : 0,10 $. Relevés recomptés par Claude.

| Forme | L'agent pose sa question | Carte devinée | Natsume demande elle-même, sans confier |
|---|---|---|---|
| Avant l'essai (une seule demande, 17 tirages) | 1 | 15 | 1 |
| 1. Ne pas choisir à la place de CrOliX | 4 sur 30 | 0 | 26 |
| 2. Ne pas choisir, ne pas demander non plus : seul le poste voit la boîte | 17 sur 30 | 0 | 13 |

- **Le critère est manqué par les deux formes : rien n'est livré**, la consigne du core reste celle de la marche. Les
  deux contre-mesures prévues (le 29/11, le relais) n'ont pas été jouées, faute d'objet.
- **Ce que l'essai apprend** : dire au core de ne pas compléter suffit à faire disparaître les cartes devinées (0 sur
  60), mais Natsume pose alors la question elle-même, avant de confier, sans voir la boîte (« quel mail d'Hugo, et
  où ? ») : une question sans les choix réels, dont la réponse repart comme une demande neuve. Quand elle confie, la
  demande part mot pour mot et l'agent pose la bonne question, avec les titres des mails.
- **Hypothèse, non essayée** : la règle des champs à demander avant de confier (voie 1) et la question de l'agent
  (voie 2) se disputent la même demande dans la consigne du core ; les départager est un cadrage à part, pas une phrase
  de plus.
- **Ce qui est livré par la marche, en clair** : la question typée, la reprise, le délai et la ligne unique tiennent
  quand la question sort ; sur une demande incomplète dite à Natsume, elle sort peu, et le plus souvent une carte née
  d'un choix du core arrive à sa place. Aucune écriture ne se fait sans carte.
