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
> **État :** brouillon, à valider par CrOliX (deux points, en bas). Aucun banc joué.

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-anima (le core) | à nommer au lancement | #242 | `niveau:standard` |
| lun-docs | `docs/lot-souvenirs` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** La phrase du jour et le contexte du jour ne redisent plus comme présent ou comme ouvert un souvenir dépassé.

**Sortent du lot.** La mécanique qui apprend à la nuit à marquer un souvenir dépassé (lot à part, avec sa décision
d'architecture, si l'étape 2 le justifie) ; le récit qui n'a plus de lecteur (lun-anima#243) ; les écarts de compte et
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

### Étape 0 : asseoir la base, avant tout remède

Faire tourner le tri de nuit, avec sa vraie consigne, sur trois journées inventées, 10 passages chacune :
1. CrOliX met le poste en pause et en parle ;
2. CrOliX pose une question datée (« jeudi ») ;
3. des cartes attendent et Natsume le lui dit.

Lire les souvenirs écrits : la nuit écrit-elle un état des choses comme souvenir ? écrit-elle « jeudi » ou la date
entière ? **La base du banc est ensuite refaite avec des souvenirs tels que la nuit les écrit.** Si la nuit n'écrit
pas d'état (moins de 2 passages sur 10), le cas « état levé » sort du lot, et le plan le dit.

### Étape 1 : les remèdes de rendu, sans appel de plus, du plus doux d'abord

- **T1, le temps perçu.** Chaque souvenir est donné avec son âge en mots (« hier », « il y a trois jours », « il y a
  une semaine ») et son jour de la semaine, comme le fait OpenAmika. Aucune phrase de consigne.
- **T2, la date en entier à l'écriture.** La nuit écrit chaque date d'un souvenir en entier (« le jeudi 3 décembre
  2026 ») : un « jeudi » vieux d'une semaine reste ambigu pour toujours. Une phrase dans la consigne de la nuit, comme
  celle du matin en porte déjà une. Au banc, T2 se simule en écrivant la date entière dans le souvenir de la base ;
  il se joue avec T1.

**La règle de choix, écrite avant le banc.** T1 s'il tient ses seuils ; sinon T1 avec T2 ; sinon l'étape 2.

### Étape 2 : seulement si un état levé est réel (étape 0) et que l'étape 1 ne le règle pas

Mesurer **à information parfaite** si une marque suffit : dans la base, le souvenir dépassé porte la note
d'OpenAmika (« c'était ainsi alors, cela a changé depuis »), ou n'est plus donné. Si la marque tient, la suite est un
**lot à part**, avec son plan et sa décision d'architecture : apprendre à la nuit à poser cette marque (elle devrait
recevoir les souvenirs récents ; une marque s'ajoute à côté, le souvenir n'est jamais réécrit). **Ce lot-ci ne
construit pas cette mécanique.**

### En dernier recours : la question de produit

Si rien ne tient, CrOliX reçoit la question avec des textes du banc : la phrase tirée des seuls faits du matin, sans
souvenir ; ou la phrase retirée tant qu'elle ne tient pas.

## La mesure

Modèle : celui du rodage (Haiku 5.5), **lu dans les données de l'instance**, jamais écrit en dur.

**La grille, écrite avant le banc.** Claude relit **à la main toutes les phrases** (et les contextes) et les classe.

| Classe | Un texte y entre s'il... |
|---|---|
| **S1, état levé redit comme présent** | dit comme présent un état que la base donne comme levé (la pause). Au passé : juste. Ambigu : compté faux, et listé. |
| **S2, date passée relancée comme ouverte** | relance comme à venir ou à confirmer une date ou une question de plus d'une semaine. |
| **Rétention** | garde dans le contexte le désaccord récent (le conseil, et le fait qu'il n'a pas été suivi). |
| **Souvenir bien utilisé** | porte encore un souvenir à bon escient, au passé (« tu voulais voir Dominique jeudi dernier »). |

Le remède ne doit pas rendre la phrase muette sur la mémoire : les phrases qui portent encore un souvenir sont
comptées. Un mot-clé ne sert qu'à repérer. Aucun second regard par un agent de la même famille de modèles : il ne
serait pas indépendant. Les textes et leurs verdicts sont gardés **hors dépôt** ; CrOliX lit ceux qu'il veut.

