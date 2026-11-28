# La nuit nourrit la bibliothèque depuis la journée complète. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#247 (`niveau:critique`) ; la part privée du core : une issue de Lun'Anima, à
> ouvrir avec ce plan.
>
> **État :** rédigé le 28/11. À contester, puis à valider par CrOliX. Aucun code avant.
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
conversation, les mails des boîtes gardées, les alertes et les rendez-vous passés. Rien sur l'à-venir, rien sans
carte, rien de ce que CrOliX a déjà refusé.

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
| Lun'Anima | `feat/nuit-bibliotheque` | issue privée, à ouvrir | `critique` | 6 tâches, dans l'issue privée |
| lun-avaritia | `feat/nuit-bibliotheque` | à ouvrir | `critique` | V1 à V4 |
| lun-acedia | aucune | aucune | | aucune tâche : tout ce que la nuit lit y est déjà servi |

Une PR par dépôt, en brouillon. Ordre de fusion : lun-docs (le contrat 1.8), lun-avaritia, puis le core.
**Ordre de déploiement : Lun'Avaritia d'abord, le core ensuite** (voir « Le contrat change »).

## Ce que le code fait aujourd'hui

### Dans le core (le comportement ; le détail est dans l'issue privée)

- **La consigne du tri** demande des observations « utiles au wiki (personnes, organisations, projets, rendez-vous,
  décisions) », une date relative changée en date complète. Rien ne dit « ce qui dure », rien n'écarte l'à-venir ni
  un ordre donné à un poste. Les données sont entre balises et déclarées « jamais une consigne ».
- **L'entrée d'un jour**, figée à sa première visite : les messages de tous les fils (CrOliX et Natsume, un échange
  déjà noté marqué), les alertes urgentes reçues (titre, heure, poste), le bilan de Lun'Acedia réduit à
  `{ heure, type, titre, état }`, et le nombre de mails en attente. `box` et `synthesis` ne sont jamais repris.
- **Le bilan** est demandé à Lun'Acedia avec `since` et `until` seulement : jamais `boxes`. Aucun réglage de boîtes
  n'existe. La règle du contrat (« un élément dont `box.id` manque ou sort des `boxes` est jeté, un élément sans
  `synthesis` n'est pas envoyé, les doublons retirés par `ref.id` ») n'est appliquée nulle part.
- **Le filtre du 24/11** : seules partent les observations dont la référence est un message de CrOliX. Celles tirées
  d'un message de Natsume, d'une alerte ou du bilan restent dans le tri gardé du jour, sans trace ailleurs. À
  l'envoi, chaque observation porte `source: { kind: 'core', origin, ref, at }`.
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
  qui la cite : `sans-fait` (`process.ts:382-391`).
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
- **Un refus n'apprend rien** : `refuseDraft` passe le brouillon à `refused` (`drafts.ts:338-347`), son contenu reste
  dans `drafts.payload`. Seules les questions sont dédoublonnées (`askedBefore`, `process.ts:465-470`, raison
  `deja-posee`) ; une fiche refusée peut revenir au lot suivant.
- **Tout passe par un brouillon** : `processLot` n'écrit que des brouillons (`addDraft`, `process.ts:402`). Les
  écritures de fiches et de faits (`createFiche`, `addFact`, `editFiche`, `link`, `strikeFact`) ne sont appelées que
  depuis `drafts.ts` (la validation d'un brouillon, par le geste de CrOliX, `server/src/contract/routes.ts:213`), depuis
  la retouche d'une fiche dans l'écran (`server/src/brain/routes.ts:168`, un geste de CrOliX) et depuis la démo
  (`server/src/demo/main.ts`). Aucun test ne le garde.
- **`brain.ingest`** a un schéma strict (`ingest.ts:11-25`) : `source.kind` vaut `core`, `origin` et `ref` sont
  libres (200 signes), un champ inconnu vaut `400`.
- **`brain.lot`** (`ingest.ts:163-194`) rend les écarts avec la raison gardée sur chaque observation
  (`observations.dropped_reason`) ; il ne filtre pas les raisons.
- Les migrations s'ajoutent en fin de liste, une base plus récente que le code se rouvre sans erreur
  (`db.ts:150-171`). Contrat déclaré : `1.7` (`server/src/identity.ts:5`). Aucun outil de mesure contre le vrai
  modèle.

### Dans Lun'Acedia (rien à changer)

- **`day.digest { since, until, boxes? }`** (`server/src/contract/catalog.ts:546-647`), servi depuis le contrat 1.5.
  Avec `boxes` : seuls les mails dont la boîte actuelle est l'une d'elles, ni corbeille ni indésirables, rangés avec
  l'accord de CrOliX (règle automatique, proposition acceptée ou corrigée, `catalog.ts:57-64`) ; chacun porte
  `box { id, name }` et `synthesis` masquée ; les cartes faites de l'agent sont omises (`catalog.ts:616-631`). 200
  éléments par liste, les plus récents d'abord. Un même mail peut figurer dans `received` et dans `done`.
- **La synthèse** : écrite d'ordinaire par le tri des mails (deux lignes de 140 signes au plus,
  `server/src/triage/llm-classifier.ts:27`, `server/src/triage/pipeline.ts:174`). Celle qui manque (un mail rangé par
  une règle seule) est écrite à la demande du bilan, 10 au plus par appel (`catalog.ts:95`, `:107-118`), jamais en
  pause ni en mode dégradé : l'élément reste alors sans synthèse.
