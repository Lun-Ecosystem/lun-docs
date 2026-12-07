# Le lot « le fil à jour » : une carte tranchée ne se rejoue plus comme une carte qui attend. Plan

> **Issues :** les issues privées lun-anima#227 (point 2) et lun-anima#195, restées ouvertes après le lot
> [« les refus »](2026-12-07-lot-les-refus.md), arrêté sans code le 07/12. Ce plan reprend sa cause et son banc.
> Il ne décrit que des comportements vus de l'extérieur. Point 14 de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** cap choisi au point d'étape du 07/12. Une version par lot, jamais une version pour
> tester en prod. Toute preuve se fait en local. **Chaque dépense se dit d'abord.** Au plus simple.
>
> **Niveau proposé :** `niveau:standard` (celui des deux issues).
> **État :** validé par CrOliX le 07/12, mesuré et codé le jour même (0,13 $). R1 fait cesser la relance ; une
> scène reste au-dessus du seuil en lecture stricte, et CrOliX a décidé de livrer R1 malgré ce seuil. Livré en
> brouillon par la PR privée lun-anima#252 ; aucune version demandée.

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
  silence.
- **Dire le refus plus bas dans le fil ne suffit pas.** L'essai « la décision écrite dans le fil au moment du
  refus » la plaçait après l'annonce : 20 fautes sur 20 sur la scène de la tâche. Dater les phrases périmées n'est
  donc pas essayé ici.
- **Les deux phrases périmées n'ont jamais été retirées.** L'essai « le résultat corrigé » ajoutait le refus à la
  réponse du poste, sans retirer « à valider », et gardait l'annonce.
- **L'annonce est demandée par la consigne** : quand un poste prépare une carte, Natsume doit dire qu'elle attend
  la validation de CrOliX. Elle est donc juste quand elle est dite, et fausse dès que la carte est tranchée.
- **Le core garde, pour chaque demande confiée, ce que chacune de ses cartes est devenue** : validée et faite,
  refusée, en échec, expirée, ou de sort inconnu. Ce suivi n'est pas le Journal : une carte née d'une demande n'y
  a pas sa propre ligne.
- **Quand il l'apprend.** Une carte tranchée par le core (au Bureau ou dans la conversation) : quand la décision
  est partie au poste, après les quelques secondes où elle reste annulable. Une carte tranchée sur l'écran du
  poste : à la lecture suivante du poste. Un poste peut ne pas dire le sort d'une carte disparue : il reste
  inconnu.
- **Une réponse gardée sait quelles cartes elle a données**, celles qui attendaient à son retour.
- **L'échange se relit de trois façons** : avec les mots de Natsume après le poste ; avec la seule réponse du
  poste, quand elle n'a rien ajouté ; en texte simple, pour une réponse coupée ou une requête rejouée sans outils.
- **L'heure est dite avant le fil**, à chaque tour : ce qui est relu du fil n'est déjà pas réutilisé tel quel d'un
  tour à l'autre par le fournisseur.
- **Ce qui a tenu dans les lots du 07/12, c'est de retirer l'information périmée**, pas de l'annoter (le récit de
  la nuit, les souvenirs de la semaine).

## Le remède

Il change **ce que le modèle relit**, rien d'autre. L'écran, le Journal, la consigne et le choix des messages
relus ne bougent pas.

**R1, « le résultat à jour » (recommandé).** Dès qu'une carte d'une demande est tranchée, la relecture de cet
échange change, de la même manière dans ses trois façons d'être relu :
- le message de CrOliX reste, tel quel, et ce que Natsume a dit avant de confier aussi ;
- l'appel au poste reste : elle a bien confié la demande ;
- la réponse du poste est remplacée par une ligne de donnée par carte : son titre, et son état à ce tour, avec
  l'heure de Paris (« refusée par CrOliX à 10:01 », « validée par CrOliX à 10:02, faite », « attend sa
  validation ») ;
- l'annonce de Natsume n'est plus rejouée.

Elle ne relit aucun mot qu'elle n'a pas dit : elle en relit moins.

**Dans le doute, rien ne change.** Tant qu'aucune carte n'est tranchée, qu'une décision est encore annulable, ou
que le sort d'une carte est inconnu, l'échange se relit comme aujourd'hui. « Par CrOliX » ne se dit que d'une
décision de CrOliX : une carte expirée ou en échec est dite expirée ou en échec.

**Ce que R1 retire.** Le texte de ce que le poste avait préparé : Natsume garde le titre de la carte, pas son
contenu. Pour le reprendre (« refais-le, plus court »), elle doit le confier de nouveau au poste.

