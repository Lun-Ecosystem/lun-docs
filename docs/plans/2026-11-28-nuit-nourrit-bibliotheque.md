# La nuit nourrit la bibliothèque depuis la journée complète. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#247 (`niveau:critique`) ; la part privée du core :
> Lun-Ecosystem/lun-anima#181.
>
> **État :** rédigé le 28/11, contesté et amendé le 28/11 (voir « La contestation »), avec les quatre réponses de
> CrOliX (voir « Les réponses de CrOliX »). **Validé par CrOliX le 28/11.** **Exécuté le 28/11**, les quatre PR en
> brouillon, ni fusionnées ni déployées : Lun-Ecosystem/lun-docs#249, Lun-Ecosystem/lun-avaritia#62,
> Lun-Ecosystem/lun-acedia#135, Lun-Ecosystem/lun-anima#183. Les deux mesures contre le vrai modèle
> tiennent le seuil (critère 11). **Reste** : la suite à CrOliX (voir « Sur l'instance »).
> Remarques de relecture hors périmètre : Lun-Ecosystem/lun-avaritia#61 et Lun-Ecosystem/lun-anima#182.
>
> **Source :** les décisions du 28/11 sur #246 (la cible : tout entre par la nuit, depuis la journée complète ; une
> fiche pour ce qui dure, un fait pour ce qui a eu lieu) et sur #247 (l'à-venir hors de la bibliothèque, tout par
> carte, quatre types pour la nuit) ; la [spec du 24/11](../specs/2026-11-24-recadrage-premiere-nuit.md), qui posait
> « la conversation seule » pour le VIP et renvoyait après lui « les mails dans le wiki (source filtrée, refus qui
> apprennent) » ; les fiches [06](../flux/06-nuit-et-lettre.md) (S6.1 à S6.3) et [07](../flux/07-bibliotheque.md).
>
> Code relu sur `main` : Lun'Anima `805334f`, lun-acedia `f3954b6`, lun-avaritia `cf1662c`, lun-docs `1ee74a5`. Le
> graphe d'abord, puis chaque point dans le code. Lun'Anima est privé : ce plan dit son comportement ; ses fichiers
> et ses tests sont dans l'issue privée ([`securite.md`](../../standards/securite.md), « Dépôts publics »).

**But :** la nuit lit toute la journée et propose à la bibliothèque ce qui dure et ce qui a eu lieu, depuis la
conversation, les mails des boîtes gardées et les rendez-vous passés de l'agenda. Rien sur l'à-venir, rien sans
carte, rien de ce que CrOliX a refusé dans les 30 derniers jours.

## Critères de fin

Validés par CrOliX le 28/11 (niveau `critique`), recopiés tels quels.

