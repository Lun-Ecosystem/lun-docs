# Axe assistant, première marche : ranger un mail, de bout en bout. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#260. **Cadrage :** `docs/specs/2026-12-01-axe-assistant.md` (§ 2 le modèle,
> § 6 la bascule, § 7 l'ordre, § 9 ce qui est tranché), sur le socle
> `docs/specs/2026-11-30-cycle-de-vie-des-traitements.md`
> (§ 6.2 les états, § 6.3 la forme d'un fait, § 7 l'emboîtement). Ils sont sur la branche du cadrage de #258, pas
> encore sur `main`.
>
> **Niveau : à fixer avec CrOliX.** Proposition : `niveau:critique`. Le contrat reçoit des champs, un module devient
> l'unique écrivain d'une sorte, et le Journal du core se calcule pour la première fois.
>
> **État :** rédigé le 01/12, pas encore contesté. Rien n'est codé. Le plan doit passer par `lun:plan-challenger`
> avant sa validation.

**But :** une seule sorte, « ranger un mail », passe par un seul module chez Lun'Acedia, par ses trois chemins :
l'écran du poste, le catalogue d'actions et une carte de l'agent. Son fait monte au core. Le core en tire une
ligne calculée et garde l'ancien Journal pour tout le reste. Défaire depuis le core crée un traitement neuf, relié,
refusé avec sa raison si le mail a bougé. C'est aussi l'épreuve du modèle : après elle, CrOliX confirme l'approche
et la version du contrat (cadrage § 7).

## Critères de fin

Tous vérifiables en local, sans serveur de production. « Poste » : Lun'Acedia. Les commandes se lancent dans le
dépôt nommé.

- [ ] **Les frontières sont figées avant toute réécriture.** Les tests de caractérisation de la tâche 2 (poste) et
      de la tâche 8 (core) sont commités avant le premier changement de code, verts sur `main`, et restent verts
      à la fin, sans être modifiés, sauf la liste « changements voulus » de la tâche 4.
      Preuve : `npm test` dans lun-acedia et dans le core, avant et après.
- [ ] **Un seul module écrit.** Ranger un mail passe par `server/src/treatments/`, par ses trois chemins. Un test
      échoue si un autre fichier écrit les tables des traitements, place un mail dans une boîte, ou écrit la ligne
      d'ancien journal d'un rangement à la main.
      Preuve : `npx vitest run server/src/treatments/one-writer.test.ts`, vert, et rouge quand on ajoute un
      appel à côté (la tâche 6 le montre).
- [ ] **Chaque chemin laisse un traitement et un fait.** Écran (unitaire et lot), catalogue, carte de l'agent
      (validée, refusée, expirée) : un traitement, ses faits dans l'ordre de leur rang, la même phrase de résultat.
      Preuve : `npx vitest run server/src/treatments`.
- [ ] **Le fait monte avec les champs neufs, sans rupture.** Un événement porte un champ optionnel `fact`. Un core
      d'avant ignore le champ et écrit sa ligne « Reçu. » comme aujourd'hui. Le texte du contrat reste à 150 lignes.
      Preuve : le test d'émission du poste, le test du core qui reçoit un événement sans `fact`, et `npm run check`
      dans lun-docs.
- [ ] **Le core calcule la ligne.** Un fait à état donne une ligne dont l'état est celui de son dernier fait ; un
      fait rejoué ou en retard se range à son rang ; un événement d'avant donne la ligne d'avant ; une carte de
      l'agent et son traitement ne font qu'une ligne.
      Preuve : les tests du core de la tâche 9.
- [ ] **Défaire depuis le core.** L'appel du core (la route de relais des actions, déjà là) crée un traitement
      neuf de la sorte inverse, relié au premier, sans délai. Un seul inverse vivant par traitement. Refus avec sa
      raison si le mail a bougé, relu chez Gmail, sous un verrou par mail.
      Preuve : tests de la tâche 4 (poste) et de la tâche 10 (relais, côté core).
- [ ] **La porte d'attention voit un traitement une fois.** Au premier fait ; une seconde fois seulement si un fait
      suivant est « échoué » ou « incertain ». Une carte et son traitement ne comptent qu'une arrivée.
      Preuve : tests de la tâche 10.
- [ ] **Preuve locale de bout en bout** (tâche 12) : ranger à l'écran du poste ; la ligne arrive au Journal du
      core ; défaire depuis le core ; deux lignes reliées ; aucune notification en trop (voir la question 2).
      Preuve : le relevé de la recette, avec captures des deux écrans dans Chrome.
- [ ] **Les barrières.** Dans chaque dépôt : `npm run lint`, `npm run typecheck`, `npm run format:check`,
      `npm test`. Dans lun-docs : `npm run check`, `npm run sync:check`.
- [ ] **Les écrits.** Contrat 1.10 provisoire en 150 lignes ; fiches de flux touchées (rangement d'un mail) ; ce
      plan coché ; la liste de ce qui reste sur l'ancien chemin.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/axe-assistant` | lun-docs#260 : plan, contrat 1.10, fiches | à fixer |
| lun-acedia | `feat/axe-assistant` | lun-docs#260 | à fixer |
| lun-anima (le core, privé) | `feat/axe-assistant` | lun-docs#260 | à fixer |

Worktrees sous `wt/assistant/`. Une branche et une PR par dépôt, chacune partie de `main`, jamais empilées. Pas de
version, pas de déploiement : le cadrage les exclut. Lun'Avaritia et Lun'Luxuria ne sont pas touchés.

## Ce que le code fait aujourd'hui

Relu le 01/12 sur `main` : Lun'Acedia `3d3de31` (contrat 1.9), le core `7026439`. Le relevé de la cartographie dit ce
qui existe, pas ce qu'il faut faire : le modèle vient du cadrage. Chaque ligne ci-dessous a été relue dans le code.

**Lun'Acedia : les trois chemins de « ranger un mail ».**

- **L'écran** : `server/src/gmail/routes.ts:112-122` sert `POST /api/mail/:id/file` (comme archive, trash, spam...),
  `:99-103` sert `POST /api/mail/batch` (500 mails au plus, un à un). Les deux appellent `applyOp`
  (`server/src/gmail/actions.ts:104`), puis le crochet `onAction`, branché dans `server/src/app.ts:142` sur
  `afterUserAction` (`server/src/triage/pipeline.ts:577`). Aucun événement n'est émis, sauf `mail.changed` en `log`
  si une proposition attendait (`pipeline.ts:581-582`, `signalProposal` l. 450).
- **Le catalogue** : l'action `mail.file`, effet `write` (`server/src/contract/catalog.ts:242-248`), passe par
  `journaled` (`catalog.ts:218-222`) : mêmes `applyOp` et `afterUserAction`. La route des actions du contrat
  (`server/src/contract/routes.ts:418-433`) appelle `entry.run(parsed.data)` sans aucune notion de cause.
- **La carte de l'agent** : `handle` (`server/src/pina/agent.ts:386-405`, fonction `loop`) crée une carte
  (`addCard`), la rend à CrOliX en mode `validate`, ou la lance aussitôt en mode `immediate`. `runCard`
  (`agent.ts:105-132`) lance la même action du catalogue, repasse la ligne de journal en origine `pina`
  (`markPina`, `triage/journal.ts:65`), garde l'inverse (`pina/inverse.ts:68-97` : `journal.undo` quand la réponse
  porte `journalId`). `signalCards` (`agent.ts:208`) émet `card.changed` en `log`. Les cartes périmées passent par
  `expireOld` (`pina/store.ts:146`), sans événement par carte.
