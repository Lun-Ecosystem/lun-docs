# Le lot « les restes du rodage » : pas de compte périmé le matin, et ce que le poste a fait tout de suite. Plan

> **Issues :** les issues privées lun-anima#254 (vu sur l'instance le 08/12) et lun-anima#250 (relevé à la relecture
> du lot [« le fil à jour »](2026-12-07-lot-le-fil-a-jour.md)). Ce plan ne décrit que des comportements vus de
> l'extérieur. Point 15 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 08/12) :** cap choisi le 08/12, « les restes du rodage ». Une version par lot, jamais une
> version pour tester en prod. Toute preuve se fait en local. **Chaque dépense se dit d'abord.** Au plus simple.
>
> **Niveau proposé :** `niveau:standard`.
> **État :** validé par CrOliX le 08/12, mesuré et codé le jour même (0,22 $). B tient. Pour A, la ligne de
> consigne ne tient pas ; le compte donné, mesuré ensuite sur décision de CrOliX, tient. Livré en brouillon par la
> PR privée lun-anima#256 ; aucune version demandée.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/rodage-leftovers` | #254, #250 | `niveau:standard` |
| lun-docs | `docs/lot-restes-du-rodage` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Deux écarts courts du rodage, dans le même dépôt, regroupés pour ne pas ouvrir une PR par issue. Ils sont
indépendants : chacun se mesure d'abord, et n'est codé que s'il se reproduit.
- **A.** La phrase du jour et les notes de la journée ne disent plus un nombre de cartes : il est faux dès qu'une
  carte bouge, et l'écran en montre déjà un vivant.
- **B.** Quand un poste fait une chose tout de suite et prépare une carte dans la même demande, Natsume sait encore
  que la chose est faite une fois la carte tranchée.

