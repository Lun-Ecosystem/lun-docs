# Axe assistant, seconde marche : le contrat, puis les gestes des mails qui se défont. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#260 (l'axe assistant). **Cadrage :** `docs/specs/2026-12-01-axe-assistant.md`
> (§ 2.4 ce que chaque sorte déclare, § 2.5 défaire, tenir, définitif, § 7 l'ordre, § 9 ce qui est tranché).
>
> **Suite de :** [la première marche](2026-12-01-axe-assistant-premiere-marche.md) (ranger un mail par un seul module,
> livrée dans le core 0.7.x et Lun'Acedia 0.7.x). C'est le point « L'axe assistant » de
> [la suite](2026-12-03-la-suite.md) : les étapes 2 et 3 du cadrage, **coupées en deux** (voir « Le découpage »).
>
> **Niveau proposé :** `niveau:standard` pour la partie 2 (un texte et un champ optionnel), `niveau:critique` pour la
> partie 3a (des écritures de mails sur une instance en rodage).
>
> **État :** validé et exécuté. La partie 2 est fusionnée le 06/12 ; la partie 3a est en service depuis le 06/12
> (Lun'Acedia 0.8.0) et sa recette est jouée sur l'instance les 06 et 08/12 (voir « Ce que la recette a montré »).
> Le plan ne décrit que des comportements vus de l'extérieur : le détail des dépôts privés est dans leurs issues.
>
> **Ce que Claude a relu, et comment.** Le cadrage et les plans ont été relus en entier. Le code de Lun'Acedia (0.7.1)
> et du core (version 0.7.1 du worktree de graphe) a été relu par le graphe puis par les fichiers. **Chaque constat est
> marqué : fait (lu dans le code ou le texte du contrat), source (un cadrage validé) ou jugement (Claude).**

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/plan-axe-assistant-2` | lun-docs#260 : ce plan, le contrat, les coches | standard |
| lun-acedia | `feat/assistant-contract` (2), `feat/assistant-gestures` (3a) | à ouvrir à la validation (privée) | standard, puis critique |
| lun-anima (le core) | `test/assistant-kinds` | à ouvrir à la validation (privée) | standard |

Une branche et une PR par dépôt et par partie, en brouillon, jamais empilées. **Une seule marche en code à la fois**
(point T2 de la suite) : la partie 3a ne part qu'après la fusion de la partie 2.

**But.** Que ce que Lun'Acedia écrit sur un mail se défasse partout de la même façon, et que cette façon soit écrite une
fois, au contrat. Après la marche : archiver, mettre à la corbeille, sortir de la corbeille, signaler comme spam, poser
ou retirer une étiquette passent par le module qui range déjà les boîtes. Chaque geste laisse un traitement et un fait,
se défait par un traitement neuf, relié, sans délai, tant que le mail n'a pas bougé. Le contrat dit la forme du fait et
ce que chaque sorte déclare.

## Le découpage

**Fait.** Le cadrage liste neuf sortes de mails pour l'étape 3 et six déclarations par sorte, et la première
marche n'a prouvé qu'une sorte en cinq tâches. **Jugement.** Les étapes 2 et 3 entières feraient une marche trop grosse
pour le rodage. Claude propose de couper l'étape 3 comme la 3a et la 3b du relais :

| Partie | Contenu | Ce qu'elle laisse |
|---|---|---|
| **2. Le contrat** | La forme d'un fait, l'enveloppe de l'action, la déclaration d'une sorte, sans nouvelle version | rien d'ancien ne change |
| **3a. Les gestes à la main qui se défont** | Archiver, corbeille, sortir de la corbeille, spam, étiquettes : écran, lot, catalogue, carte, tri | le cycle d'une proposition, les règles |
| **3b. Le tri : propositions et règles** (marche suivante) | Proposé, validé, corrigé, refusé, retiré ; la règle créée ; l'exemple appris ; ce que l'inverse couvre | |

La partie 3b n'est **pas planifiée en détail ici** (méthode de la suite : un horizon court). Ses prérequis sont au bas
de la page. Les parties 2 et 3a sont dans cette marche, **l'une après l'autre**.

## Ce que le code fait aujourd'hui

Relu le 06/12 sur `main` : Lun'Acedia 0.7.1, core 0.7.1 (le core 0.7.2 ne change que ce que Natsume lit, **non relu**).

**Le contrat.**
- **Fait.** Le texte du contrat annonce la version 1.10. Lun'Acedia déclare 1.9 et le core n'ajoute aucun seuil au-delà
  de 1.8. Le paragraphe « 1.10 » parle de `result`, `treatment` et `group` sur l'événement, d'une « fin nette » et d'un
  délai de 10 secondes (aux lignes 5 et 42 du texte). Le poste sert 1.9, et un de ses tests garde ce choix :
  un fait est un champ, pas une version. **Le poste n'émet rien de tout cela** : son événement porte un champ `fact`, que le texte du
  contrat ne nomme pas. Le texte est donc celui du chantier #255 (gelé), pas celui du modèle des traitements.
- **Fait.** Ni `fact`, ni l'action `treatment.undo`, ni l'en-tête de cause sur les actions ne sont dans le contrat. La
  première marche l'a reporté à l'étape 2 (son choix 6). L'en-tête de cause n'est décrit que pour la demande à l'agent.
- **Fait.** Le fichier du contrat fait **150 lignes, le plafond d'un standard**. Tout ajout se paie d'une réduction.

**Les gestes à la main.**
- **Fait.** Un seul module écrit la boîte d'un mail et le défaire d'un rangement. Il écrit un traitement, son fait
  (états `done` ou `failed`, sortes `mail.file` et `mail.unfile`) et un événement `log`, dans une transaction. Un test
  liste les fichiers qui ont le droit d'écrire une boîte chez Gmail.
- **Fait.** Archiver, mettre à la corbeille, en sortir, signaler comme spam et poser une étiquette **ne passent pas par
  le module**. Ils s'écrivent chez Gmail et dans la copie locale, puis une ligne de l'ancien journal. L'écran (un mail
  ou un lot), le catalogue, la carte de l'agent et le tri automatique empruntent les mêmes fonctions. Ils n'émettent ni
  traitement ni fait. Le test du seul écrivain les autorise en toutes lettres.
- **Fait.** L'ancien journal défait archiver et la corbeille, mais ni la sortie de corbeille ni les étiquettes,
  qu'il ne garde pas (relu à la relecture de la partie 2) : sans délai, après relecture des étiquettes chez Gmail, avec refus si
  une étiquette stable a bougé. Il défait aussi le spam. Une ligne qui porte un traitement est défaite par le module.
- **Fait.** « Lu, non lu » est écrit par la même fonction que les étiquettes et ne laisse aucune ligne au journal.
- **Fait.** Le tri place la boîte par le module, mais place la corbeille, le spam et les étiquettes par l'ancien chemin.
  Le cycle d'une proposition (proposé, validé, corrigé, refusé) n'est pas modélisé. Quand le mail quitte la boîte de
  réception, la carte n'est plus servie (le core la lit « expirée »), mais la ligne de la proposition reste en attente.
- **Fait.** Un seul geste peut s'exécuter sans carte quand « seule » est allumée : ranger. Toute autre écriture passe
  par une carte, et toute suppression aussi. Un appel direct au catalogue, lui, exécute tout de suite.
- **Fait.** Il n'existe aucune suppression définitive de mail. Il existe la corbeille, et la suppression d'un brouillon
  (une action `delete`, donc une carte pour l'agent). L'envoi d'un mail n'existe qu'à l'écran, il part tout de suite.
- **Fait.** Aucun délai de 10 secondes n'existe chez le poste. Le core tient encore tous ses gestes 5 secondes.

**Le core.**
- **Fait.** Il garde chaque fait reçu une fois, calcule une ligne par traitement, relie un défaire à son traitement, et
  ne montre que les faits de cause `crolix` et `core`. Il ne lit pas le nom de la sorte, hors d'une requête de lien
  (non relu en détail : voir « Non vérifié »).

## Ce que le cadrage dit, et ce que le code dit aujourd'hui

| Le cadrage | Le code | Verdict |
|---|---|---|
| § 2.4 : signaler comme spam, « son inverse, qui n'existe pas aujourd'hui » | L'ancien journal défait un spam | **Contredit** : il existe, hors module |
| § 2.4 : « supprimer pour de bon, jeter un brouillon » comme sortes de mails | Aucune suppression définitive de mail ; le brouillon seul se jette | **Contredit** pour le mail, vrai pour le brouillon |
| § 2.4 : « envoyer un mail : une tenue » | L'envoi part tout de suite, à l'écran ; aucune action du catalogue n'envoie | Vrai de la cible, **pas de l'existant** |
| § 2.3 point 6 : l'archivage d'un mail avec proposition « la laisse en attente » | La carte n'est plus servie, la ligne reste en attente | **Nuancé** : l'état manque, la carte non |
| § 2.4 : créer une règle : « ce qu'elle a déjà rangé reste rangé » | Défaire retire la règle **sauf si elle a été modifiée depuis** | **Précisé** (3b) |
| § 2.2 : un test garantit « aucun autre fichier n'écrit » | Le test ne couvre que la boîte ; les autres gestes y sont listés comme permis | **Vrai pour une sorte**, à étendre (3a) |
| § 2.5 : défaire sans délai, gardé par l'état | C'est le comportement du poste | **Tenu** |

## Les points à trancher

Pour chacun : ce qui est su (sources), notre contexte, la recommandation, ce qui la porte.

**P1. Quel numéro de contrat, et que devient le texte « 1.10 » ?**
- *Su (fait) :* le texte annonce 1.10 (lignes 5 et 42), le poste sert 1.9 et un test de Lun'Acedia garde cette décision :
  un fait est un champ, pas une version. Le texte décrit en plus des champs que personne n'émet.
- *Contexte :* le cadrage veut que « les champs neufs s'ajoutent au contrat, optionnels » (§ 6). Le contrat a déjà des
  « ajouts sans numéro de version » (01/12, 02/12) pour des champs lus par le poste en 1.9.
- **Option (a) : un fait reste un champ.** Le texte redescend à 1.9. Le paragraphe « 1.10 » est réécrit en « ajouts du
  07/12, sans numéro de version » : le `fact`, la cause en en-tête sur les actions, `treatment.undo`, `undo`. Le poste
  ne change pas de version, **la tâche « le core lit 1.10 » disparaît**.
- **Option (b) : assumer le saut à 1.10.** Le poste déclare 1.10, on renverse le test cité, et un test du core garde
  qu'un poste en 1.10 se lit comme en 1.9. Un numéro de plus pour un champ que le core ignore déjà.
- **Recommandation : (a).** C'est la plus simple et elle garde une décision déjà testée. *Dans les deux options*, les
  `result`, `treatment`, `group` de l'événement et le délai de 10 secondes sortent du texte, **à moins que le core les
  lise** (non vu : la tâche 1 le dit avant de les retirer). *Porte :* faits pour l'écart, jugement pour le choix.

**P2. Que publie la déclaration d'une sorte ?**
- *Su (source) :* le cadrage § 2.4 en liste six éléments : états, défaire, empreinte, ce que l'inverse couvre,
  expiration, carte selon la cause. *Contexte (fait) :* le core ne lit aucun de ces champs avant l'étape 4.
- **Recommandation :** la déclaration **existe au poste en une table**, source unique de ce que le poste fait. Le contrat
  en publie **un seul champ optionnel**, `undo` sur `Action` : `inverse`, `hold` ou `final` (§ 2.5). Les cinq autres
  se documentent dans le contrat sans être servis. *Raison :* un champ que personne ne lit est une surface sans test.
  *Alternative écartée :* tout servir dès maintenant. Elle se reprend à l'étape 4 si le panneau en a besoin.
  *Porte :* jugement.

**P3. Le droit « seule » ne s'élargit pas.**
- *Où cela se décide aujourd'hui (fait) :* **dans l'agent du poste, au moment où il appelle un outil**, pas au
  catalogue. Une écriture part sans carte seulement si trois choses se rejoignent : la demande vient de l'assistante du
  core (cause `natsume`) avec `right: 'alone'` et un canal lu comme écrit ; l'action n'est pas une suppression ; et son
  nom est dans la liste explicite des gestes permis sans carte. L'action reçoit alors `alone` dans son contexte, qui lui fait sauter l'exemple
  appris. Un appel direct au catalogue exécute toujours tout de suite : le droit ne s'y joue pas.
- *Su (fait) :* le texte du contrat dit que sous `alone` une écriture « qui se défait et rend un fait » s'exécute sans
  carte. Dès que l'archivage rend un fait et se défait, **cette phrase le lui accorderait**. Aujourd'hui seul ranger est
  dans la liste. « Seule » est allumée depuis le 06/12 ; le cadrage § 8 dit que les droits de Natsume ne sont pas écrits.
- **Recommandation :** la liste de ce qui s'exécute sans carte reste explicite, **une valeur par sorte, fausse par
  défaut**, et la partie 3a n'en passe aucune à vrai. Le texte du contrat dit « une sorte que le poste déclare ». Le test
  se joue **de bout en bout** (critère 12), pas sur la table.
  Élargir ce droit est une décision de CrOliX, hors de cette marche. *Porte :* fait pour le risque, jugement pour le choix.

**P7. Un lot qui rencontre un mail verrouillé.**
- *Su (fait) :* le lot de l'écran range un mail à la fois et **s'arrête au premier échec**, en gardant les mails déjà
  faits (réponse 409 pour un verrou). Le module prend le verrou de chaque mail : un lot de cinq sortes y passe aussi.
- *Contexte :* un tri automatique peut tenir un mail une seconde pendant que CrOliX archive un lot de 500. Le
  comportement de 3a devient visible : un mail occupé est neuf, côté lot.
- **Recommandation : le lot s'arrête**, comme à son premier échec aujourd'hui, et dit lequel (le mail occupé et le
  nombre déjà faits). Rien de neuf à apprendre à l'écran ; relancer finit le travail. *Alternative :* continuer et compter
  les mails sautés : plus doux, mais un retour de forme neuve pour l'écran. À prendre si CrOliX trouve l'arrêt gênant.
  *Porte :* fait pour le comportement actuel, jugement pour le choix.

**P4. Où coupe-t-on ?**
- *Recommandation :* 2 puis 3a dans cette marche, 3b ensuite. *Raison :* le tri automatique tourne en continu pendant le
  rodage ; modéliser le cycle d'une proposition est le changement le plus risqué de l'étape 3 et mérite sa marche, son
  contradicteur et sa recette. 3a en rebranche pourtant les gestes de tri **qui sont des déplacements** (corbeille,
  spam, étiquettes), sinon deux écrivains resteraient pour la même sorte, ce que le cadrage interdit (§ 6). *Porte :* source
  pour la règle, jugement pour la coupe.

**P5. « Lu, non lu » reste hors module.**
- *Su (source) :* c'est l'état de l'objet, pas un traitement (§ 2.4). *Contexte (fait) :* ce geste passe par la même
  fonction que les étiquettes, ne laisse rien au journal, et n'a pas d'inverse.
- **Recommandation :** il reste écrit où il est aujourd'hui. Le test du seul écrivain le liste comme **seule exception,
  avec sa raison**. Qui l'écrit demain (le module « état d'objet » du cadrage § 2.1) se décide avec l'étape 5.
  *Porte :* jugement.

**P6. Le déploiement, pendant le rodage.**
- *Su (fait) :* le rodage commence le 07/12 ; la partie 3a change l'écriture de mails réels. *Contexte :* les bases sont
  sauvegardées avant chaque déploiement (méthode de la première marche, § 6 du cadrage).
- **Recommandation :** la fusion sur `main` ne dit pas la version. **Version et déploiement sur demande de CrOliX**,
  jamais en pleine journée de tri, après une copie de la base. Les lignes d'avant ne sont pas converties. Une migration
  éventuelle est additive. *Porte :* source pour la sauvegarde, jugement pour le moment.

## Critères de fin

**Partie 2, le contrat.**
1. **Le texte dit ce que le poste fait.** Un lecteur sans le code sait : la forme d'un `fact` (champs, rang, états,
   relation `undoes`, cause), l'en-tête de cause sur une action, l'action `treatment.undo` et ses cinq refus, les trois
   familles (défaire, tenir, définitif), la table des sortes de Lun'Acedia. Le fichier garde **150 lignes au plus**.
   Preuve : `npm run check` et `npm run sync:check` dans lun-docs.
2. **Chaque phrase du texte a son test chez le poste ou le core**, ou est marquée « non servi ». Preuve : la liste de la
   tâche 3 relie chaque phrase à un test.
3. **La table des sortes est servie.** Chaque action du catalogue de mails porte `undo` (`inverse`, `hold`, `final`
   ou absent pour une lecture). Preuve : un test de la liste des actions, une ligne par action.
4. **La version est celle que P1 tranche.** Option (a), recommandée : le poste sert toujours 1.9 (le test existant reste
   vert sans retouche) et le texte du contrat dit 1.9, sans « 1.10 » nulle part. Option (b) : 1.10 des deux côtés, le
   test renversé, un test du core qui lit 1.10 comme 1.9.
5. **Rien d'ancien ne change.** Les tests de caractérisation de la première marche restent verts sans retouche.

**Partie 3a, les gestes à la main.**
6. **Frontières figées d'abord.** Les tests « état d'avant » des gestes (réponses, événements, notifications par chemin)
   sont commités et verts sur `main` avant le premier changement. Les changements voulus sont listés (tâche 4).
7. **Un seul écrivain, plus largement.** Aucun fichier hors du module n'écrit une étiquette d'un mail chez Gmail, à la
   seule exception de « lu, non lu » (P5). Le test est rouge quand on ajoute un appel à côté. Preuve : le test du seul
   écrivain, étendu, en tête de tâche.
8. **Chaque chemin laisse un traitement et un fait, avec sa cause.** Pour chacune des cinq sortes : l'écran, le lot, le
   catalogue, la carte de l'agent, la validation et la correction, une règle, le tri automatique. Un lot donne un
   traitement par mail, avec le même groupe.
9. **Défaire, sorte par sorte.** Chaque sorte se défait par un traitement neuf, relié, sans délai ; refus avec le texte
   exact des cinq refus de la première marche quand le mail a bougé ; **un seul inverse vivant** ; le premier traitement
   reste « fait ». Le spam se défait. Une ligne d'ancien journal, sans traitement, se défait comme avant.
10. **Rien ne se déplace sans le dire.** Le retour de chaque geste garde sa forme (`id`, `before`, `after`,
    `journalId`). La ligne d'ancien journal garde sa forme et reçoit la colonne du traitement.
11. **Pas de notification de plus, pas de ligne en double.** Chaque chemin notifie ce qu'il notifiait. Les faits
    montent en `log`. Au Journal du core, un geste de CrOliX ou du core a **une** ligne ; les gestes de l'agent, d'une
    règle et du tri n'en ajoutent pas. **Un test compte les lignes que le core voit** pour un geste de CrOliX qui laisse
    à la fois un fait et une ligne de l'ancien journal (archiver à l'écran, puis le même par une proposition validée) :
    une ligne, jamais deux.
12. **« Seule » ne bouge pas (P3), de bout en bout.** Une demande de l'assistante du core sous `right: 'alone'`, canal
    écrit, joue l'appel de l'outil, puis lit si une carte est créée : archiver, mettre à la corbeille, signaler comme
    spam et **retirer une étiquette (`mail.tags`)** créent une carte ; ranger s'exécute sans carte, comme avant. Un
    test de la liste ne suffit pas.
13. **Le verrou couvre les cinq sortes.** Deux gestes sur le même mail : le second est refusé (409 à l'écran,
    `{ ok: false }` par le contrat), sans écriture. **Un lot qui rencontre un mail verrouillé s'arrête** et dit lequel (P7),
    les mails déjà faits restant faits et défaisables.
14. **Une panne chez Gmail ne laisse pas de fait faux.** Un échec écrit un traitement `failed` avec sa raison, jamais
    « fait ». Un refus ne laisse rien.
15. **Les barrières** : `lint`, `typecheck`, `format:check`, `npm test` dans chaque dépôt touché ; `check` et
    `sync:check` ici.
16. **La recette sur l'instance**, après déploiement demandé par CrOliX : sur de vrais mails, archiver, corbeille, spam,
    étiquette, chacun puis défaire depuis l'écran, puis depuis le core pour l'un d'eux ; un mail qui a bougé refuse. La
    marche n'est dite tenue qu'après elle (méthode de la suite).
17. **Le retour arrière ne perd rien.** Un test joue **l'image précédente** (le tag publié) contre une base écrite par la
    branche : elle liste le journal, défait une ligne portant un traitement de sorte neuve, sert sa santé et ses
    cartes, sans erreur. La migration reste additive : aucune colonne ni table retirée.

**Règle d'arrêt.** Les critères 7, 8, 9, 11, 12 ou 17 manqués : la partie 3a ne se livre pas. Le critère 8 y entre à
cause du tri automatique, qui tourne en continu pendant le rodage. Le critère 16 manqué : le déploiement est retiré et
l'image précédente rendue, ce que le critère 17 rend possible sans perte de données.

## Les tâches

Chaque tâche de code commence par ses tests, rouges. Le graphe se lit avant tout fichier. Il n'existe pas d'agent propre
à Lun'Acedia : un développeur général prend le code du poste. `lun:reviewer` relit chaque tâche avant la suivante.

| Tâche | Agent | Dépend de | En parallèle avec |
|---|---|---|---|
| 1. Écrire le contrat | Claude (`lun:redacteur-plan`) | | 2 |
| 2. Les tests de la partie 2 | `lun:testeur` | | 1 |
| 3. La table des sortes et `undo` | développeur général (lun-acedia) | 1, 2 | |
| 4. Figer les gestes | `lun:testeur` | fusion de la partie 2 | |
| 5. Le test du seul écrivain, étendu | `lun:testeur` | 4 | 6 (rouge jusqu'à la fin de 7) |
| 6. Le module, généralisé | développeur général | 4 | 5 |
| 7. Les rebranchements | développeur général | 6 | core (8) |
| 8. Le core montre les sortes neuves | `lun:testeur`, `lun:dev-core` si rouge | 4 | 7 |
| 9. La preuve locale, puis les écrits | `lun:testeur`, `lun:dev-front` pour Chrome | 7, 8 | |
| 10. Livrer, recette sur demande | `lun:livreur`, puis CrOliX | 9 | |

### Partie 2. Le contrat

- [x] **1. Écrire le contrat** (Claude, lun-docs, sans coût d'API).
  - **Fichier :** `standards/contrat-satellite.md`, puis `npm run sync` (la copie du plugin vient de ce fichier).
  - **Contenu.** Réécrire en place le paragraphe « 1.10 » (en « ajouts du 07/12, sans numéro de version », P1 option a) et la ligne `LunEvent` : le `fact` (champs et sens du cadrage,
    première marche, choix 5), l'événement `log` qui le porte, l'en-tête de cause sur `POST` d'une action
    (`crolix` ou `natsume`, posé par le relais, jamais repris d'un appelant), `treatment.undo` et ses cinq refus
    exacts, les familles de défaire, la table des sortes (sorte, état, défaire, ce que l'inverse couvre, carte).
    Le champ `undo` de `Action`, optionnel, d'un core plus ancien ignoré. Corriger la phrase de `alone` (P3).
  - **Avant de retirer** `result`, `treatment`, `group` et le délai de 10 secondes : vérifier par le graphe que le core
    ne les lit pas (`result` d'une carte compris). S'il en lit un, il reste, marqué.
  - **Tenir 150 lignes.** Les lignes du contrat sont longues : fondre, ne pas ajouter. Si cela ne tient pas, la table
    des sortes va dans `docs/flux/` et le contrat y renvoie. Claude le décide en écrivant.
  - **Exclu :** une sorte d'agenda, de tâche, de Lun'Avaritia ou du core (étapes 5 à 7) ; la tenue d'un envoi.
- [x] **2. Les tests de la partie 2** (`lun:testeur`, tâche 3).
  - **Poste :** la liste des actions porte `undo` pour chaque action de mails (une ligne par action, attendue en dur) ;
    la santé dit la version de P1 ; la liste « sans carte » est exactement `mail.file` et vaut faux pour toute autre sorte.
  - **Core :** un champ `undo` inconnu sur une action est ignoré sans erreur (et, option (b) seulement, un poste en 1.10
    est lu comme en 1.9).
  - **Exclu :** un test qui lit le texte du contrat (lun-docs est public, les dépôts privés ne le lisent pas).
- [x] **3. La table des sortes et `undo`** (développeur général, lun-acedia).
  - Une table unique des sortes écrites par le module : nom, famille de défaire, `alone` (faux sauf `mail.file`).
    La liste « sans carte » en est **tirée**, sans second endroit. Le catalogue sert `undo` sur chaque action de mails.
    La version déclarée ne change pas (option (a) de P1). **Exclu :** le moindre comportement neuf ; aucune écriture de mail ne change.

### Partie 3a. Les gestes à la main qui se défont

- [x] **4. Figer les gestes** (`lun:testeur`, lun-acedia), **sur `main`, sans toucher au code**.
  Étendre les tests « état d'avant » à : archiver, corbeille, sortie de corbeille, spam, étiquettes. Pour chaque chemin
  (écran seul, lot, catalogue, carte de l'agent, validation, correction, règle, tri automatique) : la réponse, les lignes
  de la table des événements (type, importance), si l'une notifie, la ligne d'ancien journal. Défaire par l'ancien
  journal : 200, déjà annulé, mail changé, inconnu, spam compris. Le verrou : un geste sur un mail occupé.
  **Changements voulus, seuls permis** : un `fact` en `log` en plus, la colonne du traitement dans la ligne d'ancien
  journal, le 409 d'un geste refusé par le verrou. Un commit seul : `test: pin what the hand gestures do today`.
- [x] **5. Le test du seul écrivain, étendu** (`lun:testeur`), écrit tôt, rouge. Sa liste exacte des fichiers permis
  retire l'ancien chemin d'écriture des étiquettes pour tout verbe sauf « lu, non lu », avec la raison de l'exception (P5). Il regarde les écrits
  réels chez Gmail et dans la copie locale, pas des noms de fonction.
- [x] **6. Le module, généralisé** (développeur général, lun-acedia).
  - Les sortes `mail.archive`, `mail.trash`, `mail.untrash`, `mail.spam`, `mail.tags` s'ajoutent à `mail.file` ; leur
    inverse reste `mail.unfile`, qui remet les étiquettes d'avant (il le fait déjà, corbeille comprise). Une sorte
    nommée dans le fait, une seule fonction de geste, pas cinq.
  - Mêmes règles que la première marche : verrou par mail, empreinte relue chez Gmail, un seul inverse vivant, états
    `done` et `failed`, la phrase du fait écrite par le poste (la phrase se tire déjà des étiquettes).
  - **Exclu :** le cycle d'une proposition ; la création d'une règle ; l'exemple appris (3b). « Lu, non lu ».
- [x] **7. Les rebranchements** (développeur général). L'écran et le lot, le catalogue, la carte de l'agent, la
  validation et la correction, une règle, le tri automatique appellent le module. Le tri y passe pour son
  déplacement (corbeille, spam, étiquettes), avec la cause de son chemin, et confie les étiquettes finales par `seal`
  comme il le fait pour la boîte. Leurs effets de métier (exemple, proposition, règle) restent où ils sont.
  Le retour de chaque chemin garde sa forme. `journal.undo` d'une ligne qui porte un traitement appelle le module.
- [x] **8. Le core montre les sortes neuves** (`lun:testeur`, lun-anima). Une fixture par sorte, rejouée contre le core :
  une ligne par traitement, un défaire relié, aucune ligne pour l'agent, une règle ou le tri. Du code seulement si
  rouge ; ce serait alors un écart à ouvrir en issue privée, pas un correctif glissé ici.
- [x] **9. La preuve locale, puis les écrits.** En démo, dans Chrome (1280 px et 390 px) : chaque geste à l'écran, sa
  ligne au Journal du core, défaire depuis l'écran puis depuis le core, un mail qui bouge entre les deux. Le mode démo
  écrit aujourd'hui des gestes à côté : il passe par le module ou sa liste de permis le dit. Écrits : fiche de flux « mails
  entrants » (04), cocher ce plan et la suite.
- [x] **10. Livrer** (`lun:livreur`). PR en brouillon par dépôt, liées à ce plan. **Pas de version, pas de
  déploiement.** Sur demande de CrOliX : sauvegarde des bases, version, déploiement, recette (critère 16).
  *Fait : version et déploiement le 06/12 sur sa demande, base copiée avant ; recette les 06 et 08/12.*

## Ce que la recette a montré

Jouée par Claude sur l'instance, à la demande de CrOliX, sur de vrais mails sans importance : le 06/12 au soir
après le déploiement, puis le 08/12 pour le spam (Lun'Acedia 0.8.1, core 0.7.3).

| Geste | Résultat |
|---|---|
| Archiver à l'écran, puis annuler depuis le Journal du tri | **Tenu** (06/12) : ligne barrée « annulé », mail revenu en réception |
| Corbeille à l'écran, puis annuler depuis le Journal du tri | **Tenu** (06/12) : message « Mis à la corbeille, Annuler », ligne barrée, mail revenu |
| Spam à l'écran, puis annuler depuis le Journal du tri | **Tenu** (08/12) : « Signalé comme spam », ligne « Envoyé en Spam, à la main », puis « annulé », mail revenu en réception avec sa proposition |
| Le Journal du core | **Tenu** : une ligne par geste, l'annulation reliée au geste qu'elle défait (« défait par », « défait ») |
| La carte du mail au core | La proposition de tri du mail signalé passe à « Retirée » ; après l'annulation elle revient au Bureau |
| Poser une étiquette à la main | **Non joué** : l'écran n'a pas ce geste ; il n'existe que par l'agent et le tri |
| Défaire depuis le core | **Non joué** : le panneau du core n'a pas de bouton pour défaire ; le cadrage le place à l'étape suivante |
| Un mail qui a bougé refuse | **Non joué** sur l'instance : prouvé par les tests seulement |

**Vu à côté, en issue privée du core.** Après l'annulation, la carte revient au Bureau mais sa ligne du Journal
reste « Retirée ».

**Deux effets du passage, dits à CrOliX.** Le mail de l'essai a été ouvert, donc lu. Signaler un vrai expéditeur
comme spam, même annulé aussitôt, peut peser sur le filtre de la messagerie : à surveiller pour cet expéditeur.

Le critère 16 est tenu pour ce que l'écran permet ; les trois lignes « non joué » restent à faire avec l'étape qui
leur donnera un geste.

## La dépense

Estimation de Claude, d'après les coûts du 04/12 : 0,003 $ par demande seule, 0,005 $ par chaîne de deux messages,
0,009 $ par chaîne de trois, marge de 30 %.

- **Partie 2 : 0 $.** Texte et tests déterministes, aucun modèle.
- **Partie 3a : 0 $ au banc.** Aucune consigne ni donnée lue par le modèle ne change : seul l'endroit où le poste écrit.
  La preuve est déterministe. **Jugement :** aucune série au banc n'est nécessaire.
- **La recette sur l'instance** (critère 16) : quelques demandes réelles, **moins de 0,05 $**, sur le crédit courant.
- **Total au banc : 0 $.**

## Hors de cette marche

- Le cycle d'une proposition, les règles, l'exemple appris, ce que l'inverse couvre : **3b**.
- L'envoi d'un mail et sa tenue ; la suppression d'un brouillon (une carte pour l'agent, déjà) : « jamais » tant que
  le cadrage de l'envoi n'est pas rouvert (suite, § 5).
- Le core en vues, la tenue de 5 secondes, la règle de la porte d'attention : étape 4.
- L'agenda, les tâches, Lun'Avaritia, les traitements du core : étapes 5 à 7.
- Le droit de Natsume par sorte : cadrage § 8. Aucun élargissement ici (P3).
- Le dessin des écrans : ils ne changent pas dans cette marche.

## Ce que la partie 3b demandera avant d'être planifiée

- Dire le cycle d'une proposition : **proposé**, validé, corrigé, refusé, **retiré** (avec la raison), expiré. La ligne de
  proposition est aujourd'hui un état à elle, lu aussi par la carte et le bilan.
- Une mesure **au banc de chaîne** : le tri s'appuie sur le modèle, et la leçon du 03/12 est qu'une forme neuve déplace
  autre chose. Seuil bloquant à fixer : aucun rangement non dit, comme le relais.
- Décider ce que l'inverse couvre quand le geste a créé une règle ou appris un exemple (la règle modifiée depuis reste).
- Décider la copie d'une carte revenue après un défaire (cadrage § 9, point 3, validé : une proposition neuve reliée).
- La réévaluation d'un mail qui change chez Google : une proposition « retirée » avec sa raison, sans entrer au Journal.

## Les objections du contradicteur

Le contradicteur a attaqué ce plan ; Claude a vérifié chaque objection sur `origin/main`. Huit objections, et ce qu'en fait le plan.

1. **La version du contrat.** Le poste sert 1.9, un test le garde, le texte dit 1.10. *Acceptée.* P1 devient un choix
   explicite entre (a) un fait reste un champ, le texte redescend à 1.9, et (b) assumer 1.10 en renversant le test.
   Recommandation : (a). La tâche « le core lit 1.10 » disparaît dans (a).
2. **« Seule ».** Le droit se décide déjà dans l'agent du poste, et un test de table ne le prouve pas. *Acceptée.* P3 dit
   où cela se décide ; le critère 12 se joue de bout en bout (demande sous `right: 'alone'`, appel de l'outil, carte créée
   ou non), avec le cas inverse : retirer une étiquette reste une carte.
3. **Une seule ligne au Journal.** *Acceptée.* Le critère 11 compte les lignes que le core voit pour un geste qui laisse un
   fait et une ligne de l'ancien journal.
4. **Le retour arrière.** « Image précédente rendue » suppose qu'elle lit ce que la nouvelle a écrit. *Acceptée.* Critère 17,
   par un test ; il entre dans la règle d'arrêt.
5. **Le tri tourne en continu.** *Acceptée.* Le critère 8 entre dans la règle d'arrêt.
6. **Le verrou d'un lot.** Le plan ne disait pas ce que fait un lot devant un mail verrouillé. *Acceptée.* P7, critère 13 :
   le lot s'arrête, comme à son premier échec aujourd'hui ; l'alternative est nommée.
7. **Lun'Acedia est un dépôt privé** (vérifié par `gh repo view`), contre le `CLAUDE.md` du poste qui dit « public ».
   *Rejetée comme objection au plan* : le plan garde « privé » et ne décrit que des comportements. Le constat sur le
   `CLAUDE.md` périmé est repris dans « Non vérifié », à ouvrir en issue chez Lun'Acedia.
8. **L'option de mesure à 0,09 $.** *Acceptée.* Retirée : 0 $ au banc, recette sur l'instance à moins de 0,05 $.

## Non vérifié

- **Le core 0.7.2** n'a pas été relu : le worktree de graphe est à 0.7.1. Seul ce que Natsume lit a changé, selon le plan
  de la marche 3a du relais.
- **Que le core ne lise ni `result`, ni `treatment`, ni `group` de l'événement, ni `result` d'une carte.** Vu : il lit
  `fact`. Non vu : tout le reste du core ; la tâche 1 le vérifie avant de retirer ces mots du contrat.
- **Que le core affiche une sorte inconnue sans la nommer.** Lu : le nom de la sorte n'entre que dans une requête de lien.
  La tâche 8 le prouve, ou ouvre un écart.
- **Qui écrit « lu, non lu » demain** : le cadrage dit « l'état de l'objet » sans dire par qui (P5).
- **Le comportement d'un geste sans effet** (archiver un mail déjà archivé) : le code écrit aujourd'hui une ligne, avec
  un `before` égal à l'`after`. Le garder est le plus sûr pour les écrans ; non mesuré. Une issue si CrOliX préfère un refus.
- **Le volume de faits** quand un lot de 500 mails monte un fait par mail : la première marche l'a laissé « après
  mesure », elle n'a pas eu lieu. La partie 3a l'aggrave (cinq sortes). À mesurer sur la recette, pas au banc.
- **La durée de chaque partie** : non estimée.
- **La recette de la partie 3a** ne peut se jouer qu'après un déploiement demandé par CrOliX.
- Les sources de la veille n'ont pas été rouvertes (le cadrage les citait).
- **Le `CLAUDE.md` de Lun'Acedia dit que le dépôt est public**, alors qu'il est privé (vérifié par le contradicteur avec
  `gh repo view`). Constat à ouvrir en issue chez Lun'Acedia ; il ne change rien à ce plan.
