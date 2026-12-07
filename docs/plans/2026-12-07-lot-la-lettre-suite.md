# Le lot « la lettre, suite » : les urgences du matin et le contrôle des nombres. Plan

> **Issues :** les issues privées lun-anima#154 (une urgence non vue d'avant 5 h disparaît du matin) et lun-anima#179
> (le contrôle des nombres de la lettre accepte tout nombre des faits). Ce plan ne décrit que des comportements vus
> de l'extérieur. Suite de [la lettre du matin](2026-12-07-la-lettre-du-matin.md) ; point 12 de
> [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local. Rien ne dépend du NAS. **Chaque dépense se dit d'abord.** Un chantier cadré s'exécute au plus simple.
>
> **Niveau proposé :** `niveau:standard`.
> **État :** brouillon du 07/12, à valider par CrOliX (une décision, en bas). Rien n'est codé ni dépensé.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/morning-urgencies-and-letter-numbers` | #154, #179 | `niveau:standard` |
| lun-docs | `docs/lot-lettre-suite` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Le matin, une urgence que CrOliX n'a pas vue est encore devant lui, et la lettre ne peut plus dire à la fois
« une urgence cette nuit » et « aucune en attente d'être vue ». Un nombre de la lettre ne passe plus parce qu'il
figure ailleurs dans les faits.

**Sortent du lot.** L'heure fixe de 22 h de la lettre et son rapport à la plage de nuit, qui est un réglage ; les
autres points notés dans #179 (un champ trop long refusé au lieu d'être coupé, un réglage accepté pour tout poste,
les lots des jours couverts) ; les mots relatifs du contexte du jour (#245) ; ce que la nuit écrit (#246).

## Ce que le code fait aujourd'hui

Chaque constat est un **fait**, relu par Claude dans le code de `main` le 07/12, sauf mention.

### Les urgences

- Le Bureau, sa pastille, le rituel du matin et la conversation lisent **la même liste** : les urgences non vues de
  la journée de Natsume, qui va de 5 h à 5 h. Une seule fenêtre, pour tous ses lecteurs.
- La lettre donne deux faits : les urgences reçues « depuis 22 h hier », vues ou non ; et les urgences « pas encore
  vues », lues dans la liste du Bureau.
- La plage de nuit, pendant laquelle la porte d'attention ne parle pas, est un réglage : 23:00 à 07:00 par défaut.
- Une urgence devient « vue » par un geste de CrOliX. Un rappel d'agenda a sa propre règle (il sort quand son
  rendez-vous commence) : elle ne change pas.
- **Conséquence.** Une urgence arrivée à 02:00 et non vue appartient à la journée d'avant. À 07:30 la lettre dit
  « Urgences depuis 22 h hier : 1 » et « Aucune urgence en attente d'être vue ». Le Bureau ne la montre pas, le rituel
  ne la nomme pas. Elle ne reste qu'au Journal, et sur le téléphone en notification sans son.

### Les nombres de la lettre

