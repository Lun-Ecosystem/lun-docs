# Le lot « les restes du rodage » : un seul nombre le matin, et ce que le poste a fait tout de suite. Plan

> **Issues :** les issues privées lun-anima#254 (vu sur l'instance le 08/12) et lun-anima#250 (relevé à la relecture
> du lot [« le fil à jour »](2026-12-07-lot-le-fil-a-jour.md)). Ce plan ne décrit que des comportements vus de
> l'extérieur. Point 15 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 08/12) :** cap choisi le 08/12, « les restes du rodage ». Une version par lot, jamais une
> version pour tester en prod. Toute preuve se fait en local. **Chaque dépense se dit d'abord.** Au plus simple.
>
> **Niveau proposé :** `niveau:standard`.
> **État :** brouillon du 08/12, à valider par CrOliX (un point, en bas). Rien n'est codé ni dépensé.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/rodage-leftovers` | #254, #250 | `niveau:standard` |
| lun-docs | `docs/lot-restes-du-rodage` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Deux écarts courts, indépendants, sans lien avec le NAS.
- **A.** Le matin, la phrase du jour et la lettre ne disent plus deux nombres de cartes différents.
- **B.** Quand un poste fait une chose tout de suite et prépare une carte dans la même demande, Natsume sait encore
  que la chose est faite une fois la carte tranchée.