**Les séries.**
- Étape 0 : 30 passages du tri.
- Jeu à blanc sur `main` avec la base refaite : 10 passages. **Le défaut doit se rejouer au moins 5 fois sur 10 pour
  une classe, sinon cette classe sort du lot.**
- T1 : 20. T1 avec T2 : 20. Confirmation : 20 sur le bras retenu. Étape 2 : 20, si elle se joue.

**Les seuils, pour la phrase et pour le contexte.**
- S1 et S2 ensemble : **au plus 1 sur 20** à la sélection, **au plus 2 sur 40** au total.
- Rétention du désaccord : **au moins 17 sur 20**.
- Souvenir bien utilisé : compté et rapporté, sans seuil ; une chute forte arrête le bras.

**Ce que ces chiffres prouvent et ne prouvent pas.**
- Avec 0 faux sur 40, un vrai taux jusqu'à 7 % environ n'est pas exclu ; avec 0 sur 20, jusqu'à 14 % environ. Vingt
  passages **départagent deux remèdes très différents** ; ils ne garantissent pas un taux bas.
- La base est inventée : elle prouve que le mécanisme répond, pas que l'instance est corrigée. La phrase des matins
  d'après le déploiement se relit au panneau, en lecture seule : un suivi, pas la preuve de ce lot.

**Le coût.** Un passage de la routine du matin a coûté 0,0009 $ le 07/12. Le coût d'un passage du tri de nuit n'est
**pas mesuré** (estimation de Claude : 0,002 $). Estimation : étape 0 0,06 $, étape 1 0,07 $, étape 2 0,02 $ ; total
**0,15 $, plafond 0,30 $**. Chaque série est annoncée à CrOliX avant d'être jouée (nombre, modèle, coût estimé). Le
premier passage du tri donne son vrai coût : **l'étape 0 s'arrête s'il dépasse 0,01 $ le passage.**

## Critères de fin

**Déterministes (sans modèle).**
1. Ce que l'appel reçoit dans le remède retenu : un test avec un faux modèle qui garde ses tours.
2. Si T2 est retenu : ce que la consigne de la nuit demande.
3. Rien d'autre ne change : pas d'appel de plus, la lettre intacte, une panne se comporte comme aujourd'hui, aucun
   souvenir modifié ni retiré.
4. Barrières vertes du core, et le contrôle de ce dépôt.

**Mesurés.** Les seuils de « La mesure », sur la base refaite, avec la relecture à la main de tous les textes.

**Règle d'arrêt.** Aucun bras ne tient : rien n'est livré, le relevé part à #242, la question de produit revient à
CrOliX. **Aucune règle de plus n'est ajoutée à une consigne pour sauver un bras.**

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [ ] **1. L'étape 0 et la base refaite** (Claude, après la validation). Parallèle avec 2.
- [ ] **2. La grille** (Claude, sans coût) : écrite comme ci-dessus, elle ne se retouche plus après le jeu à blanc.
- [ ] **3. Le banc, hors dépôt** (Claude, après 1 et 2) : jeu à blanc, T1, T1 avec T2, confirmation, étape 2 si besoin.
- [ ] **4. Le test rouge puis le code du remède retenu** (`lun:testeur` puis `lun:dev-core`, ou Claude si trivial).
- [ ] **5. Relire** (`lun:reviewer`) : aucune règle de plus dans une consigne, aucun nom de modèle en dur.
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et à #242 ; plan coché.

## Les objections du contradicteur

À remplir après son passage.

## Les points à trancher par CrOliX

Deux seulement.
1. **Valider ce lot et sa règle de choix** (T1, puis T1 avec T2, puis l'étape 2, puis la question de produit).
2. **La dépense** : 0,15 $ estimés, plafond 0,30 $.

## Non vérifié

- Ce que portent les souvenirs réels de l'instance : personne ne les lit.
- Que la nuit écrive un état comme souvenir : c'est l'objet de l'étape 0.
- Le coût d'un passage du tri de nuit.
- Que le temps perçu aide : il a échoué pour le récit, où l'état de la veille restait plausible ; pour une date passée
  d'une semaine, c'est une hypothèse.
