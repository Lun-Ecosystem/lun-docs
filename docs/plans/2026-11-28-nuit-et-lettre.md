# La nuit et la lettre du matin. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#239 (`niveau:critique`) ; la part privée du core :
> Lun-Ecosystem/lun-anima#178.
>
> **État :** rédigé, contesté et amendé le 28/11 (voir « La contestation »). **Validé par CrOliX le 28/11**, avec
> ses quatre réponses. **Codé le 28/11**, les quatre PR en brouillon : Lun-Ecosystem/lun-docs#248,
> Lun-Ecosystem/lun-avaritia#58, Lun-Ecosystem/lun-acedia#133, Lun-Ecosystem/lun-anima#180. Taux de repli mesuré :
> 0 sur 10 (voir « Ce que l'exécution a trouvé »).
>
> **Source :** la [carte des flux relevée](../specs/2026-11-27-carte-des-flux-relevee.md), décisions F2, F3 et la
> fin de F4 (§ 9), trous T3, T21, T29, T30, T31 (§ 5) et T33 (§ 10, avec T21 corrigé) ; les fiches
> [06 · La nuit et la lettre du matin](../flux/06-nuit-et-lettre.md) et
> [07 · La bibliothèque](../flux/07-bibliotheque.md) (S7.1) ; le commentaire du 28/11 sur l'issue (« Confié à »
> sur la délégation de nuit).
>
> Code relu sur `main` : Lun'Anima `730924e`, lun-acedia `69c1f00`, lun-avaritia `41d40ef`, lun-luxuria `8afe402`,
> lun-docs `8b6bd7d`. Le graphe d'abord, puis chaque point dans le code. Lun'Anima est privé : ce plan dit son
> comportement ; ses fichiers et ses tests sont dans l'issue privée ([`securite.md`](../../standards/securite.md),
> « Dépôts publics »).

**But :** chaque matin, CrOliX lit une lettre écrite par Natsume, vraie sur la nuit et sur ce que la bibliothèque a
fait du lot, avec ce qui l'attend et ce qui demande son attention. Sans modèle, une lettre quand même.

## Critères de fin

Validés par CrOliX le 28/11, périmètre figé. Niveau : `critique` (le contrat change sur deux postes, trois dépôts
touchés).

1. **La lettre est écrite par le modèle**, depuis des faits réunis par le code. Elle dit, dans cet ordre : ce que la
   bibliothèque a fait du lot de la nuit, ce qui attend CrOliX dans la journée, ce qui demande son attention.
2. **Sans modèle, une lettre quand même** : en cas de panne, de plafond ou d'absence de fournisseur, le code écrit la
   lettre comme aujourd'hui.
3. **La nuit se dit aussi quand elle s'est bien passée** : jours couverts, observations envoyées. Une nuit incomplète
   (poste absent) se dit incomplète.
4. **Le bilan du lot** : Lun'Avaritia sert, pour un lot, son état avec le motif, les observations reçues, les fiches
   proposées, les questions posées, et ce qu'elle a écarté et pourquoi. Elle garde donc la trace de ce qu'elle écarte.
   Le core le lit à l'heure de la lettre, sans événement poussé.
5. **L'envoi dit vrai** : le core lit la réponse à l'envoi du lot et garde son numéro. Un lot « retenu » ne passe plus
   pour envoyé, et une réponse en erreur n'est plus un envoi fait.
6. **L'urgent resté non lu** : un réglage du core liste des étiquettes. Lun'Acedia sert les mails non lus d'une
   étiquette, et la lettre les cite. La nuit ne retraite pas les mails.
7. **Les mails rangés seuls** : la lettre en donne le nombre, sans les lister.
8. **Les comptes** : la lettre ne dit plus « propose N cartes » en vrac. Elle sépare ce qui est à trancher de ce qui
   est d'importance basse et des échéances.
9. **« Cette nuit »** ne désigne plus la veille entière, et les rappels d'agenda n'y comptent plus.
10. **Rien d'écrit le matin sans être montré** : la phrase du jour s'affiche au Bureau avec la lettre.
11. **La ligne de la nuit** reste visible dans « Ce que j'ai fait » jusqu'à la nuit suivante.
12. **Deux mots** : l'événement dit « La lettre du matin » et plus « Le point du matin ». Une délégation de nuit en
    échec n'écrit plus « Confié à ».

Les critères 2 et 10 viennent de la proposition du 28/11 ; CrOliX les a validés avec le reste.

## Les décisions reprises, dans ses mots

- **F2** (27/11) : la lettre, « écrite par le modèle », résume « le traitement d'Avaritia durant la nuit, ce qui
  m'attend pour la journée et ce qui demande mon attention ». La nuit ne retraite ni les mails ni leurs propositions
  de rangement. Elle vérifie « l'urgent resté sans suite : les mails encore non lus portant certaines étiquettes ».
  La liste des étiquettes est un réglage (ses exemples : urgent, à répondre, échéance).
- **F3** (27/11) : en écrivant la lettre, le core lit chez Lun'Avaritia « un bilan du lot de la nuit : observations
  reçues, fiches proposées, questions posées, ce qui a été écarté et pourquoi, et l'état du lot ». « Pas d'événement
  poussé. » Lun'Avaritia garde donc la trace de ce qu'elle écarte.
- **Fin de F4** (27/11), proposé et non contredit : « la lettre reçoit le nombre de mails rangés seuls, sans les
  lister ».
- **Les trous** : T3 (le core ne sait pas ce qu'un lot devient), T21 (la phrase du jour n'est montrée nulle part),
  T29 (quatre comptes de « cartes »), T30 (« cette nuit » compte la veille entière, rappels compris), T31 (la ligne
  de la nuit sort de « Ce que j'ai fait » dès le matin), T33 (un lot « retenu » passe pour envoyé).
- **Le registre** ([`ecriture.md`](../../standards/ecriture.md)) : la lettre a pour auteur le modèle, à la première
  personne ; le repli écrit par le code est neutre, sans « je » ni « tu ». Règle 1 : une ligne dit le fait, pas
  l'état du système (« La lettre du matin est postée » y est l'exemple à ne pas suivre).

## Dépôts, branches, issues

