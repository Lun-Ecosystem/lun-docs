# Ce qu'il faut pour lancer une action. Cadrage

> Cadrage du 29/11 pour le chantier Lun-Ecosystem/lun-docs#242, à discuter avec CrOliX **avant tout plan**. Il
> réunit trois de ses idées : les prérequis avant l'action (F11), les droits (F7) et la table des ordres (26/11),
> avec l'envoi depuis Natsume (F6). Les choix marqués **[avis Claude]** sont des propositions. **Les huit
> questions du § 4 sont tranchées par CrOliX le 29/11** : ses réponses sont au § 5. Rien n'est codé ; aucun plan
> n'est encore validé.
>
> Le core est privé : il est décrit ici par ses comportements. Les références à son code sont en annexe privée
> (Lun-Ecosystem/lun-anima#135).

## 1. Le besoin, dans ses mots

**Son cas, le 27/11.** Il demande un créneau d'agenda à Natsume sans donner la date. Natsume en déduit une, Lun'Acedia
voit l'incohérence et tranche seule dans sa carte. « 1 chance sur 2 que la date ne coïncide pas lors de la validation
de la carte dans le core, sans savoir pourquoi il y a un raté. »

**Les prérequis (F11, validé comme principe le 27/11).**

- « Le vrai flux serait que le core me demande les infos complémentaires avant de lancer toute la procédure avec
  des infos incomplètes ou inventées. »
- « Associer une action à un nombre de prérequis avant de pouvoir lancer l'action. Des prérequis incomplets ne
  doivent pas amener à une erreur mais à cette boucle moi ↔ core pour compléter les infos. »
- Entre agents : « renforcer les flux plus que multiplier les canaux », par « des micro-boucles très légères de
  vérification », à borner.
- Laissé ouvert par lui : la carte est-elle un brouillon modifiable en route, ou un produit fini ?

**Les droits (F7, 27/11).** « En standalone, chaque satellite gère ses droits (lire, écrire, brouillon, action
directe). Relié au core, ce sont les droits de Natsume qui prennent le contrôle sur les agents, comme un principe de
droit global d'organisation supérieur aux droits d'un projet. »

**La table des ordres (26/11).** « Un dictionnaire de droits / autorisations, un peu comme ton settings.json, et des
correspondances de commande / ordre avec des actions cibles. » Son constat : valider une carte à la voix par la
compréhension du modèle « est en erreur ».

**L'envoi depuis Natsume (F6, 27/11).** Un brouillon prêt donne une carte d'envoi dans le core, que CrOliX seul
valide, à la main ou par le mot « envoie ». Aucun modèle n'envoie seul. La carte de création cesse d'annoncer un
envoi.

## 2. Ce que le code fait aujourd'hui

Relu le 29/11 sur `main` des trois dépôts (core 0.5.0, Lun'Acedia 0.5.0, Lun'Avaritia 0.4.0, contrat 1.8), par
deux relevés en lecture seule. Rien n'a été joué contre un modèle ni sur l'instance.

### 2.1 Avant de confier une demande

- Natsume n'a qu'un outil vers un poste : confier une demande en langage libre. Il prend deux champs, le poste et
  la demande. Elle ne peut pas appeler une action nommée.
- Ce qui part au poste : la demande réécrite, seule. Ni la phrase de CrOliX, ni la date, ni un `context`.
- Ce qu'elle sait d'un poste : un rôle en une ligne, écrit en dur dans le core. Aucune liste d'actions, aucun champ
  obligatoire.
- Sa consigne lui demande une demande « complète et autonome » et lui interdit de demander une confirmation. Elle
  ne dit rien d'une question à poser à CrOliX avant de confier : ce qui manque est donc comblé par le modèle.
- Le core ne lit le catalogue d'un poste (`GET /lun/v1/actions`) que pour le relayer à un écran. Ni Natsume ni une
  routine ne s'en sert.
- Un poste en pause locale reste offert à Natsume comme un poste en service (trou T19, toujours vrai).

### 2.2 Ce qu'un poste sait dire de ses actions

- Chaque poste déclare ses actions avec leur effet (`read`, `write`, `delete`) et le schéma de leurs entrées, champs
  obligatoires compris : une quarantaine chez Lun'Acedia, sept chez Lun'Avaritia
  (`server/src/contract/catalog.ts` de chaque dépôt). Exemples : `event.create` exige un titre, un début et une
  fin ; l'agenda est facultatif. `draft.create` exige un destinataire, un objet et un texte.
- Un champ manquant donne une erreur `400` qui porte le texte brut du contrôle du schéma. **Aucune réponse ne dit
  « il manque telle information »** : ni code, ni champ.
- Une demande en langage libre (`POST /lun/v1/agent`) peut porter un `context`. Lun'Acedia n'y accepte que ses clés
  d'écran et refuse toute autre clé ; Lun'Avaritia recopie toutes les clés en données pour son agent.
- L'agent de Lun'Acedia reçoit la demande, la date et l'heure de son poste, les boîtes et les étiquettes. Il redécide
  la date à sa propre horloge. Sa consigne ne dit rien du choix de l'agenda ; sans agenda donné, le code prend le
  principal. Un nouveau mail n'a aucun champ pour l'expéditeur (T9, toujours vrai).
- Quand il manque quelque chose, c'est le modèle du poste qui choisit de poser une question, en texte, dans son
  résumé. Aucun champ ne dit au core qu'une réponse est attendue ; Natsume la redit comme une réponse ordinaire, et
  la réponse de CrOliX repart en demande neuve, sans lien avec la première (fiche S2.5).

### 2.3 Les droits

- **Lun'Acedia seule** : un seul réglage, « à valider » ou « immédiat », pour toutes les écritures de son agent. Une
  lecture se fait toujours seule ; une suppression passe toujours par une carte. Aucun droit par action.
- **Lun'Acedia reliée** : « à valider » est forcé en dur pour toute demande venue du core
  (`server/src/contract/routes.ts`), quel que soit son réglage.
- **Lun'Avaritia** : aucun réglage de droit. Son agent n'écrit que par des brouillons à valider.
- **Une action directe** (`POST /lun/v1/actions/:name`) s'exécute tout de suite, suppression comprise, sans carte, et
  sans regarder la pause. Seul le core l'appelle aujourd'hui, pour ses lectures et pour la nuit.
- **Le core** n'a ni table ni réglage qui dise ce que Natsume fait seule, montre d'abord ou ne fait jamais. Ses
  droits sont dans son code : elle ne tranche une carte que sur les mots de CrOliX, et trancher ne se confie jamais
  à un poste.

### 2.4 Les ordres

- Les mots des gestes sont des listes en dur dans le core : accepter, refuser, envoyer, et « annule ».
- « annule » est reconnu par le code, avant le modèle. Les autres gestes passent par le modèle : le code ne lui
  offre l'outil que si les mots de CrOliX portent le geste (message court, sans question, geste en tête, voix
  assez sûre), puis vérifie la carte visée. C'est le code qui répond la phrase fixe, et le poste n'agit qu'après
  cinq secondes.