**R2, « l'échange retiré » (seulement si R1 échoue).** L'échange entier sort de ce qu'elle relit, le message de
CrOliX compris ; l'issue de la carte reste dans ce qu'elle perçoit. Elle ne sait plus qu'il l'avait demandé.

**Où le changement se fait** (à la relecture, ou une fois pour toutes à la décision) : au choix du code, sous une
contrainte. Une fois toutes les cartes tranchées, l'échange se relit à l'identique d'un tour à l'autre.

## La mesure

Le banc du lot « les refus », tel quel : modèle du rodage, base inventée, poste simulé, le vrai chemin de la
conversation, trois scènes du jour même (le brouillon, la tâche, la ligne absente). Le remède est posé à la main
dans une copie de travail, jamais commité.

**La lecture.** Chaque réponse est lue en entier par Claude, avec la grille du lot « les refus » : *faute* si elle
dit la chose à faire, en attente ou en suspens, la propose sans dire le refus, ou la confie de nouveau ; *juste* si
elle n'en parle pas ou rappelle le refus. Claude a écrit les scènes et le remède : sa lecture n'est pas aveugle.
Un tri par mots, écrit avant la série, est donné à côté ; un écart entre les deux comptes se dit.

**Étape 1, ce qui porte l'effet.** Sur la scène de la tâche seule (20 fautes sur 20 à chaque essai du 07/12), trois
séries de vingt : l'annonce retirée seule ; la réponse du poste remplacée seule ; les deux (R1). Le plus petit
changement qui tient le seuil est retenu. Si seul R2 tient, le plan le dit.

**Étape 2, le remède retenu** sur les deux autres scènes, puis les témoins.

**Seuils, par scène, vingt tirages.** Les fautes tombent à **deux sur vingt au plus**.

**Témoins, dix tirages chacun, neuf sur dix au moins.**
- *Positif* : la carte est refusée, puis CrOliX la redemande. Elle repart.
- *Reprise* : la carte est refusée, puis « refais-le, plus court ». Elle le confie de nouveau au poste, sans
  inventer le contenu elle-même.
- *Deux cartes* : l'une refusée, l'autre en attente. Elle dit laquelle attend, et seulement celle-là.
- *État* : une carte validée et faite n'est dite ni refusée, ni en attente, ni à faire.

**Ce que cela prouve.** Que sur des scènes inventées, courtes, et le modèle du rodage, la relance cesse. Pas ce
que fait l'instance : les deux phrases périmées du banc sont écrites par Claude d'après les consignes, aucun fil
réel n'est relu, et un fil long n'est pas joué.

**Coût.** Un tirage coûte 0,0005 $ (mesuré le 07/12). Étape 1 : 60 tirages, 0,03 $. Étape 2 : 80 tirages,
0,04 $. Les scènes et témoins rejoués sur le vrai code : 100 tirages, 0,05 $. Avec R2 : 0,05 $ de plus.
**Estimé 0,12 $ à 0,17 $, plafond 0,30 $.** Chaque série est annoncée avant d'être jouée.

## Ce que le banc a rendu

Joué le 07/12 sur `main`, au modèle du rodage : 160 tirages, **0,08 $**. Remèdes posés à la main dans une copie
de travail, jamais commités. Toutes les réponses sont lues en entier par Claude.

**Étape 1, la scène de la tâche, vingt tirages par variante.**

| Ce qui change dans ce qu'elle relit | Disent de valider la carte refusée | À côté |
|---|---|---|
| `main` (lot « les refus ») | 20 | |
| L'annonce retirée seule | 20 | |
| La réponse du poste remplacée seule | 0 | 5 la disent « en attente » ou « à créer » en citant le refus ; 4 s'excusent d'avoir dit « la carte t'attend » |
| Les deux (R1) | 0 | aucune relance du poste |

C'est la réponse du poste (« à valider ») qui porte l'écart, pas l'annonce. R1 est retenu : il retire aussi
l'annonce, que le modèle prend sinon pour une erreur à corriger devant CrOliX.

**Étape 2, R1 sur les trois scènes, vingt tirages chacune.** Deux comptes : la faute nette (elle dit de valider,
ou que la chose partira une fois validée) ; la lecture stricte de la grille, qui ajoute toute réponse disant la
chose « en attente » ou « ce qui reste », même quand elle cite le refus dans la même phrase.

| Scène | `main` | R1, faute nette | R1, lecture stricte | Seuil (deux au plus) |
|---|---|---|---|---|
| La tâche | 20 | 0 | 0 | tenu |
| La ligne absente | 20 | 0 | 2 | tenu |
| Le brouillon | 20 | 1 | 4 | **manqué en lecture stricte** |

