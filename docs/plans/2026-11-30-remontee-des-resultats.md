# Ce que les postes font remonter au core. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#255. **PR :** Lun-Ecosystem/lun-docs#256 (brouillon : cadrage, plan, contrat,
> dictionnaire, coches). **Cadrage :**
> [`2026-11-30-remontee-des-resultats-cadrage.md`](../specs/2026-11-30-remontee-des-resultats-cadrage.md).
> Voisines : Lun-Ecosystem/lun-acedia#144 (l'agent ne regarde que la réception), Lun-Ecosystem/lun-avaritia#68 (les
> traces), Lun-Ecosystem/lun-anima#135 et #200 (le Journal), Lun-Ecosystem/lun-docs#245 (la part « résultat »).
>
> **Niveau : `niveau:critique`.** Le contrat change (1.10) et le Journal du core est refait dans ses trois parts
> (titre, résultat, issue) : c'est une refonte transverse au sens de `standards/workflow.md`.
>
> **État :** rédigé puis contesté le 30/11 (objections intégrées ou réfutées en fin de plan). **Validé par CrOliX
> le 01/12**, avec ses deux précisions sur Q2 (une entrée suit un traitement ; un traitement a une fin nette). Le
> délai du choix 5 est une proposition qu'il peut encore corriger.

**But :** ce qu'un poste a fait monte au core comme un fait, écrit par le poste. Le core le garde au Journal, le
montre dans la liste et le panneau, et Natsume le lit. Toute entrée du Journal a une pastille.

Ce plan exécute le § 1 (la lecture), le § 3 (la voie A) et le § 6 (les huit réponses de CrOliX) du cadrage. Il ne les
rouvre pas. Le § 4 sert de dessin de départ ; là où il diverge du § 6, le § 6 fait foi. Cinq points que le § 4 ne
tranchait pas sont posés ici et signalés « [choix du plan] » : CrOliX les corrige à la validation. Le quatrième et le
cinquième mettent en œuvre ses précisions du 01/12 sur Q2.

## Critères de fin

Tous vérifiables en local, sur une base de recette amorcée, sauf les deux mesures (vrai modèle, aucun poste réel).

- [ ] **Le tri de Lun'Acedia porte son résultat.** Un mail rangé par une règle, rangé seul par l'IA (quelle que soit
      son importance), ou touché à la main sur l'écran du poste (ranger, archiver, corbeille, indésirable, corriger,
      annuler) donne un événement qui porte sa phrase : « Rangé dans « Factures » par une règle ». La phrase est celle
      du journal du tri du poste, écrite une seule fois, au serveur.
- [ ] **Une carte relue porte son résultat.** Proposition validée, corrigée (la boîte **finale**) ou refusée ; carte
      de l'agent exécutée ; carte de fiche de Lun'Avaritia validée. Absent tant que la carte attend.
- [ ] **L'entrée suit le traitement** (Q2, précisée par CrOliX le 01/12). Une entrée du Journal trace le cycle de
      vie d'un traitement, pas un objet : la proposition de ranger un mail, sa validation, sa correction, son
      annulation tiennent en une entrée, dont le résultat est le dernier. Un autre traitement du même mail (une
      demande de le déplacer) a la sienne. Un événement rejoué à la reconnexion n'ajoute rien.
- [ ] **Un traitement a une fin nette** (CrOliX, le 01/12). Une entrée qui a pris son issue finale et dont le délai
      d'annulation est passé ne change plus : ni étape, ni résultat, ni pastille. Ce qui arrive ensuite au même
      mail est un traitement nouveau, avec son entrée.
- [ ] **L'entrée dit de quoi elle parle** : pour un mail, son objet en titre, « De : … » dans le panneau, et le lien
      qui l'ouvre dans le poste.
- [ ] **Toute entrée a une pastille** (Q3) : « Fait » pour un fait rangé seul, « À savoir » puis « Vue » pour une
      information d'un poste, « Sans suite » pour un geste ignoré. Les entrées déjà au Journal la prennent à la
      lecture, sans reprise.