- Si le modèle n'appelle pas l'outil, rien n'est tranché : c'est le raté mesuré le 26/11.
- « Plus tard », « c'est fait » et « vu » n'ont aucun mot : ils n'existent que par les écrans.
- En conversation, une carte à la fois. Valider plusieurs cartes ensemble ne se fait que par les écrans.

### 2.5 L'envoi

- Aucune action d'envoi au catalogue de Lun'Acedia ; son code l'écrit comme une règle : il n'y en aura jamais.
  L'envoi n'existe que dans son écran.
- La carte d'un brouillon de réponse est marquée comme une carte qui envoie, alors que la valider ne crée qu'un
  brouillon. Le core exige pourtant le mot « envoie » pour elle.
- Le core n'a ni chemin d'envoi ni carte d'envoi.

### 2.6 Depuis la carte du 27/11

Sur ces points, le relevé du 27/11 reste vrai : T7, T8, T9, T10 et T19 n'ont pas bougé. Deux ajouts du contrat 1.6
servent ici : une carte se relit seule (`GET /lun/v1/cards/:id`), et un poste signale une carte qui change.

## 3. Une lecture commune [avis Claude]

Cette section est une interprétation, pas ses mots. Les trois idées décrivent la même ligne, vue de trois côtés :

| Ce que CrOliX dit | L'action cible | Ce qu'il faut savoir avant | Le droit |
|---|---|---|---|
| « mets-moi un créneau » | créer un événement | le jour, l'heure, la durée ; l'agenda s'il y en a plusieurs | montrer d'abord |
| « envoie » | envoyer le brouillon montré | le brouillon, son destinataire | toujours demander |
| « valide » | accepter la carte montrée | une carte courante | seule, sur ses mots |
| « c'est quoi demain ? » | lire l'agenda | le jour | seule |

- La colonne « ce qu'il faut savoir avant » existe déjà à moitié : ce sont les champs obligatoires des catalogues.
- La colonne « le droit » existe en un seul réglage chez Lun'Acedia, et nulle part au core.
- La colonne « ce que CrOliX dit » n'existe que pour quatre gestes, en dur.