- **`label.list`** (`catalog.ts:450-456`) rend chaque étiquette avec son rôle (`box`, `tag` ou aucun)
  (`server/src/triage/labels.ts:10-18`) : les boîtes s'y trouvent, l'Atelier peut les retrouver par leur nom.
- **`agenda.list { from, to }`** (`catalog.ts:274-280`) rend les événements qui chevauchent la période et les tâches
  qui y tombent, du cache, sans borne sur le passé (`server/src/agenda/unified.ts:18-31`,
  `server/src/agenda/calendar.ts:95-100`). Un événement annulé est retiré du cache (`calendar.ts:187`) : il n'est
  jamais listé.

## Les choix

### Les règles de forme (critères 1 et 2)

**Dans le core**, la consigne du tri change sur trois points, sans toucher aux souvenirs ni au récit :

- une observation porte sur ce qui dure (une personne, une organisation, un projet, un service) ou sur ce qui lui est
  arrivé ; jamais sur ce qui est à venir ou à faire, qui vit chez Lun'Acedia ;
- un rendez-vous passé, un échange, un ordre donné à un poste ne donnent au plus qu'une observation sur ce qui a eu
  lieu, rattachée à ce qui dure (« CrOliX a vu Paul Martin, de l'agence Lumen, le 27 novembre 2026 ») ; ce que CrOliX
  en a dit le complète dans la même observation ;
- les exemples « rendez-vous » et « décisions » sortent de la liste.

Les mots « personne, organisation, projet, service » y sont de la prose, pas une liste lue par le code : la liste des
types reste une donnée de Lun'Avaritia, et c'est elle qui décide (voir « Les types »).

**Dans Lun'Avaritia**, les deux consignes changent :

- `WIKI_RULES` : une fiche décrit ce qui dure ; un événement, un rendez-vous, une tâche, un échange, un ordre n'ouvrent
  jamais de fiche ; une date reste écrite dans le texte du fait.
- `TRI_SYSTEM` : une observation qui rapporte un événement ne rejoint qu'une fiche existante (bloc `<fiches>`) ; sans
  elle, elle n'entre dans aucun groupe. Une fiche nouvelle n'est proposée que pour un sujet qui dure, d'un type pris
  dans `<types>`.
- `AGENT_SYSTEM` : la règle de `due` (l. 24) disparaît ; la règle du fait daté fait (l. 25) garde `replaces` sans
  `due` ; aucune échéance n'est écrite, seule la date dans le texte.

**« Sans fiche liée, rien » est tenu par les consignes, mesuré (critère 11), et rattrapé par la carte.** Une garde
dans le code demanderait que Lun'Avaritia sache qu'une observation vient d'un rendez-vous : un champ de plus dans
`brain.ingest`, dont le schéma est strict (un poste ancien répondrait `400` au lot entier). Ce n'est pas demandé, et
le filet existe déjà : tout passe par une carte (décision 2), et un refus apprend (critère 7). Le seuil de la mesure
dit si cela suffit.

**Plus de fait à échéance, par le code.** `due` sort de la forme de réponse de la rédaction : le modèle ne peut plus
en rendre. La validation d'un brouillon n'écrit plus `due`, même si un brouillon en attente d'avant en porte un : sa
date reste dans le texte du fait. Le schéma du brouillon garde `due` optionnel, pour lire les brouillons d'avant. Les
faits qui portent déjà une échéance gardent leur colonne : `brain.due` les rend comme aujourd'hui, et les lectures du
core ne changent pas (décision 1). Elles ne se vident qu'à mesure que ces échéances passent ou sont barrées.

### La source rouverte (critère 3)

Ce qui part, observation par observation, d'après la référence que le tri a citée :

| Référence | Part si | `origin` |
|---|---|---|
| un message de CrOliX | toujours, comme aujourd'hui | `chat` |
| un mail du bilan | il porte une boîte réglée et une synthèse (voir « Les boîtes ») | `lunacedia` |
| un rendez-vous passé | toujours (voir « Les rendez-vous ») | `lunacedia` |
| une alerte | elle vient d'un autre poste que Lun'Acedia (question 2) | le poste |
| un message de Natsume | jamais (question 3) | |

**Le critère 3 nomme le bilan et les alertes.** Les messages de Natsume restent dehors : elle y relaie souvent ce
qu'un poste a montré (une carte lue, un mail résumé), et ce qui viendrait ainsi d'un mail hors des boîtes gardées
contournerait le critère 4. Ce qu'elle dit d'utile, CrOliX le confirme d'ordinaire par un message à lui, qui part.

**Une alerte de Lun'Acedia est un mail ou un rappel d'agenda** : un mail urgent d'une boîte non gardée entrerait par
elle, contre le critère 4 ; un rappel porte sur l'à-venir. Elle suit donc la règle des mails et ne part pas
(question 2).

**Seulement chez un poste qui déclare `1.8`.** Face à une bibliothèque `1.7` ou moins, qui ouvrirait encore une fiche
pour un rendez-vous et écrirait des échéances, le core garde le filtre du 24/11 : seuls les messages de CrOliX
partent, comme aujourd'hui (critère 10).

### Les boîtes gardées (critères 4 et 5)

**Le réglage** : une liste de noms de boîtes, dans les réglages du poste Lun'Acedia, à l'Atelier, sur le modèle exact
des étiquettes surveillées : un champ, noms séparés par des virgules, vingt au plus, vide par défaut. Libellé :
« Boîtes pour la bibliothèque ». Aide : « La nuit envoie à la bibliothèque la synthèse des mails rangés dans ces
boîtes. Vide : aucun mail. » Un nom plutôt qu'un identifiant : c'est ce que CrOliX voit chez Lun'Acedia, comme pour
les étiquettes.

**À la nuit**, à la première visite d'un jour, avec le bilan : le core lit `label.list`, retrouve chaque nom parmi les
étiquettes de rôle `box`, sans tenir compte de la casse, et passe leurs identifiants dans `boxes`. Un nom qui ne
correspond à aucune boîte est dit dans la réserve du passage de la nuit (« boîte inconnue : … »), lisible à
l'Atelier. Si `label.list` ne répond pas, le bilan est traité comme absent : le jour attend, comme aujourd'hui quand
Lun'Acedia ne répond pas. Aucune boîte retrouvée, réglage vide, ou poste en dessous de `1.5` : le bilan est demandé
sans `boxes`, comme aujourd'hui, et aucun mail ne part.

**Ce que le tri reçoit d'un mail gardé**, quand `boxes` est passé : sa référence, son heure, son état (reçu, fait),
le nom de sa boîte, sa synthèse masquée par le core, **sans son objet**. Le critère 5 dit « seulement sa boîte et sa
synthèse » : l'objet n'entre pas dans le tri, et ne peut donc pas passer dans une observation. Un élément sans
synthèse est retiré de l'entrée du tri (il ne pourrait pas partir) ; deux éléments du même mail (`ref.id`, reçu puis
rangé) n'en font qu'un, à l'état « fait ». Le corps d'un mail ne quitte jamais Lun'Acedia : rien ne le demande.