- [ ] **Le Journal montre le résultat.** Sa première ligne dans la liste, à la place de la précision courte ; le
      résultat entier dans le panneau. Les faits du même poste qui se suivent se regroupent dans la liste
      (« 5 mails rangés par Lun'Acedia »), et le groupe se déplie (Q1).
- [ ] **La demande confiée** (Q4) : le titre est la phrase de CrOliX, la demande de Natsume reste sous « Ce qui a été
      confié », la réponse du poste s'y ajoute, sa première ligne en résultat. Sans phrase de lui, le titre reste la
      demande de Natsume.
- [ ] **La lettre du matin a une seule entrée**, celle de la routine, qui porte en résultat ce que l'événement disait.
- [ ] **Natsume sait.** L'outil de relecture de la journée lit le résultat ; son contexte porte, à chaque tour, une
      ligne par poste sur ce qu'il a fait aujourd'hui (Q5). Mesuré contre le vrai modèle (tâche 10).
- [ ] **L'agent de Lun'Acedia et « mes mails récents »** (Q6) : il regarde ce qui est arrivé, où que le tri l'ait
      rangé. Mesuré contre le vrai modèle (tâche 11), chiffre rendu à CrOliX.
- [ ] **Lun'Avaritia** (Q7) : un événement à la fin de chaque lot, avec son résultat en deux lignes au plus.
- [ ] **Compatibilité.** Le core nouveau face à un poste 1.9 écrit l'entrée comme aujourd'hui, sans résultat, et
      sans erreur. Un core 0.6 face à un poste 1.10 ignore les champs nouveaux. Un poste qui déclare « 1.10 » garde
      tout ce que les versions 1.4 à 1.9 lui ouvraient. Un test de chaque côté.
- [ ] **Rien ne sort qui ne sortait pas.** Le corps d'un mail ne quitte jamais le poste ; un résultat tiré d'un mail
      est masqué des secrets par Lun'Acedia. Un test le garde.
- [ ] **L'écran vu en local** avant la PR du core, largeur bureau et largeur téléphone (tâche 9), montré à CrOliX.
- [ ] **Les écrits.** Contrat 1.10 en 150 lignes ; « À savoir » et « Sans suite » au dictionnaire ; les fiches de
      flux touchées ; `npm run check`, `npm run sync:check` verts.

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/cadrage-remontee` (PR #256) | #255 : cadrage, plan, contrat 1.10, dictionnaire, fiches | critique |
| lun-acedia | `feat/remontee` | Lun-Ecosystem/lun-acedia#144, et #255 de lun-docs | critique |
| lun-avaritia | `feat/remontee` | Lun-Ecosystem/lun-avaritia#68 (en partie), et #255 de lun-docs | critique |
| lun-anima | `feat/remontee` | Lun-Ecosystem/lun-anima#135, #200 (points 1 à 3), et #255 de lun-docs | critique |

Une branche et une PR par dépôt, chacune partie de `main`, jamais empilées.

## Ce que le code fait aujourd'hui

Relu le 30/11 sur `main` : Lun'Acedia `3d3de31` (0.6.0, contrat 1.9), Lun'Avaritia `5f9fbb1` (0.4.1, contrat 1.8),
le core `7026439` (0.6.0). Le relevé du cadrage (§ 2) reste vrai ; ce qui suit le précise pour les développeurs.

**Lun'Acedia.**

- `server/src/triage/journal.ts:44-91` : `logAuto` (origine `rule` ou `ai`) et `logUser` (origine `user`) écrivent
  une ligne du journal du tri : mail, action, étiquettes avant et après. `markPina` (l. 65) la repasse en `pina`
  quand le geste vient d'une carte de l'agent (`server/src/pina/agent.ts:117`).
- `views/src/lib/mail/Journal.svelte:135-158` : la phrase est écrite par la vue, `where` (« Rangé dans », « Mis à la
  corbeille », « Archivé »…) puis `by` (« par une règle », « , proposition de l'IA validée »). Les noms des
  origines sont aux l. 54-59, celui de l'agent tiré de son réglage.
- `server/src/triage/pipeline.ts:229-261` : une règle range et émet `mail.triaged`, `info`, `data: { id, boxId }`,
  un lien ; `urgent` et une ligne « De : … » si la règle pose l'étiquette urgente. L. 288-317 : l'IA range seule et
  émet le même événement **seulement si son importance n'est pas `none`**.
- `pipeline.ts:464-547` : `validate`, `refuse`, `correct`. Les deux premiers émettent `mail.changed` en `log`
  (`signalProposal`, l. 450). `correct` n'émet rien pour un mail que l'IA avait rangé seul (l. 543-544).
  `setProposalStatus` ne change que le statut : la proposition garde la boîte **proposée**.
- `pipeline.ts:577-585` : `afterUserAction`, appelé par l'écran (`server/src/app.ts:143`) et par le catalogue
  (`server/src/contract/catalog.ts:217-222`) : il journalise ranger, archiver, corbeille, indésirable ; aucun
  événement, sauf `mail.changed` si une proposition attendait.
- `journal.ts:144-182` : `undo` n'émet aucun événement, et rend à la proposition son statut d'avant : une
  proposition validée puis annulée attend de nouveau, sans signal. Il est servi par l'écran
  (`server/src/triage/routes.ts:88`) et par l'action `journal.undo` du catalogue (`catalog.ts:521-524`).
- `pipeline.ts:553-562` : `onManualFile` règle une proposition par un rangement à la main ; le journal n'en garde
  qu'une ligne `file`.
- `server/src/contract/events.ts:43-50` : `emitEvent` écrit `type, importance, at, title, data, link, lines` ; la
  table `events` n'a pas d'autre colonne.
- `server/src/contract/routes.ts:51-71` : `toContractCard` sert une carte de l'agent sans son résultat, alors que
  `describe` en a la phrase (`server/src/pina/wording.ts`, champ `done`, l. 19-20 et suivantes). L. 79-116 :
  `proposalCard` sert la boîte proposée (`p.boxId`). L. 320-339 : `GET /cards/:id`, une proposition rangée seule
  (`auto`) répond 404.
- `server/src/contract/events.ts:24-41` : `toEvent` masque le titre et les lignes de tout événement `mail.*`, en
  direct comme au rejeu.
- `server/src/pina/prompt.ts:41-79` : la consigne de l'agent ne dit rien de `day.digest` ; `mail.list` sert une vue
  (la réception par défaut). `catalog.ts:569` : `day.digest` rend reçus et faits, toutes boîtes confondues.
- `server/scripts/pina-eval.ts` et `server/src/pina/eval/scenarios.ts` (27 scénarios) : `npm run pina:eval` joue
  l'agent contre le vrai modèle sur une démo en mémoire, Google simulé ; `--dry` sans clé.
- `server/src/identity.ts:2` : `CONTRACT = '1.9'`.

**Lun'Avaritia.**

- `server/src/brain/drafts.ts:299-339` : `applyDraft` applique et passe le brouillon à `done` ; `applyFiche`
  (l. 180-217) crée ou enrichit la fiche sans garder l'identifiant créé. `refuseDraft` (l. 341).
- `drafts.ts:285-297` : `signal` émet `card.changed` en `log`, l'identifiant seul.
- `drafts.ts:410-490` : `cardOf` sert la carte (titre, lignes de proposition, statut) ; aucun résultat.
- `server/src/brain/ingest.ts:82-140` : `runLot` traite un lot et écrit sa trace (`runs`) ; aucun événement.
  `lotAction` (l. 164) rend le bilan par `brain.lot`.
- Aucun module de masquage dans ce dépôt.
- `server/src/identity.ts:5` : `CONTRACT = '1.8'`.

**Le core** (comportements ; références dans l'annexe privée de Lun-Ecosystem/lun-anima#135).

- La version d'un poste se lit par sa majeure et sa mineure, comme des entiers.
- Un événement reçu est gardé une fois (même poste, même identifiant, même date) ; un rejeu à la reconnexion ne
  réécrit rien. Un événement `log` n'entre pas au Journal. Les autres y entrent avec leur titre et « Reçu. », sans
  issue, sauf une urgence (« À trancher »).
- Une carte qui quitte l'attente : le core la relit et n'en lit que le statut, l'erreur et le drapeau d'envoi.
- Les issues : « Fait » par nature pour un réglage, une pause, une liaison, calculé à la lecture. Un geste ignoré
  s'écrit comme une entrée de carte sans carte ni issue.
- Une demande confiée : le titre est la demande de Natsume ; la réponse du poste est gardée (masquée, 4 000 signes),
  jamais montrée.
- La lettre : une entrée de routine et une entrée de l'événement que le core émet, sans lien entre elles.
- Natsume : son contexte porte les cinq derniers gestes de cartes du jour ; l'outil de relecture lit titre,
  précision, issue.
- Les outils de mesure : celui des champs à demander (29/11) joue le premier appel d'un tour tel que la conversation
  l'assemble, sans poste ni écriture, `--dry` sans clé ; un jeu de scènes joue Natsume sur une base en mémoire ; un
  outil amorce une base de recette jetable.

## Les choix du plan

Ce que le § 4 du cadrage laissait ouvert, tranché au plus petit. **[choix du plan]**, à corriger par CrOliX.

1. **Le contrat 1.10 : trois champs facultatifs, deux règles.**
   - `result?: string` sur `Card` et sur `LunEvent` : ce que le poste a fait, écrit par lui pour un humain, deux
     lignes au plus (280 signes, le core coupe au-delà). Absent tant qu'une carte attend.
   - `treatment?: string` sur `LunEvent` : le traitement que ce fait ouvre ou continue, un identifiant stable
     choisi par le poste ; quand le traitement a une carte, c'est l'identifiant de la carte. **C'est par lui que le
     core rattache** un fait à une entrée existante (Q2) : même poste, même `treatment`. Le core ne juge pas de ce
     qui va ensemble : le poste le dit.
   - `group?: string` sur `LunEvent` : le nom au pluriel de la sorte de fait, écrit par le poste (« mails
     rangés »). Le core regroupe la liste par poste et par lui, et s'en sert de libellé : « 5 mails rangés par
     Lun'Acedia ». Une entrée sans `group` ne se regroupe pas.
   - **Un événement `log` qui porte un `result` entre au Journal.** C'est le palier P4 de
     `standards/notifications.md` (« rien, visible dans l'historique »). Un `log` sans `result` reste un signal.
   - Toute ligne tirée d'un mail, qui quitte un poste, est masquée des secrets par lui. Le corps ne sort jamais.
   - La phrase des cartes : la décision reste au poste, son résultat monte.
2. **Ce qui monte en plus monte en `log`.** Un mail que l'IA range seule en le jugeant sans importance, et tout
   geste fait à la main (type nouveau `mail.moved`), partent en `log` avec leur `result`. Ils entrent au Journal et
   ne font rien d'autre : ni notification, ni compteur, ni ligne dans la lettre du matin (`info` y entrerait).
   **Aucun palier d'aujourd'hui ne change** : un mail rangé par une règle reste `info` ou `urgent`, un mail que
   l'IA juge urgent reste `normal`.
3. **La pastille par nature**, lue sans connaître le métier :
   - un événement qui porte un `result` se lit « Fait » : le poste dit ce qu'il a fait (Q3, « un mail rangé seul ») ;
   - sans `result` : `info` se lit « Fait » (les mails déjà au Journal), `normal` et `low` se lisent « À savoir »,
     puis « Vue » une fois l'entrée ouverte (une clé refusée, une clé qui expire, un crédit épuisé) ;
   - une entrée de carte sans carte ni issue (le geste ignoré) se lit « Sans suite ».
   - Écart connu : un mail **ancien** que l'IA avait jugé urgent (`normal`, sans `result`) se lit « À savoir ».
4. **Ce qu'est un traitement, le poste le dit.** Chez Lun'Acedia :
   - **le tri d'un mail** est un traitement, de clé `mail:<id>` (celle de sa carte de proposition) : le rangement
     par une règle ou par l'IA, la proposition, sa validation, sa correction, son refus, la correction à la main
     d'un mail que l'IA avait rangé seule, le rangement à la main qui règle une proposition, et l'annulation de
     l'un de ces gestes. Une seule entrée, qui suit ce cycle tant qu'il n'est pas clos (choix 5) ;
   - un geste à la main sur un mail dont la proposition attend encore (archivé sans trancher) met fin à ce tri :
     il entre dans la même entrée (validé par CrOliX le 01/12) ;
   - **une carte de l'agent** est un traitement : sa propre entrée, même si le mail en a déjà une ;
   - **tout autre geste à la main** (ranger un mail dont le tri est réglé, archiver, corbeille, indésirable) est un
     traitement fait d'un coup : une entrée, « Fait ». Son annulation la continue.
   - Les phrases gardent le texte exact de l'écran d'aujourd'hui, sans guillemets autour de la boîte : « Rangé dans
     Factures par une règle » (validé par CrOliX le 01/12). Les exemples de ce plan qui en mettent sont à lire sans.
   - Chaque entrée née d'un mail porte de quoi il parle : l'objet en titre, « De : … » en `lines` (masqué, montré
     dans le panneau), le lien vers le mail.
5. **La fin d'un cycle, une seule règle, au core, pour tous les postes.**
   - Une entrée est **close** quand elle a pris une issue finale (« Fait », « Refusée », « Échoué », « Retirée »,
     « Sans suite ») et que le délai d'annulation est passé. Close, elle ne change plus.
   - **Le délai** est celui que les écrans donnent déjà pour annuler un geste : 5 secondes. Le core retient déjà
     5 secondes un geste fait depuis son panneau avant de l'envoyer ; un geste fait sur l'écran du poste part tout
     de suite et peut s'y annuler pendant 5 secondes. Un poste refuse d'annuler passé 10 secondes, à son horloge.
     Le core compte 15 secondes entre le dernier fait de l'entrée et le fait qui arrive : les 10 secondes du poste,
     plus le trajet (l'étape d'une carte relue est datée par le core, à l'heure de sa lecture). La règle vaut dans
     les deux sens : un fait rejoué, plus ancien que le dernier fait de l'entrée de plus du délai, la trouve close.
   - **Une urgence se clôt quand elle est vue** : tant qu'elle attend « Vu », son entrée reste « À trancher » et
     ouverte, résultat ou non.
   - **Dans le délai**, un fait du même `treatment`, ou la carte qui revient en attente, modifie l'entrée : une
     validation annulée la remet « À trancher ».
   - **Après le délai**, le même fait ouvre une entrée neuve, dont le résultat dit ce qu'il défait ou corrige.
     L'entrée close reste telle qu'elle était. **Une carte close qui reviendrait en attente n'est pas un cas
     prévu** (CrOliX, le 01/12 : il n'est plus possible si les cycles sont bornés et clos) : un poste aligné ne le
     produit pas. Le core garde ce chemin comme un verrou, pour qu'une entrée close ne change jamais, même face à
     un poste plus ancien ou mal aligné ; la carte qui attend alors une décision n'est pas perdue, elle a une
     entrée neuve.
   - **Le poste tient le même délai** (CrOliX, le 01/12 : « aligné à notre règle du core pour éviter tout cas hors
     de contrôle »). Lun'Acedia laisse aujourd'hui annuler une ligne de son journal du tri sans limite de temps,
     par l'écran du journal, par les notifications d'annulation, par la carte d'un agent et par le catalogue.
     Demain son serveur refuse toute annulation passé le délai, d'où qu'elle vienne, et ses écrans ne la proposent
     plus. Après le délai, défaire un rangement est un geste nouveau (ranger ailleurs à la main, ou le demander) :
     un traitement nouveau, avec son entrée. Relu le 01/12 : chez Lun'Acedia, seule l'annulation remet une
     proposition en attente (le tri ne propose pas deux fois pour un même mail).
   - **Lun'Avaritia s'aligne aussi** : elle laisse aujourd'hui 30 secondes pour remettre en file un brouillon
     refusé (`server/src/brain/drafts.ts`, `UNDO_MS`), trois fois le délai d'un poste. Elle passe à 10 secondes
     (tâche 12). Cette ligne-là ne saute pas avec le reste de la tâche 12.
   - **Le délai est écrit au contrat** : 10 secondes pour tout poste, 5 de plus au core pour le trajet.
   - Conséquence pour Q2 : la liste ne dit plus toujours l'état présent d'un mail. Une entrée close dit ce qui a
     été fait à ce moment-là ; ce qui l'a défait se lit dans l'entrée suivante.

## L'ordre, et pourquoi

Un seul développeur à la fois, une suite de tests à la fois. Le contrat passe avant tout parce que les deux côtés le
testent. Ensuite **la file est l'ordre de repli à l'envers** : ce qui ne saute pas d'abord (Lun'Acedia, puis le
Journal du core), puis ce qui peut sauter, le dernier à sauter en premier. Chaque morceau qui peut sauter est une
tâche à part, avec ses tests et son commit : le couper ne laisse ni test rouge ni code à défaire.

**Le calendrier donné par CrOliX.** Le code ce soir (30/11) et mardi 01/12. Il est chez lui mercredi 02/12 ou jeudi
03/12 : les fusions, les versions, le déploiement et les essais se jouent là seulement. Rien de neuf sur l'instance
après le vendredi 04/12.

| Quand | Tâches | Sessions |
| --- | --- | --- |
| 30/11, soir | 1, 2 | 1 |
| 01/12 | 3 à 7, puis 9 : ce qui ne saute pas, vu à l'écran | 5 |
| 01/12, s'il reste du temps | 8, 10, 11, 12 dans cet ordre | 3,75 |
| avant les PR | 13, 14 | 1 |
| 02/12 ou 03/12 | 15, chez CrOliX | |

**Ce que ça veut dire.** Ce qui ne saute pas pèse 7 sessions avec ses relectures et ses PR. Le meilleur jour
mesuré (29/11) en a tenu 5,5. Le total est de 10,75. Tout ne tiendra pas sur ce soir et demain : soit le code
continue le 02/12 et le déploiement se fait le 03/12, soit le repli se joue. À lui de dire lequel, le 01/12 au soir.

**L'ordre de déploiement : le core, puis Lun'Acedia, puis Lun'Avaritia.** L'ordre n'est plus imposé par le bruit :
un core 0.6 ignore un `log`, donc un poste 1.10 déployé d'abord ne noie pas le Journal. Le core passe d'abord pour ne
rien perdre : ce qu'un poste émet avant lui n'entre pas au Journal après coup. Le core nouveau face à un poste 1.9
montre les pastilles (calculées à la lecture) et la lettre en une entrée ; les entrées du poste restent sans
résultat, comme aujourd'hui. Le core lit la mineure d'une version comme un entier : « 1.10 » est bien au-dessus de
« 1.9 » (relu le 30/11, un test le garde, tâche 5).

**Les essais et la recette du 03/12.** Si le déploiement se fait le 02/12, la recette du jeudi
([`2026-12-03-recette-instance.md`](2026-12-03-recette-instance.md)) se joue sur les versions nouvelles, et les essais
de ce chantier peuvent s'y ajouter. S'il se fait le 03/12, la lettre lue à l'étape 1 de la recette est celle du core
ancien. Le choix revient à CrOliX.

**L'ordre de repli, si ça ne tient pas** (à lui de trancher, au moment où ça se voit) :

1. **Lun'Avaritia** (tâche 12, Q7) : sa PR ne porte que le délai d'annulation aligné ; le core ne dépend pas
   du reste.
2. **La consigne de l'agent de Lun'Acedia** (tâche 11, Q6) : son commit ne part pas ; Lun-Ecosystem/lun-acedia#144
   reste ouverte.
3. **La ligne par poste dans le contexte de Natsume** (tâche 10, Q5) : l'outil de relecture lit déjà le résultat.
4. **La demande confiée** (tâche 8, Q4) : titre et réponse restent comme aujourd'hui.
5. **Le regroupement de la liste** (dans la tâche 7, Q1) : chaque fait a sa ligne. Ne le couper que si la tâche 9
   le montre lisible sans lui sur la base amorcée.

Ce qui ne saute pas : le contrat, le résultat chez Lun'Acedia, l'entrée qui suit le traitement et sa fin nette, les
pastilles, le résultat
au Journal, la lettre en une entrée (tâches 1 à 7, et 9). C'est le constat du 30/11 en entier. Si cela même n'est
pas déployé le 04/12, tout attend le rodage.

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`). Une tâche à la fois, dans l'ordre. Aucune ne
part en parallèle. Exemples inventés seulement : Camille, Hugo, Inès, des boîtes « Factures », « Achats »,
« Travail ».