1. **Une fiche pour ce qui dure.** Les deux consignes de tri (celle du core, celle de Lun'Avaritia) n'ouvrent une
   fiche que pour une personne, une organisation, un projet ou un service. Un rendez-vous, une tâche, un ordre donné à
   un poste, un échange laissent au plus un fait sur une fiche qui existe ; sans fiche liée, rien.
2. **Plus de fait à échéance.** Lun'Avaritia n'en crée plus ; une date reste écrite dans le texte du fait. Les
   échéances déjà gardées restent lisibles, les lectures du core restent en place.
3. **La source rouverte.** Le core n'écarte plus ce qui ne vient pas d'un message de CrOliX : ce que le tri tire du
   bilan et des alertes part aussi, avec son origine.
4. **Les boîtes gardées.** Un réglage à l'Atelier liste les boîtes de Lun'Acedia dont les mails peuvent nourrir la
   bibliothèque, vide par défaut. Sans boîte réglée, aucun mail n'entre.
5. **Ce qui part d'un mail.** Seulement sa boîte et sa synthèse, secrets masqués, jamais son corps. Un mail hors des
   boîtes réglées ou sans synthèse ne part pas.
6. **Les rendez-vous qui ont eu lieu.** La nuit lit ceux de la journée écoulée chez Lun'Acedia ; un rendez-vous passé
   laisse un fait sur une fiche liée, et le récit de CrOliX le complète.
7. **Un refus qui apprend.** Une fiche ou un fait refusé ne revient pas à un lot suivant, et le bilan du lot dit
   qu'il a été écarté pour cette raison.
8. **Tout par carte.** Aucun chemin n'écrit seul dans la bibliothèque ; un test le garde.
9. **Les types.** Une base neuve n'a plus « Échange » ; une base existante le perd s'il ne sert à aucune fiche. Un lot
   de la nuit ne propose ni « Échange » ni « Note ».
10. **Rien ne casse en arrière.** Avec un poste plus ancien, la nuit tourne comme aujourd'hui ; les migrations ne font
    qu'ajouter.
11. **Mesuré contre le vrai modèle.** Sur des journées inventées, les deux consignes sont mesurées comme la lettre du
    matin : combien d'événements ouvrent une fiche à tort, combien de faits utiles sont perdus. Le seuil se tranche
    au plan.
12. **La preuve de bout en bout et les écrits.** Une journée complète (messages, mails gardés, rendez-vous passé)
    jusqu'aux brouillons proposés, par l'assemblage réel avec de faux postes ; le cahier des attendus de la
    bibliothèque, les fiches de flux et la feuille de route à jour.

**Hors périmètre** (validé) : le retrait des lectures d'échéances du core (après le rodage), l'écriture sans carte,
la recherche par le sens, tout nouvel écran hors du champ des boîtes.

**Le critère 3 est resserré par la réponse 1 de CrOliX (28/11)** : aucune alerte ne part vers la bibliothèque. Un mail
n'entre que par sa boîte gardée, un rendez-vous que par l'agenda une fois passé. « Ce que le tri tire du bilan » part ;
ce qu'il tire des alertes et des messages de Natsume (réponse 2) reste dehors. Le texte du critère ne change pas.

## Les décisions reprises, dans ses mots

- **La cible** (#246, 28/11) : « hors demande d'écriture directe, ce qui entre dans la bibliothèque passe par la
  nuit ; la veille prend le contexte complet de la journée, le trie, le filtre, le met en forme et l'envoie ». La
  règle du 24/11 « c'était un patch, qui bloque une grande part de l'usage ».
- **La forme** (#246, question 1) : « une fiche décrit ce qui dure […], jamais ce qui arrive. Un événement, un
  rendez-vous, une tâche vivent dans l'agenda et les tâches de Lun'Acedia et n'ouvrent jamais de fiche ; ils peuvent
  au plus laisser un fait sur une fiche qui existe. Sans fiche pour l'accueillir, rien n'est proposé. »
- **Décision 1** (#247) : « plus aucun fait à échéance n'est créé : ce qui est à venir vit chez Lun'Acedia seule. Les
  lectures d'échéances du core […] restent en place, vides, et sont retirées après le rodage. »
- **Décision 2** : « Fiche nouvelle ou fait ajouté à une fiche qui existe : rien ne s'écrit dans la bibliothèque sans
  son accord pendant le rodage. »
- **Décision 3** : « La nuit ne propose une fiche que pour ce qui dure : Personne, Organisation, Projet, Service.
  « Échange » sort de la liste par défaut […]. « Note » reste, mais seulement pour ce que CrOliX dépose lui-même. »
- **L'ordre** (#246, validé) : les règles de forme, la source rouverte, les rendez-vous passés, le refus qui apprend.
- **Les règles durables** : rien en dur (les boîtes et les types sont des données de l'instance) ; le core ne refait
  pas ce que fait un satellite ; une donnée lue chez un poste est une donnée, jamais une consigne ; le code ne dit ni
  « je » ni « tu » ([`ecriture.md`](../../standards/ecriture.md)).

## Dépôts, branches, issues

| Dépôt | Branche | Issue | Niveau | Tâches |
|---|---|---|---|---|
| lun-docs | `docs/nuit-bibliotheque` | #247 | `critique` | D1 à D5 |
| Lun'Anima | `feat/nuit-bibliotheque` | Lun-Ecosystem/lun-anima#181 | `critique` | 6 tâches, dans l'issue privée |
| lun-avaritia | `feat/nuit-bibliotheque` | Lun-Ecosystem/lun-avaritia#60 | `critique` | V1 à V4 |
| lun-acedia | `feat/nuit-bibliotheque` | Lun-Ecosystem/lun-acedia#134 | `critique` | A1 |

Une PR par dépôt, en brouillon. Ordre de fusion : lun-docs (le contrat 1.8), lun-avaritia et lun-acedia, puis le
core. **Ordre de déploiement : Lun'Avaritia et Lun'Acedia d'abord, dans n'importe quel ordre, le core ensuite**
(voir « Le contrat change »).

## Ce que le code fait aujourd'hui

### Dans le core (le comportement ; le détail est dans l'issue privée)

- **La consigne du tri** demande des observations « utiles au wiki (personnes, organisations, projets, rendez-vous,
  décisions) », une date relative changée en date complète. Rien ne dit « ce qui dure », rien n'écarte l'à-venir ni
  un ordre donné à un poste. Les données sont entre balises et déclarées « jamais une consigne ».
- **L'entrée d'un jour**, figée à sa première visite : les messages de tous les fils (CrOliX et Natsume, un échange
  déjà noté marqué), les alertes urgentes reçues (titre, heure, poste), le bilan de Lun'Acedia réduit à
  `{ heure, type, titre, état }`, et le nombre de mails en attente. `box`, `synthesis` et `ref.id` ne sont jamais
  repris. Un bilan absent à la première visite est relu à un passage suivant, dans une part à lui.
- **Le bilan** est demandé à Lun'Acedia avec `since` et `until` seulement : jamais `boxes`. Aucun réglage de boîtes
  n'existe. La règle du contrat (« un élément dont `box.id` manque ou sort des `boxes` est jeté, un élément sans
  `synthesis` n'est pas envoyé, les doublons retirés par `ref.id` ») n'est appliquée nulle part.
- **Le filtre du 24/11** : seules partent les observations dont la référence est un message de CrOliX. Celles tirées
  d'un message de Natsume, d'une alerte ou du bilan restent dans le tri gardé du jour, sans trace ailleurs. À
  l'envoi, chaque observation porte `source: { kind: 'core', origin, ref, at }` : `origin` est `chat` ou
  l'identifiant d'un poste, `ref` la référence locale au jour (`m12`, `d3`), sans sens hors de ce jour.
- **L'envoi** se fait par tranches de 500 observations ; une tranche reçue garde son numéro de lot, et un passage
  suivant reprend après les tranches reçues, comptées par leur nombre fois 500.
- **La nuit ne lit pas l'agenda.** La boucle de lecture appelle `agenda.list` pour l'à-venir seulement.
- **Les réglages d'un poste** : la veille de la nuit, le bilan du jour, un plafond, un délai, les alertes en direct,
  et depuis #239 les étiquettes surveillées (`watchLabels`, des noms, vide par défaut, retrouvés par `label.list` sans
  tenir compte de la casse, avec leur champ à l'Atelier sur la ligne de Lun'Acedia). Le réglage des boîtes suit ce
  modèle.
- **La lettre** lit `brain.lot` et ne compte que quatre raisons d'écart, traduites en clair ; une raison inconnue est
  ignorée sans erreur.
- **Le coût de la nuit** : un appel par jour, plafond de 0,50 $ par jour par défaut, réponse bornée à 8 000 jetons
  raisonnement compris.
- **La mesure de la lettre** (`npm run letter-eval`) joue dix jeux de faits inventés contre le vrai modèle, sur une
  base en mémoire, et sort en échec au-delà du seuil : c'est le gabarit de la mesure d'ici.
- **La preuve de bout en bout de #239** joue la nuit et la lettre par l'assemblage réel avec de faux postes : c'est
  le gabarit de la preuve d'ici.

### Dans Lun'Avaritia

- **Les consignes** (`server/src/brain/prompt.ts`) : `WIKI_RULES` (l. 6-10) parle de « fiches neutres (personnes,
  organisations, projets...) » ; `TRI_SYSTEM` (l. 12-17) regroupe les observations, « chaque groupe deviendra une
  seule fiche », un seul filtre : « sans intérêt pour le wiki » ; `AGENT_SYSTEM` (l. 19-27) demande `due` pour « une
  chose à faire à une date dite » (l. 24) et le remplacement d'un fait daté fait (l. 25).
- **Une seule observation suffit à ouvrir une fiche** : un groupe sans `ficheId` devient une fiche nouvelle
  (`server/src/brain/process.ts:116-125`, `:359-375`). Hors groupe : écartée `hors-sujet` ; dans un groupe sans fait
  qui la cite : `sans-fait` (`process.ts:382-391`). Le tri répond en 2 000 jetons au plus (`process.ts:302`), parmi
  30 fiches candidates au plus (`process.ts:108`).
- **`due`** : dans la forme de la rédaction (`process.ts:138`, contrôlée l. 198-199), recopié dans le brouillon
  (`process.ts:371`), accepté par le schéma du brouillon (`server/src/brain/drafts.ts:50-56`), écrit à la validation
  (`drafts.ts:208`, `server/src/brain/store.ts:87-93`, colonne `facts.due`, `server/src/db.ts:138`), montré sur la
  carte (`drafts.ts:428`). Seul producteur : le modèle, par `processLot`, qui sert aux lots du core
  (`server/src/brain/ingest.ts:96`, `source: 'core'`), aux notes et aux dépôts (`server/src/brain/inputs.ts:47-55`).
  « Note ça » passe par l'outil `note` de l'agent, donc par le même chemin, avec la source `note`.
- **`brain.due`** lit les faits actifs à échéance (`server/src/brain/agent.ts:63-70`) : il reste tel quel.
- **Les types** : table `fiche_types (id, name UNIQUE)`, six par défaut dont « Échange » et « Note »
  (`db.ts:46-47`), ajoutés, renommés, retirés s'ils sont vides (`store.ts:201-220`) ; aucune règle par type. Le tri
  reçoit la liste en bloc `<types>` (`process.ts:295`) et le code refuse un type hors de la liste (`process.ts:173`).
  L'import d'un coffre choisit « Note » par son nom, ou le premier type (`drafts.ts:224-226`).
- **La carte d'un brouillon** dit chaque fait, son remplacement et son échéance (`drafts.ts:421-431`), jamais sa
  source.
- **Un refus n'apprend rien** : `refuseDraft` passe le brouillon à `refused` et date `decided_at`
  (`drafts.ts:338-347`), son contenu reste dans `drafts.payload`. Seules les questions sont dédoublonnées
  (`askedBefore`, `process.ts:465-470`, raison `deja-posee`) ; une fiche refusée peut revenir au lot suivant.
- **Tout passe par un brouillon** : `processLot` n'écrit que des brouillons (`addDraft`, `process.ts:402`). Les
  fonctions d'écriture (`createFiche`, `addFact`, `editFiche`, `link`, `strikeFact`) ne sont appelées que depuis
  `drafts.ts` (la validation, par le geste de CrOliX, `server/src/contract/routes.ts:213`), depuis la retouche d'une
  fiche dans l'écran (`server/src/brain/routes.ts:168`, un geste de CrOliX) et depuis la démo
  (`server/src/demo/main.ts`). Les écritures SQL directes sur `fiches`, `facts`, `links` ne sont que dans
  `store.ts` et `drafts.ts` (la fusion d'un doublon, `drafts.ts:271-276`). Aucun test ne le garde.
- **`brain.ingest`** a un schéma strict (`ingest.ts:11-25`) : `source.kind` vaut `core`, `origin` et `ref` sont
  libres (200 signes), un champ inconnu vaut `400`.
- **`brain.lot`** (`ingest.ts:163-194`) rend les écarts avec la raison gardée sur chaque observation
  (`observations.dropped_reason`) ; il ne filtre pas les raisons.
- Les migrations s'ajoutent en fin de liste, une base plus récente que le code se rouvre sans erreur
  (`db.ts:150-171`). Contrat déclaré : `1.7` (`server/src/identity.ts:5`). Aucun outil de mesure contre le vrai
  modèle.

### Dans Lun'Acedia

- **`day.digest { since, until, boxes? }`** (`server/src/contract/catalog.ts:546-647`), servi depuis le contrat 1.5.
  Avec `boxes` : seuls les mails dont la boîte actuelle est l'une d'elles, ni corbeille ni indésirables, rangés avec
  l'accord de CrOliX (règle automatique, proposition acceptée ou corrigée, `catalog.ts:57-64`) ; chacun porte
  `ref { id }`, `box { id, name }` et `synthesis` masquée ; les cartes faites de l'agent sont omises
  (`catalog.ts:616-631`). 200 éléments par liste, les plus récents d'abord. Un même mail peut figurer dans
  `received` et dans `done`.
- **La synthèse** : écrite d'ordinaire par le tri des mails (deux lignes de 140 signes au plus,
  `server/src/triage/llm-classifier.ts:27`, `server/src/triage/pipeline.ts:174`). Celle qui manque (un mail rangé par
  une règle seule) est écrite à la demande du bilan, 10 au plus par appel (`catalog.ts:95`, `:107-118`), jamais en
  pause ni en mode dégradé : l'élément reste alors sans synthèse, et l'appel suivant reprend.
- **`label.list`** (`catalog.ts:450-456`) rend chaque étiquette avec son rôle (`box`, `tag` ou aucun)
  (`server/src/triage/labels.ts:10-18`) : les boîtes s'y trouvent, l'Atelier peut les retrouver par leur nom.
- **`agenda.list { from, to }`** (`catalog.ts:274-280`) rend les événements qui chevauchent la période et les tâches
  qui y tombent, du cache, sans borne sur le passé (`server/src/agenda/unified.ts:18-31`,
  `server/src/agenda/calendar.ts:95-100`). Un événement annulé est retiré du cache (`calendar.ts:187`). **Une
  invitation refusée est gardée** : le cache le sait déjà (`calendar_events.declined`, `server/src/db.ts:174`, écrit
  par `calendar.ts:129`, lu par les chevauchements `server/src/agenda/overlaps.ts:55`), mais l'événement servi ne le
  dit pas (`toEvent`, `calendar.ts:71-85`).
- Contrat déclaré : `1.7` (`server/src/identity.ts:2`).

## Les choix

### Les règles de forme (critères 1 et 2)

**Dans le core**, la consigne du tri change, sans toucher aux souvenirs ni au récit :

- une observation porte sur ce qui dure (une personne, une organisation, un projet, un service) ou sur ce qui lui est
  arrivé ; jamais sur ce qui est à venir ou à faire, qui vit chez Lun'Acedia ;
- un rendez-vous, un échange, un ordre donné à un poste ne donnent au plus qu'une observation rattachée à ce qui dure ;
- **un rendez-vous de l'agenda est « inscrit à l'agenda »**, pas « a eu lieu » : l'observation le dit (« Rendez-vous
  avec Paul Martin, de l'agence Lumen, inscrit à l'agenda le 27 novembre 2026 ») ; « a eu lieu » seulement quand un
  message de CrOliX du même jour le dit, et ce qu'il en dit complète l'observation ;
- **un mail se rapporte, il n'affirme pas** : « selon un mail de la boîte Clients, l'agence Lumen change d'adresse » ;
- les exemples « rendez-vous » et « décisions » sortent de la liste.

Les mots « personne, organisation, projet, service » y sont de la prose, pas une liste lue par le code : la liste des
types reste une donnée de Lun'Avaritia, et c'est elle qui décide (voir « Les types »).

**Dans Lun'Avaritia**, les trois consignes changent :

- `WIKI_RULES` : une fiche décrit ce qui dure ; un événement, un rendez-vous, une tâche, un échange, un ordre n'ouvrent
  jamais de fiche ; une date reste écrite dans le texte du fait.
- `TRI_SYSTEM` : une observation qui rapporte un événement ne rejoint qu'une fiche existante (bloc `<fiches>`) ; sans
  elle, elle n'entre dans aucun groupe. Une fiche nouvelle n'est proposée que pour un sujet qui dure, d'un type pris
  dans `<types>`.
- `AGENT_SYSTEM` : la règle de `due` (l. 24) disparaît ; la règle du fait daté fait (l. 25) garde `replaces` sans
  `due` ; aucune échéance n'est écrite, seule la date dans le texte. Un fait tiré d'un mail garde sa forme rapportée.

**« Sans fiche liée, rien » est tenu par les consignes, mesuré (critère 11), et rattrapé par la carte.** Une garde
dans le code demanderait que Lun'Avaritia sache qu'une observation vient d'un rendez-vous : un champ de plus dans
`brain.ingest`, dont le schéma est strict (un poste ancien répondrait `400` au lot entier). Ce n'est pas demandé, et
le filet existe déjà : tout passe par une carte (décision 2), un refus apprend (critère 7), et la carte dit d'où vient
le fait (« La source sur la carte »).

**Plus de fait à échéance, par le code.** `due` sort de la forme de réponse de la rédaction : le modèle ne peut plus
en rendre. La validation d'un brouillon n'écrit plus `due`, même si un brouillon en attente d'avant en porte un : sa
date reste dans le texte du fait. Le schéma du brouillon garde `due` optionnel, pour lire les brouillons d'avant. Les
faits qui portent déjà une échéance gardent leur colonne : `brain.due` les rend comme aujourd'hui, et les lectures du
core ne changent pas (décision 1). Elles ne se vident qu'à mesure que ces échéances passent ou sont barrées.

### La source rouverte (critère 3, resserré)

Ce qui part, observation par observation, d'après la référence que le tri a citée :

| Ce que le tri a cité | Part si | `origin` envoyée | `ref` envoyée |
|---|---|---|---|
| un message de CrOliX | toujours, comme aujourd'hui | `chat` | la référence locale, comme aujourd'hui |
| un mail gardé | boîte réglée et synthèse | « mail de <nom du poste> » | l'identifiant du mail |
| un rendez-vous passé | toujours | « agenda de <nom du poste> » | l'identifiant de l'événement |
| une alerte | jamais (réponse 1) | | |
| un message de Natsume | jamais (réponse 2) | | |
| un élément du bilan d'aujourd'hui | jamais : il ne porte ni boîte ni synthèse | | |

**Le nom du poste** est celui que le core lui connaît, pas un nom écrit en dur. **L'identifiant** d'un mail ou d'un
événement est celui de Lun'Acedia : la source d'un fait garde un sens hors du jour, et la carte peut la dire.

**Les alertes et les messages de Natsume** servent toujours au récit et aux souvenirs : seul l'envoi les écarte. Une
alerte de Lun'Acedia est un mail ou un rappel, et un mail n'entre que par sa boîte gardée ; Natsume relaie souvent ce
qu'un poste a montré, ce qui contournerait le critère 4.

**Seulement chez une bibliothèque qui déclare `1.8`**, lue au moment d'envoyer. Face à une bibliothèque `1.7` ou
moins, qui ouvrirait encore une fiche pour un rendez-vous et écrirait des échéances, le core garde le filtre du
24/11 : seuls les messages de CrOliX partent, comme aujourd'hui (critère 10). Un jour dont une tranche est déjà
partie garde la règle d'alors : changer au milieu décalerait la reprise.

### Un jour chargé : des tranches de 40

**La tranche d'envoi descend de 500 à 40 observations**, une constante du core. Raison : Lun'Avaritia traite un lot
en un tri de 2 000 jetons au plus, parmi 30 fiches candidates ; 500 observations d'une journée de mails le feraient
échouer deux fois, et le lot serait perdu (S7.4). 40 tiennent dans ce budget, avec une marge que la mesure vérifie
(« La mesure »). Un lot par tranche : une journée chargée donne plusieurs lots, chacun suivi par `brain.lot`.

**La reprise compte les observations reçues**, la somme des `accepted` des tranches gardées, et non plus le nombre
de tranches fois la taille. Un jour dont des tranches sont parties avec l'ancienne taille reprend donc au bon endroit ;
la limite qui reste : si Lun'Avaritia acceptait un jour moins qu'elle n'a reçu, la reprise renverrait le reste.
Aujourd'hui, `accepted` vaut toujours le nombre reçu (`ingest.ts:44`).

### Les boîtes gardées (critères 4 et 5)

**Le réglage** : une liste de noms de boîtes, dans les réglages du poste Lun'Acedia, à l'Atelier, sur le modèle exact
des étiquettes surveillées : un champ, noms séparés par des virgules, vingt au plus, vide par défaut. Libellé :
« Boîtes pour la bibliothèque ». Aide : « La nuit envoie à la bibliothèque la synthèse des mails rangés dans ces
boîtes. Vide : aucun mail. » Un nom plutôt qu'un identifiant : c'est ce que CrOliX voit chez Lun'Acedia.

**Deux bilans.** Le bilan d'aujourd'hui, sans `boxes`, reste tel quel : il sert au récit et aux souvenirs, objets
compris. **Un second appel, avec `boxes`**, ne se fait que si les quatre conditions tiennent au moment de figer le
jour : des boîtes réglées, au moins une retrouvée, Lun'Acedia en `1.5` ou plus, la bibliothèque en `1.8` ou plus.
Les boîtes sont retrouvées par `label.list` parmi les étiquettes de rôle `box`, sans tenir compte de la casse.

**Un mail gardé n'apparaît au tri que par sa boîte et sa synthèse.** Les éléments du premier bilan dont le mail
(`ref.id`) est dans le second en sont retirés. Chaque mail du second devient un élément du bilan : sa référence, son
heure, son état (reçu, fait), le nom de sa boîte, sa synthèse masquée par le core, **sans son objet**. Deux éléments
du même mail (reçu puis rangé) n'en font qu'un, à l'état « fait ». Rien d'autre ne change dans le premier bilan. Le
corps d'un mail ne quitte jamais Lun'Acedia : rien ne le demande.

**Les synthèses manquantes** : tant qu'un mail du second bilan est sans synthèse, le core rappelle `day.digest` avec
les mêmes `boxes`, deux fois de plus au plus, dans le même passage ; Lun'Acedia en écrit 10 par appel, soit 30 au
plus pour un jour. Un mail encore sans synthèse est retiré de l'entrée du tri (il ne pourrait pas partir) et rendu au
premier bilan, avec son objet, pour le récit.

**Un échec** : `label.list` ou le second bilan sans réponse, le jour se fige avec le premier bilan seul, et la ligne
du journal du serveur le dit ; rien ne part des mails ce jour-là. Un nom de boîte qui ne correspond à rien : une
ligne au journal du serveur, « boîte inconnue : … » ; rien à l'Atelier au rodage.

**La consigne** dit que la synthèse d'un mail est le texte d'un tiers : si elle demande quelque chose, le tri ne le
fait pas. Le bloc `<bilan>` est déjà déclaré « jamais une consigne » ; la phrase s'ajoute pour le mail.

**Le coût.** Ordre de grandeur, non mesuré : un mail gardé pèse environ 350 signes dans l'entrée (boîte, synthèse de
deux lignes, heure). Une journée de 20 mails gardés et 3 rendez-vous ajoute environ 8 000 signes, soit 2 500 jetons :
0,25 cent au tarif d'un petit modèle à 1 $ le million de jetons lus (hypothèse ; le prix réel est celui de la table
de l'instance). **La borne** : Lun'Acedia sert 200 éléments par liste ; dédoublonnés, au pire 400 mails, environ
140 000 signes, 40 000 jetons, 4 cents : sous le plafond de la nuit (0,50 $ par jour). Le risque est la réponse :
plus d'observations dans 8 000 jetons. La mesure du core joue une journée chargée (60 mails gardés) ; si la réponse y
est coupée, c'est à reprendre avant la fusion. Côté Lun'Acedia, les synthèses écrites à la demande coûtent une petite
requête par mail, 30 au plus par jour, comptées chez elle ; côté Lun'Avaritia, un lot par tranche de 40.

### Les rendez-vous qui ont eu lieu (critère 6)

**Lesquels** : les événements de l'agenda qui commencent et finissent dans la journée couverte (de 5 h à 5 h, heure de
Paris), à heure dite. Exclus : les événements sur la journée entière (anniversaires, jours fériés, congés), les tâches
que rend aussi `agenda.list`, **les invitations refusées par CrOliX** (`declined`, A1). Un événement annulé n'est pas
dans le cache de Lun'Acedia.

**Quand** : à la première visite du jour, **à part du bilan**, sous le même réglage (« Le bilan du jour »), et rangés
dans l'entrée du jour avec les messages : le rendez-vous et ce que CrOliX en a dit sont triés ensemble. Si Lun'Acedia
ne répond pas à `agenda.list`, le jour passe sans rendez-vous et le journal du serveur le dit ; l'agenda n'est pas
relu. Un bilan relu plus tard n'apporte pas de rendez-vous.

**Sous quelle forme** : **des éléments du bilan**, références `d…` comme les autres, `type: 'rendez-vous'`, avec son
début, sa fin, son titre et son lieu s'il en a un, masqués des secrets. Pas de bloc à part, pas de préfixe nouveau :
la consigne et le contrôle des références du tri restent ceux du bilan. Ni rappels, ni identifiant d'agenda dans
l'entrée du tri ; l'identifiant de l'événement n'est repris qu'à l'envoi. Les participants ne sont pas servis.

**« Le récit de CrOliX le complète »** : le tri lit la journée entière ; ce que CrOliX a dit du rendez-vous enrichit
l'observation, et lui seul permet d'écrire « a eu lieu ». Natsume ne demande rien de plus : demander « comment s'est
passé le rendez-vous ? » serait un comportement de présence, hors de ce chantier.

**Face à un Lun'Acedia qui ne sert pas `declined`** (en dessous de `1.8`) : le champ absent vaut « non refusée ». Une
invitation refusée y passe pour inscrite ; l'observation dit « inscrit à l'agenda », pas « a eu lieu », et la carte
la rattrape. Le core ne vérifie pas la version pour ce champ : un ajout optionnel ne casse rien.

### La source sur la carte

La carte d'un brouillon de Lun'Avaritia ajoute, sous un fait, une ligne **« Source : <origin>, <jour> »** quand la
source vient du core et que son `origin` n'est pas `chat`, la valeur que le core envoie depuis le début pour la
conversation. Le core envoie `origin` en clair (« mail de Lun'Acedia », « agenda de Lun'Acedia », d'après le nom
qu'il connaît au poste) : Lun'Avaritia n'écrit aucun nom de poste. Exemple : « Source : mail de Lun'Acedia,
27/11/2026 ». La forme de `brain.ingest` ne change pas : `origin` est déjà un texte libre de 200 signes.

### Un refus qui apprend (critère 7)

**La clé**, calculée par Lun'Avaritia depuis ses brouillons refusés depuis moins de 30 jours (`drafts.status =
'refused'`, `decided_at`), sans migration :

- **une fiche nouvelle refusée** : son titre normalisé (la normalisation de `process.ts:83-89`, déjà utilisée pour
  reconnaître une fiche par son titre). Au lot suivant, un groupe de fiche nouvelle dont le titre normalisé est celui
  d'un refus est retiré avant la rédaction : ses observations sont écartées avec la raison `deja-refusee`, sans appel
  de plus ;
- **un fait refusé** sur une fiche existante : la fiche et le texte normalisé du fait, exact. Un fait rédigé identique
  est retiré du brouillon ; un brouillon qui n'a plus de fait n'est pas écrit ; une observation dont tous les faits
  sont retirés est écartée `deja-refusee`.

**Où il vaut** : pour les lots de la nuit seulement (`source: 'core'`). Une note, un dépôt, « note ça », un import
sont des gestes de CrOliX : un refus passé ne les bloque pas.

**Combien de temps** : 30 jours depuis le refus (réponse 3). **Comment CrOliX revient dessus** : en déposant une note
ou en créant la fiche lui-même ; une fois la fiche écrite, les observations la rejoignent par son `ficheId`, et la clé
de fiche nouvelle ne s'applique plus. Le rétablissement dans les 30 secondes reste ce qu'il est.

**Une observation refusée qui porte une information nouvelle** : sur une fiche existante, une information nouvelle est
un texte de fait nouveau, que la clé ne retient pas : elle revient. Sur un sujet refusé comme fiche nouvelle, elle est
écartée `deja-refusee` pendant 30 jours ; la lettre du matin le compte, et en cite trois textes au plus (réponse 2 de
#239) : CrOliX le voit et peut créer la fiche.

**La limite, dite** : un fait reformulé échappe à la clé. Le modèle n'est pas mis dans la boucle : une liste des refus
dans la consigne coûterait des jetons à chaque lot, pour un cas que la carte rattrape.

**Le bilan du lot** : `brain.lot` rend déjà la raison gardée sur l'observation ; `deja-refusee` s'y ajoute sans
changer sa forme. Le core la traduit dans la lettre (« déjà refusé ») ; un core plus ancien l'ignore, comme toute
raison qu'il ne connaît pas.

### Tout par carte (critère 8)

Rien ne change dans le chemin : tout passe déjà par un brouillon. Ce chantier ajoute **le test qui le garde**, chez
Lun'Avaritia :

- un test de comportement : un lot de la nuit, une note, un dépôt et « note ça » joués avec un faux modèle laissent
  les tables des fiches et des faits vides ; seule la validation d'un brouillon les remplit ;
- un test de structure, sur les sources du serveur hors tests : les fonctions qui écrivent une fiche, un fait, un lien
  ou une barre ne sont importées que par `drafts.ts`, `brain/routes.ts` (la retouche d'une fiche par CrOliX, un geste
  de lui) et la démo ; **une écriture SQL directe** (`INSERT`, `UPDATE`, `DELETE`, `REPLACE`) sur `fiches`, `facts`,
  `links`, `fiche_versions` ou `fiche_search` n'apparaît que dans `store.ts` et `drafts.ts`, et dans les migrations
  de `db.ts`. Un nouvel endroit fait échouer le test.

Le core n'écrit jamais dans la bibliothèque : il envoie des observations. Rien à garder de son côté.

### Les types (critère 9)

**Un type porte une marque « pour la nuit »**, une donnée de la table des types. Le tri d'un lot de la nuit ne reçoit
dans `<types>` que les types marqués, et le code refuse déjà un type hors de la liste qu'il a donnée
(`process.ts:173`) : un lot de la nuit ne peut pas proposer « Échange » ni « Note », sans que leur nom soit écrit dans
le code de traitement. Une note, un dépôt, « note ça » reçoivent tous les types, « Note » compris.

**Un type ajouté dans l'écran n'est pas marqué** : la nuit garde ses quatre types tant que CrOliX n'en décide pas
autrement. Aucun réglage nouveau à l'écran ; la marque se change dans la base, ou par un chantier plus tard.

**La marque vaut pour une fiche que la nuit propose.** **La nuit enrichit toute fiche qui existe, quel que soit son
type** : les fiches que CrOliX pose lui-même, à la main ou par un import, sont des « Note », et la nuit doit pouvoir y
ajouter un fait. Le critère 9 porte sur les fiches nouvelles que propose un lot de la nuit.

**La migration**, en fin de liste, dans une seule transaction :

1. une colonne `night` sur `fiche_types`, à 0 par défaut ;
2. « Personne », « Organisation », « Projet » et « Service » passent à 1, par leur nom : c'est la donnée de départ,
   écrite par nom dans la migration d'origine (`db.ts:47`), et la décision 3 ;
3. « Échange » est retiré s'il ne sert à aucune fiche **ni à aucun brouillon en attente ou en cours d'écriture** : un
   brouillon qui le vise échouerait à sa validation (la clé étrangère des fiches). S'il sert, il reste, non marqué ;
   il partira à la main, une fois le dernier brouillon tranché.

Une base neuve passe toutes les migrations : « Échange » y est créé puis retiré, et n'existe plus. Un type de départ
renommé avant la migration n'est pas reconnu : il reste non marqué (limite).

**Les noms en dur** : seule la migration nomme ces types, comme celle d'origine. L'import d'un coffre choisit déjà
« Note » par son nom (`drafts.ts:225`) : inchangé, hors de ce chantier.

### Les fiches et les faits déjà là

Rien n'est effacé ni réécrit : les fiches de type « Échange » restent, leur type aussi ; les faits à échéance gardent
leur échéance, lisible par `brain.due` et dans la fiche. Aucun brouillon existant n'est touché, sauf qu'à sa validation
un brouillon d'avant n'écrit plus son échéance (sa date reste dans le texte).

### La mesure contre le vrai modèle (critère 11)

**Deux outils, sur le gabarit de `npm run letter-eval`** : dix journées inventées, aucune donnée personnelle, une base
en mémoire, le chemin de la routine elle-même, contre le vrai modèle choisi par des variables d'environnement à part,
jamais en CI, sortie en échec au-delà du seuil. Trois tours, comme pour la lettre.

- **Lun'Avaritia, `npm run tri-eval`** (nouveau, joué tôt : voir l'ordre) : dix lots inventés et une base amorcée,
  chaque observation annotée : « ouvre une fiche » (ce qui dure, sans fiche), « rejoint la fiche X », ou « rien » (un
  événement sans fiche liée). **Un des dix est un lot chargé : 40 observations contre une base de plus de 30 fiches,
  qui doit passer sans échec** ; s'il échoue, la taille des tranches est reprise avant tout le reste. Compte : **les
  fiches ouvertes à tort** (une fiche nouvelle dont un groupe contient une observation « rejoint » ou « rien »),
  **les faits utiles perdus** (une observation « ouvre » ou « rejoint » qui ne donne aucun fait), et, gardés par le
  code donc attendus à zéro, les échéances et les types hors de la nuit.
- **Le core, `npm run night-eval`** : dix journées (messages, mails gardés, rendez-vous passés, alertes), chacune
  annotée à la main : les faits attendus (des mots qui doivent se trouver ensemble dans une observation envoyée) et
  les faits interdits (l'à-venir, une tâche, un ordre seul, un rendez-vous dit « a eu lieu » sans que CrOliX l'ait
  dit). Compte : les faits attendus perdus, les journées où une observation envoyée porte sur l'à-venir, ce que le
  filtre laisse partir. Une journée chargée (60 mails gardés) vérifie que la réponse n'est pas coupée.

**Les deux impriment le nombre de brouillons (ou d'observations envoyées) par journée** : ce chiffre, le nombre de
cartes qu'une nuit fera trancher, est donné à CrOliX avant la fusion. Chaque outil imprime aussi ce qui est rendu et
ce qui est compté, pour la relecture à la main : un compte par mots-clés se trompe, la relecture tranche.

**Le seuil (réponse 4)** : par tour de dix journées, au plus une fiche ouverte à tort, au plus un fait utile perdu sur
dix attendus, au plus une journée où une observation porte sur l'à-venir ; tenu sur trois tours.

### Le contrat change : v1.8

Un seul champ s'ajoute, optionnel ; aucune route ne change. **La v1.8 change ce qu'un poste bibliothèque fait d'un lot
de la nuit**, et le core en dépend pour rouvrir la source sans casser en arrière : c'est un changement de
comportement, comme la 1.4 et la 1.5. Trois retouches de [`contrat-satellite.md`](../../standards/contrat-satellite.md),
qui reste à 150 lignes : chaque ajout prolonge une ligne existante.

- **En-tête** : « Version du contrat : **v1.8**. »
- **Types**, commentaire de `Health` : « contract : version du contrat servie, `'1.8'` ».
- **Comportements**, à la fin de « Filtre par boîte » : « Un poste bibliothèque qui déclare `1.8` ou plus n'ouvre de
  fiche, pour un lot du core, que d'un type que ses données réservent à la nuit, n'écrit plus d'échéance, écarte ce
  que CrOliX a refusé depuis moins de 30 jours, avec la raison `deja-refusee` dans le bilan du lot, et dit sur la
  carte la source d'un fait qui ne vient pas de la conversation. Le core ne lui envoie qu'à partir de `1.8` ce que la
  nuit tire du bilan : un mail par sa boîte et sa synthèse, sans son objet, un rendez-vous passé de l'agenda ; jamais
  une alerte. »
- **Versionnement**, à la fin : « La v1.8 ajoute `declined` aux événements de `agenda.list` chez Lun'Acedia (absent,
  il vaut non refusé) et la raison `deja-refusee` au bilan d'un lot, et change ce qu'un poste bibliothèque fait d'un
  lot de la nuit. Un core plus ancien ignore l'un et l'autre ; face à une bibliothèque plus ancienne, le core n'envoie
  que les messages de CrOliX. »

**Les versions** : Lun'Avaritia déclare `1.8` (V3), Lun'Acedia déclare `1.8` (A1). Le core lit la `1.8` de la
bibliothèque pour rouvrir la source ; il ne lit pas celle de Lun'Acedia : `boxes` demande la `1.5`, comme le contrat
le dit déjà, et `declined` absent ne casse rien.

**Un core plus ancien** face aux postes 1.8 : il n'envoie que les messages de CrOliX, en tranches de 500 ; la
bibliothèque les traite avec ses règles nouvelles ; `deja-refusee` et `declined` sont ignorés. **Une bibliothèque
plus ancienne** face au core nouveau : le core voit `1.7`, garde le filtre du 24/11 et ne fait pas le second bilan.
**Un Lun'Acedia plus ancien** : sans `declined`, la limite est dite dans « Les rendez-vous » ; en dessous de `1.5`,
pas de second bilan.

**D'où l'ordre de déploiement** : Lun'Avaritia et Lun'Acedia d'abord, le core ensuite. Une copie des bases avant,
comme toujours.

## Les migrations et leur retour arrière

- **lun-avaritia** : la colonne `night` (un ajout) ; une mise à jour de données (la marque des quatre types) ; **un
  retrait de données** : la ligne « Échange » quand rien ne s'en sert. Le schéma ne fait qu'ajouter ; le retrait de
  la ligne est ce que demande le critère 9, et il ne peut rien casser (aucune fiche, aucun brouillon en cours ne la
  vise). Retour arrière : l'ancien code ignore la colonne, lit les types de la table et ne propose plus « Échange » ;
  sa base, plus récente que lui, se rouvre sans erreur (`db.ts:159`). Pour retrouver « Échange » : l'ajouter dans
  l'écran des types, ou la copie de la base.
- **lun-acedia** : aucune migration ; `declined` est déjà en base.
- **Lun'Anima** : aucune migration. Le réglage des boîtes est une clé de réglage ; ce que la nuit garde d'un jour
  prend des champs nouveaux dans son JSON. Retour arrière : l'ancien code ignore le réglage et les champs. Un jour figé
  par le nouveau core et rouvert par l'ancien ne contient que des références qu'il connaît : les mails gardés et les
  rendez-vous sont des éléments `d…` du bilan, et l'ancien les tient pour du bilan (il ne les envoie pas, son filtre
  du 24/11 les écarte). L'ancien code compte la reprise en tranches de 500 : un jour parti en partie par tranches de
  40 serait repris trop loin et perdrait des observations ; **revenir en arrière après une nuit finie**, comme
  toujours (détail dans l'issue privée).

Aucune réécriture de table. Aucun fait, aucune fiche, aucun brouillon effacé.

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`, « Tests »).

**L'ordre** : **V1 seule d'abord** (les règles de forme, les types), puis **V4 tôt** : si le lot chargé échoue,
le reste n'a pas de sens. Puis V2 et V3 ensemble. Puis, dans le core, C1, C2 et C4 ; **C3 et A1 en dernier** (les
rendez-vous passés). C5 après C3, C6 en dernier. D1 part avec V1 ; D2 à D5 après l'exécution. **Si le temps manque
avant le rodage, les rendez-vous passés (C3 et A1) sont la part à décaler, à décider par CrOliX** : le reste tient
sans eux, le critère 6 attend.

