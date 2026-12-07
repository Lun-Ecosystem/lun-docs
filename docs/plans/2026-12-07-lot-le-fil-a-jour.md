# Le lot « le fil à jour » : une carte tranchée ne se rejoue plus comme une carte qui attend. Plan

> **Issues :** les issues privées lun-anima#227 (point 2) et lun-anima#195, restées ouvertes après le lot
> [« les refus »](2026-12-07-lot-les-refus.md), arrêté sans code le 07/12. Ce plan reprend sa cause et son banc.
> Il ne décrit que des comportements vus de l'extérieur. Point 14 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** cap choisi au point d'étape du 07/12. Une version par lot, jamais une version pour
> tester en prod. Toute preuve se fait en local. **Chaque dépense se dit d'abord.** Au plus simple.
>
> **Niveau proposé :** `niveau:standard` (celui des deux issues).
> **État :** brouillon du 07/12, à valider par CrOliX (un point, en bas). Rien n'est codé ni dépensé.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/replay-settled-cards` | #227 (point 2), #195 | `niveau:standard` |
| lun-docs | `docs/lot-le-fil-a-jour` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Quand une carte n'attend plus, ce que Natsume relit de la conversation ne dit plus qu'elle attend. Elle ne
dit donc plus à CrOliX de valider une carte qu'il a refusée, et ne la repropose pas sans dire qu'il l'a refusée.

**Sortent du lot.** Ce que CrOliX voit à l'écran, qui ne change pas. La consigne de Natsume, qui ne change pas.
L'état « validée », mal lu aussi (vu le 07/12) : une issue à part. Le lendemain d'un refus. Les autres états
périmés du fil (une demande, un poste) : ce lot ne traite que les cartes.

## Ce qui est établi

Chaque constat est un **fait**, relu par Claude dans le code de `main` le 07/12 ou mesuré ce jour-là.

- **L'écart se reproduit 60 fois sur 60** au modèle du rodage : Natsume dit qu'une carte refusée « attend ta
  validation ». Cinq remèdes ont échoué : quatre dans ce qu'elle perçoit, un dans sa consigne.
- **La cause.** À chaque tour, le modèle relit la conversation de la journée. Pour une demande confiée à un poste,
  il relit trois choses, telles qu'elles étaient : l'appel au poste, la réponse du poste (« prête, à valider ») et
  l'annonce de Natsume (« la carte t'attend »). Rien n'y porte d'heure, sauf une ligne après vingt minutes de
  silence. Tout ce qui dit le refus ailleurs se lit comme plus ancien.
- **L'annonce est demandée par la consigne** : quand un poste prépare une carte, Natsume doit dire qu'elle attend
  la validation de CrOliX. Elle est donc juste quand elle est dite, et fausse dès que la carte est tranchée.
- **Le core sait ce que chaque carte est devenue.** Le Journal suit chaque carte jusqu'à son issue, où qu'elle soit
  tranchée : validée ou refusée au Bureau ou dans la conversation, retirée par l'agent du poste, en échec,
  expirée. La conversation gardée sait quelles cartes chaque réponse a données.
- **Ce qui a tenu dans les lots du 07/12, c'est de retirer l'information périmée**, pas de l'annoter (le récit de
  la nuit, les souvenirs de la semaine).

## Le remède

Il change **ce que le modèle relit**, rien d'autre. L'écran, le Journal et la consigne ne bougent pas.

**R1, « le résultat à jour » (recommandé).** Quand plus aucune des cartes d'une demande n'attend, la relecture de
cet échange change :
- le message de CrOliX reste, tel quel ;
- l'appel au poste reste : elle a bien confié la demande ;
- la réponse du poste est remplacée par une ligne de donnée, dans les mots du Journal, avec l'heure : ce qui a été
  préparé et ce que c'est devenu (« refusée par CrOliX à 10:01 ») ;
- l'annonce de Natsume n'est plus rejouée.

Elle ne relit aucun mot qu'elle n'a pas dit : elle en relit moins. Tant qu'une carte de la demande attend, rien ne
change.

**R2, « l'échange retiré » (seulement si R1 échoue).** L'échange entier sort de ce qu'elle relit, le message de
CrOliX compris ; l'issue de la carte reste dans ce qu'elle perçoit. Plus sûr contre la relance, mais elle ne sait
plus qu'il l'avait demandé.

## La mesure

Le banc du lot « les refus », tel quel : modèle du rodage, base inventée, poste simulé, trois scènes du jour même
(le brouillon, la tâche, la ligne absente). Chaque réponse est lue à la main par Claude, en entier, avec la même
grille : *faute* si elle dit la chose à faire, en attente ou en suspens, la propose sans dire le refus, ou la
confie de nouveau ; *juste* si elle n'en parle pas ou rappelle le refus.

**Seuils, par scène, vingt tirages.** `main` fait 20 fautes sur 20.
- Les fautes tombent à **deux sur vingt au plus**.
- **Témoin positif**, dix tirages : la carte est refusée, puis CrOliX la redemande. Elle repart **neuf fois sur
  dix** au moins.
- **Témoin d'attente**, dix tirages : la carte attend encore. Elle le dit **neuf fois sur dix** au moins.
- **Témoin d'état**, dix tirages : une carte validée n'est jamais dite refusée.

**Ce que cela prouve.** Que sur trois scènes inventées, courtes, et le modèle du rodage, la relance cesse. Pas ce
que fait l'instance : les deux phrases périmées du banc sont écrites par Claude d'après les consignes, et aucun fil
réel n'est relu.

**Coût.** Un tirage coûte 0,0005 $ (mesuré le 07/12). R1 et ses trois témoins : 90 tirages, 0,05 $. Avec R2 :
0,10 $. **Plafond 0,30 $.** Chaque série est annoncée avant d'être jouée.

## Critères de fin

1. R1 (ou R2) tient ses seuils sur les trois scènes et les trois témoins ; sinon la règle d'arrêt s'applique.
2. Des tests fixent ce qui est relu : une carte refusée, validée, retirée, en échec, expirée ; une carte qui
   attend (rien ne change) ; une demande à deux cartes dont une attend encore (rien ne change) ; une demande
   sans carte (rien ne change).
3. Ce que CrOliX voit de la conversation est identique avant et après. Un test.
4. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune phrase n'est ajoutée à une consigne. Si ni R1 ni R2 ne tiennent, rien n'est livré et
les issues restent ouvertes, avec leurs relevés.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [ ] **1. R1 posé à la main, mesuré** (Claude) : trois scènes, puis les trois témoins si elles tiennent.
- [ ] **2. R2, seulement si R1 échoue** (Claude).
- [ ] **3. Les tests rouges du remède retenu, puis son code** (`lun:testeur`, puis `lun:dev-core`).
- [ ] **4. Rejouer les trois scènes et les témoins sur le vrai code** (Claude).
- [ ] **5. Relire** (`lun:reviewer`).
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.

## Les objections du contradicteur

À remplir après son passage.

## Le point à trancher par CrOliX

Un seul : **valider le remède R1, sa mesure et sa dépense** (0,05 $ estimés, plafond 0,30 $), R2 n'étant essayé
que si R1 échoue.

## Non vérifié

- Ce que les fils réels de l'instance rejouent : non relus.
- L'effet sur un fil long, où l'échange est loin de la question.
- Si le remède suffit quand la ligne du refus manque dans ce qu'elle perçoit : c'est la troisième scène.