- **Le fichier effectif** : `fileMail` (`gmail/actions.ts:76-85`) range : il ajoute la boîte, retire INBOX, le spam
  et l'ancienne boîte, sort le mail de la corbeille, puis écrit la copie locale (`setStoredLabels`). Il est aussi
  appelé par le tri (`triage/pipeline.ts:99`), qui reste sur l'ancien chemin.
- **Les effets de métier** de `afterUserAction` pour un rangement : l'exemple appris et la proposition réglée
  (`onManualFile`, `pipeline.ts:553-566`), la ligne d'ancien journal avec de quoi tout restaurer
  (`logUser` + `snapshot`, `triage/journal.ts:70-92`, `pipeline.ts:424`).
- **Défaire** : `undo` (`triage/journal.ts:144-182`) relit les étiquettes chez Gmail (`fetchMetadata`), refuse si
  les étiquettes stables ont changé (`same`, `stable` l. 37-41 : on ignore UNREAD, IMPORTANT, CATEGORY_*),
  remet les étiquettes, restaure l'exemple, la proposition et la règle créée, puis marque `undone_at`. Aucun délai
  au serveur. Servi par `triage/routes.ts:88` (écran) et par l'action `journal.undo` (`catalog.ts:521-524`).
- **Le verrou** : `oneAtATime` (`pipeline.ts:436-447`) refuse un second geste sur le même mail (`ConflictError`).
  Il ne couvre ni le rangement à la main ni `undo`.
- **Un trou** : `guard` (`gmail/routes.ts:202-210`) ne traduit que `NotFoundError` et `BadRequestError`. Un
  `ConflictError` y devient une erreur 500 (`app.ts:154`).
- **Le contrat** : `server/src/identity.ts:2` déclare `'1.9'`. `emitEvent` (`contract/events.ts:43-50`) n'écrit que
  `type, importance, at, title, data, link, lines`. `toEvent` (l. 24-41) masque titre et lignes des événements
  `mail.*`. Les migrations sont une liste de textes SQL (`server/src/db.ts`, fin du tableau `MIGRATIONS`).

**Le core, par son comportement** (références dans l'annexe privée, donnée à l'équipe du core).

- Un événement de poste est gardé une fois (même poste, même identifiant, même date) ; un champ inconnu est ignoré.
  Chaque événement non `log` reçoit une décision de la porte d'attention, puis une ligne « Reçu. » au Journal.
- La file des notifications du téléphone se remplit depuis les événements gardés, d'après leur importance.
- Le Journal est une table d'entrées, chacune avec ses étapes et une issue stockée. Une carte de poste y a sa
  propre entrée. La liste et le détail se lisent par deux routes en lecture seule.
- Les gestes du panneau (valider une carte, « Vu ») sont tenus 5 secondes avant d'être relayés au poste.
- Le core relaie sans les lire les actions d'un poste : une route d'application vers la route du poste.

## Les choix du plan

Ce que le cadrage laisse au plan, tranché. CrOliX peut corriger chaque ligne à la validation.

1. **Le module vit dans `server/src/treatments/`** : `index.ts` (la porte, seul export utilisé du dehors),
   `store.ts` (les tables), `fact.ts` (construire un fait, écrire la phrase), `file.ts` (la sorte « ranger »),
   `lock.ts` (le verrou). *Raison : un dossier fait du test du seul écrivain une règle simple : tout ce qui est
   hors du dossier n'écrit pas.*