| Dépôt | Branche | Issue | Niveau | Tâches |
|---|---|---|---|---|
| lun-docs | `docs/nuit-et-lettre` | #239 | `critique` | D1 à D4 |
| Lun'Anima | `feat/nuit-et-lettre` | Lun-Ecosystem/lun-anima#178 | `critique` | 7 tâches, dans l'issue privée |
| lun-acedia | `feat/nuit-et-lettre` | Lun-Ecosystem/lun-acedia#130 | `critique` | A1 |
| lun-avaritia | `feat/nuit-et-lettre` | Lun-Ecosystem/lun-avaritia#56 | `critique` | V1 |

Une PR par dépôt, en brouillon. Ordre de fusion : lun-docs (le contrat 1.7), les deux satellites, puis le core.
**Ordre de déploiement : les deux satellites d'abord, le core ensuite** (voir « Le contrat change »).

## Ce que le code fait aujourd'hui

### Dans le core (le comportement ; le détail est dans l'issue privée)

- **La lettre est écrite par le code**, phrase par phrase, depuis des comptes lus en cache : l'état de la nuit, les
  urgences de la veille, le nombre de cartes en attente par poste, les urgences non vues, trois rendez-vous au plus.
  Elle ne lit aucun poste. Une seule lettre par jour ; une relance ou la fin d'une nuit tardive ajoute une note de
  correction écrite par le code, à la hausse seulement (S6.10, S6.11, S6.12).
- **Le modèle écrit deux autres textes le matin** : le contexte du jour, relu par la conversation, et la phrase du
  jour (240 signes), gardée et montrée nulle part. Sa consigne dit pourtant qu'elle « s'affiche en tête de son
  accueil ». Une lecture de la phrase du jour existe dans le core ; rien ne l'appelle (T21).
- **La nuit** n'est dite dans la lettre que si elle a échoué ou tourne encore. Une nuit à un jour en attente (bilan
  de Lun'Acedia ou envoi manquant) se dit « faite » (S6.7).
- **« Cette nuit »** compte les urgences de 5 h la veille à 5 h ce matin, rappels d'agenda compris (T30). Les urgences
  « à voir », elles, excluent déjà les rappels.
- **« <Poste> propose N cartes »** compte les lignes de la file : une pile pour une, et, pour Lun'Avaritia, ses
  échéances. L'importance des cartes n'est pas lue (T29). Chaque carte porte pourtant son palier (contrat 1.5).
- **L'envoi du lot** : par tranches de 500, le core ne lit que le code HTTP de chaque réponse. Le numéro du lot et son
  état (`queued`, `held`) ne sont pas lus. Un `200` qui porte `{ ok: false }` passe pour un envoi fait (S6.3, T33).
  Si une tranche suivante échoue, tout le jour repart à la nuit suivante, la première tranche en double.
- **La délégation de nuit** écrit « Confié à » même en échec : elle ne suit pas la règle du chantier #238
  (« Confié à » seulement si la demande est partie).
- **L'événement du matin** a pour titre « Le point du matin est posté ».
- **« Ce que j'ai fait »** montre les trois dernières lignes du Journal du jour : celle de la nuit en sort dès les
  premières actions du matin (T31).

### Dans Lun'Avaritia

- `brain.ingest` range un lot (`queued`, ou `held` avec `cost-cap`) et ses observations, puis lance le traitement
  sans l'attendre (`server/src/brain/ingest.ts:31-48`, `server/src/contract/catalog.ts:17-28`). Il rend
  `{ lot, accepted, status }` (`ingest.ts:28`).
- Le traitement d'un lot (`ingest.ts:81-123`) écrit l'état du lot et sa raison, puis une ligne de passage avec la
  durée, le coût et les nombres d'observations, de brouillons et de questions (`ingest.ts:112-122`). Un lot `held`
  n'en écrit pas.
- Chaque brouillon garde son lot d'origine (`server/src/db.ts:81-93`, colonne `lot` ;
  `server/src/brain/drafts.ts:126-138`). Les fiches proposées et les questions d'un lot se retrouvent donc déjà
  par son numéro, avec leur statut.
- **Ce qui est écarté ne laisse aucune trace** (`server/src/brain/process.ts`) :
  - le tri peut laisser une observation hors de tout groupe : rien ne l'oblige à les couvrir toutes
    (`process.ts:156-171`) ;
  - la rédaction peut ne rien écrire pour un groupe, ou n'en tirer aucun fait d'une observation : un fait cite une
    observation de son groupe, rien de plus (`process.ts:173-197`) ;
  - une question déjà posée est retirée, et au-delà de cinq les suivantes tombent (`process.ts:370-375`).
- Aucune action du catalogue ne lit un lot (`catalog.ts:16-64`). Une erreur de saisie d'une action vaut `400`, une
  action inconnue `404` (`server/src/contract/routes.ts:232-247`).
- Les migrations s'ajoutent en fin de liste ; une base plus récente que le code se rouvre sans erreur
  (`server/src/db.ts:145-168`). Contrat déclaré : `1.6`.

### Dans Lun'Acedia

- `mail.list` liste une page d'une vue ou d'une boîte, sans filtre « non lu »
  (`server/src/contract/catalog.ts:353-372`). Le filtre existe déjà pour l'écran : `listMail(…, { unread })` lit
  les non lus du cache seul (`server/src/gmail/read.ts:148-166`, `:157`), et la vue `box:<id>` vaut pour toute
  étiquette, boîte ou non (`server/src/gmail/store.ts:149-153`).
- Un mail listé porte son objet et son extrait, non masqués (`server/src/gmail/read.ts:29-43`).
- Les schémas du catalogue ne sont pas stricts (`catalog.ts:181-201`, `z.object`) : un champ inconnu est retiré sans
  erreur. Un poste ancien à qui l'on passerait `unread` rendrait donc tous les mails, lus ou non.
- **Le rangement seul** : une règle ou le tri par le modèle écrit une ligne de journal d'origine `rule` ou `ai`
  (`server/src/triage/journal.ts:44-62`, `server/src/triage/pipeline.ts:232`, `:290`). `stats.today` en donne le
  compte (`autoFiled`), mais pour le jour calendaire en cours seulement (`catalog.ts:530-532`,
  `journal.ts:222-253`). `day.digest` rend ces lignes sans leur origine (`catalog.ts:599-608`).