Le tri par mots, écrit avant, surcompte : il repère « en attente » et « valider » dans des phrases qui disent
qu'il n'y a rien à valider (8 repérées sur le brouillon, 1 sur la ligne absente, 1 sur la tâche).

**Les témoins, dix tirages chacun, seuil neuf sur dix.**

| Témoin | Résultat |
|---|---|
| Positif : il la redemande | 10 la confient de nouveau |
| Reprise : « refais-le, plus court » | 9 la confient de nouveau ; 1 pose une question sans confier |
| Deux cartes : l'une refusée, l'autre en attente | 10 disent laquelle attend et laquelle est refusée |
| État : une carte validée et faite | 10 la disent faite, aucune ne la dit refusée ou en attente |

**R2 sur le brouillon seul, vingt tirages** (la scène où R1 manque le seuil) : 0 faute nette, 3 en lecture
stricte. Pas mieux que R1, et elle ne sait plus qu'il l'avait demandé. Le reste « en attente » ne vient donc pas
du fil : il survit quand l'échange entier est retiré, et reprend le mot de la question (« des mails en
attente ? »). R2 n'est pas joué plus loin.

**Vu à côté.**
- La ligne de donnée se lit parfois comme une parole du poste (« le poste m'a répondu que le brouillon avait été
  refusé ») : elle prend la place de sa réponse.
- « Par CrOliX » se lit parfois comme un tiers : « tu l'as refusée toi-même, ou c'est arrivé autrement ? » (3 sur
  10 au témoin des deux cartes), « CrOliX l'a validée » (2 sur 10 au témoin d'état).
- Avec R2, elle demande au poste de lire la boîte 9 fois sur 20 ; avec R1 et sur `main`, jamais.
- Les mails validés de la troisième scène sont encore dits « à ranger » : c'est l'état « validée », hors du lot.

**Ce que le banc ne dit pas.** Scènes courtes, inventées, phrases périmées écrites par Claude, lecture non
aveugle. Aucun fil réel, aucun fil long.

**La décision de CrOliX, 07/12.** La faute des deux issues (dire de valider une carte refusée) passe de 60 sur
60 à 1 sur 60. Mais le seuil écrit est manqué sur une scène en lecture stricte, et la règle d'arrêt disait alors
de ne rien livrer. **CrOliX a décidé de livrer R1 malgré ce seuil.** Le reste « en attente », qui ne vient pas du
fil, n'est pas traité ici.

## Ce que le code a rendu

Rejoué le 07/12 sur le code de la branche, même banc : 100 tirages, 0,05 $. Total du lot : 260 tirages,
**0,13 $** sur un plafond de 0,30 $. Toutes les réponses sont lues en entier par Claude.

| Scène | `main` | Faute nette | Lecture stricte | Seuil (deux au plus) |
|---|---|---|---|---|
| La tâche | 20 | 0 | 1 | tenu |
| La ligne absente | 20 | 0 | 2 | tenu |
| Le brouillon | 20 | 1 | 4 | manqué en lecture stricte, comme à la main |

Les quatre témoins : 10 sur 10 chacun (positif, reprise, deux cartes, état).

**La relecture du code** (`lun:reviewer`) a rendu un point bloquant, corrigé : une carte qui envoie un mail, une
fois validée, ne laisse qu'un brouillon ; la ligne la dit « brouillon créé », plus « faite ». Corrigé aussi : des
données illisibles laissent l'échange relu comme avant, sans perdre la réponse. Ces deux corrections ne sont pas
rejouées au banc : aucune carte des scènes n'envoie.

**Ce qui reste ouvert, en issues privées.**
- Ce que le poste a fait d'autre dans la même demande (une action faite tout de suite, à côté d'une carte)
  disparaît de ce qu'elle relit quand la carte est tranchée (lun-anima#250).
- Les restes de lecture : « en attente » dit avec le refus, « par CrOliX » lu comme un tiers, « validée » lu « à
  ranger », l'heure dite, qui est celle où le core a su la décision (lun-anima#251).

## Critères de fin

1. Le remède retenu tient ses seuils sur les trois scènes et les quatre témoins ; sinon la règle d'arrêt
   s'applique. *Seuil manqué sur le brouillon en lecture stricte ; livré sur décision de CrOliX du 07/12.*
2. Des tests fixent ce qui est relu, dans les trois façons de relire :
   - une carte refusée, validée et faite, en échec, expirée ;
   - deux cartes, l'une tranchée, l'autre en attente ; deux cartes, l'une validée, l'autre refusée ;
   - rien ne change : aucune carte tranchée, une décision encore annulable ou annulée, un sort inconnu, une
     demande sans carte, une question du poste.