2. **Deux tables neuves.** `treatments` : un traitement par ligne, son état courant (`id`, `kind`, `state`,
   `object` = l'identifiant du mail, `cause`, `input`, `fingerprint`, `undoes`, `parent`, `grp`, `restore`, dates).
   `treatment_facts` : un fait par ligne, jamais modifiée, clé `(treatment, rank)`. *Raison : le cadrage veut un
   état courant lisible tel quel et des faits ajoutés dans la même transaction, pas un journal à rejouer (§ 2.2).*
   Une migration, additive. Un index unique partiel garantit un seul inverse vivant par traitement.
3. **Les identifiants.** Un traitement : `t:` + un UUID. Pour une carte de l'agent : `card:<numéro de la carte>`.
   *Raison : « quand il y a une carte, c'est le sien » (socle § 6.3), et le core joint ainsi la carte et son
   traitement sans table de correspondance.*
4. **Les états de la sorte « ranger »** : `proposed`, `done`, `refused`, `failed`, `withdrawn`. Le socle en compte
   quatre pour cette sorte : cinq ici, parce qu'une carte périmée est « retirée ». Écart à signaler à CrOliX. Un
   rangement par l'écran ou le catalogue naît directement `done` ou `failed` : le poste n'a pas d'attente à
   dire, l'appel à Gmail est court. Pas d'état « en cours » écrit : un arrêt en plein appel ne laisse rien, et la
   synchronisation relit la vérité chez Gmail. *Raison : le moins d'états, aucun fait « en cours » qui ferait entrer
   un traitement à la porte avant qu'on sache s'il a réussi.* Les mots du contrat sont en anglais :
   `proposed, held, waiting, running, uncertain, done, refused, failed, withdrawn, cancelled`. Un client qui lit un
   mot inconnu le montre tel quel.
5. **Le nom des champs neufs.** Un seul champ optionnel `fact` sur l'événement, et non quatre champs à plat :

   | Champ de `fact` | Sens (socle § 6.3) |
   | --- | --- |
   | `treatment` (texte), `rank` (entier, 1 et plus), `kind` (`mail.file`, `mail.unfile`), `state` | obligatoires |
   | `cause` : `{ by, surface }` | `by` : `crolix`, `agent`, `rule`, `natsume`, `source`... ; `surface` : `screen`, `catalog`, `card`, `core` |
   | `object` : `{ type: 'mail', id, title? }` | `title` : l'objet du mail, masqué |
   | `result` | deux lignes au plus, masquées, écrites par le poste |
   | `relation` : `{ rel: 'undoes' \| 'follows', treatment }` | le « lien » du socle |
   | `parent`, `group` | optionnels |
   | `doneAt`, `wroteAt` | les deux heures du socle |

   *Raison : `link` est déjà le chemin dans le front du poste ; un seul objet se laisse ignorer d'un coup par un core
   d'avant.* Le poste déclare `contract: '1.10'`, **provisoire** : le numéro se confirme après cette marche.
6. **Le type d'événement** est `mail.fact`. *Raison : le masquage de `toEvent` s'applique déjà à tout `mail.*` ; il
   s'étend aux textes de `fact`.* L'événement est écrit dans la même transaction que le fait (colonne `fact` de la
   table `events`, au format JSON). Le poste reste donc rejouable par `Last-Event-ID`, comme tout événement.
7. **L'importance d'un fait** se tire de la cause et de l'état, déclarée par la sorte : `log` si la cause est CrOliX
   (l'écran, le catalogue, le core) ; `info` si elle est l'agent, une règle ou Natsume ; `normal` si l'état est
   `failed`. *Raison : un geste de CrOliX ne le notifie pas ; un échec, si.* Un core d'avant n'écrit rien au Journal
   pour    un `log`, et « Reçu. » pour un `info`.
8. **Comment le core distingue un fait à état d'un événement d'avant.** Un événement porte un `fact` valide :
   `treatment` non vide, `rank` entier au moins 1, `kind` et `state` textes. Sinon c'est un événement d'avant, traité
   comme aujourd'hui. *Raison : une règle simple, sans liste d'états ou de sortes à tenir à jour (un état inconnu
   se montre tel quel).*
9. **La table de travail du core** est remplie dans la même transaction que le fait, depuis lui seul, et se refait
   depuis les faits à tout moment. Elle garde, par traitement : la sorte, l'état et le résultat du fait de plus haut
   rang, ses heures, sa relation, son parent. Un fait de rang plus bas arrivé en retard n'écrase rien.
   *Raison : le cadrage la demande « reconstructible » (§ 2.6) ; la lecture du Journal ne rejoue pas les faits.*
10. **Le test du seul écrivain** est un test unique, `server/src/treatments/one-writer.test.ts`, de deux parties.
    **Statique** : il lit les sources du serveur, hors tests, et compare trois listes exactes. Qui écrit
    `treatments` et `treatment_facts` : le module seul. Qui appelle `fileMail` : le module et le tri
    (`triage/pipeline.ts`, ancien chemin, appelé à sortir de la liste à l'étape 3). Qui écrit une ligne d'ancien
    journal pour l'action `file` : le module et le tri par règle (`logAuto`). **Dynamique** : chaque chemin (écran
    unitaire, lot, catalogue, carte) est joué sur le faux Gmail ; le test exige un traitement et un fait par mail
    touché, et aucune requête de rangement partie de Gmail sans eux. *Raison : le texte des listes est la
    décision : l'allonger exige de modifier le test, donc de le dire dans une PR.*
11. **La cause arrive au module par un second paramètre de `run`.** `ActionRegistry` passe à `run` un contexte
    `{ cause, treatment? }`. La route de l'écran fixe `{ crolix, screen }`, la route des actions du contrat
    `{ crolix, catalog }`, l'exécution d'une carte `{ agent, card }` avec son traitement. Le core ne dit pas qui le
    commande : le poste prend `crolix` par défaut et accepte un champ `cause` optionnel dans l'entrée de
    `treatment.undo`. *Raison : aucun fichier de plus ; les actions qui n'en ont pas besoin ignorent le paramètre.*
12. **Le refus d'une exécution sans proposition.** Si la cause est `agent`, le module refuse de faire le rangement
    sans traitement `proposed` passé avant : c'est lui, et lui seul, qui refuse (§ 2.2). Chez CrOliX, aucune
    carte : le geste est direct. Chez Natsume, la prise est posée (une cause, une sorte), les droits restent à
    écrire (§ 8 du cadrage) : tant que rien ne l'autorise, la cause `natsume` est refusée.
13. **L'empreinte d'un mail** : la liste triée de ses étiquettes **stables** après le rangement, c'est-à-dire sans
    UNREAD, IMPORTANT ni CATEGORY_* (la règle de `stable`, `triage/journal.ts:37-41`). Écrite avec le fait `done`.
    *Raison : c'est la règle que Lun'Acedia tient déjà et que ses tests figent. Le cadrage la dit plus étroite
    (« ses boîtes ») : l'étroitesse se déclare par sorte à l'étape 3.* **Relue** chez Gmail par `fetchMetadata`,
    jamais dans la copie locale, sous le verrou du mail.
14. **Le verrou par mail** : `busy` et `oneAtATime` quittent `pipeline.ts` pour `treatments/lock.ts`. Le tri
    l'importe. Le module le prend pour tout rangement et tout défaire. `guard` apprend le 409 (`ConflictError`).
    *Raison : un seul verrou pour un mail, qu'il vienne du tri ou d'un geste.* Un changement voulu : un rangement à
    la main pendant une validation du même mail répond 409 (avant : ils se croisaient).
15. **Défaire** : l'action `treatment.undo`, effet `write`, entrée `{ id, cause? }`. Le module crée un traitement
    `mail.unfile`, relié (`relation: undoes`) au premier, pris sous verrou, qui relit Gmail, compare l'empreinte,
    remet les étiquettes, restaure l'exemple, la proposition et la règle créée (la même restauration que
    `undo`, lue dans `restore`), écrit son fait `done`, et marque le premier « défait ». Le premier reste `done`.
    Défaire un défaire est refusé (« déjà défait : ranger à nouveau »). Un refus (mail bougé, déjà défait, inconnu)
    ne crée aucun traitement : seule la réponse porte la raison, avec les mêmes textes qu'aujourd'hui. La route
    `POST /api/journal/:id/undo` et l'action `journal.undo` renvoient au module quand la ligne vient d'un
    traitement `file`.
16. **L'ancien journal du poste reste écrit, par le module.** Chaque rangement écrit toujours sa ligne d'ancien
    journal (colonne neuve `treatment`), et `journalId` reste dans les réponses. C'est un effet dérivé du module
    (§ 2.3, effet 3 : ce que les écrans rafraîchissent), pas un second écrivain. *Raison : le toast « Annuler »,
    l'écran Journal, `journal.list`, `day.digest` et `stats.today` continuent de marcher sans toucher un écran
    (§ 7 : les chemins se rebranchent avant que le stockage change).* Les lignes déjà écrites ne sont pas
    converties.
17. **La phrase du résultat** se reprend de la branche gelée (`phrase.ts`) : une seule fonction écrit la phrase, le
    poste l'écrit dans `fact.result`. Pour un rangement, c'est « Rangé dans École, à la main » ; le cadrage garde
    cette phrase (§ 5).
18. **Un lot par l'écran** : un traitement par mail, tous avec le même `group` (un identifiant tiré au geste), tous
    les faits montent. Le repli en une ligne, et le choix « un fait par mail ou un par lot » (§ 2.4), se décident
    après mesure : hors de cette marche.
19. **Le fait d'une carte** : la carte naît avec son traitement `proposed` (fait de rang 1). Valider lance
    l'action avec ce traitement : `done` ou `failed` (rang 2). Refuser : `refused`. Une carte périmée :
    `withdrawn`, raison « expirée ». « Modifier » reste une opération de la carte ; le fait `done` dit ce qui a été
    fait, et le traitement garde la boîte proposée.
20. **Le core et les cartes.** L'entrée d'ancien Journal d'une carte de poste reste écrite (elle nourrit « À
    trancher » et les gestes) mais la liste et le détail du Journal la cachent quand un traitement du même numéro de
    carte existe. *Raison : une ligne par carte, sans rien convertir.* La porte d'attention : un traitement est
    admis une fois, à son premier fait. Si ce fait est `proposed`, sa carte est son arrivée, et le traitement est
    seulement marqué vu. Un fait `failed` ou `uncertain` est admis une seconde fois. Seul le fait admis écrit
    l'événement que lit la file des notifications.