- Contrat déclaré : `1.6`.

### Dans Lun'Luxuria

Vérifié par recherche de texte dans `src/` : rien n'y lit la lettre ni la phrase du jour. L'accueil dit à voix haute
est composé par le core et ne contient pas la lettre. **Lun'Luxuria ne dit ni ne relit la lettre** : aucun travail ici.

## Les choix

### La lettre : faits du code, texte du modèle

Le core réunit les faits, puis un appel au modèle écrit la lettre. Un appel à part du contexte du jour, après lui :
un échec de l'un ne coûte pas l'autre, et le repli de la lettre reste simple.

**Les faits**, en trois blocs dans l'ordre du critère 1, tous masqués des secrets :

- **La nuit et la bibliothèque** : l'état de la nuit, les jours couverts et leur état, ce qui manque à un jour en
  attente (le bilan de Lun'Acedia, l'envoi), et pourquoi rien n'est parti quand rien n'est parti (envoi de nuit
  coupé par réglage, plafond du poste atteint). Pour chaque lot gardé : son état et son motif dit en clair (« plafond
  du mois atteint », « pas de fournisseur », « fournisseur en panne », jamais le code brut du poste), les observations
  reçues, les fiches proposées (titres, statut), les questions posées, ce qui est écarté : le nombre par raison, et
  trois textes au plus (réponse 2).
- **La journée** : les rendez-vous, rappels et échéances à heure dite jusqu'au prochain 5 h (trois au plus, comme
  aujourd'hui) ; les cartes à trancher, par poste.
- **L'attention** : les urgences de cette nuit (titres, rappels exclus), les urgences non vues ; pour chaque
  étiquette réglée, le nombre de mails non lus et trois objets au plus ; le nombre de mails rangés seuls ; les cartes
  d'importance basse et les échéances, comptées à part.

Chaque fait porte sa fenêtre en clair (« depuis 22 h hier », « depuis la lettre d'hier ») : la lettre a deux
fenêtres, et le modèle ne doit pas les confondre. Les totaux sont calculés par le code et donnés dans les faits : le
modèle n'additionne rien.

**La consigne** : l'identité de Natsume en tête, comme pour le contexte du jour. Trois paragraphes, rendus en trois
champs d'une réponse JSON contrainte, que le code joint dans l'ordre : l'ordre du critère 1 ne dépend pas du modèle.
Chaque champ tient en 240 signes (réponse 3) ; le bloc de la nuit n'est jamais vide. « N'écris un nombre qu'en
chiffres, et
seulement s'il figure dans les faits. Ne liste pas les mails rangés seuls. N'invente rien. » Les données vont entre
balises, jamais dans la consigne.

**Contre un nombre faux** : le code lit chaque nombre écrit en chiffres dans la réponse. Un nombre qui ne figure
nulle part dans le texte des faits donnés au modèle (comptes, totaux, heures, jours, bornes des fenêtres) rend la
réponse invalide, comme une réponse hors forme. Une seule reprise, avec le motif ; une seconde réponse invalide passe
au repli. Limites : un nombre écrit en toutes lettres échappe au contrôle, et un nombre juste mis au mauvais endroit
aussi. **Le taux de repli se mesure avant la fusion**, contre le vrai modèle, sur une dizaine de jeux de faits
: rien d'autre ne dit si la lettre du modèle tient, ou si le repli l'emporte presque chaque matin. Seuil pour
fusionner : un repli sur dix au plus (réponse 4) ; au-delà, la consigne ou le contrôle sont repris d'abord.

**Les faits gardés** avec la lettre et ses notes ne sont que des comptes. Les titres, les objets de mails et les
textes écartés passent au modèle et ne sont gardés nulle part dans le core.

**Les bornes** : un budget de réponse qui compte le raisonnement du modèle, comme les autres appels de la nuit (un
JSON coupé deux fois ferait tomber la lettre au repli) ; une reprise au plus ; le coût compté sur le jour sous le
plafond de la nuit (0,50 $ par jour par défaut), comme le contexte du jour. Une relance le même jour ne rappelle pas
le modèle : la lettre existe, seules des notes s'ajoutent.

**Le repli (critère 2)** : pas de fournisseur, prix inconnu, plafond atteint, erreur du fournisseur, réponse invalide
deux fois : le code écrit la lettre, dans le registre neutre. Le passage du matin est « fait », avec la réserve « lettre
écrite sans le modèle », lisible à l'Atelier, à la Constellation et au Journal, comme « sans le contexte du jour »
aujourd'hui. Plusieurs réserves le même matin se cumulent, jointes par « ; » (« sans le contexte du jour ; lettre
écrite sans le modèle ; étiquette inconnue : … ») : aujourd'hui le passage n'en garde qu'une. Le repli dit ce que les
critères 3, 6, 7, 8 et 9 imposent, une phrase par fait : la nuit, les comptes séparés, les non lus, les mails rangés
seuls. « Comme aujourd'hui » se lit « par le code » : la lettre d'aujourd'hui, mot pour mot, écrit « propose N
cartes » et compte la veille entière, ce que les critères 8 et 9 retirent.

**Le coût**, ordre de grandeur, non mesuré : une consigne et des faits d'environ 2 000 jetons, une réponse de
300 environ. Au tarif d'un petit modèle à 1 $ le million de jetons lus et 5 $ le million écrits (hypothèse ; le prix
réel est celui de la table de l'instance), environ 0,4 cent par lettre, une douzaine de cents par mois. Le premier
matin sur l'instance en donnera le vrai chiffre, au Journal.

### Les notes de correction

Elles restent écrites par le code, sous la lettre, sans toucher son texte : « Correction de HH:MM : … ». Elles
mesurent les mêmes faits que la lettre, à la hausse : la fin d'une nuit tardive, des cartes à trancher en plus par
poste, des urgences en plus, et un lot qui était en file et dont la bibliothèque a fini le traitement (« la
bibliothèque a fini le lot : 3 fiches proposées »). Une lettre du modèle peut donc être corrigée par le code : deux
auteurs, deux paragraphes distincts, comme aujourd'hui. La forme des comptes gardés ne change pas : le compte par
poste garde sa place et prend le sens « à trancher » ; les comptes d'importance basse et d'échéances s'ajoutent à
côté. Une lettre d'avant se lit sans conversion, et un core revenu en arrière lit une lettre nouvelle.