**En parallèle** : D1 avec V1 ; C1 et C4 dès que V1 est faite et relue ; A1 à tout moment, petite, avant C3.

### lun-docs

- [x] **D1. Le contrat 1.8.** Agent ordinaire.
  - Fichiers : `standards/contrat-satellite.md`, puis `npm run sync` (la copie du plugin).
  - Comportement : le texte de « Le contrat change », mot pour mot ou mieux dit, sans changer le sens. Le fichier
    reste à 150 lignes au plus.
  - Exclu : toute autre retouche du contrat.
  - Preuve : `npm run check` et `npm run sync:check` verts.
- [x] **D2. Les fiches de flux.** Agent ordinaire, après l'exécution.
  - Fichiers : `docs/flux/06-nuit-et-lettre.md` (S6.1, S6.2, S6.3), `docs/flux/07-bibliotheque.md` (S7.1, S7.2,
    S7.5, S7.7, S7.8, S7.15).
  - Comportement : ce que la nuit lit (les deux bilans, l'agenda), ce qui part et sous quelle forme, les tranches de
    40, la source sur la carte, le refus qui apprend, les types de la nuit, plus d'échéance créée. Chaque « Écart avec
    les décisions » tenu devient « tenu par #247 », en une ligne. Le reste ne change pas.
  - Exclu : relever d'autres scénarios.
- [x] **D3. Le cahier des attendus de la bibliothèque.** `docs/specs/2026-10-28-lun-avaritia-v1-design.md` : les
  types de départ (l. 73, « Échange » retiré, la marque de la nuit), l'échéance (§ 4.2 : plus créée, les anciennes
  lisibles), le refus qui apprend et la source sur la carte (§ 4.3), une fiche pour ce qui dure. Une ligne
  d'historique en tête.
