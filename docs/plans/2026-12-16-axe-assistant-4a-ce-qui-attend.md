# Axe assistant, lot 4a : ce qui attend, compté une seule fois. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Livré par :** lun-docs#314 (ce plan, le contrat, les fiches de flux), lun-anima#293 (le core), lun-acedia#179 et
> lun-avaritia#74 (les postes), en brouillon.
>
> **Issues :** Lun-Ecosystem/lun-docs#313 (le cadre, public). Privées : lun-anima#292 (le relevé), #167, #175, #193,
> #291. **Cadrage :** `docs/specs/2026-12-01-axe-assistant.md` (§ 2.6, § 2.7, § 6, § 7).
>
> **Suite de :** la marche 3b-2 et l'étape 3 (les mails de Lun'Acedia), fusionnées le 16/12. **Avant :** le lot 4b
> (le Journal dit l'état vrai), dont les critères se figent à son ouverture.
>
> **Niveau :** `niveau:critique` (un signal de plus entre les postes et le core, des compteurs lus à plusieurs
> endroits).
>
> **Statut : validé par CrOliX le 16/12**, cadre (sept décisions, sept critères) et plan (choix a à g) : ce plan ne
> rouvre pas le cadre. Écrit, contesté et amendé le 16/12. Il ne décrit que des comportements vus de l'extérieur ; fichiers,
> lignes et tests des dépôts privés sont dans leurs issues (lun-anima#292).
>
> **Ce que Claude a relu.** Le cadre et le relevé, le contrat, les fiches de flux 02, 03, 04 et 06, la spec, les
> standards d'écriture et du dictionnaire ; puis le code des trois dépôts sur `main`, par le graphe puis les fichiers.
> **Chaque constat est marqué : fait (code relu), relevé (pris du relevé, non relu), jugement (Claude).**

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/axe-assistant-4a` | #313 : ce plan, le contrat, les fiches, les coches | standard |
| lun-anima (le core) | `feat/assistant-attente` | #292 (précisions), #167, #175, #291 | critique |
| lun-acedia | `feat/assistant-naissance` | #193 | standard |
| lun-avaritia | `feat/assistant-naissance` | #193 | standard |

Une branche et une PR par dépôt, en brouillon, jamais empilées. **Aucune version, aucun déploiement.** 0 $ : aucun appel
payant. Une seule suite complète à la fois sur ce poste, lancée par la session principale.

**But.** Que le core dise le même nombre de cartes qui attendent partout, pile comprise, et le vrai : un poste dit quand
une carte naît, une carte illisible ne bloque pas les autres, un « introuvable » qui ne vient pas du contrat n'écrit
plus « Retirée ».

## Critères de fin (figés le 16/12)

1. Le Bureau, les compteurs, Natsume, la lettre, le point du matin et les notifications lisent ce qui attend par une
   seule fonction ; un test le garantit.
2. Pour les mêmes cartes, tous disent le même nombre, piles comprises, y compris pendant qu'un geste est en cours.
3. Une carte qui naît chez un poste est signalée et paraît au Bureau en quelques secondes, sans attendre la relecture.
4. Une carte illisible est écartée seule et se dit ; les autres restent lues.
5. Une réponse « introuvable » qui ne vient pas du contrat ne s'écrit plus « Retirée ».
6. Un poste d'avant et un core d'avant continuent de se lire.
7. Tests d'abord, barrières vertes, aucun appel payant.

## Ce que le code fait aujourd'hui

Relu le 16/12 sur `main` (core 0.9.0 et suites, Lun'Acedia et Lun'Avaritia après 3b-2). Rien exécuté.

- **Fait.** Cinq endroits **comptent ou listent** ce qui attend, chacun à sa façon : la file (Bureau, compteurs,
  lettre), la situation donnée à Natsume, le point du matin, l'arrivée des notifications, et le mot « depuis ce matin ».
  Le point du matin garde une carte dont le geste est en cours ; les autres la retirent, sauf le mot, qui lit le
  Journal.
- **Fait.** D'autres endroits cherchent **une** carte par son identifiant (une ligne du Journal, une notification avant
  son envoi), ou notent toutes les cartes déjà connues au premier appareil. Ils ne comptent rien.
- **Fait.** La file compte une pile pour une ; la lettre, l'appel du matin et le titre de la lettre suivent. Natsume,
  elle, liste les cartes une à une. Le mot du Bureau « depuis ce matin » compte une ligne par demande, pas par carte.
- **Fait.** À l'écran, la ligne d'un geste en cours retire une carte du compte de son groupe, même pour une pile de N.
- **Fait.** Le core relit un poste à tout événement qu'il en reçoit, sans en lire le type, après 50 ms, puis prévient le
  panneau si les cartes ont changé. Il relit aussi, tout de suite, après une réponse de délégation qui rend des cartes.
  Sans événement, la relecture est toutes les deux minutes.
- **Fait, naissances chez Lun'Acedia.** Une proposition du tri est signalée une fois par passe, après son écriture. Une
  carte de conflit d'agenda l'est, par carte. Une carte de l'agent préparée depuis l'écran du poste ne l'est pas.
- **Fait, naissances chez Lun'Avaritia.** Les brouillons et questions d'un lot, et le brouillon d'un import, ne sont pas
  signalés. Seuls le sont la sortie d'attente d'un brouillon et son retour.
- **Fait.** Une seule carte qui ne passe pas la validation fait échouer la lecture de toutes les cartes du poste : la
  file passe « périmée » et garde l'état d'avant. Une carte qui manque est relue seule ; un 404 vaut « Retirée, sans
  décision », quel qu'en soit le corps. Un 404 sans corps du contrat est relu à chaque passe, sans limite.
- **Fait.** Les deux postes répondent `{ error: 'Carte inconnue' }` en 404 pour une carte inconnue ; une route absente
  rend le 404 en texte du serveur. La fausse satellite du banc écrit un autre texte : le texte n'est pas le contrat.
- **Relevé.** Le 16/12, 17 cartes attendaient et la lettre en a compté 16 : deux cartes du même titre font une pile.

## Les choix de forme

Sept choix que le cadre ne tranche pas. Chacun dit ce qui le porte. **Validés par CrOliX le 16/12.**

### a. La fonction unique et ses cinq lecteurs

- *Choix.* Une fonction rend les cartes qui attendent **une à une**, chacune avec son poste et l'heure de lecture de ce
  poste, en retirant celles dont le geste est en cours. Elle ne connaît ni piles ni groupes : la file les fabrique pour
  l'écran. Elle ne dépend que de la base.
- *Les cinq lecteurs, tous branchés dessus.* 1. La file, donc le Bureau, les compteurs, la Constellation, les gestes et
  la lettre. 2. La situation de Natsume. 3. Le point du matin. 4. L'arrivée des notifications. 5. Le mot du Bureau
  « depuis ce matin ».
- *Ce qui n'y passe pas, exprès.* Chercher une carte par son identifiant garde sa lecture directe et son comportement
  d'aujourd'hui : les lignes du Journal, la notification relue avant l'envoi. Le premier appareil continue de noter
  **toutes** les cartes connues, gestes en cours compris : en oublier une la ferait notifier plus tard à tort.
- *Garde.* Un test parcourt les sources du core et échoue si le cache des cartes se lit ailleurs que dans une courte
  liste de fichiers, chacun avec sa raison. Un second sème deux postes reliés, une pile, une échéance, une urgence et un
  geste en cours, et exige le même nombre de **cartes** des cinq lecteurs.
- *Ce qui la porte.* Fait : cinq lectures, trois règles différentes.

### b. Une pile de N compte N

- *Choix.* Partout où un nombre est montré ou donné au modèle, la pile compte ses cartes. Le Bureau garde le groupement
  à l'écran. Le compte d'un groupe, le total, la lettre, le titre de la lettre, la ligne de compte de l'appel du matin
  et le mot « depuis ce matin » comptent des cartes. La phrase de la lettre est la même, seul le nombre change.
- *Échéances et urgences.* Elles ne sont pas des cartes. Le Bureau continue de les ajouter à son total (« à trancher »),
  la lettre de les dire à part : avec une échéance, le total du Bureau dépasse donc d'une le nombre de cartes de la
  lettre. C'est voulu : l'égalité du critère 2 porte sur les cartes.
- *Pile mêlée.* Une carte d'importance basse compte comme basse même dans une pile qui en a d'autres ; aujourd'hui la
  pile entière suit sa carte la plus importante.
- *Phrases.* La lettre dit « Cartes à trancher … : N en tout (x chez A, y chez B), dont L d'importance basse » ; l'appel
  du matin dit « À trancher à l'heure de la lettre : N cartes en tout … ; ci-dessous, les K premières ». **Aucune
  consigne de modèle n'est créée ni retouchée** : aucune ne parle de pile (fait). Le « ci-dessous » devient exact,
  puisque le point liste déjà les cartes une à une. Une lettre déjà écrite garde le nombre qu'elle a écrit.
- *Le bouton « Valider les N cartes ».* Il continue de compter ce qu'il valide : les cartes seules groupables, jamais
  une pile (fait). Le compteur du groupe peut donc dépasser N. « Valider les N » d'une pile compte déjà ses cartes
  cochées.
- *Ce qui la porte.* Fait : l'écart du 16/12 et le cadre (décision 4). Jugement : garder le bouton tel quel.

### c. Même nombre pendant un geste, et jusqu'à la relecture

- *Choix.* La règle de la file (une carte dont le geste est en cours, ou parti et pas encore relu, est cachée) passe
  dans la fonction. À l'écran, la ligne d'une pile en cours retire N cartes du compte, pas une.
- *Ce qui la porte.* Fait : la règle existe, le point du matin ne l'applique pas.

### d. La naissance d'une carte est signalée

- *Choix.* Le signal existant d'une carte qui change (événement `log`, titre « Carte mise à jour »), **sans sorte
  nouvelle**. Un par passe, jamais par carte, **après** l'écriture : le core relit à tout événement, et la carte est
  déjà servie quand il la demande.
- *Lun'Acedia.* La fin du tour de l'agent signale une fois, **si une carte attend encore**, même quand le tour finit en
  erreur après l'avoir écrite (le mode « immédiat » n'émet rien de plus : la sortie de la carte est déjà signalée). Le
  tri et les conflits gardent leur signal.
- *Lun'Avaritia.* Un lot, après son enregistrement, signale une fois s'il a écrit quelque chose ; un échec qui revient
  en arrière n'en émet pas. Un import signale une fois.
- *Côté core.* Rien à changer (fait). Délai attendu : 50 ms, deux appels au poste, le rafraîchissement du panneau :
  quelques secondes (non mesuré sur l'instance). La passe publie avant de lire le catalogue du poste.
- *Contrat.* Sans numéro de version neuf : la phrase de la section Cartes (« un poste peut signaler de même une carte
  qui revient en attente ») dit aussi « ou qui vient de naître ». Aucune ligne ajoutée, le standard reste à 150 lignes.
- *Ce qui la porte.* Fait : chemin de chaque naissance retracé, relecture du core à tout événement. Jugement : un signal
  par passe (un tri long retarde sa première carte), et le tri n'est pas touché.
- *Écart avec le cadre.* Le cadre parle d'un signal « chez les deux postes » : chez Lun'Acedia, deux des trois
  naissances sont déjà signalées. #193 (la carte du fil, trois minutes) est peut-être déjà réglée par la relecture après
  réponse : à rejouer.

### e. La carte illisible s'écarte seule et se dit

- *Choix.* La liste est lue carte par carte. **Une carte déjà connue qui devient illisible garde sa dernière version
  lue** : elle attend toujours chez son poste, donc rien ne la croit partie, ni le Bureau, ni le Journal, ni les
  notifications. Une carte jamais lue est écartée. La lecture réussit, les autres cartes vivent normalement.
- *Elle se dit* sur la fiche du poste, dans la Constellation, à la ligne « Dernière erreur » qui existe déjà : « 2
  cartes illisibles ». Le journal du service nomme les cartes une fois, quand leur liste change, pas à chaque relecture.
- *Une carte sans identifiant* est comptée dans l'erreur et écartée.
- *Ce qui la porte.* Fait : une carte invalide fait échouer toute la liste aujourd'hui ; la fiche du poste affiche déjà
  la dernière erreur. Écarté : l'état de santé du core, qu'aucun écran ne montre (fait) ; un échec de lecture quand
  aucune carte n'est lisible, inutile puisque les cartes connues restent.

### f. Le 404

- *Choix.* « Carte inconnue » est un 404 dont le corps est un objet JSON avec un `error` texte, comme le dit le contrat
  ; le texte n'est pas comparé. Un autre 404 (texte, vide) ne sort personne de l'attente : la carte est relue à la passe
  suivante, comme après toute erreur.
- *Pas de borne.* Une carte sans réponse du contrat est relue toutes les deux minutes, sans affamer les autres (les
  relectures tournent déjà, fait). Une borne serait du code pour un cas qu'aucun poste réel ne produit.
- *Contrat.* La ligne 404 du tableau des erreurs dit : carte inconnue, avec le corps `{ error }`.
- *Ce qui la porte.* Fait : les deux postes rendent le corps du contrat, une route absente non.

### g. Compatibilité et retour arrière

- *Choix.* Aucun stockage ne change, d'aucun côté. Poste 0.8.2 et 0.4.3 avec un core neuf : naissances relues à deux
  minutes, comme aujourd'hui ; leurs 404 ont déjà le corps du contrat. Poste neuf avec un core ancien : un événement
  `log` de plus, que ce core traite comme tout événement. Retour arrière : l'image précédente de chaque dépôt.
- *Ce qui la porte.* Fait : le core ne lit pas le type des événements ; la liste des cartes illisibles déjà
  dites vit en mémoire. Un core qui lit une lettre écrite par le core neuf lit ses nombres tels quels.

## Ce que CrOliX verra changer

- **Des nombres plus grands, et justes.** Là où une pile comptait une, elle compte ses cartes : le groupe du Bureau, «
  Tout N », le menu, la constellation, la fiche du poste, les phrases de Natsume, la lettre et le titre de la lettre.
  L'écart du 16/12 (17 contre 16) ne peut plus se produire.
- **Le bouton « Valider les N cartes »** ne change pas : N est ce qu'il valide.
- **Une carte préparée dans l'écran de Lun'Acedia, un lot de Lun'Avaritia ou un import** paraît au Bureau en quelques
  secondes, non en deux minutes.
- **Pendant un geste**, le point du matin retire la carte comme le Bureau.
- **Une carte illisible** n'arrête plus la lecture des autres ; la fiche du poste dit combien le sont.
- **Une réponse « introuvable » qui n'est pas celle du contrat** n'écrit plus « Retirée ».
- **Le mot « depuis ce matin »** compte des cartes, pas des demandes.

## Les tests existants dont l'attente change

Détail (ancienne et nouvelle valeur, fichier et ligne) dans les précisions privées. **Douze tests, calculés à la main,
jamais joués :** huit dans le core, quatre dans Lun'Acedia, aucun dans l'UI du core, aucun dans Lun'Avaritia.

| Où | Test | Ancienne valeur | Nouvelle valeur |
|---|---|---|---|
| core, file | « une pile compte une » | compte du groupe 2 | 3 |
| core, file | cartes à corriger jamais en pile | compte du groupe 3 | 4 |
| core, file | « le total est urgences plus comptes » | total 3 | 4 |
| core, lettre | « une pile compte une » | comptes 3 et 1, bas 2, à trancher 6 | 4 et 1, bas 4, à trancher 9 |
| core, appel du matin | « une pile compte une » | à trancher 2 | 4 |
| core, mot du Bureau | trois tests « depuis ce matin » | mêmes valeurs | mêmes valeurs, la mise en place sème le cache |
| Lun'Acedia, agent | quatre tests du signal de sortie, en mode « valider » | un nombre de signaux | un signal de plus chacun (la naissance) |

Les fixtures dont le compte d'un groupe est le nombre de lignes, avec une pile (deux fichiers d'UI) sont corrigées sans
changer d'attente. Une dizaine de tests sont à vérifier par `lun:testeur` avant d'écrire le code (point du matin,
situation, notifications, Journal, lecture d'une carte invalide) : ils s'ajoutent à ce tableau s'ils bougent.

**À l'exécution (16/12), seize tests.** Les douze valeurs calculées sont confirmées. Quatre s'ajoutent, dits à CrOliX :

| Où | Test | Ancienne valeur | Nouvelle valeur |
|---|---|---|---|
| core, lecture | une carte mal formée dans la réponse | la lecture échoue, les anciennes cartes restent | elle est écartée, « 1 carte illisible » |
| core, écran | le titre d'un groupe avec une pile de deux | 5 | 6 (la fixture comptait la pile pour une) |
| Lun'Acedia, agent | deux tests sur l'expiration d'une carte | un nombre de signaux | un signal de plus chacun (la naissance) |

## Les tâches

Chaque tâche de code commence par ses tests. Le graphe se lit avant tout fichier. Aucune tâche ne rend rouge un test
existant, sauf ceux du tableau ci-dessus. `lun:reviewer` relit chaque tâche de code avant la suivante.

- [x] **1. Contrat, fiches, spec** (lun-docs). Les deux phrases du contrat (naissance signalée, 404 du contrat) sans
  ligne de plus ; les fiches 03 (S3.2 : le signal de naissance ; S3.7 : la pile compte N ; la lecture des cartes), 04
  (le signal par passe du tri) et 06 (la lettre et le point comptent des cartes) ; la spec § 2.6, § 6 et § 9 point 4 mis
  au cadre (pas de table de travail, le Journal ne repart pas vide). *Preuve :* `npm run check`, `npm run sync:check`
  verts, `standards/contrat-satellite.md` à 150 lignes. *Agent :* Claude (`lun:redacteur-plan`). **Parallèle avec 2 à
  4.**
- [x] **2. Tests du core, rouges** (lun-anima). La garde de lecture ; un nombre égal de cartes chez les cinq
  lecteurs (pile, échéance, urgence, geste en cours) ; une pile de trois compte trois ; la carte illisible (connue :
  gardée au Bureau, au Journal et aux notifications ; jamais lue : écartée ; sans identifiant ; seule de sa liste ; dite
  une fois) ; le 404 du contrat contre le 404 sans corps ; un signal d'un faux poste fait paraître la carte
  avant l'intervalle (caractérisation, verte d'emblée) ; les douze attentes changées. *Preuve :* rouges pour la bonne
  raison, verts hors les rouges attendus. *Agent :* `lun:testeur`. **Parallèle avec 1, 3, 4.**
- [x] **3. Tests de Lun'Acedia, rouges.** Un tour « valider » qui laisse deux cartes émet un seul signal ; un tour sans
  carte, ou en mode « immédiat », n'en émet pas de plus ; un tour qui finit en erreur
  après avoir écrit une carte la signale ; la carte est servie quand l'écouteur reçoit l'événement ; le
  tri et les conflits gardent leur signal ; les quatre attentes changées. *Agent :* `lun:testeur`. **Parallèle.**
- [x] **4. Tests de Lun'Avaritia, rouges.** Un lot qui écrit signale une fois après l'enregistrement ; un lot vide, ou
  qui revient en arrière, n'émet rien ; un import signale une fois ; accepter, refuser, remettre gardent leur signal.
  *Agent :* `lun:testeur`. **Parallèle.**
- [x] **5. La fonction unique** (lun-anima). La fonction, les cinq lecteurs branchés, le test de garde vert. *Preuve :*
  tâche 2 verte sur les lecteurs et la garde. *Agent :* `lun:dev-core`. *Dépend de 2.*
- [x] **6. Compter les cartes** (lun-anima, et l'UI du core). Compte du groupe et total ; lettre, appel du matin, mot «
  depuis ce matin » ; le raccourci du « ci-dessous » retiré ; le retrait de N cartes pour une pile occupée à l'écran.
  *Preuve :* les douze attentes à leur nouvelle valeur ; coup d'œil Chrome sur le Bureau (une pile, un geste en cours),
  lecture seule. *Agent :* `lun:dev-core`, `lun:dev-front` pour la ligne d'écran. *Dépend de 5.*
- [x] **7. Carte illisible et 404** (lun-anima). Lecture carte par carte ; la dernière version lue d'une carte connue
  est gardée ; la dernière erreur du poste et la ligne unique ; le 404 du contrat. *Preuve :* tâche 2 verte sur ces cas.
  *Agent :* `lun:dev-core`. *Dépend de 5* (mêmes fichiers de lecture).
- [x] **8. Naissance chez Lun'Acedia.** Le signal de fin de tour, une fois, si une carte attend. *Preuve :* tâche 3
  verte. *Agent :* développeur général (Sonnet), briefé par ce plan et les précisions privées. *Dépend de 3. Parallèle
  avec 5 à 7 et 9.*
- [x] **9. Naissance chez Lun'Avaritia.** Le signal après le lot et l'import. *Preuve :* tâche 4 verte. *Agent :* idem.
  *Dépend de 4. Parallèle avec 5 à 8.*
- [x] **10. Preuve et livraison.** La suite complète de chaque dépôt, une à la fois ; le banc de chaîne à blanc, s'il
  charge toujours (0 $) ; la preuve locale du délai : un faux poste fait naître une carte, elle paraît dans la file
  avant l'intervalle ; les quatre PR en brouillon, plan coché. *Agent :* session principale, `lun:livreur`. *Dépend de 1
  à 9.*

## Ce que l'exécution a montré (16/12)

- **Les suites complètes, une à la fois :** core 5 337 tests, Lun'Acedia 2 179, Lun'Avaritia 707, toutes vertes.
  Dépense : 0 $.
- **Le délai, de bout en bout en local :** un vrai core jetable relié au vrai Lun'Avaritia de démonstration. Un import
  paraît dans la file en 71 à 110 ms (neuf mesures). Avec le Lun'Avaritia d'avant, le même import met 116,8 s.
- **À l'écran** (Chrome, même démonstration) : quatre cartes et une pile de trois disent 7 au menu, au titre, au groupe
  et au poste ; « Valider les 3 » les passe tous à 4.
- **#193** était déjà réglée depuis la 0.7.0 du core : il relit le poste dès que sa réponse rend une carte, et un test
  le tient.
- **Le banc de chaîne à blanc** tourne toujours : core et Lun'Acedia des branches, 0 $.
- **Les relectures** : rien de bloquant. Laissé tel quel : si l'écriture du signal échouait juste après celle de la
  carte, l'erreur serait trompeuse, comme pour les gestes existants.
- **« Dernière erreur » ne s'efface pas** quand tout redevient lisible : la ligne est datée, comme toute autre erreur.

## Hors périmètre

Le Journal comme vue (4b : une demande défaite, un mail rangé seul, une ligne à plusieurs cartes, une seule ligne pour
la lettre, l'importance normalisée) ; les faits de l'agenda, des tâches, de Lun'Avaritia ; les réglages et routines ; la
tenue de cinq secondes ; le dessin du Bureau et du Journal ; les droits de Natsume par sorte ; les échéances et les
alertes du point, qui se lisent à part ; une table de travail au core (non, décision 2) ; tout numéro de version.

## Risques et limites

- **Un sixième lecteur** ajouté plus tard est arrêté par la garde.
- **Une carte illisible garde un contenu peut-être ancien** au Bureau, et une carte jamais lue n'y paraît pas : seule la
  fiche du poste le dit.
- **Un 404 hors contrat** laisse la ligne du Journal « À trancher » tant que le poste répond ainsi. Aucun compteur n'en
  dépend plus. Cas peu probable : les deux postes rendent le corps du contrat.
- **Le délai d'un tri long** : un signal par passe, donc la première carte attend la fin de la passe.
- **Les nombres du Bureau montent** : les compteurs et la lettre ne se comparent plus à ceux d'avant la fusion.
- **Une lettre déjà écrite** garde son ancien nombre, même relancée.

## Non vérifié

- Le délai réel signal, relecture, écran sur l'instance ; la preuve en local est celle d'un faux poste.
- Qu'aucun autre appelant que le fil de conversation ne délègue à un poste : une délégation d'une routine ne relirait
  pas le poste après la réponse.
- La ligne « N cartes illisibles » à l'écran : tenue par des tests, pas regardée.
- L'ordre des cartes dans la situation de Natsume (par heure chez chaque poste) : effet sur ses phrases non mesuré.
- Que l'étiquette « Tranchée » du fil, avant l'arrivée de la carte, soit gardée par le test de lecture récente (l'écran
  expose cette lecture ; son usage par la carte réduite n'a pas été lu).
- Les chemins de route absente des postes (la liste des chemins serveur servie en texte) : relevé, non lu.

## La contestation (16/12)

Neuf objections, dont deux dites bloquantes. Relues dans le code par Claude.

| Objection | Réponse |
|---|---|
| Une seule carte, illisible : la lecture échoue encore | Intégrée : la lecture n'échoue plus, une carte connue est gardée |
| Le total du Bureau compte aussi les échéances | Intégrée : le critère porte sur les cartes, c'est écrit, et testé avec une échéance et une urgence |
| Une carte illisible passerait pour « tranchée » aux notifications | Intégrée par la même règle |
| Une carte sans identifiant | Intégrée au test et au compte |
| La carte d'une ligne du Journal disparaîtrait pendant un geste | Intégrée : ces lectures ne changent pas |
| Le test d'égalité doit relier ses postes | Intégrée |
| La borne du 404 n'est demandée par personne | Intégrée : retirée |
| Un tour d'agent en erreur doit signaler sa carte | Intégrée |
| La garde autorise un fichier entier, pas un usage | Assumée : la liste est courte, chaque fichier a sa raison |

Trouvé par Claude en relisant : l'état de santé du core n'est montré sur aucun écran, et le premier appareil ne doit pas
passer par la fonction.