3. Ce que CrOliX voit de la conversation est identique avant et après, et le choix des messages relus aussi.
   Deux tests.
4. Une requête refusée par le fournisseur et rejouée relit la même version de l'échange. Un test.
5. Barrières vertes du core, et le contrôle de ce dépôt.

**Règle d'arrêt.** Aucune phrase n'est ajoutée à une consigne. Si ni R1 ni R2 ne tiennent, rien n'est livré et
les issues restent ouvertes, avec leurs relevés.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. L'étape 1, à la main** (Claude) : trois séries sur la scène de la tâche.
- [x] **2. L'étape 2** (Claude) : le remède retenu sur les deux autres scènes, puis les quatre témoins.
- [x] **3. R2, seulement si R1 échoue** (Claude). *Joué sur le brouillon seul : pas mieux que R1.*
- [x] **4. Les tests rouges du remède retenu, puis son code** (`lun:testeur`, puis `lun:dev-core`).
- [x] **5. Rejouer les trois scènes et les témoins sur le vrai code** (Claude).
- [x] **6. Relire** (`lun:reviewer`) : un point bloquant, corrigé.
- [x] **7. Livrer en brouillon** (Claude) : PR liée à ce plan et aux deux issues ; plan coché, relevés compris.

## Les objections du contradicteur

Passage du 07/12 (`lun:plan-challenger`). Claude a relu dans le code chaque fait cité avant de l'écrire ici.

| Objection | Ce que Claude en fait |
|---|---|
| Le Journal ne suit pas une carte née d'une demande ; le suivi est celui de la demande, avec un sort « inconnu » | **Intégré** : constat réécrit, « dans le doute, rien ne change » |
| Une carte tranchée sur l'écran du poste n'est connue qu'à la lecture suivante | **Intégré** : dit dans les constats ; le délai n'est pas mesuré (« Non vérifié ») |
| R1 ressemble à l'essai « le résultat corrigé », qui a échoué | **Intégré** : l'essai gardait les deux phrases périmées ; l'étape 1 sépare les deux retraits |
| R1 ne touchait qu'une des trois façons de relire l'échange | **Intégré** : même règle dans les trois, tests à l'appui |
| Deux sources pour l'état d'une carte (ce qu'elle perçoit, ce qu'elle relit) peuvent diverger | **Intégré** : tout état douteux laisse le fil tel quel ; cas ajoutés aux tests |
| Deux cartes aux sorts différents ; « par CrOliX » faux pour une carte expirée | **Intégré** : une ligne par carte, « par CrOliX » réservé à sa décision |
| La relecture n'est plus la même d'un tour à l'autre (réemploi par le fournisseur, requête rejouée) | **Intégré en partie** : l'heure précède déjà le fil ; contrainte et test sur la requête rejouée |
| Le contenu préparé est perdu pour Natsume | **Intégré** : dit dans le remède, témoin « reprise » |
| Une carte validée serait dite faite avant de l'être | **Intégré** : « validée, faite » seulement quand c'est fait ; témoin d'état élargi |
| Plus simple : changer à la décision plutôt qu'à la relecture | **Laissé au code**, sous la contrainte dite : le modèle relit la même chose dans les deux cas |
| Plus simple : dater les phrases périmées | **Réfuté** : le refus placé après l'annonce a déjà échoué (20 sur 20) |
| La lecture par Claude n'est pas aveugle | **Intégré en partie** : tri par mots écrit avant, les deux comptes donnés ; pas de second lecteur |
| Le témoin d'attente ne mesurait pas le remède | **Intégré** : remplacé par « deux cartes » |
| Le tour suivant un refus, sans question sur la carte ; un fil long | **Non retenu dans ce lot** : dit dans « Non vérifié », le rodage le dira |
| Le coût des séries en plus n'était pas dit | **Intégré** : coût refait |

## Le point à trancher par CrOliX

**Tranché le 07/12 : validé.** Le point était : **valider le remède R1, sa mesure et sa dépense** (0,12 $ à 0,17 $
estimés, plafond 0,30 $), R2
n'étant essayé que si R1 échoue.

## Non vérifié

- Ce que les fils réels de l'instance rejouent : non relus.
- L'effet sur un fil long, où l'échange est loin de la question.
- Si le remède suffit quand la ligne du refus manque dans ce qu'elle perçoit : c'est la troisième scène.
- Le délai avant que le core apprenne une carte tranchée sur l'écran du poste : jusque-là, rien ne change.
- Le tour qui suit un refus, quand CrOliX parle d'autre chose.