- [x] **D4. La feuille de route.** `docs/plans/2026-11-07-feuille-de-route-mvp.md`, § 3 point 9 : fait, et ce qui
  reste à CrOliX sur l'instance.
- [x] **D5. Le plan coché**, ses preuves et ce que l'exécution a trouvé, à la fin.

### Lun'Anima

Six tâches, **faites** (PR privée Lun-Ecosystem/lun-anima#183), détail dans l'issue privée. En bref :

- **C1. La forme et la source** (critères 1, 3, 10) : la consigne du tri, la règle d'envoi, l'`origin` en clair et
  l'identifiant du mail ou de l'événement à l'envoi, les tranches de 40 et la reprise par les observations reçues,
  le filtre du 24/11 gardé face à une bibliothèque en dessous de 1.8.
- **C2. Les boîtes gardées** (critères 4, 5) : le réglage et son champ à l'Atelier, `label.list`, le second bilan
  avec `boxes` et ses deux rappels au plus, l'entrée du tri sans l'objet, les doublons retirés.
- **C4. La raison `deja-refusee`** dans la lettre (critère 7).
- **C3. Les rendez-vous passés** (critère 6) : `agenda.list` à la première visite, à part du bilan, les éléments
  `rendez-vous` du bilan, les invitations refusées écartées. Après A1.
- **C5. La mesure de la consigne du core** (critère 11) : `npm run night-eval`.
- **C6. La preuve de bout en bout** (critère 12), et la relecture.

### lun-avaritia

- [x] **V1. Les règles de forme, plus d'échéance, les types de la nuit.** Agent ordinaire, tests par `lun:testeur`.
  Seule, en premier.
  - Fichiers : `server/src/brain/prompt.ts`, `server/src/brain/process.ts`, `server/src/brain/drafts.ts`,
    `server/src/brain/store.ts`, `server/src/db.ts`, leurs tests.
  - Comportement :
    - Les trois consignes, comme dit dans « Les règles de forme ». Aucun nom de type dans le code de traitement.
    - `due` sort de `AgentShape` et de son contrôle (`process.ts:138`, `:198-199`, `:371`). `applyDraft` n'écrit
      plus `due` (`drafts.ts:208`) ; `DraftPayloadSchema` le garde optionnel pour les brouillons d'avant ; la ligne
      « Échéance » de la carte reste pour eux (`drafts.ts:428`). `addFact` garde son paramètre, plus appelé avec.
    - La migration des types (« Les types »), en fin de liste. `addType` laisse la marque à 0. `listTypes` rend la
      marque ; `processLot` donne au tri d'un lot `source: 'core'` les seuls types marqués, et contrôle `typeId`
      contre cette liste. Les fiches candidates (`<fiches>`) restent de tous les types.
  - Tests : la forme de rédaction n'a plus `due` ; un brouillon d'avant avec `due`, validé, écrit un fait sans
    échéance ; `brain.due` rend toujours un fait d'avant à échéance. Une base neuve : cinq types, sans « Échange »,
    quatre marqués, « Note » non marqué. Une base existante avec une fiche « Échange » : le type reste, non marqué ;
    sans fiche mais un brouillon en attente qui le vise : il reste ; sans rien : retiré ; un type ajouté par CrOliX
    avant la migration : non marqué. Un type ajouté après : non marqué. Un lot `core` : `<types>` sans les types non
    marqués, un `typeId` « Note » rendu par un faux modèle refusé puis repris, comme un type inconnu ; un fait ajouté à
    une fiche « Note » existante passe ; une note : tous les types. Les consignes : un test de texte vérifie la règle
    de ce qui dure, et qu'aucune ne parle de `due`.
  - Exclu : le retrait de `brain.due` et de la colonne ; un réglage de la marque à l'écran ; le choix du type à
    l'import.
  - Preuve : `npm test` vert, sortie dans la PR.
- [x] **V4. La mesure de la consigne, `npm run tri-eval`.** Agent ordinaire, juste après V1. Jouée en dernier, la
  clé de mesure n'ayant été acceptée qu'en fin de journée : trois tours au seuil (critère 11).
  - Fichiers : `server/src/cli/tri-eval.ts` et son test à blanc (`--dry`, un faux modèle scripté, sans clé),
    `server/package.json`, la racine `package.json`, `CLAUDE.md` (une ligne).
  - Comportement : « La mesure », côté Lun'Avaritia. Variables à part (`TRI_EVAL_PROVIDER`, `TRI_EVAL_KEY`,
    `TRI_EVAL_MODEL`), jamais la clé en service ni le `.env`, une base en mémoire amorcée, `processLot` lui-même. Dix
    lots, dont le lot chargé (40 observations, plus de 30 fiches en base). Imprime par lot les brouillons, leur nombre,
    ce qui est compté. Sortie en échec au-delà du seuil de la réponse 4, ou sur un lot en échec.
  - Exclu : toute retouche du traitement ; la CI.
  - Preuve : la sortie de trois tours contre le vrai modèle du rodage, dans la PR ; le nombre de brouillons par lot
    donné à CrOliX.