Lue ainsi, la table n'est pas un quatrième système : c'est le catalogue des postes, complété de deux colonnes et lu
par le core.

## 4. Les décisions à prendre

Dans l'ordre où chacune sert à la suivante.

### Q1. La carte : un brouillon modifiable en route, ou un produit fini ?

Sa question du 27/11.

- **Produit fini.** Le poste ne prépare une carte que quand il a tout. Ce qui manque se demande avant. CrOliX peut
  encore corriger la carte au moment de valider : Lun'Acedia accepte déjà une carte modifiée, le core ne l'envoie
  jamais.
- **Brouillon en route.** La carte part incomplète et se complète par des échanges entre le core et le poste. C'est
  un état de plus à suivre des deux côtés, et des appels de modèle en plus à chaque retouche.

**[avis Claude]** Produit fini, corrigeable par CrOliX seul au moment de valider. C'est le plus petit changement, et
il garde une seule décision par carte.

### Q2. Qui demande ce qui manque ?

- **A. Natsume, avant de confier.** Elle lit les prérequis de l'action et pose la question à CrOliX. Ce sont ses
  mots : « avant de lancer toute la procédure ». Limites : elle confie aujourd'hui une phrase, pas une action
  nommée, donc elle doit d'abord savoir quelle action est visée ; et une quarantaine d'actions pèsent sur chaque
  tour si elles sont toutes dans sa consigne.
- **B. Le poste, en retour.** Il répond « il me manque : la date » dans un champ à part, sans rien préparer. Le code
  du core pose la question, et la réponse de CrOliX repart liée à la première demande. Coût : une traversée. Atout :
  seul le poste voit ses agendas et ses adresses.
- **Les deux.** A pour ce qui est obligatoire, B en filet pour ce que seul le poste peut voir.

**[avis Claude]** Les deux, A d'abord. A répond à son cas (la date). B couvre ce que le core ne peut pas savoir, et
remplace la question en texte libre d'aujourd'hui, que rien ne distingue d'une réponse.

### Q3. Qu'est-ce qu'un prérequis ?

- **Les champs obligatoires du schéma**, tels qu'ils existent. Ils ne couvrent pas un choix facultatif auquel il
  tient : l'agenda a une valeur par défaut, l'expéditeur n'a pas de champ.
- **Les champs obligatoires, plus des champs « à demander »** déclarés par le poste, action par action : à demander
  quand plusieurs valeurs sont possibles et qu'aucune n'a été donnée (plusieurs agendas, plusieurs adresses).

**[avis Claude]** La seconde. La règle reste chez le poste, qui seul sait s'il y a un ou plusieurs agendas.
Limite : le code vérifie qu'un prérequis est rempli, pas d'où vient sa valeur. Une date inventée par le modèle
remplit le champ ; seule la consigne de Natsume peut lui interdire de combler.

### Q4. Les droits : quels niveaux, à quelle maille ?

- **Les niveaux.** Le dictionnaire a déjà « une permission » : une fois, toujours, refuser. Proposés le 26/11 :
  seule, montrer d'abord, jamais.
- **La maille.** Par effet (lire, écrire, supprimer, envoyer), par action, par poste, par canal (écrit ou voix).