## L'ordre, et pourquoi

1. **Figer** (tâches 2 et 8) : les tests de caractérisation, poste et core, sont écrits et commités en premier, sur
   `main`. Ils décrivent ce que les frontières répondent aujourd'hui. Ils ne jugent pas.
2. **Le contrat** (tâche 1) : la forme du fait, avant que poste et core la codent chacun de son côté.
3. **Le poste, du centre vers les bords** (tâches 3, 4, 5, 7) : le module et ses tables, puis le rebranchement
   des chemins, puis la carte, puis l'émission. Le test du seul écrivain (tâche 6) s'écrit tôt, rouge.
4. **Le core** (tâches 9 et 10) : il se développe en parallèle du poste, contre la forme du contrat et un événement
   d'exemple commun, sans attendre le poste.
5. **La preuve** (tâche 12) : les deux ensemble, en local.

## Qui, et ce qui part en parallèle

| Tâche | Agent | Dépend de | Parallèle avec |
| --- | --- | --- | --- |
| 1. Contrat 1.10 provisoire | développeur général (lun-docs) | | 2, 8 |
| 2. Caractérisation du poste | `lun:testeur` | | 1, 8 |
| 3. Module : tables, porte, faits | développeur général (lun-acedia) | 2 | 8, 9 |
| 4. « Ranger » par l'écran et le catalogue, défaire | développeur général | 3 | 7, 9, 10 |
| 5. La carte de l'agent | développeur général | 4 | 7, 9, 10 |
| 6. Le test du seul écrivain | `lun:testeur` | 2 | 3 (rouge jusqu'à la tâche 5) |
| 7. Émission du fait, contrat 1.10 | développeur général | 1, 3 | 4, 5, 9 |
| 8. Caractérisation du core | `lun:testeur` | | 1, 2 |
| 9. Le core garde les faits et calcule la ligne | `lun:dev-core` | 1, 8 | 3 à 7 |
| 10. La porte, les notifications, le relais | `lun:dev-core` | 9 | 4, 5, 7 |
| 11. Les écrans, vus dans Chrome | `lun:dev-front` | 4, 9 | 5, 10 |
| 12. La preuve de bout en bout | `lun:testeur` | 4, 5, 7, 10, 11 | |
| 13. Les écrits et les PR | développeur général, puis `lun:livreur` | 12 | |

`lun:reviewer` relit chaque tâche avant la suivante. Il n'existe pas d'agent propre à Lun'Acedia : un développeur
général prend les tâches 3, 4, 5 et 7, dans le worktree du poste. Le poste et le core avancent en même temps dès que
les tâches 1, 2 et 8 sont commitées.

## Tâches

### 1. Le contrat 1.10 provisoire (lun-docs)

- [ ] **Fichiers :** `standards/contrat-satellite.md` ; `registry.yaml` si un champ de version y est tenu (à
      vérifier) ; la fiche de flux « mails entrants » si elle décrit le rangement à la main.
- [ ] **À faire.** Écrire dans le contrat : le champ optionnel `fact` de `LunEvent` (choix 5), le type d'événement
      `mail.fact`, l'action `treatment.undo`, les mots d'état (choix 4), la règle « un fait est gardé une fois par
      `(treatment, rank)` », la règle « un état inconnu se montre tel quel », la phrase de version : « La v1.10
      ajoute `fact`, optionnel ; un core plus ancien l'ignore. » Le tout **en 150 lignes** : il y en a 150 aujourd'hui,
      il faut donc resserrer d'autant le texte déjà écrit (la section Versionnement est la plus longue). Ne rien
      retirer de ce qu'il dit.
- [ ] **Test d'abord :** `npm run check` rouge dès que le fichier dépasse 150 lignes ; c'est le test.
- [ ] **Preuve :** `npm run check` et `npm run sync:check` dans lun-docs.
- [ ] **Exclu :** la forme complète d'un fait pour les autres sortes, la tenue, la route de tenue (étape 2). Le texte
      dit « 1.10 provisoire, confirmée après la première marche ».
- [ ] **Reprise de la branche gelée :** non. Elle ajoutait `result`, `treatment` et `group` à plat dans le contrat
      1.10 ; le modèle les regroupe dans `fact`.

### 2. Caractérisation du poste (`lun:testeur`, lun-acedia)

- [ ] **But :** figer ce que les frontières touchées répondent aujourd'hui, **sans rien changer au code**, sur
      `main`. Chaque test porte « caractérise l'état d'avant » dans son nom. Les tests déjà présents sont listés,
      pas recopiés (`gmail/actions.test.ts`, `contract/catalog.test.ts:135,275-355,522-525`,
      `triage/journal.test.ts:100-135`, `contract/digest.test.ts:147,279`, `pina/agent.test.ts:431-438`) ; le
      testeur écrit ce qui manque.
- [ ] **Fichiers à créer :** `server/src/treatments/before.test.ts` (nom provisoire, supprimé ou fondu dans les
      tests de la tâche 4 quand le module existe). Il couvre :
  - **Routes de l'écran** : `POST /api/mail/:id/file` répond `{ id, before, after, journalId }` ; une boîte
    inconnue répond 400 ; un mail inconnu 404 ; `POST /api/mail/batch` avec `{ kind: 'file' }` répond un tableau de
    changements avec `journalId`, un mail à la fois, et s'arrête au premier échec en gardant les précédents.
  - **Événements** : ce que le poste émet aujourd'hui pour chacun des trois chemins : rien par l'écran (sauf
    `mail.changed` en `log` quand une proposition attendait), rien par le catalogue, `card.changed` en `log` par
    une carte de l'agent. Le test compte les lignes de la table `events`.
  - **Cartes** : la carte d'un `mail.file` proposé par l'agent (`GET /lun/v1/cards`, `GET /lun/v1/cards/:id`) : `kind`,
    `title`, `lines`, `link` (`#/mail/<id>`), statut ; valider donne `done`, refuser `refused`, une carte d'hier
    `expired` ; `POST /lun/v1/cards/:id/accept` avec `values` n'est pas pour cette carte.
  - **Catalogue** : `GET /lun/v1/actions` liste `mail.file` (effet `write`, entrée `id` et `boxId`) ;
    `POST /lun/v1/actions/mail.file` répond `{ ok: true, result: { id, before, after, journalId } }` ; une boîte
    inconnue répond 400.
  - **Défaire** : `POST /api/journal/:id/undo` : 200 avec les étiquettes d'avant ; 409 « déjà annulée » ; 409 quand
    l'étiquette stable a bougé ; ne compte pas UNREAD, IMPORTANT ni CATEGORY_* ; 404 pour une ligne inconnue ;
    l'exemple appris et la proposition réglée sont rendus ; la règle créée par « retenir pour cet expéditeur » est
    retirée si elle n'a pas changé.
  - **Le trou du 409** : un second geste du tri sur le même mail répond aujourd'hui `ConflictError` ; un rangement
    à la main en même temps **n'est pas** refusé. Les deux sont figés comme tels : le second est un changement voulu.
- [ ] **Preuve :** `npm test` vert sur `main`, puis commit seul (`test: pin what filing a mail answers today`).
- [ ] **Exclu :** toute autre sorte, le tri, les propositions autrement que par leurs effets sur le rangement.

### 3. Le module : les tables, la porte, les faits (lun-acedia, développeur général)

- [ ] **Fichiers :** `server/src/db.ts` (une migration, additive : `treatments`, `treatment_facts`, colonne
      `treatment` de `journal`, colonne `fact` de `events`) ; `server/src/treatments/index.ts`, `store.ts`,
      `fact.ts`, `lock.ts` (le verrou, déplacé de `pipeline.ts:436-447`) ; leurs tests ; `server/src/types.ts`
      (types de `Fact`, `TreatmentState`).
- [ ] **À faire.**
  - Les tables du choix 2, l'index unique partiel d'un seul inverse vivant.
  - `index.ts` expose une porte étroite : `proposeFile`, `fileMail` (la sorte, pas la fonction de Gmail),
    `decideCard`, `undo`, `withdraw`. Chacune prend une cause et renvoie ce que son appelant rendait avant.
  - **Toute transition est une transaction locale** : la ligne `treatments`, le fait (rang suivant), la ligne
    d'ancien journal, les effets de métier, l'événement. Tout ou rien. L'appel à Gmail se fait avant, jamais dans
    la transaction.
  - Une transition conditionnelle : de tel état vers tel autre, sinon « déjà tranché » (socle § 6.2). Deux
    décisions au même instant n'en font qu'une.
  - `fact.ts` écrit le fait et sa phrase. **Reprise de la branche gelée : `phrase.ts` et `phrase.test.ts`, tels
    quels** ; le reste de la branche ne se reprend pas (ses colonnes à plat, la fenêtre d'annulation de 10 s, le
    champ `undoable`).
  - Le verrou : `pipeline.ts` importe `lock.ts` ; son comportement ne change pas.
- [ ] **Tests d'abord :** une base vide ; chaque transition légale écrit un fait de rang suivant ; une transition
      illégale est refusée et n'écrit rien ; une panne au milieu de la transaction n'en laisse rien ; un fait
      rejoué (même `(treatment, rank)`) n'écrit pas deux fois ; le verrou refuse le second geste ; la migration
      s'applique deux fois sans erreur (une base déjà migrée).
- [ ] **Preuve :** `npx vitest run server/src/treatments` ; `npm test` entier (les tests de la tâche 2 restent verts).
- [ ] **Exclu :** le rebranchement d'un chemin (tâches 4 et 5) ; l'émission SSE (tâche 7).

### 4. « Ranger » par l'écran et le catalogue, et défaire (lun-acedia, développeur général)

- [ ] **Fichiers :** `server/src/treatments/file.ts` (+ test) ; `server/src/gmail/routes.ts` (écran unitaire et lot,
      `guard`) ; `server/src/app.ts` (le crochet `onAction` ne traite plus `file`) ; `server/src/contract/catalog.ts`
      (`mail.file` ; l'action `treatment.undo` ; `journal.undo` renvoie au module pour une ligne d'un traitement) ;
      `server/src/contract/actions.ts` (le second paramètre de `run`, choix 11) ; `server/src/contract/routes.ts`
      (la route des actions passe `{ crolix, catalog }`) ; `server/src/triage/routes.ts` (la route d'annulation
      renvoie au module pour une ligne d'un traitement) ; `server/src/gmail/actions.ts` (`applyOp` perd son cas
      `file`) ; `server/src/triage/pipeline.ts` (`onManualFile` et `snapshot` exportés pour le module).
- [ ] **À faire.**
  - `file.ts` : l'effet. Il appelle `fileMail` de `gmail/actions.ts` (inchangée, toujours utilisée par le tri), puis
    lit les étiquettes d'après, fixe l'empreinte (choix 13), écrit la transition `done` avec ses effets : l'exemple
    appris, la proposition réglée, la ligne d'ancien journal avec `restore`, `mail.changed` quand une proposition
    attendait. Une erreur de Gmail écrit `failed` avec sa raison et relève l'erreur comme aujourd'hui. Une boîte
    inconnue ou un mail introuvable ne crée aucun traitement (400, 404 comme aujourd'hui).
  - Le lot : un `group` par geste, un traitement par mail, la boucle d'aujourd'hui (un à un, le premier échec
    arrête).
  - Le rebranchement : les deux chemins ne contiennent plus de code de rangement. La réponse garde ses champs
    (`id`, `before`, `after`, `journalId`) et gagne `treatment`.
  - `treatment.undo` et `mail.unfile` : choix 15. Le refus « mail changé » relit Gmail sous le verrou.
  - `guard` traduit `ConflictError` en 409.
- [ ] **Changements voulus par rapport à la tâche 2, seuls autorisés à toucher un test de caractérisation :**
      (a) un rangement à la main pendant un geste du tri sur le même mail répond 409 ; (b) la réponse gagne
      `treatment` ; (c) un rangement écrit un traitement et un fait de plus. Tout autre test de la tâche 2 reste
      vert sans modification.
- [ ] **Tests d'abord :** par l'écran (unitaire, lot de 3 dont un échec au milieu), par le catalogue : un traitement
      `done`, un fait, une ligne d'ancien journal reliée, l'exemple appris, la proposition réglée ; la phrase du
      résultat ; l'empreinte ; défaire : traitement `mail.unfile` relié, un seul inverse (le second répond « déjà
      défait »), refusé si une étiquette stable a bougé (relu chez Gmail, la copie locale volontairement fausse),
      accepté si seul UNREAD a bougé, exemple, proposition et règle restaurés, le premier reste `done` ; la ligne
      d'ancien journal est marquée annulée ; deux défaire en même temps sur le même mail : un seul passe.
- [ ] **Preuve :** `npx vitest run server/src/treatments server/src/gmail server/src/contract server/src/triage` ;
      puis `npm test`, `npm run lint`, `npm run typecheck`.
- [ ] **Exclu :** archive, corbeille, spam, étiquettes, lu, sortie de corbeille : ils gardent `applyOp` et
      `afterUserAction`. Le tri, la validation, la correction et le refus d'une proposition. `Mailbox.svelte` et les
      écrans : aucun changement attendu.

### 5. La carte de l'agent (lun-acedia, développeur général)

- [ ] **Fichiers :** `server/src/pina/agent.ts` (`handle`, `runCard`, `refuseCard`, `expireCards`, `expireCard`) ;
      `server/src/pina/store.ts` (colonne `treatment` de `pina_cards`, par migration) ; `server/src/pina/inverse.ts`
      (aucun changement attendu : la réponse porte toujours `journalId`) ; `server/src/contract/routes.ts`
      (`toContractCard` : aucun changement) ; leurs tests.
- [ ] **À faire.** À la création d'une carte dont l'action est `mail.file`, le module écrit `proposed`
      (`card:<id>`, rang 1). `runCard` lance l'action avec `{ agent, card }` et le traitement : `done` ou
      `failed`. `refuseCard` : `refused`. `expireCards`/`expireOld` : une carte `mail.file` périmée devient
      `withdrawn`, raison « expirée » ; le module est appelé avec la liste des cartes que `expireOld` va
      changer (la lire avant l'UPDATE). Mode `immediate` : la carte et son traitement naissent et se règlent dans la
      foulée. Sans traitement `proposed`, l'agent n'a aucun moyen d'exécuter un rangement (choix 12) : un test le
      prouve en appelant l'action avec la cause `agent` sans carte.
- [ ] **Tests d'abord :** carte validée, refusée, périmée (hier), validée après « Modifier » (le fait dit la boîte
      finale), carte en mode `immediate`, appel direct refusé ; l'inverse de la carte (`journal.undo`) renvoie
      bien au module et crée un `mail.unfile` ; le test de caractérisation des cartes de la tâche 2 reste vert.
- [ ] **Preuve :** `npx vitest run server/src/pina server/src/contract server/src/treatments`, puis `npm test`.
- [ ] **Exclu :** les autres actions de l'agent (agenda, tâches, brouillons) ; le règlement d'une proposition de
      tri quand le mail bouge (la réévaluation, étape 3).

### 6. Le test du seul écrivain (`lun:testeur`, lun-acedia)

- [ ] **Fichier :** `server/src/treatments/one-writer.test.ts`.
- [ ] **À faire.** Le choix 10, en deux parties, avec les trois listes exactes. Il est écrit **tout de suite après la
      tâche 2** ; il est rouge tant que les tâches 4 et 5 n'ont pas rebranché les chemins, et on ne le relâche pas.
      Ajouter ensuite, une fois, un appel de test `fileMail` dans un fichier factice hors liste : le test doit
      échouer, puis on retire le fichier factice (la preuve que la règle mord).
- [ ] **Preuve :** `npx vitest run server/src/treatments/one-writer.test.ts`, vert à la fin de la tâche 5.
- [ ] **Exclu :** couvrir les autres sortes : leurs listes s'ajoutent à leur marche.

### 7. L'émission du fait, la version du contrat (lun-acedia, développeur général)

- [ ] **Fichiers :** `server/src/contract/events.ts` (`emitEvent` et `toEvent` gèrent `fact`) ;
      `server/src/types.ts` (`LunEvent.fact`) ; `server/src/identity.ts` (`CONTRACT = '1.10'`) ;
      `server/src/treatments/index.ts` (l'événement `mail.fact`, son importance : choix 7) ;
      `server/src/contract/health.test.ts` et les tests qui lisent la version ; la fixture de l'événement d'exemple.
- [ ] **À faire.** Un seul événement par fait, écrit dans la même transaction. `toEvent` masque `fact.result` et
      `fact.object.title` comme le titre (`mask`). Le corps d'un mail ne sort jamais. L'événement d'exemple est la
      fixture commune avec le core : le même JSON, recopié dans le test du core (tâche 9).
- [ ] **Tests d'abord :** le fait d'un rangement par l'écran donne un événement `mail.fact` d'importance `log`, qui
      porte `fact` au complet ; la reprise par `Last-Event-ID` le rejoue ; un secret dans le sujet est masqué ;
      `GET /lun/v1/health` dit `1.10` ; un événement d'avant (`mail.changed`) est inchangé ; `leak.test.ts` reste vert.
- [ ] **Preuve :** `npx vitest run server/src/contract server/src/treatments`, puis `npm test`.
- [ ] **Exclu :** le choix de ne pas émettre un fait par mail pour un lot (hors de la marche) ; la purge des faits
      par âge (la durée est écrite avec la sorte : 90 jours, à confirmer ; la purge arrive à l'étape 2).

### 8. Caractérisation du core (`lun:testeur`, lun-anima)

- [ ] **But :** figer, sur `main`, ce que les frontières touchées du core font aujourd'hui. Aucun changement de code.
- [ ] **À couvrir** (par comportement ; les fichiers sont dans l'annexe privée) :
  - un événement de poste est gardé une fois ; un rejeu change seulement le curseur ; un champ inconnu est
    ignoré, un événement mal formé est jeté ;
  - un événement `log` n'entre pas au Journal ; un autre y entre avec son titre et « Reçu. » ; une urgence entre
    « à trancher » ;
  - la décision de la porte d'attention pour `log`, `info`, `normal` et `urgent`, et sa trace une fois par arrivée ;
  - ce que lit la file des notifications d'un événement `normal` et d'un `log` ;
  - la liste du Journal et son détail : forme des lignes, période, filtre de poste, recherche ; l'entrée d'une
    carte de poste et son issue ;
  - le relais d'une action vers un poste : la route d'application transmet la réponse du poste telle quelle, y
    compris un `{ ok: false, error }` ;
  - le geste tenu 5 secondes (annuler pendant la tenue, relais après).
- [ ] **Preuve :** `npm test` du core, vert sur `main` ; un commit seul (`test: pin what the core does with a post's
      events`).
- [ ] **Exclu :** la voix, la présence, la conversation, les routines.

### 9. Le core garde les faits et calcule la ligne (`lun:dev-core`)

- [ ] **À faire** (le comportement ; les fichiers sont dans l'annexe privée).
  - Reconnaître un fait à état (choix 8) et le garder dans une table à part, une seule fois par
    `(poste, traitement, rang)`.
  - Remplir la table de travail (choix 9) dans la même transaction.
  - **Ne pas écrire « Reçu. »** pour un fait à état : la ligne du Journal est calculée. L'ancien chemin reste pour
    tout événement sans `fact`.
  - La liste et le détail du Journal rendent la ligne calculée : titre (la phrase du résultat), poste, heure,
    issue (celle de l'état), étapes (les faits, par rang), relation (« défait… », « défait par… »), parent. Les deux
    lignes d'un rangement et de son défaire sont deux lignes, chacune disant son lien. La ligne d'un traitement dont
    le numéro est celui d'une carte cache l'entrée d'ancien Journal de cette carte (choix 20), sans toucher à la base.
  - Un fait en retard (rang plus bas que l'état connu) s'ajoute à ses étapes sans changer l'issue.
- [ ] **Tests d'abord :** la fixture de la tâche 7 est reçue : une ligne, état `done`, étape de rang 1 ; le même
      événement rejoué : rien de plus ; un fait de rang 2 reçu avant le rang 1 : deux étapes dans l'ordre, issue du
      rang 2 ; un événement sans `fact` : sa ligne « Reçu. » comme avant (le test de la tâche 8 reste vert) ; une
      carte `card:12` et son traitement : une seule ligne dans la liste, le détail et la recherche, et la carte
      reste « à trancher » tant qu'elle attend ; le traitement `mail.unfile` relié à `mail.file` : deux lignes qui
      se nomment ; la table de travail se reconstruit depuis les faits et donne le même résultat ; un fait de
      forme invalide (rang négatif, traitement vide) est traité comme un événement d'avant.
- [ ] **Preuve :** `npm test` du core, `npm run lint`, `npm run typecheck`, `npm run format:check`.
- [ ] **Reprise de la branche gelée du core :** **rien ne se reprend**. Elle modifie une entrée au fil du
      traitement et la clôt par le temps : c'est ce que le cadrage change (§ 4 et § 5). Elle sert de lecture, pour
      les cas qu'elle avait trouvés (le rejeu, l'ordre).
- [ ] **Exclu :** « À trancher » comme vue, les gestes tenus, la mémoire des refus, tout autre poste, la conversion
      des lignes d'avant, tout écran neuf. Le Journal du core **ne repart pas vide** dans cette marche (cadrage § 9,
      point 4 : c'est à la bascule du core, étape 4).

### 10. La porte d'attention, les notifications, le relais (`lun:dev-core`)

- [ ] **À faire.**
  - La règle du choix 20 : un traitement est admis une fois. Une clé d'arrivée par traitement. Premier fait
    `proposed` : sa carte est l'arrivée, le traitement est marqué vu. Un fait `failed` ou `uncertain` est admis une
    seconde fois. Seul le fait admis écrit l'événement ordinaire que lit la file des notifications.
  - Le relais d'une action : aucun code neuf attendu. Un test prouve que `treatment.undo` passe tel quel, avec sa
    réponse, y compris un refus avec sa raison.
  - **Aucun geste tenu** pour ce relais (cadrage § 3 : un geste qui se défait s'exécute tout de suite). Les gestes
    tenus des cartes ne changent pas.
- [ ] **Tests d'abord :** un traitement à deux faits (`proposed`, puis `done`) : une seule décision d'arrivée, aucune
      ligne de plus dans la file des notifications ; `done` seul d'une cause `agent` (`info`) : une arrivée ; un
      `failed` : une seconde arrivée, une notification ; un fait de cause CrOliX (`log`) : aucune notification ; la
      trace garde une ligne par traitement ; le relais renvoie `{ ok: false, error }` sans le modifier.
- [ ] **Preuve :** `npm test` du core, puis les barrières.
- [ ] **Exclu :** la parole d'une urgence, la lettre du matin, tout changement de palier.

### 11. Les écrans, vus dans Chrome (`lun:dev-front`)

- [ ] **But :** vérifier, sans dessiner. **Le poste** : le toast « Annuler » et l'écran Journal d'un rangement à la
      main marchent comme avant (la réponse porte toujours `journalId`) ; un 409 de verrou ne casse pas
      `Mailbox.svelte` (message lisible, pas de blocage). **Le core** : la liste et le détail du Journal montrent
      une ligne calculée sans erreur de console, y compris quand elle porte un type ou un état que l'écran ne
      connaît pas (montré tel quel, sans pastille).
- [ ] **À faire seulement si l'un casse :** le plus petit correctif, dit à CrOliX. Aucun dessin, aucun bouton
      « Défaire » dans le Journal du core (question 1).
- [ ] **Preuve :** captures aux largeurs bureau et téléphone ; console propre ; `npm test` des vues du poste.
- [ ] **Exclu :** tout écran neuf (cadrage § 8 : le dessin vient après le modèle).

### 12. La preuve de bout en bout, en local (`lun:testeur`)

- [ ] **Mise en place :** le poste en mode démo (Google simulé, base jetable), le core local relié à lui (base de
      recette). Les ports de recette habituels. Aucune clé réelle, aucune donnée réelle (Camille, Hugo et Inès,
      mails inventés). Sauvegarde de la base de recette avant, puis retrait des temporaires.
- [ ] **Scénario, une étape à la fois :**
      1. Ranger le mail de Camille dans « Factures », à l'écran du poste. Le toast « Annuler » est présent.
      2. Le Journal du core montre une ligne « Rangé dans Factures, à la main », état « Fait ».
      3. Par la route de relais du core, appeler `treatment.undo` : le mail revient en boîte de réception.
      4. Le Journal du core montre **deux lignes**, chacune disant son lien. Le premier traitement reste « Fait ».
      5. Appeler `treatment.undo` une seconde fois : refusé, « déjà défait ».
      6. Ranger un autre mail, le déplacer à la main dans Gmail (le faux), puis défaire depuis le core : refusé avec
         la raison « Le mail a changé depuis ».
      7. Variante agent : une carte « ranger » validée : une ligne, une arrivée à la porte, une seule notification.
- [ ] **Preuve :** le relevé daté, les sorties de commande, les captures des deux écrans dans Chrome. Chaque
      écart est une issue.
- [ ] **Exclu :** le NAS, l'instance, toute donnée réelle.

### 13. Les écrits et les PR

- [ ] **À faire.** Contrat 1.10 définitif pour ce qui a été éprouvé ; les fiches de flux touchées ; la liste « ce qui
      reste sur l'ancien chemin » (ci-dessous) recopiée dans le contrat ou la fiche ; ce plan coché et ses « Non
      vérifié » mis à jour ; trois PR en brouillon (lun-docs, lun-acedia, core), jamais fusionnées par l'agent.
- [ ] **Preuve :** `npm run check`, `npm run sync:check` ; les barrières des deux autres dépôts.

## La bascule de cette marche

- **Une sorte bascule d'un coup.** « Ranger un mail » passe sur le module pour ses trois chemins dans la même
  PR du poste. Jamais d'interrupteur qui garderait les deux écrivains : un interrupteur serait deux écrivains.
- **Ce qui reste sur l'ancien chemin** : archiver, corbeille, spam, étiquettes, lu, sortie de corbeille ; le tri par
  règle et par l'IA ; la validation, la correction et le refus d'une proposition ; `journal.undo` pour les lignes
  d'avant ; les cartes des autres actions ; **au core** : tous les autres événements et leurs lignes « Reçu. », les
  cartes, les gestes tenus 5 secondes, le Journal des routines, de la demande confiée et du reste. Le Journal du
  core ne repart pas vide.
- **Les lignes d'avant** : lisibles, figées, jamais converties.
- **Le retour arrière.** Les changements sont additifs : tables neuves, colonnes neuves, un champ ignoré. Le poste
  écrit toujours l'ancienne ligne de journal : l'image précédente la lit. Retour : une sauvegarde de la base du poste
  et du core avant la bascule (la copie du jour du poste suffit, celle du core se fait à la main), puis l'image
  précédente. Les tables neuves restent, inutilisées.
- **Cette marche ne bascule rien sur l'instance** : pas de version, pas de déploiement. Le calendrier du rodage se
  décide après la preuve (issue #260).

## Ce que la branche gelée apporte

Branche `feat/remontee` de lun-acedia et du core, jamais poussée (chantier #255). Le cadrage (§ 5) garde la phrase et
refait la clé et la fin par le temps.

| Morceau | Décision |
| --- | --- |
| `triage/phrase.ts`, `phrase.test.ts` (poste) | **Repris** tels quels (tâche 3) |
| Colonnes `result`, `treatment`, `grp` à plat sur `events` | Pas repris : un seul champ `fact` (choix 5) |
| `UNDO_WINDOW_MS` (10 s), `undoable`, `undo-window.svelte.ts` | Pas repris : défaire n'a pas de délai (§ 2.5) |
| Journal du poste lisant la phrase du serveur (`Journal.svelte`) | Hors marche : étape 3 (écrans) |
| Pipeline du tri émettant `result` | Pas repris : le tri reste hors marche |
| Ses tests de ce que le poste envoie | Lus pour les cas ; recopiés seulement quand ils décrivent un cas encore vrai |
| Tout le code du core de la branche | Pas repris (tâche 9) |

## La durée

Estimation, non mesurée, en jours de travail d'un agent. Le chemin le plus long passe par 2, 3, 4, 5, 12.

| Tâches | Jours |
| --- | --- |
| 1, 2, 8, 6 (en parallèle) | 2 |
| 3, 4, 5, 7 (poste) | 4 à 5 |
| 9, 10 (core, en parallèle du poste) | 3 |
| 11, 12, 13 | 2 |
| Relectures, corrections | 1 à 2 |

Environ 12 jours de travail cumulés, 7 à 9 jours de calendrier avec le parallélisme. Elle se corrige à la fin de la
tâche 4.

## Ce qui casse si on se trompe

- **Deux écrivains pour une même sorte** : un rangement qui écrit à côté du module. Le test de la tâche 6 existe pour
  ça. La liste est exacte, jamais élargie sans le dire.
- **Un rangement fait chez Gmail, sans fait** : l'appel réussit, la transaction locale échoue. La synchronisation
  corrige l'objet, mais le fait manque. Limite connue, dite en bas ; le module écrit d'abord ses effets locaux
  dans une seule transaction pour la réduire.
- **Un core d'avant qui reçoit des `info`** : il écrit « Reçu. » pour chaque rangement de l'agent. Accepté : un poste
  nouveau peut sortir avant le core, et le bruit est borné aux gestes de l'agent.
- **Un défaire accepté à tort** : l'empreinte est relue chez Gmail sous le verrou ; le test de la tâche 4 le pousse
  avec une copie locale volontairement fausse.
- **Le volume** : un lot de 500 monte 500 faits. Non mesuré (cadrage § 10).

## Hors périmètre

- Toute autre sorte : archiver, corbeille, spam, étiquettes, créer une règle, envoyer, supprimer pour de bon, l'agenda,
  les tâches, les brouillons. Le tri automatique et la proposition de tri (valider, corriger, refuser).
- Lun'Avaritia, la tenue (une durée par sorte, la route), les lots (leur repli, le choix du fait par lot), la parole,
  la présence, l'émotion, la mémoire des refus.
- La conversion des anciennes entrées, le Journal du core vide, la purge des faits par âge.
- Tout dessin d'écran neuf, y compris un bouton « Défaire » au Journal du core.
- Tout déploiement et toute version.
- La réévaluation des traitements non finis quand l'objet change (un mail archivé retire sa proposition).
- « Annule » dit ou écrit à Natsume ; les droits de Natsume (cadrage § 8).
- **Ensuite** (cadrage § 7) : la forme d'un fait et les déclarations de sorte écrites au contrat ; les autres gestes de
  mail ; le Journal et « À trancher » en vues, avec la règle de la porte ; les cartes de l'agent, l'agenda, les
  tâches ; Lun'Avaritia ; les traitements du core.

## Questions pour CrOliX

Seulement celles qui changent ce qui est construit. Chaque question porte son défaut : le plan le suit sans réponse.

1. **« Défaire depuis le core » : un bouton ou seulement la route ?** Défaut : la route de relais seule, aucun bouton
   (le cadrage exclut tout dessin neuf). Un bouton dans le détail du Journal est une tâche de plus pour `lun:dev-front`,
   à dessiner avec CrOliX.
2. **« Une seule notification » : laquelle ?** Défaut (choix 7) : un geste de CrOliX, par l'écran ou depuis le core, ne
   le notifie pas ; un geste de l'agent donne une arrivée à la porte ; un échec en donne une seconde. La preuve montre
   alors zéro notification pour le rangement et son défaire à la main, et une seule pour la carte. Si CrOliX veut
   voir une notification dans le scénario écran puis core, la table d'importance change.
3. **L'empreinte** : toutes les étiquettes stables (la règle d'aujourd'hui, défaut), ou ses boîtes seulement, comme le
   cadrage l'écrit ? Seule la seconde laisserait défaire un rangement après la pose d'une étiquette à la main.

## Limites

- Le plan est fait de lectures. Aucun test n'a été lancé, aucun serveur démarré.
- Les cinq états de la sorte contredisent d'un état les quatre du socle : à confirmer (choix 4).
- Le verrou commun au tri et aux gestes change un comportement visible (le 409), voulu.
- Un fait peut manquer après un appel à Gmail réussi si la transaction locale échoue.

## Non vérifié

- Les références de code viennent de la copie `graphe` de Lun'Acedia (`3d3de31`) et du core (`7026439`), lues le 01/12.
  Je n'ai pas comparé ces copies à la tête distante de `main`.
- Que `FakeGmail` (`server/src/testing/fake-gmail.ts`) garde un journal de ses requêtes assez fin pour la partie
  dynamique du test du seul écrivain : le harnais d'appels (`fakeFetch`) en garde un, pas lu jusqu'au bout.
- Que `Mailbox.svelte` et `Pending.svelte` montrent bien une erreur 409 : à voir en tâche 11.
- Que le core lit la version du poste comme deux entiers (« 1.10 » après « 1.9 ») : repris du plan du chantier #255,
  non relu.
- Que `registry.yaml` tient la version du contrat : à voir en tâche 1.
- Que le mode démo du poste et le core local se relient sans clé réelle : non essayé.
- Que `treatment.undo` exposé au catalogue devienne aussi un outil de l'agent (toute action du catalogue l'est) : à
  décider avec les droits de Natsume ; le plan suppose que c'est sans danger tant que la cause `natsume` est refusée.
- Le volume des faits d'un lot de 500, et le coût de la table de travail du core, sur une journée réelle.
- La durée de conservation des faits (90 jours) n'est pas décidée par CrOliX.
- Que l'écran du Journal du core affiche sans erreur un état ou un type nouveau : tâche 11.
- Les sources de la veille n'ont pas été rouvertes (cadrage § 10).