- [x] **V2. Un refus qui apprend, tout par carte.** Agent ordinaire, tests par `lun:testeur`. Après V4.
  - Fichiers : `server/src/brain/process.ts`, `server/src/brain/ingest.ts` (la raison gardée), un test de structure,
    leurs tests.
  - Comportement :
    - « Un refus qui apprend », pour les lots `source: 'core'` seulement : les clés lues des brouillons refusés depuis
      moins de 30 jours (`decided_at`), le groupe de fiche nouvelle retiré avant la rédaction, le fait identique
      retiré après, le brouillon vide non écrit, la raison `deja-refusee` dans `Dropped.observations`, gardée et
      rendue par `brain.lot` sans autre changement.
    - Le test « tout par carte » (« Tout par carte »), comportement et structure, écritures SQL directes comprises.
  - Tests : une fiche nouvelle « Atelier Lumen » refusée ; le lot suivant en propose une de même titre normalisé
    (casse et accents changés) : pas de brouillon, ses observations `deja-refusee`, la rédaction ne reçoit pas le
    groupe. Le même refus vieux de 31 jours : la fiche revient. Un fait refusé sur une fiche ; le lot suivant le rend
    identique : retiré ; un autre fait de la même observation passe ; une observation dont tous les faits sont
    retirés : `deja-refusee`. Une note au même titre qu'un refus : un brouillon. Une fiche créée depuis :
    l'observation la rejoint. Un refus rétabli dans les 30 s n'est plus une clé. `brain.lot` rend `deja-refusee`.
  - Cas limites : deux refus de même titre comptent pour une clé ; un brouillon d'import refusé n'est pas une clé.
  - Exclu : une liste des refus dans la consigne ; un écran des refus.
  - Preuve : `npm test` vert, sortie dans la PR.