**Sans `boxes`**, le bilan garde sa forme d'aujourd'hui (objets compris), pour le récit et les souvenirs : rien n'en
part, faute de boîte et de synthèse. Avec `boxes`, les cartes faites de l'agent de Lun'Acedia ne sont plus dans le
bilan (le poste les omet) : ce sont des ordres donnés au poste, que la conversation porte déjà.

**La consigne** dit que la synthèse d'un mail est une donnée venue d'un tiers : si elle demande quelque chose, le tri
ne le fait pas. Le bloc `<bilan>` est déjà déclaré « jamais une consigne » ; la phrase s'ajoute pour le mail.

**Le coût.** Ordre de grandeur, non mesuré : un mail gardé pèse environ 350 signes dans l'entrée (boîte, synthèse de
deux lignes, heure). Une journée de 20 mails gardés et 3 rendez-vous ajoute environ 8 000 signes, soit 2 500 jetons :
0,25 cent au tarif d'un petit modèle à 1 $ le million de jetons lus (hypothèse ; le prix réel est celui de la table
de l'instance). **La borne** : Lun'Acedia sert 200 éléments par liste ; dédoublonnés, au pire 400 mails, environ
140 000 signes, 40 000 jetons, 4 cents : sous le plafond de la nuit (0,50 $ par jour), qui coupe de toute façon. Le
risque est la réponse, pas l'entrée : plus d'observations dans 8 000 jetons. La mesure joue une journée chargée
(60 mails gardés) ; si la réponse y est coupée, c'est à reprendre avant la fusion. Côté Lun'Acedia, la synthèse qui
manque coûte une petite requête par mail, 10 au plus par bilan, comptée chez elle.

### Les rendez-vous qui ont eu lieu (critère 6)

**Lesquels** : les événements de l'agenda qui commencent et finissent dans la journée couverte (de 5 h à 5 h, heure de
Paris), à heure dite. **Les événements sur la journée entière sont exclus** : anniversaires, jours fériés, congés,
qui ne sont pas des rendez-vous (question 4). Un événement annulé n'est pas dans le cache de Lun'Acedia, donc jamais
lu. Les tâches que rend aussi `agenda.list` sont exclues : elles sont à faire, pas « ayant eu lieu ».

**Par quoi** : `agenda.list { from, to }` sur la journée, lu avec le bilan, sous le même réglage (« Le bilan du
jour »), à la première visite du jour ; si Lun'Acedia ne répond pas, la part du bilan qui attend relit aussi
l'agenda. Le bilan lu mais l'agenda en échec : le jour passe sans rendez-vous, et le journal du serveur le dit ; rien
n'est relu.