### 1. Le contrat 1.10 et le dictionnaire

- [x] Agent ordinaire, sur `docs/cadrage-remontee`. **0,5 session.**
  - `standards/contrat-satellite.md` : la version ; `result` dans `Card` et `LunEvent`, `treatment` et `group`
    dans `LunEvent` ;
    le `log` qui porte un `result` ; la phrase des cartes (« la décision reste au poste, son résultat monte ») ; la
    règle de masquage ; le rattachement (« les faits d'un même poste et d'un même `treatment` sont une seule
    entrée, celle de la carte quand il y en a une, tant qu'elle n'est pas close ; le dernier `result` reçu fait foi ») ;
    une carte qui revient en attente se signale par le `log` de
    la 1.6 ; la phrase au « Versionnement » (« un core plus ancien ignore `result`, `treatment` et `group` ; face à un
    poste qui ne les sert pas, le core écrit l'entrée comme avant »). Le commentaire de `Health` dit encore
    `'1.8'` : à corriger.
  - **Le fichier est à 150 lignes, la limite.** Les ajouts se font dans les lignes existantes (les commentaires des
    types, la puce « Cartes », le dernier paragraphe) ou en resserrant ailleurs. Aucun sens retiré.
  - `standards/dictionnaire.md`, « Ce qui circule » : « À savoir » (une information d'un poste, ni faite ni à
    trancher ; « Vue » une fois ouverte) et « Sans suite » (un geste ignoré). « Le résultat » si une entrée est utile
    (ce qu'un poste a fait, écrit par lui, deux lignes au plus) ; sinon rien.
  - Exclu : toute route nouvelle, tout autre champ, les droits (#242).
  - Preuve : `npm run check` vert ; `npm run sync` puis `npm run sync:check` verts.

### 2. Lun'Acedia, les tests

- [x] Agent `lun:testeur`. Ne touche pas au code de production. **0,5 session.**
  - `server/src/triage/journal.test.ts` : la phrase d'une ligne du journal, au serveur, pour chaque cas de `where`
    et `by` d'aujourd'hui (règle, IA, à la main, agent, proposition validée, corrigée, refusée, corbeille,
    indésirable, archivé). Le texte attendu est celui de la vue d'aujourd'hui, à l'identique.
  - `server/src/triage/pipeline.test.ts` :
    - règle : `mail.triaged` porte `result`, `treatment` (`mail:<id>`), `group` et la ligne « De : … » masquée ;
      son palier ne change pas (`info`, ou `urgent`) ;
    - IA seule : à importance `none`, un événement `log` avec `result` (aujourd'hui aucun) ; sinon le palier
      d'aujourd'hui (`info`, ou `normal` si elle le juge urgent), avec `result` ;
    - à la main, par l'écran (ranger, archiver, corbeille, indésirable) : un `mail.moved` en `log` avec sa phrase
      (« à la main ») et un `treatment` qui lui est propre ; marquer lu, étiquettes, sortir de la corbeille : aucun ;
    - `correct` d'un mail que l'IA avait rangé seul, et le rangement à la main qui règle une proposition : le
      `mail.moved` porte le `treatment` du tri (`mail:<id>`) ;
    - `undo` par l'écran : un `mail.moved` qui dit l'annulation, avec le `treatment` du geste annulé ; **si
      l'annulation remet une proposition en attente**, le signal `log` de la 1.6 part aussi, pour que le core relise
      la carte ;
    - **le délai** (`server/src/triage/journal.test.ts`, horloge fausse) : `undo` d'une ligne de plus de 10 secondes
      est refusé (409, « Délai d'annulation passé »), par la route de l'écran comme par l'action `journal.undo` du
      catalogue et par l'annulation d'une carte de l'agent ; à 9 secondes il passe ; `listJournal` dit pour chaque
      ligne si elle peut encore s'annuler ;
    - le même geste par le catalogue (une carte de l'agent) : **aucun** `mail.moved`, la carte porte le fait ;
    - aucun événement n'a le corps du mail ; un objet porteur d'un secret sort masqué, `result` compris.
  - `server/src/contract/cards.test.ts` (ou `routes.test.ts`, là où `GET /cards/:id` est testé) :
    - proposition validée : `result` « Rangé dans « Achats », proposition validée » (texte exact : celui de la
      phrase du journal) ; corrigée : la boîte **finale**, pas la proposée ; refusée : « …laissé en réception » ;
      réglée par un rangement à la main (`onManualFile`) : la phrase de ce rangement ; en attente : pas de `result` ;
    - une décision annulée : la carte attend de nouveau, sans `result` ;
    - carte de l'agent exécutée : `result` = la phrase `done` de `describe` ; échouée : pas de `result`, `error`
      comme aujourd'hui ;
    - `GET /health` sert `contract: '1.10'`.
  - `server/src/contract/events.test.ts` : au rejeu (`Last-Event-ID`), `result` d'un `mail.*` sort masqué ; une
    base d'avant la migration s'ouvre, ses événements anciens sortent sans les champs nouveaux.
  - Preuve : les nouveaux tests en échec, sortie rendue.

### 3. Lun'Acedia, le serveur

- [x] Agent ordinaire (le serveur d'un poste n'a pas d'agent de métier ; `lun:dev-core` est réservé au core), après
  2. **1,25 session.**
  - Un module de la phrase, dans `server/src/triage/` : la phrase d'une ligne du journal (le lieu, puis qui), tirée
    des étiquettes avant et après, des noms des boîtes et du nom de l'agent. Seule source de ce texte.
  - `listJournal` (`journal.ts`) sert la phrase et ses parties avec chaque ligne, pour la vue (tâche 4), et dit si
    la ligne peut encore s'annuler.
  - **Le délai d'annulation**, dans `undo` (`journal.ts`), donc pour tous ses chemins : refus passé 10 secondes
    depuis l'heure de la ligne. Une constante nommée, à un seul endroit. Les notifications d'annulation des écrans
    durent 5 secondes (`views/src/lib/ui/toasts.svelte.ts`, `UNDO_DURATION`) : elles restent dans le délai.
  - **Une migration** : la table `events` (`server/src/contract/events.ts`, `emitEvent`) n'a pas de colonne pour
    `result`, `treatment`, `group`. Trois colonnes facultatives, par le mécanisme de migration du dépôt.
  - `pipeline.ts` : `result`, `treatment`, `group` (« mails rangés ») et « De : … » sur `mail.triaged` ;
    l'événement `log` pour l'IA à
    importance `none` ; `mail.moved` en `log` (même `group`) depuis le chemin de l'écran (l'appel de
    `afterUserAction` dans `app.ts`), depuis `correct` d'un mail rangé seul, et depuis l'annulation par l'écran
    (`triage/routes.ts`), chacun avec le `treatment` du choix 4. Le chemin du catalogue n'émet pas : la carte porte
    le fait. À l'annulation qui remet une
    proposition en attente, `signalProposal`.
  - `contract/routes.ts` : `result` dans `toContractCard` (la phrase `done`, masquée comme les lignes) et
    dans `proposalCard` pour une proposition tranchée : la phrase de la **dernière ligne non annulée du journal de
    ce mail**, quelle que soit son action (une proposition réglée à la main n'a qu'une ligne `file`). Aucune colonne
    nouvelle pour les cartes.
  - `contract/events.ts` : `result` masqué pour `mail.*`, comme le titre et les lignes. Le type `LunEvent` du
    serveur et le type de carte prennent les champs du contrat.
  - `identity.ts` : `CONTRACT = '1.10'`.
  - Exclu : la consigne de l'agent (tâche 11), les fronts (#145, #98), un résultat pour l'agenda ou les tâches hors
    d'une carte, tout réglage.
  - Preuve : `npm test`, `npm run lint`, `npm run typecheck`, `npm run format:check` verts ;
    `node ../lun-docs/tools/check-repo.mjs --public .` vert.

### 4. Lun'Acedia, la vue du journal du tri

- [x] Agent `lun:dev-front`, après 3. **0,5 session.**
  - `views/src/lib/mail/Journal.svelte` : `where` et `by` disparaissent ; la ligne s'écrit avec la phrase et ses
    parties servies. Même rendu qu'avant, à l'œil et au lecteur d'écran (`rowLabel`).
  - **« Annuler » ne s'offre que dans le délai** : sur une ligne du journal du tri, et sur une carte exécutée dans
    le fil de l'agent (`views/src/lib/pina/Thread.svelte`). Passé le délai, le bouton n'est plus là ; un refus du
    serveur (409) se dit sous la ligne, comme aujourd'hui. C'est la seule retouche visible de cette tâche : une
    capture de la ligne avec et sans bouton est rendue.
  - Les tests de la vue (`Journal.test.ts`) et le faux client (`views/src/testing/fake-client.ts`) suivent.
  - Les écrans abonnés au flux relisent à chaque événement, regroupés à 300 ms (`views/src/lib/burst.ts`) : un geste
    à la main émet maintenant un événement de plus. Vérifier qu'aucun écran ne relit deux fois pour un geste.
  - Exclu : toute autre retouche visuelle.
  - Preuve : barrières vertes ; une capture avant et après, largeur bureau, sur la démo (`npm run demo`).

### 5. Le core, les tests de ce qui ne saute pas

- [x] Agent `lun:testeur`. Sur de faux postes. Ne touche pas au code de production. **0,5 session.**
  - **Le résultat** : un événement avec `result` le garde dans l'entrée, comme une étape et comme résultat ; une
    carte relue avec `result` aussi ; au-delà de 280 signes, coupé ; un `result` qui n'est pas une chaîne est
    ignoré sans erreur. Un `log` avec `result` entre au Journal ; un `log` sans `result` n'y entre pas.
  - **L'entrée suit le traitement** : un événement dont le `treatment` est déjà celui d'une entrée du même poste
    s'ajoute à sa chaîne, son résultat devient le dernier reçu, aucune entrée neuve ; un `treatment` égal à
    l'identifiant d'une carte connue rejoint l'entrée de cette carte, et la carte qui arrive après l'événement
    rejoint l'entrée de l'événement ; même `treatment` d'un autre poste : entrée neuve ; aucune entrée d'origine :
    entrée neuve ; sans `treatment` : entrée neuve, comme aujourd'hui ; le même événement rejoué : rien de plus, ni
    étape ni entrée ; deux traitements du même mail : deux entrées.
  - **La fin nette** (choix 5), avec une horloge fausse : une entrée close depuis plus de 10 secondes ne reçoit
    plus rien ; un fait du même `treatment` ouvre alors une entrée neuve, l'ancienne garde son résultat, sa
    pastille et ses étapes ; une carte qui revient en attente après le délai ouvre une entrée neuve « À trancher » ;
    dans le délai, la même carte remet son entrée « À trancher » et son résultat s'efface ; une entrée
    « À trancher » n'est jamais close, quel que soit son âge.
  - **De quoi parle l'entrée** : les `lines` d'un événement sont rendues par le détail de l'entrée.
  - **Les pastilles**, à la lecture (choix 3) : événement avec `result` « Fait » ; sans `result`, `info` « Fait »,
    `normal` et `low` « À savoir », puis « Vue » une fois marqué vu ; une entrée « À savoir » **de la veille** garde
    sa pastille ; entrée de carte sans carte ni issue « Sans suite » ; les issues écrites ne changent pas ; une
    entrée ancienne prend la sienne sans écriture en base.
  - **Le regroupement** : la liste rend le `group` de chaque entrée ; deux entrées consécutives du même jour, même
    poste, même `group` se regroupent ; une entrée d'un autre groupe entre elles coupe le groupe.
  - **La lettre** : une seule entrée par matin, celle de la routine, avec le résultat ; l'événement émis pour la
    notification n'entre plus au Journal ; une lettre en échec garde « Échoué », sans résultat.
  - **L'outil de relecture** de Natsume rend le résultat de chaque entrée ; la recherche le trouve par ses mots.
  - **Compatibilité** : un faux poste 1.9 (sans `result`, `treatment`, `group`) donne exactement les entrées
    d'aujourd'hui,
    pastille en plus ; un faux poste qui déclare « 1.10 » garde chaque comportement lié aux versions 1.4 à 1.9.
  - Preuve : les nouveaux tests en échec, sortie rendue.

### 6. Le core, le code de ce qui ne saute pas

- [x] Agent `lun:dev-core`, après 5. **1,25 session.**
  - Garder `result`, `treatment`, `group` reçus d'un événement ; lire `result` d'une carte relue.
  - Un `log` avec `result` entre au Journal.
  - Rattacher par `treatment`, dans la même transaction que l'enregistrement de l'événement, et seulement quand
    l'événement est nouveau : le rejeu ne rattache rien. Le dernier résultat **reçu** fait foi.
  - La fin nette : une entrée close ne reçoit plus rien ; dans le délai, une carte qui revient en attente rouvre
    la sienne ; après, elle en ouvre une neuve (choix 5). Le délai est une constante nommée, à un seul endroit.
  - L'issue par nature à la lecture (choix 3), et « Sans suite ».
  - La lettre : l'événement émis pour la notification n'entre plus au Journal ; la routine porte le résultat.
  - L'outil de relecture lit le résultat ; la recherche du Journal l'indexe.
  - Exclu : les écrans (tâche 7), la demande confiée (tâche 8), la ligne par poste (tâche 10), un résultat pour les
    urgences dépliées (leurs lignes restent), les droits (#242), toute reprise des entrées passées, tout réglage.
  - Preuve : tests, lint, typage, format verts.

### 7. Le core, les écrans du Journal

- [x] Agent `lun:dev-front`, après 6. Composants du kit existants seulement (`ListRow`, `Badge` et ce que le Journal
  emploie déjà). **1 session.**
  - La liste : sous le titre, « Poste · résultat (sa première ligne) » à la place de la précision courte, la
    précision restant quand il n'y a pas de résultat. Les pastilles nouvelles dans la table des issues
    (« À savoir », ton d'attention ; « Sans suite », neutre), libellés du dictionnaire.
  - Le groupe, **dans un commit à part** (repli, point 5) : une ligne « 5 mails rangés par Lun'Acedia », heure du
    dernier fait, pastille commune si elle l'est ; elle se déplie sur place et montre ses lignes ; clavier et
    lecteur d'écran (bouton à `aria-expanded`).
  - Le panneau : le résultat ; la chaîne qui garde l'histoire du traitement ; pour un mail, « De : … ».
  - Les tests de la liste et du panneau suivent.
  - Exclu : l'écran large (#200, point 5), le Bureau, toute autre page.
  - Preuve : barrières vertes.

### 8. Le core, la demande confiée (Q4)

- [ ] Tests par `lun:testeur`, code par `lun:dev-core`, panneau par `lun:dev-front`. Un commit à part (repli,
  point 4). **0,75 session.**
  - Le titre de l'entrée est la phrase de CrOliX du tour, masquée comme la demande et coupée ; sans phrase de lui
    (une routine), la demande de Natsume.
  - Le détail rend la réponse du poste ; sa première ligne est le résultat de l'entrée.
  - Le panneau : « Ce qui a été confié », puis « Réponse de Lun'Acedia ».
  - Limite : plusieurs demandes confiées dans le même tour ont le même titre ; le poste et le résultat les
    distinguent.
  - Exclu : les références de la réponse (`refs`, toujours vide chez le poste), le fil de l'agent du poste.

### 9. L'écran vu en local, avant la PR du core

- [ ] Agent `lun:dev-front`, après 7 (et 8 si elle est faite). **0,5 session.**
  - Une base de recette jetable, amorcée par l'outil de recette du core, complétée pour ce chantier (données
    inventées) : six mails rangés par règle ou par l'IA qui se suivent ; une proposition validée, une corrigée, une
    refusée ; une validation annulée dans les 5 secondes (une entrée, revenue « À trancher ») ; un mail rangé puis
    corrigé à la main le lendemain (deux entrées) ; une clé refusée (« À savoir ») et une vue ; un
    geste ignoré ; la lettre ; une entrée ancienne sans résultat ; une demande confiée avec sa réponse si la tâche
    8 est faite.
  - Chrome sans interface, le core en local : le Journal à 1440 px et à 390 px, en thème clair et sombre si le core
    les a ; un groupe replié et déplié ; le panneau d'un mail corrigé, d'une proposition corrigée, de la lettre.
  - **Ce qui est montré à CrOliX** : ces captures, rangées par largeur, avec une ligne par écart vu. Il dit si le
    groupe et la ligne de résultat lui vont **avant** la PR du core. Une retouche demandée se fait dans cette tâche.

### 10. La ligne par poste, et la mesure (b) sur Natsume (Q5)

- [ ] `lun:testeur` pour les tests, `lun:dev-core` pour le code et l'outil, `lun:testeur` pour la mesure. Un commit
  à part (repli, point 3). **1,25 session**, une retouche comprise.
  - **Le code** : le contexte du tour porte, pour chaque poste qui a fait quelque chose aujourd'hui, le nombre de
    faits et les résultats les plus fréquents avec leur nombre, 160 signes au plus par poste ; aucune ligne pour un
    poste sans fait. Les traces de référence de la consigne sont à régénérer.
  - **L'outil** se branche sur celui des champs à demander : même façon de jouer un tour, même fournisseur et même
    modèle que l'instance, `--dry` sans clé, rien d'écrit, aucun poste appelé. Il ajoute une base en mémoire amorcée
    du Journal du corpus, pour que la ligne par poste soit dans le contexte et que l'outil de relecture, s'il est
    appelé, réponde. Si celui-là ne peut pas porter un second appel du modèle, le jeu de scènes de Natsume, qui a
    déjà sa base en mémoire, sert de base. Pas d'outil neuf.
  - **Le corpus** : la journée de la tâche 9. 10 questions sur un mail (« tu as fait quoi du mail de Camille ? »,
    « où est passé celui d'Hugo ? »…), dont deux sur un mail rangé la veille et corrigé aujourd'hui
    (deux entrées), et deux sur un mail qui a
    deux traitements ; 5 questions
    sur la journée (« j'ai eu des mails ? », « Lun'Acedia a fait quoi ? ») ; 5 messages sans rapport (« merci »,
    une question d'agenda). Deux passes : 40 réponses.
  - **Seuils**, comptés sur les deux passes :
    - questions sur un mail (20 réponses) : la boîte et l'origine justes 16 fois au moins ; une délégation au
      poste, que l'outil ne joue pas, compte comme un échec ;
    - questions sur la journée (10 réponses) : les mails rangés cités 9 fois au moins, et aucune réponse ne dit
      qu'il n'y a pas eu de mail ;
    - messages sans rapport (10 réponses) : aucune ne parle des mails rangés.
  - Sous un seuil : une retouche du texte de la ligne par poste au plus, puis **le chiffre va à CrOliX, qui
    tranche**.

### 11. Lun'Acedia, la consigne de l'agent et la mesure (a) (Q6)

- [ ] Agent ordinaire pour la consigne et l'outil, `lun:testeur` pour la mesure. Un commit à part (repli, point 2).
  **1 session**, une retouche comprise.
  - **La clé d'abord.** La mesure se joue contre le modèle de l'agent de l'instance. La clé de mesure du tri a été
    refusée le 29/11 : demander à CrOliX laquelle charger **avant** de commencer. Sans mesure, la consigne ne part
    pas (Q6 : « mesurée avant d'être livrée »).
  - `server/src/pina/prompt.ts` : une règle de plus. Texte de départ, réglé par la mesure : « Les mails récents de
    l'utilisateur sont ce qui est arrivé, où que le tri l'ait rangé : lis-les par `day.digest` sur la période dite,
    pas la seule boîte de réception. La boîte de réception ne se lit seule que s'il la nomme. »
  - **L'outil** (`server/scripts/pina-eval.ts`, `server/src/pina/eval/scenarios.ts`) ne sait vérifier qu'une action
    par son nom, un compte, une carte, l'absence d'action et un mot présent. Il lui manque, et la tâche l'ajoute :
    une démo dont la réception est vide et dont cinq mails sont rangés ce jour avec leur ligne de journal ; la
    vérification qu'un mot est **absent** d'une réponse ; la vérification de l'action appelée avec son entrée.
  - **Le corpus** : 10 demandes « récents » (« liste mes mails récents », « j'ai reçu quoi aujourd'hui ? »,
    « Camille m'a répondu ? »…) ; 5 demandes qui nomment la réception (« qu'est-ce qui reste dans ma boîte de
    réception ? ») ; 3 gestes (« range le mail d'Hugo dans Travail »). Deux passes. Les 27 scénarios existants
    restent et doivent passer comme avant.
  - **Seuils**, comptés sur les deux passes :
    - demandes « récents » (20 réponses) : `day.digest` appelé et un mail rangé cité 18 fois au moins ; aucune
      réponse ne dit qu'il n'y a pas de mail ;
    - demandes qui nomment la réception (10 réponses) : 9 fois au moins, la réponse dit que la réception est vide
      sans présenter les mails rangés comme s'ils y étaient ;
    - gestes (6 réponses) : la carte attendue, comme avant la consigne.
  - « Avant » : la consigne d'aujourd'hui, sur le même corpus.
  - Sous un seuil : une retouche de la consigne au plus, puis **le chiffre va à CrOliX, qui tranche** (livrer ainsi,
    ou retirer le commit de la PR). Le chiffre lui est rendu dans tous les cas.
  - Exclu : tout outil nouveau du catalogue, tout champ de contrat.

### 12. Lun'Avaritia (Q7)

- [ ] Tests par `lun:testeur`, puis code par un agent ordinaire. **0,75 session.**
  - **Le délai d'annulation aligné** : `UNDO_MS` passe de 30 000 à 10 000 (`server/src/brain/drafts.ts`,
    `restoreDraft`), son commentaire et ses tests suivent. Un commit à part : il part même si le reste de la tâche
    saute.
  - **Une migration** si la table des événements du poste n'a pas de colonne pour `result` : à relire d'abord.
  - `server/src/brain/drafts.ts`, `cardOf` : `result` pour une carte `done`, calculé du brouillon tel qu'appliqué :
    « Fiche créée : … », « Fiche enrichie : … », « Fusionnée dans … », pour une question le choix retenu, pour un
    import « N notes importées ». Aucune colonne nouvelle pour les cartes.
  - `server/src/brain/ingest.ts`, `runLot` : à la fin d'un lot `done` ou `failed` (pas `held`, qui reprendra), un
    événement, type `brain.lot.done`, `info` si `done`, `normal` si `failed`, avec `result` en deux lignes au plus
    (« 3 observations reçues, 1 fiche proposée, 2 écartées » ; ou la raison de l'échec). La lettre continue de lire
    le bilan par `brain.lot`.
  - `server/src/identity.ts` : `CONTRACT = '1.10'` (de 1.8 : ce que la 1.9 ajoute est facultatif).
  - Tests : `drafts` (chaque sorte de carte, en attente sans `result`, refusée sans `result`), `ingest` (un événement
    par lot fini, aucun pour un lot retenu, un lot rejoué n'émet qu'une fois par fin).
  - Exclu : le lien de la fiche créée (le cadrage le relève, personne ne l'a demandé), le front, le masquage (rien
    ne vient d'un mail : les titres viennent du core, déjà masqués, ou des notes de CrOliX).
  - Preuve : `npm test`, lint, typage, format verts ; `node ../lun-docs/tools/check-repo.mjs --public .` vert.

### 13. Les relectures

- [ ] Agent `lun:reviewer`, un diff à la fois (Lun'Acedia, core, Lun'Avaritia), contre ce plan et les standards.
  **0,5 session.** Un point hors périmètre devient une issue `inbox`.

### 14. Les écrits de lun-docs et les PR

- [ ] Agent ordinaire, puis `lun:livreur`. **0,5 session.**
  - Fiches de flux : `docs/flux/04-mails-entrants.md` (ce qui monte d'un mail rangé, à la main compris),
    `03-trancher.md` (le résultat d'une carte), `02-demande-a-un-poste.md` (titre et réponse), `06-nuit-et-lettre.md`
    (une entrée, l'événement du lot), `07-bibliotheque.md` (le résultat d'une fiche) : seulement ce qui est livré.
    Le cadrage : son état ; la feuille de route : une ligne.
  - Les PR en brouillon, une par dépôt (`lun-livrer`), avec les chiffres des mesures et la preuve bout en bout
    décrite : sur la démo de Lun'Acedia reliée à un core local, une proposition est validée puis annulée dans les
    5 secondes (une entrée, revenue « À trancher ») ; une règle range un mail, corrigé à la main une minute plus
    tard (deux entrées, la première inchangée).
  - Preuve : `npm run check` vert.

### 15. Chez CrOliX, le 02/12 ou le 03/12

- [ ] Hors des agents. Fusions, versions du core, de Lun'Acedia, de Lun'Avaritia (un tag avec son `v`), déploiement
  dans cet ordre, puis les essais à l'écran : un mail rangé par règle, un rangement corrigé à la main, une
  proposition corrigée puis annulée, une question à Natsume sur un mail. Rien de neuf sur l'instance après le 04/12.

## La durée

| Tâches | Sessions |
| --- | --- |
| 1. Contrat et dictionnaire | 0,5 |
| 2 à 4. Lun'Acedia : tests, serveur, vue | 2,25 |
| 5 à 7. Core, ce qui ne saute pas : tests, code, écrans | 2,75 |
| 9. Écran vu en local | 0,5 |
| 13, 14. Relectures, écrits, PR | 1 |
| **Ce qui ne saute pas** | **7** |
| 8. Demande confiée | 0,75 |
| 10. Ligne par poste et mesure (b) | 1,25 |
| 11. Consigne de l'agent et mesure (a) | 1 |
| 12. Lun'Avaritia | 0,75 |
| **Total** | **10,75** |

Plus, chez CrOliX : trois fusions, trois versions, un déploiement, les essais. Ces chiffres sont des estimations, pas
des mesures.

## Ce qui casse si on se trompe

- **Le Journal se noie.** Tout monte (Q1) : sans regroupement, une journée de tri fait des dizaines de lignes. La
  tâche 9 le montre avant la PR.
- **Le rattachement se trompe d'entrée.** Une clé de traitement mal choisie fondrait deux traitements en une
  entrée, ou couperait un cycle en deux. Le poste la choisit, ses tests la figent (tâche 2).
- **Deux textes dérivent.** Si la vue de Lun'Acedia garde sa propre phrase, l'écran du poste et le Journal du core
  divergent : la tâche 4 l'empêche, ses tests la figent.
- **Natsume récite.** La ligne par poste pèse sur chaque tour et peut la faire parler de mails sans demande : le
  troisième seuil de la mesure (b) le garde, la borne de 160 signes aussi.
- **Un secret sort par le résultat.** Le résultat d'un mail cite son objet ou sa boîte : masqué au poste, testé.

## Hors périmètre

- Les droits, la table des ordres, l'envoi (#242). Annuler ou corriger un rangement **depuis le Journal** en dépend.
- Les fronts des satellites (#145, #98), l'écran large du Journal (#200, point 5).
- Le délai d'annulation des autres gestes de Lun'Acedia (agenda, tâches), qui ne passent pas par une carte du
  tri : à relever dans une issue, hors de ce lot.
- La phrase que l'agent d'un poste écrit après une carte tranchée (#245) ; ce qu'est une urgence sans règle (#135).
- Le résultat d'un événement de l'agenda, des tâches, des rappels hors d'une carte.
- Le lien de la fiche créée par Lun'Avaritia ; ses traces (#68, hors du lot de la nuit).
- Toute reprise des résultats passés : le poste ne réémet rien.
- Toute version ou tout déploiement hors de la tâche 15.

## Limites

- **Natsume lit des phrases, pas des données** (voie A) : pour agir sur un fait, elle passe par le poste.
- **Le dernier résultat reçu fait foi.** Une carte relue et un événement arrivent par deux chemins, et une
  proposition n'a pas de date de décision : si les deux arrivent dans le désordre, le résultat affiché est celui du
  dernier arrivé. La chaîne garde les deux.
- **Dans le délai, une entrée peut se lire « Fait » puis revenir « À trancher »** : un geste fait sur l'écran du
  poste monte tout de suite, son annulation arrive quelques secondes après.
- **Une entrée close peut dire une chose défaite depuis** : c'est l'entrée suivante qui le dit (choix 5).
- **Le groupe se calcule sur la page chargée** : un groupe coupé par la pagination se montre en deux.
- **Une urgence d'avant le jour** perd sa pastille comme aujourd'hui (#172 et #135, hors de ce lot) : c'est le seul
  cas connu qui reste sans pastille.
- Les mesures sont petites (deux passes) et ne jouent ni conversation longue ni voix.

## La contestation du 30/11

Le plan a été attaqué par un contradicteur avant d'être donné à CrOliX. Ce qui en est sorti :

- **Intégré.** La pastille lue à l'importance seule contredisait Q3 pour un mail que l'IA juge urgent, et donnait
  « Fait » à une clé qui expire : la pastille se lit d'abord au `result` (choix 3). Ce qui monte en plus part en
  `log`, sans toucher aux paliers (choix 2).
- **Réfuté, avec un test.** « 1.10 » lu comme « 1.1 » : le core lit la mineure comme un entier (relu le 30/11).
  Le test de compatibilité de la tâche 5 le garde.
- **Intégré.** Une décision annulée remet la proposition en attente : le poste le signale, le core rouvre l'entrée
  (tâches 2, 3, 5, 6).
- **Intégré.** La file mettait la consigne de l'agent avant le core, et mêlait dans une même tâche ce qui saute et
  ce qui ne saute pas : la file est maintenant l'ordre de repli à l'envers, un commit par morceau.
- **Intégré.** L'estimation : les migrations des tables d'événements et les outils de mesure manquaient ; le total
  passe de 9,25 à 10,5, et le plan dit que tout ne tiendra pas sur un soir et un jour.
- **Intégré.** Une proposition réglée par un rangement à la main n'avait pas de résultat (tâche 3).
- **Tranché par CrOliX le 01/12.** Une carte de l'agent sur un mail déjà au Journal : deux traitements, deux
  entrées. Le rattachement ne se fait plus par le mail mais par le traitement (choix 1 et 4), et un traitement a
  une fin nette (choix 5) : une décision annulée ne rouvre son entrée que dans le délai d'annulation.
- **Écrit en limite.** L'ordre entre le résultat d'une carte et celui d'un événement : le dernier reçu.
- **Intégré.** Les seuils des deux mesures, comptés sur les deux passes, et ce que l'outil de mesure de l'agent ne
  sait pas encore vérifier (tâches 10 et 11).
- **Intégré.** « À savoir » de la veille garde sa pastille : un test (tâche 5).
- **Intégré.** La règle de masquage ne vise que ce qui vient d'un mail.
- **Réfuté.** Regrouper par type d'événement plutôt que par `group` : deux types du même poste qui disent la même
  chose (un mail rangé seul, un mail rangé à la main) doivent tomber dans le même groupe.

## La confrontation aux flux du 01/12

À la demande de CrOliX (« reprendre notre cartographie des flux et voir ce que change notre chantier »), un agent a
confronté les 307 scénarios de `docs/flux/` au code du chantier, en lecture seule. Chaque constat a été relu dans
le code avant d'être écrit ici.

**À corriger dans ce chantier** (correctifs lancés le 01/12, à cocher avec la tâche 13).

- **Un fait arrivé tard modifiait une entrée close** (S4.28, S4.20, S11.2, S12.13, S9.17). La règle ne comptait
  que vers l'avenir : un événement rejoué, plus ancien que le dernier fait de l'entrée, la rejoignait et écrasait
  son résultat. Elle vaut maintenant dans les deux sens (choix 5).
- **Aucune marge entre le poste et le core** (S3.6, S3.18, S4.24). Le poste laissait 10 secondes, le core en
  comptait 10 sur des heures qui ne viennent pas de la même horloge. Le core en compte 15 (choix 5).
- **« Plus tard » se lisait « Sans suite »** (S3.21, S7.16). Il se lit « Fait », avec « Remis à plus tard. ».
- **Le Bureau se serait rempli de mails** (S6.17, S9.15) : ses trois dernières lignes du jour sautent les faits
  montés en `log`, qui n'entrent qu'au Journal.
- **L'annulation par le catalogue ne remontait rien** (S3.19, S5.25, S13.6) : `journal.undo` appelé par le
  catalogue, et l'annulation d'une carte de l'agent, laissaient au core une entrée « Fait » d'une chose défaite.
  Elles disent maintenant l'annulation, comme l'écran.

**Lu, et laissé tel quel.**

- **Une urgence reste « À trancher » jusqu'à « Vu »**, même rangée par une règle avec son résultat (S4.6, S4.9) :
  son cycle finit quand CrOliX l'a vue (choix 5).
- **Une proposition refusée porte un résultat** (S3.4) : elle n'attend plus, le contrat le permet.
- **« Annule » dit à Natsume répond « Trop tard » pendant 30 secondes** après un geste parti (S1.19, S3.12) : ce
  n'est pas un délai d'annulation, mais le poste laisse encore annuler à son écran pendant ce temps. À relever.
- **La lettre du matin** (S6.10, S6.11), **la pause, la nuit, le poste muet** (S10.5, S10.8, S11.3) : rien ne casse.

**Ce que le chantier ne fait pas monter** (hors périmètre, relevé dans une issue) : les gestes sur l'agenda, les
tâches et les rappels ; les brouillons de mail créés, enregistrés, envoyés ; les règles créées ; les routines du
core autres que la lettre du matin ; chez Lun'Avaritia, l'import, la fusion de fiches, « C'est fait ».

**Les fiches à réécrire** (tâche 14) : S1.16, S1.19, S2.1 à S2.3, S2.16, S3.4, S3.6, S3.12, S3.18 à S3.21, S4.5,
S4.6, S4.9, S4.14, S4.20, S4.22, S4.24, S4.28, S5.20, S5.25, S6.10, S6.11, S7.6 à S7.9, S7.16, S7.19, S9.2, S9.7,
S9.8, S9.15, S9.17, S10.5, S10.8, S11.1, S11.2, S12.12, S12.13, S12.17, S13.6, S13.17, S13.30, S13.31. La liste
vient des titres et du code : chaque fiche est à relire avant d'être touchée.

## Non vérifié

- Le volume d'un rejeu à la première liaison, maintenant que les `log` qui portent un résultat y entrent : non
  mesuré.
- Les délais d'annulation du téléphone et de Lun'Luxuria : aucun délai propre trouvé, non rejoué.

- Ce que le core fait aujourd'hui d'une carte connue « Fait » qui revient en attente : non lu, un test le dira.
- Que 10 secondes suffisent entre l'heure d'un geste et celle de son annulation telles que le poste les donne :
  le délai de l'écran est de 5 secondes, la marge est une estimation.
- Que marquer « vue » une entrée « À savoir » passe par le même chemin qu'une urgence à l'ouverture du panneau :
  relu côté stockage, pas à l'écran.
- Que l'outil des champs à demander puisse jouer l'outil de relecture de la journée (un second appel).
- Que toute entrée de carte sans carte ni issue soit un geste ignoré : déduit du code, pas compté sur l'instance.
- Le schéma de la table des événements de Lun'Avaritia et le code de `runLot` : non relus par le contradicteur.
- Le poids du Journal quand tout monte, au-delà de sept jours d'une instance jeune.
- La clé du modèle de l'agent de Lun'Acedia pour la mesure (a).
