# Axe assistant, première marche : écrire la boîte d'un mail, par un seul module. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#260. **Cadrage :** `docs/specs/2026-12-01-axe-assistant.md` (§ 2 le modèle,
> § 6 la bascule, § 7 l'ordre, § 9 ce qui est tranché), sur le socle
> `docs/specs/2026-11-30-cycle-de-vie-des-traitements.md` (§ 6.2 les états, § 6.3 la forme d'un fait).
> **Part du core :** Lun'Anima : 3 tâches, lun-anima#203 (privé, voir « Ce que le poste voit du core »).
>
> **PR qui livre :** Lun-Ecosystem/lun-acedia#148 (le poste) et Lun-Ecosystem/lun-anima#205 (le core), toutes deux
> en brouillon, non fusionnées. Cette PR (lun-docs#263) porte le plan.
>
> **Niveau :** `niveau:critique` (validé par CrOliX le 01/12). Un module devient l'unique écrivain d'une sorte et
> le Journal du core se calcule pour la première fois.
>
> **État :** code livré en brouillon le 01/12 (poste et core), plan mis à jour de ce qui s'est fait. **Validé par
> CrOliX le 01/12.** La preuve de bout en bout est jouée le 01/12 sauf la largeur téléphone et la délégation qui
> range (voir « Ce qui reste »). Le texte des fiches de flux décrit la marche (lun-acedia#148, lun-anima#205), pas
> encore `main`.

**But :** « ranger un mail » (placer un mail dans une boîte) est écrit par **un seul module** chez Lun'Acedia, quel
que soit le chemin : l'écran, le catalogue, la carte de l'agent, une règle, le tri automatique, la validation ou la
correction d'une proposition. Le module écrit la boîte chez Gmail et dans la copie locale, et le **fait**, qui monte au
core. Le core en tire une ligne calculée et garde l'ancien Journal pour tout le reste. Défaire depuis le core crée un
traitement neuf, relié, refusé avec sa raison si le mail a bougé. La marche prouve le modèle sur **une sorte entière**
(cadrage § 7) ; après elle, CrOliX confirme l'approche.

## Critères de fin

Tous vérifiables en local, sans serveur de production. Les commandes se lancent dans le dépôt nommé.

- [x] **Les frontières sont figées avant toute réécriture.** Les tests de caractérisation (tâches 1 et 2) sont
      commités avant le premier changement de code, verts sur `main`, et restent verts sans modification, hors
      la liste « changements voulus » de la tâche 4. Ils relèvent aussi ce que **chaque chemin émet et notifie
      aujourd'hui** (écran, catalogue, carte, règle, tri, validation, correction).
      Preuve : `npm test` dans lun-acedia et dans le core, avant et après.
- [x] **Un seul écrivain de la boîte.** Aucun fichier hors `server/src/treatments/` ne place un mail dans une boîte.
      Le test regarde les écritures réelles chez Gmail et dans la copie locale, avec une liste exacte de fichiers
      permis et la raison de chacun (tâche 5).
      Preuve : `npx vitest run server/src/treatments/one-writer.test.ts`, rouge quand on ajoute un appel à côté.
- [x] **Chaque chemin laisse un traitement et un fait**, avec sa cause : CrOliX à l'écran, au catalogue, par
      validation ou correction ; l'agent par sa carte ; une règle ; le tri. Preuve : `npx vitest run
      server/src/treatments`.
- [x] **Le fait monte avec le champ neuf `fact`, sans toucher au contrat.** Le contrat reste en 1.9 (choix 6). Un
      core d'avant ignore le champ. Preuve : le test d'émission du poste (fixture ci-dessous) et le test du core qui
      reçoit un événement sans `fact` comme avant.
- [x] **Le core calcule la ligne** : une ligne par traitement, d'état celui de son dernier fait par rang ; un fait
      rejoué ou en retard se range à son rang ; un événement d'avant donne la ligne d'avant ; jamais deux lignes
      pour un même geste (choix 7). Preuve : lun-anima#203.
- [x] **Défaire depuis le core.** L'appel du core (relais d'action, avec un champ d'enveloppe pour la cause) crée un
      traitement neuf `mail.unfile`, relié, sans délai ; un seul inverse vivant ; refus avec la raison exacte
      (choix 11) quand le mail a bougé, relu chez Gmail, sous le verrou du mail.
      Preuve : tests de la tâche 4 et du relais du core.
- [x] **Jamais deux notifications pour un même traitement ; un geste de CrOliX n'en donne aucune ; ce que chaque
      chemin notifie aujourd'hui ne change pas.** Aucune ligne nouvelle à la lettre du matin ni au téléphone.
      Preuve : tests de la tâche 1 (l'état d'avant) rejoués verts, plus un test par chemin qui compte les événements
      qui notifient.
- [ ] **Preuve locale de bout en bout** (tâche 6), en démo : ranger à l'écran un mail sans proposition ; la ligne arrive
      au
      Journal du core ; défaire depuis le core ; deux lignes reliées ; puis un mail avec proposition, par validation.
      **Joué et prouvé le 01/12, sauf deux points : la largeur téléphone et les erreurs de console au chargement,
      non vues ; la délégation qui range, non jouée (il faut un modèle réel).** Laissé vide pour cela.
- [ ] **Les barrières.** Dans chaque dépôt : `npm run lint`, `npm run typecheck`, `npm run format:check`,
      `npm test`. Dans lun-docs : `npm run check`, `npm run sync:check`.
- [x] **Les écrits.** Fiches de flux touchées (rangement d'un mail) ; la liste « ce qui reste sur l'ancien chemin » ;
      ce plan coché.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/axe-assistant` | lun-docs#260 : plan, fiches | critique |
| lun-acedia | `feat/axe-assistant` | lun-docs#260 | critique |
| lun-anima (le core, privé) | `feat/axe-assistant` | lun-anima#203 | critique |

Worktrees sous `wt/assistant/`. Une branche et une PR par dépôt, chacune partie de `main`, jamais empilées. Pas de
version, pas de déploiement. Lun'Avaritia et Lun'Luxuria ne sont pas touchés.

## Ce que le code fait aujourd'hui

Relu le 01/12 sur `main` : Lun'Acedia `3d3de31` (contrat 1.9). Le relevé de la cartographie dit ce qui existe, pas ce
qu'il faut faire : le modèle vient du cadrage.

**La boîte d'un mail est écrite par plusieurs chemins.**

- `fileMail` (`server/src/gmail/actions.ts:76-85`) range : ajoute la boîte, retire INBOX, le spam et l'ancienne boîte,
  sort de la corbeille, puis écrit la copie locale (`setStoredLabels`). Deux appelants :
  - `applyOp` (`actions.ts:104-107`), pour l'écran (`server/src/gmail/routes.ts:99-122` : `POST /api/mail/:id/file` et
    `POST /api/mail/batch`) et pour le catalogue (`server/src/contract/catalog.ts:218-222`, action `mail.file`, l.
    242-248).
  - `applyTarget` (`server/src/triage/pipeline.ts:86-107`, ligne 99), appelé par une règle (l. 231), le tri automatique
    (l. 289), `validate` (l. 468) et `correct` (l. 537). Il place aussi dans la corbeille ou le spam, puis pose des
    étiquettes ; une seule ligne de journal couvre le tout.
- **À l'écran**, « Ranger dans… » sur un mail dont une proposition attend n'appelle pas `/file` : il appelle
  `validate` ou `correct` (`views/src/lib/mail/Mailbox.svelte:311-320`).
- **La carte de l'agent** : `handle` crée la carte (`server/src/pina/agent.ts`, boucle `loop`) ; `runCard`
  (l. 105-132) lance la même action du catalogue, sans cause, puis `markPina` (`triage/journal.ts:65`) réécrit
  l'origine de la ligne de journal. L'inverse d'une carte est `journal.undo` quand la réponse porte `journalId`
  (`pina/inverse.ts:56`).
- **Les effets de métier** d'un rangement à la main (`onManualFile`, `pipeline.ts:553-566`) : l'exemple appris, la
  proposition réglée, et `mail.changed` en `log` (l. 561) quand elle attendait.
- **Défaire** : `undo` (`triage/journal.ts:144-182`) relit les étiquettes chez Gmail (`fetchMetadata`), refuse si les
  étiquettes stables ont changé (`stable`, l. 37-41 : sans UNREAD, IMPORTANT, CATEGORY_*), les remet, restaure
  l'exemple, la proposition et la règle créée, puis marque `undone_at`. Sans délai. Servi par `triage/routes.ts:88` et
  l'action `journal.undo` (`catalog.ts:521-524`). La carte garde son inverse sauf si l'erreur est exactement
  « Action déjà annulée » (`pina/agent.ts`, `ALREADY_UNDONE`, `undoCard`).
- **Le verrou** `oneAtATime` (`pipeline.ts:436-447`) ne couvre que validation, correction et refus. `guard`
  (`gmail/routes.ts:202-210`) ne traduit pas `ConflictError` : elle devient une erreur 500.
- **Écritures de la copie locale** : `setStoredLabels` (`gmail/store.ts:95`) et `upsertMessage` (l. 68). Appelants hors
  tests : `gmail/actions.ts`, `gmail/sync.ts`, `gmail/read.ts`, `triage/journal.ts`, `triage/pipeline.ts:484`,
  `contract/catalog.ts:426`.
- **L'action `tags`** du catalogue (`catalog.ts:263-269`) et l'opération d'écran acceptent n'importe quel identifiant
  d'étiquette, une boîte comprise : une boîte peut s'écrire à côté.
- **Le mode démo** (`server/src/demo/demo.ts`) écrit à côté : une carte `mail.file` « faite » semée sans traitement
  (l. 398-403), un lot puis `markPina` (l. 615-620).
- **Événements d'aujourd'hui** : l'écran et le catalogue n'en émettent aucun pour un rangement (sauf `mail.changed`
  quand une proposition attendait) ; la carte émet `card.changed` en `log` ; la règle et le tri émettent `mail.triaged`.
  La caractérisation (tâche 1) les relève avec leur importance.
- **Le contrat** : `server/src/identity.ts:2` déclare `'1.9'`. `emitEvent` (`contract/events.ts:43-50`) n'écrit que
  `type, importance, at, title, data, link, lines`. `toEvent` masque titre et lignes des événements `mail.*`. Les
  migrations sont une liste de textes SQL (`server/src/db.ts`).

## Ce que le poste voit du core

Le détail des tâches du core est dans lun-anima#203. Ce que le poste en attend, par le comportement :

- Il reçoit les événements du poste ; un champ inconnu est ignoré ; un événement neuf passe par la porte d'attention
  et laisse une trace, un événement `log` n'entre simplement pas au Journal.
- Un fait de poste est gardé avec l'événement reçu, une fois. La ligne du Journal d'un traitement se calcule à la
  lecture, groupée par traitement et triée par rang. Aucune ligne « Reçu. » n'est écrite pour un fait.
- La porte d'attention ne voit un traitement qu'une fois. La file des notifications ne change pas.
- Le Journal ne montre jamais deux lignes pour un même geste : un fait dont le chemin a déjà sa ligne est gardé sans
  être montré (choix 7).
- Le core relaie une action de poste telle quelle. Il y ajoute un champ d'enveloppe qui dit qui commande : CrOliX
  ou Natsume. Ce champ n'est lu que sur la route du contrat.

## Les choix du plan

CrOliX peut corriger chaque ligne à la validation.

1. **Le module vit dans `server/src/treatments/`** : `index.ts` (la porte), `store.ts` (les tables), `fact.ts` (le fait,
   la phrase), `place.ts` (la sorte : `placeInBox`, `unfile`, `seal`, ce qui était `fileMail`), `lock.ts` (le verrou).
   *Raison : un dossier fait du test du seul écrivain une règle simple.*
2. **Deux tables neuves**, une migration additive. `treatments` : un traitement par ligne, son état courant (`id`,
   `kind`, `state`, `object` = identifiant du mail, `cause`, `via`, `before`, `fingerprint`, `undoes`, `grp`, dates).
   `treatment_facts` : un fait par ligne, jamais modifié, clé `(treatment, rank)`. Un index unique partiel garantit un
   seul inverse vivant. *Raison : état courant lisible tel quel et fait ajouté dans la même transaction (§ 2.2).*
3. **Identifiants : `t:` + UUID partout.** *Raison : une base neuve ou restaurée repart à 1 ; le core jetterait sans
   bruit un fait dont l'identifiant a déjà servi.*
4. **États de la sorte** : `done` et `failed` seulement, écrits en anglais dans le code du poste ; les autres états du
   socle (proposé, retenu, en attente, en cours, incertain, refusé, retiré, annulé) n'y existent pas. Un rangement naît
   directement « fait » (ou « échoué ») : le poste n'a pas d'attente à dire. *Exécution : le français de l'affichage
   n'a pas été relu dans cette marche, côté poste.* Le cycle d'une proposition (proposé, validé, retiré, expiré), du tri comme d'une
   carte de l'agent, **n'est pas modélisé** : ses tables et ses écrans ne changent pas, il attend l'étape 3.
   Le fait porte seulement `via`, l'identifiant de la proposition (le mail) ou de la carte dont il vient.
   **Alternative écartée** : garder valider, corriger et le tri comme seconds écrivains de la boîte jusqu'à l'étape 3.
   Écartée parce que la marche doit prouver « un seul écrivain » sur une sorte **entière** ; deux écrivains pour la
   boîte seraient la moitié de la preuve, avec un test qui laisserait passer exactement ce qu'il doit attraper.
   Seule la partie « boîte » de `applyTarget` passe au module ; la corbeille, le spam et les étiquettes qu'il pose
   restent hors module (autres sortes, plus tard).
5. **Le fait** (un seul champ optionnel `fact` sur l'événement), noms anglais comme le contrat :

   | Champ de `fact` | Sens (socle § 6.3) |
   | --- | --- |
   | `treatment`, `rank` (entier, 1 et plus), `kind` (`mail.file`, `mail.unfile`), `state` | obligatoires |
   | `cause` : `{ by, surface }` | `by` : `crolix`, `natsume`, `core`, `agent`, `rule`, `ai` ; `surface` : `screen`, `catalog`, `card`, `validation`, `correction`, `triage`, `core` |
   | `object` : `{ type: 'mail', id, title? }` | `title` : l'objet du mail, masqué |
   | `result` | deux lignes au plus, masquées, écrites par le poste |
   | `relation` : `{ rel: 'undoes', treatment }` | le « lien » du socle, seul lien de la marche |
   | `via` : `{ type: 'proposal' \| 'card', id }` | d'où vient le geste, quand il vient d'une proposition ou d'une carte |
   | `group`, `doneAt`, `wroteAt` | le lot (écran) et les deux heures |

   Pas de `parent` : rien ne s'en sert ici. *Raison : `link` est déjà le chemin dans le front du poste ; un seul objet
   se laisse ignorer d'un coup.*
6. **Pas de contrat 1.10.** Le fait se reconnaît à son champ, pas à la version. Le contrat reste en 1.9, le texte de
   `standards/contrat-satellite.md` ne change pas (il tient déjà ses 150 lignes). La forme vit dans ce plan et dans la
   fixture ci-dessous. *Raison : le cadrage (§ 7) dit que la version se confirme après la marche.* La route de
   l'action `treatment.undo` et le champ d'enveloppe s'écrivent au contrat à l'étape 2.
7. **L'événement est `mail.fact`, toujours d'importance `log`.** *Raison : ce que chaque chemin notifie aujourd'hui ne
   change pas ; un fait n'ajoute ni ligne à la lettre ni notification.* Un core d'avant n'écrit rien pour un `log`. Le
   masquage de `toEvent` (tout `mail.*`) s'étend à `fact.result` et `fact.object.title`. L'événement s'écrit dans la
   même transaction que le fait (colonne `fact` de la table `events`, JSON), donc rejouable par `Last-Event-ID`.
   **Jamais deux lignes au Journal du core pour un même geste.** Une règle et le tri émettent déjà `mail.triaged`,
   une carte de l'agent a déjà sa ligne : leur fait est gardé, mais la vue ne le montre pas dans cette marche. La
   vue montre le fait d'un geste de CrOliX ou du core, que rien ne montrait, sauf si le core a déjà une ligne pour ce
   geste (la carte décidée depuis le core). C'est le tri à l'affichage du cadrage (§ 2.3), par la cause. Table
   corrigée à l'exécution, d'après ce que le poste émet (tests de la tâche 4) et ce que lun-anima#203 décide :

   | Chemin | Cause du fait | Émis aujourd'hui, hors le fait | Le fait au Journal du core |
   | --- | --- | --- | --- |
   | Écran (un mail, un lot) | `crolix`, `screen` | rien | montré |
   | Catalogue, par le relais | `crolix` ou `core`, `catalog` | rien | montré |
   | Valider, corriger à l'écran | `crolix`, `validation` ou `correction`, via la proposition | `mail.changed` en `log` | montré |
   | Défaire (`treatment.undo`) | `crolix` ou `core`, `catalog` | rien | montré |
   | Carte de l'agent | `agent`, `card`, via la carte | `card.changed` en `log` | gardé, non montré |
   | Carte acceptée ou corrigée depuis le core | `core`, `validation` ou `correction` | celui de la carte | gardé, non montré |
   | Règle | `rule`, `triage` | `mail.triaged` en `info` ou `urgent` | gardé, non montré |
   | Tri automatique | `ai`, `triage` | `mail.triaged` en `info` ou `normal`, ou rien | gardé, non montré |

   **Règle visible, vérifiée le 01/12 :** un geste né d'une carte ou d'une proposition qui a déjà sa ligne au Journal
   du core n'en ajoute pas, qu'il soit décidé depuis le core ou à l'écran du poste. Sans ligne de carte, le fait a sa
   ligne, et son détail dit « proposition validée » ou « proposition corrigée » (ces deux formules restent à valider
   par CrOliX). La preuve a d'abord montré deux lignes pour une proposition validée à l'écran du poste (celle de la
   carte, et une ligne calculée « à la main ») : défaut corrigé dans la part du core (lun-anima#205), rejoué : une
   seule ligne.

   Les causes `agent`, `rule`, `ai` et `natsume` ne donnent jamais de ligne. Le poste ne tient pas la décision : il
   émet toujours le fait, le core choisit de le montrer (lun-anima#203).
   Un événement `log` ne laisse aujourd'hui ni ligne au Journal ni entrée dans la file des notifications : un fait
   n'ajoute donc aucune notification. Les lignes se fondent à l'étape 3.
8. **Le core reconnaît un fait à état** à un `fact` valide : `treatment` non vide, `rank` entier au moins 1, `kind`
   et `state` textes. Sinon, événement d'avant, traité comme aujourd'hui. Un état inconnu se montre tel quel.
9. **La cause vient du contexte, jamais de l'entrée d'une action** (toute action du catalogue est un outil de
   l'agent : il pourrait s'écrire « CrOliX »). `ActionRegistry` passe à `run` un second paramètre, `{ cause }`. L'écran
   fixe `{ crolix, screen }` ; l'exécution d'une carte `{ agent, card }` ; la règle, le tri, la validation et la
   correction leur propre cause. La route des actions du contrat prend la cause dans un **en-tête d'enveloppe**,
   `x-lun-cause` (`crolix` ou `natsume`), que le relais du core pose lui-même et ne reprend jamais de l'appelant.
   *Exécution :* le poste ne le lit que pour un **jeton d'appareil**, sur l'appel d'une action
   (`server/src/contract/routes.ts:431`) ; un jeton d'application ou un en-tête absent donne la cause `core`. La
   cause `natsume` y est refusée (403) tant que ses droits ne sont pas écrits (cadrage § 8). L'agent du poste appelle
   le registre directement : il ne passe pas par l'enveloppe. **Limite :** le poste ne distingue pas le core d'un
   autre appareil relié, qui peut poser le même en-tête avec son jeton d'appareil.
10. **L'empreinte d'un mail** : la liste triée de ses étiquettes **stables** après le geste entier, sans UNREAD,
    IMPORTANT ni CATEGORY_* (la règle de `stable`). Le module l'écrit avec le fait ; un appelant qui pose ensuite
    des étiquettes (validation, correction) la lui confie par `seal`, seul champ qu'un appelant demande d'écrire.
    **Relue** chez Gmail (`fetchMetadata`), jamais dans la copie locale, sous le verrou du mail. *Raison : c'est la
    règle que Lun'Acedia tient déjà. « Ses boîtes » à la lettre oublierait INBOX, la corbeille et le spam.*
11. **Défaire** : l'action `treatment.undo` (effet `write`, entrée `{ id }`, sans cause dans l'entrée). Le module crée
    un
    traitement `mail.unfile` relié (`relation.undoes`) au premier, sous verrou : il relit Gmail, compare
    l'empreinte, remet les étiquettes d'avant (`before`), écrit son fait. Le premier reste « fait ». Un seul inverse
    vivant ; défaire un défaire est refusé. Un refus ne crée aucun traitement. **Textes exacts, testés** :
    « Action déjà annulée » (déjà défait) ; « Le mail a changé depuis, annulation refusée » ; « Traitement
    introuvable » (inconnu, **ou échoué** : défaire un traitement `failed` répond ce texte) ; « Un geste est déjà en
    cours sur ce mail » (verrou) ; « Un défaire ne se défait pas : ranger à nouveau » (inverse d'un inverse).
    **La carte** : son inverse reste donné quand l'erreur est « Le mail a
    changé… » (on peut réessayer) et n'est pas redonné seulement pour « Action déjà annulée », texte exact. **Cause d'« Annuler »** sur la carte :
    `crolix`, `card` (le geste est celui de CrOliX, pas de l'agent).
12. **L'ancienne annulation et la ligne d'ancien journal.** Les appelants (écran, catalogue, tri, validation,
    correction) gardent leurs effets de métier et leur ligne d'ancien journal, qui reçoit la colonne `treatment`.
    `undo` d'une ligne qui porte un `treatment` appelle `unfile` du module pour les étiquettes, puis restaure l'exemple,
    la
    proposition et la règle, et marque `undone_at`. Une ligne d'avant (sans traitement) suit l'ancien code. `markPina`
    ne touche plus une ligne qui porte un `treatment` : le module écrit l'origine d'après la cause.
13. **Le verrou** : `busy` et `oneAtATime` quittent `pipeline.ts` pour `treatments/lock.ts`. Le module le prend pour
    tout
    rangement et tout défaire, sauf quand l'appelant le tient déjà (validation, correction : paramètre
    `lock: 'take' | 'held'`, sinon blocage). `guard` apprend le 409. **Exécution :** un rangement refusé par le verrou répond 409 à l'écran et `{ ok: false }` en
    200 par le contrat. Le tri, lui, laisse un mail occupé au passage suivant, sans compter d'essai. Ce qu'il couvre : la boîte écrite par le module et
    le défaire du module. Il ne couvre pas l'ancienne annulation d'une ligne d'avant.
14. **Un lot par l'écran** : un traitement par mail, même `group`, tous les faits montent. Le repli en une ligne et le
    choix « un fait par mail ou par lot » sont hors de cette marche.
15. **La fixture commune** : le même JSON dans le test d'émission du poste et le test de réception du core.

    ```json
    {
      "id": "212", "type": "mail.fact", "importance": "log", "at": "2026-12-01T09:14:03.000Z",
      "title": "Rangé dans Factures",
      "fact": {
        "treatment": "t:5b1c9a2e-0f4d-4c1a-9a57-3d2e7f6a1b10", "rank": 1, "kind": "mail.file", "state": "done",
        "cause": { "by": "crolix", "surface": "screen" },
        "object": { "type": "mail", "id": "m-camille-1", "title": "Facture de décembre" },
        "result": "Rangé dans Factures, à la main",
        "doneAt": "2026-12-01T09:14:03.000Z", "wroteAt": "2026-12-01T09:14:03.000Z"
      }
    }
    ```

    Son défaire : `kind: "mail.unfile"`, un autre `treatment`, `relation: { "rel": "undoes", "treatment": "<le premier>"
    }`.

## L'ordre, et ce qui part en parallèle

1. **Figer** : les tests de caractérisation, poste (tâche 1) et core (tâche 2), en premier, sur `main`.
2. **Le poste** : le module (3), les rebranchements (4), le test du seul écrivain (5, écrit tôt, rouge).
3. **Le core** (lun-anima#203) se développe en parallèle du poste, contre la fixture.
4. **La preuve** (6), puis les écrits (7).

| Tâche | Agent | Dépend de | Parallèle avec |
| --- | --- | --- | --- |
| 1. Caractérisation du poste | `lun:testeur` | | 2 |
| 2. Caractérisation du core | `lun:testeur` | | 1 |
| 3. Le module : tables, porte, fait, émission | développeur général (lun-acedia) | 1 | 2, core |
| 4. Les rebranchements | développeur général | 3 | core |
| 5. Le test du seul écrivain | `lun:testeur` | 1 | 3 (rouge jusqu'à la fin de 4) |
| Core : 3 tâches, lun-anima#203 | `lun:dev-core` | 2, la fixture | 3, 4 |
| 6. La preuve de bout en bout, écrans vus dans Chrome | `lun:testeur`, `lun:dev-front` | 4, core | |
| 7. Les écrits et les PR | développeur général, puis `lun:livreur` | 6 | |

Il n'existe pas d'agent propre à Lun'Acedia : un développeur général prend 3 et 4. `lun:reviewer` relit chaque tâche
avant la suivante.

## Tâches

### 1. Caractérisation du poste (`lun:testeur`, lun-acedia)

- [x] **But :** figer ce que les frontières touchées répondent aujourd'hui, **sans rien changer au code**, sur `main`.
      Chaque test dit « état d'avant » dans son nom. Les tests déjà présents sont listés, pas recopiés
      (`gmail/actions.test.ts`, `contract/catalog.test.ts`, `triage/journal.test.ts`, `contract/digest.test.ts`,
      `pina/agent.test.ts`) ; le testeur écrit ce qui manque.
- [x] **Fichier :** `server/src/treatments/before.test.ts` (provisoire, fondu dans les tests de la tâche 3 ensuite). Il
      couvre :
  - **Routes de l'écran** : `POST /api/mail/:id/file` répond `{ id, before, after, journalId }` ; boîte inconnue 400 ;
    mail inconnu 404 ; `POST /api/mail/batch` : tableau de changements avec `journalId`, un mail à la fois, le
    premier échec arrête en gardant les précédents. `validate` et `correct` d'un mail à proposition : réponse et ligne.
  - **Événements et notifications de chaque chemin** : pour l'écran, le catalogue, la carte, une règle, le tri
    automatique, la validation, la correction : la liste des lignes de la table `events` (type, importance), et si
    l'une notifie. C'est la base du critère « ce qui est notifié ne change pas ».
  - **Cartes** : `GET /lun/v1/cards`, `GET /lun/v1/cards/:id` pour une carte `mail.file` (forme, statuts) ; accepter,
    refuser, expirer.
  - **Catalogue** : `GET /lun/v1/actions` liste `mail.file` ; `POST /lun/v1/actions/mail.file` répond
    `{ ok: true, result: { id, before, after, journalId } }` ; `mail.tags` avec un identifiant de boîte est accepté
    aujourd'hui (figé, il change à la tâche 4).
  - **Défaire** : `POST /api/journal/:id/undo` : 200 ; 409 « Action déjà annulée » ; 409 « Le mail a changé depuis,
    annulation refusée » quand une étiquette stable a bougé ; UNREAD, IMPORTANT, CATEGORY_* ne comptent pas ; 404 ;
    l'exemple, la proposition et la règle créée sont rendus ; l'inverse d'une carte est redonné sur un refus « mail
    changé » et pas sur « Action déjà annulée ».
  - **Le verrou** : un second geste de validation sur le même mail est refusé aujourd'hui ; un rangement à la main en
    même temps ne l'est pas.
- [x] **Preuve :** `npm test` vert sur `main`, puis un commit seul (`test: pin what filing a mail does today`).
- [x] **Exclu :** toute autre sorte, le tri en dehors de sa boîte.

### 2. Caractérisation du core (`lun:testeur`)

- [x] Détail dans lun-anima#203. Sur `main`, sans changer le code : ce que le core fait d'un événement de poste (gardé
      une fois, rejeu, champ inconnu, `log`), de la décision de la porte et de la file des notifications, de la liste
      et du détail du Journal, du relais d'une action, du geste tenu 5 secondes.
- [x] **Preuve :** `npm test` du core vert sur `main`, un commit seul.

### 3. Le module : tables, porte, fait, émission (lun-acedia, développeur général)

- [x] **Fichiers :** `server/src/db.ts` (migration additive : `treatments`, `treatment_facts`, colonne `treatment` de
      `journal`, colonne `fact` de `events`) ; `server/src/treatments/index.ts`, `store.ts`, `fact.ts`, `place.ts`,
      `lock.ts` (le verrou, déplacé de `pipeline.ts`) ; `server/src/contract/events.ts` (`emitEvent`, `toEvent`
      gèrent `fact`, masquage) ; `server/src/types.ts` (`Fact`) ; leurs tests.
- [x] **À faire.**
  - `placeInBox(deps, id, boxId, ctx)` : ce que faisait `fileMail`, déplacé tel quel (`fileMail` disparaît de
    `gmail/actions.ts`), puis une seule transaction locale : la ligne `treatments`, le fait de rang suivant, la copie
    locale des étiquettes, l'événement `mail.fact`. L'appel à Gmail se fait avant, jamais dans la transaction. Une
    erreur de Gmail écrit `failed` avec sa raison et relève l'erreur comme aujourd'hui ; une boîte inconnue ou un mail
    introuvable ne crée aucun traitement (400, 404 comme aujourd'hui).
  - `unfile(deps, treatmentId, ctx)` et `seal(treatmentId, labels)` : choix 10 et 11.
  - Le fait et sa phrase. **Repris de la branche gelée : `triage/phrase.ts` et son test**, tels quels.
  - ~~Une transition conditionnelle~~ **Non faite, sans objet ici :** un traitement naît `done` ou `failed` (choix 4),
    donc aucune fonction de transition n'existe. Le fait rejoué ne s'écrit pas deux fois et le verrou tient les deux
    gestes simultanés.
- [x] **Tests d'abord :** chaque transition légale écrit un fait de rang suivant ; une illégale n'écrit rien ; une panne
      au milieu de la transaction n'en laisse rien ; un fait rejoué ne s'écrit pas deux fois ; le verrou refuse le
      second geste ; l'événement émis est exactement la fixture (masqué : un secret dans le sujet n'en sort pas) ;
      `GET /lun/v1/health` dit toujours `1.9`.
- [x] **Preuve :** `npx vitest run server/src/treatments`, puis `npm test` (la tâche 1 reste verte).
- [x] **Exclu :** le rebranchement d'un chemin (tâche 4).

### 4. Les rebranchements (lun-acedia, développeur général)

- [x] **Fichiers :** `server/src/gmail/actions.ts` (`applyOp` perd son cas `file` ; l'opération `tags` refuse une boîte)
      ;
      `server/src/gmail/routes.ts` (écran unitaire et lot ; `guard` : 409) ; `server/src/app.ts` ;
      `server/src/contract/catalog.ts` (`mail.file`, `mail.tags`, l'action `treatment.undo`, `journal.undo`) ;
      `server/src/contract/actions.ts` (le second paramètre de `run`) ; `server/src/contract/routes.ts` (la cause par
      l'en-tête d'enveloppe) ; `server/src/triage/pipeline.ts` (`applyTarget` appelle `placeInBox` avec la cause de
      son appelant ; `afterUserAction` ; la validation et la correction confient l'empreinte par `seal`) ;
      `server/src/triage/journal.ts` (`undo`, `markPina`) ; `server/src/triage/routes.ts` ; `server/src/pina/agent.ts`
      (`runCard` passe `{ agent, card }` et ne réécrit plus l'origine d'une ligne qui porte un `treatment`) ;
      `server/src/demo/demo.ts` (la carte et le lot semés passent par le module).
- [x] **À faire.** Les sept chemins appellent `placeInBox` avec leur cause : écran, catalogue, carte, règle, tri,
      validation, correction. Le lot : un traitement par mail, même `group`. La réponse garde ses champs
      (`id`, `before`, `after`, `journalId`) et gagne `treatment`. L'ancienne annulation d'une ligne qui porte un
      `treatment` passe par `unfile` (choix 12). La carte passe sa cause et rien d'autre : aucun état de proposition.
      L'action `mail.tags` et l'opération d'écran répondent 400 pour un identifiant de boîte. L'action `treatment.undo`
      entre au catalogue, qui compte 40 actions.
      **Trouvé en route :** une règle de tri pouvait porter une boîte parmi ses étiquettes, et le mail finissait dans
      deux boîtes. Le tri écarte la boîte et le signale au journal du serveur ; créer une règle ainsi est refusé ;
      modifier une règle ne refuse qu'une boîte **ajoutée** (l'écran renvoie la règle entière). Une carte en attente
      dont une étiquette est devenue boîte ne se valide plus (400) : elle se corrige ou se refuse. Reste :
      lun-acedia#147.
- [x] **Changements voulus, seuls autorisés à toucher un test de la tâche 1 :** (a) un rangement à la main du même
      mail pendant une validation, pendant une correction, ou pendant un autre rangement à la main répond 409 (le
      verrou du choix 13 couvre tout rangement : aujourd'hui les deux passent et le mail peut finir dans deux
      boîtes) ; (b) la réponse gagne `treatment` ; (c) `mail.tags` refuse une boîte ; (d) un rangement écrit un
      traitement et un fait de plus (les tests de la tâche 1 comptent les événements sans le fait). Tout autre test
      de la tâche 1 reste vert, inchangé.
- [x] **Trois entrées de plus, trouvées à la relecture de la tâche 1**, qui passent toutes par la validation ou la
      correction, donc par le module : la proposition validée ou corrigée depuis le core (l'acceptation d'une
      carte de mail par la route du contrat, cause : le core) ; les actions `mail.validate` et `mail.correct` du
      catalogue lancées par une carte de l'agent (cause : l'agent) ; la carte exécutée sans attendre
      l'acceptation. La tâche 1 les fige avant ; ici chacune a son test de cause.
- [x] **Tests d'abord :** pour chacun des sept chemins, un traitement « fait » avec sa cause et son `via` quand il y en
      a un ; le nombre d'événements qui notifient égale celui de la tâche 1 ; défaire : traitement `mail.unfile`
      relié, un seul inverse, refus avec le texte exact (chacun des cinq), l'empreinte relue chez Gmail avec une copie
      locale volontairement fausse, accepté si seul UNREAD a bougé, exemple, proposition et règle restaurés, le premier
      reste « fait » ; deux défaire en même temps sur le même mail : un seul passe ; l'inverse d'une carte est redonné
      sur « mail changé » ; une cause `agent` ou `natsume` ne s'écrit pas par l'entrée d'une action ; en-tête
      d'enveloppe lu sur la route du contrat seulement.
- [x] **Preuve :** `npx vitest run server/src/treatments server/src/gmail server/src/contract server/src/triage
      server/src/pina`, puis `npm test`, `npm run lint`, `npm run typecheck`.
- [x] **Exclu :** le cycle d'une proposition, archive, corbeille, spam, étiquettes, lu ; les écrans (aucun changement
      attendu) ; la corbeille, le spam et les étiquettes que `applyTarget` pose.

### 5. Le test du seul écrivain (`lun:testeur`, lun-acedia)

- [x] **Fichier :** `server/src/treatments/one-writer.test.ts`. Écrit tout de suite après la tâche 1, rouge jusqu'à la
      fin de la tâche 4.
- [x] **À faire.** Il lit les sources du serveur, hors tests, et compare des listes **exactes** de fichiers :
  - **`fileMail(`** : aucun fichier hors `server/src/treatments/`.
  - **`setStoredLabels(` et `modifyLabels(`** : `treatments/` (la boîte) ; `gmail/actions.ts` (les assistants des
    autres sortes : archive, corbeille, spam, étiquettes, lu) ; `triage/journal.ts` (l'ancienne annulation des lignes
    d'avant).
  - **`upsertMessage(`** : `treatments/` ; `gmail/sync.ts` et `gmail/read.ts` (la source) ; `gmail/actions.ts`,
    `triage/journal.ts`, `triage/pipeline.ts` (relire un mail chez Gmail), `contract/catalog.ts` (un brouillon
    cite le mail d'origine).
  - Le dossier `server/src/demo/` est hors du balayage, et liste ses écritures : il passe par le module (tâche 4).
  - Un test de comportement : l'opération `tags` et l'action `mail.tags` refusent un identifiant de boîte.
  - Ajouter un appel hors liste fait échouer le test : on le montre une fois, avec un fichier factice qu'on retire.
- [x] **Preuve :** `npx vitest run server/src/treatments/one-writer.test.ts`, vert à la fin de la tâche 4.
- [x] **Exclu :** les autres sortes : leurs listes s'ajoutent à leur marche. Pas de partie dynamique.

### Core : 3 tâches, lun-anima#203 (`lun:dev-core`)

Recevoir et garder le fait avec l'événement, calculer la ligne par traitement ; la porte d'attention et ses clés ; le
relais avec l'en-tête de cause. Le détail est dans l'issue privée. Ce que le poste exige : la fixture reçue donne une
ligne ; le même événement rejoué n'ajoute rien ; un fait de rang plus haut reçu avant un rang plus bas donne la même
ligne ; un événement sans `fact` donne la ligne d'avant ; `treatment.undo` passe par le relais avec sa réponse, refus
compris ; la file des notifications ne change pas.

### 6. La preuve de bout en bout, en local (`lun:testeur`, `lun:dev-front`)

Jouée le 01/12 par un agent, puis rejouée trois fois par la session qui pilote : le vrai core contre le vrai poste,
lancés en local, Gmail simulé, données inventées (Camille, Hugo, Inès), aucun modèle réel, aucune donnée de l'instance.

- [x] **Mise en place, telle qu'elle a eu lieu :** le poste et le core locaux sur des **bases neuves, jetées à chaque
      exécution** (pas de « base de recette », donc ni sauvegarde ni retrait à faire). Les scripts de la preuve ne
      sont dans aucun dépôt : rejouable sur le poste de développement, hors dépôt.
- [x] **Scénario.**
      1. Ranger à l'écran un mail **sans proposition** (Camille, « Facture de décembre ») dans « Factures ». Le toast
         « Annuler » est là. **Fait, vu dans Chrome.**
      2. Le Journal du core montre une ligne « Rangé dans Factures, à la main », état « Fait ». **Fait, vue dans
         Chrome, elle s'ouvre au clic.**
      3. Défaire par le relais du core (`treatment.undo`) : le mail revient en boîte de réception. **Fait, par HTTP.**
      4. Le Journal du core montre **deux lignes** reliées ; la première reste « Fait » et dit par quoi elle a été
         défaite. **Fait, par HTTP.**
      5. Défaire une seconde fois : refusé, « Action déjà annulée ». **Fait.**
      6. Ranger un autre mail, puis le mettre **à la corbeille** par un geste du poste, puis défaire depuis le core :
         refusé, « Le mail a changé depuis, annulation refusée ». **Fait.** *Corrigé : l'étape disait « archiver ».
         Archiver un mail déjà rangé ne change pas ses étiquettes, donc défaire passe, à raison ; la corbeille les
         change.*
      7. Un mail **avec proposition** : le ranger à l'écran par la validation. Une seule ligne au Journal du core,
         celle de la carte, passée à « fait » ; la carte reste dans l'ordre d'avant ; aucune notification de plus.
         **Fait.** La première exécution a montré deux lignes (la règle visible est au choix 7) ; corrigé dans la part
         du core (lun-anima#205), rejoué : une ligne.
- [x] **Autres cas joués :** carte acceptée puis corrigée depuis le core (une seule ligne) ; cause `natsume` par un
      jeton d'appareil (403) et en-tête d'un appelant ignoré par le relais ; règle de tri (« Reçu. » seul, fait gardé
      sans ligne) ; deux rangements du même mail en même temps (un seul passe, une seule boîte) ; poste arrêté puis
      relancé, core coupé pendant le geste (le fait monte une seule fois) ; étiquettes nommant une boîte (400 à
      l'écran, au catalogue et par le relais).
- [ ] **Vu dans Chrome.** **Vu, en largeur bureau seulement :** le toast ; le bandeau « Un geste est déjà en cours sur
      ce mail » sur deux rangements croisés (le mail revient dans la liste, la page ne casse pas) ; le Journal du
      poste (une ligne, le geste refusé n'en laisse pas) ; la ligne calculée au Journal du core. **Non vu :** la
      largeur téléphone ; les erreurs de console au chargement. Aucun dessin neuf.
- [ ] **Non joué :** une délégation qui range (il faut un modèle réel) ; Gmail réel. Le chemin de la carte se prouve par
      test (tâche 4).
- [x] **Preuve :** les rejeux de la session qui pilote, le 01/12. Aucun relevé versionné : les scripts et les
      captures restent hors dépôt.
- [x] **Exclu :** le NAS, l'instance, toute donnée réelle.

### 7. Les écrits et les PR

- [x] Ce plan coché et mis à jour de ce qui s'est fait (cette tâche) ; trois PR en brouillon (lun-docs#263,
      lun-acedia#148, lun-anima#205), jamais fusionnées par l'agent.
- [x] Fiches de flux touchées, écrites le 01/12 : S4.24 (ranger à la main : le fait, défaire par le relais, les cinq
      refus, le verrou, la ligne unique), S4.5 et S4.14 (une ligne chacune : le fait gardé sans ligne de plus).
      La liste « ce qui reste sur l'ancien chemin » est dans « La bascule de cette marche ». La feuille de route n'est
      pas touchée : la tâche ne lui demande rien.
- [ ] **Preuve :** `npm run check`, `npm run sync:check` ; les barrières des deux autres dépôts. (Les barrières du
      poste et du core sont dites vertes par leurs PR.)

## La bascule de cette marche

- **Une sorte bascule d'un coup.** « Ranger un mail » passe sur le module pour tous ses chemins dans la même PR du
  poste.
  Jamais d'interrupteur qui garderait deux écrivains.
- **Ce qui reste sur l'ancien chemin** : archiver, corbeille, spam, étiquettes, lu, sortie de corbeille ; la corbeille,
  le spam et les étiquettes que le tri ou une proposition posent ; le cycle d'une proposition et ses cartes ; les effets
  de métier et la ligne d'ancien journal (écrits par les appelants) ; l'ancienne annulation des lignes d'avant ; **au
  core** : tout événement sans `fact`, les cartes, les gestes tenus 5 secondes, le Journal des routines et du reste.
  Le Journal du core ne repart pas vide dans cette marche (cadrage § 9, point 4 : à l'étape 4).
- **Les lignes d'avant** : lisibles, figées, jamais converties.
- **Le retour arrière.** Les changements sont additifs : tables et colonnes neuves, un champ ignoré. Sauvegarde des
  bases du
  poste (la copie du jour) et du core (à la main) avant la bascule, puis l'image précédente ; les tables neuves restent.
  **Un seul cas trouvé où le mail revient alors que le traitement reste « fait »** : après un retour à l'image d'avant,
  l'ancienne annulation d'une ligne qui porte déjà un `treatment` remet les étiquettes, sans verrou et sans
  traitement inverse. La ligne du core dit alors « Fait » alors que le mail est revenu. Accepté : le retour arrière est
  une exception, et la synchronisation relit la vérité chez Gmail.
- **Aucune bascule sur l'instance** : pas de version, pas de déploiement.

## Ce que la branche gelée apporte

Branche `feat/remontee` de lun-acedia, jamais poussée (chantier #255). Le cadrage (§ 5) garde la phrase et refait la clé
et la fin par le temps.

| Morceau | Décision |
| --- | --- |
| `triage/phrase.ts`, `phrase.test.ts` | **Repris** tels quels (tâche 3) |
| Colonnes `result`, `treatment`, `grp` à plat sur `events` | Pas repris : un seul champ `fact` |
| `UNDO_WINDOW_MS` (10 s), `undoable`, `undo-window.svelte.ts` | Pas repris : défaire n'a pas de délai (§ 2.5) |
| `Journal.svelte` lisant la phrase du serveur | Hors marche : étape 3 (écrans) |
| Pipeline du tri émettant `result` | Pas repris : le tri ne bascule pas |
| Le code du core de la branche | Pas repris : voir lun-anima#203 |

## La durée

Estimation, non mesurée, en jours de travail d'un agent. Cible : 3 à 4 jours de calendrier. Le chemin le plus long est
1, 3, 4, 6.

| Tâches | Jours |
| --- | --- |
| 1, 2 et 5 (en parallèle) | 1 |
| 3 | 1 |
| 4 | 1,5 |
| Core (en parallèle de 3 et 4) | 1,5 |
| 6, 7 | 1 |
| Relectures, corrections | 0,5 |

Environ 6,5 jours de travail cumulés, 3,5 à 4 jours de calendrier avec le parallélisme : estimé, non mesuré.

**Ce qui s'est passé**, d'après `git log` : les tâches 1 à 5 et la part du core ont été commitées le 01/12 seul, du
premier commit de test (01 h 25 pour le poste, 01 h 27 pour le core) au dernier correctif du poste (10 h 05, heure
de Paris), relectures comprises. Le temps de travail des agents n'est pas mesuré. La preuve (tâche 6) et les fiches de
flux (tâche 7) ont suivi le même jour.

## Hors périmètre

- Le cycle d'une proposition (tri ou carte), les états proposé, retiré, expiré, refusé.
- Toute autre sorte : archiver, corbeille, spam, étiquettes, règle, envoyer, supprimer, agenda, tâches, brouillons.
- Le contrat 1.10 et sa version ; la route de tenue ; les lots (repli, choix du fait par lot).
- Lun'Avaritia, la parole, la présence, l'émotion, la mémoire des refus ; le magasin des faits que le core écrit
  lui-même
  (ses propres traitements, la parole : lun-anima#202).
- La conversion des anciennes entrées, le Journal du core vide, la purge des faits.
- Tout dessin d'écran neuf, y compris un bouton « Défaire » au Journal du core.
- La réévaluation des traitements non finis ; « Annule » à Natsume ; ses droits.
- **Ensuite** (cadrage § 7) : la forme d'un fait et les déclarations de sorte au contrat ; les autres gestes de mail ;
  le
  Journal et « À trancher » en vues ; les cartes, l'agenda, les tâches ; Lun'Avaritia ; les traitements du core.

## Questions pour CrOliX

**Le 01/12, CrOliX a validé ce plan, son niveau et les recommandations ci-dessous** (« Je valide »).

Dans l'ordre. Chacune dit ce que montrent le code et le cadrage, et une recommandation ; le plan la suit sans
réponse.

1. **Les propositions attendent-elles l'étape 3 ?** *Le code :* la boîte est écrite par `fileMail` depuis l'écran et le
   catalogue, et par `applyTarget` depuis une règle, le tri, la validation et la correction ; à l'écran, ranger un mail
   à
   proposition appelle la validation. *Le cadrage :* « une seule sorte, de bout en bout » (§ 7), le cycle des
   propositions vient avec « les mails » (étape 3). **Recommandation : oui.** Tous les chemins écrivent la boîte par
   le module, mais le cycle d'une proposition n'est pas modélisé. L'alternative, garder valider, corriger et le tri
   comme seconds écrivains, est écartée : elle ne prouverait pas « un seul écrivain ».
2. **« Une seule notification » se lit comment ?** *Le code :* aujourd'hui l'écran et le catalogue ne notifient pas, la
   carte et le tri émettent leurs propres événements. *Le cadrage :* la porte voit un traitement une fois (§ 2.6).
   **Recommandation :** « jamais deux notifications pour un même traitement ; un geste de CrOliX n'en donne aucune ; ce
   que chaque chemin notifie aujourd'hui ne change pas dans cette marche ». Tous les faits sont `log`.
3. **Un bouton « Défaire » au Journal du core ?** *Le cadrage :* aucun dessin d'écran neuf avant le modèle (§ 8).
   **Recommandation : la route seule.** Le bouton se dessine avec CrOliX après la marche.
4. **L'empreinte : toutes les étiquettes stables, ou ses boîtes ?** *Le code :* la règle d'aujourd'hui compare toutes
   les
   étiquettes stables. *Le cadrage :* « ses boîtes » (§ 2.4), mais à la lettre cela oublierait INBOX, la corbeille et
   le spam (le contradicteur le confirme). **Recommandation : les étiquettes stables.** L'étroitesse se déclare par
   sorte à l'étape 3.
5. **Combien de temps garder les faits ?** *Le socle :* un temps déclaré, puis une purge par âge (§ 6.3). *Le code :* le
   poste purge ses événements à 7 jours ; le core ne purge pas les siens. **Recommandation :** ne rien décider ici ; la
   durée s'écrit avec la déclaration de la sorte à l'étape 2, la purge avec elle. Dans la marche, rien n'est purgé.

## Ce que le contradicteur a dit

Un contradicteur (`lun:plan-challenger`, 01/12) a attaqué la première version de ce plan : trois objections
bloquantes (les trois premières lignes), dix sérieuses, regroupées ici. Claude a relu les bloquantes dans le code
avant de les retenir. Il a aussi vérifié seize affirmations du plan : douze vraies, quatre fausses ou imprécises,
corrigées (dernière ligne). Chaque ligne dit ce que le plan en a fait.

| Objection | Suite |
| --- | --- |
| La boîte est écrite par d'autres chemins que ceux du plan : règle, tri, validation, correction ; l'écran passe par la validation | **Intégrée** : choix 4, tâche 4, question 1 |
| Le test du seul écrivain regarde un nom de fonction ; `tags` accepte une boîte ; la démo écrit à côté | **Intégrée** : tâche 5, tâche 4, choix 12 (`markPina`) ; la partie dynamique sort |
| « Une seule notification » est mal dite et ignore ce que chaque chemin notifie | **Intégrée** : critère de fin, choix 7, tâche 1, question 2 |
| La part du core, dans un plan public, touche l'intérieur d'un dépôt privé | **Intégrée** : une ligne et lun-anima#203 ; relevé par Claude, pas par le contradicteur (`standards/securite.md`) |
| Le core n'a pas besoin d'une table de faits ni d'une table de travail | **Intégrée** : le fait vit avec l'événement, la ligne se calcule à la lecture (lun-anima#203) |
| Un contrat 1.10 est prématuré | **Intégrée** : choix 6, le contrat reste en 1.9 |
| La cause dans l'entrée d'une action s'écrit « CrOliX » pour l'agent | **Intégrée** : choix 9, en-tête d'enveloppe posé par le core |
| Les identifiants `card:<n>` et un compteur de base se perdent à une restauration | **Intégrée** : choix 3, `t:` + UUID |
| Les textes de refus déterminent ce que la carte garde | **Intégrée** : choix 11, cinq textes exacts, testés |
| Le verrou ne couvre pas ce qu'on dit | **Intégrée** : choix 13 et retour arrière |
| Du superflu : test de migration, `parent`, tâche des écrans | **Intégrée** : retirés ou fondus dans la preuve |
| La recette est injouable en démo et oublie le mail à proposition | **Intégrée** : tâche 6 |
| Faits inexacts : `mail.changed`, la place de l'inverse, la porte pour chaque événement | **Intégrée** : « Ce que le code fait aujourd'hui » corrigé |

## Ce qui reste

- **La preuve, ce qui manque :** la largeur téléphone et les erreurs de console au chargement (non vues) ; une
  délégation qui range (il faut un modèle réel) ; Gmail réel. Le critère « Preuve locale de bout en bout » reste vide
  pour cela.
- **Les formules « proposition validée » et « proposition corrigée »** (détail d'une ligne sans carte) : à valider par
  CrOliX.
- **Une convention relevée :** le core relie une proposition à sa carte par l'identifiant du mail, propre à
  Lun'Acedia ; à revoir quand un autre poste émettra des faits.
- **Issues ouvertes en route :** lun-acedia#147 (angles morts du test du seul écrivain, rôle d'une étiquette qui
  change) ; lun-anima#204 (issue privée du core, sur la lecture d'un fait).

## Limites

- Le plan a été écrit de lectures ; la preuve du 01/12 a rejoué le code, hors dépôt.
- Le fait d'un rangement par règle, par le tri ou par une carte est gardé au core sans être montré, jusqu'à l'étape
  3 (choix 7) : son chemin a déjà sa ligne.
- Un fait peut manquer après un appel à Gmail réussi si la transaction locale échoue : la synchronisation corrige
  l'objet,
  pas le fait.
- Le volume des faits du tri automatique est inconnu : tout rangement monte.

## Non vérifié

- Les références viennent de la copie `graphe` de Lun'Acedia (`3d3de31`) et du core, lues le 01/12, sans comparaison
  avec la tête distante de `main`.
- Que le poste reçoive l'en-tête d'enveloppe tel quel à travers le relais du core : à voir dans lun-anima#203.
- Que `Mailbox.svelte` montre un 409 sans casser : vu le 01/12 en largeur bureau ; `Pending.svelte`, la largeur
  téléphone et la console au chargement : non vus.
- Que l'écran du Journal du core affiche une ligne calculée : vu en largeur bureau, console non lue.
- Que l'en-tête de cause traverse le relais du core : joué le 01/12 (cause `natsume` refusée en 403, en-tête de
  l'appelant ignoré).
- Gmail réel et une délégation qui range : non joués.
- Que `treatment.undo`, exposé au catalogue, devienne un outil de l'agent (toute action l'est) : sans danger tant que la
  cause `natsume` est refusée et que la cause ne vient pas de l'entrée.
- Le coût du tri automatique en faits sur une vraie journée.
- Les sources de la veille n'ont pas été rouvertes (cadrage § 10).