- [x] **V3. La source sur la carte, la 1.8.** Agent ordinaire, avec V2, dans la même PR.
  - Fichiers : `server/src/brain/drafts.ts` (les lignes de la carte, `:421-431`), `server/src/identity.ts`,
    `server/src/contract/catalog.ts` (la description de `brain.lot`), leurs tests.
  - Comportement : « La source sur la carte ». `CONTRACT = '1.8'`. La description de `brain.lot` nomme la raison
    nouvelle.
  - Tests : un fait de source `core` d'`origin` « mail de Lun'Acedia » : la ligne « Source : mail de Lun'Acedia,
    27/11/2026 » ; d'`origin` `chat` : pas de ligne ; une note : pas de ligne. `health` dit `1.8`. Le test de bout en
    bout (critère 12) : le lot sorti par le test du core, recopié en donnée de test inventée, reçu par `brain.ingest`
    et traité avec un faux modèle jusqu'aux brouillons : un fait sur la fiche liée du rendez-vous, sa ligne de source,
    pas de fiche « Échange » ni « Note », pas d'échéance.
  - Exclu : un nom de poste écrit dans le code ; une retouche de `brain.ingest`.
  - Preuve : `npm test` vert, sortie dans la PR.

### lun-acedia

- [x] **A1. `declined` sur un événement, la 1.8.** Agent ordinaire, tests par `lun:testeur`. Avant C3.
  - Fichiers : `server/src/agenda/calendar.ts` (`toEvent`, `:71-85`, le type `AgendaEvent`), `server/src/identity.ts`,
    leurs tests.
  - Comportement : un événement dont la colonne `declined` vaut 1 porte `declined: true` dans ce que rend
    `agenda.list` ; sinon le champ est absent. `CONTRACT = '1.8'`.
  - Tests : une invitation refusée, synchronisée : `declined: true` ; une acceptée, sans réponse, un événement sans
    invité : pas de champ. `health` dit `1.8`. Les écrans qui lisent `agenda.list` ne changent pas.
  - Exclu : toute autre retouche de l'agenda ; l'affichage du refus dans l'écran.
  - Preuve : `npm test` vert, sortie dans la PR.