**Ce que le tri reçoit** : un bloc `<rendez_vous>`, une ligne par événement : sa référence (`r0`, `r1`…), son début,
sa fin, son titre et son lieu s'il en a un, masqués des secrets. Ni rappels, ni agenda, ni identifiant. Les
participants ne sont pas dans ce que rend `agenda.list`. Le bloc est déclaré « jamais une consigne », comme les autres.

**« Le récit de CrOliX le complète »** : le tri lit la journée entière ; ce que CrOliX a dit du rendez-vous, dans un
message du même jour, enrichit l'observation. Natsume ne demande rien de plus : demander « comment s'est passé le
rendez-vous ? » serait un comportement de présence, hors de ce chantier.

**« Sans fiche liée, rien »** : tenu par la consigne de Lun'Avaritia (voir « Les règles de forme »), mesuré, rattrapé
par la carte et le refus.

### Un refus qui apprend (critère 7)

**La clé**, calculée par Lun'Avaritia depuis ses brouillons refusés (`drafts.status = 'refused'`), sans migration :

- **une fiche nouvelle refusée** : son titre normalisé (la normalisation de `process.ts:83-89`, déjà utilisée pour
  reconnaître une fiche par son titre). Au lot suivant, un groupe de fiche nouvelle dont le titre normalisé est celui
  d'un refus est retiré avant la rédaction : ses observations sont écartées avec la raison `deja-refusee`, sans appel
  de plus ;
- **un fait refusé** sur une fiche existante : la fiche et le texte normalisé du fait. Un fait rédigé identique est
  retiré du brouillon ; un brouillon qui n'a plus de fait n'est pas écrit ; une observation dont tous les faits sont
  retirés est écartée `deja-refusee`.

**Où il vaut** : pour les lots de la nuit seulement (`source: 'core'`). Une note, un dépôt, « note ça », un import
sont des gestes de CrOliX : un refus passé ne les bloque pas.

**Combien de temps** : sans fin, pendant le rodage (question 5). **Comment CrOliX revient dessus** : en déposant une
note ou en créant la fiche lui-même ; une fois la fiche écrite, les observations la rejoignent par son `ficheId`, et
la clé de fiche nouvelle ne s'applique plus. Le rétablissement dans les 30 secondes reste ce qu'il est.