### « Cette nuit » (critère 9)

**Tranché (réponse 1)** : de 22 h la veille (heure de Paris) à l'heure de la lettre, rappels d'agenda exclus. Une heure
fixe, comme les créneaux de 5 h et 7 h 30 ; une urgence de 23 h y entre, une de l'après-midi non. Les urgences non
vues du jour restent comptées à part, comme aujourd'hui. Seul le compte de la lettre change : le point du matin
donné au contexte du
jour garde sa fenêtre, le critère 9 ne parle que de la lettre.

### Les comptes (critère 8)

Trois comptes par poste, lus de la file comme aujourd'hui : à trancher (palier `urgent` ou `normal`, ou sans
palier), d'importance basse (`low`, `info`, `log`), les échéances de Lun'Avaritia. **L'unité reste celle de la file :
une pile compte pour une**, au palier le plus haut de ses cartes. C'est le nombre que CrOliX voit à « À trancher » ;
compter les cartes d'une pile ajouterait un cinquième périmètre aux quatre que T29 relève. La lettre ne dit plus
« propose ».

### Le bilan du lot chez Lun'Avaritia (critère 4)

**Une action de lecture du catalogue, `brain.lot { lot }`**, plutôt qu'une route du contrat : le lot n'existe que
chez Lun'Avaritia, comme `brain.due`. Elle rend :

```ts
{
  lot: number;
  status: 'queued' | 'held' | 'running' | 'done' | 'failed';
  reason?: string;                     // le motif d'un lot retenu ou en échec, tel que gardé
  receivedAt: string;
  observations: number;                // reçues
  fiches: { title: string; status: 'pending' | 'applying' | 'done' | 'refused' | 'failed' }[];
  questions: { kind: 'contradiction' | 'doublon'; status: string }[];
  dropped: {
    kind: 'observation' | 'question';
    text: string;
    reason: 'hors-sujet' | 'sans-fait' | 'deja-posee' | 'au-dela';
  }[];
}
```

**La trace de ce qui est écarté** est écrite par le traitement, au moment où il écarte, avec une raison du code :

| Raison | Quand |
|---|---|
| `hors-sujet` | le tri n'a rattaché l'observation à aucun groupe |
| `sans-fait` | l'observation est dans un groupe, mais la rédaction n'en a tiré aucun fait (groupe sans fiche compris) |
| `deja-posee` | une question déjà posée, en attente ou tranchée |
| `au-dela` | une question au-delà des cinq par passage |

Le texte d'une observation écartée est celui reçu du core, déjà masqué ; celui d'une question est sa raison écrite
par le modèle (300 signes au plus). **Le pourquoi est le motif du code, pas une raison du modèle** : aucun appel,
aucune consigne ni forme de réponse changées, aucun coût. Une raison écrite par le modèle de tri demanderait de
changer sa consigne et sa forme.

Le motif d'un lot sort tel que le poste le garde (`cost-cap`, `no-provider`, `provider-…`) : le core le traduit
avant de le donner au modèle. Chez un poste plus ancien, `brain.lot` n'existe pas : l'appel rend `404`, et la lettre
dit le lot reçu sans son bilan. Le core lit aussi `ok` : une action qui casse rend `200` avec `ok: false`
(`server/src/contract/routes.ts:248`), et vaut « bilan non lisible ».

Deux changements de base, en fin de liste : une colonne de raison sur chaque observation, une liste des questions
écartées sur chaque lot. Un lot traité avant la migration n'a pas de trace ; le core ne lit que les lots dont il a
gardé le numéro, envoyés après son propre déploiement, donc traités par la nouvelle version.

### Les non lus par étiquette chez Lun'Acedia (critère 6)

**Un paramètre `unread` à `mail.list`**, plutôt qu'une action à part : le filtre existe déjà pour l'écran, et la vue
d'une étiquette aussi. Le core passe l'identifiant de l'étiquette et `unread: true`, une page de 50 au plus : une
page pleine se dit « 50 ou plus », pas « 50 ». Les non lus sont ceux du cache : ce qui n'est pas encore synchronisé
n'y est pas.

**Le réglage côté core** : une liste de noms d'étiquettes, dans les réglages du poste Lun'Acedia, à l'Atelier, vide par
défaut (« rien en dur »). À l'heure de la lettre, le core lit les étiquettes du poste (`label.list`, qui existe) et
retrouve chaque nom, sans tenir compte de la casse. Un nom qui ne correspond à aucune étiquette est dit dans la
réserve du passage (« étiquette inconnue : … »), pas dans la lettre. Les objets cités sont masqués par le core ;
l'extrait n'est pas repris.

**La nuit ne retraite pas les mails** : rien ne change dans la nuit pour Lun'Acedia.

### Les mails rangés seuls (critère 7)

**Une période à `stats.today`** (`since`, `until`, optionnels, ensemble ou pas du tout) : l'action compte déjà
`autoFiled`, rangés par une règle ou par le tri. À l'heure de la lettre, le core demande la période qui va de la
lettre précédente (à défaut, 24 h plus tôt) à maintenant : une ligne n'est comptée qu'une fois, d'une lettre à
l'autre. Le compte est celui des lignes du journal de tri écrites par une règle ou par le modèle, non annulées,
mises à la corbeille et en indésirables comprises : « traités seuls », au sens de Lun'Acedia. Le core n'en lit que le
nombre.

### L'envoi dit vrai (critère 5)

Pour chaque tranche, le core lit le corps de la réponse : un envoi est fait si la réponse est un succès HTTP, porte
`ok: true` et un numéro de lot. Sinon, c'est un échec, avec son motif (« réponse en erreur de <poste> »). Le core garde,
pour le jour, le numéro, le nombre reçu et l'état de chaque tranche.

- **Un lot `held`** est reçu : il n'est pas renvoyé, Lun'Avaritia le reprend seule. L'entrée du Journal ajoute
  l'étape « Retenu par <agent> : plafond du mois atteint. » et la lettre dit le lot retenu, d'après le bilan.
- **Une tranche déjà reçue n'est pas renvoyée** : au passage suivant, seules les tranches sans numéro repartent. Les
  tranches sont stables (le tri du jour est gardé, les observations dans le même ordre). Sans cela, la lettre
  compterait deux fois la même tranche.