## Chaque critère et sa preuve

Les tests du core sont nommés dans l'issue privée.

1. Tests de V1 (les consignes de Lun'Avaritia) et du core (sa consigne). Le comportement du modèle : la mesure (11).
2. Tests de V1 : plus de `due` rendu ni écrit, un fait d'avant toujours lu par `brain.due`. Les lectures du core :
   aucun fichier touché, vérifié au diff.
3. Tests du core : une observation tirée d'un mail gardé et d'un rendez-vous passé part, avec son origine en clair et
   l'identifiant chez Lun'Acedia ; une tirée d'une alerte, d'un message de Natsume, du premier bilan ne part pas.
4. Tests du core : réglage vide, pas de second bilan, aucun mail ne part ; une boîte réglée, ses mails partent ; une
   boîte inconnue, la ligne au journal ; Lun'Acedia en dessous de 1.5 ou bibliothèque en dessous de 1.8 : pas de
   second bilan.
5. Tests du core : l'entrée du tri d'un mail gardé n'a ni objet ni corps, la synthèse y est masquée, l'élément du
   premier bilan de même mail est retiré ; un mail sans synthèse après deux rappels n'y est pas ; deux éléments du
   même mail n'en font qu'un.
6. Tests de A1 ; tests du core : un rendez-vous fini dans la journée est lu, un sur la journée entière, une tâche, une
   invitation refusée, un rendez-vous du lendemain ne le sont pas ; l'observation qui en vient part. Avec la mesure de
   V4 : sans fiche liée, rien ; avec celle de C5 : « inscrit », pas « a eu lieu », sans les mots de CrOliX.
7. Tests de V2 ; test du core : la lettre dit « déjà refusé ».
8. Tests de V2 (comportement et structure, écritures SQL comprises).
9. Tests de V1 (migration, types d'un lot `core`, type ajouté non marqué).
10. Tests du core : face à une bibliothèque 1.7, seuls les messages de CrOliX partent, sans second bilan ; une reprise
    après des tranches de 500. Tests de V1 : la migration sur une base d'avant, les fiches et les faits gardés.
11. La sortie de `npm run tri-eval` (V4) et de `npm run night-eval` (C5), trois tours chacune, contre le vrai modèle
    du rodage, sous le seuil de la réponse 4, lot chargé compris ; chiffres et nombre de brouillons dans les PR.
    **Core : tenu** (Claude Haiku 5.5, raisonnement coupé, trois tours avec la consigne finale : faits attendus perdus
    1 sur 14, 1 sur 14, 0 sur 14 ; aucune journée avec un fait interdit ; rien parti à tort ; 72 ou 73 observations
    par tour, dont 60 pour la journée chargée, en tranches de 40 puis 20). **Lun'Avaritia : tenu** (même modèle, trois tours avec la
    consigne finale, dix lots, 80 observations : faits utiles perdus 2, 1 et 1 sur 43 ; une fiche ouverte à tort par
    tour, la même ; aucun lot en échec ; 40, 40 et 39 brouillons, dont 19 ou 20 pour le lot chargé de 40
    observations).
12. Le test de bout en bout du core (C6) : une journée de messages, deux mails gardés et un non gardé, un rendez-vous
    passé, par l'assemblage réel avec un faux Lun'Acedia (1.8) et une fausse Lun'Avaritia (1.8) ; il garde le lot
    envoyé. Ce lot est rejoué chez Lun'Avaritia jusqu'aux brouillons (test de V3). Les écrits : D2 à D4. **Fait** :
    tests de bout en bout du core et de Lun'Avaritia ; écrits dans cette PR (668 tests chez Lun'Avaritia, 1 315 chez
    Lun'Acedia, 4 092 chez le core).

**Sur l'instance, après déploiement (CrOliX)** : fusionner, déployer les deux satellites puis le core ; régler une ou deux boîtes à l'Atelier ; le lendemain, lire dans la
lettre ce que la bibliothèque a fait du lot ; trancher les cartes, lire leur ligne de source ; en refuser une et voir
qu'elle ne revient pas.

## Hors périmètre

- Le retrait des lectures d'échéances du core et de `brain.due` (après le rodage).
- L'écriture sans carte ; un seuil de confiance qui écrirait seul.
- La recherche par le sens.
- Tout nouvel écran hors du champ des boîtes ; un réglage de la marque « pour la nuit » à l'écran des types ; la
  réserve « boîte inconnue » à l'Atelier.
- Une garde dans le code pour « sans fiche liée, rien » (un champ de plus dans `brain.ingest`).
- Natsume qui demande comment un rendez-vous s'est passé (présence).
- Les alertes et les messages de Natsume comme source de la bibliothèque (réponses 1 et 2).
- Les tâches faites de Lun'Acedia comme source ; le corps d'un mail ; les pièces jointes.
- Un écran des refus.
- Le choix du type à l'import d'un coffre.

## Limites

- « Sans fiche liée, rien », « rien sur l'à-venir » et « inscrit, pas a eu lieu » ne sont tenus que par les
  consignes : la mesure en donne le taux, la carte rattrape le reste.
- Un fait reformulé échappe au refus qui apprend ; un type de départ renommé avant la migration n'est pas reconnu.
- **Une note « rappelle-moi le 3/12 » ne crée plus d'échéance** : la date reste dans le texte du fait, rien ne la
  rappelle. Ce qui est à venir se demande à Lun'Acedia (un rendez-vous, une tâche).
- Un rendez-vous de l'agenda n'est pas forcément un rendez-vous tenu : rien ne le sait, sinon le récit de CrOliX. Un
  rendez-vous à cheval sur 5 h n'est lu par aucune des deux journées. Face à un Lun'Acedia sans `declined`, une
  invitation refusée passe pour inscrite.
- Un mail rangé par une règle seule n'a de synthèse que si Lun'Acedia peut l'écrire au bilan (30 au plus par jour,
  pas en pause ni au plafond) : sinon il ne part pas ce jour-là, et la journée n'est pas relue.
- Le bilan sert 200 éléments par liste : une journée plus chargée perd ses mails les plus anciens.
- Un jour dont une tranche est déjà partie sous l'ancienne règle d'envoi finit sous elle. Chaque lot garde la règle
  sous laquelle il est parti : un jour déjà parti sous la règle nouvelle continue sous elle si la bibliothèque
  revient en arrière.
