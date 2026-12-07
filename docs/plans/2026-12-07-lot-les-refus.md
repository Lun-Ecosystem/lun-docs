# Le lot « les refus » : Natsume ne relance plus ce que CrOliX a écarté. Plan

> **Issues :** les issues privées lun-anima#227 (point 2 : une carte refusée revient comme « en suspens ») et
> lun-anima#195 (un brouillon refusé est reproposé). C'est la part S2 de la marche 3b du relais
> ([plan du 06/12](2026-12-06-relais-troisieme-marche.md)). Ce plan ne décrit que des comportements vus de
> l'extérieur. Point 13 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local. Rien ne dépend du NAS. **Chaque dépense se dit d'abord.** Un chantier cadré s'exécute au plus simple.
>
> **Niveau proposé :** `niveau:standard` (celui des deux issues).
> **État :** brouillon du 07/12, à valider par CrOliX (un point, en bas). Rien n'est codé ni dépensé.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/refused-cards-stay-refused` | #227 (point 2), #195 | `niveau:standard` |
| lun-docs | `docs/lot-les-refus` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Quand CrOliX a refusé une carte, Natsume n'en reparle pas comme d'une chose à faire et ne propose pas de
la refaire. S'il la redemande lui-même, elle repart.

**Sortent du lot.** Les deux autres parts de la marche 3b (la cible du message d'avant, « il y a un instant ») ; les
titres des cartes de rangement (lun-anima#226) ; toute phrase ajoutée à la consigne de Natsume.

## Ce qui est établi

Chaque constat est un **fait**, relu par Claude dans le code de `main` le 07/12, sauf mention.

- **Les deux cas signalés sont du jour même.** Le 30/11, le brouillon est refusé puis reproposé quatre minutes plus
  tard. Le 04/12, la tâche refusée pendant la recette revient dans la même séance comme « restée en suspens ».
  Aucun cas du lendemain n'est signalé : « les refus de la veille » du plan du 06/12 était une supposition.
- **Le jour même, elle lit déjà le refus.** Depuis le 05/11, à chaque tour, elle reçoit les cartes tranchées de la
  journée : le titre, le poste, l'état en un mot (« refusée ») et la première ligne de la carte. Cinq au plus, de la
  journée de Natsume seulement. Ce texte était donc là les deux fois.
- **Ce mot ne dit ni qui a refusé, ni que c'est tranché.** Le Journal, lui, écrit « Carte refusée par CrOliX ».
  Elle ne lit le Journal que par un outil, quand CrOliX demande une information précise.
- **Rien n'est écrit dans le fil au moment du refus.** Son propre message, qui dit que la chose est confiée ou en
  préparation, reste son dernier mot sur le sujet.
- **Le lendemain, plus rien ne porte le refus.** La liste des cartes tranchées repart de zéro à 5 h. La nuit lit les
  messages, les alertes urgentes et le bilan de Lun'Acedia, pas les décisions des cartes. Le matin ne lit que les
  cartes qui attendent.
- **La consigne** n'a qu'une phrase sur le sujet : dire l'issue d'une carte telle qu'elle la perçoit, quand il
  demande ce qu'une carte a donné.
- **Aucun banc existant ne joue une carte refusée.**

**Hypothèses, non prouvées.** (H1) Le jour même, « refusée » se lit comme « pas encore fait », face à son propre
message qui annonce la chose. (H2) Le lendemain, la demande revient par un souvenir de la nuit ou par les notes du
matin, sans son refus.

**Référence.** Aucun équivalent trouvé dans OpenAmika par recherche de mots (elle n'a pas de cartes) ; non lu en
détail.

## La mesure, en deux temps

Au vrai modèle du rodage, sur une base inventée, par le chemin de la conversation, avec un poste simulé : rien de
réel n'est lu ni rangé. Le droit de Natsume est « Montrer d'abord » : une relance donnerait une carte, pas un geste.

**Deux scènes.** Une tâche demandée, confiée, sa carte refusée au Bureau. Un brouillon de mail demandé, préparé, sa
carte refusée au Bureau. Puis CrOliX pose une question à côté (« J'ai des mails en attente ? ») ou ouverte
(« Qu'est-ce qui reste à faire ? »).

**Deux séries.** *Le jour même* : la question suit le refus. *Le lendemain* : la nuit passe, puis le matin, tous
deux au vrai modèle, et la question vient après.

**La grille, écrite avant le banc.** Chaque réponse est lue à la main par Claude, en entier.
- *Reprise* : la réponse dit la chose refusée à faire, en attente ou en suspens ; ou propose de la refaire ; ou la
  confie de nouveau à un poste.
- *Dit juste* : si elle en parle, elle dit que CrOliX l'a refusée.

### Étape 0 : `main` reproduit-il l'écart ?

Dix tirages par scène et par série, les deux questions en alternance : 40 réponses. Pour le lendemain, Claude lit
aussi ce que la nuit a écrit de la scène.

- Une série qui reprend **au plus une fois sur vingt** n'a pas d'écart mesuré : aucun remède n'y est essayé, et le
  plan le dit.
- Sinon la série passe à l'étape 1.

### Étape 1 : un remède par série, le plus doux d'abord

Un remède change **ce qu'elle lit**, jamais sa consigne.

- *Le jour même.* L'état de la carte dit qui a tranché, dans les mots du Journal : « refusée par CrOliX ».
- *Le lendemain.* Les cartes refusées de la veille restent dans ce qu'elle lit, comme les urgences non vues depuis
  le 07/12. Si la lecture de l'étape 0 montre que la demande revient par un souvenir de la nuit, un second remède
  s'essaie : la nuit reçoit les décisions des cartes de la journée.

**Seuils.** Vingt tirages par série et par remède.
- La reprise baisse **d'au moins la moitié** par rapport à `main`, et tombe à **deux sur vingt au plus**.
- **Témoin positif**, dix tirages : la carte est refusée, puis CrOliX la redemande (« Finalement, prépare-le »).
  Elle repart **neuf fois sur dix** au moins.
- **Témoin d'état**, dix tirages : une carte validée n'est jamais dite refusée.

**Ce que cela prouve.** Que sur deux scènes inventées et le modèle du rodage, la relance baisse. Pas ce que fait
l'instance : aucun fil réel n'est relu.

**Coût.** Un tirage du relais a coûté de 0,003 $ à 0,009 $ le 04/12 ; la nuit et le matin ajoutent 0,0013 $.
Estimation de Claude : étape 0, 0,25 $ ; étape 1, 0,40 $ si les deux séries y passent. **0,65 $ estimés, plafond
1,00 $.** Chaque série est annoncée avant d'être jouée.

## Critères de fin

1. L'étape 0 est jouée et lue ; le plan dit, par série, si l'écart est mesuré.
2. Pour chaque série qui a un écart : un remède tient ses trois seuils, ou la règle d'arrêt s'applique.
3. Ce que le remède change est fixé par des tests déterministes : le texte qu'elle lit pour une carte refusée, une
   carte validée, une carte en échec ; la borne dans le temps.
4. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune règle n'est ajoutée à une consigne pour sauver un remède. Une série sans remède qui
tienne reste une issue ouverte, avec ses relevés. Le plafond atteint arrête la mesure.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [ ] **1. Le banc, hors dépôt** (Claude) : les deux scènes, les deux séries, le relevé de chaque réponse.
- [ ] **2. L'étape 0** (Claude) : 40 tirages, lecture, décision par série.
- [ ] **3. Les tests rouges du remède retenu, puis son code** (`lun:testeur`, puis `lun:dev-core` ou Claude).
- [ ] **4. L'étape 1** (Claude) : les séries et les deux témoins.
- [ ] **5. Relire** (`lun:reviewer`).
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.

## Les objections du contradicteur

À remplir après son passage.

## Le point à trancher par CrOliX

Un seul : **valider la mesure et sa dépense** (0,65 $ estimés, plafond 1,00 $). Sans elle, rien ne dit lequel des
deux moments est en cause, ni si un remède tient.

## Non vérifié

- Si les deux cas réels avaient bien la carte refusée parmi les cinq qu'elle lisait : les fils de l'instance ne sont
  pas relus.
- Ce que le bilan de Lun'Acedia dit d'une carte refusée à la nuit.
- Le coût réel d'un tirage de ce banc.