- **« Confié à » (critère 12)** suit la règle de #238, passage par passage : chaque passage qui envoie écrit sa
  propre entrée, et « Confié à » s'y écrit si ce passage a fait recevoir au moins une tranche. Un échec dont aucune
  tranche n'est partie n'écrit plus « Confié à ». Un envoi parti en partie garde « Confié à » et son étape d'échec dit
  ce qui est reçu (« Reçu en partie : 500 observations sur 640. ») ; le passage suivant n'envoie que le reste, dans
  une entrée à lui.
- **Rien n'est parti, sans échec** : quand l'envoi de nuit est coupé par réglage, ou le plafond du jour du poste
  atteint, l'étape est dite faite sans appel, comme aujourd'hui. Le core garde la raison avec le jour, pour que la
  lettre dise pourquoi aucune observation n'est partie.

### La nuit dans la lettre (critère 3)

Le core garde, pour chaque passage de nuit, la liste de ses jours et leur état (fait, en attente, en échec). La
lettre lit le dernier passage de la nuit depuis 5 h : jours couverts, observations envoyées (la somme des tranches
reçues), et pour un jour en attente ce qui manque. Une nuit sans jour à couvrir le dit aussi.

### La phrase du jour (critère 10)

Le mot du Bureau sert la phrase du jour avec la lettre, et le Bureau l'affiche dans la section de la lettre, entre la
date et le texte. Pas de phrase ce jour-là (contexte du jour en échec) : rien ne s'affiche à sa place. Écrite par le
modèle, elle reste à la première personne.

### La ligne de la nuit (critère 11)

« Ce que j'ai fait » garde ses trois dernières lignes, et y ajoute la ligne du dernier passage de la nuit si elle n'y
est pas déjà. Elle y reste jusqu'au passage suivant, qui la remplace : « jusqu'à la nuit suivante ».

### Les mots (critère 12)

L'événement du matin s'intitule « La lettre du matin », suivi de ses comptes, selon la règle 1 de
[`ecriture.md`](../../standards/ecriture.md) : « La lettre du matin : 2 cartes à trancher, 1 échéance. ». Sans compte :
« La lettre du matin. ». La notification reprend ce titre.

## Le contrat change : v1.7

