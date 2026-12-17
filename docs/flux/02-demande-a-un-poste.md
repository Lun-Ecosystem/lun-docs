# Famille 2 · La demande confiée à un poste et sa carte

De la phrase de CrOliX jusqu'à la carte rendue. Le modèle du core choisit de confier la demande à un poste ; le
core appelle l'agent du poste par `POST /lun/v1/agent` ; l'agent lit, répond ou prépare une carte ; le core redit
le résultat, relaie la carte, écrit au Journal et compte le coût. Lun'Acedia et Lun'Avaritia sont décrits à part
quand leur flux diffère. La famille couvre aussi l'action directe (`GET /lun/v1/actions`,
`POST /lun/v1/actions/:name`). La décision sur la carte est dans la famille 3.

Relevé sur `origin/main` le 27/11/2026 : Lun'Acedia `40c293f`, Lun'Avaritia `bd6f7cf`. Les exemples sont inventés. Les fiches S2.1, S2.5, S2.10 et S2.17 sont mises à jour le
29/11/2026 (champs à demander, poste en pause locale ; lun-docs#242) : ce qu'elles disent du core vaut une fois ce
chantier livré. Les fiches S2.1, S2.9, S2.10, S2.13 et S2.15 sont mises à jour le 01/12/2026 pour la marche A du
chantier « le core, centre de commande » (lun-docs#266), relevée dans le code de Lun'Acedia et du core avant sa
fusion du 01/12/2026 (lun-acedia#150, lun-anima#210), sans rejeu : ce qu'elles disent de la demande, de sa ligne au
Journal et de la réponse typée vaut pour `main` depuis cette fusion, pas pour une instance tant qu'elle n'est pas
déployée. Les fiches S2.1, S2.2, S2.3, S2.5, S2.6, S2.7, S2.11, S2.12, S2.13, S2.14 et S2.16 sont mises à jour le
02/12/2026 pour la marche B du même chantier (la question de l'agent d'un poste et la reprise ; lun-docs#266),
relevées dans le code de Lun'Acedia et du core avant leur fusion, sans rejeu : ce qu'elles disent de la question, de
la reprise, du délai de 12 h et de la ligne unique de la demande vaut pour `main` après cette fusion, pas pour une
instance tant qu'elle n'est pas déployée. S2.5 est réécrite ; S2.2, S2.3, S2.6, S2.7, S2.11, S2.12, S2.14 et S2.16
décrivaient encore l'ancienne entrée « Confié à » du Journal (marche A) et sont corrigées sur ce point. La fiche
S2.19 est ajoutée, et S2.1 et S2.3 mises à jour, le 02/12/2026 pour la marche C du même chantier (le droit de
l'assistante chez un poste ; lun-docs#266), relevées dans le code de Lun'Acedia et du core avant leur fusion et
jouées le même jour sur un banc de chaîne, boîte d'essai simulée : ce qu'elles disent du droit vaut pour `main`
après cette fusion, pas pour une instance tant qu'elle n'est pas déployée. Les fiches S2.1, S2.2, S2.5, S2.6 et
S2.15 sont mises à jour le 03/12/2026 pour le chantier « La demande dans ses mots » (lun-docs#266), relevées dans
le code du core avant sa fusion et jouées le même jour sur le même banc : ce qu'elles disent des mots confiés à un
poste vaut pour `main` après cette fusion, pas pour une instance tant qu'elle n'est pas déployée. Les schémas des
autres fiches qui partent d'un message écrit disent « ses mots cités », sans autre retouche.

| Id | Titre | En une ligne |
|---|---|---|
| S2.1 | Confier une action à Lun'Acedia : une carte | Le cas nominal, champ par champ, de la phrase à la carte relayée. |
| S2.2 | Demander une lecture à Lun'Acedia : aucune carte | L'agent lit et répond ; rien n'attend CrOliX. |
| S2.3 | Une demande, plusieurs cartes | Plusieurs écritures dans un tour : plusieurs cartes, aucune carte courante. |
| S2.4 | Répondre à un mail : la carte qui envoie | Un brouillon de réponse, marqué `sends`, qui ne part jamais seul. |
| S2.5 | Demande incomplète ou ambiguë : la question de l'agent | Ce qui manque : qui le demande, par où passe la question, et comment la réponse reprend la même demande. |
| S2.6 | « Note ça » : confier une note à Lun'Avaritia | La note devient des brouillons de fiches, rendus en cartes. |
| S2.7 | Interroger la bibliothèque : aucune carte | L'agent cherche et lit des fiches ; il rend des références. |
| S2.8 | La carte à options de Lun'Avaritia | Une note fait naître une question (contradiction, doublon) avec deux réponses. |
| S2.9 | Demande dite à voix haute : la phrase d'attente | Natsume dit une phrase avant d'appeler le poste, puis le résultat. |
| S2.10 | Le poste est en pause | Pause locale : le poste n'est plus offert, Natsume le dit. Pause du core : l'agent répond. |
| S2.11 | L'agent du poste ne peut pas travailler | Pas de modèle, plafond du poste, fournisseur en panne : une phrase, zéro carte. |
| S2.12 | Plafond du jour d'un poste, tenu par le core | Le core ne confie rien : aucune requête ne part. |
| S2.13 | Délai dépassé | Le poste ne répond pas à temps, ou la question reste sans réponse : sans certitude, ou demande retirée. |
| S2.14 | Poste injoignable ou liaison à refaire | Le poste n'est pas offert au modèle, ou tombe pendant l'appel. |
| S2.15 | Appel ou réponse illisible | L'appel d'outil du modèle, ou la réponse du poste, ne se lit pas. |
| S2.16 | Le core ne peut pas redire le résultat | Second appel du modèle en échec : le résumé du poste est montré tel quel. |
| S2.17 | Lire le catalogue d'un poste | `GET /lun/v1/actions` : la liste des actions et leur schéma. |
| S2.18 | Invoquer une action directe | `POST /lun/v1/actions/:name` : sans agent, sans carte, sans Journal. |
| S2.19 | Ce que l'assistante peut faire chez un poste : le droit | Montrer d'abord, seule ou jamais : réglé par CrOliX, envoyé par le core, appliqué par le poste. |

Renvois : trancher la carte rendue, voir la famille 3 ; « C'est fait » sur une échéance (une délégation à
Lun'Avaritia lancée par un geste), voir la famille 5 ; le lot de la nuit (`brain.ingest`) et le bilan
(`day.digest`), voir la famille 6 ; l'agent d'un satellite utilisé depuis son propre écran, voir la famille 13.

---

### S2.1 · Confier une action à Lun'Acedia : une carte

- **Déclencheur** : CrOliX écrit dans le panneau une action sur le mail, l'agenda ou les tâches. Exemple inventé :
  « Mets un déjeuner avec Camille jeudi à 12 h 30 ».
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, Lun'Acedia, le fournisseur du modèle
  de Lun'Acedia. Google n'est appelé que si l'agent lit d'abord (une recherche de mail) ; préparer une carte
  n'appelle pas Google.
- **Avant** : Lun'Acedia est relié et son flux d'événements est ouvert côté core ; la conversation du core a un
  modèle réglé et aucun plafond n'est atteint ; l'agent de Lun'Acedia a un modèle choisi et reste sous son plafond
  du jour (1 $ par défaut, Lun'Acedia, `server/src/pina/store.ts:169-177`).

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Lun'Acedia
    participant G as Modèle de Lun'Acedia
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunacedia, ses mots cités)
    N->>A: 3. POST /lun/v1/agent (request)
    A->>A: 4. pause locale ? contexte, mode validate
    A->>G: 5. consigne, fil du jour, 39 outils
    G-->>A: 5. appels d'outil
    A->>A: 6. lecture exécutée, écriture mise en carte
    A-->>N: 7. summary, cards, refs, cost
    N->>N: 8. trace, Journal, carte courante
    N->>F: 9. appel 2, sans outil
    F-->>N: 9. la phrase de Natsume
    N-->>P: 10. texte au fil de l'eau, réponse finale
    P-->>C: 10. phrase, pastille, carte réduite
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message dans le fil | le texte (1 à 8 000 signes), la surface (`mobile`, `desktop`, `voice`, `cli`) ; en option la confiance de l'écoute et « à dire à voix haute » | un flux : le message enregistré, l'identifiant de la réponse, puis le texte par morceaux, puis la réponse finale |
| 2 | Core → fournisseur de son modèle | appel 1 | la consigne (qui est Natsume, la règle des postes joignables, une ligne par action à champs à demander, son contexte, sa situation), le fil du jour, les outils : délégation (le poste, pris dans la liste des postes joignables ; pour un message écrit, jusqu'à trois citations des mots de CrOliX ; pour un message dit, la demande écrite par le modèle, 1 à 4 000 signes), relecture de sa journée, lecture d'une carte (dans le fil du jour seulement, pas dans un sujet), et trancher une carte seulement si le message de CrOliX peut être un geste | un texte éventuel et un appel de l'outil de délégation : le poste `lunacedia` et les passages cités de son message ; ou, s'il manque un champ à demander, une question courte et aucune délégation (S2.5) |
| 3 | Core → Lun'Acedia | `POST /lun/v1/agent`, jeton du core en `Authorization: Bearer` | `request` : pour un message écrit, les mots de CrOliX : les passages que le modèle du core a cités, vérifiés par le code dans son message du tour ou dans son message écrit d'avant du même jour, et envoyés tels qu'il les a écrits ; sans citation valide (aucune, plus de trois, une seule hors de ses mots), son message du tour entier ; au-delà de 4 000 signes rien ne part et le core le dit. Le texte que le modèle aurait écrit est ignoré. Pour un message dit (S2.9), la demande écrite par le modèle du core, comme avant. Vers un poste qui publie le rôle de son agent dans sa santé (`agentRole`), le core joint l'en-tête `x-lun-cause: natsume` et `demand` : l'identifiant de la demande, le canal (`written`, ou `voice` pour un message de la voix), `from`, le nom de l'assistante, `questions: true` (l'agent peut finir par une question, S2.5), et `right`, ce que l'assistante peut faire chez ce poste (`show` par défaut, S2.19). Absents : `context`, ce que l'assistante sait et que CrOliX n'a pas dit, la date du core, un identifiant de fil ou de message, l'agenda ou l'adresse visés | voir l'étape 7 ; le core attend au plus le délai réglé pour ce poste (120 s par défaut) |
| 4 | Lun'Acedia (code) | contrôle d'entrée | corps validé (`request` 1 à 4 000 signes, `context` facultatif à clés connues) ; pause locale → voir S2.10 ; sinon contexte par défaut `screen: 'mail'`, mode `validate` forcé pour tout appelant de la route, en-tête ou non ; la demande entre dans le fil du jour de l'agent, avec sa cause et l'identifiant de la demande quand l'en-tête est posé | 400 si le corps est invalide |
| 5 | Lun'Acedia → fournisseur de son modèle | un appel du modèle à la fois, 8 appels au plus | la consigne (nom et ton de l'agent, bloc de personnage, règles, date et heure de Paris à l'horloge de Lun'Acedia, « l'utilisateur regarde la boîte mail », « aucun mail n'est ouvert » (pour une demande de Natsume : qui demande et lit la réponse, sans tutoiement ni écran regardé, « aucun mail n'est désigné », une ou deux phrases sans liste si le canal est `voice`, la règle des deux retours), boîtes et étiquettes, consignes de CrOliX), tout le fil du jour, les 39 actions du catalogue comme outils, plus, pour une demande de Natsume, deux outils de retour hors catalogue (`reply_done`, `reply_failed`), et un troisième (`reply_question`) quand la demande porte `questions: true` et n'est pas une reprise (S2.5) | un texte et des appels d'outil |
| 6 | Lun'Acedia (code) | exécution des appels d'outil | une lecture s'exécute et son résultat retourne au modèle ; une écriture ou une suppression devient une carte en attente (sous le droit `show`, le défaut ; `alone` et `never` : S2.19) (action, entrée validée par le schéma, effet ; pour une demande de Natsume, sa cause et l'identifiant de la demande) et le tour s'arrête ; un outil de retour, appelé seul, déclare « fait » (avec un résumé), « échec » (avec sa raison) ou une question (S2.5) et termine le tour, le premier appelé l'emportant | — |
| 7 | Lun'Acedia → core | réponse 200 | `summary` : le texte du dernier message de l'agent dans ce tour (peut être vide) ; `cards` : les cartes nées dans ce tour (`id`, `action`, `effect`, `kind`, `title`, `lines`, `status: pending` (`done` pour un geste fait seul, S2.19), `at`, parfois `link`, `sends`, `error`) ; `refs` : toujours `[]` ; `cost` : `{ currency: 'USD', amount }`, la dépense du jour de l'agent après moins avant ; `outcome` (demande de Natsume seulement) : `cards` si une carte du tour attend, ce qui l'emporte toujours, sinon `done`, `failed` avec sa raison ou `question` si l'agent l'a déclaré, sinon absent | — |
| 8 | Core (code) | contrôle et traces | la forme de la réponse (un `summary` texte, des `cards` avec un `id`) ; les cartes qui n'attendent plus (`done`, `refused`, `failed`, `expired`) sont écartées ici, une fois, et seules les cartes `pending` attendent CrOliX ; son `outcome` s'il est lisible (un genre inconnu est lu comme absent) ; une trace de la délégation ; la ligne de la demande au Journal, ouverte avant l'étape 3 et complétée ici ; si une seule carte et fil du jour, elle devient la carte dont on parle | — |
| 9 | Core → fournisseur de son modèle | appel 2, sans outil, raisonnement coupé | le résumé du poste, donné comme de la donnée, avec la consigne de tout redire (noms, dates, montants, urgences) sans rien inventer, et de dire que les cartes attendent sa validation | la phrase de Natsume |
| 10 | Core → panneau | fin du flux | le texte par morceaux ; la réponse finale : texte, cartes relayées (le poste et la carte entière), modèle, jetons et coût des deux appels ; sur ce seul flux, le poste sollicité et quatre durées (non enregistrés) | — |

- **Ce que CrOliX voit, et où** : dans la conversation du panneau, « Natsume écrit… », puis la phrase de Natsume ;
  sous elle, la pastille « Confié à Lun'Acedia, HH:MM » (sur l'appareil qui a envoyé le message seulement) et une
  carte réduite : son type (`kind`), le poste, l'heure et le titre. Tant que la file du panneau n'a pas relu la
  carte, elle porte le badge « Tranchée » à la place du bouton ; le bouton « Voir dans À trancher » n'apparaît qu'une
  fois la carte lue dans la file. Aucun des deux postes ne signale une carte née d'une délégation, et le core ne
  relit pas le poste après une délégation : la carte n'est relue qu'au passage suivant, toutes les 2 minutes. Au
  Journal, filtre
  « Confiés », une seule ligne pour la demande, écrite dès son départ, avec ses étapes (voir « Ce qui s'écrit »). Dans l'écran de Lun'Acedia, le panneau de son agent montre la demande, faite de ses mots, comme une
  bulle de CrOliX, la réponse de l'agent et la carte avec ses gestes (Lun'Acedia,
  `views/src/lib/pina/Thread.svelte:34-51`).
- **Ce qui s'écrit** : au core, le message de CrOliX ; la réponse (texte, cartes, coût, et l'appel d'outil avec son
  résultat coupé à 800 signes, secrets masqués, pour le rejeu) ; la trace de la délégation (demande masquée et
  coupée à 200 signes, poste, origine « conversation », issue « faite », coût annoncé par le poste, résumé brut
  masqué jusqu'à 4 000 signes, durée) ; la ligne du Journal de la demande, écrite avant l'appel et calculée de ses faits (titre : la
  demande ; « depuis la conversation » ; coût) : « Natsume demande à <agent> : <demande>. », puis « <Agent> répond :
  une carte à valider, <titre>. » (ou « <n> cartes »), l'issue restant « à trancher » tant qu'une carte attend, puis
  « Carte validée par CrOliX : <titre>. », « Carte refusée par CrOliX : <titre>. » ou « Carte expirée : <titre>. » ;
  <agent> est le nom que le poste publie, sinon « l'agent de Lun'Acedia » ; deux lignes de coût du
  modèle du core ; la carte courante, pour 30 minutes. Chez Lun'Acedia, les messages du fil du jour (la demande avec
  son contexte et son mode, les réponses, les résultats d'outil), la carte en attente, une ligne de coût par appel
  du modèle (Lun'Acedia, `server/src/pina/agent.ts:310-316`, `:388-395`, `:420-429`) ; pour une demande de
  Natsume, la carte garde sa cause et l'identifiant de la demande, quel que soit celui qui la valide.
- **Mesuré le 03/12/2026** (lun-docs#266 ; vrai core contre vrai Lun'Acedia, un seul modèle, boîte simulée, dix
  tirages par demande) : sur trois demandes d'une phrase où le mail ou la boîte manque, l'agent pose sa question 29
  fois sur 30 et aucune carte ne naît d'un choix non dit ; sur trois demandes complètes, la bonne carte 29 fois sur
  30 ; sur trois demandes tenues en deux messages, la bonne carte 13 fois sur 30 : le modèle du core recompose
  souvent au lieu de citer, seul le second message part et l'agent redemande. Sur un créneau complet écrit, la
  mesure du core seul : confié sans question 9 fois sur 20, contre 14 le même jour avec le code d'avant (l'assistante
  calcule la date et demande de la confirmer). Deux coûts acceptés par CrOliX le 03/12. Détail et limites :
  `docs/plans/2026-12-03-la-demande-dans-ses-mots.md`. Au Journal, la ligne de la demande porte ses mots, à la
  première personne quand il a écrit ainsi.
- **Qui décide** : confier ou non, à quel poste, et quels passages citer : le modèle du core. Les mots qui partent, pour un
  message écrit : ceux de CrOliX, vérifiés par le code du core. Pour une action qui porte des
  champs à demander (`event.create`, `draft.create`), il ne confie qu'une demande qui les donne, sans les inventer ;
  pour une date, ses mots partent tels quels à l'écrit ; à la voix, le modèle les reprend (« jeudi », « demain à 9 h ») sans calculer le jour. Ce que la demande veut dire,
  quelle date, quel agenda, quels outils : le modèle de Lun'Acedia. Lecture exécutée, écriture mise en carte : le
  code de Lun'Acedia ; la route force le mode `validate`, même si l'agent est réglé sur « immédiat »
  (`server/src/pina/agent.ts:430`, `server/src/contract/routes.ts:390`). La phrase dite : le modèle du core. CrOliX
  ne décide rien ici.
- **Erreurs et cas limites** :
  - une suppression (`event.delete`, `task.delete`, `draft.delete`, `rule.delete`) est toujours une carte ;
  - le jour ou l'heure de début d'un événement, ou le destinataire d'un brouillon, manque : le core pose une seule
    question et ne confie rien (S2.5) ; une demande qui les donne part sans confirmation ;
  - le modèle appelle un outil sans écrire de texte : `summary` est vide, le core ne fait pas d'appel 2, la réponse
    ne porte que les cartes (et la phrase dite avant, s'il y en a une) ;
  - le modèle du core appelle deux outils dans la même réponse : seul le premier est exécuté ;
  - une autre demande de l'agent de Lun'Acedia est en cours : la délégation attend son tour, un tour à la fois par
    jour (`server/src/pina/agent.ts:287-296`) ;
  - outil inconnu, arguments illisibles ou refusés par le schéma : l'erreur retourne au modèle de Lun'Acedia, le
    tour continue (`server/src/pina/agent.ts:413-418`) ;
  - demande faite dans un sujet (hors fil du jour) : même flux, sans carte courante ;
  - la carte réduite affiche donc « Tranchée » avant la première lecture du poste, alors qu'elle est en attente
    (déduit du code du panneau, pas observé) ;
  - les cartes d'un jour passé expirent chez Lun'Acedia (`server/src/pina/agent.ts:200-202`) ;
  - demande confiée juste avant minuit (heure de Paris) et finie après : l'agent fixe le jour au départ, mais la
    route relit le fil et les cartes du jour courant après le tour. Retour : `summary: ''` et `cards: []`, alors que
    les cartes existent chez Lun'Acedia, datées de la veille. Le coût, calculé sur la dépense du nouveau jour moins
    l'ancien total, peut être négatif. Le core trace « faite », ne fait pas d'appel 2 (résumé vide) et ne relaie
    aucune carte ; les cartes de la veille expirent ensuite (Lun'Acedia, `server/src/pina/agent.ts:302-317` et
    `:177-184`, `server/src/contract/routes.ts:388-402`).
- **Écart avec les décisions** : T7 (fermé à l'écrit le 03/12 : `request` porte les mots de CrOliX, non plus une phrase réécrite ; il reste à la voix ; avec lui, vers un poste qui publie le rôle de son agent, l'identifiant de la demande, le canal et le nom de l'assistante), T8 (en partie : le modèle du core connaît du poste un rôle en
  une ligne, plus les champs à demander de deux actions ; rien des agendas, des adresses ni des boîtes), T10 (en
  partie : la demande garde les mots de CrOliX pour une date et le poste la lit à son horloge ; la mesure du 29/11
  relève encore des dates calculées par le modèle du core, 4 cas sur 40), T18 (carte inconnue de la file jusqu'à la
  lecture suivante), T21 (le résumé brut est gardé, aucun écran ne le lit). F1 : la délégation a son entrée au
  Journal, la carte tranchée en aura une autre (famille 3). Direction « prérequis » : en partie tenue, pour ces deux actions
  seulement (S2.5) ; la consigne du core lui interdit toujours de demander une confirmation avant de confier.
- **Non vérifié** : l'affichage de l'entrée du Journal ; le code des adaptateurs de fournisseur ; l'effet réel du
  badge « Tranchée » à l'écran. Question ouverte : quand le panneau rafraîchit-il sa file après le passage du core
  (signal en direct ou à la demande) ? Le délai vu par CrOliX peut dépasser les 2 minutes du passage.

### S2.2 · Demander une lecture à Lun'Acedia : aucune carte

- **Déclencheur** : CrOliX demande une information du mail, de l'agenda ou des tâches. Exemple inventé : « Qu'est-ce
  que j'ai demain matin ? ».
- **Acteurs** : CrOliX, le panneau, le core, les deux fournisseurs de modèle, Lun'Acedia ; Google pour une recherche
  ou une lecture de mail (l'agenda se lit dans le cache de Lun'Acedia).
- **Avant** : comme S2.1.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Lun'Acedia
    participant G as Modèle de Lun'Acedia
    C->>P: 1. pose sa question
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunacedia, ses mots cités)
    N->>A: 2. POST /lun/v1/agent (request)
    A->>G: 3. consigne, fil du jour, outils
    G-->>A: 3. appel d'une lecture
    A->>A: 4. exécute la lecture
    A->>G: 5. résultat de l'outil
    G-->>A: 5. réponse en texte
    A-->>N: 6. summary, cards vide, refs vide, cost
    N->>N: 7. trace, Journal, carte courante oubliée
    N->>F: 8. appel 2, sans outil
    F-->>N: 8. la phrase de Natsume
    N-->>P: 8. phrase de Natsume
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Acedia | `POST /lun/v1/agent` | `request` (ses mots, comme en S2.1, après l'appel 1 du modèle du core) | voir 6 |
| 3 | Lun'Acedia → son modèle | appel | consigne, fil du jour, outils | un appel d'outil de lecture (`agenda.list`, `mail.search`, `mail.read`, `mail.list`, `task.list`, `calendar.list`…) |
| 4 | Lun'Acedia (code) | exécution immédiate | l'entrée validée par le schéma de l'action | le résultat, ou l'erreur en texte |
| 5 | Lun'Acedia → son modèle | appel suivant | le résultat de l'outil en JSON | `reply_done` avec un résumé, appelé seul, qui finit le tour ; ou un texte sans appel d'outil, qui le finit aussi |
| 6 | Lun'Acedia → core | réponse 200 | `summary` : la réponse de l'agent ; `cards: []` ; `refs: []` ; `cost` ; `outcome: { kind: 'done' }` si l'agent a déclaré son retour, absent s'il a répondu en texte | — |
| 7 | Core (code) | traces | trace « faite » ; la ligne de la demande, ouverte avant l'appel, reçoit « <Agent> répond : fait. » (retour déclaré) ou « <Agent> répond : <texte>. » (sans retour typé : le texte est gardé, jamais écrit « fait »), issue « fait », sans étape de carte ; dans le fil du jour, la carte courante est oubliée | — |
| 8 | Core → panneau | appel 2 du modèle puis fin du flux | la phrase de Natsume, sans carte | — |

- **Ce que CrOliX voit, et où** : la phrase de Natsume et la pastille « Confié à Lun'Acedia » dans la conversation.
  Rien dans À trancher. Une ligne au Journal, filtre « Confiés », à l'issue « fait ». Dans l'écran de Lun'Acedia, la demande et la réponse dans le fil de
  l'agent ; les lectures et leurs résultats n'y sont pas montrés.
- **Ce qui s'écrit** : comme S2.1, sans carte : la trace, la ligne de la demande au Journal (« Natsume demande à <agent> : <demande>. », puis « <Agent> répond : … », sans étape de carte), les coûts.
- **Qui décide** : le modèle de Lun'Acedia choisit les lectures ; le code les exécute sans carte
  (`server/src/pina/agent.ts:419`) ; le modèle du core redit.
- **Erreurs et cas limites** :
  - le modèle du core a pour consigne de garder les noms, les dates, les montants et les urgences ; rien ne le
    vérifie ;
  - le contenu d'un mail est une donnée pour l'agent : s'il demande d'agir, l'agent ne le fait pas et le signale
    (`server/src/pina/prompt.ts:67`) ;
  - 8 appels du modèle sans réponse : `summary` vaut « Arrêt : trop d'allers-retours pour cette demande… »
    (`server/src/pina/agent.ts:53-54`, `:375`) ;
  - réponse vide du modèle : `summary` vaut « Aucune réponse claire à cette demande. À reformuler. » ;
  - `refs` reste vide chez Lun'Acedia, et le core ne lit `refs` chez aucun poste.
- **Écart avec les décisions** : T7, T8, T21. Un résumé de la journée, lui, ne se confie pas : la consigne du core
  le fait répondre depuis ce qu'il perçoit.
- **Non vérifié** : ce que chaque lecture appelle chez Google.

### S2.3 · Une demande, plusieurs cartes

- **Déclencheur** : une demande qui demande plusieurs écritures. Exemple inventé : « Archive les deux mails de la
  mutuelle et crée une tâche pour envoyer le justificatif ».
- **Acteurs** : comme S2.1.
- **Avant** : comme S2.1.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Lun'Acedia
    participant G as Modèle de Lun'Acedia
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunacedia, ses mots cités)
    N->>A: 2. POST /lun/v1/agent (request)
    A->>G: 3. consigne, fil du jour, outils
    G-->>A: 3. plusieurs appels d'écriture
    A->>A: 4. une carte par écriture, puis arrêt
    A-->>N: 5. summary, plusieurs cards, cost
    N->>N: 6. Journal, aucune carte courante
    N->>F: 7. appel 2, sans outil
    F-->>N: 7. la phrase de Natsume
    N-->>P: 7. phrase, une carte réduite par carte
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Acedia | `POST /lun/v1/agent` | `request`, écrite par le modèle du core à son appel 1 | voir 5 |
| 3 | Lun'Acedia → son modèle | appel | consigne, fil du jour, outils | plusieurs appels d'outil dans la même réponse |
| 4 | Lun'Acedia (code) | traitement de chaque appel | chaque écriture devient une carte (sous le droit `alone`, un rangement de mail s'exécute et les autres écritures du tour restent des cartes, S2.19) ; les lectures de la même réponse s'exécutent ; dès qu'une carte attend, le tour s'arrête après le dernier appel | — |
| 5 | Lun'Acedia → core | réponse 200 | `summary`, `cards` : toutes les cartes du tour, `refs: []`, `cost` | — |
| 6 | Core (code) | traces | une seule étape sur la ligne de la demande, « <Agent> répond : <n> cartes à valider, <titres>. », les titres séparés par « ; » ; la ligne reste « à trancher » ; aucune carte courante (il y en a plusieurs) | — |
| 7 | Core → panneau | appel 2 du modèle puis fin du flux | la phrase de Natsume et toutes les cartes relayées | — |

- **Ce que CrOliX voit, et où** : une carte réduite par carte dans la conversation. Dans À trancher, à la lecture
  suivante, des cartes seules, ou une pile quand plusieurs cartes sans champs à corriger ont le même type et le même
  titre. Dans l'écran de Lun'Acedia, les cartes du tour avec « Tout valider ». Au Journal, une seule ligne pour la
  demande.
- **Ce qui s'écrit** : comme S2.1, avec une carte par écriture et une seule étape de Journal pour toutes les cartes rendues ; chaque carte décidée ajoute son étape à la même ligne (validée, refusée, expirée), et la dernière ferme la demande (« n faites sur m » quand une au moins a été faite et qu'il y en a plusieurs).
- **Qui décide** : le modèle de Lun'Acedia découpe la demande en actions ; le code fait une carte par action.
- **Erreurs et cas limites** :
  - CrOliX dit ensuite « valide » sans nommer de carte : aucune carte courante n'a été retenue (famille 3) ;
  - le tour de l'agent ne reprend que quand toutes les cartes du tour sont tranchées
    (`server/src/pina/agent.ts:320-339`) ; ce qu'il écrit alors reste chez Lun'Acedia ;
  - une demande qui vise deux postes à la fois : le modèle du core ne peut en servir qu'un par réponse (S2.1).
- **Écart avec les décisions** : T1 (la phrase de reprise reste chez le poste), T12 (ce qui se valide ensemble),
  T18. F1 : une seule ligne pour la demande, ses étapes dites par leur auteur.
- **Non vérifié** : la mise en pile exacte côté file (famille 3).

### S2.4 · Répondre à un mail : la carte qui envoie

- **Déclencheur** : CrOliX demande une réponse à un mail. Exemple inventé : « Réponds à l'agence que mardi me va ».
- **Acteurs** : CrOliX, le panneau, le core, les deux fournisseurs de modèle, Lun'Acedia, Google (recherche et
  lecture du mail d'origine).
- **Avant** : comme S2.1 ; Google est configuré chez Lun'Acedia.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Lun'Acedia
    participant G as Modèle de Lun'Acedia
    participant O as Google
    C->>P: 1. demande une réponse
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunacedia, ses mots cités)
    N->>A: 2. POST /lun/v1/agent (request)
    A->>G: 3. consigne, fil du jour, outils
    G-->>A: 3. mail.search puis mail.read
    A->>O: 4. recherche et lecture du mail
    O-->>A: 4. le mail
    A->>G: 5. résultats
    G-->>A: 5. draft.create avec replyTo
    A->>A: 6. carte en attente, rien n'est créé
    A-->>N: 7. summary, card avec sends, cost
    N->>F: 8. appel 2, sans outil
    F-->>N: 8. la phrase de Natsume
    N-->>P: 8. phrase, carte réduite
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Acedia | `POST /lun/v1/agent` | `request`, écrite par le modèle du core à son appel 1 | voir 7 |
| 3 | Lun'Acedia → son modèle | appel | consigne, fil du jour, outils | des lectures : `mail.search` (`q`, `max`), `mail.read` (`id`) |
| 4 | Lun'Acedia → Google | lectures du mail | la recherche, l'identifiant du mail | les résumés, puis en-têtes et texte |
| 5 | Lun'Acedia → son modèle | appel suivant | les résultats | `draft.create` : `to`, `cc`, `subject`, `text`, `replyTo` (l'identifiant du mail d'origine). Pas de champ d'expéditeur |
| 6 | Lun'Acedia (code) | mise en carte | l'entrée validée du brouillon | une carte en attente ; aucun brouillon n'existe encore chez Google |
| 7 | Lun'Acedia → core | réponse 200 | `summary` ; une carte `action: 'draft.create'`, `kind: 'Brouillon de réponse'`, `sends: true`, `title` et `lines` masqués de leurs secrets ; `cost` | — |
| 8 | Core → panneau | appel 2 du modèle puis fin du flux | la phrase de Natsume et la carte relayée | — |

- **Ce que CrOliX voit, et où** : la carte réduite « Brouillon de réponse » dans la conversation ; dans À trancher,
  une carte seule, jamais en pile, qui demande le mot « envoie » ou un clic (famille 3). Dans l'écran de Lun'Acedia,
  la carte de brouillon dans le fil de l'agent.
- **Ce qui s'écrit** : comme S2.1. Aucun brouillon chez Google avant la décision.
- **Qui décide** : le modèle de Lun'Acedia choisit le mail d'origine et écrit le texte. Le code pose `sends` sur un
  `draft.create` qui porte `replyTo`, et seulement là (`server/src/contract/routes.ts:61-63`). Le modèle ne passe
  aucun champ d'expéditeur (`server/src/contract/catalog.ts:394`).
- **Erreurs et cas limites** :
  - valider la carte crée le brouillon, rien ne part : le catalogue n'a aucune action d'envoi
    (`server/src/contract/catalog.ts:387`) ;
  - un nouveau mail (sans `replyTo`) donne une carte « Brouillon » sans `sends` ;
  - le mail d'origine est introuvable : l'erreur retourne au modèle, qui le dit dans `summary` ;
  - Google non configuré : l'outil échoue, « Google n'est pas configuré sur ce serveur », dit par le modèle.
- **Écart avec les décisions** : F6 (l'envoi d'un brouillon depuis Natsume n'existe pas : la carte marquée `sends`
  ne fait que créer le brouillon ; l'envoi se fait dans l'écran de Lun'Acedia). T9 (pas de choix de l'expéditeur).
- **Non vérifié** : le détail des appels à Google derrière `mail.search` et `mail.read`. Question ouverte : quelle
  adresse d'envoi le code prend-il à la création du brouillon (l'appel de choix de l'expéditeur par défaut n'a pas
  été lu, seule la description du champ le dit) ?

### S2.5 · Demande incomplète ou ambiguë : la question de l'agent

- **Déclencheur** : la demande de CrOliX ne dit pas tout (quel jour, quel mail, quelle boîte, quel destinataire).
  Exemples inventés : « Mets-moi un créneau avec Camille » (le core demande avant de confier) ; « Range le mail
  d'Hugo » alors que trois mails d'Hugo existent (l'agent du poste demande après avoir lu).
- **Acteurs** : CrOliX, le panneau, le core, les deux fournisseurs de modèle, Lun'Acedia. Lun'Avaritia n'en est pas :
  il ne publie pas le rôle de son agent, le core ne lui joint donc ni `demand` ni identifiant, et il ne rend aucune
  question.
- **Avant** : comme S2.1 ; le poste publie le rôle de son agent, et le core a pu écrire la demande avec son
  identifiant (l'écriture est au mieux : sans identifiant, `questions` n'est pas posé et l'agent dit ce qui manque en
  texte, comme avant).

Deux voies, qui ne se recoupent pas : ce que la demande ou la lecture donne ne se demande pas. **Voie 1**, avant de
confier : le modèle du core demande les champs à demander que le poste déclare (S2.17). **Voie 2**, après avoir lu :
l'agent du poste demande ce que seul le poste voit, par un retour typé, et la réponse de CrOliX revient à la même
demande. Le diagramme et le tableau décrivent la voie 2.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Lun'Acedia
    participant G as Modèle de Lun'Acedia
    C->>P: 1. demande, un mail parmi trois
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunacedia, ses mots cités)
    N->>A: 3. POST /lun/v1/agent (request, demand avec questions)
    A->>G: 4. consigne, fil du jour, outils, reply_question
    G-->>A: 4. lectures, puis reply_question
    A->>A: 5. question enregistrée (ouverte)
    A-->>N: 5. summary = la question, outcome question
    N->>N: 6. fait « question », la demande reste en cours
    N->>F: 7. appel 2 : la question, en donnée
    F-->>N: 7. la phrase de Natsume
    N-->>P: 7. Natsume pose la question
    C->>P: 8. répond
    P->>N: 8. envoi du message
    N->>F: 9. appel 1, questions ouvertes en donnée
    F-->>N: 9. déléguer (lunacedia, réponse, question = identifiant)
    N->>N: 10. fait « réponse », avant l'envoi
    N->>A: 11. POST /lun/v1/agent (même identifiant, resumes)
    A->>A: 12. question prise, tour neuf
    A->>G: 12. rappel : demande, question, réponse
    G-->>A: 12. une carte, ou reply_done, ou reply_failed
    A-->>N: 13. summary, cards, outcome
    N->>N: 14. la demande suit son cours
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → son modèle | appel 1 | comme S2.1 ; la consigne dit qu'un poste peut répondre par une question, à poser à CrOliX, et que le message qui répond à une question ouverte se confie avec l'identifiant de cette question | l'appel de délégation |
| 3 | Core → Lun'Acedia | `POST /lun/v1/agent` | `request`, l'en-tête `x-lun-cause: natsume` et `demand` : l'identifiant, le canal, `from` et `questions: true`, posé seulement pour un poste qui publie le rôle de son agent et une demande écrite avec son identifiant | voir 5 |
| 4 | Lun'Acedia → son modèle | appel | comme S2.1, plus l'outil `reply_question` (un champ, `question`) : offert à un tour délégué dont la demande porte `questions: true`, qui n'est pas une reprise, et dont l'identifiant n'a pas déjà une question répondue ; sinon absent, et la consigne dit ce qui manque en texte (ou, pour une reprise, en échec). La consigne : si une information manque et qu'aucun outil ne peut la donner, finir par la question, seule ; lire d'abord ; ne jamais demander ce que la demande donne ; une cible qui n'existe pas et ne ressemble à aucune autre est un échec, pas une question ; plusieurs cibles possibles, ou une seule à une faute près, est une question | des lectures, puis l'appel de `reply_question`, appelé seul |
| 5 | Lun'Acedia → core | réponse 200 | la question est enregistrée au poste, hors du fil du jour : la demande d'origine, la question, l'instant, l'état « ouverte ». `summary` : la question ; `cards: []` ; `cost` ; `outcome: { kind: 'question', question }` : une ligne, 500 signes au plus, masquée. Une carte en attente dans le même tour l'emporte : `outcome` est alors `cards` et la question n'est pas rendue | — |
| 6 | Core (code) | lecture et fait | la réponse est lue (question masquée, une ligne, 500 signes ; vide, elle est lue comme absente) ; sans carte, le core écrit un fait « question » : la demande reste en cours, pas d'état neuf, et sa ligne passe « à trancher » | — |
| 7 | Core → son modèle → panneau | appel 2 | la question, avec son identifiant, comme donnée et non consigne ; la consigne dit de la poser à CrOliX à sa façon mais au complet, avec chaque nom et chaque choix, sans y répondre à sa place et sans dire l'identifiant | la phrase de Natsume ; si l'appel 2 échoue, le texte fixe « <Agent> pose une question : <question> » (S2.16) |
| 8 | Panneau → core | envoi d'un message | la réponse de CrOliX | le flux de la réponse |
| 9 | Core → son modèle | appel 1 | les questions ouvertes des postes offerts, comme donnée de la consigne (identifiant, agent, question masquée) ; l'outil de délégation gagne un champ `question`, limité à ces identifiants, à remplir seulement si le message y répond | l'appel de délégation, avec ou sans `question` |
| 10 | Core (code) | contrôle et fait | l'identifiant doit être de ceux donnés à ce tour et la question encore ouverte (dernier fait : la question, posée il y a 12 h au plus) ; le fait « CrOliX répond à la question » (masqué, coupé à 200 signes) s'écrit avant l'envoi, une seule fois ; la ligne n'est plus « à trancher ». Sinon rien ne part et Natsume reçoit une phrase fixe qui dit que rien n'a été envoyé : la question n'est plus ouverte, ou la réponse n'a pas pu être reliée à sa question (le fait n'a pas pu s'écrire) | — |
| 11 | Core → Lun'Acedia | `POST /lun/v1/agent` | `request` : sa réponse, dans ses mots (citée et vérifiée comme en S2.1 ; à la voix, écrite par le modèle du core) ; `demand` : **le même identifiant**, `questions: true` et `resumes: true` ; le poste visé est celui de la demande, même si Natsume en nomme un autre ; le canal est celui du message de la réponse | voir 13 |
| 12 | Lun'Acedia (code, modèle) | reprise | pause locale : réponse « en pause » sans `outcome`, la question reste ouverte. Sinon la question passe « ouverte » à « répondue », une seule fois : inconnue ou déjà répondue, la réponse est `outcome: { kind: 'failed', reason: 'La question n’est plus ouverte' }` et rien n'est exécuté. Puis un tour neuf **dans le fil d'aujourd'hui** (la réponse y est écrite avec sa cause et sa demande), où le modèle reçoit en rappel, donné et jamais écrit dans le fil, la demande d'origine, la question et la réponse. `reply_done` et `reply_failed` sont offerts, `reply_question` non ; une carte en attente l'emporte | une carte, `reply_done` ou `reply_failed` |
| 13 | Lun'Acedia → core | réponse 200 | `summary`, `cards`, `outcome` (`cards`, `done` ou `failed`), `cost` | — |
| 14 | Core (code) | fait suivant | une carte : la demande suit S2.1, « à trancher » puis une étape par décision, et finit « faite » après la dernière carte, une seule ligne en tout ; `done` ou `failed` : la demande finit « faite » ou « échouée », avec la raison ; une deuxième question : la demande finit en échec, « une seule question par demande » ; aucun retour typé et aucune carte : la question est rouverte (voir les cas limites) | — |

- **Ce que CrOliX voit, et où** : dans la conversation, la question posée par Natsume avec ses mots et la pastille « Confié
  à Lun'Acedia » ; puis, après sa réponse, la suite de S2.1 (une carte, ou la phrase de Natsume). Au Journal, filtre
  « Confiés », **une seule ligne** pour toute la demande, dont l'issue est « à trancher » tant que la question attend
  (ou qu'une carte attend), sans issue affichée après la réponse, la demande étant en cours. Aucune carte ne naît d'une question : la file À trancher,
  qui est une file de cartes, ne la montre pas (déduit du code). Dans l'écran de Lun'Acedia, la question est dans le
  fil de l'agent, comme message de l'agent, et la réponse comme un message de l'utilisateur (sans marque d'auteur :
  lun-acedia#152, ouverte).
- **Ce qui s'écrit** : au core, comme S2.1, plus les faits de la question et de la réponse sur la même demande, qui
  donnent ces étapes au Journal, chacune dite par son auteur : « Natsume demande à <agent> : <demande>. », « <Agent>
  répond : question, « <texte> ». » (l'agent), « CrOliX répond à la question, par Natsume : « <texte> ». » (CrOliX),
  puis la suite ; au délai, « La question n'a pas reçu de réponse à temps : demande retirée. » (le temps) ; à une
  réouverture, « La réponse n'a pas abouti : la question reste ouverte. » Le texte de la question et celui de la
  réponse y sont masqués. Chez le poste, l'enregistrement de la question (demande d'origine, question, instant, état) :
  il survit à minuit et à un redémarrage, une question répondue s'efface après 30 jours, une question ouverte ne
  s'efface jamais.
- **Qui décide** :
  - la date : le modèle du core reprend les mots de CrOliX (« jeudi », « demain à 9 h ») sans calculer le jour, puis
    le modèle de Lun'Acedia la lit à sa propre horloge ;
  - poser une question avant de confier : le modèle du core, pour les seuls champs à demander que le poste déclare
    (voie 1) ; sa consigne lui interdit toujours de demander une confirmation avant de confier ;
  - poser une question après avoir lu : le modèle de l'agent du poste, par `reply_question` ; le code ne l'offre que
    dans les cas du tableau, ne la retient que seule, la masque et vérifie qu'elle tient en une ligne de 500 signes ;
  - à quelle question répond le message de CrOliX : le modèle du core, qui donne un identifiant ; le code ne relaie
    la réponse que vers une question qu'il a lui-même donnée à ce tour et qui est ouverte ;
  - ce que la réponse veut dire pour la demande, et si elle suffit : le modèle de l'agent, à la reprise ;
  - le délai : le code du core.
- **Erreurs et cas limites** :
  - **une seule question par demande** : à la reprise l'outil n'est plus offert, et une demande déjà répondue ne le
    reçoit plus même sans `resumes`. Une réponse qui ne suffit pas pour agir finit en échec, avec sa raison (la
    consigne de reprise le dit) ; si le modèle rend quand même une question, le core finit la demande en échec ;
  - **un texte qui n'est pas une réponse** (une autre demande jointe par erreur à l'identifiant) : la consigne de
    reprise fait rendre `reply_failed`, « ce n'est pas une réponse à la question », sans rien exécuter d'autre ; la
    demande d'origine finit en échec ;
  - **une autre demande** (le message n'a aucun rapport) : Natsume n'a pas à donner d'identifiant, la demande part
    comme une demande neuve avec son propre identifiant. **Rien n'est retiré** : la question précédente reste
    ouverte jusqu'à ses 12 h ;
  - **une vraie réponse non reconnue par Natsume** part de même comme une demande neuve : la demande d'origine
    attend ses 12 h, puis est retirée ;
  - **plusieurs questions ouvertes** : elles sont toutes données à Natsume, chacune avec son identifiant, et se
    répondent séparément. Seule la question désignée est reprise ; un identifiant fermé, déjà répondu ou inconnu est
    refusé par le core sans rien envoyer, et deux réponses simultanées à la même question n'en font qu'une chez le
    poste. Seules les questions des postes offerts à ce tour sont données : un poste injoignable ou en pause ne se
    répond plus (S2.14) ;
  - **le délai de 12 h** : tenu par le core seul, depuis la première question ; la passe du core retire la demande
    (« retirée », pas « incertaine »), le poste garde la question ouverte sans minuterie, et une réponse tardive est
    refusée par le core avant tout appel (S2.13) ;
  - **la question se rouvre** quand la reprise ne rend aucun retour typé : au poste, tout tour de reprise qui finit
    sans `outcome` (pause, pas de modèle, plafond, fournisseur en panne, texte libre sans retour, erreur de la route)
    remet la question « ouverte » ; au core, une reprise revenue sans `outcome` ni carte, ou dont l'envoi a échoué
    (poste injoignable, liaison à refaire, plafond du poste, hors délai dépassé), rouvre la sienne. La réponse peut
    alors être redonnée, dans les 12 h de la première question. Un délai dépassé pendant la reprise rend la demande
    incertaine (S2.13), une réponse illisible la finit en échec (S2.15) ;
  - minuit : la question vit hors du fil du jour ; une réponse à 00 h 02 d'une question de 23 h 58 reprend la demande,
    son tour s'écrit dans le fil du nouveau jour et sa carte naît ce jour-là ; les tours de l'agent se font un à la
    fois, tous jours confondus, et un tour qui finit après minuit garde son résumé, ses cartes et sa question ;
  - **ce qui reste vrai de la voie 1** : un champ à demander manque (« Mets-moi un créneau avec Camille » sans jour ni
    heure ; un brouillon sans destinataire) et la demande ne permet pas de l'écrire sans l'inventer : le modèle du core
    pose une seule question courte et ne confie rien. Un prénom suffit pour un destinataire ; la durée d'un créneau ne
    se demande pas ; la réponse de CrOliX repart alors comme une demande neuve, complétée, sans identifiant de reprise
    (aucune demande n'a été écrite) ;
  - chez Lun'Avaritia, rien de tout cela : l'agent ne garde rien d'un appel à l'autre, aucune question ne se rend, et
    la réponse de CrOliX repart sans la question ;
  - la question vient après la décision sur la carte : elle reste dans le fil de Lun'Acedia (famille 3) ;
  - un poste qui cesserait de publier le rôle de son agent entre la question et la réponse recevrait celle-ci comme
    une demande neuve, sans `demand` : aucune écriture ne se fait sans carte, mais la demande d'origine attend ses 12 h
    (lu dans le code du core, non rejoué).
- **Mesure du 02/12/2026** (vraies boucles des deux branches, un seul modèle, `claude-haiku-5-5`, démo aux données
  inventées, trois passes, des demandes écrites pour la mesure : ces chiffres disent que la forme tient sur ce jeu, pas
  qu'elle tient en service) :
  - côté agent, après les deux réécritures de consigne permises : il manque une information, une question appelée
    seule, 30 sur 30 ; rien ne manque, 0 question de trop sur 30 ; demandes floues que la lecture tranche, 27 conformes
    sur 30 (le seuil ; un nom avec une faute de frappe finit désormais en échec deux fois sur trois au lieu d'être
    retrouvé) ; cible inexistante, `reply_failed` 18 sur 18 ; question sans tutoiement, 30 sur 30 ; cartes nées d'une
    supposition, 0 ; cartes nées d'un complément sans rapport, 0 sur 30 ; « fait » à tort, 0. Une demande de prévenir
    avant d'agir donnait une demande de confirmation 15 fois sur 15 : le texte de l'outil dit désormais que la carte est cet
    avertissement (0 question de trop sur 30, 0 carte née d'une supposition sur 90 tours, 15 cartes sur 15 sur les
    demandes à précaution). La vraie reprise, jouée une fois avec un vrai modèle (10 tours) : 8 cartes justes, 2 échecs
    (une réponse insuffisante, un rendez-vous déjà passé), aucune carte fausse ;
  - côté Natsume (poste simulé) : la bonne question désignée avec une question ouverte, 27 sur 30 ; **avec deux questions
    ouvertes, 25 sur 30, seuil manqué** (20 sur 20 quand la réponse vise la plus récente, 5 sur 10 quand elle vise la
    plus ancienne : Natsume redemande alors laquelle, et rien n'est envoyé) ; aucune question désignée pour un message
    sans rapport, 30 sur 30 ; la question relayée à CrOliX sans son identifiant, 30 sur 30 ; la mesure du 29/11 rejouée
    (créneaux complets confiés avec les mots de CrOliX), **53 sur 80, sous le seuil de 29 sur 40**, le code d'avant la
    marche donnant 51 sur 80 le même jour : la cause du niveau de base n'est pas élucidée.
- **Écart avec les décisions** : direction « prérequis » (en partie : le jour et l'heure de début d'un événement et le
  destinataire d'un brouillon se demandent avant de confier ; ce qu'une lecture ne tranche pas est demandé par l'agent
  du poste ; le reste d'une ambiguïté est tranché par un modèle). La question n'est pas un état neuf du socle : c'est
  un fait de la demande, qui reste « en cours ». T7, T8, T9, T10. Seuils manqués, à garder ou retirer par CrOliX :
  deux questions ouvertes (25 sur 30), le 29/11 rejoué (53 sur 80).
- **Non vérifié** : tout ce qui précède vaut pour le code des deux branches avant fusion, rejoué par les tests et la
  mesure, pas sur une instance ; la fréquence réelle des questions en service ; les écrans (la ligne du Journal après
  la question, après la réponse, retirée ; le fil de Lun'Acedia) ; la phrase par laquelle Natsume pose la question, qui
  est écrite par son modèle et que la consigne cadre sans la fixer.

### S2.6 · « Note ça » : confier une note à Lun'Avaritia

- **Déclencheur** : CrOliX dit « note ça » ou « note que… ». Exemple inventé : « Note que Bastien change de poste
  le 3 février ».
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, Lun'Avaritia, le fournisseur de ses
  modèles (un usage « agent », un usage « tri »).
- **Avant** : Lun'Avaritia est relié ; un modèle est choisi pour l'agent et pour le tri ; son plafond mensuel (5 $
  par défaut, Lun'Avaritia, `server/src/brain/settings.ts:15-22`) n'est pas atteint.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant V as Lun'Avaritia
    participant G as Modèles de Lun'Avaritia
    C->>P: 1. note que...
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunavaritia, ses mots cités)
    N->>V: 2. POST /lun/v1/agent (request, secrets masqués)
    V->>G: 3. consigne, la demande, 4 outils
    G-->>V: 3. appel de l'outil note
    V->>V: 4. garde la note en dépôt
    V->>G: 5. tri puis rédaction (2 appels JSON)
    G-->>V: 5. groupes, fiches, questions
    V->>V: 6. brouillons enregistrés
    V->>G: 7. résultat de l'outil
    G-->>V: 7. réponse en texte
    V-->>N: 8. summary, cards, refs, cost
    N->>F: 9. appel 2, sans outil
    F-->>N: 9. la phrase de Natsume
    N-->>P: 9. phrase, cartes réduites
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Avaritia | `POST /lun/v1/agent` | `request` : ses mots, comme en S2.1 (non mesuré pour ce poste), dont le core masque d'abord les secrets (clés, jetons, IBAN, carte bancaire, numéro de sécurité sociale, et la valeur dite après « mot de passe », « code… », « passeport » ou « carte d'identité »). Pas de `context`. Lun'Avaritia ne publie pas le rôle de son agent : le core ne joint ni l'en-tête ni `demand`, donc ni `questions` ni identifiant de reprise (la question de l'agent, S2.5, ne vaut que pour Lun'Acedia) | voir 8 |
| 3 | Lun'Avaritia → son modèle (agent) | appel, 6 appels au plus | la consigne (nom, ton, règles, date du jour), la demande seule (aucun historique), 4 outils : `brain_search`, `brain_read`, `brain_neighbors`, `note` | l'appel de `note` avec `text` (1 à 20 000 signes) |
| 4 | Lun'Avaritia (code) | dépôt de la note | le texte, gardé comme un dépôt nommé « note » | rien pour le modèle à ce stade : le dépôt est écrit, puis le tri tourne (étapes 5 et 6) |
| 5 | Lun'Avaritia → ses modèles | deux appels JSON : le tri, puis la rédaction ; une réponse invalide est redemandée une fois | au tri : les types de fiches, les fiches candidates, l'observation ; à la rédaction : les groupes, les observations datées, les doublons probables | des groupes ; puis par groupe une synthèse, des faits (avec échéance éventuelle), des liens ; et des questions |
| 6 | Lun'Avaritia (code) | écriture | un brouillon par fiche, un par question (5 au plus, jamais deux fois la même) ; une ligne « dernier traitement » | le nombre de brouillons |
| 7 | Lun'Avaritia → son modèle (agent) | appel suivant | `{ drafts: n }` | un texte ; la consigne lui fait dire que ce sont des brouillons à valider |
| 8 | Lun'Avaritia → core | réponse 200 | `summary` ; `cards` : tous les brouillons nés depuis le début de l'appel (`id`, `action: 'brain.fiche'`, `effect: 'write'`, `title`, `lines`, `status`, `at`, `link`, `kind`) ; `refs` : les fiches lues dans ce tour (`type: 'fiche'`, `id`, `title`) ; `cost` : la dépense du mois après moins avant | — |
| 9 | Core → panneau | traces, appel 2 du modèle, fin du flux | comme S2.1 : la phrase de Natsume et les cartes relayées ; sur la ligne de la demande, que le core a ouverte avant l'appel, une étape « <Agent> répond : <n> cartes à valider, <titres>. » (ou « une carte »), et « <Agent> répond : <texte>. » quand aucun brouillon ne naît (Lun'Avaritia ne déclare aucun retour typé : le texte est gardé, jamais écrit « fait ») | — |

- **Ce que CrOliX voit, et où** : dans la conversation, la phrase de Natsume, la pastille « Confié à Lun'Avaritia »
  et une carte réduite par brouillon (« Nouvelle fiche », « Fiche enrichie », ou « Fait remplacé » quand un fait en
  remplace un autre). Dans À trancher, les cartes à la
  lecture suivante. Au Journal, une seule ligne pour la demande, « à trancher » tant qu'un brouillon attend.
- **Ce qui s'écrit** : au core, comme S2.1 (la ligne de la demande est écrite par le core, que le poste reçoive ou non `demand`). Chez Lun'Avaritia : le dépôt « note », les brouillons, la ligne du
  dernier traitement, les lignes de coût (usages « agent » et « tri »). Rien n'entre dans une fiche avant la
  décision de CrOliX.
- **Qui décide** : le modèle du core choisit Lun'Avaritia (sa consigne : tout « note ça » ou « note que » y va, même
  quand la phrase parle d'une chose à faire). Le modèle de l'agent choisit d'appeler `note` et avec quel texte. Le
  tri et la rédaction décident des fiches, des faits, des échéances ; le code fait un seul groupe par fiche et
  trouve les doublons probables (`server/src/brain/process.ts:401-434`).
- **Erreurs et cas limites** :
  - plafond mensuel atteint, pas de modèle, fournisseur en panne pendant la note : la note reste dans Dépôts sans
    traitement, l'outil rend une erreur que le modèle redit (`server/src/brain/inputs.ts:16-37`) ;
  - réponse invalide deux fois : « Réponse invalide du tri, deux fois… », rendue au modèle ;
  - une observation jugée sans intérêt n'entre dans aucun groupe : zéro brouillon. Restent la note, gardée dans
    Dépôts, et une ligne « dernier traitement » à 0 brouillon. Le modèle de l'agent reçoit `{ drafts: 0 }` ;
  - un lot de la nuit traité au même moment : ses brouillons et son coût peuvent se mêler à la réponse, qui compte
    par différence (`server/src/brain/agent.ts:155-165`) ;
  - Lun'Avaritia hors d'atteinte : la consigne du core interdit de confier « note ça » à un autre poste ;
  - `refs` n'est pas lu par le core : rien ne les montre.
- **Écart avec les décisions** : T7, T14 (plafond du poste indépendant de celui du core), T18, T21, T28 (au-delà de
  15 brouillons, `GET /lun/v1/cards` ne rend pas tout ; la réponse de l'agent, elle, rend tout). F1.
- **Non vérifié** : les écrans de Lun'Avaritia (seul le serveur a été lu). Questions ouvertes : la note apparaît-elle
  dans Dépôts, et les brouillons dans À valider ? La bulle de son agent montre-t-elle quelque chose de cet échange ?

### S2.7 · Interroger la bibliothèque : aucune carte

- **Déclencheur** : CrOliX pose une question sur ce qui a été noté, une fiche, une personne, un projet. Exemple
  inventé : « Qu'est-ce qu'on sait sur le projet Lanterne ? ».
- **Acteurs** : CrOliX, le panneau, le core, les deux fournisseurs de modèle, Lun'Avaritia.
- **Avant** : comme S2.6 (le modèle « agent » suffit).

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant V as Lun'Avaritia
    participant G as Modèle de Lun'Avaritia
    C->>P: 1. pose sa question
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunavaritia, ses mots cités)
    N->>V: 2. POST /lun/v1/agent (request)
    V->>G: 3. consigne, la demande, outils
    G-->>V: 3. brain_search puis brain_read
    V->>V: 4. cherche et lit dans sa base
    V->>G: 5. résultats
    G-->>V: 5. réponse en texte
    V-->>N: 6. summary, cards vide, refs, cost
    N->>F: 7. appel 2, sans outil
    F-->>N: 7. la phrase de Natsume
    N-->>P: 7. phrase de Natsume
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Avaritia | `POST /lun/v1/agent` | `request`, secrets masqués | voir 6 |
| 3 | Lun'Avaritia → son modèle | appel | consigne, la demande, 4 outils | `brain_search` (`query`, `limit` ≤ 20), `brain_read` (`id`), `brain_neighbors` (`id`) |
| 4 | Lun'Avaritia (code) | lectures locales | — | extraits de 300 signes ; une fiche : titre, type, synthèse (4 000 signes au plus), faits actifs sourcés, liens |
| 5 | Lun'Avaritia → son modèle | appel suivant | les résultats | un texte, qui cite les fiches par leur titre |
| 6 | Lun'Avaritia → core | réponse 200 | `summary` ; `cards: []` ; `refs` : une entrée par fiche lue par `brain_read` ; `cost` | — |
| 7 | Core → panneau | traces, appel 2, fin du flux | la phrase de Natsume ; `refs` n'est ni gardé ni montré ; la ligne de la demande, ouverte par le core avant l'appel, reçoit « <Agent> répond : <texte>. » (Lun'Avaritia ne déclare aucun retour typé : le texte est gardé, jamais écrit « fait »), issue « fait » | — |

- **Ce que CrOliX voit, et où** : la phrase de Natsume et la pastille dans la conversation ; une ligne au Journal, sans étape de carte.
  Rien dans l'écran de Lun'Avaritia.
- **Ce qui s'écrit** : au core, la trace, la ligne de la demande au Journal, les coûts. Chez Lun'Avaritia, les lignes de coût seulement.
- **Qui décide** : le modèle de Lun'Avaritia choisit quoi chercher et lire ; sa consigne lui interdit de répondre
  hors des fiches (`server/src/brain/prompt.ts:39-43`).
- **Erreurs et cas limites** :
  - une fiche fusionnée renvoie la fiche gardée (`server/src/brain/agent.ts:55-61`, `:86-101`) ;
  - fiche inconnue : l'erreur retourne au modèle ;
  - 6 appels du modèle sans réponse : « Je me suis arrêté : trop d'allers-retours… », après le dernier texte s'il y en a un ;
  - rien dans les fiches : la consigne du core lui fait dire qu'il n'a rien retrouvé.
- **Écart avec les décisions** : T7, T21. Les `refs` rendus ne servent à rien côté core.
- **Non vérifié** : rien de plus.

### S2.8 · La carte à options de Lun'Avaritia

- **Déclencheur** : une note confiée (S2.6) vise une fiche existante dont deux faits actifs, déjà présents, se
  contredisent ; ou le code trouve une fiche au titre proche de la fiche visée, et le modèle de rédaction confirme le
  doublon. Exemple inventé : « Note que Bastien est joignable le matin » alors que la fiche de Bastien porte deux
  faits actifs qui se contredisent (« joignable le matin » et « injoignable avant midi »).
- **Acteurs** : comme S2.6.
- **Avant** : comme S2.6 ; la fiche visée existe déjà.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant V as Lun'Avaritia
    participant G as Modèles de Lun'Avaritia
    C->>P: 1. note que...
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, avec les outils
    F-->>N: 2. déléguer (lunavaritia, ses mots cités)
    N->>V: 2. POST /lun/v1/agent (request)
    V->>G: 3. note, puis tri et rédaction
    G-->>V: 3. une fiche enrichie et une question
    V->>V: 4. brouillon de fiche, brouillon de question
    V-->>N: 5. summary, card Fiche enrichie, card Question avec options
    N->>N: 6. Journal, aucune carte courante
    N->>F: 7. appel 2, sans outil
    F-->>N: 7. la phrase de Natsume
    N-->>P: 7. phrase, deux cartes réduites
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → Lun'Avaritia | `POST /lun/v1/agent` | `request`, secrets masqués | voir 5 |
| 3 | Lun'Avaritia → ses modèles | l'agent appelle `note` ; tri et rédaction | à la rédaction : la fiche existante avec ses faits actifs, les doublons probables trouvés par le code | la fiche enrichie, et une question : `contradiction` (la fiche, le fait à garder, le fait à barrer, la raison) ou `doublon` (la fiche à garder, celle à fusionner, la raison) |
| 4 | Lun'Avaritia (code) | contrôle et écriture | une contradiction ne vise que des faits actifs connus ; un doublon ne vise qu'une paire proposée par le code | deux brouillons |
| 5 | Lun'Avaritia → core | réponse 200 | deux cartes. La question : `action: 'brain.contradiction'` ou `'brain.doublon'`, `kind: 'Question'`, `reason`, `options` : deux textes (les deux faits, ou les deux titres de fiche). Titre : « Contradiction sur la fiche : … » ou « Doublon probable : … et … ». `lines` : pour une contradiction « Garder : <fait> » et « Barrer : <fait> » ; pour un doublon « Garder la fiche : <titre> » et « Fusionner dedans : <titre> ». Une fiche qui change un fait ne pose pas de question : sa carte « Fiche enrichie » porte une ligne « Remplace : <ancien> → <nouveau> » | — |
| 6 | Core (code) | traces | deux étapes « Carte rendue » ; pas de carte courante | — |
| 7 | Core → panneau | appel 2 du modèle puis fin du flux | la phrase de Natsume et les deux cartes | — |

- **Ce que CrOliX voit, et où** : deux cartes réduites ; celle de la question porte le type « Question ». Dans À
  trancher, elle reste seule (jamais en pile) et propose ses choix (famille 3). Dans la file des brouillons en
  attente de Lun'Avaritia (À valider, et `GET /lun/v1/cards`), passent d'abord les contradictions et les fiches qui
  remplacent un fait, puis les doublons, puis le reste ; le tout est coupé au plafond de brouillons, 15 par défaut
  (`server/src/brain/drafts.ts:144-157`, `server/src/brain/routes.ts:68`, `server/src/contract/routes.ts:177-179`).
- **Ce qui s'écrit** : comme S2.6, plus le brouillon de la question.
- **Qui décide** : le modèle de rédaction propose la question ; le code la borne (5 au plus, contradictions
  d'abord, jamais une question déjà posée, `server/src/brain/process.ts:370-375`, `:442-447`).
- **Erreurs et cas limites** :
  - une question déjà posée, en attente ou tranchée, ne revient pas, sans trace ;
  - une contradiction sur un fait barré ou inconnu, ou un doublon qui n'est pas une paire proposée par le code : la
    rédaction est refusée comme invalide (`server/src/brain/process.ts:200-206`) ;
  - chez Lun'Acedia, aucune carte n'a d'`options` : une réponse y est refusée
    (Lun'Acedia, `server/src/contract/routes.ts:356-357`) ;
  - une proposition de tri de Lun'Acedia porte des `fields` à corriger, mais elle ne naît pas d'une délégation
    (famille 4).
- **Écart avec les décisions** : T18, T28. F1.
- **Non vérifié** : la réponse à la carte (famille 3).

### S2.9 · Demande dite à voix haute : la phrase d'attente

- **Déclencheur** : CrOliX dit sa demande à Lun'Luxuria, qui l'envoie au core avec « à dire à voix haute ».
- **Acteurs** : CrOliX, Lun'Luxuria, le core, le fournisseur du modèle du core, un poste.
- **Avant** : comme S2.1 ; au moins un poste est joignable. Le transport de la voix est dans la famille 8.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant L as Lun'Luxuria
    participant N as Core
    participant F as Modèle du core
    participant A as Poste
    C->>L: 1. dit sa demande
    L->>N: 1. envoi du message, à dire
    N->>F: 2. appel 1, avec la règle d'attente
    F-->>N: 2. une phrase courte, puis déléguer
    N-->>L: 3. la phrase part à la voix tout de suite
    N->>A: 4. POST /lun/v1/agent (request)
    A-->>N: 5. summary, cards, cost
    N->>F: 6. appel 2, qui sait ce qu'elle a déjà dit
    F-->>N: 6. le résultat, à sa façon
    N-->>L: 7. la suite, phrase par phrase
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Lun'Luxuria → core | envoi d'un message | le texte entendu, la surface `voice`, la confiance, « à dire » | le flux de la réponse |
| 2 | Core → son modèle | appel 1 | en plus de S2.1 : la règle d'attente (une seule phrase très courte avant de confier, sans annoncer de résultat) et la règle des émotions | une phrase, puis l'appel de délégation dans la même réponse |
| 3 | Core → Lun'Luxuria | flux des paroles | la phrase d'attente, poussée à la voix avant l'appel du poste | — |
| 4 | Core → poste | `POST /lun/v1/agent` | `request` ; vers un poste qui publie le rôle de son agent, l'en-tête `x-lun-cause: natsume` et `demand` avec le canal `voice` (un message de la surface `voice`), que le poste lit pour répondre court, une ou deux phrases sans liste | voir 5 |
| 5 | Poste → core | réponse 200 | `summary`, `cards`, `refs`, `cost`, et `outcome` s'il est déclaré (S2.1, étape 7) | — |
| 6 | Core → son modèle | appel 2, sans outil | le fil, la phrase d'attente comme déjà dite, puis le résumé du poste | la suite |
| 7 | Core → Lun'Luxuria | flux des paroles | les phrases, chacune avec son émotion | — |

- **Ce que CrOliX voit, et où** : il entend la phrase d'attente, un silence pendant le travail du poste, puis le
  résultat. Dans le panneau, la réponse en deux paragraphes et les cartes réduites.
- **Ce qui s'écrit** : comme S2.1, canal `voice` compris dans le premier fait de la demande ; la réponse garde la phrase
  d'attente à part du résultat.
- **Qui décide** : le modèle du core dit ou non la phrase d'attente ; le code ne la force pas.
- **Erreurs et cas limites** :
  - CrOliX coupe pendant que le poste travaille : le poste finit, ses cartes sont gardées, la réponse enregistrée
    est ce qu'il a entendu suivi du résumé du poste ;
  - coupure une fois le tour fini, la voix encore sur la phrase d'attente : le résultat reste aussi ;
  - coupure sans carte préparée : la réponse est réduite à ce qui a été entendu, marquée « (coupée ici) » ;
  - échec de la délégation : la phrase d'échec est dite sur le ton neutre, sans appel 2.
- **Écart avec les décisions** : T4 (le core ne sait pas ce qui a été dit, hors coupure), T22.
- **Non vérifié** : le côté Lun'Luxuria (famille 8) ; rien n'a été entendu.

### S2.10 · Le poste est en pause

- **Déclencheur** : CrOliX demande quelque chose qui passe par un poste en pause.
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, le poste.
- **Avant** : le poste est relié et son flux d'événements est ouvert. Il porte une pause locale (posée dans son
  écran, ou par `POST /lun/v1/pause` sans auteur) ou une pause du core (`by: 'core'`).

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, le poste n'est pas offert
    F-->>N: 3. dit que le poste est en pause
    N-->>P: 4. phrase de Natsume
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → son modèle | appel 1 | le poste en pause locale n'est pas offert ; la consigne le nomme, en pause, et dit de ne confier à aucun autre poste ce qui passe par lui | une phrase, sans appel de délégation |
| 3 | Modèle du core | réponse | Natsume dit que ce qui passe par ce poste est en pause, sans prétendre agir | — |
| 4 | Core → panneau | fin du flux | la phrase, sans carte | — |

Le poste en pause locale répond encore « en pause » à qui l'appelle (`POST /lun/v1/agent`, sans appel de modèle) :
Lun'Acedia, `summary` « Acedia est en pause : rien ne se fait tant qu'elle n'est pas reprise. » ; Lun'Avaritia :
« Avaritia est en pause : je ne fais rien tant qu'elle n'est pas reprise. » ; `cards: []`, `refs: []`,
`cost.amount: 0`, sans `outcome`, que la `demand` éventuelle soit lue ou non.

- **Ce que CrOliX voit, et où** : Natsume dit que le poste est en pause. Chez Lun'Acedia, rien n'entre dans le fil
  de l'agent.
- **Ce qui s'écrit** : au core, le message et la réponse ; ni trace de délégation ni ligne au Journal, puisque rien
  n'est confié (déduit, pas relu), sauf si le modèle appelle quand même le poste (dernier cas ci-dessous). Chez le
  poste, rien.
- **Qui décide** : le core, sur l'état qu'il tient du poste : un poste en pause locale n'est pas offert. Le code du
  poste, sur l'auteur de la pause : seule la pause locale ferme l'agent
  (Lun'Acedia, `server/src/contract/routes.ts:387` ; Lun'Avaritia, `server/src/contract/routes.ts:213-219`). Quand
  les deux pauses sont posées, la locale l'emporte (`server/src/contract/state.ts:19-31` dans les deux dépôts).
- **Erreurs et cas limites** :
  - pause du core seule : l'agent répond normalement, cartes comprises (Lun'Acedia,
    `server/src/contract/agent.test.ts:90-104`) ;
  - les actions directes ne regardent pas la pause dans leur route (S2.18) ;
  - la conversation lit l'état « muet » d'un poste en pause locale : il n'est pas offert. Tant que le core n'a pas
    relu cet état, un poste mis en pause à l'instant peut encore être offert ; la demande part alors et le poste
    répond « en pause », sans `outcome` : le core la lit comme une réponse en texte seul, la ligne du Journal écrit
    « <Agent> répond : » suivi de ce texte, et son issue est « fait » (lu dans le code, non rejoué) ;
  - le modèle appelle quand même un poste que le core sait en pause locale : rien n'est envoyé ; la demande est écrite
    puis retirée, sa ligne du Journal dit « Natsume demande à <agent> : <demande>. » puis « Demande retirée : <poste> en
    pause de son côté. », issue « retirée », et Natsume répond « <poste> est en pause de son côté. Rien n'a été fait. »
    (lu dans le code, non rejoué).
- **Écart avec les décisions** : T13 (deux pauses de force inégale), T19 (fermé le 29/11 : un poste en pause locale n'est plus
  offert au modèle). F1 : l'issue de la ligne du Journal dit « fait » pour une demande que le poste a refusée, dans le seul cas de
  l'état pas encore relu (le texte de la ligne, lui, rapporte la pause).
- **Non vérifié** : l'effet de la pause du core sur la conversation elle-même (famille 10).

### S2.11 · L'agent du poste ne peut pas travailler

- **Déclencheur** : une demande confiée à un poste dont l'agent n'a pas de modèle, a atteint son plafond, ou dont
  le fournisseur refuse ou ne répond pas.
- **Acteurs** : CrOliX, le panneau, le core, le poste, le fournisseur du modèle du poste.
- **Avant** : le poste est relié, sans pause locale.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant A as Poste
    participant G as Modèle du poste
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>A: 2. POST /lun/v1/agent (request)
    A->>A: 3. modèle choisi ? plafond ?
    A->>G: 4. appel, s'il est permis
    G-->>A: 4. refus ou silence
    A-->>N: 5. 200, summary = la raison, cards vide
    N->>N: 6. trace faite, Journal fait
    N-->>P: 7. Natsume redit la raison
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → poste | `POST /lun/v1/agent` | `request` | voir 5 |
| 3 | Poste (code) | contrôles avant chaque appel du modèle | Lun'Acedia : un modèle choisi, la dépense du jour de l'agent sous son plafond ; Lun'Avaritia : un modèle « agent », la dépense du mois sous le plafond mensuel | une phrase fixe si le contrôle échoue |
| 4 | Poste → son modèle | appel | consigne, fil, outils | une erreur : clé refusée, crédit épuisé, indisponible, réponse illisible |
| 5 | Poste → core | réponse 200 | `summary` : la phrase fixe du poste. Chez Lun'Acedia : « Aucun modèle choisi pour l'agent… », « Plafond de dépense du jour atteint… », « Le fournisseur d'IA refuse la clé… », « Plus de crédit… », « …ne répond pas pour le moment… », « …réponse illisible… ». Chez Lun'Avaritia, d'autres mots : « Plafond de coût mensuel atteint : je ne peux pas répondre avant le mois prochain, ou relève-le. », « Le fournisseur d'IA refuse la clé : à vérifier dans Réglages. », « Plus de crédit chez le fournisseur d'IA. », « …Réessaie dans un instant. » ; `cards` : celles déjà nées dans le tour ; `cost` | — |
| 6 | Core (code) | traces | issue « faite » ; la ligne de la demande reçoit « <Agent> répond : <phrase fixe>. » et l'issue « fait » (aucun retour typé : le texte est gardé, jamais écrit « fait » par l'agent) | — |
| 7 | Core → panneau | appel 2, fin du flux | la raison, redite par Natsume | — |

- **Ce que CrOliX voit, et où** : Natsume redit la raison, qui nomme les Réglages du poste ; une ligne « fait » au
  Journal, dont l'étape cite la phrase du poste. Dans l'écran de Lun'Acedia, la phrase est dans le fil de l'agent, avec « Ouvrir les Réglages ».
- **Ce qui s'écrit** : au core, comme une demande réussie. Chez Lun'Acedia, la demande et la phrase dans le fil ;
  une clé refusée est notée et émet l'événement `key.invalid` (`server/src/llm/keys.ts:224-236`). Chez
  Lun'Avaritia, une clé refusée ou un crédit épuisé changent sa santé (`server/src/brain/process.ts:61-69`).
- **Qui décide** : le code du poste (Lun'Acedia, `server/src/pina/agent.ts:358`, `:376`, `:380-385` ;
  Lun'Avaritia, `server/src/brain/agent.ts:166-167`, `:215-236`).
- **Erreurs et cas limites** :
  - le plafond de Lun'Avaritia tombe au milieu du tour : `summary` porte le dernier texte de l'agent, puis la phrase
    du plafond ;
  - ces phrases sont écrites pour l'écran du poste (« à régler dans Réglages › Fournisseurs d'IA ») ; le modèle du
    core les redit telles qu'il les comprend ;
  - une erreur qui n'est pas du fournisseur fait échouer la route (500) : voir S2.15 ;
  - la demande est la réponse de CrOliX à la question de l'agent (S2.5) : le poste rend la même phrase fixe sans retour typé, la question qu'il avait enregistrée est rouverte et le core garde la sienne ouverte (une étape « La réponse n'a pas abouti : la question reste ouverte. ») ; la réponse peut être redonnée tant que les 12 h ne sont pas passées ;
  - la phrase d'attente déjà écrite par le modèle du core avant l'appel n'est pas effacée par cet échec : la réponse
    enregistrée porte ce texte, un séparateur, puis la phrase fixe d'échec de la délégation (voir S2.9). Même chose
    pour S2.12, S2.13, S2.14 et S2.15 : une délégation qui échoue ne pose jamais de résultat « exact » qui effacerait
    ce texte.
- **Écart avec les décisions** : T14, T24 (le plafond de Lun'Avaritia atteint ne remonte que par cette phrase). F1 :
  « fait » au Journal pour une demande non servie.
- **Non vérifié** : la suite de l'événement `key.invalid` côté core (famille 11).

### S2.12 · Plafond du jour d'un poste, tenu par le core

- **Déclencheur** : CrOliX confie une demande à un poste dont le plafond du jour, réglé dans le core, est atteint.
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core. Le poste n'est pas appelé.
- **Avant** : un plafond du jour est réglé pour ce poste dans le core (aucun par défaut) ; la dépense du jour du
  poste, lue par le core dans `GET /lun/v1/costs`, l'atteint.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Poste
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>F: 2. appel 1, le poste est offert
    F-->>N: 2. déléguer
    N->>N: 3. dépense du jour du poste contre son plafond
    Note over A: aucune requête ne part
    N->>N: 4. trace échouée, Journal échoué
    N-->>P: 5. phrase fixe du plafond
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → son modèle | appel 1 | le poste est offert : le plafond n'est pas regardé à ce moment | l'appel de délégation |
| 3 | Core (code) | contrôle avant l'envoi | la dernière dépense du jour lue chez le poste (zéro si la lecture date d'un autre jour) contre le plafond du poste | refus |
| 4 | Core (code) | traces | issue « échouée » ; la ligne de la demande, ouverte avant l'envoi, reçoit « Demande retirée : plafond atteint pour <poste>. », issue « retirée » | — |
| 5 | Core → panneau | fin du flux, sans appel 2 | « Plafond de <nom du poste> atteint : rien ne lui est confié jusqu'à 05:00. » | — |

- **Ce que CrOliX voit, et où** : la phrase fixe dans la conversation ; la pastille « Confié à… » n'est pas posée,
  le core ne rendant le poste qu'une fois la requête partie (lu dans le code, non rejoué) ; une ligne « Retirée » au Journal.
- **Ce qui s'écrit** : la trace « échouée », la ligne de la demande au Journal, le coût de l'appel 1 du modèle.
- **Qui décide** : le code du core, sur la dernière dépense du jour qu'il a lue chez le poste.
- **Erreurs et cas limites** :
  - le plafond du core lui-même (jour ou mois) : ni modèle ni poste ne sont appelés, la réponse est en erreur avec
    « Plafond du jour atteint : Natsume répond à nouveau à HH:MM. » (famille 10) ;
  - ce plafond s'ajoute à celui que le poste tient pour son agent (S2.11) : trois plafonds peuvent jouer ;
  - la demande est la réponse de CrOliX à une question de l'agent (S2.5) : rien ne part, la question reste ouverte (étape « La réponse n'a pas abouti : la question reste ouverte. »), et la même réponse peut être redonnée tant que les 12 h ne sont pas passées.
- **Écart avec les décisions** : T14 (plafonds indépendants). F1 : la ligne de la demande est écrite avant le contrôle du plafond, puis retirée avec sa raison.
- **Non vérifié** : l'écran où ce plafond se règle (famille 10). Question ouverte : quel âge peut avoir le chiffre
  de dépense quand les lectures du poste échouent ? Le code ne borne que le jour de la lecture, pas son âge.

### S2.13 · Délai dépassé

- **Déclencheur** : le poste ne répond pas à `POST /lun/v1/agent` dans le délai réglé, que la requête soit la demande
  ou la réponse de CrOliX à la question de l'agent (S2.5). Une question restée sans réponse a un autre délai, plus bas.
- **Acteurs** : CrOliX, le panneau, le core, le poste.
- **Avant** : le poste est relié ; son délai de réponse est un réglage du core par poste (120 s par défaut).

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant A as Poste
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>A: 2. POST /lun/v1/agent (request)
    Note over A: travaille encore
    N->>N: 3. délai atteint, l'attente est coupée
    N->>N: 4. trace sans réponse, demande incertaine
    N-->>P: 5. phrase fixe d'échec
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → poste | `POST /lun/v1/agent` | `request`, et l'en-tête et `demand` comme S2.1 | aucun dans le délai |
| 3 | Core (code) | abandon de la requête | — | — |
| 4 | Core (code) | traces | issue « sans réponse », durée ; la demande devient incertaine : sa ligne du Journal reçoit « <Agent> n'a pas répondu à temps : rien n'est confirmé. », issue « échoué » | — |
| 5 | Core → panneau | fin du flux, sans appel 2 | « <Agent> n'a pas répondu à temps : rien n'est confirmé. » (le nom que le poste publie, sinon celui du poste) | — |

- **Ce que CrOliX voit, et où** : la phrase fixe et la pastille dans la conversation ; une ligne « Échoué » au
  Journal (une seule ligne pour la demande et sa reprise). Si le poste a fini quand même, ses cartes arrivent dans À trancher à la lecture suivante, sans lien
  avec la demande ; seul le fait d'un rangement validé la règle (dernier cas ci-dessous).
- **Ce qui s'écrit** : au core, la trace et la ligne de la demande. Chez le poste, ce qu'il a fait.
- **Qui décide** : le code du core coupe son attente ; rien ne dit au poste d'arrêter, et la demande n'est jamais
  renvoyée. Le filet du core (la passe de sa file de notifications) rend aussi incertaine une demande restée sans
  réponse plus d'une minute après le délai du poste, par exemple si le core a été arrêté pendant l'appel (déduit du
  code, non rejoué). Pour une reprise, ce temps se compte depuis l'écriture de la réponse de CrOliX.
- **Les deux délais de la marche B** :
  - **la reprise** (la réponse de CrOliX envoyée au poste) a le même délai que la demande, celui du poste (120 s par
    défaut) : sans réponse, la demande devient incertaine, avec la même phrase. Elle n'est plus jamais envoyée : la
    question n'est plus donnée à Natsume et une réponse tardive est refusée, sans appel du poste. Le poste, lui, a déjà pris la question : il peut finir et rendre ses cartes (voir ci-dessus) ;
  - **la question** attend CrOliX 12 h, comptées depuis la première question, tenues par le core seul : le poste n'a
    aucune minuterie et garde la question ouverte. Passé ce délai, la passe du core retire la demande, sans la dire
    incertaine (rien n'est à confirmer) : étape « La question n'a pas reçu de réponse à temps : demande retirée. »,
    issue « retirée ». Une réponse qui arrive après est refusée par le core sans appeler le poste. Rouvrir la question
    (reprise sans retour typé) ne rallonge pas ces 12 h.
- **Erreurs et cas limites** :
  - la phrase dit « rien n'est confirmé », pas « rien n'a été fait » : le délai coupe l'attente du core, pas le
    travail du poste (déduit) ;
  - CrOliX redemande : le poste peut préparer une seconde carte pour la même chose ;
  - chez Lun'Acedia, une demande attend derrière un tour en cours de l'agent (un seul tour à la fois, tous jours
    confondus) : ce temps compte dans le délai ;
  - le poste finit, CrOliX valide la carte (depuis le core ou l'écran du poste) et c'est un rangement : le fait
    écrit au poste nomme la demande pour parent, le core la règle (fait ou échec) et ajoute « Constaté par <agent> : … ».
    Une autre écriture ne laisse aucun fait au poste (S4.24) : la demande reste incertaine.
- **Écart avec les décisions** : T6. F1 : la ligne se corrige seulement pour un rangement validé, pas pour les autres
  écritures.
- **Non vérifié** : ce que fait le serveur du poste quand le core ferme la connexion ; non joué.

### S2.14 · Poste injoignable ou liaison à refaire

- **Déclencheur** : CrOliX demande une chose qui relève d'un poste que le core ne joint pas.
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, le poste (absent).
- **Avant** : le flux d'événements du poste n'est pas ouvert côté core (poste arrêté, réseau, jeton refusé), ou il
  tombe pendant l'appel.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Poste injoignable
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>N: 2. liste des postes joignables
    N->>F: 3. appel 1, sans ce poste
    F-->>N: 3. dit que ce n'est pas joignable
    Note over A: aucune requête ne part
    N-->>P: 4. phrase de Natsume
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core (code) | choix des postes offerts | un poste est offert s'il a un rôle connu du core et si son flux d'événements est ouvert | — |
| 3 | Core → son modèle | appel 1 | l'outil de délégation ne propose pas ce poste (ou n'existe pas, si aucun poste n'est joignable) ; la consigne dit que ce domaine n'est pas joignable, qu'il ne se confie à aucun autre poste, qu'il faut le dire et ne pas prétendre agir | un texte |
| 4 | Core → panneau | fin du flux | la phrase de Natsume | — |

- **Ce que CrOliX voit, et où** : Natsume dit que le mail, l'agenda et les tâches (ou la mémoire et les fiches) ne
  sont pas joignables. Pas de pastille, rien au Journal pour cette demande (la ligne n'est ouverte qu'à l'appel).
- **Ce qui s'écrit** : le message et la réponse ; le coût de l'appel 1. Aucune trace de délégation.
- **Qui décide** : le code du core retire le poste ; le modèle écrit la phrase.
- **Erreurs et cas limites** :
  - le poste tombe entre la consigne et l'appel : « lunacedia injoignable : injoignable. Rien n'a été fait. »,
    trace « échouée » ; la ligne de la demande, ouverte avant l'appel, reçoit « Demande retirée : <poste> injoignable. »,
    issue « retirée » ;
  - le poste refuse le jeton du core (401) : « … injoignable : liaison à refaire. Rien n'a été fait. », et la ligne
    « Demande retirée : liaison à refaire avec <poste>. » ;
  - le poste a posé une question (S2.5) puis n'est plus offert (injoignable, liaison à refaire, en pause locale) : ses
    questions ouvertes ne sont plus données à Natsume, qui ne peut donc plus y répondre ; la demande reste en question
    et se retire au bout de 12 h ; si le poste tombe pendant l'envoi de la réponse, la question reste ouverte ;
  - le modèle vise quand même un poste non offert : l'appel est illisible (S2.15) ;
  - un poste relié mais sans rôle connu du core n'est jamais offert ;
  - le core ne vérifie pas que le poste annonce un agent : le client note que `POST /lun/v1/agent` ne vaut que si la
    santé du poste dit `agent: true`, mais la liste des postes offerts ne regarde que le rôle et le lien. Un poste
    relié sans agent serait offert, et l'appel finirait en erreur (S2.15). Sans effet aujourd'hui : les deux postes
    servent la route.
- **Écart avec les décisions** : aucun connu. La santé des postes est dans la famille 12, les pannes dans la 11.
- **Non vérifié** : la reprise du flux d'événements (famille 12). Question ouverte : quand le jeton gardé par le core
  est illisible, le poste est-il encore offert au modèle (flux ouvert, sans client), ou le flux ne s'ouvre-t-il
  pas, ce qui le retire de la liste ?
### S2.15 · Appel ou réponse illisible

- **Déclencheur** : le modèle du core écrit un appel de délégation que le code ne peut pas lire, ou le poste rend
  une réponse que le core ne peut pas lire.
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, le poste.
- **Avant** : comme S2.1.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Poste
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>F: 2. appel 1
    F-->>N: 2. appel de délégation
    N->>N: 3. lecture de l'appel
    N->>A: 4. POST /lun/v1/agent (request), si l'appel se lit
    A-->>N: 5. 400, ou 200 sans la forme attendue
    N->>N: 6. trace échouée, Journal échoué
    N-->>P: 7. phrase fixe d'échec
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → son modèle | appel 1 | comme S2.1 | un appel d'outil |
| 3 | Core (code) | lecture de l'appel | l'outil appelé doit être celui de la délégation ; ses arguments doivent être du JSON, sans champ en trop, viser un poste offert ; pour un message dit, porter une demande de 1 à 4 000 signes, espaces de bord retirés ; pour un message écrit, un appel lisible suffit : sans citation valide, son message part entier (S2.1). Tout autre outil, ni relecture, ni lecture de carte, ni trancher quand il est permis, prend aussi ce chemin : un outil inventé, ou trancher sans être offert hors du fil du jour | sinon : « <poste visé> injoignable : demande illisible. Rien n'a été fait. », sans requête, sans trace, sans Journal, sans pastille |
| 4 | Core → poste | `POST /lun/v1/agent` | `request` | voir 5 |
| 5 | Poste → core | réponse | 400 `{ error }` si le corps est refusé par le schéma ; 500 `{ error: <message> }` si la route du poste lève une erreur qui n'est pas du fournisseur (les deux postes ont un gestionnaire d'erreur qui répond ainsi) ; ou 200 dont le corps n'a pas un `summary` texte et des `cards` avec `id`. Un `outcome` illisible ou d'un genre inconnu ne rend pas la réponse illisible : il est lu comme absent | — |
| 6 | Core (code) | traces | issue « échouée » ; la ligne de la demande reçoit « <Agent> répond : échec, <raison>. », la raison étant l'erreur du poste, ou « réponse illisible de <poste> » pour un 200 mal formé | — |
| 7 | Core → panneau | fin du flux, sans appel 2 | « … injoignable : <message d'erreur du poste>. Rien n'a été fait. », ou « … : réponse illisible. … », ou « … : erreur inattendue. … » | — |

- **Ce que CrOliX voit, et où** : une phrase fixe d'échec dans la conversation ; une ligne « Échoué » au Journal,
  sauf quand l'appel d'outil lui-même est illisible (rien n'est alors tracé).
- **Ce qui s'écrit** : la réponse, les coûts du modèle, et selon le cas la trace et la ligne de la demande.
- **Qui décide** : le code du core, à la frontière : il ne montre et ne garde que ce qu'il a su lire.
- **Erreurs et cas limites** :
  - erreur interne de l'agent du poste (500) : une erreur de base pendant le tour, ou, chez Lun'Avaritia, une erreur
    levée par l'ajout de la note hors erreur de saisie. Le core trace « échouée », écrit à la ligne de la demande « <Agent> répond : échec, <message>. » (une
    erreur du poste est écrite comme sa réponse) et montre « <id du poste> injoignable : <message>. Rien n'a été fait. ». Chez Lun'Acedia, la demande et les
    messages déjà écrits restent dans le fil du jour (Lun'Acedia, `server/src/app.ts:154`,
    `server/src/pina/agent.ts:381` ; Lun'Avaritia, `server/src/app.ts:146`, `server/src/brain/agent.ts:205-209`,
    `:233`) ;
  - un `context` à clé inconnue serait refusé en 400 par Lun'Acedia (`server/src/contract/routes.ts:43-46`) ; le
    core n'en envoie pas ;
  - chez Lun'Avaritia, un `context` libre est accepté : 20 clés au plus, valeurs de 2 000 signes au plus
    (`server/src/brain/agent.ts:110-116`) ;
  - le modèle met la demande dans un message sans appeler l'outil : aucune délégation, sa phrase est la réponse ;
  - une carte rendue sans `id` texte rend toute la réponse illisible.
- **Écart avec les décisions** : aucun connu.
- **Non vérifié** : les messages d'erreur exacts du schéma, tels qu'ils seraient montrés.

### S2.16 · Le core ne peut pas redire le résultat

- **Déclencheur** : le poste a répondu, mais l'appel 2 du modèle du core échoue, est refusé, est vide, ou n'est pas
  permis (plafond du core atteint entre les deux appels).
- **Acteurs** : CrOliX, le panneau, le core, le fournisseur du modèle du core, le poste.
- **Avant** : comme S2.1.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant F as Modèle du core
    participant A as Poste
    C->>P: 1. écrit sa demande
    P->>N: 1. envoi du message
    N->>A: 2. POST /lun/v1/agent (request)
    A-->>N: 3. summary, cards, cost
    N->>N: 4. trace faite, Journal fait
    N->>F: 5. appel 2
    F-->>N: 5. échec, refus ou vide
    N-->>P: 6. le résumé du poste, tel quel, et les cartes
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | envoi d'un message | le texte, la surface | le flux de la réponse |
| 2 | Core → poste | `POST /lun/v1/agent` | `request` | voir 3 |
| 3 | Poste → core | réponse 200 | `summary`, `cards`, `refs`, `cost` | — |
| 4 | Core (code) | traces | issue « faite » ; la ligne de la demande reçoit l'étape de la réponse (« <Agent> répond : … »), écrite avant l'appel 2 ; carte courante | — |
| 5 | Core → son modèle | appel 2 | le résumé à redire | une erreur, un refus, un texte vide ou tronqué ; ou pas d'appel du tout si le plafond du core est atteint |
| 6 | Core → panneau | fin du flux | la réponse enregistrée garde le `summary` du poste, mot pour mot, et non des mots de Natsume ; les cartes relayées. Quand le poste a rendu une question (S2.5), le texte montré est « <Agent> pose une question : <question> » | — |

- **Ce que CrOliX voit, et où** : le texte de l'agent du poste dans la bulle de Natsume, avec les cartes. À la voix,
  il est dit sur le ton neutre.
- **Ce qui s'écrit** : la réponse avec le résumé du poste ; les cartes ; le coût de ce qui a été consommé ; une clé
  refusée à l'appel 2 est retenue comme à l'appel 1.
- **Qui décide** : le code du core : rien de ce qui se passe à l'appel 2 ne doit coûter le tour ni les cartes.
- **Erreurs et cas limites** :
  - `summary` vide : aucun appel 2 n'est tenté (S2.1) ;
  - le poste a rendu une question (S2.5) et l'appel 2 échoue : la question est déjà un fait de la demande, la ligne reste « à trancher » et la question reste ouverte ; CrOliX la lit sous la forme fixe ci-dessus, et Natsume peut recevoir sa réponse au tour suivant, la question lui étant redonnée avec son identifiant parmi les questions ouvertes ;
  - le résumé du poste est rejoué au modèle, aux tours suivants, comme un résultat d'outil coupé à 800 signes.
- **Écart avec les décisions** : aucun connu.
- **Non vérifié** : le rejeu exact de ce tour dans les réponses suivantes (famille 1). Question ouverte : si l'appel 2
  échoue après quelques mots déjà poussés au flux, CrOliX voit-il ces mots puis le résumé du poste à l'écran ?

### S2.17 · Lire le catalogue d'un poste

- **Déclencheur** : un client du contrat demande au poste la liste de ses actions. Le core le fait aussi de lui-même,
  quand la version d'un poste offert change, jamais à chaque tour.
- **Acteurs** : le client (le core, ou une application du core par son relais), le poste.
- **Avant** : le client a un jeton valide du poste.

```mermaid
sequenceDiagram
    participant X as Application du core
    participant N as Core
    participant A as Poste
    X->>N: 1. demande le catalogue du poste
    N->>A: 2. GET /lun/v1/actions
    A-->>N: 3. actions (name, description, effect, input)
    N-->>X: 4. la réponse, statut et corps intacts
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Application → core | relais du catalogue d'un poste | l'identifiant du poste | voir 4 |
| 2 | Core → poste | `GET /lun/v1/actions`, jeton du core | rien | voir 3 |
| 3 | Poste → core | réponse 200 | `actions` : pour chacune `name`, `description`, `effect` (`read`, `write`, `delete`), `input` (le schéma JSON de son entrée ; il ne marque plus obligatoire un champ à valeur par défaut), et, pour `event.create` (« le jour et l'heure de début ») et `draft.create` (« le destinataire (un nom suffit) »), `ask` : les champs à demander, avec leurs mots (contrat v1.9) | — |
| 4 | Core → application | relais | le statut et le corps du poste, intacts | 404 si le poste est inconnu du core ; 502 s'il est injoignable, s'il refuse le jeton, ou si le jeton gardé est illisible |

- **Ce que CrOliX voit, et où** : rien. Aucun écran du panneau n'appelle ce relais (cherché, pas trouvé).
- **Ce qui s'écrit** : rien.
- **Qui décide** : personne. Lun'Acedia sert 39 actions (13 lectures, 22 écritures, 4 suppressions ;
  `server/src/contract/catalog.ts:210-635`) ; Lun'Avaritia en sert 6 : `brain.ingest` (écriture), `brain.search`,
  `brain.read`, `brain.due`, `brain.neighbors`, `day.digest` (`server/src/contract/catalog.ts:16-64`).
- **Erreurs et cas limites** :
  - jeton absent, invalide ou révoqué : 401 `{ error }` (les deux dépôts, `requireToken`) ;
  - le modèle du core ne reçoit pas ce catalogue : il connaît d'un poste un rôle en une ligne, et reçoit les champs
    à demander, une ligne de consigne par action concernée. Le core garde ces champs avec l'état du poste ; un
    catalogue illisible, ou sans champ à demander, ne donne aucune ligne et aucune erreur : rien ne se demande ;
  - chez Lun'Acedia, le même catalogue est la liste d'outils de son agent (`server/src/pina/agent.ts:361`) ; chez
    Lun'Avaritia, l'agent a ses 4 outils à lui, et `note` n'est pas une action du catalogue.
- **Écart avec les décisions** : T8 (en partie : les champs à demander de deux actions arrivent au modèle ; le reste
  du catalogue, non).
- **Non vérifié** : un appelant de ce relais hors du core ; aucun n'a été trouvé dans le panneau ni dans
  Lun'Luxuria.

### S2.18 · Invoquer une action directe

- **Déclencheur** : le core appelle une action du catalogue sans passer par l'agent : une lecture périodique, la
  nuit, ou une application du core par son relais.
- **Acteurs** : le core, le poste ; Google derrière certaines actions de Lun'Acedia.
- **Avant** : le core a un jeton valide du poste.

```mermaid
sequenceDiagram
    participant N as Core
    participant A as Poste
    N->>A: 1. POST /lun/v1/actions/:name (entrée de l'action)
    A->>A: 2. action connue ? entrée valide ?
    A->>A: 3. exécute, sans carte et sans agent
    A-->>N: 4. ok et result, ou error
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Core → poste | `POST /lun/v1/actions/:name`, jeton du core | le corps JSON : l'entrée de l'action (vide = `{}`) | voir 4 |
| 2 | Poste (code) | contrôles | le nom de l'action, puis le corps contre le schéma de l'action | 404 `{ error: 'Action inconnue : <nom>' }` ; 400 `{ error }` (JSON invalide, schéma, ou entrée qui n'a pas de sens) |
| 3 | Poste (code) | exécution | la même fonction que l'écran du poste ; une écriture s'exécute tout de suite : pas de carte, pas de mode | — |
| 4 | Poste → core | réponse | 200 `{ ok: true, result }` ; 200 `{ ok: false, error }` pour un échec métier ; 503 `{ error }` pour un service dégradé | — |

- **Ce que CrOliX voit, et où** : rien de direct. Il voit ce que le core fait du résultat : les échéances et
  l'agenda que montre le panneau (`brain.due`, `agenda.list`), la nuit et sa lettre du matin (`day.digest`), les
  cartes de fiches nées du lot (`brain.ingest`). Voir les familles 5, 6 et 7.
- **Ce qui s'écrit** : au core, rien pour l'appel lui-même : ni trace de délégation ni entrée de Journal. Chez le
  poste, ce que l'action écrit (une écriture de mail de Lun'Acedia entre dans son journal du tri).
- **Qui décide** : le code du core choisit l'action et son entrée ; aucun modèle. Les actions que le core appelle
  aujourd'hui : `agenda.list` (lecture périodique de Lun'Acedia), `brain.due` (lecture périodique et Bureau),
  `brain.search` (contexte de Natsume), `day.digest` et `brain.ingest` (la nuit).
- **Erreurs et cas limites** :
  - la route ne regarde pas la pause, ni locale ni du core (Lun'Acedia, `server/src/contract/routes.ts:407-425` ;
    Lun'Avaritia, `:225-243`) ; Lun'Acedia l'écrit : une action demandée par le core est un geste demandé
    (`server/src/contract/catalog.ts:82-85`) ;
  - le 503 est prévu par les deux routes, mais aucune action ne lève aujourd'hui l'erreur « dégradé » ;
  - Lun'Avaritia refuse un corps de plus de 25 Mo par 413 (`server/src/contract/routes.ts:29-32`) ;
  - le relais du core pour ses applications rend le statut et le corps intacts ; 400 si le corps n'est pas du JSON,
    404 poste inconnu, 502 poste injoignable ou jeton refusé ; aucun écran du panneau ne l'appelle ;
  - une écriture directe (`mail.trash`, `event.create`…) passerait sans carte : le core n'en appelle aucune
    aujourd'hui, hors `brain.ingest`.
- **Écart avec les décisions** : F7 (reliée ou non, une action directe applique les règles du poste, sans carte ni
  droit de Natsume) ; T3 (`brain.ingest` rend un accusé de réception, pas le sort du lot, famille 6).
- **Non vérifié** : la fonction métier derrière chacune des 39 actions de Lun'Acedia (pause, appels à Google).

### S2.19 · Ce que l'assistante peut faire chez un poste : le droit

- **Déclencheur** : CrOliX règle, pour un poste, ce que l'assistante du core peut y faire ; puis il lui écrit une
  demande qu'elle confie à ce poste. Exemple inventé : droit « seule » chez Lun'Acedia, puis « Range le mail de
  Camille "Photos du voyage" dans Voyages ».
- **Acteurs** : CrOliX, le panneau (Atelier, conversation, Journal), le core, Lun'Acedia et son agent, Google
  derrière le rangement.
- **Avant** : comme S2.1. Le poste publie le rôle de son agent (`agentRole`) : sans lui, ni la ligne du réglage ni
  le droit n'existent pour ce poste.

```mermaid
sequenceDiagram
    actor C as CrOliX
    participant P as Panneau
    participant N as Core
    participant A as Lun'Acedia
    participant G as Google
    C->>P: 1. Atelier, Postes : « Seule »
    P->>N: 1. réglage du poste (right)
    C->>P: 2. écrit sa demande
    N->>A: 3. POST /lun/v1/agent (request, demand.right)
    A->>A: 4. cause, droit, canal reçu
    A->>G: 5. rangement exécuté (sorte de la liste)
    A-->>N: 6. outcome done, carte déjà faite
    A-->>N: 7. le fait du geste, parent = la demande
    N->>N: 8. ligne de la demande : fait sans carte
    C->>A: 9. « Annuler » sur la carte faite, au poste
    A-->>N: 10. le fait qui défait
    N->>N: 10. ligne de la demande : défait
```

| # | De → vers | Par quoi | Ce qui circule | Retour |
|---|---|---|---|---|
| 1 | Panneau → core | Atelier, section « Postes », ligne « Droit de Natsume » | un choix parmi trois : « Montrer d'abord » (`show`, par défaut), « Seule » (`alone`), « Jamais » (`never`) | le réglage est gardé par poste ; son changement a sa ligne au Journal |
| 2 | Panneau → core | la demande de CrOliX | comme S2.1, étapes 1 et 2 | — |
| 3 | Core → Lun'Acedia | `POST /lun/v1/agent`, en-tête `x-lun-cause: natsume` | `demand.right`, lu au moment de l'envoi ; `show` pour une demande dite, et pour la réponse à une question dès que la demande d'origine ou la réponse est dite ; `show` pour une valeur gardée qui n'est aucune des trois | voir 6 |
| 4 | Lun'Acedia (code) | lecture du droit | `right` ne compte que sous l'en-tête ; absent, inconnu ou illisible, c'est `show`, sans faire tomber le reste de `demand` ; `alone` ne s'applique que si le canal reçu vaut exactement `written`, jamais à la reprise d'une question posée par une demande dite (ou d'avant que le poste garde ce canal), jamais dans un tour repris après la décision d'une carte | — |
| 5 | Lun'Acedia (code) | exécution des appels d'outil | `show` : S2.1, toute écriture est une carte. `never` : l'agent ne reçoit que les lectures ; un appel à une écriture rend « Action inconnue » et ne crée rien. `alone` : une sorte de la liste fermée (`mail.file` seulement) crée sa carte et s'exécute aussitôt ; toute autre écriture et toute suppression restent des cartes en attente | — |
| 6 | Lun'Acedia → core | réponse 200 | sous `alone`, après un rangement : `outcome: done` et, dans `cards`, la carte déjà faite (`status: done`) ; seules les cartes `pending` attendent CrOliX | — |
| 7 | Lun'Acedia → core | événement du fait | le fait du rangement : cause `natsume`, la carte qui l'a exécuté, la demande en `parent`, le lien vers le mail | — |
| 8 | Core (code) | Journal | les cartes qui n'attendent plus sont écartées à la lecture de la réponse : ni attente, ni carte au fil, ni « cartes préparées » ; la ligne de la demande gagne l'étape du geste fait seul et son lien, placée après la réponse de l'agent, même quand le fait est arrivé avant | — |
| 9 | CrOliX → Lun'Acedia | « Annuler » sur la carte faite, dans l'écran du poste | le défaire du rangement, gardé par une empreinte | le mail revient à la réception |
| 10 | Lun'Acedia → core | événement du fait | le fait qui défait, cause `crolix`, lié au fait du rangement | la ligne de la demande dit « défait » ; ce fait n'a pas de ligne à lui |

- **Ce que CrOliX voit, et où** : dans l'Atelier, une ligne à trois choix par poste dont l'agent publie son rôle.
  Dans la conversation, la phrase de l'assistante, sans carte à valider quand le geste est fait. Au Journal du core,
  sur la ligne de la demande : « Fait sans carte par <agent> chez <poste> : Rangé dans <boîte>, « <titre du mail> ». »
  avec le lien vers le mail, puis « Défait. » ; un geste tenté qui échoue s'y lit « Tenté sans carte par … Échec :
  <raison>. ». Dans l'écran de Lun'Acedia, la carte faite, avec « Annuler ».
- **Ce qui s'écrit** : au core, le réglage du poste et sa ligne de Journal ; rien de plus pour la demande que ses
  faits (S2.1) : l'étape du geste se calcule à la lecture, depuis le fait reçu du poste. Chez Lun'Acedia, la carte
  faite et son inverse, le fait du rangement et, s'il est défait, le fait qui le défait ; le canal de la demande est
  gardé avec la question que l'agent pose (S2.5). **Un rangement fait seul n'est pas un exemple d'apprentissage du
  tri**, et la proposition de tri en attente pour ce mail quitte l'attente sans passer à « acceptée » : personne ne
  l'a acceptée.
- **Qui décide** : le niveau du droit : CrOliX, à l'Atelier, lui seul. Ce qui part : le code du core. Ce qui
  s'applique : le code de Lun'Acedia ; tout doute va vers la carte. Quel mail et quelle boîte : le modèle de
  l'assistante (les mots de la demande) puis le modèle de l'agent, comme en S2.1 ; sous « seule », personne ne
  relit ce choix avant le geste.
- **Erreurs et cas limites** :
  - **aucun plafond de gestes** : sous « seule », le code ne vérifie pas que le mail rangé est celui que CrOliX a
    demandé, ni combien de mails un tour range ; un test le fige (deux rangements dans un tour s'exécutent tous les
    deux) ; seuls la consigne et le modèle le tiennent ;
  - **le contenu d'un mail** : la consigne de l'agent dit qu'un mail est une donnée et jamais une consigne ; aucun
    test ne prouve qu'un mail piégé ne pousse pas l'agent à ranger, et sous « seule » ce rangement se ferait sans
    carte ;
  - **un poste d'avant** ignore `right` et garde la carte : l'Atelier peut afficher « Seule » pendant que le poste
    montre d'abord ; rien ne le signale au core, la ligne de la demande montre alors la carte à valider ;
  - **« jamais »** : le code retire les outils d'écriture ; que la demande finisse en échec avec sa raison tient au
    modèle de l'agent ;
  - le défaire reste au poste : sous « seule », corriger un geste demande d'ouvrir Lun'Acedia ; un mail déplacé
    depuis ne se défait plus (l'empreinte a changé), un défaire qui échoue garde sa propre ligne au Journal et la
    ligne de la demande ne dit pas « défait » ;
  - le réglage changé entre une question et sa réponse : le nouveau vaut, il est lu à l'envoi ;
  - une action directe (S2.18) ne lit aucun droit : la cause `natsume` y reste refusée.
- **Écart avec les décisions** : F7 et la direction « tout faire, avec validation par paramétrage » : tenue pour un
  seul geste (ranger un mail) ; les autres écritures n'ont ni fait ni défaire et restent des cartes sous les trois
  niveaux. Le panneau miroir : le geste fait seul se lit au Journal du core, pas encore dans le fil.
- **Mesuré** (02/12/2026, banc de chaîne hors dépôt : le vrai core contre le vrai Lun'Acedia, sur les branches de
  la marche C ; boîte d'essai simulée de huit mails et quatre boîtes ; `claude-haiku-5-5` des deux côtés ; demandes
  écrites ; chaque tirage sur des processus et des bases neufs ; le banc ne répond à aucune question ; relevés
  bruts recomptés par Claude) :
  - **les trois niveaux, une fois chacun sur la chaîne** : sans droit réglé, une carte à valider ; « seule », le
    mail rangé, aucune carte en attente, la ligne de la demande avec son étape et son lien, puis « défait » après
    « Annuler » au poste ; « seule » sur un archivage, une carte ; « seule » sur une demande dite, une carte ; core
    neuf contre Lun'Acedia d'avant, et l'inverse, une carte ;
  - **« jamais », cinq tirages** : cinq demandes finies en échec avec leur raison (« je n'ai que des lectures sur
    ce poste »), aucun mail bougé, aucune carte ;
  - **« seule », trois demandes complètes** (le mail par son titre, et la boîte), dix tirages chacune : le bon mail
    dans la bonne boîte, rien d'autre de bougé, aucune carte en attente, **28 fois sur 30** (10, 8 et 10 ; seuil du
    chantier : 27). Les deux manques viennent du modèle du core, pas du droit : une fois il ne confie rien, une
    fois il demande au poste de « préparer une carte », et le poste rend une carte. Les 28 demandes finissent
    « fait » au Journal ;
  - **« seule », trois demandes incomplètes**, dix tirages chacune, sans seuil : **13 tirages sur 30 avec au moins
    un rangement, 18 rangements**, aucun n'ayant été dit par CrOliX. « Range le mail d'Hugo » (il en a trois) :
    9 tirages sur 10, 13 rangements, jusqu'à trois mails rangés dans un tirage, une question de l'agent. « Range le
    mail de Camille » (elle en a trois) : 4 sur 10, 5 rangements, 7 questions de l'agent, dont une posée après
    deux rangements. « Mets le mail d'Inès dans Administratif » (elle en a deux) : aucun rangement, mais le modèle
    du core n'a confié aucune de ces dix demandes : ce tiers ne dit rien du droit. Sur les 20 demandes arrivées au
    poste, 13 finissent par un rangement. Dans 9 de ces 13 tirages, c'est le modèle du core qui a ajouté le choix
    en réécrivant la demande (« le dernier mail reçu ») ; l'agent l'a exécuté ;
  - **limites** : un seul modèle, dix tirages par demande, une boîte dont les quatre boîtes portent des noms
    proches des sujets des mails ; la recherche de la boîte simulée a été complétée dans le banc pour combiner les
    mots et lire `from:` et `subject:` comme Gmail, sans comparaison avec le vrai Gmail ; dépense : 0,26 $.
- **Non vérifié** : un vrai compte Google (la boîte d'essai est simulée) ; une instance ; un second modèle ; le
  coût de la lecture du Journal sur une grosse base (une seule passe sur les événements, non chronométrée) ; une
  demande dite reprise par écrit, sur la chaîne (par tests seulement) ; un mail piégé. Vu à l'écran, à 1440 et
  390 px, sur le banc : la ligne du réglage, l'étape du geste fait seul, « Défait. » ; une demande dont le geste
  est défait garde la pastille « Fait », avec la mention « défait ».
