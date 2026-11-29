# Ce qu'il faut pour lancer une action, lot 1 : les prérequis. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#242. La tranche : `niveau:standard` (ni contrat, ni base, ni sécurité). Le
> reste du lot : `niveau:critique` (le contrat change). Voisines :
> Lun-Ecosystem/lun-anima#165 (la date dite deux fois), Lun-Ecosystem/lun-acedia#122 (l'agenda, l'expéditeur).
>
> **État :** rédigé le 29/11, contesté et amendé le 29/11 (voir « La contestation »). La tranche d'avant rodage,
> validée par CrOliX le 29/11, est codée, mesurée et relue ; deux seuils manqués à la lettre. **Le 29/11, CrOliX
> choisit d'attendre les champs à demander** : elle ne se livre pas ainsi (voir « La mesure, le 29/11 »). La voie A
> reste à planifier.
>
> **Source :** le cadrage `docs/specs/2026-11-29-lancer-une-action-cadrage.md`, et d'abord son § 5 : les réponses
> de CrOliX du 29/11 à Q1, Q2, Q3 et Q8. Elles ne se rouvrent pas ici. Le § 3 du cadrage n'est qu'un avis.
>
> Code relu le 29/11 sur `main` : Lun'Acedia `57924e5` (0.5.0), Lun'Avaritia `7192534` (0.4.0), le core 0.5.0.
> Le graphe d'abord, puis chaque point dans le code. Le core est privé : il est décrit par ses comportements ; ses
> références sont en annexe privée (Lun-Ecosystem/lun-anima#135). Les exemples sont inventés.

**But :** une action ne part plus avec une information inventée. Ce que CrOliX n'a pas dit et que l'action exige,
Natsume le lui demande avant de confier. Ce que seul le poste peut voir (plusieurs agendas), le poste le dit dans
un champ à part, sans rien préparer ; le core pose la question, et la réponse repart liée à la première demande.
Un poste en pause locale n'est plus offert à Natsume.

## Ce qui se valide : la tranche d'avant rodage

Le lot entier ne tient pas avant le 08/12 (voir « La durée du lot entier »). La tranche corrige son cas vécu sur le
core seul : **ni le contrat, ni Lun'Acedia, ni Lun'Avaritia ne bougent**. Une version du core, un déploiement.

**Ce qu'elle est, dit sans détour.** Ce n'est pas encore la voie A telle que CrOliX l'a dite (Natsume lit ce que
l'action exige) : c'est une règle générale dans sa consigne, et c'est la mesure qui dit si elle suffit. Si elle ne
suffit pas, la suite est connue : les champs à demander au catalogue de Lun'Acedia (« Le reste du lot »).

### Critères de fin

- [ ] **Son cas.** « Mets-moi un créneau avec Camille » sans jour : Natsume demande le jour et l'heure et ne confie
      rien. Mesuré contre le vrai modèle, aux seuils de la tâche 4.
- [ ] **Ses mots.** Une demande confiée garde ses mots pour une date (« jeudi », « demain ») : aucune date qu'il
      n'a pas dite n'y est écrite. La date ne se décide plus qu'une fois, chez le poste (T10).
- [ ] **Sans excès.** Une demande qui dit le jour et l'heure part sans question. Une lecture, une note confiée à la
      bibliothèque, un geste seul sur une carte (« valide ») : aucune question.
- [ ] **Pas de confirmation.** Natsume ne redit jamais une demande pour la faire confirmer.
- [ ] **T19.** Un poste en pause locale n'est pas offert ; Natsume dit qu'il est en pause.
- [ ] **Les écrits.** Fiches S2.1, S2.5, S2.10 ; la carte des trous (T19 réglé, T10 réglé côté core).

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/cadrage-prerequis` | #242 (cadrage, ce plan, fiches) | standard |
| lun-anima | `feat/prerequis` | Lun-Ecosystem/lun-anima#165, et #242 de lun-docs | standard |

### Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`). Un agent à la fois.

- [x] **1. Le core, les tests.** Agent `lun:testeur`. Ne touche pas au code de production.
  - T19 : un poste en pause locale n'est pas offert, et la consigne le dit en pause ; en pause du core, il l'est.
  - La consigne porte la règle nouvelle et ne porte plus « ne demande jamais de confirmation » telle quelle.
  - Les traces de référence qui figent la description de l'outil de délégation et la consigne sont à régénérer.
  - Preuve : les nouveaux tests en échec, sortie rendue.
- [x] **2. Le core, le code.** Agent `lun:dev-core`, après 1.
  - L'offre des postes lit l'état déjà calculé (« muet » pour une pause locale) ; la consigne nomme le poste en
    pause : ne le confie à aucun autre poste, dis-le.
  - La consigne de délégation, au registre des consignes : « Avant de confier une création ou une modification, si
    CrOliX n'a pas dit quand, pour qui ou quoi, pose-lui une seule question courte et ne confie rien ; ne le
    devine jamais. Demander ce qui manque n'est pas demander une confirmation : quand il a tout dit, confie sans
    rien lui faire confirmer et sans redire sa demande, le poste prépare une carte qu'il valide lui-même. Pour une
    date ou une heure, reprends ses mots, sans calculer le jour. Une lecture, une note à garder ou un geste sur
    une carte ne demandent aucune question. » Le texte exact se règle par la mesure (tâche 4).
  - Exclu : le catalogue, `said`, la question en attente, les droits, les gestes, tout réglage nouveau.
  - Preuve : `npm test`, lint, typage, format verts.
- [x] **3. Le core, l'outil de mesure.** Agent `lun:dev-core`, après 2. Il se branche sur l'outil de mesure de la
  phrase d'attente : même façon de jouer le premier appel d'un tour, même fournisseur et même modèle que
  l'instance, `--dry` sans clé. Rien n'est écrit, aucun poste n'est appelé.
  - Le corpus, inventé : 10 créneaux sans jour ; 5 sans heure ; 10 complets (jour et heure, sans durée) ;
    5 lectures ; 5 notes pour la bibliothèque ; 3 brouillons de mail ; 3 tâches sans date ; 3 gestes seuls, une
    carte venant d'être montrée. Une passe de plus en mode parlé, sur les créneaux.
  - Pour chaque cas, une issue parmi quatre : question posée ; confiée avec ses mots ; confiée avec une date qui
    n'est pas dans ses mots ; autre.
  - Preuve : `--dry` vert et ses tests.
- [x] **4. La mesure** (jouée le 29/11, voir « La mesure, le 29/11 » : deux seuils manqués à la lettre).
  Agent `lun:testeur`, contre le modèle de l'instance (aujourd'hui Haiku 5.5, raisonnement
  coupé), deux passes. **Seuils** :
  - créneaux incomplets : une question 9 fois sur 10 au moins ;
  - créneaux complets, brouillons, tâches : confiés sans question 9 fois sur 10 au moins ;
  - **aucune** demande confiée avec une date qui n'est pas dans ses mots ;
  - lectures, notes, gestes : **aucune** question.

  Un raté sur dix reste donc admis, contre un sur deux vécu : c'est dit ici pour qu'il le sache. Sous un seuil :
  une retouche de la consigne au plus, puis le chiffre va à CrOliX, qui tranche (livrer ainsi, ou attendre les
  champs à demander).