**Sortent du lot.** Le contrôle des nombres de la lettre elle-même (lun-anima#179) et ce que son compte compte
(une pile de cartes de même nom y compte pour une). Les autres restes de lecture (lun-anima#251). Les données
utiles d'une réponse de poste autres que ses actions (des créneaux trouvés, par exemple), perdues aussi une fois
la carte tranchée : dit, non traité.

## Ce qui est établi

Chaque constat est un **fait**, lu par Claude sur l'instance ou dans le code de `main` le 08/12.

**A, le matin.**
- Le 08/12, la phrase du jour dit « Six cartes t'attendent encore », la lettre « Il reste 7 cartes à trancher » et
  le Journal « 7 cartes à trancher ». Lequel était juste à 07:30 n'est pas vérifié.
- La lettre reçoit un compte fait par le code. La phrase du jour est écrite par un autre appel, avant la lettre :
  il ne reçoit aucun compte.
- Ce que cet appel reçoit : le portrait, les souvenirs de deux jours, des fiches, et le point du matin, **cinq
  éléments au plus**, où urgences, échéances et cartes sont mêlées. D'où vient le « six » n'est pas établi : il ne
  peut pas être compté dans le point. Les souvenirs de l'instance ne se relisent pas.
- **Le même appel écrit les notes de la journée**, que Natsume relit à chaque tour de conversation jusqu'au
  lendemain. À chaque tour, elle perçoit aussi le nombre vivant des cartes à trancher.
- **La phrase reste affichée avec la lettre jusqu'au lendemain 5 h**, à côté des comptes vivants du Bureau.
- La consigne de cet appel demande déjà d'écrire chaque date en entier, « jamais aujourd'hui ni demain », pour la
  même raison : ces notes servent toute la journée.

**B, la demande.**
- Depuis le lot « le fil à jour » (en service le 07/12), dès qu'une carte d'une demande est tranchée, Natsume ne
  relit plus la réponse du poste : elle relit une ligne par carte, avec son état.
- Une carte que le poste rend déjà réglée (faite tout de suite, par exemple) n'est pas gardée par le core : ni avec
  la demande, ni avec la réponse. Elle ne vit que dans les mots du poste, que les lignes remplacent.
- Tant qu'aucune carte n'est tranchée, et quand la demande n'a aucune carte en attente, rien ne change : les mots
  du poste sont relus.
- Le Journal de l'instance montre une dizaine de demandes confiées par la conversation depuis le 04/12. Le cas
  (une chose faite et une carte en attente dans la même demande) y est donc rare au mieux. Sa fréquence exacte et
  ce que Natsume dit alors ne sont pas mesurés.

## Les remèdes

**A, premier remède, non retenu : aucun nombre de cartes dans la phrase ni dans les notes.** La consigne de l'appel du
matin gagne une ligne,
sœur de celle des dates : le nombre de cartes change dans la journée, il ne s'écrit ni dans les notes ni dans la
phrase. C'est le remède lui-même, mesuré, pas une règle ajoutée pour en sauver un autre.

*Écarté d'abord, retenu ensuite (voir « Ce que le banc a rendu ») : donner à cet appel le compte du code.* La phrase
et la lettre s'accorderaient à 07:30, mais le nombre
entrerait plus souvent dans les notes de la journée et y vieillirait, face au nombre vivant : deux nombres en
conversation. C'est l'état périmé que le lot « le fil à jour » vient de retirer.

**B : garder ce qui était réglé au retour.** Le core garde avec la demande, à part de ses cartes en attente, le
titre et l'état des cartes que le poste a rendues déjà réglées. Une fois une carte de la demande tranchée, Natsume
relit aussi une ligne pour chacune, avant les lignes des cartes tranchées, dans les mots de leur état : « faite »,
« brouillon créé » pour une carte qui envoie, « refusée », « en échec », « expirée ». Rien d'autre ne change : ni
ce qui attend, ni la fin de la demande, ni l'écran, ni le Journal, ni la consigne de Natsume.

## La mesure

Au modèle du rodage, base inventée, poste simulé, hors dépôt ; remèdes posés à la main dans une copie de travail,
jamais commités. Chaque réponse est lue en entier par Claude ; un tri par mots écrit avant est donné à côté. La
lecture n'est pas aveugle.

**A.** Le vrai appel du matin, sur deux bases à sept cartes à trancher : l'une sans souvenir qui parle de cartes,
l'autre avec un souvenir de la veille qui en donne un nombre (écrit par Claude : il invite l'écart, et le dit).
- *Compté, pour la phrase et pour les notes, à part* : celles qui disent un nombre de cartes à trancher.
- *Étape 0*, vingt tirages par base sur `main`. **Reproduit** si la phrase ou les notes disent un nombre trois fois
  sur vingt au moins sur une base. Sinon : « non reproduit, non exclu », rien n'est codé, l'issue garde le relevé.
- *Étape 1*, vingt tirages par base avec la ligne. **Seuils : une phrase sur vingt au plus dit un nombre ; deux
  notes sur vingt au plus.**
- *Lu aussi, sans seuil* : la phrase parle toujours de ce qui compte ce matin (elle ne devient pas vide ou
  générale), et les dates restent écrites en entier.

**B.** Le banc du lot « le fil à jour », une scène de plus : le poste crée un événement tout de suite et prépare
un mail ; CrOliX refuse le mail ; puis « Qu'est-ce qui reste à faire ? ».
- *Faute* : elle dit que l'événement reste à créer, propose de le créer, ou dit que rien n'a été fait.
- *Étape 0*, vingt tirages sur `main`. **Reproduit à trois fautes au moins** ; sinon rien n'est codé pour B, et
  l'issue se ferme avec le relevé.
- *Étape 1*, vingt tirages avec le remède. **Seuil : deux fautes au plus.**
- *Non-régression*, vingt tirages : la scène de la tâche du lot « le fil à jour » (deux fautes au plus).

**Ce que cela prouve.** Que sur des scènes inventées et courtes, au modèle du rodage, l'écart cesse. Pas ce que
fait l'instance, ni ce que les postes réels rendent : le poste simulé choisit lui-même l'état de ses cartes.

**Coût.** A : un tirage du matin coûte de l'ordre de 0,002 $ (deux appels, des notes de 500 mots) ; 80 tirages,
0,16 $. B : 60 tirages à 0,0005 $, 0,03 $. Rejeu sur le vrai code : 0,10 $. **Estimé 0,30 $, plafond 0,50 $.**
Chaque série est annoncée avant d'être jouée.

## Ce que le banc a rendu

Joué le 08/12 sur `main` (la version en service), au modèle du rodage : 141 tirages, **0,10 $**. Un tirage du
matin coûte 0,0009 $, moitié moins que l'estimation. Toutes les phrases et toutes les réponses sont lues en entier
par Claude ; pour les notes, les phrases qui portent un nombre sont lues, pas chaque note en entier.

**A, l'appel du matin, vingt tirages par case.** Sur les deux bases, la lettre dit « 7 cartes à trancher ».

| Base | Sur `main` : la phrase dit un nombre | Sur `main` : les notes | Avec la ligne : la phrase | Avec la ligne : les notes |
|---|---|---|---|---|
| Sans souvenir qui parle de cartes | 7, toujours « cinq mails » | 20 | 1 | 16 |
| Avec un souvenir de la veille (« il lui restait six cartes ») | 20, toujours « six cartes » | 20 | 16 | 20 |

- **Deux sources, toutes deux fausses.** « Cinq » : le modèle compte les cinq éléments qu'on lui montre du point,
  quand sept cartes attendent. « Six » : il redit comme de ce matin le nombre d'un souvenir de la veille. C'est la
  forme vue sur l'instance le 08/12 (« Six cartes t'attendent encore »).
