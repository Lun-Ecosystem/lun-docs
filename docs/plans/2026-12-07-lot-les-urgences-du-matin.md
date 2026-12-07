# Le lot « les urgences du matin » : une urgence non vue ne disparaît plus à 5 h. Plan

> **Issue :** l'issue privée lun-anima#154 (une urgence non vue d'avant 5 h disparaît du matin). Ce plan ne décrit que
> des comportements vus de l'extérieur. Point 12 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local. Rien ne dépend du NAS. Un chantier cadré s'exécute au plus simple.
>
> **Niveau :** `niveau:standard` (déjà posé sur l'issue).
> **État :** réduit après le passage du contradicteur (voir « Les objections »), puis **validé par CrOliX le 07/12 :
> il choisit B, la veille comprise**. Codé et prouvé en local le 07/12 : la PR privée lun-anima#249 attend en
> brouillon, sans version. Aucun appel au modèle, aucune dépense.

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/unseen-urgencies-past-five` | #154 | `niveau:standard` |
| lun-docs | `docs/lot-lettre-suite` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Le matin, une urgence que CrOliX n'a pas vue est encore devant lui, il peut encore la marquer vue, et la
lettre ne dit plus à la fois « une urgence cette nuit » et « aucune en attente d'être vue ».

**Sortent du lot.** Le contrôle des nombres de la lettre (lun-anima#179) : voir « Les objections ». L'heure fixe de
22 h de la lettre et son rapport à la plage de nuit, qui est un réglage. Les mots relatifs du contexte du jour (#245).

## Ce que le code fait aujourd'hui

Chaque constat est un **fait**, relu par Claude dans le code de `main` le 07/12.

- Le Bureau, sa pastille, le rituel du matin, la conversation et le geste « vu » lisent **la même liste** : les
  urgences non vues de la journée de Natsume, de 5 h à 5 h. La porte d'attention et les notifications du téléphone
  ne la lisent pas.
- La lettre donne deux faits : les urgences reçues « depuis 22 h hier », vues ou non ; et les urgences « pas encore
  vues », lues dans cette liste.
- **Conséquence, pour une urgence arrivée à 02:00 et non vue.** À 07:30 la lettre dit « Urgences depuis 22 h hier :
  1 » et « Aucune urgence en attente d'être vue ». Le Bureau ne la montre pas, le rituel ne la compte pas. **Elle ne
  peut plus être marquée vue** : le geste la cherche dans la liste, où elle n'est plus. Elle ne reste qu'au Journal,
  et sur le téléphone en notification sans son.
- Le rituel ne **nomme** que ce qui est arrivé depuis la dernière chose dite à CrOliX ou vue par lui sur un autre
  appareil ; le reste est compté (« déjà là »). Une urgence écrite au fil pendant la plage de nuit ne compte pas
  comme dite. La lettre n'est pas un message du fil.
- Un rappel d'agenda est dans la même liste, avec sa règle : il sort quand son rendez-vous commence ; un rappel de
  tâche, sans heure, reste jusqu'à la fin de la journée, à 5 h.

## La décision de CrOliX : quelle fenêtre pour les urgences non vues

Ce qu'il a devant lui à 8 h sur le Bureau, selon le choix :

| Une urgence non vue, arrivée... | A, garder 5 h à 5 h | B, la veille comprise | C, jusqu'à ce qu'elle soit vue |
|---|---|---|---|
| cette nuit à 02:00 | absente | montrée | montrée |
| hier soir à 22:30 | absente | montrée | montrée |
| hier à 10:00, jamais vue | absente | montrée, jusqu'à 5 h demain | montrée |
| il y a trois jours | absente | absente | montrée |

- **A** ne change rien : la contradiction de la lettre reste, et l'urgence de la nuit ne peut pas être marquée vue.
- **B (recommandé).** La liste lit la journée de Natsume en cours **et la précédente**. Elle couvre la nuit quel que
  soit le réglage de la plage de nuit, sans heure de plus en dur. Une urgence non vue passe un matin, puis sort.
- **C** change ce qu'est le Bureau, qui n'est plus borné à la journée : une urgence jamais vue y reste pour toujours.
  **Jugement de Claude :** c'est une autre décision de produit, à ne pas prendre en passant.

**Ce que B entraîne, à savoir avant de choisir.**
- **La conversation.** Natsume reçoit la même liste : une urgence d'hier 10:00 jamais marquée vue reste dans ce
  qu'elle perçoit jusqu'à 5 h le lendemain, et elle peut en reparler. Elle en sort dès que CrOliX la marque vue.
- **Le rituel.** Il compte l'urgence de la nuit, et ne la nomme que si rien n'a été dit ni montré à CrOliX depuis
  son arrivée. S'il a ouvert son téléphone à 7 h, elle tombe dans « déjà là ». C'est la règle du rituel, inchangée.
- **La lettre.** « Urgences pas encore vues » comprend alors celles de la veille : le nombre peut dépasser celui
  des urgences « depuis 22 h hier ». Il ne peut plus lui être inférieur pour une urgence non vue.
- **Les rappels d'agenda ne suivent pas** : ils gardent la journée de 5 h à 5 h. Sinon un rappel de tâche de la
  veille reviendrait le lendemain.

## Critères de fin

1. Une urgence non vue de la journée précédente est dans la liste : montrée par le Bureau, comptée par la pastille,
   donnée au rituel et à la conversation, comptée par la lettre. Une plus ancienne n'y est pas. Une urgence vue n'y
   est pas. Les urgences de la journée en cours y sont toujours. Tests, jours de changement d'heure compris.
2. Le cas de 02:00 : la lettre ne dit plus « aucune urgence en attente d'être vue ». Un test.
3. L'urgence de la nuit peut être marquée vue après 5 h, et sort alors de la liste. Un test.
4. Un rappel d'agenda de la veille ne revient pas, qu'il ait une heure ou non. Tests.
5. Le rituel compte l'urgence de la veille sans la redire quand elle a déjà été dite. Un test.
6. Barrières vertes du core, et le contrôle de ce dépôt.

**Recette locale.** Une instance sur une base de recette, une urgence posée à 02:00, l'horloge après 5 h : le Bureau
capturé à 1440 px et à 390 px, puis le geste « vu ». Sur l'instance, plus tard et en lecture seule : le matin d'une
nuit où une urgence est arrivée.

**Règle d'arrêt.** Un critère manqué : rien n'est livré. Aucune consigne n'est touchée.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. Les tests rouges** (`lun:testeur`) : les critères 1 à 5.
- [x] **2. Le code** (Claude : la fenêtre d'une liste).
- [x] **3. Relire** (`lun:reviewer`).
- [x] **4. La recette locale** (Claude) : voir « Ce que la recette a montré ».
- [x] **5. Livrer en brouillon** (Claude) : PR liée à ce plan et à #154 ; plan coché.

## Ce que la recette a montré

Le 07/12 vers 15 h 45, sur une instance locale et une base jetable, avec quatre urgences inventées.

- La liste rend l'urgence d'hier 10:00, celle de cette nuit 02:00 et celle de ce matin 09:30. Celle d'avant-hier
  n'y est pas.
- La pastille du Bureau compte 3, à 1440 px comme à 390 px.
- Le geste « vu » sur l'urgence de 02:00 est accepté ; la liste n'en rend plus que 2, la pastille compte 2.
- Barrières du core vertes. Deux tests qui fixaient l'ancienne fenêtre sont adaptés à la décision.

**Ajouté à la relecture.** La conversation reçoit maintenant le jour d'une urgence qui n'est pas d'aujourd'hui
(« hier 10:00 ») : une heure seule se lisait comme celle du jour.

**Ce qui n'est pas fait.** L'écran du Bureau lui-même n'est pas capturé : une base vide reste sur la mise en route,
qui demande une clé de modèle. La preuve passe par ce que le Bureau lit et par sa pastille. Une seconde liste
d'urgences, que rien ne lit, garde l'ancienne fenêtre : l'issue privée lun-anima#248.

## Les objections du contradicteur

Passage du 07/12. Claude a relu dans le code chaque objection retenue.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** Le contrôle des nombres par champ ne règle pas le cas qu'il cite : la borne « 22 h » est dans le bloc de faits du champ même, et la ligne de date reste permise partout. | **Retenue.** #179 sort du lot : le gain réel (refuser un nombre d'un autre bloc) ne vaut pas sa mesure au modèle. Le constat part à l'issue. Le lot n'a plus aucune dépense. |
| **Bloquante.** Le rituel ne nommera pas forcément l'urgence de 02:00 : il ne nomme que ce qui est neuf depuis la dernière chose dite ou vue. | **Retenue.** Le plan dit la règle du rituel telle qu'elle est ; le critère 5 est réécrit et n'est plus « non vérifié ». |
| **Sérieuse.** B change ce que la conversation reçoit, et le plan ne le posait pas à CrOliX. | **Retenue.** Dit dans « Ce que B entraîne ». |
| **Sérieuse.** Passé 5 h, l'urgence de la nuit ne peut plus être marquée vue : B le corrige, et le plan ne le disait pas. | **Retenue.** Dans le but, et critère 3. |
| **Sérieuse.** Reculer le début de la fenêtre sans garder sa fin retirerait la journée en cours. | **Retenue.** Critère 1 : les urgences de la journée en cours y sont toujours. |
| **Sérieuse.** Un rappel d'agenda de la veille reviendrait. | **Retenue.** Les rappels gardent leur journée ; critère 4. |
| **Sérieuse.** Aligner la seule lettre serait plus étroit. | **Écartée.** La lettre dirait une urgence « pas encore vue » que le Bureau ne montre pas et qu'aucun geste ne peut marquer vue. |
| **Mineure.** « Urgences pas encore vues » n'a pas de fenêtre nommée : le modèle peut les dire « de cette nuit ». | **Notée, non traitée** : la lettre ne change pas de texte dans ce lot. À relire sur l'instance. |

## Le point à trancher par CrOliX

Un seul : **la fenêtre des urgences non vues** (A, B ou C). Choisir B vaut validation du lot.
**Tranché le 07/12 : B, la veille comprise.**

## Non vérifié

- Ce que la lettre du modèle écrit quand « pas encore vues » dépasse « depuis 22 h hier ».
- L'effet sur l'instance : aucune urgence de nuit n'y est relue par Claude.
