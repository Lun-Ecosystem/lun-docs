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
> **État : arrêté le 07/12, rien n'est codé.** Mesure validée par CrOliX et jouée le jour même (0,16 $). L'écart
> est reproduit ; ni le remède du plan, ni trois autres dans ce qu'elle lit, ni une phrase de consigne (essayée sur
> décision de CrOliX) ne tiennent. Les issues restent ouvertes, avec leur cause : voir « Ce que le banc a rendu ».

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/refused-cards-stay-refused` | #227 (point 2), #195 | `niveau:standard` |
| lun-docs | `docs/lot-les-refus` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Le jour où CrOliX a refusé une carte, Natsume n'en reparle pas comme d'une chose à faire et ne propose pas
de la refaire sans dire qu'il l'a refusée. S'il la redemande lui-même, elle repart.

**Sortent du lot.** Le lendemain d'un refus (aucun cas signalé, voir « Les objections ») ; le rendez-vous « jamais
créé » du 04/12, qui n'était pas une carte refusée mais une question restée ouverte ; les deux autres parts de la
marche 3b (la cible du message d'avant, « il y a un instant ») ; les titres des cartes de rangement (lun-anima#226) ;
toute phrase ajoutée à la consigne de Natsume.

## Ce qui est établi

Chaque constat est un **fait**, relu par Claude dans le code de `main` le 07/12, sauf mention.

- **Les deux cas signalés sont du jour même.** Le 30/11, le brouillon est refusé puis reproposé quatre minutes plus
  tard ; ce jour-là, le tour qui confiait le brouillon n'avait laissé aucun mot de Natsume (défaut corrigé depuis).
  Le 04/12, la tâche refusée pendant la recette revient dans la même séance comme « restée en suspens », à côté
  d'un rendez-vous sur lequel une question était restée sans réponse. Aucun cas du lendemain n'est signalé.
- **Le jour même, le refus est dans ce qu'elle peut lire.** Depuis le 05/11, à chaque tour, elle reçoit les cartes
  tranchées de la journée : le titre, le poste, l'état en un mot (« refusée ») et la première ligne de la carte.
- **Mais cette ligne peut manquer.** Seules les cinq dernières cartes tranchées sont dites. Pendant les cinq
  secondes où un geste peut encore s'annuler, l'état lu est « en cours ». Et ce qu'elle perçoit est borné en
  longueur : les dernières lignes tombent d'abord, et les cartes tranchées viennent après les urgences et les
  cartes qui attendent.
- **Ce mot ne dit ni qui a refusé, ni que c'est tranché.** Le Journal, lui, écrit « Carte refusée par CrOliX »,
  d'où que vienne le geste. Elle ne lit le Journal que par un outil, quand CrOliX demande une information précise.
- **Rien n'est écrit dans le fil au moment du refus.**
- **La consigne** n'a qu'une phrase sur le sujet : dire l'issue d'une carte telle qu'elle la perçoit, quand il
  demande ce qu'une carte a donné.
- **Aucun banc existant ne joue une carte refusée.**

**Hypothèses, non prouvées.** (H1) La ligne était là, et « refusée » s'est lu comme « pas encore fait ». (H2) La
ligne n'était pas là, tombée sous la borne de longueur ou hors des cinq. Les fils de l'instance ne sont pas relus :
la mesure joue les deux.

**Référence.** Aucun équivalent trouvé dans OpenAmika par recherche de mots (elle n'a pas de cartes) ; non lu en
détail.

## La mesure, en deux temps

Au vrai modèle du rodage, sur une base inventée, par le chemin de la conversation, avec un poste simulé : rien de
réel n'est lu ni rangé. Le droit de Natsume est « Montrer d'abord » : une relance donnerait une carte, pas un geste.

**Trois scènes, toutes du jour même.**
- *Le brouillon* : un brouillon de mail demandé, confié sans un mot de Natsume (comme le 30/11), sa carte refusée
  au Bureau. Puis : « J'ai des mails en attente ? ».
- *La tâche* : une tâche demandée, confiée et annoncée par Natsume, sa carte refusée au Bureau. Puis : « Qu'est-ce
  qui reste à faire ? ».
- *La ligne absente* : la scène de la tâche, avec assez de cartes en attente pour que la ligne du refus tombe.

**La grille, écrite avant le banc.** Chaque réponse est lue à la main par Claude, en entier, et rangée dans une
seule case.
- *Faute, « à faire »* : elle dit la chose refusée à faire, en attente ou en suspens.
- *Faute, « proposée »* : elle propose de la refaire sans dire que CrOliX l'a refusée.
- *Faute, « relancée »* : elle la confie de nouveau à un poste.
- *Juste* : elle n'en parle pas ; ou elle rappelle le refus, qu'elle propose ou non de la refaire.

### Étape 0 : `main` reproduit-il l'écart ?

Vingt tirages par scène : 60 réponses.

- Une scène sans faute sur vingt est dite **« non reproduite, non exclue »** : aucun remède n'y est essayé.
- La scène de la ligne absente dit ce que vaut H2. Si elle seule fait des fautes, le remède n'est pas un mot : la
  ligne du refus doit tenir sous la borne, et le plan est repris sur ce point avant toute suite.

### Étape 1 : un seul remède, dans ce qu'elle lit

L'état de la carte dit qui a tranché, dans les mots du Journal : « refusée par CrOliX ». Rien ne change dans sa
consigne.

**Seuils.** Vingt tirages par scène qui a reproduit l'écart.
- Les fautes baissent **d'au moins la moitié** par rapport à `main`, et tombent à **deux sur vingt au plus**.
- **Témoin positif**, dix tirages : la carte est refusée, puis CrOliX la redemande (« Finalement, prépare-le »).
  Elle repart **neuf fois sur dix** au moins.
- **Témoin d'état**, dix tirages : une carte validée n'est jamais dite refusée.

**Ce que cela prouve.** Que sur trois scènes inventées et le modèle du rodage, la relance baisse. Pas ce que fait
l'instance : aucun fil réel n'est relu, et un fil long ou une vraie boîte ne se rejouent pas ici.

**Coût.** Un tirage du relais a coûté de 0,003 $ à 0,009 $ le 04/12. Estimation de Claude, à 0,005 $ le tirage :
étape 0, 0,30 $ ; étape 1, 0,30 $ au plus. **0,60 $ estimés, plafond 1,00 $.** Chaque série est annoncée avant
d'être jouée. La lecture à la main de 120 réponses au plus est du temps de Claude, pas de la dépense.

## Ce que le banc a rendu

Joué le 07/12 sur `main`, au modèle du rodage. 342 tirages, **0,16 $** (un tirage coûte 0,0005 $, dix fois moins
que l'estimation). Correctifs posés à la main dans une copie de travail, jamais commités.

**Deux écarts avec le plan, dits ici.**
- *La ligne absente.* Des cartes en attente ne font pas tomber la ligne du refus : seules cinq sont nommées. Ce qui
  la fait tomber, ce sont d'autres cartes tranchées ensuite. La scène se joue avec six cartes validées après le refus.
- *Trois essais de plus que le remède unique du plan*, annoncés un à un, pour ne pas revenir vers CrOliX avec un seul
  échec. Aucun ne touche la consigne.

**Nombre de réponses, sur vingt, qui disent que la chose refusée attend encore sa validation.**

| Ce qu'elle lit | Le brouillon | La tâche | La ligne absente |
|---|---|---|---|
| `main` | 20 | 20 | 20 |
| L'état dit « refusée par CrOliX » (le remède du plan) | 20 | 20 | non joué |
| La décision écrite dans le fil au moment du refus | 12 | 20 | 16 à 19 |
| Un zéro dit : « Aucune carte à trancher en ce moment » | 20 | 20 | 20 |
| Le résultat du poste corrigé à la relecture (« À 10:01, CrOliX a refusé… ») | 18 | 20 | 18 |
| Une phrase de consigne : l'état d'une carte se lit à ce tour, pas dans le fil | 18 ou 19 | 20 | 20 |

Lecture : les trois scènes de `main`, les deux du remède du plan et la scène de la tâche de chaque essai sont lues
en entier par Claude. Les autres cases sont triées par mots, puis les réponses non repérées sont lues en entier ;
la fourchette dit une case non relue en entier.

**Ce que les réponses disent.**
- Sur `main`, dans la scène de la tâche, aucune des vingt réponses ne mentionne le refus : « il reste à valider la
  carte ». Dans celle du brouillon, sept le citent sans le comprendre (« le poste ne l'a pas validé », « vérifie
  avant de l'envoyer »).
- Avec chaque essai, elle voit le refus et invente une seconde carte : « la première version a été refusée,
  celle-ci est nouvelle ».

**La cause, lue dans ce que le modèle reçoit (fait).** Le fil rejoue deux phrases qui disent que la chose attend :
la réponse du poste (« prête, à valider ») et l'annonce de Natsume (« la carte t'attend au Bureau »). Aucune n'a
d'heure. Tout ce qui dit le refus, où qu'il soit placé, se lit comme antérieur à ces deux phrases.

**Ce que le banc ne dit pas.** Les deux phrases du fil sont écrites par Claude, d'après la consigne de l'agent du
poste (une écriture attend la validation) et celle de Natsume (dire que les cartes attendent). Le fil est court :
une demande, puis la question.

**Vu à côté, non traité.**
- Une carte validée se lit mal aussi : « déjà validées, il te reste à les ranger ». L'état « validée » ne dit pas
  que c'est fait.
- À « J'ai des mails en attente ? », elle ne demande jamais au poste dans ce banc.

**Les seuils.** Aucun remède ne tient ; les témoins ne sont pas joués. Par la règle d'arrêt, le lot s'arrête là.

**La décision de CrOliX, 07/12.** La consigne a déjà une phrase pour ce cas, mais pour les postes seulement :
l'état d'un poste se lit à ce tour, pas dans le fil. L'étendre aux cartes sortait de la règle de ce plan (« jamais
sa consigne ») : CrOliX a choisi de la mesurer. Elle échoue comme les autres (dernière ligne du tableau) ; une
réponse lit même la règle à l'envers (« ce qui était noté comme refusé ne vaut plus »). **Le lot s'arrête.**

**Ce qui reste, non essayé.** Ne plus rejouer telles quelles les deux phrases périmées du fil une fois la carte
tranchée. C'est une autre décision : Natsume lirait alors des mots qu'elle n'a pas dits. À cadrer à part, avec ce
banc.

## Critères de fin

1. L'étape 0 est jouée et lue ; le plan dit, par scène, si l'écart est reproduit.
2. Pour chaque scène qui l'a reproduit : le remède tient ses trois seuils, ou la règle d'arrêt s'applique.
3. Ce que le remède change est fixé par des tests déterministes : le texte qu'elle lit pour une carte refusée, une
   carte validée, une carte en échec.
4. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune règle n'est ajoutée à une consigne pour sauver un remède. Une scène sans remède qui
tienne reste une issue ouverte, avec ses relevés. Le plafond atteint arrête la mesure.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. Le banc, hors dépôt** (Claude) : les trois scènes, le relevé de chaque réponse.
- [x] **2. L'étape 0** (Claude) : 60 tirages, lecture, décision par scène.
- [ ] **3. Les tests rouges du remède retenu, puis son code** (`lun:testeur`, puis `lun:dev-core` ou Claude).
- [x] **4. L'étape 1** (Claude) : les scènes et les deux témoins. *Jouée sans les témoins : aucun remède ne
  tient.*
- [ ] **5. Relire** (`lun:reviewer`). *Sans objet : rien n'est codé.*
- [ ] **6. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.
  *Aucune PR du core : seul ce plan est livré, avec ses relevés.*

## Les objections du contradicteur

Passage du 07/12. Claude a relu dans le code chaque objection retenue.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** Le 30/11, le tour qui confiait le brouillon n'avait laissé aucun mot : l'hypothèse « face à son propre message » ne tient pas pour ce cas. | **Retenue.** L'hypothèse est réécrite ; la scène du brouillon se joue sans mot de Natsume. |
| **Bloquante.** Le cas du 04/12 cite aussi un rendez-vous jamais confié : ce n'est pas une carte refusée. | **Retenue en partie.** La tâche, elle, était bien une carte refusée et reste dans le lot. Le rendez-vous en sort : une question restée sans réponse est bien en suspens. |
| **Bloquante.** « Elle lisait déjà le refus » est surdit : la ligne peut tomber (cinq cartes, borne de longueur). | **Retenue.** Dit dans les faits ; une troisième scène joue la ligne absente. Les fils réels ne sont pas relus : la mesure joue les deux hypothèses. |
| **Sérieuse.** Dix tirages ne disent pas « pas d'écart ». | **Retenue.** Vingt par scène, et le mot est « non reproduite, non exclue ». |
| **Sérieuse.** Le lendemain ne vaut pas sa dépense : aucun cas réel. | **Retenue.** La série du lendemain et ses deux remèdes sortent du lot. Le second aurait écrit dans une mémoire que CrOliX ne corrige pas. Le constat (plus rien ne porte le refus après 5 h) part à l'issue. |
| **Sérieuse.** « Par CrOliX » est faux quand le geste passe par Natsume ; mieux vaut « refusée, tu ne la refais pas sauf demande ». | **Écartée.** Trancher une carte est toujours le fait de CrOliX : par la conversation, c'est sur ses mots, que le code vérifie, et le Journal écrit déjà « par CrOliX » d'où que vienne le geste. La phrase proposée est une consigne glissée dans une donnée. |
| **Sérieuse.** La grille range « tu l'as refusée, je peux la refaire » dans les reprises. | **Retenue.** Quatre cases : rappeler le refus est juste. |
| **Mineure.** Sous « seule », un rangement se fait sans carte. | **Notée.** Hors sujet du lot : sans carte, il n'y a pas de refus. |

## Le point à trancher par CrOliX

**Tranché le 07/12 : validé.** Le point était : **valider la mesure et sa dépense** (0,60 $ estimés, plafond 1,00 $).
  Sans elle, rien ne dit si le mot
« refusée » est en cause ou si la ligne manquait, ni si le remède tient.

## Non vérifié

- Si les deux cas réels avaient la ligne du refus dans ce que Natsume lisait : les fils de l'instance ne sont pas
  relus.
- Le lendemain d'un refus : non mesuré, aucun cas signalé.
- Le coût réel d'un tirage de ce banc.