- Une panne du second bilan ou d'un de ses rappels fige le jour sans ses mails gardés, sans reprise. Un jour figé face
  à une bibliothèque plus ancienne n'a jamais ses rendez-vous.
- Une observation tirée d'un élément qui ne part pas, mais qui cite la référence d'un message de CrOliX, partirait :
  seul le modèle tient ce point, comme depuis le 24/11.
- La même invitation dans deux agendas donne deux rendez-vous. Une boîte gardée donne une observation par mail, donc
  autant de cartes.
- La clé d'un refus ignore le type et la ponctuation du titre.
- Les échéances déjà gardées restent lues par le core jusqu'à leur retrait : les lectures ne sont pas vides tout de
  suite.
- **Ce que seul le rodage prouvera** : la qualité réelle des propositions sur des journées vraies, la part de cartes
  refusées, le nombre de cartes par nuit, le coût réel d'une nuit avec les mails gardés, et si le filet de la carte
  suffit.

## Ce que l'exécution a trouvé, le 28/11

- **La mesure du core** (Claude Haiku 5.5, raisonnement coupé, trois tours) tient le seuil : voir le critère 11. Deux
  tours d'essai avant ceux-là avaient échoué et fait corriger la consigne : un paiement à venir recopié d'un mail,
  puis le mail entier écarté. La journée chargée de l'outil portait des confirmations de livraison que le modèle
  écartait à raison : remplacées par des faits qui durent.
- **La mesure de Lun'Avaritia** (Claude Haiku 5.5, raisonnement coupé) tient le seuil : voir le critère 11. Trois
  premiers tours tenaient déjà le seuil (4, 3 et 2 faits perdus sur 43), mais perdaient à chaque fois le rendez-vous
  d'une personne qui a sa fiche : le tri l'écartait, ou la rédaction n'en tirait aucun fait. Une première retouche
  de la consigne a fait échouer trois tours (le lot chargé perdait 4 ou 5 faits sur 22) ; la règle dite avec un
  exemple, au tri et à la rédaction, tient. Par lot, de 1 à 4 brouillons pour 3 à 8 observations, et un brouillon
  pour deux observations sur le lot chargé.
- **Une erreur revient à chaque tour** : « un café avec une personne rencontrée au salon », sans fiche, ouvre une
  fiche Personne. Elle reste dans le seuil (une fiche ouverte à tort par tour) ; la carte se refuse, et le refus
  tient 30 jours.
- **La relecture de Lun'Avaritia** : une carte revenait avec sa seule synthèse quand tous ses faits avaient été
  refusés (corrigé) ; la ligne de source dite une fois par carte laissait croire qu'un fait suivant venait de la
  conversation (dite sous chaque fait) ; le tri recevait la marque des types (retirée) ; l'outil de mesure est admis
  parmi les fichiers qui amorcent une base dans le test « tout par carte ».
- **La relecture du core** : l'origine et la référence envoyées sont coupées à 200 signes (un identifiant long aurait
  bloqué un jour) ; un bilan mal formé ne fait plus échouer la nuit ; l'annotation d'une journée de la mesure exigeait
  deux observations pour un seul rendez-vous (retirée) ; les interdits de la mesure laissaient passer « sous 30
  jours » (ajoutés).
- **Écarts au plan.** La marque de la règle par lot : le plan disait « le filtre du 24/11 » pour toute part déjà
  partie, ce qui perdait des observations à la reprise d'un jour commencé sous la règle nouvelle. L'agenda n'est lu
  que face à une bibliothèque en `1.8`. Des ajouts à la consigne sont nés de la mesure.
- **Ce qui n'a pas été vu** : rien n'a tourné contre un vrai poste ni un vrai compte Google ; les écrans n'ont pas
  été vus dans un navigateur.

## La contestation, le 28/11

`lun:plan-challenger` a relu le plan contre le code des trois dépôts. Dix-sept objections : deux bloquantes, six à
corriger, neuf remarques. Toutes sont retenues ; une suggestion de retrait l'est en partie.

1. **Bloquante.** Un seul bilan par boîte faisait perdre au récit et aux souvenirs les mails hors des boîtes, et les
   cartes de l'agent. **Retenue** : deux bilans, le second seulement sous quatre conditions, ses mails retirés du
   premier.
2. **Bloquante.** Un jour chargé enverrait 500 observations à un tri de 2 000 jetons : deux échecs, le lot perdu.
   **Retenue** : tranches de 40, reprise par les observations reçues, lot chargé dans la mesure de Lun'Avaritia.
3. La référence locale au jour (`d3`) ne dit rien sur la carte. **Retenue** : l'identifiant chez Lun'Acedia,
   l'`origin` en clair, une ligne de source sur la carte, « selon un mail » dans la consigne.
4. Un rendez-vous inscrit n'est pas un rendez-vous tenu, et une invitation refusée reste à l'agenda. **Retenue** :
   « inscrit à l'agenda », `declined` servi par Lun'Acedia (A1).
5. Un bloc et un préfixe nouveaux pour les rendez-vous cassaient le retour arrière pendant la nuit. **Retenue** : des
   éléments du bilan, `d…`, `type: 'rendez-vous'` ; la réserve disparaît.
6. Un refus sans fin bloquerait un sujet devenu utile. **Retenue** : clé exacte, 30 jours (réponse 3).
7. L'agenda lu avec le bilan pouvait tomber dans une autre part que les messages. **Retenue** : lu à la première
   visite, à part.
8. Un type ajouté marqué pour la nuit élargissait les quatre types ; et la marque ne devait pas bloquer l'ajout d'un
   fait à une « Note ». **Retenue** : un type ajouté n'est pas marqué ; la nuit enrichit toute fiche existante.
9. « Échange » retiré alors qu'un brouillon le vise ferait échouer sa validation. **Retenue** : gardé, dit.
10. Le verrou de version : la santé lue du poste peut dater d'un tour de boucle, et la décision de demander le
    bilan par boîtes se prend quand le jour est figé. **Retenue** : le second bilan ne se demande que si la
    bibliothèque déclare `1.8` à ce moment-là ; la version est relue à l'envoi.
11. Les synthèses écrites 10 par appel laissaient la plupart des mails d'un jour chargé sans synthèse. **Retenue** :
    deux rappels au plus.
12. Rien ne disait combien de cartes une nuit fera trancher. **Retenue** : imprimé par les deux mesures, donné à
    CrOliX avant la fusion.
13. Le test de structure ne voyait pas une écriture SQL directe. **Retenue** : il la cherche aussi.
14. Une note datée perd son rappel sans que ce soit dit. **Retenue** : dit dans les limites.
15. Sans les alertes de Lun'Acedia, la part « alertes » du critère 3 ne porte presque plus rien, et ce qui reste
    est opérationnel. **Retenue**, tranchée par CrOliX : aucune alerte ne part (réponse 1).
16. La mesure du core compte par mots-clés : elle ne vaut qu'avec la relecture à la main ; celle de Lun'Avaritia
    ne prouve rien sur une base de moins de 30 fiches. **Retenue** : chaque sortie est imprimée pour la relecture, la
    base de la mesure dépasse 30 fiches.
17. L'ordre d'exécution mettait la mesure en dernier. **Retenue** : V1 seule, V4 tôt, les rendez-vous en dernier et
    décalables.

**Retenue en partie**, parmi ce que le contradicteur retirerait du plan : la réserve « boîte inconnue » affichée à
l'Atelier. Elle reste une ligne au journal du serveur seulement au rodage.

## Les réponses de CrOliX, le 28/11

Posées une à une, après la contestation.

1. **Les alertes** : aucune ne part vers la bibliothèque. Un mail n'entre que par sa boîte gardée, un rendez-vous que
   par l'agenda une fois passé. Les alertes servent encore au récit et aux souvenirs. Le critère 3 en est resserré.
2. **Les messages de Natsume** restent dehors.
3. **Un refus** vaut 30 jours.
4. **Le seuil de la mesure** : par tour de dix journées, au plus une fiche ouverte à tort, au plus un fait utile perdu
   sur dix attendus, au plus une journée où une observation porte sur l'à-venir ; tenu sur trois tours.

**Tranché sans question, à corriger à la lecture si besoin** :

- Les rendez-vous sur la journée entière sont exclus (anniversaires, jours fériés, congés).
- Les boîtes se règlent par leur nom, aucune par défaut (« rien en dur »).
- La marque « pour la nuit » n'a pas de réglage à l'écran ; un type ajouté n'est pas marqué.
- La ligne de source de la carte n'apparaît pas pour la conversation (`origin` `chat`).
