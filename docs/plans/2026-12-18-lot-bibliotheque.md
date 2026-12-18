# Le lot « la bibliothèque ne double pas et ne barre pas à tort ». Plan

> **Issues :** lun-avaritia#57 (un lot rejoué double ses brouillons), lun-avaritia#59 (`brain.ingest` reçu deux fois),
> lun-avaritia#75 (la nuit remplace un fait daté par un fait d'un autre jour). Chapeau : Lun-Ecosystem/lun-docs#320.
> Aucune ligne de ce plan ne dit quoi que ce soit du core : son détail va en commentaire d'issue privée.
> **Source :** la décision de CrOliX du 18/12 (« oui on fait comme ça »), prise pendant que le lot de correctifs du
> desktop se code : cette file avance le MVP à côté, elle ne l'attend pas.
>
> **Cadre :** la bibliothèque tourne chaque nuit sur ses vraies données (0.5.0, promesse 2 de `vision.md`), échéance
> du VIP au 31/12/2026. Ce lot partirait dans la version d'après le 21/12, avec l'autre. **Aucune version, aucun
> déploiement dans ce plan.** Toute preuve se fait en local ; une seule mesure est payante, annoncée avant (A3).
>
> **Ce lot ne fait rien de la refonte de l'étape 6 de l'axe assistant**
> ([la spec](../specs/2026-12-01-axe-assistant.md)). Le 04/12, #57 et #59 y avaient été rangées, et l'étape 6 est
> reportée après le VIP (17/12). La décision du 18/12 les en tire pour **leur seul remède contre les doublons**.
>
> **Niveau :** `niveau:standard`. **PR :** une en brouillon par dépôt touché, à ouvrir à l'exécution : lun-docs (ce
> plan et une ligne de flux) et lun-avaritia. **Pas de PR du core** : aucun contrat ne change. **État :** contesté
> le 18/12 (neuf objections, dont trois bloquantes sur #75, intégrées : « Ce que la contestation a changé ») ;
> validé par CrOliX le 18/12, avec les trois recommandations de « Décisions qui reviennent à CrOliX ».

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-avaritia (privé) | `fix/lot-bibliotheque` | #57, #59, #75 | `niveau:standard` |
| lun-docs (public) | `docs/lot-bibliotheque` | ce plan | `niveau:trivial` |

**But.** Trois phrases : un lot arrêté puis repris ne propose qu'une fois ; une nuit reçue deux fois ne s'écrit
qu'une fois ; la consigne ne pousse plus à remplacer un fait parce que sa date diffère.

## Critères de fin

Figés par CrOliX le 18/12, reformulés.

1. Un lot arrêté entre l'écriture de ses brouillons et son passage à l'état final, puis repris, ne laisse qu'un jeu de
   brouillons, et son bilan (`brain.lot`) ne compte pas une même question comme posée et comme écartée. Prouvé par un
   test qui reproduit l'arrêt. Il échoue aujourd'hui : c'est aussi la première preuve que le défaut existe, il n'a
   jamais été rejoué.
2. Les mêmes observations reçues deux fois (réponse perdue en route) ne font ni second lot ni fiches proposées en
   double. Prouvé par un test.
3. La consigne du lot ne donne plus « une date qui change » pour un cas de remplacement : deux événements de jours
   différents n'y sont plus désignés comme l'un à la place de l'autre. Prouvé par le test de la consigne, puis
   **mesuré** contre le vrai modèle sur une scène inventée (un événement daté sur une fiche, le même genre
   d'événement cinq jours plus tard) : part des tirages qui remplacent, avant et après, 20 tirages chacun. **Ce que
   le critère ne promet pas :** que le modèle ne remplace plus jamais à tort. La carte « Fait remplacé », qui montre
   l'ancien et le nouveau et ne se valide plus en lot (lun-avaritia#73), reste le garde-fou.
4. Tests d'abord, vus rouges. Barrières vertes. Le seul appel payant est la mesure du critère 3, chiffrée et annoncée
   à CrOliX avant d'être lancée.

## Ce que le code fait aujourd'hui

Relu sur `main` de lun-avaritia le 18/12 (dernier commit relu : 17/12, `316fd5b`), graphe d'abord, puis les fichiers.

### #57 : le rejeu d'un lot

- **Deux écritures, deux transactions.** `processLot` écrit les brouillons et les questions du lot dans une
  transaction (`server/src/brain/process.ts:419-426`). Puis `runLot` passe le lot à `done`, écrit la trace de ce qui
  est écarté, dans une seconde transaction (`server/src/brain/ingest.ts:110-129`), et la ligne du dernier
  traitement après elle (`ingest.ts:131-143`).
- **Le rejeu.** À chaque passe, tout lot `running` que ce processus ne traite pas (`ingest.ts:51`, `61`) est remis
  `queued` (`ingest.ts:63-65`) et rejoué en entier :
  nouveaux appels au modèle, nouveaux brouillons. **Rien ne retire ceux du premier passage** : `addDraft`
  (`server/src/brain/drafts.ts:126-138`) n'a aucune garde, et une fiche nouvelle déjà proposée n'est pas une fiche
  existante pour le tri (`groupsOf`, `process.ts:454`).
- **Le second effet, confirmé.** `askedBefore` (`process.ts:513-518`) lit tous les brouillons de question, ceux du
  lot lui-même compris. Au rejeu, les questions du premier passage sont « déjà posées » : `brain.lot` les liste comme
  posées (`ingest.ts:177`) et comme écartées `deja-posee` (`process.ts:411-414`).
- **L'arrêt est-il possible ?** Oui, mais la fenêtre est étroite. Le code entre les deux transactions est synchrone,
  sans appel au modèle : un arrêt du processus y tombe rarement. Plus plausible : la seconde transaction échoue (base
  occupée au-delà des 5 s du `busy_timeout`, `server/src/db.ts:160`), `runLot` laisse alors le lot `running`, et la
  passe horaire le rejoue. **Rien n'a jamais rejoué ce cas** : le test existant « overwrites the trace when a lot is
  replayed after a stop » (`ingest.test.ts:399`) rejoue après des brouillons écrits, mais ne les compte pas. On peut
  donc penser qu'il double déjà les fiches, sans que personne l'ait vu : **déduit du code, non exécuté**.
- **Ce qui ne rejoue pas.** Un lot `failed` n'est jamais remis en file (aucun chemin dans le code). Un lot retenu
  (`held`) n'a rien écrit : son rejeu est sain. Une note et un dépôt (sans lot) n'ont pas de rejeu.

### #59 : `brain.ingest` reçu deux fois

- **La route.** `brain.ingest` valide le corps, puis `ingestLot` crée un lot et une ligne par observation dans une
  transaction (`server/src/brain/ingest.ts:32-51`), répond `{ lot, accepted, status }`
  (`server/src/contract/catalog.ts:22-25`). Rien ne compare au lot précédent : un second envoi identique fait un second
  lot, donc, une fois traité, un second jeu de brouillons.
- **Le schéma est strict** (`z.strictObject`, `ingest.ts:11-30`) : un champ de plus est refusé en 400. Une clé fournie
  par l'appelant ne passerait donc pas chez une bibliothèque plus ancienne.
- **Ce que le contrat public dit de l'appelant** (récit des flux, `docs/flux/06-nuit-et-lettre.md`, scène S6.3) : le
  core envoie par tranches de 40, ne note une tranche que si la réponse est lue, et **renvoie la même tranche, dans le
  même ordre, à son passage suivant** quand la réponse manque. Il ne lit de la réponse que le numéro du lot, le
  nombre reçu et `held`. C'est le cas du critère 2.
- **Ce que chaque observation porte** : `text`, `source.origin`, `source.ref`, `source.at` (la date de la source, pas
  celle de l'envoi). Une tranche identique d'un autre jour est donc, en pratique, impossible : il faudrait les mêmes
  textes, les mêmes références et les mêmes instants.

### #75 : qui décide qu'un fait en remplace un autre

- **Trois endroits, un seul décideur : le modèle.**
  1. **La consigne** (`server/src/brain/prompt.ts:27-28`). Ligne 28 : un fait nouveau qui en remplace un actif « (une
     date, un poste, un contact qui change) » donne l'id de l'ancien dans `replaces`. Ligne 27 : quand une chose datée
     est faite, son fait remplace le fait daté, « avec la date où elle a été faite ». **Rien n'interdit qu'une autre
     date remplace une date**, et ligne 28 donne « une date qui change » pour exemple. « Une panne le jour J » et « une
     panne cinq jours plus tard » sont, pour le modèle, « le même genre de fait, une date qui change ».
  2. **La lecture de sa réponse** (`agentSchema`, `process.ts:197-198`) : elle vérifie seulement que le fait remplacé
     est actif sur la fiche et pas déjà remplacé. **Aucune comparaison de texte, aucune date.**
  3. **L'écriture du brouillon** (`process.ts:385-393`) : `replaces` est recopié tel quel. Une date n'a pas de champ
     (`due` n'est plus écrit, `drafts.ts:49-50`) : elle vit dans le texte du fait.
- **À la validation**, l'ancien fait est barré (jamais effacé), `drafts.ts:202-209`. Depuis lun-avaritia#73, la carte
  qui remplace ne se valide plus en lot. Le défaut reste : la carte propose à tort, et CrOliX doit le voir.
- **Les faits qui changent portent souvent une date** : la consigne fait écrire les dates en absolu (ligne 25), et
  « un poste, un contact qui change » se dit volontiers « depuis le 1er décembre ». Un garde qui comparerait des dates
  prendrait ce cas, le plus courant, pour deux événements.

## Ce qui est tranché ici

1. **#57 : une seule transaction, qui supprime la fenêtre au lieu de la réparer.** Les brouillons, l'état final du
   lot et sa trace s'écrivent ensemble : un arrêt, ou une base occupée, ne laisse rien, et le rejeu repart d'un lot
   sans brouillon. Le second effet (une question à la fois posée et écartée) disparaît avec la cause.
   **L'autre voie, écartée : retirer au rejeu les brouillons en attente du lot** (premier jet de ce plan). Un
   brouillon déjà tranché du premier passage serait reproposé ; une carte déjà vue du core changerait de numéro ; un
   refus tout juste annulé, revenu en attente, serait supprimé. Trois effets de bord pour réparer ce qu'une
   transaction évite. `processLot` a trois appelants (le lot du core, la note et le dépôt, l'outil de mesure) ; seul
   le premier porte un lot.
   **Le test d'abord dit si le défaut existe** : il n'a jamais été rejoué. S'il est vert sans code, #57 se ferme avec
   ce test en garde.
2. **#59 : la bibliothèque reconnaît seule un second envoi identique, sans clé et sans toucher au core ni au contrat.**
   À la réception, dans la transaction qui écrit le lot, elle compare la liste ordonnée des observations (`text`,
   `origin`, `ref`, `at`) à celle du **dernier lot reçu de moins de 7 jours qui n'est pas `failed`**. Identique : pas
   de lot neuf, la réponse reprend le lot déjà rangé (`held` s'il l'est, `queued` sinon : le contrat n'en connaît pas
   d'autre), et **une ligne au journal du service le dit** : un envoi reconnu n'est jamais avalé en silence. Le
   dernier lot suffit : l'appelant renvoie la même tranche tant qu'il n'a pas lu la réponse, il n'en envoie pas
   d'autre entre-temps. **Pas de migration** : la comparaison relit des lignes déjà là.
   **L'autre voie, écartée : une clé fournie par l'appelant.** Plus explicite, mais elle change le contrat (champ
   neuf, numéro, `standards/contrat-satellite.md` déjà à ses 150 lignes), exige deux PR de code et un ordre de
   déploiement (le schéma strict refuse la clé d'un core neuf face à une bibliothèque ancienne). **Si CrOliX la
   préfère, c'est son choix : le plan change.**
   *Les cas comparés :* deux nuits identiques par hasard demanderaient les mêmes textes, références et instants de
   source ; un lot `failed` est exclu, son renvoi fait un lot neuf ; `ingestLot` n'a qu'un appelant, la route du
   contrat : les notes, les dépôts et l'import par type ne passent pas par là.
3. **#75 : retirer la phrase qui pousse, ne rien deviner.** La consigne ligne 28 perd « une date, » : restent « un
   poste, un contact qui change ». Aucune règle ajoutée, aucun code qui lit des dates. C'est la voie qui a tenu deux
   fois sous ce modèle : retirer la phrase fausse. La ligne 27 (une chose datée, une fois faite, remplace son fait)
   ne change pas : ce n'est pas le cas vu le 17/12.
   **L'autre voie, écartée : un garde de dates dans le code** (premier jet de ce plan). Il aurait pris « chez X depuis
   le 3 novembre » remplacé par « chez Y depuis le 1er décembre » pour deux événements : deux faits contradictoires
   actifs, et la carte de remplacement disparue. Il aurait demandé un module qui lit des dates en français libre,
   muet à chaque forme non prévue, pour un cas vu une fois.
   *Le prix, dit :* un rendez-vous déplacé peut désormais donner un fait ajouté plutôt qu'un remplacement ; l'ancien
   reste, à barrer à la main.
4. **Migration : aucune. Contrat : aucun changement.** Le core n'est pas touché.

## Ce que la contestation a changé

1. Le garde de dates aurait cassé le cas central du remplacement, un poste ou un contact qui change « depuis telle
   date » (bloquant).
2. Son test n'aurait prouvé que ses propres formats, pas ce que le modèle écrit (bloquant).
3. Un module de dates en français libre est trop gros pour un cas vu une fois (bloquant) : remplacé par le retrait
   d'un mot de la consigne, et une mesure.
4. #57 : retirer les brouillons en attente repropose ce qui est déjà tranché et change des numéros de carte : la
   transaction unique est retenue.
5. La transaction unique est moins grosse qu'écrit : `processLot` ouvre déjà la sienne.
6. #59 : `ingestLot` n'a qu'un appelant ; le dernier lot suffit ; un envoi reconnu laisse une ligne au journal.
7. Rien d'existant n'est masqué par ces remèdes.
8. Trois affirmations corrigées (le statut d'un brouillon tranché, ce qui protège un lot en cours, une écriture hors
   transaction sans lien avec le lot).
9. Rien ne fait glisser la version : ni migration, ni contrat.

## Hors du lot

- **Ce qui existe déjà sur l'instance** : des fiches proposées en double, des faits barrés à tort. **Aucun rattrapage
  de données sans décision de CrOliX** : ce lot ne les cherche ni ne les retire.
- La refonte de l'étape 6, la version et son déploiement, la montée de Hono.
- Un champ de date structuré sur les faits ; un garde de dates.
- La ligne du dernier traitement écrite hors transaction : sans lien avec les trois défauts.

## Les tâches

Tests d'abord (`lun:testeur`), vus rouges ; puis le code ; relecture (`lun:reviewer`) après chaque tâche. Les agents
tournent sous Sonnet. Un seul worktree de lun-avaritia : #59 touche `ingest.ts`, #57 `ingest.ts` et `process.ts`,
#75 `prompt.ts` ; les codes se font **l'un après l'autre**, dans l'ordre B1, B2, B3.

### A. Les tests, avant tout code (lun-avaritia)

- [x] **A1. #57 : l'arrêt.** Fichier neuf. Un lot dont le traitement écrit une fiche et une question, puis dont
  l'écriture de l'état final échoue (ou qui est laissé `running` sans processus, comme `ingest.test.ts:410`), puis la
  passe suivante : **un seul jeu de brouillons**, et `brain.lot` ne liste aucune question à la fois posée et écartée.
  Gardes : une note et un dépôt écrivent comme avant ; une question posée par un autre lot revient `deja-posee`. **Si
  le test est vert sans code, le dire et s'arrêter là pour #57.**
- [x] **A2. #59 : le second envoi.** Fichier neuf. Rouges : deux appels identiques à `brain.ingest` rendent le même
  numéro de lot ; une seule ligne dans `lots`, pas d'observation en double ; une ligne au journal du service ; après
  le traitement, un seul jeu de brouillons. Gardes : un envoi qui diffère d'une référence, d'un texte, de l'ordre ou
  d'un instant fait un lot neuf ; identique à un lot `failed`, un lot neuf ; un lot de plus de 7 jours ne compte pas ;
  une tranche retenue (`held`) rend `held` ; deux tranches différentes puis le renvoi de la seconde : le même lot.
- [x] **A3. #75 : la consigne, puis la mesure.** Test de la consigne (`prompt.test.ts`) : la ligne 28 ne dit plus
  « une date ». Puis la mesure, **avant tout code** : une scène inventée dans l'outil de mesure du dépôt (`tri-eval`),
  une fiche qui porte un événement daté, une observation du même genre cinq jours plus tard ; 20 tirages, la part qui
  remplace. **Le coût est chiffré par le testeur et annoncé à CrOliX avant le premier appel**, plafond posé. Si la
  part « avant » est nulle, la scène ne reproduit pas le défaut : le dire, ne rien conclure.

### B. Le code (lun-avaritia), après A

- [x] **B1. #59** (*après A2*). Dans `ingestLot`, la comparaison au dernier lot et la ligne au journal. Ni le schéma,
  ni la route, ni le contrat.
- [x] **B2. #57** (*après A1, s'il est rouge*). Les brouillons, l'état final et la trace du lot dans une seule
  transaction. Les deux autres appelants de `processLot` se comportent comme avant.
- [x] **B3. #75** (*après A3*). Le mot retiré de la consigne. Puis les 20 tirages « après », même scène, même plafond.
  Si la part ne baisse pas nettement, le dire dans la PR et laisser #75 ouverte : pas de garde de dates dans ce lot.
- [x] **B4.** Barrières vertes, suite entière lancée une fois par la session, chiffres de la mesure dans la PR.

### C. lun-docs

- [x] **C1.** `docs/flux/06-nuit-et-lettre.md`, scène S6.3 : une phrase dit qu'un second envoi identique rend le lot
  déjà rangé. `npm run check`.
- [x] **C2.** « La suite » : une ligne du lot, après la fusion de l'autre PR qui la modifie.
- [x] **C3.** Cocher ce plan ; une PR lun-avaritia en brouillon. CrOliX fusionne ; aucune version ici.

## Ce que l'exécution a rendu (18/12)

**PR :** lun-avaritia#79 (le code), Lun-Ecosystem/lun-docs#321 (ce plan et la ligne de flux).

- **#57 : le défaut existait.** Rejoué par un test, un lot repris laissait 5 brouillons au lieu de 3. Une seule
  transaction ; tout échec de cette écriture laisse le lot en cours, repris au passage suivant.
- **#59 :** le second envoi identique rend le lot déjà rangé ; la réponse reste dans le contrat (`queued`, `held`).
- **#75, mesuré** contre le vrai modèle, 20 tirages par série, deux scènes inventées, chaque relevé relu :

| Consigne | Le fait daté : rien barré | Le témoin : ancien fait remplacé |
|---|---|---|
| Avant | 0 / 20 | 20 / 20 |
| Après (les mots « une date » retirés) | 20 / 20 | 20 / 20 |

  Coût des deux séries : 0,04 $ (plafond 0,10 $).
- **La relecture a corrigé deux points :** un lot renvoyé après son traitement répondait un état hors du contrat ;
  un échec à l'écriture des brouillons faisait un lot en échec, jamais repris.
- **Hors lot, en inbox :** lun-avaritia#78 (un lot dont l'écriture échoue à chaque passage est rejoué sans fin).
- **Barrières de Lun'Avaritia :** 736 tests passés, typage, lint et format propres.

## Ce qui se ferme

| Issue | À la fusion | Reste ouvert pour |
|---|---|---|
| lun-avaritia#57 | se ferme | rien |
| lun-avaritia#59 | se ferme | la clé de l'appelant, si CrOliX la préfère |
| lun-avaritia#75 | se ferme si la mesure baisse nettement | sinon, reste ouverte avec les chiffres |

## Décisions qui reviennent à CrOliX

1. **#59 sans clé** (recommandé) ou avec une clé de l'appelant (contrat neuf, deux PR de code).
2. **#75 : le prix du mot retiré.** Un rendez-vous déplacé peut devenir un fait ajouté, l'ancien à barrer à la main.
   Recommandé : l'accepter.
3. **Aucun rattrapage** des doublons et des faits barrés déjà sur l'instance.
4. **Le coût de la mesure**, annoncé avant d'être lancé.

## Non vérifié

- **Aucune exécution** : tout ce plan est de la lecture de code.
- **#57 n'a jamais été rejoué** : A1 le prouve ou le réfute.
- **La fréquence des arrêts** entre les deux écritures : non mesurée, aucun journal de l'instance lu.
- **Ce que le modèle fait de la consigne allégée** : c'est ce que la mesure dit, sur une scène inventée, 20 tirages :
  un ordre de grandeur, pas une preuve.
- **La forme réelle des faits de l'instance** : non lue.