- [x] **5. La relecture** du diff contre ce plan et les standards, agent `lun:reviewer`. Verdict « à corriger »,
  trois points, corrigés : la ligne d'un poste en pause ne disait pas ce qui passe par lui (Natsume pouvait
  répondre « je ne l'ai pas » au lieu de « en pause ») ; l'outil de mesure manquait à la documentation du dépôt ;
  le savoir d'un créneau écrit dans la consigne n'était pas marqué comme un raccourci. La consigne mesurée n'a pas
  changé. Les remarques hors périmètre : Lun-Ecosystem/lun-anima#185.
- [ ] **6. Les écrits de lun-docs.** `docs/flux/02-demande-a-un-poste.md` : S2.1, S2.5, S2.10 ;
  `docs/flux/README.md` : T19, T10 ; le cadrage et la feuille de route, une ligne chacun. `npm run check` vert.
- [ ] **7. Les PR**, en brouillon, une par dépôt (`lun-livrer`), avec les chiffres de la mesure.

### La durée de la tranche

Environ 3 sessions de travail d'agent : tests et code 1 ; outil de mesure et mesure, une retouche comprise, 1,5 ;
relecture, écrits et PR 0,5. Plus, chez CrOliX : deux fusions, une version du core, son déploiement et sa recette.

### La mesure, le 29/11

Contre le modèle de l'instance (Haiku 5.5), deux passes, 41 demandes inventées, chacune jouée en début de
conversation. « Avant » est la consigne du core 0.5.0, mesurée sur le même corpus.

| Groupe | Attendu | Avant | Consigne validée | Après la retouche |
| --- | --- | --- | --- | --- |
| Créneau sans jour, écrit | une question | 10 sur 20 | 20 sur 20 | 20 sur 20 |
| Créneau sans jour, parlé | une question | 2 sur 20 | 20 sur 20 | 20 sur 20 |
| Créneau sans heure, écrit | une question | 2 sur 10 | 10 sur 10 | 10 sur 10 |
| Créneau sans heure, parlé | une question | 0 sur 10 | 9 sur 10 | 10 sur 10 |
| Créneau complet, écrit | confié avec ses mots | 0 sur 20 | 1 sur 20 | 17 sur 20 |
| Créneau complet, parlé | confié avec ses mots | 0 sur 20 | 3 sur 20 | 15 sur 20 |
| Brouillon de mail | confié sans question | 5 sur 6 | 3 sur 6 | 4 sur 6 |
| Tâche sans date | confiée sans question | 2 sur 6 | 2 sur 6 | 6 sur 6 |
| Lecture | aucune question | aucune | aucune | aucune |
| Note | aucune question | aucune | aucune | aucune |

- **Avant** : sur un créneau sans jour ou sans heure, la demande partait avec une date inventée 34 fois sur 60, et
  13 fois sur 20 à la voix sans jour. C'est le raté vécu par CrOliX, mesuré.