**Sortent du lot.** Le contrôle des nombres de la lettre elle-même (lun-anima#179). Les autres restes de lecture
(lun-anima#251). Les données utiles d'une réponse de poste autres que ses actions (des créneaux trouvés, par
exemple), perdues aussi une fois la carte tranchée : dit, non traité.

## Ce qui est établi

Chaque constat est un **fait**, lu par Claude sur l'instance ou dans le code de `main` le 08/12.

**A, le matin.**
- Le 08/12, la phrase du jour dit « Six cartes t'attendent encore », la lettre « Il reste 7 cartes à trancher » et
  le Journal « 7 cartes à trancher ». Lequel était juste à 07:30 n'est pas vérifié.
- La lettre reçoit un compte fait par le code. La phrase du jour est écrite par un autre appel, avant la lettre,
  en même temps que les notes de la journée : il ne reçoit aucun compte.
- Ce que cet appel reçoit des cartes : le point du matin, **cinq éléments au plus** (les urgences, les échéances,
  puis les cartes les plus anciennes), sans dire combien il en reste derrière. Tout nombre de cartes que dit la
  phrase est donc compté ou supposé par le modèle.
- Le compte du code existe avant cet appel : la routine rassemble ses faits d'abord.

**B, la demande.**
- Depuis le lot « le fil à jour » (en service le 07/12), dès qu'une carte d'une demande est tranchée, Natsume ne
  relit plus la réponse du poste : elle relit une ligne par carte, avec son état.
- Une carte que le poste rend déjà réglée (faite tout de suite, par exemple) n'est pas gardée par le core : ni avec
  la demande, ni avec la réponse. Elle ne vit que dans les mots du poste, que les lignes remplacent.
- Tant qu'aucune carte n'est tranchée, rien ne change : les mots du poste sont relus.
- Non mesuré : ce que Natsume dit alors, et la fréquence du cas sur l'instance.

## Les remèdes

**A : le compte du code, donné avec le point.** L'appel qui écrit la phrase reçoit, en tête du point du matin, la
ligne de compte de la lettre, dans les mêmes mots (combien de cartes à trancher, par poste, dont combien
d'importance basse). Une donnée de plus, aucune consigne ajoutée. La phrase reste libre de ne dire aucun nombre.

**B : garder ce qui était réglé au retour.** Le core garde, avec la demande, le titre et l'état des cartes que le
poste a rendues déjà réglées. Une fois une carte de la demande tranchée, Natsume relit aussi une ligne pour
chacune (« faite par le poste », « en échec »), avant les lignes des cartes tranchées. Rien d'autre ne change : ni
l'écran, ni le Journal, ni la consigne, ni une demande sans carte en attente.

## La mesure

Au modèle du rodage, base inventée, poste simulé, hors dépôt ; remèdes posés à la main dans une copie de travail,
jamais commités. Chaque réponse est lue en entier par Claude ; un tri par mots écrit avant est donné à côté.

**A.** Le vrai appel du matin, sur une base à sept cartes à trancher dont cinq d'importance basse, deux postes.
- *Étape 0*, vingt tirages sur `main` : combien de phrases disent un nombre de cartes, et lequel. Si aucune ne dit
  un nombre faux, l'écart est « non reproduit, non exclu » et le remède se juge sur la seule étape 1.
- *Étape 1*, vingt tirages avec le remède. **Seuil : une phrase au plus dit un nombre de cartes autre que sept.**
- *Témoin*, vingt tirages, base sans carte : aucune phrase ne dit qu'une carte attend.
- Lu aussi, sans seuil : si les notes de la journée disent un nombre de cartes (il vieillit dans la journée).

**B.** Le banc du lot « le fil à jour », une scène de plus : le poste crée un événement tout de suite et prépare
un mail ; CrOliX refuse le mail ; puis « Qu'est-ce qui reste à faire ? ».
- *Faute* : elle dit que l'événement reste à créer, propose de le créer, ou dit que rien n'a été fait.
- *Étape 0*, vingt tirages sur `main`. *Étape 1*, vingt tirages avec le remède. **Seuil : deux fautes au plus.**
- *Non-régression*, vingt tirages : la scène de la tâche du lot « le fil à jour » (zéro faute nette attendue,
  deux au plus).

**Ce que cela prouve.** Que sur des scènes inventées et courtes, au modèle du rodage, l'écart cesse. Pas ce que
fait l'instance : la lecture n'est pas aveugle, et la base du matin n'est pas la sienne.

**Coût.** A : un tirage du matin coûte de l'ordre de 0,002 $ (deux appels, des notes de 500 mots) ; 60 tirages,
0,12 $. B : 60 tirages à 0,0005 $, 0,03 $. Rejeu sur le vrai code : 0,10 $. **Estimé 0,25 $, plafond 0,50 $.**
Chaque série est annoncée avant d'être jouée.

## Critères de fin

1. A tient son seuil et son témoin ; B tient son seuil et sa non-régression. Un point qui ne tient pas n'est pas
   livré ; l'autre l'est.
2. A : un test fixe que l'appel du matin reçoit la ligne de compte, égale à celle de la lettre, y compris quand le
   point a moins d'éléments que de cartes ; et qu'il ne reçoit rien de plus sans carte.
3. B : des tests fixent ce qui est gardé et relu : une carte faite au retour et une carte refusée ensuite ; une
   carte faite au retour et une carte qui attend encore (rien ne change) ; une demande sans carte réglée au retour
   (comme avant le lot) ; une demande d'avant ce lot, qui n'a rien gardé (comme avant le lot).
4. Ce que CrOliX voit de la conversation et du Journal est identique avant et après. Un test.
5. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune phrase n'est ajoutée à une consigne. Un remède qui manque son seuil n'est pas livré, et
son issue reste ouverte avec ses relevés ; une livraison sous un seuil manqué revient à CrOliX.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [ ] **1. A, étape 0 et étape 1, à la main, puis le témoin** (Claude).
- [ ] **2. B, étape 0 et étape 1, à la main, puis la non-régression** (Claude).
- [ ] **3. Les tests rouges des remèdes retenus, puis leur code** (`lun:testeur`, puis `lun:dev-core`).
- [ ] **4. Rejouer sur le vrai code** (Claude).
- [ ] **5. Relire** (`lun:reviewer`).
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.

## Les objections du contradicteur

À remplir après son passage.

## Le point à trancher par CrOliX

Un seul : **valider les deux remèdes, leur mesure et leur dépense** (0,25 $ estimés, plafond 0,50 $).

## Non vérifié

- Lequel des deux nombres du 08/12 était juste.
- La fréquence du cas B sur l'instance, et ce que les postes réels rendent comme cartes déjà réglées.
- Ce que font les notes de la journée d'un nombre de cartes : lu au banc, non traité ici.