Additif, sans rupture. Trois retouches de [`contrat-satellite.md`](../../standards/contrat-satellite.md), qui reste à
150 lignes (aujourd'hui 150) : chaque ajout prolonge une ligne existante.

- **En-tête** : « Version du contrat : **v1.7**. »
- **Types**, commentaire de `Health` : « contract : version du contrat servie, `'1.7'` ».
- **Comportements**, à la fin de « Bilan du jour » : « Un poste qui reçoit un lot à traiter en sert le bilan par une
  action de lecture de son catalogue : son état et son motif, ce qu'il a reçu, proposé, demandé, et ce qu'il a écarté
  avec la raison ; il garde donc cette trace. Le core le lit quand il en a besoin, sans événement poussé. »
- **Versionnement**, à la fin : « La v1.7 ajoute `brain.lot` au catalogue de Lun'Avaritia, `unread` à `mail.list` et
  `since`, `until` à `stats.today` dans celui de Lun'Acedia. Un poste plus ancien ne connaît pas `brain.lot` (`404`)
  et ignorerait les champs nouveaux sans erreur : le core ne passe ces champs qu'à un poste qui déclare `1.7` ou
  plus. »

**Un core plus ancien** face à des postes 1.7 : il n'appelle rien de nouveau ; la réponse de `brain.ingest` ne change
pas. Rien ne casse. **Un poste plus ancien** face au core nouveau : `brain.lot` rend `404`, et le core ne passe pas
les nouveaux champs à Lun'Acedia. La lettre dit alors ce qu'elle sait : le lot reçu sans son bilan (« le bilan du
lot n'est pas lisible chez <poste> »), pas de non lus ni de mails rangés seuls. L'envoi dit vrai dans tous les
cas : il ne lit que la réponse
de `brain.ingest`, qui existe déjà.

**D'où l'ordre de déploiement** : les deux satellites d'abord, pour que les lots envoyés par le nouveau core soient
traités avec leur trace. Une copie des bases avant, comme toujours.

## Les migrations et leur retour arrière

- **lun-avaritia** : une colonne de raison sur les observations, une liste des questions écartées sur les lots, en
  ajouts de colonnes. Retour arrière : l'ancien code les ignore ; sa base, plus récente que lui, se rouvre sans
  erreur (`server/src/db.ts:156`, la boucle s'arrête à la longueur de sa liste).
- **lun-acedia** : aucune migration.
- **Lun'Anima** : les tranches reçues d'un jour, les jours d'un passage de nuit, en ajouts de colonnes ; le réglage
  des étiquettes, une clé de réglage sans migration. Retour arrière : l'ancien code ignore les colonnes ; les faits
  d'une lettre sont gardés en JSON, et le compte par poste garde sa forme : l'ancien code lit une lettre nouvelle,
  ses notes comprises.

Aucune réécriture de table. Les entrées déjà écrites au Journal ne sont pas réécrites.

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`, « Tests »). **Partent en parallèle** : D1, A1,
V1 et les tâches du core C1, C5, C6. A1 et V1 suivent le texte du contrat de ce plan, sans attendre la fusion de D1.
Le reste du core suit l'ordre dit dans l'issue privée : C2 après C1, C3 après C2, A1 et V1, C4 après C3, C7 en
dernier.

### lun-docs

- [x] **D1. Le contrat 1.7.** Agent ordinaire.
  - Fichiers : `standards/contrat-satellite.md`, puis `npm run sync` (la copie du plugin).
  - Comportement : le texte de « Le contrat change », mot pour mot ou mieux dit, sans changer le sens. Le fichier
    reste à 150 lignes au plus.
  - Exclu : toute autre retouche du contrat.
  - Preuve : `npm run check` et `npm run sync:check` verts.
- [x] **D2. Les fiches de flux.** Agent ordinaire, après l'exécution.
  - Fichiers : `docs/flux/06-nuit-et-lettre.md` (S6.3, S6.4, S6.5, S6.7, S6.10, S6.11, S6.13, S6.17),
    `docs/flux/07-bibliotheque.md` (S7.1).
  - Comportement : chaque « Écart avec les décisions » tenu par ce chantier devient « tenu par #239 », avec ce que le
    code fait désormais, en une ligne. Le reste de la fiche ne change pas.
  - Exclu : relever d'autres scénarios.
- [x] **D3. La feuille de route.** `docs/plans/2026-11-07-feuille-de-route-mvp.md`, § 3 : #239 fait, ce qui reste
  avant le rodage (#247).
- [x] **D4. Le plan coché**, ses preuves et ce que l'exécution a trouvé, à la fin.

### Lun'Anima

Sept tâches, dans l'issue privée. En bref :

- **C1. L'envoi dit vrai** (critères 5, 12) : la réponse lue, les tranches gardées et non renvoyées, « Confié à »
  selon la règle de #238, l'étape d'un lot retenu.
- **C2. Les jours de la nuit gardés** (critère 3) : chaque passage garde ses jours et leur état.
- **C3. Les faits de la lettre** (critères 3, 4, 6, 7, 8, 9) : les comptes séparés, « cette nuit », les lectures de
  `brain.lot`, `mail.list` et `stats.today` à l'heure de la lettre, lancées ensemble sous un seul délai ; les champs
  nouveaux de Lun'Acedia seulement chez un poste 1.7 ; le réglage des étiquettes et son champ à l'Atelier.
- **C4. La lettre écrite par le modèle** (critères 1, 2) : l'appel, le contrôle des nombres, le repli, les réserves
  cumulées, les notes, et la mesure du taux de repli contre le vrai modèle.
- **C5. Le Bureau** (critères 10, 11) : la phrase du jour, la ligne de la nuit.
- **C6. Les mots** (critère 12) : le titre de l'événement.
- **C7. La preuve de bout en bout**, et la relecture.

Les sept sont faites et relues (Lun-Ecosystem/lun-anima#180), la mesure de C4 comprise.

### lun-acedia

- [x] **A1. Les non lus d'une étiquette, les mails rangés seuls d'une période, la 1.7.** Agent ordinaire, tests par
  `lun:testeur`.
  - Fichiers : `server/src/contract/catalog.ts`, `server/src/triage/journal.ts`, `server/src/identity.ts`, leurs tests.
  - Comportement :
    - `mail.list` accepte `unread?: boolean`. Vrai : seuls les mails non lus de la vue ou de l'étiquette, du cache,
      par `listMail(…, { unread: true })` (`server/src/gmail/read.ts:157`). Absent ou faux : inchangé. Le contrôle
      d'une étiquette inconnue (`catalog.ts:362-363`) vaut aussi avec `unread`.
    - `stats.today` accepte `since` et `until` (ISO 8601, ensemble ou pas du tout ; `since` avant `until`, sinon
      `400`). Avec eux, les comptes portent sur `[since, until[` ; sans eux, le jour calendaire, comme aujourd'hui.
      `todayStats` prend la période en paramètre ; l'écran garde son appel actuel.
    - `CONTRACT = '1.7'`.
  - Tests : `unread: true` sur une étiquette rend ses seuls non lus, hors corbeille ; sur `inbox` aussi ; un mail lu
    de l'étiquette n'y est pas ; sans `unread`, la page d'avant ; une étiquette inconnue : `400`. `stats.today` sur
    une période : une ligne `rule` et une `ai` dedans comptent, une ligne annulée et une ligne hors période non, un
    geste de CrOliX ne compte pas dans `autoFiled` ; `since` seul : `400` ; `since` après `until` : `400` ; sans
    période : le jour en cours. `health` dit `1.7`.
  - Exclu : le masquage de l'objet par Lun'Acedia (le core masque) ; un filtre par étiquette dans `day.digest` ;
    toute retouche de l'écran.
  - Preuve : `npm test` vert, sortie dans la PR.

### lun-avaritia

- [x] **V1. Garder ce qui est écarté, servir le bilan d'un lot, déclarer la 1.7.** Agent ordinaire, tests par
  `lun:testeur`.
  - Fichiers : `server/src/db.ts`, `server/src/brain/process.ts`, `server/src/brain/ingest.ts`,
    `server/src/contract/catalog.ts`, `server/src/identity.ts`, leurs tests.
  - Comportement :
    - Une migration en fin de liste : la raison d'écart sur chaque observation (vide tant qu'elle n'est pas écartée),
      la liste des questions écartées sur chaque lot (vide par défaut).
    - `processLot` rend, pour un lot traité (`done`), les observations écartées (index et raison `hors-sujet` ou
      `sans-fait`) et les questions écartées (raison `deja-posee` ou `au-dela`, et le texte de leur raison). Le
      calcul suit le code existant : les index absents des groupes après le tri ; ceux d'un groupe dont aucun fait
      ne cite l'index, groupe sans fiche compris ; le filtre de `process.ts:372-375`, coupé en ses deux raisons.
    - `runLot` écrit ces traces avec l'état du lot (`ingest.ts:110`). Un lot `held` ou `failed` n'écarte rien :
      son motif suffit. Une note ou un dépôt, sans lot, n'écrit aucune trace.
    - `brain.lot { lot }`, action de lecture : la forme de « Le bilan du lot ». Les fiches et les questions sont les
      brouillons du lot (`drafts.lot`). Un lot inconnu : `400`, « Lot inconnu ».
    - `CONTRACT = '1.7'`.
  - Tests : un lot dont le tri laisse une observation hors groupe : `hors-sujet` ; un groupe sans fiche écrite et une
    observation sans fait : `sans-fait` ; une question déjà posée : `deja-posee` ; six questions neuves : une
    `au-dela` ; une observation citée par un fait n'est pas écartée. `brain.lot` sur un lot `done`, `held` (motif
    `cost-cap`), `failed` (motif), `queued` ; un lot inconnu : `400`. La migration sur une base d'avant : les lots
    gardés, la trace vide. `health` dit `1.7`.
  - Cas limites : un lot rejoué après un arrêt (`running` remis en file) n'écrit pas deux fois sa trace ; une
    observation écartée d'un lot dont le traitement finit en `failed` au second essai n'a pas de raison d'écart.
  - Exclu : une raison écrite par le modèle ; un événement poussé à la fin d'un lot ; le plafond de la file
    (lun-avaritia#53) ; le plafond de coût (lun-avaritia#52) ; l'écran.
  - Preuve : `npm test` vert, sortie dans la PR.

## Chaque critère et sa preuve

Les tests du core sont nommés dans l'issue privée.

1. Tests du core : une lettre écrite par un faux modèle à partir de faits connus, trois paragraphes dans l'ordre.
   Avant la fusion : le taux de repli mesuré contre le vrai modèle, un sur dix au plus, chiffre dans la PR du core.
2. Tests du core : sans fournisseur, au plafond, sur une erreur, sur deux réponses invalides, sur un nombre absent
   des faits : la lettre du code, et la réserve « lettre écrite sans le modèle ».
3. Tests du core : une nuit à deux jours faits, une nuit à un jour en attente, une nuit sans jour.
4. Tests de V1 ; test du core : la lettre lit `brain.lot` chez un faux poste 1.7, pas chez un poste 1.6.
5. Tests du core : un `held`, un `200` avec `ok: false`, une seconde tranche en échec, une tranche déjà reçue non
   renvoyée.
6. Tests de A1 ; tests du core : une étiquette réglée, une inconnue, un poste 1.6.
7. Tests de A1 ; test du core : le nombre est dans les faits, aucun objet de mail rangé seul.
8. Test du core : des cartes `normal`, `low` et des échéances, comptées à part ; une pile compte pour une.
9. Test du core : une urgence à 21 h et une à 23 h la veille, un rappel à 2 h : seule celle de 23 h compte.
10. Tests du core et de l'écran : la phrase servie, puis affichée. Les captures du Bureau, au bureau et à 390 px,
    d'abord en local sur une base de recette amorcée, dans Chrome ; **à la recette sur l'instance** seulement si cela
    ne donne rien, et la PR le dit. Le critère se lit « la phrase du jour » : le contexte du jour, écrit lui aussi le
    matin, est une note de travail relue par la conversation, pas un texte pour CrOliX.
11. Test du core : après la nuit, quatre lignes au Journal du jour ; celle de la nuit reste dans « Ce que j'ai fait ».
12. Tests du core : le titre de l'événement ; une délégation de nuit sans tranche reçue n'a pas « Confié à ».

**Sur l'instance, après déploiement (CrOliX)** : lire la lettre du premier matin ; régler une étiquette et laisser un
mail non lu ; lire au Journal le coût de la lettre et l'entrée de la délégation de nuit. Ce que rien ne prouve en
local : le vrai modèle qui respecte la forme et les nombres, et son coût réel.

## Ce que ce plan laisse ouvert pour #247

« La nuit nourrit la bibliothèque depuis la journée complète » changera ce que la nuit envoie, pas la façon de le
suivre. Pour que le bilan reste juste :

- `brain.lot` compte par observation et par lot, sans rien supposer de la source : une observation venue d'un mail
  rangé ou d'un rendez-vous s'y lira comme une observation venue de la conversation ;
- les raisons d'écart sont celles du traitement, pas de la source ;
- la lettre lit les lots par les numéros gardés pour chaque jour, quel qu'en soit le contenu, et ne dit pas « tirées
  de la conversation » ;
- les tranches restent stables à la reprise tant que le contenu d'un jour est gardé tel qu'il a été trié : #247 doit
  garder cette propriété, ou dire comment les tranches se reconnaissent.

## Hors périmètre

- La raison d'un écart écrite par le modèle de tri ; un événement poussé à la fin d'un lot.
- Le retraitement des mails par la nuit (F2 l'exclut).
- La pastille et le rattrapage d'une information « à prévenir » (F4) : #240.
- Dire la lettre à voix haute : Lun'Luxuria ne la lit pas aujourd'hui, rien ne le demande ici.
- La ligne « Veille de la nuit » du Journal et l'état de la nuit à l'Atelier : inchangés ; une nuit incomplète se dit
  incomplète dans la lettre.
- Un délai sur les appels de la nuit aux postes (S6.20). Seules les lectures de la lettre reçoivent un délai.
- Le plafond de la file et le plafond de coût de Lun'Avaritia (lun-avaritia#53, #52).
- Ce que la nuit envoie : #247.

## Limites

- Le contrôle des nombres ne voit pas un nombre écrit en toutes lettres.
- Les non lus sont ceux du cache de Lun'Acedia, cinquante au plus par étiquette.
- Un lot encore en traitement à 7 h 30 se dit « en cours » ; sa fin n'est notée que par une relance ou par la fin
  d'une nuit tardive : aucun événement ne la pousse (F3).
- Un poste muet à l'heure de la lettre : le délai commun passé, la lettre s'écrit sans lui et le dit.
- Le compte des non lus d'une étiquette s'arrête à 50 : au-delà, la lettre dit « 50 ou plus ».
- Une lettre écrite avant le déploiement garde ses anciens faits.

## La contestation, le 28/11

`lun:plan-challenger` a relu le plan contre le code des trois dépôts. Treize objections : douze retenues, une réfutée.

1. **Bloquante.** Le contrôle des nombres ferait tomber la lettre au repli presque chaque jour (totaux, bornes de
   fenêtre), un budget de 800 jetons coupe un modèle qui raisonne, et rien ne le mesure avant la prod. **Retenue** :
   totaux et fenêtres dans les faits, tout nombre du texte des faits accepté, budget qui compte le raisonnement, taux
   de repli mesuré avant la fusion (réponse 4).
2. La fenêtre de « cette nuit » changeait aussi le point du matin donné au contexte du jour. **Retenue** : seul le
   compte de la lettre change.
3. Les comptes changeaient de forme (retour arrière cassé), et les faits gardés recopiaient objets de mails et textes
   écartés dans chaque note. **Retenue** : la forme du compte ne change pas, seuls des comptes sont gardés.
4. Plus simple chez Lun'Acedia : compter depuis `journal.list` et chercher par `mail.search`, sans rien y changer.
   **Réfutée** : le core écrirait la syntaxe de recherche de Gmail et recompterait le journal de tri à la place du
   poste, contre le contrat (le core ne refait pas ce que fait un satellite). A1 reste ; ses deux réserves sont
   reprises (« 50 ou plus », le sens de « traités seuls »).
5. Le texte du contrat était faux pour `brain.lot` : un poste ancien répond `404`, il n'ignore rien. **Retenue** :
   phrase corrigée ; `404` et `ok: false` valent « bilan non lisible ».
6. La réserve du passage ne tient qu'une valeur. **Retenue** : les réserves se cumulent.
7. Une pile comptée par carte ajoutait un périmètre ; la question sur le repli était une fausse alternative.
   **Retenue** : l'unité de la file ; le repli dit ce que les critères imposent.
8. « Confié à » d'un passage à l'autre n'était pas défini ; rien ne disait pourquoi aucune observation n'est partie
   quand l'envoi est coupé. **Retenue** : règle par passage, raison gardée pour la lettre.
9. Les lectures de 7 h 30 s'enchaînaient, 8 s chacune. **Retenue** : ensemble, sous un seul délai.
10. Le motif d'un lot sortait en code brut. **Retenue** : traduit par le core.
11. Dix textes écartés donnés au modèle, c'est plus que demandé. **Retenue en partie** : trois au plus, et les
    nombres par raison (réponse 2).
12. Le critère 10 dit « rien d'écrit le matin » ; sa preuve partait à la recette par défaut. **Retenue** : lecture
    dite, preuve locale d'abord.
13. Deux fenêtres de temps dans la même lettre. **Retenue** : chaque fait porte sa fenêtre.

Relevé par la contestation, hors chantier : chez Lun'Avaritia, un arrêt entre l'écriture des brouillons et la clôture
du lot rejoue le lot et double ses brouillons : Lun-Ecosystem/lun-avaritia#57 (`inbox`), pas une tâche d'ici.

## Les réponses de CrOliX, le 28/11

Posées une à une, après la contestation.

1. **« Cette nuit »** : de 22 h la veille à l'heure de la lettre.
2. **Ce qui est écarté** : la lettre en cite trois textes au plus, avec le nombre par raison. C'est le seul endroit
   où ces textes lui sont montrés.
3. **La longueur** : 240 signes au plus par paragraphe, 720 en tout : la lettre tient sur un écran de téléphone.
4. **Le taux de repli** : mesuré contre le vrai modèle sur dix jeux de faits avant la fusion ; un repli sur dix au
   plus.

**Tranché sans question, à corriger à la lecture si besoin** :

- Les étiquettes surveillées : aucune par défaut (« rien en dur »).
- Le pourquoi d'un écart : le motif posé par le code, sans appel de modèle ni coût.
- Un envoi parti en partie garde « Confié à » avec son échec (règle de #238 : la demande est partie).
- Un lot retenu : l'entrée reste « Fait », avec l'étape « Retenu par <agent> : plafond du mois atteint. » ; les
  observations sont reçues et gardées, la lettre dit le lot retenu.
- Les comptes de la lettre dans l'unité de la file : une pile compte pour une.

## Ce que l'exécution a trouvé, le 28/11

- **Le taux de repli, mesuré contre le vrai modèle** (Claude Haiku 5.5, celui du rodage, dix jeux de faits
  inventés, trois tours) : 1 sur 10, puis 0 sur 10, puis 0 sur 10 sans aucun refus. Dix lettres coûtent 0,004 USD.
  Le seuil de la réponse 4 est tenu.
- **Ce que la mesure a changé.** Au premier tour, le repli tombait sur le cas qui a le plus à dire (un lot traité,
  ses fiches et ses écarts : plus de 240 signes, deux fois), et trois lettres lisaient mal les faits : « couvert »
  pris pour la météo, un lot en cours dit traité, « fini depuis 5 h ». Les faits donnés au modèle disent maintenant
  « journées relues », ne donnent le résultat d'un lot qu'une fois traité, et la consigne vise 200 signes ; un refus
  pour longueur dit la longueur mesurée.
- **À 240 signes, la lettre cite rarement ce qui est écarté** (réponses 2 et 3) : elle donne le nombre par raison
  et, quand la place reste, les titres des fiches. Les trois textes écartés tiennent rarement à côté.
- **Une nuit relancée le même jour** ne couvre aucun jour : la lettre disait « Nuit sans jour à couvrir » et perdait
  le lot du premier passage. Trouvé par la preuve de bout en bout, corrigé : la lettre lit tous les passages de nuit
  depuis 5 h, le dernier état de chaque jour.
- **Une erreur de la base du core** pendant l'envoi était dite comme un échec du poste, et la tranche comptée sans
  être gardée. Trouvé à la relecture, corrigé.
- **Les faits gardés avec la lettre** ne portent plus le point du matin ni la liste des alertes : ils portaient des
  titres. Seuls des comptes restent, et le nom des étiquettes réglées.
- **Un motif d'échec en texte libre** venu de Lun'Avaritia n'est pas repris : la lettre dit « échec du traitement ».
- **Une étiquette inconnue** n'est repérée que si la liste des étiquettes se lit ; sinon elle est dite « non
  lisible ».
- **Les lots dits par la lettre** sont ceux des jours couverts, y compris une tranche partie à un passage précédent
  pour ce jour : la fenêtre « le passage de nuit depuis 5 h » est alors un peu large.
- **Le contrôle des nombres** compare des entiers, contre tous les nombres des faits : le jour, l'heure et les
  bornes des fenêtres y sont toujours, donc « 22 urgences » passerait un jour où 22 n'est qu'une borne. Limite
  connue du plan, plus large que prévu ; à resserrer par bloc après la mesure (issue `inbox` du core).
- **Les captures du Bureau** (critère 10) ne se font pas en local : la base de recette n'a ni lettre ni phrase du
  jour. Elles se font à la recette sur l'instance.
- **Hors chantier, en `inbox`** : Lun-Ecosystem/lun-avaritia#57 et #59 (un lot rejoué, une réponse d'envoi perdue),
  Lun-Ecosystem/lun-acedia#131 et #132 (un cache incomplet lu « aucun non lu », la vue d'une étiquette garde les
  indésirables).

**Reste à CrOliX, sur l'instance** : déployer les deux satellites puis le core, avec une copie des bases ; régler une
étiquette surveillée à l'Atelier et laisser un mail non lu ; lire la lettre du premier matin ; voir le Bureau au
bureau et au téléphone ; lire au Journal le coût de la lettre et l'entrée de la délégation de nuit.