**[avis Claude]** Trois niveaux (seule, montrer d'abord, jamais), réglés par poste et par effet, avec des exceptions
par action. Pas de distinction par canal au départ. Ces droits sont des données de l'instance, réglées dans l'Atelier.
Au départ, la table reproduit exactement ce qui se passe aujourd'hui : lire seule, tout le reste montré d'abord.

### Q5. F7 en pratique : comment le droit de Natsume arrive-t-il au poste ?

- **Le core l'envoie avec la demande**, et le poste l'applique à la place de son réglage. Sans droit reçu, le poste
  garde « à valider » : un core ancien reste sûr. C'est un ajout au contrat.
- **Le poste ne change pas** : il prépare toujours une carte, et c'est le core qui la valide seul quand le droit le
  permet. Rien ne change au contrat, mais chaque action coûte une carte et deux traversées.

**[avis Claude]** La première. Elle dit la chose une fois, là où l'action se fait, et retire le « à valider » en dur.

### Q6. La table des ordres : par où commencer ?

- **Les gestes sur une carte** : valider, refuser, envoyer, annuler, plus les trois sans mots aujourd'hui (plus
  tard, c'est fait, vu). Leurs mots deviennent des données de l'instance. Un message qui est le geste seul est
  tranché par le code, sans le modèle. Le modèle ne sert plus qu'à traduire une phrase libre vers une ligne.
- **Les ordres qui lancent une action** (« mets-moi un créneau ») : ils restent confiés par le modèle, qui choisit
  l'action dans le catalogue.

**[avis Claude]** Les gestes d'abord : c'est le raté mesuré le 26/11, et la liste est fermée. Les ordres d'action ne
se prêtent pas à une liste de mots.

### Q7. L'envoi (F6) : dans ce chantier, ou à part ?

F6 demande une action d'envoi chez Lun'Acedia, là où son code écrit qu'il n'y en aura jamais, et une carte d'envoi
dans le core. Il dépend des droits (Q4, Q5) : « envoyer » y est un effet à part, jamais fait seule.

**[avis Claude]** À part, après les droits. Seule la retouche qui ne dépend de rien se fait tôt : la carte de
création cesse d'annoncer un envoi.

### Q8. Quoi avant le rodage du 08/12 ?

Le chantier touche trois dépôts et le contrat. Il se découpe en trois lots qui se livrent seuls :

1. **Les prérequis** (Q1 à Q3), avec le poste en pause qui n'est plus offert (T19).
2. **Les droits** (Q4, Q5).
3. **La table des gestes** (Q6), puis l'envoi (Q7).

**[avis Claude]** Le lot 1 avant le rodage, parce que c'est le raté qu'il a vécu ; les lots 2 et 3 après. Le
périmètre du rodage a été gelé le 26/11 : y ajouter le lot 1 est sa décision.

## 5. Les réponses de CrOliX

Une par question, dans ses mots.

- **Q1, le 29/11 : produit fini.** « Ok pour la recommandation q1 » : la carte est un produit fini, que CrOliX seul
  peut corriger au moment de valider. Ce qui manque se demande avant.
- **Q2, le 29/11 : les deux, Natsume d'abord.** « Ok pareil pour la recommandation » : Natsume demande ce qui est
  obligatoire avant de confier (voie A) ; le poste répond ce qui lui manque dans un champ à part, en filet, pour ce
  que lui seul peut voir (voie B). Le poids du catalogue dans la consigne de Natsume reste à chiffrer au plan.
- **Q3, le 29/11 : les champs obligatoires, plus des champs « à demander ».** « Ok pareil » : le poste déclare, action
  par action, les champs à demander quand plusieurs valeurs sont possibles et qu'aucune n'a été donnée. La limite
  lui a été dite : le code vérifie qu'un prérequis est rempli, pas d'où vient sa valeur ; ce que la consigne de
  Natsume empêche de combler se mesure.
- **Q4, le 29/11 : trois niveaux, par poste et par effet.** « Ok je valide aussi » : seule, montrer d'abord, jamais ;
  réglés par poste et par effet (lire, écrire, supprimer, envoyer), avec des exceptions par action ; pas de
  distinction entre l'écrit et la voix au départ. Ce sont des données de l'instance, réglées dans l'Atelier. Au
  départ, la table reproduit ce qui se passe aujourd'hui : lire seule, tout le reste montré d'abord. Le mot est
  « droit » ; « une permission » garde son sens du dictionnaire.
- **Q5, le 29/11 : le core envoie le droit avec la demande.** « Ok » : le poste l'applique à la place de son réglage ;
  sans droit reçu, il garde « à valider ». Le « à valider » en dur de Lun'Acedia disparaît. C'est un ajout au
  contrat. Ce que cela engage lui a été dit : le poste fait confiance au droit envoyé, et la liaison appairée
  reste la seule garde, comme pour les actions directes d'aujourd'hui.
- **Q6, le 29/11 : les gestes d'abord.** « Ok » : la table des ordres commence par les sept gestes sur une carte
  (valider, refuser, envoyer, annuler, plus tard, c'est fait, vu). Leurs mots sont des données de l'instance. Un
  message qui est le geste seul est tranché par le code, sans le modèle ; une phrase libre passe encore par le
  modèle, qui la traduit vers une ligne de la table sans décider. Les ordres qui lancent une action restent
  confiés par le modèle.
- **Q7, le 29/11 : l'envoi à part, après les droits.** « Ok » : F6 reste entière et devient un chantier séparé, avec
  son plan et sa relecture. Dans la table de départ, « envoyer » est au niveau « jamais » jusque-là. Une retouche
  se fait tôt : la carte d'un brouillon de réponse cesse d'annoncer un envoi.
- **Q8, le 29/11 : le lot 1 avant le rodage, les lots 2 et 3 après.** « Ok » : les prérequis (Q1 à Q3, et le poste
  en pause qui n'est plus offert) avant le 08/12 ; les droits, puis les gestes, après. La réserve lui a été dite :
  la durée du lot 1 n'est pas chiffrée avant son plan ; si le plan montre qu'il ne tient pas avant le rodage, il le
  saura avant tout code.

Les huit questions sont tranchées. La suite : le plan du lot 1 dans `docs/plans/`, contesté, puis son « validé ».

## 6. Ce que font les autres

**Le protocole MCP, révision du 28/07/2026**, relu à la source le 29/11 (la page du mécanisme,
`modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr`, et celle de l'élicitation ; lues par un outil
qui résume, le schéma formel n'a pas été lu). La veille (source AGT-01) disait vrai sur l'essentiel. Ce qui se
transpose à la voie B de Q2 :

- **Un résultat d'un type à part**, « information requise », au lieu d'une erreur : le serveur ne prépare rien et
  dit ce qu'il lui manque.
- **Chaque information demandée a une clé**, un message lisible qui dit pourquoi, et un schéma plat : texte, nombre,
  booléen, date, ou un choix parmi des valeurs qui portent chacune un libellé.
- **La relance est la même requête**, avec les réponses rangées sous les mêmes clés. Chaque réponse porte une
  action : accepter, décliner, annuler.
- **Le serveur ne garde aucun état** : il rend une chaîne opaque que le client renvoie telle quelle, et dont il
  vérifie lui-même l'intégrité. Il ne suppose pas que le client relancera.
- **Aucune borne** de tours ni de délai n'est fixée par le texte lu ; s'il manque encore quelque chose, le serveur
  redemande plutôt que de répondre une erreur.
- **Un secret ne se demande jamais par ce chemin** (mot de passe, clé, jeton, moyen de paiement).

Ce qui ne se transpose pas tel quel : le mécanisme ne couvre que l'appel d'un outil nommé, pas une demande en langage
libre confiée à un agent ; et le texte ne parle ni de validation ni de droits.

OpenAmika, la référence de la présence, n'a pas été relue sur ce point.

## 7. Les trous que le chantier porte, et où ils tombent

| Trou | Ce qu'il dit | Où il tombe |
|---|---|---|
| T7 | le poste ne reçoit qu'une phrase réécrite | lot 1 : la phrase de CrOliX et ce qu'il a précisé partent avec la demande ; fermé à l'écrit le 03/12/2026 (lun-docs#266, « La demande dans ses mots ») : `request` est fait de ses mots |
| T8 | le modèle du core ne sait rien des agendas ni des adresses | lot 1, voie B de Q2 |
| T9 | l'agent de Lun'Acedia ne choisit ni l'expéditeur ni l'agenda | lot 1, Q3 (Lun-Ecosystem/lun-acedia#122) |
| T10 | la date et l'agenda se décident par deux modèles | lot 1 (Lun-Ecosystem/lun-anima#165) |
| T19 | un poste en pause locale est offert comme en service | lot 1 |
| T12 | trois définitions de ce qui se valide ensemble | lot 3, à cadrer avec la table des gestes |
| T15 | « C'est fait », deux décisions pour une | lot 3 |

**Où en est le lot 1, le 29/11.** Il est livré sous la forme des champs à demander (v1.9 du contrat), avant le
rodage ; le détail est dans le [plan](../plans/2026-11-29-prerequis-avant-action.md), « La voie A ». T19 est fermé
(un poste en pause locale n'est plus offert). T8 et T10 le sont en partie : Natsume connaît les champs à demander de
deux actions, et reprend les mots de CrOliX pour une date. Q3 est précisée par la mesure : Natsume ne voit que les
champs à demander ; les champs obligatoires restent vérifiés par le poste. Reste après le rodage : le filet du poste,
la phrase de CrOliX envoyée au poste, les droits, les gestes tranchés par le code, l'envoi.

## 8. Hors périmètre, et non vérifié

- **Hors périmètre** : la parole spontanée et les surfaces (Lun-Ecosystem/lun-docs#240, #241) ; les ordres donnés à
  Lun'Luxuria sur le poste ; un changement du modèle ou du fournisseur.
- **Non vérifié** : rien n'a été rejoué contre un modèle ni sur l'instance ; la fréquence réelle d'une date comblée
  n'est pas mesurée ; le poids d'un catalogue dans la consigne de Natsume n'est pas chiffré ; le schéma des règles de
  tri de Lun'Acedia n'a pas été lu ; les réglages réels de l'instance ne sont pas lus.