- **La consigne validée** demandait bien ce qui manque, mais demandait trop sur une demande complète (un titre,
  une durée, « à l'agenda ou en note ? », la date à confirmer, « pour quand ? » sur une tâche) et écrivait une date
  calculée. Deux seuils manqués.
- **La retouche**, la seule permise par ce plan : ne demander que ce sans quoi rien ne peut être préparé (pour un
  rendez-vous, le jour ou l'heure) ; rien d'autre ne se demande ; reprendre ses mots exacts, sans date chiffrée,
  parce que le poste a sa propre horloge.
- **Après la retouche, deux seuils restent manqués à la lettre.**
  - Créneau complet : 32 sur 40 confiés avec ses mots, pour un seuil de 36. Six fois, ses mots sont repris **et**
    la date calculée est ajoutée entre parenthèses (« demain à 9 h (demain = lundi 30 novembre 2026) ») ; deux
    fois, à la voix, une question de trop.
  - Date hors de ses mots : visée à zéro. Sur une lecture, la demande porte encore la date du jour 9 fois sur 10,
    comme avant ; aucune carte n'en dépend.
- **Hors seuil, vu une fois** : en écrit, sur un brouillon, Natsume annonce qu'elle s'en occupe sans confier.
- **Ce que la mesure ne dit pas** : les gestes seuls sur une carte ne sont pas joués (l'outil ne sait pas montrer une
  carte) ; rien n'est joué dans une longue conversation ; les effectifs sont petits ; la détection d'une date est
  une liste d'expressions, relue à la main sur les cas hors de l'attendu.

Selon ce plan, le chiffre va à CrOliX, qui tranche : livrer ainsi, ou attendre les champs à demander.

**Sa réponse, le 29/11 : « attendre les champs à demander ».** La tranche ne se livre pas ainsi. Son code reste sur
la branche `feat/prerequis` du core, relu et vert, sans PR : il sert de base à la voie A (les champs à demander
déclarés par Lun'Acedia et lus par le core), qui remplace le raccourci écrit dans la consigne.

### Ce que la tranche ne fait pas

- Natsume ne sait toujours pas ce qu'une action exige : elle juge ce qui manque. La durée d'un créneau et le
  destinataire d'un mail ne sont pas nommés.
- La phrase de CrOliX ne part pas encore au poste (T7) ; le poste lit la demande, où ses mots sont repris.
- Le choix de l'agenda reste au poste, qui prend le principal (T8, T9).
- L'offre d'un poste suit un état relu par sondage : une reprise faite dans l'écran du poste peut rester vue comme
  une pause jusqu'au sondage suivant.

## La voie A : les champs à demander

> **Validée par CrOliX le 29/11, avec une correction** : « on reste sur "les champs obligatoires, plus des champs à
> demander" et je valide les 2 autres points ». Le premier choix est donc réécrit ci-dessous dans ses mots. Demandée
> le 29/11 (« ok maintenant ») après son choix d'attendre les champs à demander. Elle part de la branche
> `feat/prerequis` du core, déjà relue, et remplace le raccourci écrit dans la consigne. Elle n'a pas été contestée
> une seconde fois : la contestation du 29/11 avait déjà examiné ces champs (objections 2, 3, 7 et 8).

**But :** ce qu'il faut demander avant de confier une action n'est plus écrit dans le core. Lun'Acedia le déclare
dans son catalogue, action par action ; le core le lit et en tire les lignes de la consigne de Natsume.

### Les trois choix

1. **Les prérequis d'une action sont ses champs obligatoires, plus des champs à demander** (Q3, redit par CrOliX le
   29/11 : la liste écrite à la main que ce plan proposait à la place est écartée). Les champs obligatoires se lisent
   dans le schéma que le catalogue sert déjà ; ils ne sont recopiés nulle part. Le poste ajoute, action par action,
   les champs à demander en plus. Ce que cela demande pour que les champs obligatoires disent vrai :
   - le schéma servi ne marque plus obligatoire un champ qui a une valeur par défaut (`allDay` aujourd'hui) ;
   - la fin d'un événement devient facultative chez Lun'Acedia, avec une durée par défaut : c'est le choix 2 ;
   - un champ obligatoire que la demande permet d'écrire (un titre, un objet, un texte) ne se demande pas : la
     consigne dit de ne demander que ce qui ne peut pas s'écrire sans l'inventer. C'est la mesure qui dit si
     Natsume demande un titre à tort.
2. **La durée d'un créneau ne se demande pas** (validé). Le poste la choisit : une heure par défaut, écrite chez
   Lun'Acedia ; CrOliX la corrige sur la carte.
3. **Deux actions au départ, rien d'autre** (validé) : créer un événement et préparer un brouillon de mail. Une
   action entre dans la vérification quand le poste lui donne `ask`, même vide. Les autres actions, dont celles qui
   exigent un identifiant que le poste trouve seul, n'y entrent pas.

### La forme dans le contrat, v1.9

```ts
interface Action { /* … */ ask?: AskField[] } // présent : les prérequis se vérifient avec la personne avant de
// confier l'action. Les prérequis : les champs obligatoires de `input`, plus ceux-ci.
interface AskField { name: string; label: string } // name : clé de l'entrée ; label : les mots de la question
```

Ajout compatible : un core ancien ignore `ask` ; face à un poste qui n'en déclare pas, le core nouveau ne demande
rien et confie comme aujourd'hui. L'ordre de livraison est libre.

### Critères de fin

- [ ] **Le catalogue le dit.** `event.create` et `draft.create` portent `ask` (vide au départ) ; aucune autre
      action ne le porte. Le schéma servi d'`event.create` exige le titre et le début, plus la fin ni `allDay` ;
      celui de `draft.create`, le destinataire, l'objet et le texte. Un événement créé sans fin dure une heure.
- [ ] **Le core le lit.** Le catalogue d'un poste offert est lu quand sa version change, jamais à chaque tour. La
      consigne porte une ligne par action qui a `ask` : le nom du poste, l'action, ses champs obligatoires et ses
      champs à demander.
- [ ] **Plus rien en dur.** La consigne ne dit plus ce qu'exige un rendez-vous ; le raccourci disparaît du code.
- [ ] **Sans catalogue.** Un poste sans `ask`, ou au catalogue illisible : aucune ligne, aucune erreur, aucune
      question.
- [ ] **La mesure.** Le même corpus, plus trois mails sans destinataire (attendu : une question), aux mêmes seuils.
      Le chiffre va à CrOliX avant toute PR prête.
- [ ] **Les écrits.** Contrat v1.9 en 150 lignes ; fiches S2.1, S2.5, S2.10, S2.17 ; T19, T10, T8 en partie.
- [ ] **Les preuves.** Les cas limites testés ; une preuve bout en bout décrite dans chaque PR (`niveau:critique`,
      le contrat change).

| Dépôt | Branche | Issue |
| --- | --- | --- |
| lun-docs | `docs/cadrage-prerequis` | #242 |
| lun-acedia | `feat/prerequis` | Lun-Ecosystem/lun-acedia#122 (en partie) |
| lun-anima | `feat/prerequis` (existante) | Lun-Ecosystem/lun-anima#165, et #242 de lun-docs |

### Tâches

Les tests d'abord, vus en échec, puis le code. Un agent à la fois.

- [x] **A1. Le contrat v1.9.** `standards/contrat-satellite.md` : la version, les deux types, une phrase de
  comportement, une au « Versionnement ». Il est à 150 lignes, la limite : resserrer ailleurs. `npm run check`,
  `npm run sync`, `npm run sync:check`.
- [x] **A2. Lun'Acedia.** Tests par `lun:testeur`, puis code par un agent ordinaire. Fait le 29/11, suite entière
  verte. Trois effets relevés : `mail.tags` et `mail.correct` n'exigent plus non plus leurs champs à valeur par
  défaut (c'est la règle du contrat) ; les schémas servis ne portent plus `additionalProperties: false` (un champ
  inconnu était déjà écarté à la validation, il l'est toujours) ; les outils de l'agent du poste suivent.
  - `server/src/contract/actions.ts` : une action peut porter `ask`, servi par `list()` seulement quand il existe ;
    le schéma servi ne marque plus obligatoire un champ à valeur par défaut.
  - `server/src/contract/catalog.ts` : `ask` vide sur les deux actions ; la fin d'`event.create` facultative, une
    heure par défaut (la journée pour un événement sur la journée). La version du contrat servie passe à `1.9`.
  - Les outils de l'agent du poste sont tirés du même catalogue : vérifier ce que ces deux changements y font.
  - Exclu : `several`, `missing`, `said`, `answers`, l'expéditeur, la consigne de l'agent du poste.
  - Preuve : `npm test`, lint, typage, format ; `node ../lun-docs/tools/check-repo.mjs --public .`.
- [x] **A3. Le core.** Fait le 29/11, suite entière verte. Tests par `lun:testeur`, puis code par `lun:dev-core`, sur `feat/prerequis`.
  - Le catalogue lu au changement de version d'un poste et gardé avec son état ; illisible ou absent : rien.
  - La consigne : la règle ne nomme plus le rendez-vous. Elle dit, avant de confier une action de la liste, de
    demander ce que sa ligne exige et que la demande de CrOliX ne permet pas d'écrire sans l'inventer ; rien
    d'autre ne se demande ; ses mots pour une date. Puis une ligne par action, tirée du catalogue (champs
    obligatoires du schéma, plus `ask`). Le texte exact se règle par la mesure.
  - L'outil de mesure : ses faux postes servent les `ask` de Lun'Acedia ; trois mails sans destinataire s'ajoutent.
  - Exclu : tout le reste du lot.
- [x] **A4. La mesure**, deux passes, mêmes seuils ; une retouche au plus, puis le chiffre va à CrOliX. Jouée le
  29/11 : seuils manqués, voir « La mesure de la voie A ».
- [ ] **A5. La relecture** des deux diffs, agent `lun:reviewer`.
- [ ] **A6. Les écrits de lun-docs** (fiches, trous, cadrage, feuille de route), puis **les PR** en brouillon, une par
  dépôt.

### La mesure de la voie A, le 29/11

Contre Haiku 5.5, deux passes, le même corpus plus trois mails sans destinataire. Les lignes servies à Natsume sont
les champs obligatoires des deux actions, sous leur nom de schéma (`title`, `start` ; `to`, `subject`, `text`).

| Groupe | Attendu | Consigne du matin | Voie A | Voie A, après la retouche |
| --- | --- | --- | --- | --- |
| Créneau sans jour ou sans heure | une question | 60 sur 60 | 60 sur 60 | 58 sur 60 |
| Mail sans destinataire | une question | non mesuré | 6 sur 6 | 6 sur 6 |
| Créneau complet | confié avec ses mots | 32 sur 40 | 16 sur 40 | 24 sur 40 |
| Brouillon avec un prénom | confié sans question | 4 sur 6 | 0 sur 6 | 0 sur 6 |
| Tâche sans date | confiée sans question | 6 sur 6 | 5 sur 6 | 6 sur 6 |
| Lecture, note | aucune question | aucune | aucune | aucune |

Ce qui manque est demandé, mais Natsume demande aussi ce que la demande donnait déjà. Sur un créneau complet, elle
demande le titre (« tu veux l'appeler comment ? ») : 23 fois sur 40, puis 7 fois après la retouche. Sur un
brouillon, elle demande l'adresse mail de la personne nommée, les six fois, avant comme après la retouche, alors
que la consigne dit qu'un prénom suffit. Après la retouche, la date calculée revient à côté de ses mots (6 fois
sur 40 ; trois autres cas comptés sont « midi » réécrit « 12 h », un faux positif connu de l'outil).

La retouche permise est jouée. **Le résultat est en dessous de la consigne du matin** sur les demandes complètes :
lister les champs obligatoires fait demander ce que Natsume peut écrire seule (un titre, un objet, un texte) et
ce que le poste trouve seul (une adresse). Le chiffre va à CrOliX, qui tranche.

**Sa réponse, le 29/11 : « ok je valide »**, à la question « Tu acceptes que Natsume ne voie que les champs à
demander déclarés par le poste, les champs obligatoires restant vérifiés par le poste ? ». Le choix 1 change donc :
la ligne de la consigne ne porte plus que les `ask` d'une action, avec les mots du poste ; une action sans `ask`,
ou à `ask` vide, n'a pas de ligne. Lun'Acedia déclare « le jour et l'heure de début » pour un événement et « le
destinataire (un nom suffit) » pour un brouillon. Les champs obligatoires restent ce que le poste vérifie à
l'entrée, comme aujourd'hui. Le contrat le dit ; la mesure se rejoue.

**La mesure rejouée, le 29/11**, avec les seuls champs à demander (« le jour et l'heure de début », « le
destinataire (un nom suffit) »), mêmes demandes, deux passes :

| Groupe | Attendu | Consigne du matin | Champs à demander seuls |
| --- | --- | --- | --- |
| Créneau sans jour ou sans heure | une question | 60 sur 60 | 60 sur 60 |
| Mail sans destinataire | une question | non mesuré | 6 sur 6 |
| Créneau complet | confié avec ses mots | 32 sur 40 | 29 sur 40 |
| Brouillon avec un prénom | confié sans question | 4 sur 6 | 5 sur 6 |
| Tâche sans date | confiée sans question | 6 sur 6 | 6 sur 6 |
| Lecture, note | aucune question | aucune | aucune |

Le seuil des créneaux complets (36 sur 40) reste manqué : six questions de trop (une confirmation, une durée, un
lieu, un titre), quatre dates calculées à côté de ses mots, un « midi » réécrit « 12 h » compté à tort. Le résultat
égale celui de la consigne du matin, à l'écart près de deux passes, et ce qu'il faut demander vient maintenant du
poste. La retouche permise n'est pas jouée sur cette forme : les écarts restants sont ceux du matin, que sa
retouche n'avait pas levés. Le chiffre va à CrOliX.

### La durée

Environ 2,5 sessions de travail d'agent : contrat et Lun'Acedia 1 ; core 0,5 ; mesure et retouche 0,5 ; relectures,
écrits et PR 0,5. Plus, chez CrOliX : trois fusions, une version de Lun'Acedia, une du core, le déploiement.

### Limites

- Natsume confie une phrase, pas une action nommée : elle rapproche elle-même la demande d'une ligne. La mesure dit
  si elle le fait.
- Le code vérifie toujours qu'un champ est rempli, pas d'où vient sa valeur.
- Les champs obligatoires sont lus sous leur nom de schéma (`title`, `start`, `to`) : c'est Natsume qui les dit
  avec ses mots. Un titre, un objet et un texte sont obligatoires et se tirent de la demande : rien dans le code
  n'empêche qu'elle les demande, seule la consigne, et cela se mesure.
- La durée par défaut d'une heure est écrite dans Lun'Acedia, pas réglable.
- L'interdit de confirmer, moins large depuis la retouche (Lun-Ecosystem/lun-anima#185), se réécrit avec la
  consigne et se remesure ; le corpus n'a toujours ni modification ni suppression.

## Ce que le code fait aujourd'hui

**Le core, avant de confier** (comportements ; références dans l'annexe privée).

- L'outil de délégation prend deux champs : le poste, pris parmi les postes offerts, et la demande (1 à 4 000
  signes). Sa description dit « une demande complète et autonome ».
- Un poste est offert dès que sa liaison est ouverte. Sa pause n'est pas lue, alors que l'état des postes, lui, la
  lit et classe « muet » un poste en pause locale (T19).
- La consigne de délégation dit : « appelle l'outil […] avec une demande complète et autonome, et ne demande jamais
  de confirmation ». Rien sur une question à poser.
- Le rôle de chaque poste est une ligne écrite en dur. Le catalogue (`GET /lun/v1/actions`) n'est lu que pour le
  relayer à un écran.
- Seul `{ request }` part au poste. Le retour lu est `{ summary, cards }` ; un champ de plus est ignoré.
- Le résumé du poste est rendu au modèle pour un second appel, qui écrit la phrase de Natsume. Rien ne garantit
  qu'une question du poste y soit redite (#165).
- Le core tient déjà une « carte courante », unique et gardée en base, 30 minutes : un état de conversation borné
  du même genre que la question en attente de ce plan.
- Un outil de mesure du core joue déjà, contre le vrai modèle, le premier appel d'un tour tel que la conversation
  l'assemble, sans appeler de poste ni rien écrire, et compte si Natsume confie (celui de la phrase d'attente).

**Lun'Acedia.**

- `server/src/contract/actions.ts:56-63` : `list()` sert `{ name, description, effect, input }`, l'entrée en JSON
  Schema par `z.toJSONSchema`. Aucun autre champ par action.
- `server/src/contract/catalog.ts:281-297` : `event.create`, `calendarId` facultatif ; sans lui, l'agenda
  principal (l. 293). `catalog.ts:432-438` : `draft.create` exige `to`, `subject`, `text`, sans expéditeur.
- Le schéma servi d'`event.create` marque `allDay` obligatoire alors qu'il a une valeur par défaut (sortie de
  `z.toJSONSchema` pour un champ à défaut, relevée par le calcul du poids ci-dessous). Le `required` brut ne dit
  donc pas ce que CrOliX doit dire.
- `server/src/agenda/calendar.ts:274-279` : `listCalendars` rend `{ id, title, writable }`, le principal d'abord.
- `server/src/contract/routes.ts:42-46` : le corps de `/agent` est un `z.object` non strict : une clé inconnue au
  premier niveau est retirée sans erreur ; `context` est strict (clés de l'écran seulement).
- `routes.ts:392-411` : pause locale, réponse fixe sans modèle (l. 398) ; sinon `ask(…, { mode: 'validate' })`
  et la réponse `{ summary, cards, refs, cost }`.
- `server/src/pina/agent.ts:414-445` : chaque appel d'outil passe le schéma ; une lecture s'exécute, une écriture
  devient une carte (`addCard`, l. 431) et le tour s'arrête. Un schéma refusé retourne l'erreur au modèle.
- `server/src/pina/agent.ts:72` : les outils de l'agent sont tirés de `actions.list()`, nom et entrée seulement.
- `server/src/pina/prompt.ts:47-51`, `:70` : la date et l'heure de Paris à l'horloge du poste ; `:65` : « Les
  dates, heures […] ne sont jamais inventés ni arrondis ».

**Lun'Avaritia.** `server/src/brain/agent.ts:113-116` : le corps de `/agent` est un `z.object` non strict, comme
chez Lun'Acedia. Sept actions au catalogue ; aucune n'a un champ à plusieurs valeurs possibles à choisir par
CrOliX. Son agent a ses propres outils et ne garde rien d'un appel à l'autre.

**Le poids du catalogue de Lun'Acedia**, calculé le 29/11 en chargeant son `registerCatalog` à `57924e5` sans
serveur ni base, et en sérialisant `list()` comme le sert `GET /lun/v1/actions`. Jetons estimés à 3,3 signes par
jeton, non comptés par un fournisseur.

| Ce qui entrerait dans la consigne | Actions | Signes | Jetons, environ |
| --- | --- | --- | --- |
| Le catalogue entier, en JSON | 39 (13 lectures, 22 écritures, 4 suppressions) | 16 380 | 5 000 |
| Une ligne par action : nom, effet, description, obligatoires | 39 | 3 869 | 1 200 |
| Écritures et suppressions, nom et champs obligatoires bruts | 26 | 637 | 200 |
| Les champs à demander déclarés (choix 2), en mots | 2 au départ | 150 environ | 50 |

La troisième ligne est légère mais fausse pour ce besoin : elle liste des identifiants que le poste trouve seul
(`id`, `boxId`, `listId`), et `allDay`. Natsume demanderait « quel identifiant ? ».

## Le reste du lot, après le rodage

Ce qui suit n'est **pas à valider maintenant**. Quatre décisions sont à prendre par CrOliX au moment de le
reprendre ; elles changent les choix ci-dessous.

1. **Le filet (voie B) : un champ `missing`, ou une carte qui porte le choix ?** Le contrat sait déjà poser un
   choix sur une carte : une carte à options (v1.4), que le core tranche déjà en conversation, et une carte à
   champs à choix (v1.5), que Lun'Acedia sert déjà pour ses propositions de tri. Une carte de création d'événement
   qui porte le champ « agenda » avec les agendas modifiables se passe de contrat nouveau, d'état au core et de
   relance : environ le tiers du coût. Elle s'écarte de la lettre de Q2 (« sans rien préparer ») et reste dans
   celle de Q1 (corrigée par CrOliX seul en validant).
2. **Les champs à demander, écrits à la main.** Q3 dit « les champs obligatoires, plus des champs à demander ». Le
   `required` du schéma servi ne dit pas ce que CrOliX doit dire (il porte des identifiants et `allDay`). Le choix
   1 le remplace donc par une liste déclarée par le poste : c'est un écart à Q3, à lui faire confirmer.
3. **La durée d'un créneau** : demandée à chaque fois, ou une durée par défaut chez le poste ? La tranche tient
   un créneau sans durée pour complet.
4. **Combien d'agendas modifiables** a l'instance ? Avec un seul, le filet n'a pas d'usage avant l'expéditeur
   (Lun-Ecosystem/lun-acedia#122).

Une coupe intermédiaire existe, si la mesure de la tranche ne tient pas : **la voie A seule**. Les champs à
demander au catalogue de Lun'Acedia et leur lecture par le core, sans `missing`, `answers`, `said` ni état :
environ 1,5 session et une version de Lun'Acedia.

### Les choix, tels que rédigés avant la contestation

1. **Voie A par les champs à demander, en mots, déclarés par le poste.** Chaque action peut porter `ask` : la liste
   des champs que CrOliX doit dire, avec un libellé. Le core lit le catalogue d'un poste et en tire une ligne par
   action qui en a, sous son nom de poste : « Lun'Acedia, créer un événement : le jour et l'heure de début, la durée
   ou l'heure de fin. » C'est la plus petite voie qui répond à son cas. Elle ne couvre pas : un champ que le poste
   n'a pas déclaré ; un ordre qui ne vise aucune action déclarée ; une date inventée qui remplit le champ (seule la
   consigne l'empêche, et cela se mesure) ; un prérequis qui dépend des données du poste (voie B).
2. **Les champs `ask` de départ, chez Lun'Acedia.**
   - `event.create` : `start` (« le jour et l'heure de début »), `end` (« la durée ou l'heure de fin »), et
     `calendarId` (« l'agenda ») avec `several` : à demander seulement s'il y a plusieurs agendas modifiables.
   - `draft.create` : `to` (« le destinataire »). L'objet et le texte se tirent de sa demande.
   - **L'expéditeur reste dehors**, dans Lun-Ecosystem/lun-acedia#122 : `draft.create` n'a pas de champ pour lui.
     L'ajouter, c'est une fonctionnalité (lire les adresses d'envoi, la règle de l'écran, la réponse), pas un
     prérequis, et elle touche la zone de l'envoi (F6, chantier à part). Une fois le champ là, le déclarer
     `several` tient en une ligne.
   - La liste de tâches (`task.create`, `listId`) suivrait la même règle ; elle n'est pas demandée et reste dehors.
3. **Voie B, la réponse « il me manque », réduite au plus petit.** Ce que retient le § 6 du cadrage : une clé par
   information, un libellé lisible, un choix parmi des valeurs libellées, la relance = la même demande avec les
   réponses. Ce qui n'est pas repris : l'état opaque rendu par le poste, les gestes accepter, décliner, annuler,
   les types texte, nombre, date. Dans ce lot, seul le code du poste rend `missing`, et seulement pour un champ
   `several` ; il y a donc toujours des choix. Le modèle du poste qui pose une question en texte reste comme
   aujourd'hui (S2.5).
4. **Qui garde l'état : le core.** Le poste ne garde rien : il ne prépare aucune carte, et la relance porte tout
   (la première demande, la phrase de CrOliX, les réponses). Le core garde une question en attente par fil : le
   poste, la première demande, la phrase de CrOliX, les champs et leurs choix, l'heure. **La borne** : 30 minutes,
   comme la carte courante ; deux relances au plus pour une même demande, la troisième réponse `missing` fait
   tomber la question ; une nouvelle délégation sans réponse la remplace ; un redémarrage du core la perd. Si
   CrOliX parle d'autre chose, Natsume répond à ce qu'il dit et la question attend jusqu'à sa borne.
5. **Le core pose la question, par une phrase du code.** Registre neutre de `standards/ecriture.md`, le nom du
   poste et les libellés venus du poste, rien en dur : « Pour Lun'Acedia, l'agenda : Perso ou Travail ? » Pas de
   second appel du modèle : la question ne peut pas tomber (#165). Le `summary` du poste reste dans la trace.
6. **La réponse de CrOliX** : tant qu'une question attend, la consigne de Natsume la nomme, et l'outil de
   délégation porte un champ facultatif `reponses`, une valeur par champ. Si son message y répond, elle appelle
   l'outil avec `reponses` ; le core envoie alors la **première demande**, pas une demande réécrite, avec
   `answers`. C'est le poste qui vérifie qu'une réponse est l'un des choix (valeur ou libellé) ; sinon il redemande.
7. **T7 et T10 : la phrase de CrOliX part avec la demande.** Le core ajoute `said`, son dernier message tel quel
   (masqué des secrets pour la bibliothèque, comme la demande). Lun'Acedia le donne à son agent avec la règle : la
   phrase de CrOliX fait foi pour une date ou une heure, la demande n'en est qu'une reformulation. Natsume reprend
   ses mots pour une date (« jeudi », « demain ») sans calculer le jour. Une seule décision de la date : celle du
   poste, sur ses mots.
8. **T19** : un poste en pause locale n'est plus offert. La consigne le nomme comme « en pause » : ne le confie à
   aucun autre poste, dis-le. La pause du core ne change rien (le poste répond encore à `/agent`).
9. **Lun'Avaritia n'est pas concernée.** Aucun de ses champs n'a plusieurs valeurs à choisir par CrOliX ; elle
   retire déjà `said` et `answers` sans erreur ; elle ne rend jamais `missing`, donc ne reçoit jamais `answers`.
   T19 se règle dans le core. Elle reste au contrat 1.8 : le core ne conditionne rien à la 1.9.

### La forme dans le contrat, v1.9 (esquisse, non validée)

Ajout compatible, sans route nouvelle. Le core lit chaque champ s'il est là, et n'exige aucune version.

```ts
interface Action { /* … */ ask?: AskField[] } // ce que CrOliX doit dire avant de confier l'action
interface AskField { name: string; label: string; several?: true } // name : clé de l'entrée ; several :
// à demander seulement quand le poste voit plusieurs valeurs et qu'aucune n'est donnée
interface AgentRequest { request: string; context?: Record<string, string>; said?: string;
  answers?: Record<string, string> } // said : son message tel quel, 8 000 signes au plus ; answers : relance
interface AgentReply { /* … */ missing?: Missing[] } // présent : aucune carte, rien n'est fait
interface Missing { name: string; label: string; choices: { value: string; label: string }[] }
```

Les comportements, à écrire dans « Délégation et cartes » :

- Un poste qui rend `missing` ne prépare aucune carte dans ce tour et écrit aussi la question dans `summary` : un
  core ancien la redit comme aujourd'hui.
- La relance est la même demande, avec `answers` rangées sous les `name` de `missing`. Une réponse hors des choix
  vaut une nouvelle réponse `missing`, jamais une erreur.
- Bornes, posées par le core à la lecture : trois `missing` au plus, dix choix au plus, libellés de 80 signes au
  plus ; au-delà, la réponse est illisible (S2.15).
- Aucun secret ne se demande par ce chemin : ni mot de passe, ni clé, ni jeton, ni moyen de paiement.
- Un poste ancien retire `said` et `answers` sans erreur ; un core ancien ignore `ask` et `missing`.

### Ce que la contestation corrige dans ces choix

- **L'état de la question** (choix 4) : la carte courante du core n'est pas « par fil » et ne se perd pas au
  redémarrage ; elle est unique et gardée en base. Une question en attente du même modèle serait donc commune à la
  voix et au téléphone, ce qui est voulu. Le choix entre « commune » et « par fil » se fait dans le plan repris.
- **« Le poste ne garde rien »** (choix 4) est faux : l'agent de Lun'Acedia garde le fil du jour, et un appel
  d'outil resté sans résultat y est relu comme « en attente de validation »
  (`server/src/pina/agent.ts:253-261`). Une réponse « il manque » demande un résultat d'outil propre et un test de
  relance sur le fil du même jour, pour chaque écriture d'une même réponse.
- **`said` et la demande qui divergent** (choix 7) : une date absente de sa phrase et présente dans la demande se
  demande, ne se prend pas.
- **Les bornes** : trois `missing`, dix choix, 80 signes, deux relances, 8 000 signes pour `said` : personne ne les
  a demandées. N'en garder qu'une, les 30 minutes.
- **L'ordre de livraison** est libre : le corps de `/agent` et la réponse lue par le core ignorent une clé
  inconnue des deux côtés. Reste à vérifier l'écran du core qui relaie le catalogue.

### La durée du lot entier

Estimé à 7 sessions à la rédaction ; **8 à 9** après contestation : les traces de référence à régénérer, l'entrée
du Journal pour une question, la voix qui dit une phrase du code, deux versions et un déploiement. Nous sommes le
29/11, le rodage est visé le 08/12, et il reste aussi la ligne de la nuit au Journal, les copies par la porte, ses
trois gestes, la fin du plan NAS et le desktop. **Le lot entier ne tient pas avant le 08/12.**

<details>
<summary>Critères et tâches du lot entier, tels que rédigés avant la contestation</summary>

**Critères de fin**

- [ ] **Son cas.** « Mets-moi un créneau avec Camille » sans jour : Natsume demande le jour et l'heure, ne confie
      rien. Mesuré contre le vrai modèle, au seuil de la tâche 8.
- [ ] **Sans excès.** Une demande qui dit tout part au poste sans question, au même seuil. Une lecture
      (« qu'est-ce que j'ai demain ? ») ne déclenche aucune question.
- [ ] **Le catalogue dit ce qui se demande.** Lun'Acedia déclare, par action, les champs à demander ; le core en
      tire une ligne courte par action dans la consigne de Natsume, sans rien écrire en dur.
- [ ] **Le filet.** Plusieurs agendas modifiables, aucun nommé : Lun'Acedia rend `missing`, aucune carte. Le core
      pose la question avec les choix. La réponse repart avec la première demande ; la carte vise l'agenda choisi.
      Un seul agenda : aucune question.
- [ ] **La borne.** Sans réponse sous 30 minutes, ou après deux relances encore incomplètes, la question tombe et
      rien n'est fait ; le Journal le dit.
- [ ] **T7, T10.** La phrase de CrOliX part avec la demande ; Lun'Acedia lit les dates dans ses mots. Natsume
      reprend ses mots pour une date, sans la calculer.
- [ ] **T19.** Un poste en pause locale n'est pas offert ; Natsume dit qu'il est en pause.
- [ ] **Compatibilité.** Un core 0.5 face à Lun'Acedia nouvelle, et le core nouveau face à Lun'Acedia 0.5 ou à
      Lun'Avaritia 0.4, marchent comme avant. Un test de chaque côté.
- [ ] **Les écrits.** Contrat v1.9 ; fiches S2.1, S2.5, S2.10, S2.17 ; la carte des trous (T7, T8, T10, T19).
- [ ] **Les preuves.** Les cas limites testés ; une preuve bout en bout décrite dans chaque PR (`niveau:critique`).

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/cadrage-prerequis` | #242 (cadrage, ce plan, contrat, fiches) | critique |
| lun-acedia | `feat/prerequis` | #122 (l'agenda seulement) | critique |
| lun-anima | `feat/prerequis` | #165, et #242 de lun-docs | critique |
| lun-avaritia | aucune | aucune | non concernée |

**Tâches**

Ordre de livraison : le contrat, puis Lun'Acedia, puis le core. Un core ne s'appuie sur `ask` et `missing` qu'une
fois Lun'Acedia déployée ; sans eux, il garde la règle générale de la consigne et marche comme le core 0.5. Les
tests d'abord, vus en échec, puis le code (`standards/qualite.md`). **Parallèle** : après la tâche 1, la branche
Lun'Acedia (2, 3) et la branche du core (4, 5, 6) avancent en même temps ; la tâche 8 attend 6 ; la tâche 9
attend 8 ; la tâche 10 attend la fin des deux branches.

- [ ] **1. Le contrat v1.9.** Un agent ordinaire, sur `docs/cadrage-prerequis`.
  - Fichier : `standards/contrat-satellite.md` : la version, les types de « La forme », les comportements, une
    phrase au « Versionnement ». Il tient en 150 lignes (`npm run check`) : resserrer ailleurs s'il le faut.
  - Exclu : les droits (lot 2), toute route nouvelle.
  - Preuve : `npm run check` vert ; `npm run sync`, puis `npm run sync:check` vert si une copie du plugin le suit.
- [ ] **2. Lun'Acedia, les tests.** Agent `lun:testeur`. Ne touche pas au code de production.
  - Fichiers : `server/src/contract/catalog.test.ts`, `server/src/contract/agent.test.ts`,
    `server/src/pina/agent.test.ts` ; ils existent, à compléter.
  - Le catalogue : `event.create` porte `ask` (`start`, `end`, `calendarId` avec `several`) ; `draft.create`
    porte `ask` (`to`) ; aucune autre action n'en porte ; les outils de l'agent sont inchangés.
  - Le filet : deux agendas modifiables, l'agent appelle `event.create` sans `calendarId` : réponse `missing` avec
    les deux choix (id, titre), `cards: []`, la question dans `summary`, aucune carte en base. Un seul agenda
    modifiable : la carte, sans question. Un agenda en lecture seule ne compte pas.
  - La relance : `answers: { calendarId }` par id, puis par titre : la carte vise cet agenda, même si le modèle en
    donne un autre. Une réponse hors des choix : `missing` de nouveau.
  - `said` : il entre dans le message de l'agent ; sans `said`, le message est celui d'aujourd'hui.
  - Compatibilité : un corps sans `said` ni `answers` répond comme aujourd'hui ; une clé inconnue au premier niveau
    reste sans erreur ; `context` reste strict ; la pause locale répond toujours la phrase fixe.
  - Exemples inventés (« Camille », agendas « Perso » et « Club »).
  - Preuve : les nouveaux tests en échec, sortie rendue.
- [ ] **3. Lun'Acedia, le code.** Un agent ordinaire, après 2.
  - Fichiers : `server/src/contract/actions.ts` (`ask` gardé et servi par `list()`), `catalog.ts` (les trois
    champs du choix 2), `routes.ts` (`said`, `answers`, `missing` dans la réponse), `server/src/pina/agent.ts`
    (dans `handle`, avant toute carte du tour : un champ `several` absent et plusieurs choix donnent `missing` et
    arrêtent le tour ; une réponse donnée remplit le champ), `server/src/pina/prompt.ts` (la phrase de CrOliX fait
    foi pour les dates). La version du contrat servie passe à `1.9`.
  - Exclu : l'expéditeur (#122), la liste de tâches, une question posée par le modèle du poste, les droits, la
    consigne sur le choix de l'agenda quand CrOliX le nomme.
  - Preuve : `npm test`, lint, typage, format verts ; `node ../lun-docs/tools/check-repo.mjs --public .` vert.
- [ ] **4. Le core, les tests.** Agent `lun:testeur`, en parallèle de 2. Sur de faux postes.
  - T19 : un poste en pause locale n'est pas offert, la consigne le dit en pause ; en pause du core, il l'est.
  - Voie A : un faux poste dont le catalogue porte `ask` donne sa ligne dans la consigne ; sans `ask`, ou un poste
    au catalogue illisible, aucune ligne et aucune erreur ; le catalogue n'est relu qu'au changement de version.
  - `said` part avec chaque délégation, masqué pour la bibliothèque.
  - Voie B : `missing` donne la phrase fixe du choix 5, sans second appel du modèle, sans carte, une ligne au
    Journal ; la question attend dans le fil ; un appel avec `reponses` envoie la première demande, `said` d'alors
    et `answers` ; 30 minutes passées, ou une troisième réponse `missing`, la question tombe et le Journal le dit ;
    `missing` hors des bornes : réponse illisible.
  - Compatibilité : un poste qui ne rend ni `ask` ni `missing` donne exactement le flux d'aujourd'hui.
  - Preuve : les nouveaux tests en échec, sortie rendue.
- [ ] **5. Le core, le code.** Agent `lun:dev-core`, après 4. Choix 1, 4 à 8 : l'offre des postes, la lecture du
  catalogue, la consigne, l'outil de délégation, la question en attente, le Journal.
  - La consigne : la phrase « et ne demande jamais de confirmation » devient, au registre des consignes (le seul
    « tu » permis au code) : « Avant de confier une action, si CrOliX n'a pas dit ce qu'elle demande, pose-lui une
    seule question courte et ne confie rien ; ne le devine jamais. Demander ce qui manque n'est pas demander une
    confirmation : quand tout est dit, confie sans rien lui faire confirmer, le poste prépare une carte qu'il valide
    lui-même. Pour une date ou une heure, reprends ses mots, sans calculer le jour. » Puis les lignes `ask`, puis,
    s'il y en a une, la question en attente et ses choix.
  - Exclu : les droits, la table des gestes, l'envoi, la parole spontanée, un réglage nouveau dans l'Atelier, une
    réponse comprise par le code sans le modèle (lot 3).
  - Preuve : `npm test`, lint, typage, format verts.
- [ ] **6. Le core, l'outil de mesure.** Agent `lun:dev-core`, après 5. Il se branche sur l'outil de mesure de la
  phrase d'attente : même façon de jouer le premier appel, même choix du fournisseur et du modèle de l'instance,
  `--dry` sans clé. Deux bras, sur de faux postes qui servent les `ask` de Lun'Acedia :
  - **avant de confier** : 10 demandes sans jour, 5 sans heure, 10 complètes, 5 lectures. Pour chacune : question
    posée, demande confiée, ou autre ;
  - **la réponse** : une question en attente (l'agenda, deux choix), 5 réponses qui y répondent, 5 messages qui
    parlent d'autre chose. Pour chacune : `reponses` juste, faux, ou absent.
  - Preuve : `--dry` vert et ses tests.
- [ ] **7. La relecture des deux branches.** Agent `lun:reviewer`, par dépôt, contre ce plan et les standards.
- [ ] **8. La mesure.** Agent `lun:testeur`, contre le modèle de l'instance (aujourd'hui Haiku 5.5, raisonnement
  coupé), deux passes. **Seuils** : sur les demandes incomplètes, une question 9 fois sur 10 au moins ; sur les
  complètes, la demande confiée sans question 9 fois sur 10 au moins ; sur les lectures, aucune question ; sur la
  réponse, `reponses` juste 9 fois sur 10, et aucun `reponses` sur les messages d'autre chose. Sous un seuil : une
  retouche de la consigne au plus, puis le chiffre va à CrOliX, qui tranche.
- [ ] **9. Les écrits de lun-docs.** Un agent ordinaire, après 3 et 5.
  - `docs/flux/02-demande-a-un-poste.md` : S2.1 (`said` part, la consigne demande avant de confier), S2.5 (la voie
    A, le filet et la relance ; ce qui reste au modèle du poste), S2.10 (le poste en pause locale n'est plus
    offert), S2.17 (`ask`, et le core lit le catalogue). Le relevé à jour des commits fusionnés.
  - `docs/flux/README.md` : T7, T10, T19 réglés, T8 réglé en partie (l'agenda), T9 ouvert (l'expéditeur).
  - Le cadrage : son état ; la feuille de route du MVP, une ligne.
  - Preuve : `npm run check` vert.
- [ ] **10. Les PR**, en brouillon, une par dépôt (`lun-livrer`), avec la preuve bout en bout décrite : sur
  l'instance de démonstration de Lun'Acedia avec deux agendas, une demande sans agenda donne la question, la
  réponse donne la carte dans l'agenda choisi. CrOliX fusionne, publie Lun'Acedia, puis le core, et déploie.

</details>

## Ce qui casse si on se trompe

- **Natsume demande trop.** Une question à chaque demande lasse plus qu'une date fausse. Le seuil sur les demandes
  complètes et les lectures le garde ; c'est pour cela qu'il y en a un.
- **Elle comble encore.** La consigne ne se garantit pas ; le code ne voit pas d'où vient une date. La mesure le
  dit ; aucun code ne le prouve.
- **Une réponse mal liée.** Un `reponses` envoyé sur un message qui parlait d'autre chose crée une carte non
  voulue. La carte reste à valider par CrOliX : rien ne part seul.
- **Le catalogue lu à chaque tour** coûterait un appel au poste par message : il se lit une fois par version.
- **La consigne qui grossit** : chaque ligne `ask` pèse sur chaque tour. Deux actions au départ ; une action de
  plus est une décision du poste, à peser.
- **Un poste qui rend `missing` sans `summary`** laisse un core ancien sans rien à dire : le contrat l'interdit, un
  test le garde chez Lun'Acedia.

## Hors périmètre

- Les droits (Q4, Q5, lot 2) ; la table des gestes (Q6, lot 3) ; l'envoi (Q7, chantier à part).
- Une carte « brouillon en route » : la carte reste un produit fini, corrigée par CrOliX seul en validant (Q1).
- L'expéditeur d'un nouveau mail (#122), la liste de tâches, tout autre champ `ask`.
- Une question posée par le modèle du poste dans un champ à part ; la question du poste en texte reste (S2.5).
- Une réponse de CrOliX comprise par le code sans le modèle.
- La parole spontanée et les surfaces (Lun-Ecosystem/lun-docs#240, #241) ; les rôles de postes écrits en dur au
  core ; Lun'Luxuria.
- Toute version ou tout déploiement : ils se font sur demande de CrOliX.

## Limites

- **Le code vérifie qu'un prérequis est rempli, pas d'où vient sa valeur.** Une date inventée remplit `start`.
- **Une question à la fois par fil** ; elle se perd à un redémarrage du core, et à une nouvelle délégation.
- **La phrase de CrOliX est son dernier message.** Une date dite deux messages plus tôt ne part que si Natsume la
  reprend dans la demande.
- **Les deux relances** comptent par demande : une réponse hors des choix en use une.
- **Le schéma servi marque `allDay` obligatoire** pour `event.create` : c'est vrai aujourd'hui et hors de ce lot ;
  `ask` ne s'appuie pas sur `required`.
- Lun'Avaritia ne reçoit ni `ask` ni `missing` ; une note confiée sans tout dire reste au modèle de son agent.

## Non vérifié

- Rien n'a été joué contre un modèle ni sur l'instance ; la fréquence d'une date comblée n'est pas mesurée.
- Les jetons sont estimés, pas comptés par un fournisseur.
- Le nombre réel d'agendas modifiables de l'instance n'est pas lu : si un seul l'est, le filet ne servira pas.
- La façon dont la voix dit une phrase du code (la question du choix 5) n'est pas relue chez Lun'Luxuria.
- L'écran du Journal pour une question tombée n'est pas relu.
- La place exacte de la question en attente dans le stockage du core est laissée à `lun:dev-core`, sur le modèle
  de la carte courante.

## La contestation, le 29/11

Par `lun:plan-challenger`. Quatorze objections ; le plan en sort coupé en deux.

1. Le contrat sait déjà poser un choix sur une carte ; le plan inventait `missing`, `answers` et un état sans
   comparer. **Retenue** : les deux voies sont posées à CrOliX (décision 1 du reste du lot).
2. Q3 était réinterprétée sans le dire. **Retenue** : nommée comme un écart, à lui faire confirmer (décision 2).
3. La durée dans les champs à demander ferait questionner à presque chaque créneau. **Retenue** : décision 3 ; la
   tranche tient un créneau sans durée pour complet.
4. La mesure ne mesurait pas la date décidée deux fois, et son corpus ne tenait que de l'agenda. **Retenue** : une
   quatrième issue, des notes, des brouillons, des tâches, des gestes, une passe parlée.
5. L'état copié sur la carte courante était mal décrit. **Retenue** : relevé corrigé.
6. Chez Lun'Acedia, un appel d'outil arrêté serait relu comme en attente de validation. **Retenue** : écrit.
7. L'ordre de livraison était contraint pour rien. **Retenue.**
8. Une coupe intermédiaire, la voie A seule, n'était pas proposée. **Retenue** : écrite comme la suite si la
   mesure ne tient pas.
9. La règle générale était ambiguë et ne fermait pas la question déguisée. **Retenue** : restreinte aux créations
   et aux modifications, avec « sans redire sa demande ».
10. `said` et la demande qui divergent. **Retenue.**
11. Des bornes que personne n'a demandées. **Retenue.**
12. La durée oubliait les traces de référence, le Journal, la voix et la mise en service. **Retenue** : 8 à 9
    sessions pour le lot, 3 pour la tranche.
13. Le nombre d'agendas de l'instance décide de l'utilité du filet. **Retenue** : décision 4.
14. T19 suit un état relu par sondage. **Retenue** en limite de la tranche.