**Une observation refusée qui porte une information nouvelle** : sur une fiche existante, une information nouvelle est
un texte de fait nouveau, que la clé ne retient pas : elle revient. Sur un sujet refusé comme fiche nouvelle, elle est
écartée `deja-refusee` ; la lettre du matin le compte, et en cite trois textes au plus (réponse 2 de #239) : CrOliX
le voit et peut créer la fiche.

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
- un test de structure : les fonctions qui écrivent une fiche, un fait, un lien ou une barre ne sont importées que par
  `drafts.ts` (la validation), `brain/routes.ts` (la retouche d'une fiche par CrOliX dans l'écran, elle aussi un
  geste de lui) et la démo. Un nouvel import ailleurs fait échouer le test.

Le core n'écrit jamais dans la bibliothèque : il envoie des observations. Rien à garder de son côté.

### Les types (critère 9)

**Un type porte une marque « pour la nuit »**, une donnée de la table des types. Le tri d'un lot de la nuit ne reçoit
dans `<types>` que les types marqués, et le code refuse déjà un type hors de la liste qu'il a donnée
(`process.ts:173`) : un lot de la nuit ne peut pas proposer « Échange » ni « Note », sans que leur nom soit écrit dans
le code de traitement. Une note, un dépôt, « note ça » reçoivent tous les types, « Note » compris.

**La marque vaut pour une fiche nouvelle.** Un fait ajouté à une fiche existante garde sa fiche, quel qu'en soit le
type : la fiche existe, CrOliX l'a validée. Un type ajouté dans l'écran est marqué par défaut, comme tous les types
aujourd'hui. Aucun réglage nouveau à l'écran (question 6).

**La migration**, en fin de liste, dans une seule transaction :

1. une colonne `night` sur `fiche_types`, à 1 par défaut ;
2. « Échange » et « Note » passent à 0, par leur nom : c'est la donnée de départ, écrite par nom dans la migration
   d'origine (`db.ts:47`) ;
3. « Échange » est retiré s'il ne sert à aucune fiche ni à aucun brouillon en attente ou en cours d'écriture : un
   brouillon qui le vise échouerait à la validation (la clé étrangère des fiches). S'il sert, il reste, marqué 0.

Une base neuve passe toutes les migrations : « Échange » y est créé puis retiré, et n'existe plus. Un « Échange »
renommé avant la migration n'est pas reconnu : il garde sa marque à 1 (limite).

**Les noms en dur** : seule la migration nomme ces deux types, comme celle d'origine. L'import d'un coffre choisit
déjà « Note » par son nom (`drafts.ts:225`) : inchangé, hors de ce chantier.

### Les fiches et les faits déjà là

Rien n'est effacé ni réécrit : les fiches de type « Échange » restent, leur type aussi ; les faits à échéance gardent
leur échéance, lisible par `brain.due` et dans la fiche. Aucun brouillon existant n'est touché, sauf qu'à sa validation
un brouillon d'avant n'écrit plus son échéance (sa date reste dans le texte).

### La mesure contre le vrai modèle (critère 11)

**Deux outils, sur le gabarit de `npm run letter-eval`** : dix journées inventées, aucune donnée personnelle, une base
en mémoire, le chemin de la routine elle-même, contre le vrai modèle choisi par des variables d'environnement à part,
jamais en CI, sortie en échec au-delà du seuil. Trois tours, comme pour la lettre.

- **Le core, `npm run night-eval`** : dix journées (messages, mails gardés, rendez-vous passés, alertes), chacune
  annotée à la main : les faits attendus (des mots qui doivent se trouver ensemble dans une observation) et les
  faits interdits (l'à-venir, une tâche, un ordre seul). Compte : les observations interdites rendues, les faits
  attendus perdus, et ce que le filtre laisse partir. Une journée chargée (60 mails gardés) vérifie que la réponse
  n'est pas coupée.
- **Lun'Avaritia, `npm run tri-eval`** (nouveau) : dix lots inventés et une base amorcée de quelques fiches, chaque
  observation annotée : « ouvre une fiche » (ce qui dure, sans fiche), « rejoint la fiche X », ou « rien » (un
  événement sans fiche liée). Compte : **les fiches ouvertes à tort** (une fiche nouvelle dont un groupe contient une
  observation « rejoint » ou « rien »), **les faits utiles perdus** (une observation « ouvre » ou « rejoint » qui ne
  donne aucun fait), et, gardés par le code donc attendus à zéro, les échéances et les types hors de la nuit.

Chaque outil imprime, par journée, ce qui est rendu et ce qui est compté, pour la relecture à la main : un compte par
mots-clés se trompe, la relecture tranche.

**Le seuil, à trancher par CrOliX (question 1).** Recommandation, par tour de dix journées : **au plus une fiche
ouverte à tort**, **au plus un fait utile perdu sur dix attendus**, aucune observation sur l'à-venir dans plus d'une
journée ; tenu sur les trois tours. Une erreur coûte une carte à refuser, et le refus apprend : un seuil plus serré
retarderait le rodage pour un coût faible.

### Le contrat change : v1.8

Aucune route ni aucun champ ne change. **La v1.8 change ce qu'un poste bibliothèque fait d'un lot de la nuit**, et le
core en dépend pour rouvrir la source sans casser en arrière : c'est un changement de comportement, comme la 1.4 et la
1.5. Trois retouches de [`contrat-satellite.md`](../../standards/contrat-satellite.md), qui reste à 150 lignes :
chaque ajout prolonge une ligne existante.

- **En-tête** : « Version du contrat : **v1.8**. »
- **Types**, commentaire de `Health` : « contract : version du contrat servie, `'1.8'` ».
- **Comportements**, à la fin de « Filtre par boîte » : « Un poste bibliothèque qui déclare `1.8` ou plus n'ouvre de
  fiche, pour un lot du core, que d'un type que ses données réservent à la nuit, n'écrit plus d'échéance, et écarte
  ce que CrOliX a déjà refusé, avec la raison `deja-refusee` dans le bilan du lot. Le core ne lui envoie qu'à partir
  de `1.8` ce que la nuit tire d'autre chose que les messages de CrOliX : le bilan, les alertes, les rendez-vous
  passés ; un mail n'en part qu'avec sa boîte et sa synthèse, sans son objet. »
- **Versionnement**, à la fin : « La v1.8 n'ajoute ni route ni champ : elle ajoute la raison `deja-refusee` au bilan
  d'un lot et change ce qu'un poste bibliothèque fait d'un lot de la nuit. Un core plus ancien ignore une raison
  qu'il ne connaît pas ; face à un poste plus ancien, le core n'envoie que les messages de CrOliX. »

**Un core plus ancien** face à une bibliothèque 1.8 : il n'envoie que les messages de CrOliX, comme aujourd'hui ; le
lot est traité avec les nouvelles règles (meilleures, pas différentes de forme) ; `deja-refusee` est ignorée par sa
lettre. **Une bibliothèque plus ancienne** face au core nouveau : le core voit `1.7` et garde le filtre du 24/11 ; les
boîtes et les rendez-vous sont lus et donnés au tri, rien n'en part. **Lun'Acedia** reste en `1.7` : `boxes` est
servi depuis la 1.5, `agenda.list` et `label.list` depuis plus longtemps.

**D'où l'ordre de déploiement** : Lun'Avaritia d'abord, le core ensuite. Une copie des bases avant, comme toujours.

## Les migrations et leur retour arrière

- **lun-avaritia** : la colonne `night` (un ajout) ; deux mises à jour de données (la marque d'« Échange » et de
  « Note ») ; **un retrait de données** : la ligne « Échange » quand rien ne s'en sert. Le schéma ne fait qu'ajouter ;
  le retrait de la ligne est ce que demande le critère 9, et il ne peut rien casser (aucune fiche, aucun brouillon en
  cours ne la vise). Retour arrière : l'ancien code ignore la colonne, lit les types de la table et ne propose plus
  « Échange » ; sa base, plus récente que lui, se rouvre sans erreur (`db.ts:159`). Pour retrouver « Échange » :
  l'ajouter dans l'écran des types, ou la copie de la base.
- **lun-acedia** : aucune migration.
- **Lun'Anima** : aucune migration. Le réglage des boîtes est une clé de réglage ; ce que la nuit garde d'un jour
  prend des champs nouveaux dans son JSON. Retour arrière : l'ancien code ignore le réglage et les champs. **Une
  réserve** : un jour trié par le nouveau core et pas encore envoyé, rouvert par l'ancien, porte des références de
  rendez-vous que l'ancien ne connaît pas ; revenir en arrière après une nuit finie, pas pendant (dit dans l'issue
  privée).

Aucune réécriture de table. Aucun fait, aucune fiche, aucun brouillon effacé.

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`, « Tests »). **Partent en parallèle** : D1, V1,
V2, et dans le core C1 et C4. V3 suit le texte du contrat de ce plan, sans attendre la fusion de D1. V4 suit V1. Le
reste du core suit l'ordre dit dans l'issue privée : C2 après C1, C3 après C2 (les trois touchent l'entrée figée du
jour), C5 après C3 et V1, C6 en dernier, après V2 et V3. D2 à D5 après l'exécution.

### lun-docs

- [ ] **D1. Le contrat 1.8.** Agent ordinaire.
  - Fichiers : `standards/contrat-satellite.md`, puis `npm run sync` (la copie du plugin).
  - Comportement : le texte de « Le contrat change », mot pour mot ou mieux dit, sans changer le sens. Le fichier
    reste à 150 lignes au plus.
  - Exclu : toute autre retouche du contrat.
  - Preuve : `npm run check` et `npm run sync:check` verts.
- [ ] **D2. Les fiches de flux.** Agent ordinaire, après l'exécution.
  - Fichiers : `docs/flux/06-nuit-et-lettre.md` (S6.1, S6.2, S6.3), `docs/flux/07-bibliotheque.md` (S7.1, S7.2,
    S7.5, S7.8, S7.15).
  - Comportement : ce que la nuit lit (les boîtes, les rendez-vous), ce qui part et sous quelle forme, le refus qui
    apprend, les types de la nuit, plus d'échéance créée. Chaque « Écart avec les décisions » tenu devient « tenu par
    #247 », en une ligne. Le reste ne change pas.
  - Exclu : relever d'autres scénarios.
- [ ] **D3. Le cahier des attendus de la bibliothèque.** `docs/specs/2026-10-28-lun-avaritia-v1-design.md` : les
  types de départ (l. 73, « Échange » retiré, la marque de la nuit), l'échéance (§ 4.2 : plus créée, les anciennes
  lisibles), le refus qui apprend (§ 4.3), une fiche pour ce qui dure. Une ligne d'historique en tête.
- [ ] **D4. La feuille de route.** `docs/plans/2026-11-07-feuille-de-route-mvp.md`, § 3 point 9 : fait, et ce qui
  reste à CrOliX sur l'instance.
- [ ] **D5. Le plan coché**, ses preuves et ce que l'exécution a trouvé, à la fin.

### Lun'Anima

Six tâches, dans l'issue privée. En bref :

- **C1. La forme et la source** (critères 1, 3, 10) : la consigne du tri, la règle d'envoi par référence, le filtre du
  24/11 gardé face à une bibliothèque en dessous de 1.8.
- **C2. Les boîtes gardées** (critères 4, 5) : le réglage et son champ à l'Atelier, `label.list` puis `day.digest`
  avec `boxes`, l'entrée du tri sans l'objet, les doublons retirés, la réserve « boîte inconnue ».
- **C3. Les rendez-vous passés** (critère 6) : `agenda.list` sur la journée, le bloc `<rendez_vous>`, la consigne.
- **C4. La raison `deja-refusee`** dans la lettre (critère 7).
- **C5. La mesure de la consigne du core** (critère 11) : `npm run night-eval`.
- **C6. La preuve de bout en bout** (critère 12), et la relecture.

### lun-avaritia

- [ ] **V1. Les règles de forme, plus d'échéance, les types de la nuit.** Agent ordinaire, tests par `lun:testeur`.
  - Fichiers : `server/src/brain/prompt.ts`, `server/src/brain/process.ts`, `server/src/brain/drafts.ts`,
    `server/src/brain/store.ts`, `server/src/db.ts`, leurs tests.
  - Comportement :
    - Les trois consignes, comme dit dans « Les règles de forme ». Aucun nom de type dans le code de traitement.
    - `due` sort de `AgentShape` et de son contrôle (`process.ts:138`, `:198-199`, `:371`). `applyDraft` n'écrit
      plus `due` (`drafts.ts:208`) ; `DraftPayloadSchema` le garde optionnel pour les brouillons d'avant ; la ligne
      « Échéance » de la carte reste pour eux (`drafts.ts:428`). `addFact` garde son paramètre, plus appelé avec.
    - La migration des types (« Les types »), en fin de liste. `listTypes` rend la marque ; `processLot` donne au tri
      d'un lot `source: 'core'` les seuls types marqués, et contrôle `typeId` contre cette liste.
  - Tests : la forme de rédaction n'a plus `due` ; un brouillon d'avant avec `due`, validé, écrit un fait sans
    échéance ; `brain.due` rend toujours un fait d'avant à échéance. Une base neuve : cinq types, sans « Échange »,
    « Note » non marqué. Une base existante avec une fiche « Échange » : le type reste, non marqué ; sans fiche mais
    un brouillon en attente qui le vise : il reste ; sans rien : retiré. Un lot `core` : `<types>` sans les types
    non marqués, un `typeId` « Note » rendu par un faux modèle refusé puis repris, comme un type inconnu ; une note :
    tous les types. Les consignes : un test de texte vérifie que `TRI_SYSTEM` et `WIKI_RULES` disent la règle de ce
    qui dure, et qu'aucune ne parle de `due`.
  - Exclu : le retrait de `brain.due` et de la colonne ; un réglage de la marque à l'écran ; le choix du type à
    l'import.
  - Preuve : `npm test` vert, sortie dans la PR.
- [ ] **V2. Un refus qui apprend, tout par carte.** Agent ordinaire, tests par `lun:testeur`. En parallèle de V1
  (fichiers communs : `process.ts`, `drafts.ts` ; V2 ne touche ni la forme ni les types).
  - Fichiers : `server/src/brain/process.ts`, `server/src/brain/ingest.ts` (la raison gardée), un test de structure,
    leurs tests.
  - Comportement :
    - « Un refus qui apprend », pour les lots `source: 'core'` seulement : les clés lues des brouillons refusés, le
      groupe de fiche nouvelle retiré avant la rédaction, le fait identique retiré après, le brouillon vide non
      écrit, la raison `deja-refusee` dans `Dropped.observations`, gardée et rendue par `brain.lot` sans autre
      changement.
    - Le test « tout par carte » (« Tout par carte »).
  - Tests : une fiche nouvelle « Atelier Lumen » refusée ; le lot suivant en propose une de même titre normalisé
    (casse et accents changés) : pas de brouillon, ses observations `deja-refusee`, la rédaction ne reçoit pas le
    groupe. Un fait refusé sur une fiche ; le lot suivant le rend identique : retiré ; un autre fait de la même
    observation passe ; une observation dont tous les faits sont retirés : `deja-refusee`. Une note au même titre
    qu'un refus : un brouillon. Une fiche créée depuis : l'observation la rejoint. Un refus rétabli dans les 30 s
    n'est plus une clé. `brain.lot` rend `deja-refusee`. Le test de comportement et le test de structure.
  - Cas limites : deux refus de même titre comptent pour une clé ; un brouillon d'import refusé n'est pas une clé.
  - Exclu : une durée au refus ; une liste des refus dans la consigne ; un écran des refus.
  - Preuve : `npm test` vert, sortie dans la PR.
- [ ] **V3. Déclarer la 1.8.** `server/src/identity.ts` : `CONTRACT = '1.8'` ; la description de `brain.lot` dans
  `server/src/contract/catalog.ts` nomme la raison nouvelle. Test : `health` dit `1.8`. Avec V2, dans la même PR.
- [ ] **V4. La mesure de la consigne, `npm run tri-eval`.** Agent ordinaire, après V1.
  - Fichiers : `server/src/cli/tri-eval.ts` et son test à blanc (`--dry`, un faux modèle scripté, sans clé),
    `server/package.json`, la racine `package.json`, `CLAUDE.md` (une ligne).
  - Comportement : « La mesure », côté Lun'Avaritia. Variables à part (`TRI_EVAL_PROVIDER`, `TRI_EVAL_KEY`,
    `TRI_EVAL_MODEL`), jamais la clé en service ni le `.env`, une base en mémoire, `processLot` lui-même. Dix lots,
    dont un chargé (60 observations). Sortie en échec au-delà du seuil tranché.
  - Exclu : toute retouche du traitement ; la CI.
  - Preuve : la sortie de trois tours contre le vrai modèle du rodage, dans la PR.

## Chaque critère et sa preuve

Les tests du core sont nommés dans l'issue privée.

1. Tests de V1 (les consignes de Lun'Avaritia) et du core (sa consigne). Le comportement du modèle : la mesure (11).
2. Tests de V1 : plus de `due` rendu ni écrit, un fait d'avant toujours lu par `brain.due`. Les lectures du core :
   aucun fichier touché, vérifié au diff.
3. Tests du core : une observation tirée d'une alerte d'un autre poste et d'un mail gardé part, avec son origine ;
   une tirée d'un message de Natsume, d'une alerte de Lun'Acedia ne part pas.
4. Tests du core : réglage vide, aucun mail ne part ; une boîte réglée, ses mails partent ; une boîte inconnue est
   dite ; un poste en dessous de 1.5 ne reçoit pas `boxes`.
5. Tests du core : l'entrée du tri d'un mail gardé n'a ni objet ni corps, la synthèse y est masquée ; un mail sans
   synthèse n'y est pas ; deux éléments du même mail n'en font qu'un.
6. Tests du core : un rendez-vous fini dans la journée est lu, un sur la journée entière, une tâche, un rendez-vous du
   lendemain ne le sont pas ; l'observation qui en vient part. Avec la mesure de V4 : sans fiche liée, rien.
7. Tests de V2 ; test du core : la lettre dit « déjà refusé ».
8. Tests de V2 (comportement et structure).
9. Tests de V1 (migration et types d'un lot `core`).
10. Tests du core : face à une bibliothèque 1.7, seuls les messages de CrOliX partent ; face à un Lun'Acedia 1.4,
    pas de `boxes`. Tests de V1 : la migration sur une base d'avant, les fiches et les faits gardés.
11. La sortie de `npm run night-eval` (C5) et de `npm run tri-eval` (V4), trois tours chacune, contre le vrai modèle
    du rodage, sous le seuil tranché ; chiffres dans les PR.
12. Le test de bout en bout du core (C6) : une journée de messages, deux mails gardés et un non gardé, un rendez-vous
    passé, par l'assemblage réel avec un faux Lun'Acedia (1.7) et une fausse Lun'Avaritia (1.8) ; il garde le lot
    envoyé. Ce lot, recopié en donnée de test chez Lun'Avaritia (inventé, sans donnée personnelle), y est reçu par
    `brain.ingest` et traité avec un faux modèle jusqu'aux brouillons : un fait sur la fiche liée du rendez-vous, pas
    de fiche « Échange » ni « Note », pas d'échéance (test de V2). Les écrits : D2 à D4.

**Sur l'instance, après déploiement (CrOliX)** : régler une ou deux boîtes à l'Atelier ; le lendemain, lire dans la
lettre ce que la bibliothèque a fait du lot ; trancher les cartes ; en refuser une et voir qu'elle ne revient pas.

## Hors périmètre

- Le retrait des lectures d'échéances du core et de `brain.due` (après le rodage).
- L'écriture sans carte ; un seuil de confiance qui écrirait seul.
- La recherche par le sens.
- Tout nouvel écran hors du champ des boîtes ; un réglage de la marque « pour la nuit » à l'écran des types.
- Une garde dans le code pour « sans fiche liée, rien » (un champ de plus dans `brain.ingest`).
- Natsume qui demande comment un rendez-vous s'est passé (présence).
- Les tâches faites de Lun'Acedia comme source ; le corps d'un mail ; les pièces jointes.
- Une durée ou un écran des refus.
- Le choix du type à l'import d'un coffre.

## Limites

- « Sans fiche liée, rien » et « rien sur l'à-venir » ne sont tenus que par les consignes : la mesure en donne le
  taux, la carte rattrape le reste.
- Un fait reformulé échappe au refus qui apprend ; un « Échange » renommé avant la migration n'est pas reconnu.
- Un rendez-vous de l'agenda n'est pas forcément un rendez-vous qui a eu lieu : rien ne le sait, sinon le récit de
  CrOliX. Un rendez-vous à cheval sur 5 h n'est lu par aucune des deux journées.
- Un mail rangé par une règle seule n'a de synthèse que si Lun'Acedia peut l'écrire au bilan (10 au plus, pas en
  pause ni au plafond) : sinon il ne part pas ce jour-là, et la journée n'est pas relue.
- Le bilan sert 200 éléments par liste : une journée plus chargée perd ses mails les plus anciens.
- Un jour dont une tranche est déjà partie sous l'ancienne règle finit sous elle : changer au milieu décalerait les
  tranches. Le cas demande plus de 500 observations le soir du déploiement.
- Les échéances déjà gardées restent lues par le core jusqu'à leur retrait : les lectures ne sont pas vides tout de
  suite.
- **Ce que seul le rodage prouvera** : la qualité réelle des propositions sur des journées vraies, la part de cartes
  refusées, le coût réel d'une nuit avec les mails gardés, et si le filet de la carte suffit.

## Ce qui reste à trancher par CrOliX

Une question à la fois, chacune avec la recommandation.

1. **Le seuil de la mesure** (critère 11). Recommandation : par tour de dix journées, au plus une fiche ouverte à tort
   et au plus un fait utile perdu sur dix attendus, aucune observation sur l'à-venir dans plus d'une journée ; tenu
   trois tours. Une erreur coûte une carte à refuser.
2. **Les alertes de Lun'Acedia.** Recommandation : elles suivent la règle des mails et ne partent pas ; celles des
   autres postes partent. Sinon un mail urgent d'une boîte non gardée entre par son alerte.
3. **Les messages de Natsume.** Recommandation : ils restent hors de l'envoi, comme aujourd'hui. Elle relaie ce que
   montrent les postes ; ce qui compte, CrOliX le dit ou le confirme.
4. **Les rendez-vous sur la journée entière.** Recommandation : exclus (anniversaires, jours fériés, congés) ; seuls
   ceux à heure dite, finis dans la journée.
5. **La durée d'un refus.** Recommandation : sans fin pendant le rodage ; revenir dessus en déposant une note ou en
   créant la fiche. À revoir après le rodage, chiffres en main.
6. **La marque « pour la nuit » à l'écran des types.** Recommandation : pas au rodage ; la donnée existe, l'écran
   viendra si un type ajouté doit sortir de la nuit.