- La lettre a trois champs, écrits chacun depuis son bloc de faits (la nuit, la journée, l'attention). Le code
  refuse une réponse dont un nombre ne figure pas dans les faits ; deux refus donnent la lettre écrite par le code.
- Le contrôle compare chaque nombre à **tous** les nombres du texte des faits, d'où qu'ils viennent : le jour,
  l'année, l'heure de la lettre, les bornes des fenêtres (5, 22). Avec trois cartes à trancher, « 22 cartes » passe.
- La lettre a son banc : dix jeux de faits inventés, au vrai modèle, par le chemin de la routine. Sa barre : au plus
  un repli sur dix.
- **Limite connue.** Le 06/12 la lettre disait « aucune carte à trancher » alors que deux attendaient : un zéro en
  toutes lettres, qu'aucun contrôle de nombres ne voit. Sa cause est réglée par le compte unique (07/12).

## La décision de CrOliX : quelle fenêtre pour les urgences non vues

Ce qu'il voit à 8 h sur le Bureau, selon le choix :

| Une urgence non vue, arrivée... | A, garder 5 h à 5 h | B, la veille comprise | C, jusqu'à ce qu'elle soit vue |
|---|---|---|---|
| cette nuit à 02:00 | absente | montrée | montrée |
| hier soir à 22:30 | absente | montrée | montrée |
| hier à 10:00, jamais vue | absente | montrée, jusqu'à 5 h demain | montrée |
| il y a trois jours | absente | absente | montrée |

- **A** ne change rien : la contradiction de la lettre reste.
- **B (recommandé).** La liste lit la journée de Natsume en cours **et la précédente**. Elle couvre la nuit quel que
  soit le réglage de la plage de nuit, sans heure de plus en dur. Une urgence non vue passe un matin, puis sort.
  La lettre ne peut plus se contredire : ses urgences « pas encore vues » comprennent celles de la nuit.
- **C** change ce qu'est le Bureau, qui n'est plus borné à la journée : une urgence jamais vue y reste pour toujours.
  **Jugement de Claude :** c'est une autre décision de produit, à ne pas prendre en passant.

Avec B ou C, la pastille, le rituel et la conversation suivent : ils lisent la même liste.

## Les deux changements

1. **Les urgences** (#154), selon la décision. Avec B : la fenêtre de la liste commence une journée plus tôt.
2. **Les nombres par champ** (#179). Un nombre d'un champ doit figurer dans la ligne de date ou dans **son** bloc de
   faits. Le refus, la seconde écriture et le repli ne changent pas.

## La mesure, pour les nombres seulement

Un contrôle plus strict peut refuser plus de lettres, et donner plus souvent la lettre du code. Le banc de la lettre
se rejoue avant et après, deux passages de ses dix jeux de chaque côté (40 lettres), sous le modèle du rodage.

- **Seuil :** au plus un repli sur dix à chaque passage (la barre du banc), et au plus un repli de plus qu'avant sur
  les vingt lettres. Sinon le contrôle par champ n'est pas livré ; les urgences le sont.
- Chaque refus est lu : Claude dit si le nombre refusé était faux, ou juste et dit dans un autre champ.
- **Ce que cela prouve :** que le contrôle ne casse pas la lettre sur dix jeux inventés. Pas qu'il attrape les nombres
  faux de l'instance : un nombre juste dans son bloc et mal employé passe encore, comme un nombre en lettres.
- **Coût.** Un passage du banc n'est pas mesuré ; estimation de Claude, 0,01 $ les dix lettres. Quatre passages :
  **0,04 $, plafond 0,10 $**. Chaque série est annoncée avant d'être jouée.

## Critères de fin

1. Une urgence non vue de la journée précédente est dans la liste du Bureau, comptée par la pastille, donnée au
   rituel et à la conversation, et comptée par la lettre ; une plus ancienne n'y est pas ; une urgence vue n'y est
   pas ; les rappels d'agenda se comportent comme avant. Tests, jour de changement d'heure compris.
2. Le cas de 02:00 : la lettre ne dit plus « aucune urgence en attente d'être vue ». Un test.
3. Le rituel ne redit pas une urgence qu'il a déjà dite la veille. Un test ; **non vérifié à ce jour**.
4. Un nombre venu d'un autre bloc ou d'une borne de fenêtre est refusé dans un champ ; un nombre de son bloc ou de
   la ligne de date passe. Tests.
5. Le seuil du banc.
6. Barrières vertes du core, et le contrôle de ce dépôt.

**Recette locale.** Une instance sur une base de recette, une urgence posée à 02:00, le Bureau capturé à 1440 px et à
390 px. Sur l'instance, plus tard et en lecture seule : la lettre d'un matin où une urgence est arrivée la nuit.

**Règle d'arrêt.** Le critère 3 ou le seuil du banc manqué : la moitié en cause n'est pas livrée, l'autre l'est, et
le plan le dit. Aucune règle n'est ajoutée à une consigne.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [ ] **1. Les tests des urgences, puis leur code** (`lun:testeur`, puis Claude : une ligne).
- [ ] **2. Les tests du contrôle par champ, puis son code** (`lun:testeur`, puis `lun:dev-core` ou Claude).
- [ ] **3. Le banc de la lettre**, avant et après (Claude).
- [ ] **4. Relire** (`lun:reviewer`).
- [ ] **5. La recette locale et ses captures** (Claude).
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan, à #154 et à #179 ; plan coché.

## Les objections du contradicteur

À remplir après son passage.

## Le point à trancher par CrOliX

Un seul : **la fenêtre des urgences non vues** (A, B ou C). Choisir B ou C vaut validation du lot, du contrôle des
nombres par champ et de sa dépense (0,04 $ estimés, plafond 0,10 $).

## Non vérifié

- Ce que le rituel fait d'une urgence de la veille déjà dite : c'est le critère 3.
- Le coût d'un passage du banc de la lettre.
- Combien de lettres du modèle parlent d'un nombre d'un autre bloc : c'est l'objet de la mesure.
