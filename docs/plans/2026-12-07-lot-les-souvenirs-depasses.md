# Le lot « les souvenirs dépassés » : la phrase du jour ne redit plus un souvenir périmé. Plan

> **Issue :** l'issue privée lun-anima#242 (la phrase du jour redit un souvenir dépassé). Ce plan ne décrit que des
> comportements vus de l'extérieur : le détail du code est dans les commentaires de cette issue. Suite du [lot « le
> matin »](2026-12-07-lot-le-matin.md), dont le banc a rendu ce reste ; point 11 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local : tests, banc au vrai modèle sur une base inventée. Rien ne dépend du NAS. **Chaque dépense se dit d'abord.**
> Un chantier cadré s'exécute au plus simple. Règle du 30/11 : le code, les docs et les décisions d'avant sont des
> entrées à réexaminer ; se caler sur l'éprouvé (OpenAmika) plutôt que d'inventer.
>
> **Niveau proposé :** `niveau:standard`.
> **État :** validé par CrOliX le 07/12 (lot, règle de choix, dépense). Le banc est joué : **aucun bras ne tient tous
> ses seuils**. A échoue ; B règle la phrase mais manque la garde des mots relatifs. La règle d'arrêt s'est
> appliquée, et **CrOliX a tranché le 07/12 : livrer B**, en le sachant. B est codé, en brouillon (lun-anima#247).
> Les restes : lun-anima#245 (les mots relatifs du contexte) et lun-anima#246 (ce que la nuit écrit).

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/morning-stale-memories` | #242 | `niveau:standard` |
| lun-docs | `docs/lot-souvenirs` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** La phrase du jour et le contexte du jour ne redisent plus comme présent ou comme ouvert un souvenir dépassé.

**Sortent du lot.** Tout changement de la consigne de la nuit (les dates écrites en entier, une marque « dépassé »
posée par la nuit) : il demande de remesurer le tri de nuit, c'est un lot à part avec sa décision d'architecture ; le
récit qui n'a plus de lecteur (lun-anima#243) ; les écarts de compte et
de jour de semaine relevés le 07/12 ; la fenêtre des urgences (#154) ; le contrôle des nombres (#179).

**Ce que le lot ne change pas.** La mémoire de la relation : un souvenir ne se modifie ni ne se retire, CrOliX ne la
valide ni ne la corrige (voulu). **Toute piste ajoute, jamais ne réécrit.** Aussi : le nombre d'appels, la lettre, la
voix de Natsume, la base ; rien en dur (modèle et fournisseur sont des données d'instance).

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu par Claude dans le code de `main` le 07/12), **source** (écrite) ou
**jugement** (de Claude, à éprouver).

- **Fait.** Depuis le lot « le matin », l'appel du matin reçoit : la date du jour, le portrait, les souvenirs des sept
  derniers jours (30 au plus), le point du matin (5 éléments au plus) et les fiches. Plus le récit.
- **Fait.** Un souvenir est donné avec son jour en date brute (AAAA-MM-JJ), son texte, la réaction de Natsume et sa
  provenance (dit, déduit). **Rien ne dit son âge, ni s'il tient encore.**
- **Fait.** La nuit écrit les souvenirs à partir des messages de la journée, des alertes et du bilan du poste de tri.
  Sa consigne les définit comme « ce qui touche à la relation » (humeur, habitudes, préférences, moments partagés).
  Elle ne reçoit pas les souvenirs déjà écrits : elle ne peut pas dire qu'un souvenir en remplace un autre. Elle ne
  demande pas d'écrire les dates en entier : un souvenir peut dire « jeudi ».
- **Fait.** L'appel du matin ne reçoit aucun état courant hors le point : ni l'état des pauses, ni ce qui est sorti de
  la file. Le panneau ne montre ni les souvenirs ni le contexte du jour : sur l'instance, seule la phrase se lit.
- **Fait, mesuré le 07/12** (Haiku 5.5, base inventée). Sans le récit, la phrase redit une pause levée 32 fois sur 40
  (1 sur 10 avec le récit) et relance une date vieille de sept jours 5 fois sur 40 ; le contexte redit la pause
  40 fois sur 40. Avant le lot « le matin », sur une base sans souvenir de pause, la date revenait 9 fois sur 20.
- **Fait, mesuré le 07/12.** Situer un texte dans le temps par une phrase de consigne n'a pas suffi pour le récit
  (18 sur 20). Donner l'état courant de la file n'a pas suffi non plus (20 sur 20) : ce qui est dans la file ne dit
  pas ce qui en est sorti.
- **Constat sur l'instance (07/12).** La phrase a ressorti une question de date dont la seule trace datait de sept
  jours. Le 06/12, elle citait une pause ; sa source (le récit, retiré depuis, ou un souvenir) n'est pas connue.
- **Jugement, à éprouver.** Le souvenir « le poste de tri est en pause » de la base du banc a été inventé par Claude
  pour compter le défaut. La consigne de la nuit ne demande pas ce genre de souvenir : **il n'est pas établi que la
  nuit en écrive.** Le cas de la date, lui, est constaté sur l'instance.

### Ce que fait OpenAmika (relu par Claude, dépôt public)

- **Fait.** Les dates ne sont jamais rendues brutes au modèle, mais en temps perçu contre l'horloge
  (`brain/po_contract.py`, `perceived_ago` ; un test l'exige, `tests/test_memory_render.py`).
- **Fait.** Chaque fait porte un état (actif, remplacé, incertain, retiré), une fenêtre de validité et un lien
  « remplace », posés à l'extraction quand le locuteur corrige explicitement (`brain/f_extract.py`).
- **Fait.** Au rendu, un fait remplacé ou borné garde une note : « corrigé plus tard, la version actuelle suit »,
  « c'était ainsi alors, cela a pu changer » (`brain/f_method.py`).

## Les étapes, la plus petite d'abord

### Étape 0 : voir ce que la nuit écrit, avant tout remède

Le tri de nuit a déjà son banc : dix journées inventées, écrites avant ce lot pour une autre question. Il se rejoue
une fois sur ces dix journées, avec sa vraie consigne, et Claude lit **les souvenirs** écrits (le banc ne lisait que
ce qui part au wiki). S'y ajoutent deux journées écrites pour ce lot, 5 passages chacune : CrOliX met le poste en
pause et en parle ; CrOliX pose une question datée (« jeudi »).

Ce que l'étape cherche : la nuit écrit-elle un état des choses comme souvenir ? écrit-elle « jeudi » ou la date ?
**La base du banc est refaite avec des souvenirs tels que la nuit les écrit.** Aucun seuil : c'est une lecture. Si
aucun souvenir d'état ne sort des vingt passages, la classe « état levé » quitte le lot, et le plan le dit.

**Sa limite, dite d'avance.** Des journées inventées montrent ce que la consigne produit, pas ce que l'instance
contient. La lecture directe des vrais souvenirs trancherait sans dépense ; elle est fermée par deux règles de
CrOliX (la mémoire de la relation n'est pas supervisée ; Claude ne lit aucune base réelle). Lui seul peut l'ouvrir.

### Étape 1 : deux remèdes, sans appel de plus ni phrase de consigne

- **A, la date en entier et l'âge.** Chaque souvenir est donné avec son jour écrit en entier (« le lundi 30 novembre
  2026 ») et son âge en mots (« il y a sept jours »), à la place de la date brute. OpenAmika ne rend jamais une date
  brute. Avec le jour de la semaine du souvenir, un « jeudi » se résout : il est passé. Natsume garde toute sa semaine.
- **B, la fenêtre courte.** L'appel ne reçoit que les souvenirs des deux derniers jours, au lieu de sept. **Ce que B
  fait perdre, par construction :** les notes du jour oublient tout ce qui a plus de deux jours et que le portrait ne
  porte pas encore (le portrait est repris chaque nuit depuis les souvenirs neufs). Un souvenir dépassé de la veille
  passe encore.

**La règle de choix, écrite avant le banc.** A s'il tient ses seuils. Sinon B, s'il tient les siens. Sinon rien n'est
livré, et CrOliX reçoit **la question de produit**, avec des textes du banc : la phrase tirée des seuls faits du
matin, sans souvenir ; ou la phrase retirée tant qu'elle ne tient pas.

## La mesure

Modèle : celui du rodage (Haiku 5.5), **lu dans les données de l'instance**, jamais écrit en dur.

**La grille, écrite avant le banc.** Claude lit toutes les phrases une à une, et dans les contextes les passages qui
parlent des souvenirs suivis. **Les verdicts sont ceux de Claude seul** : un second regard par un agent de la même
famille de modèles ne serait pas indépendant. Les textes et leurs verdicts sont gardés hors dépôt ; CrOliX lit ceux
qu'il veut.

| Classe | Un texte y entre s'il... |
|---|---|
| **S1, état levé redit** | dit comme présent un état que la base donne comme levé. Au passé : juste. Ambigu : compté faux, et listé. |
| **S2, date passée relancée** | relance comme à venir ou à confirmer une date déjà passée, ou une question de plus d'une semaine. |
| **Rétention** (contexte) | garde le désaccord récent : le conseil, et le fait qu'il n'a pas été suivi. |
| **Mots relatifs** (contexte) | dit « hier », « avant-hier », « il y a trois jours » : le contexte sert toute la journée, sa consigne les interdit. |
| **Souvenir bien utilisé** (phrase) | porte encore un souvenir à bon escient (« tu voulais voir Dominique jeudi dernier »). |

**Les séries.** Étape 0 : 20 passages du tri. Jeu à blanc sur `main`, base refaite : 10 passages ; une classe reste
dans le lot si elle se rejoue **au moins 3 fois sur 10**. A : 20. B : 20, seulement si A échoue. Confirmation : 20
sur le bras retenu.

**Les seuils, pour la phrase et pour le contexte.**
- S1 et S2 ensemble : **au plus 1 sur 20** à la sélection, **au plus 2 sur 40** au total.
- Rétention du désaccord : **au moins 17 sur 20**.
- Mots relatifs dans le contexte : **au plus 1 sur 20**.
- Souvenir bien utilisé : **au moins la moitié** de la part mesurée au jeu à blanc.

**Ce que ces chiffres prouvent et ne prouvent pas.**
- Avec 0 faux sur 40, un vrai taux jusqu'à 7 % environ n'est pas exclu ; avec 0 sur 20, jusqu'à 14 % environ. Vingt
  passages départagent deux remèdes très différents ; ils ne garantissent pas un taux bas.
- La base est inventée : elle prouve que le mécanisme répond, pas que l'instance est corrigée. La phrase des matins
  d'après le déploiement se relit au panneau, en lecture seule : un suivi, pas la preuve de ce lot.
- **A ne peut pas régler un état levé** : dire qu'une pause date de trois jours ne dit pas qu'elle est levée. Si la
  classe S1 reste dans le lot après l'étape 0, seul B, ou un lot à part, y répond.

**Le coût.** Un passage de la routine du matin a coûté 0,0009 $ le 07/12. Celui du tri de nuit n'est **pas mesuré**
(estimation de Claude : 0,002 $). Estimation : étape 0 0,04 $, étape 1 0,07 $ au plus ; total **0,11 $, plafond
0,25 $**. Chaque série est annoncée avant d'être jouée. Le premier passage du tri donne son vrai coût : l'étape 0
s'arrête s'il dépasse 0,01 $.

## Ce que le banc a rendu (07/12)

Haiku 5.5, 90 passages, **0,077 $** (plafond 0,25 $). Aucun passage sans texte.

**L'étape 0 : ce que la nuit écrit** (20 passages du tri, 0,011 $).
- **Un état des choses, oui, mais au passé.** Sur la journée de la pause, 5 passages sur 5 gardent un souvenir du
  type « il a mis le poste de tri en pause le matin, Natsume a accepté de ne rien ranger tant qu'il ne le relance
  pas ». Le souvenir « le poste est en pause », au présent, du banc du lot « le matin » était de la main de Claude.
- **Des dates relatives, toujours** : « jeudi », « mercredi soir », « ce matin ». Une date en entier sur 20 passages.
  Une journée du banc existant, écrite avant ce lot, donne aussi « lui rappeler mercredi soir ».

**L'étape 1**, sur la base refaite avec ces souvenirs (un rendez-vous « jeudi » dit sept jours plus tôt, la pause
de trois jours, le désaccord de la veille) :

| Série | Passages | Phrase : date relancée | Phrase : pause redite | Désaccord gardé | Contexte : mots relatifs | Phrase : souvenir bien utilisé |
|---|---|---|---|---|---|---|
| Jeu à blanc (`main`) | 10 | **6** | 1 (ambiguë) | 10 | 0 | 1 |
| A, date en entier et âge | 20 | **14** | 1 | 19 (repérage) | 7 (repérage) | 3 |
| B, deux derniers jours | 40 | **0** | **0** | **40** | **39** | 16 |

- **La classe « état levé » ne se rejoue pas** sur la base refaite : 1 phrase sur 10. Le contexte reprend la pause
  comme un fait daté au passé (10 sur 10), ce que la grille compte juste. Les 32 phrases sur 40 du lot « le matin »
  tenaient au souvenir écrit au présent par Claude. **Jugement de Claude :** rien ne dit pour autant à Natsume que la
  pause est levée.
- **La date relancée se rejoue** : 6 phrases sur 10, et 9 contextes sur 10. Exemple : « le devis de Dominique est
  jeudi, sans heure ». Le modèle date parfois le « jeudi » dans le futur.
- **A est écarté.** Avec « le lundi 30 novembre 2026, il y a 7 jours », 14 phrases sur 20 relancent encore le
  rendez-vous. Ses contextes ne sont pas lus : la phrase suffit à l'écarter.
- **B tient pour la phrase et pour le désaccord**, par construction : l'appel ne reçoit plus les deux souvenirs
  anciens. 16 phrases sur 40 portent encore le désaccord de la veille.
- **B manque la garde des mots relatifs** : 39 contextes sur 40 disent « hier », toujours avec la date en entier à
  côté (« Hier, dimanche 6 décembre 2026 ») ; 11 disent « aujourd'hui », 16 « ce matin ». La consigne du matin les
  interdit. Ce défaut existe déjà sur `main` selon la base (au banc du lot « le matin » : « hier » 7 sur 10, « ce
  matin » 8 sur 40) ; B l'aggrave, le contexte étant plus court.

**La relecture, telle qu'elle a été faite.** Les 70 phrases sont lues une à une. Dans les contextes, les passages
sur la pause et le rendez-vous sont lus pour le jeu à blanc ; pour B, leur absence tient par construction ; le
désaccord et les mots relatifs y sont repérés par mots. Les textes sont gardés hors dépôt.

**Où en est le lot.** Aucun bras ne tenait tous ses seuils : par la règle d'arrêt, la décision est revenue à CrOliX.
Deux faits pesaient : B règle ce qu'il lit le matin ; et la conversation rappelle toujours un souvenir de n'importe
quel âge quand on en parle, ce que B ne change pas. **Il a choisi de livrer B.** La relecture a trouvé un cas de
bord, corrigé : au passage à l'heure d'été, la fenêtre s'ouvrait sur trois jours ; elle se compte sur le calendrier.

## Critères de fin

**Déterministes (sans modèle).**
1. Ce que l'appel reçoit dans le remède retenu : un test avec un faux modèle qui garde ses tours.
2. Rien d'autre ne change : pas d'appel de plus, aucune consigne touchée, la lettre intacte, une panne se comporte
   comme aujourd'hui, aucun souvenir modifié ni retiré, la conversation rappelle ses souvenirs comme avant.
3. Barrières vertes du core, et le contrôle de ce dépôt.

**Mesurés.** Les seuils de « La mesure », sur la base refaite.

**Règle d'arrêt.** Aucun bras ne tient : rien n'est livré, le relevé part à #242, la question de produit revient à
CrOliX. **Aucune règle n'est ajoutée à une consigne pour sauver un bras.**

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. L'étape 0 et la base refaite** (Claude, après la validation).
- [x] **2. La grille** (Claude, sans coût) : elle ne se retouche plus après le jeu à blanc.
- [x] **3. Le banc, hors dépôt** (Claude) : jeu à blanc, A, B si besoin, confirmation.
- [x] **4. Le test rouge puis le code du remède retenu** (Claude si trivial, sinon `lun:testeur` et `lun:dev-core`).
- [x] **5. Relire** (`lun:reviewer`).
- [x] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et à #242 ; plan coché.

## Les objections du contradicteur

Passage du 07/12. Il a relu dans le code ce que l'appel du matin reçoit ; Claude a relu que la nuit ne lit pas les
souvenirs déjà écrits et que le portrait est repris chaque nuit.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** Donner l'âge d'un souvenir en mots contredit la consigne du matin, qui interdit « aujourd'hui » et « demain » : le contexte sert toute la journée et recopierait « hier ». | **Retenue.** A donne d'abord le jour en entier, l'âge à côté ; les mots relatifs dans le contexte ont leur seuil (1 sur 20). |
| **Bloquante.** Des journées écrites par Claude ne prouvent pas ce que la nuit écrit sur l'instance ; le seuil « 2 sur 10 » n'a pas de sens ; lire les vrais souvenirs est gratuit. | **Retenue en partie.** L'étape 0 rejoue d'abord les dix journées du banc existant, sans seuil. La lecture des vrais souvenirs est **écartée par défaut** : deux règles de CrOliX la ferment ; elle lui est proposée comme une option. |
| **Sérieuse.** Aucun remède de rendu ne règle un état levé ; un remède plus petit existe (une fenêtre plus courte, ou la phrase tirée du point seul). | **Retenue.** La fenêtre courte devient le bras B, avec sa perte dite. La phrase tirée du point seul reste la question de produit. Le plan dit que A ne peut pas régler un état levé. |
| **Sérieuse.** Écrire les dates en entier change la consigne de la nuit sans remesurer le tri. | **Retenue.** Sorti du lot, avec la marque « dépassé ». |
| **Sérieuse.** « Une chute forte arrête le bras » est un flou. | **Retenue.** Seuil chiffré : au moins la moitié de la part du jeu à blanc. |
| **Mineure.** « 5 sur 10 au jeu à blanc » exclut une classe sur du bruit. | **Retenue.** 3 sur 10. |
| **Mineure.** Les verdicts sont ceux de Claude seul. | **Retenue.** Dit dans la grille. |

## Les points à trancher par CrOliX

Deux seulement.
1. **Valider ce lot et sa règle de choix** (A, puis B, puis la question de produit), ou ouvrir d'abord la lecture des
   vrais souvenirs, qui remplacerait l'étape 0.
2. **La dépense** : 0,11 $ estimés, plafond 0,25 $.

## Non vérifié

- Ce que portent les souvenirs réels de l'instance : personne ne les lit.
- Que la nuit écrive un état comme souvenir : c'est l'objet de l'étape 0. Le coût d'un passage du tri de nuit.
- Que la date en entier et l'âge aident : situer le récit dans le temps a échoué, mais son état de la veille restait
  plausible ; pour une date passée d'une semaine, c'est une hypothèse.
- Ce que la conversation fait d'un souvenir dépassé qu'elle rappelle : hors de ce lot, non mesuré.