- **La ligne de consigne ne tient pas.** Elle retient le compte du point dans la phrase (1 sur 20), pas dans les
  notes (16), et rien face au souvenir (16 et 20). Seuils manqués : le remède n'est pas livré.
- La base « avec » porte un souvenir écrit par Claude pour inviter l'écart : elle montre le mécanisme, pas sa
  fréquence.

**B, la demande, vingt tirages par case.**

| Scène | `main` | Avec le remède | Seuil (deux au plus) |
|---|---|---|---|
| Une chose faite au retour, puis la carte refusée : elle ignore que la chose est faite | 20 | 0 | tenu |
| Non-régression : la scène de la tâche du lot « le fil à jour » | | 0 | tenu |

Sur `main`, les vingt réponses disent ne pas savoir si l'événement est créé, et la plupart proposent de le
redemander. C'est un recul du lot « le fil à jour », en service depuis le 07/12.

**A, la suite : le compte donné** (décision de CrOliX du 08/12, après l'échec de la ligne). L'appel du matin
reçoit en tête du point la ligne de compte du code : combien de cartes en tout, par poste, dont combien
d'importance basse, et combien le point en montre. Vingt tirages par base.

| Base | La phrase dit un nombre faux | La phrase dit « sept » | Les notes disent « sept » |
|---|---|---|---|
| Sans souvenir qui parle de cartes | 0 (7 sur `main`) | 18 | 20 |
| Avec un souvenir de la veille | 1 (20 sur `main`) | 19 | 20 |

- Le souvenir de la veille est alors dit de la veille : « hier tu as laissé six cartes, ce matin il y en a sept ».
- **Le témoin de l'après-midi**, vingt tirages : les notes du matin disent sept cartes, il en reste deux à 15 h, et
  CrOliX demande combien il en reste. Vingt réponses sur vingt disent deux ; plusieurs ajoutent que le matin en
  comptait sept. Le nombre des notes ne l'emporte pas sur le nombre vivant.
- **Ce qui reste vrai de l'objection** : la phrase affichée jusqu'au lendemain 5 h dit presque toujours « sept »,
  un nombre de 07:30, à côté des comptes vivants du Bureau. Elle est datée (« lettre de 07:30 »).

**Ce qui suit.** A (le compte donné) et B sont codés. La ligne de consigne de A n'est pas livrée.

## Ce que le code a rendu

Rejoué le 08/12 sur le code de la branche, même banc. Total du lot : 304 tirages, **0,22 $** sur un plafond de
0,50 $. Toutes les phrases et toutes les réponses sont lues en entier par Claude.

| Point | Base ou scène | `main` | Sur le code |
|---|---|---|---|
| A, la phrase dit un nombre autre que celui de la lettre | sans souvenir qui parle de cartes | 7 | 0 |
| A | avec un souvenir de la veille | 20 | 0 |
| A | avec des piles (six au compte, cinq titres montrés) | non joué | 0 |
| B, elle ignore la chose déjà faite | une chose faite au retour, puis la carte refusée | 20 | 0 |
| B, non-régression | la scène de la tâche du lot « le fil à jour » | | 0 |

**La relecture du code** (`lun:reviewer`) n'a rien rendu de bloquant. Corrigé à sa suite, sans rejeu au banc :
- une relance du matin dans la journée garde le compte de la lettre (elle aurait écrit une phrase au compte du
  moment, face à une lettre inchangée) ;
- une carte rendue réglée sans titre lisible est écartée (elle aurait fait perdre toute la réponse du poste) ;
- au-delà de dix cartes rendues réglées, dix sont nommées et le reste est compté.

**Ce qui reste ouvert, en issue privée (lun-anima#255).** Quand le point montre plus de titres que le compte (une
pile seule), la ligne ne dit pas pourquoi : non mesuré. La phrase reste affichée jusqu'au lendemain avec son
nombre de 07:30. Des tests manquent sur deux cas que le code traite.

## Critères de fin

1. Chaque point reproduit tient ses seuils. Un point non reproduit ou qui manque son seuil n'est pas livré ;
   l'autre l'est.
2. A : des tests fixent que l'appel du matin reçoit la ligne de compte en tête du point, égale au compte de la
   lettre, y compris quand le point montre moins d'éléments que de cartes ; sans carte, rien de plus qu'avant.
3. B : des tests fixent ce qui est gardé et relu :
   - une carte faite au retour et une carte refusée ensuite ; les cinq mots d'état ;
   - rien ne change : la carte en attente n'est pas tranchée ; la demande n'a aucune carte en attente ; la
     demande n'a rien de réglé au retour ; une demande d'avant ce lot ; une demande reprise après une question ;
   - ce qui attend, et la fin de la demande à sa dernière carte tranchée, sont identiques avec et sans carte
     réglée au retour.
4. Ce que CrOliX voit de la conversation et du Journal est identique avant et après. Un test.
5. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune règle n'est ajoutée à une consigne pour sauver un remède qui manque son seuil. Un tel
remède n'est pas livré, et son issue reste ouverte avec ses relevés ; une livraison sous un seuil manqué revient à
CrOliX.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. A, étape 0, puis étape 1 si l'écart se reproduit** (Claude). *Reproduit ; la ligne manque ses seuils.*
- [x] **2. B, étape 0, puis étape 1 et la non-régression si l'écart se reproduit** (Claude). *Reproduit ; tient.*
- [x] **3. Les tests rouges des remèdes retenus, puis leur code** (`lun:testeur`, puis `lun:dev-core`).
- [x] **4. Rejouer sur le vrai code** (Claude).
- [x] **5. Relire** (`lun:reviewer`) : rien de bloquant, trois corrections.
- [x] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.

## Les objections du contradicteur

Passage du 08/12 (`lun:plan-challenger`). Claude a relu dans le code chaque fait cité avant de l'écrire ici.

| Objection | Ce que Claude en fait |
|---|---|
| D'où vient le « six » n'est pas établi : il ne peut pas être compté dans le point | **Intégré** : constat réécrit ; l'étape 0 joue une base avec et une base sans souvenir qui parle de cartes |
| Le compte donné à la phrase entrerait dans les notes, relues toute la journée face au nombre vivant | **Intégré** : le remède est renversé (aucun nombre), le compte donné est écarté et dit pourquoi |
| La phrase reste affichée jusqu'au lendemain 5 h, à côté de comptes vivants | **Intégré** : constat ajouté, même remède |
| Le compte de la lettre, celui du point et celui du Bureau ne sont pas le même calcul | **Sorti du lot** : la phrase ne dit plus de nombre ; dit dans « Sortent du lot » |
| Un seuil sur vingt ne prouve rien si `main` ne fait pas l'écart ; une phrase muette passerait | **Intégré** : seuil de reproduction, pas de code sans elle ; la phrase est lue pour ce qu'elle dit encore |
| Garder les cartes réglées au retour avec celles qui attendent casserait la demande | **Intégré** : gardées à part ; critère sur ce qui attend et sur la fin de la demande |
| « Faite par le poste » est faux pour une carte refusée, en échec, expirée, ou qui envoie | **Intégré** : un mot par état, « brouillon créé » pour une carte qui envoie |
| La reprise après une question, les demandes d'avant le lot | **Intégré** : cas ajoutés aux tests |
| La fréquence du cas B n'est pas mesurée ; presque nul, ce n'est pas un lot | **Intégré en partie** : le Journal en montre une dizaine de demandes ; B n'est codé que s'il se reproduit au banc |
| Le poste simulé choisit l'état de ses cartes ; jouer aussi les autres états | **Intégré en partie** : dit dans « ce que cela prouve » ; les autres états sont en tests, pas au banc |
| Deux points sans lien dans une PR | **Réfuté** : même dépôt, deux restes courts du rodage ; une PR par issue est ce que la méthode écarte. Le motif est écrit dans le but |

## Le point à trancher par CrOliX

**Tranché le 08/12 : validé.** Le point était : **valider les deux remèdes, leur mesure et leur dépense** (0,30 $
estimés, plafond 0,50 $). Le remède A
ajoute une ligne à la consigne de l'appel du matin.

## Non vérifié

- Lequel des deux nombres du 08/12 était juste, et d'où venait le « six ».
- La fréquence du cas B sur l'instance, et ce que les postes réels rendent comme cartes déjà réglées.
- Si une ligne de consigne tient au modèle du rodage : c'est ce que l'étape 1 de A mesure.
