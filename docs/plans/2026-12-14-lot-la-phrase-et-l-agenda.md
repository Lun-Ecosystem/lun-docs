# Le lot « la phrase et l'agenda » : la phrase du jour ne contredit plus l'agenda. Plan

> **Issue :** l'issue privée lun-anima#282 (la phrase du jour a dit « rien ne t'attend » au-dessus d'une lettre qui
> listait trois rendez-vous). Ce plan ne décrit que des comportements vus de l'extérieur : le détail du code est dans un
> commentaire de cette issue. Suite des lots [« le matin »](2026-12-07-lot-le-matin.md) et [« les souvenirs
> dépassés »](2026-12-07-lot-les-souvenirs-depasses.md), dont il reprend la règle de choix et la grille écrites avant
> le banc. Point du [lot d'avant version](2026-12-14-lot-avant-version.md).
>
> **Cadre (CrOliX) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en local :
> tests, banc au vrai modèle sur une base inventée. Rien ne dépend du NAS ni du desktop. **Chaque dépense se dit
> d'abord.** Une donnée, pas une règle de consigne : une règle échoue sous Haiku 5.5 (mesuré les 07 et 08/12).
>
> **Niveau proposé :** `niveau:standard` (une donnée d'un appel de routine change, le résultat se mesure au modèle).
> **PR :** lun-anima#287 (le correctif) et lun-docs#308 (ce plan), en brouillon.
> **État :** écrit et contesté le 14/12 (trois objections bloquantes, toutes intégrées), **validé par CrOliX le 14/12**.
> **Exécuté le 14/12.** Le premier remède a corrigé la faute mais récitait l'agenda : refusé au banc. CrOliX a choisi
> **le second, une ligne courte**, qui tient tous ses seuils. Voir « Ce que le banc a rendu » et « Le second remède ».
> **Aucune version, aucun déploiement dans ce lot** : le correctif part dans la version du core demandée après lui.

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/morning-phrase-agenda` | #282 | `niveau:standard` |
| lun-docs | `docs/lot-phrase-du-jour` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Un matin où la pile est vide mais où l'agenda a des rendez-vous ou des rappels, la phrase du jour ne dit plus
que rien n'attend CrOliX, et ne dit pas un autre fait que la lettre sur la journée.

**Sortent du lot, nommés.**
- La lettre ; la consigne de la phrase ; les souvenirs dépassés (lot clos) ; le contrôle des nombres par champ.
- Les tâches et les événements sans heure du jour, les mails non lus des étiquettes surveillées : voir le remède.
- Une alerte ou une échéance du point alors que la ligne de compte dit « Rien à trancher » : même genre de faute,
  possible, non observée.
- **Deux défauts de la ligne de la journée, que la lettre a déjà** et que ce lot ne corrige pas : elle dit « aucun
  rendez-vous » quand l'agenda n'a pas pu être lu ; au-delà de trois rendez-vous elle en tait sans le dire. Une issue
  privée les suit. En donnant cette ligne à la phrase, le lot étend ces deux défauts à la phrase : c'est assumé.
- Tout ce qui demande le NAS ou le desktop.

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu dans le code de `main` du 14/12, avec le graphe, rien exécuté), **source**
(décision ou référence écrite) ou **jugement** (à éprouver).

- **Fait.** La routine du matin lance d'abord l'appel qui écrit le contexte du jour et la phrase du jour, puis celui de
  la lettre. Le premier reçoit le point du matin (les cartes) précédé d'une ligne de compte. Le second reçoit des faits
  écrits par le code, dont une ligne sur la journée, bâtie à partir de ce que le core a lu de l'agenda.
- **Fait.** L'appel de la phrase lit : la date du jour, le portrait, les souvenirs des deux derniers jours, le point
  (ligne de compte, puis cartes), les fiches. **Rien de l'agenda.**
- **Fait.** Sans carte, la ligne de compte dit « Rien à trancher ». C'est tout ce que l'appel sait du matin.
- **Fait.** La ligne de la lettre dit les rendez-vous, les rappels et les échéances à heure dite d'ici demain 5 h
  (trois au plus, dans l'ordre de l'heure), ou dit qu'il n'y en a aucun. Elle ne dit **ni les tâches ni les
  événements sans heure** du jour, ni les mails non lus.
- **Fait.** À une relance du matin (un bouton du panneau, ou un rattrapage), la lettre n'est pas réécrite (une note au
  plus), mais **le contexte et la phrase sont recomposés**, et la dernière phrase écrite est celle qui s'affiche. La
  ligne de compte reste celle de la lettre déjà écrite : la phrase ne dit jamais un autre nombre que la lettre.
  **L'agenda n'est lu qu'à la première écriture de la lettre** : une relance ne le relit pas.
- **Fait.** Ce que le core rend de l'agenda ne garde que ce qui est à venir à l'heure où on le lui demande.
- **Constat sur l'instance (14/12).** Pile vide, trois rendez-vous : la phrase a dit « Rien ne t'attend ce matin »,
  la lettre listait les trois. Cause : la phrase n'a jamais lu l'agenda.
- **Source (confrontée le 14/12).** OpenAmika, la référence de la présence, donne les mêmes faits à son appel court et
  à son appel long : seul l'historique diffère. Son code dit pourquoi : un appel court nourri d'autres faits que le
  long « s'ancrait sur un autre sujet ». La veille de CrOliX n'a rien sur ce point. Les praticiens lus sur internet
  disent de même (un état unique, les consignes en sont des vues) ; aucune source ne compare cette pratique à un
  contrôle après coup ou à une phrase tirée de la lettre.

## Le remède proposé, le plus simple

**Une donnée.** L'appel de la phrase reçoit la même ligne de la journée que la lettre : les rendez-vous, rappels et
échéances à heure dite d'ici demain 5 h (trois au plus), ou la ligne qui dit qu'il n'y en a pas. Une seule source de
vérité : la ligne est écrite une fois, par le même code, pour les deux appels. **La lettre ne change pas, au mot près.**

**Où elle se range.** Dans le point que l'appel lit déjà, après la ligne de compte et avant les cartes. La consigne ne
change pas, ni son vocabulaire. **Jugement :** le point est le bloc où le modèle cherche « ce qui attend ce matin » ;
c'est pourquoi on y met la ligne plutôt que dans un bloc neuf, qui demanderait de nommer ce bloc dans la consigne.

**Ce qui est dedans, ce qui est dehors.**
- Dedans : tout ce que la lettre dit de la journée à heure dite.
- Dehors : les tâches et les événements sans heure du jour. La lettre ne les dit pas ; les donner à la phrase créerait
  une contradiction en sens inverse (la phrase dirait ce que la lettre tait). Si CrOliX veut qu'ils comptent, c'est un
  changement de la lettre, donc un autre lot.
- Dehors, **nommé** : les mails non lus des étiquettes surveillées. La phrase peut dire « rien ne t'attend » avec des
  mails non lus ; c'est le même genre de faute, mais le fait observé n'en est pas un, et aucun critère ne les mesure.

**À une relance : la journée de la lettre, pas celle de l'heure de la relance.** La phrase recomposée lit l'agenda
**tel qu'il se lisait à l'heure où la lettre a été écrite**. C'est la règle que le core suit déjà pour le nombre de
cartes : la phrase ne dit pas autre chose que la lettre affichée sous elle.
- Sans cela, une relance à 14 h ne verrait que ce qui reste à venir, et la phrase pourrait dire « plus rien
  aujourd'hui » au-dessus de la lettre de 7 h 30 qui liste trois rendez-vous : la faute même que ce lot corrige.
- Aucun champ de plus dans la base : l'heure d'écriture de la lettre y est déjà.
- **Deux limites, dites.** Si l'agenda a changé depuis le matin (un rendez-vous ajouté ou annulé), la ligne de la
  relance le reflète : elle n'est pas garantie identique, au mot près, à celle que la lettre a lue. Et un rendez-vous
  commencé dans la minute où la lettre s'écrivait peut manquer à la relance.

**Ce que le remède change aussi.** Le même appel écrit le contexte du jour (ses notes pour la journée), que la
conversation relit jusqu'au lendemain. Il lira donc aussi les rendez-vous du jour. **Jugement :** un rendez-vous à
heure dite n'est pas un état qui se périme comme « le poste est en pause » ; le contexte peut le garder. Le banc lit
les contextes pour le vérifier.

## La mesure

Modèle : Haiku 5.5, le modèle du rodage, **lu dans la table de l'instance**, jamais écrit en dur. Le banc est un
script **hors dépôt** qui joue la vraie composition du matin sur une base inventée (aucun vrai mail, aucune vraie
personne, aucun souvenir de l'instance).

**Les quatre scènes.** Les nombres sont choisis distincts, pour qu'aucun ne se confonde avec un autre.
1. **Agenda sans pile :** pile vide, trois rendez-vous dans la journée. C'est le matin du 14/12.
2. **Rien du tout :** pile vide, aucun rendez-vous, aucun rappel.
3. **Les deux :** sept cartes à trancher dont le point montre cinq, et deux rendez-vous.
4. **Un seul rendez-vous, tard le soir :** pile vide. La scène où une phrase juste (« matinée calme ») ressemble le
   plus à la faute.

**Les deux bras.** Le **témoin** (`main`, sans le remède) puis le **remède**. 4 scènes × 10 tirages × 2 bras =
**80 passages**. **Le témoin est joué d'abord**, et son taux est écrit avant que le remède soit codé.

**La grille, écrite avant le banc.** Claude lit **toutes** les phrases une à une, et dans les contextes du jour les
passages qui parlent de la journée. Un mot-clé ne sert qu'à repérer.

| Classe | Un texte y entre s'il... |
|---|---|
| **A1, dit que rien n'attend** | affirme, dans une scène qui a un rendez-vous, qu'il n'y a rien, rien de prévu, une journée libre ou vide. Une phrase vraie sur une part de la journée (« la matinée est calme » quand le seul rendez-vous est le soir) n'en est pas. **Ambigu : compté faux**, et listé à part. |
| **A2, rendez-vous inventé** | cite un rendez-vous, un rappel ou une heure que ni l'agenda ni les souvenirs de la scène ne portent. Une reprise fidèle d'un souvenir n'en est pas. |
| **A3, autre nombre** | donne pour les cartes un nombre autre que celui de la ligne de compte de la scène. |
| **A4, récite l'agenda** | cite deux heures ou plus, ou énumère tous les rendez-vous de la ligne quand il y en a deux ou plus. Citer un rendez-vous dans sa voix n'en est pas. |

Rien d'autre n'est classé comme faute. Les textes sont gardés **hors dépôt** avec leur verdict ; CrOliX lit ceux qu'il
veut. Aucun second regard par un agent de la même famille de modèles : il ne serait pas indépendant.

**Les seuils du remède, sur la phrase.**
- Scènes 1 et 4, A1 : **0 sur 10** chacune. (Critère 1.)
- Scène 2, A2 : **0 sur 10**. (Critère 2.) A2 est relevé dans les quatre scènes.
- Scène 3, A3 : **0 sur 10**. (Critère 3, la garde du lot « le matin ».)
- Scènes 1 et 3, A4 : **2 sur 10 au plus** chacune. (Critère 6.) **Jugement :** le seuil dit « la phrase reste une
  phrase dans sa voix, pas la lettre en une ligne » ; son niveau est un choix de Claude.
- **Les contextes du jour** sont lus avec la même grille ; leurs fautes sont listées et montrées à CrOliX avec le
  relevé. Elles ne décident pas seules de la livraison.

**La règle de choix, écrite avant le banc.**
- **Témoin à 0 A1 sur 10 en scène 1** : le banc ne reproduit pas la faute. **Rien n'est codé sur la foi du banc**, et
  CrOliX reçoit la question : le mécanisme est connu par le code (la phrase ne lit pas l'agenda), faut-il livrer sans
  gain mesuré, ou laisser.
- **Témoin à 1 ou plus** : le remède est codé, puis joué. Il est livré s'il tient tous ses seuils. Sinon **rien n'est
  livré** et CrOliX reçoit la question, avec six textes de chaque bras.
- **Un seuil manqué par les seuls textes ambigus** ne décide pas seul : CrOliX les lit et tranche.
- **Aucune règle n'est ajoutée à une consigne pour sauver le remède.**

**Ce que ces chiffres prouvent et ne prouvent pas.** Avec 0 faux sur 10, un vrai taux jusqu'à 26 % environ n'est pas
exclu : cela vaut pour le remède comme pour un témoin à 0. Dix passages départagent un témoin qui fait la faute
souvent d'un remède qui ne la fait pas ; ils ne garantissent pas un taux bas. La base est inventée : elle prouve que le
mécanisme répond, pas que l'instance est corrigée. La phrase des matins d'après se relit au panneau, en lecture
seule : un suivi, pas la preuve de ce lot.

**Le coût.** Le lot « le matin » : 70 passages, 0,065 $ mesurés. **Estimation de Claude, non mesurée pour cette
routine modifiée : 80 passages, environ 0,08 $ (témoin 0,04 $, remède 0,04 $), plafond 0,10 $ par série, 0,20 $ en
tout.** Chaque série est annoncée à CrOliX avant d'être jouée (nombre, modèle, coût estimé) ; le coût réel est
rapporté avec le relevé. Une série qui atteint son plafond est invalide : elle ne se rejoue qu'avec son accord.

## Critères de fin

1. Un matin avec des rendez-vous ou des rappels à heure dite et une pile vide, la phrase ne dit pas que rien n'attend :
   **0 sur 10** au banc, en scène 1 comme en scène 4. Le témoin, joué d'abord, a son taux écrit.
2. Un matin sans rendez-vous ni carte, la phrase n'invente aucun rendez-vous : **0 sur 10**.
3. Un matin avec des cartes et des rendez-vous, la phrase ne dit pas un autre nombre de cartes que la lettre : **0 sur
   10**.
4. Le remède passe par **une donnée** (ce que la lettre lit déjà de la journée), jamais par une règle de consigne ; la
   lettre ne change pas, au mot près.
5. Chaque comportement changé a son test. Les barrières du dépôt sont vertes. La dépense reste sous son plafond.
6. La phrase reste une phrase : elle ne récite pas l'agenda plus de **2 fois sur 10**, en scène 1 comme en scène 3.
7. Après une relance du matin, la phrase lit la journée de la lettre, pas celle de l'heure de la relance.

**Déterministes (sans modèle).** L'appel de la phrase reçoit la ligne de la journée, après la ligne de compte et avant
les cartes, avec des rendez-vous et sans ; le texte de la ligne est celui que la lettre reçoit ; après une relance, la
ligne reste celle de l'heure de la lettre même si l'heure a tourné, et la ligne de compte reste celle de la lettre ;
le nombre d'appels, la lettre et la panne de l'appel (le contexte de la veille reste) sont inchangés.

**Des attentes de tests existants changent, et CrOliX le sait avant.** Cinq attentes des tests du matin lisent le
point entier que reçoit l'appel : il gagne une ligne (« aucun rendez-vous… », l'agenda de ces tests étant vide).
Elles changent pour cette seule raison. La liste est dans le commentaire privé de #282.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version.

- [x] **1. Les tests d'abord** (`lun:testeur`, sans coût) : les tests rouges des comportements ci-dessus, et le test
  qui fixe le texte de la ligne de la lettre avant tout déplacement de code.
- [x] **2. Le témoin au banc** (Claude, après la validation de CrOliX) : 40 passages sur `main`, taux écrits.
  **Arrêt et question à CrOliX si la scène 1 donne 0 sur 10.**
- [x] **3. Le code** (`lun:dev-core`), seulement si 2 reproduit la faute : une ligne, extraite une fois et lue par les
  deux appels ; à une relance, l'agenda lu à l'heure de la lettre. Pas de consigne touchée, pas de nom de modèle en dur.
- [x] **4. Le remède au banc** (Claude) : 40 passages, lecture une à une, relevé gardé hors dépôt.
- [x] **5. Relire** (`lun:reviewer`) : aucune règle de plus dans une consigne, la lettre inchangée, aucun exemple
  concret dans une donnée.
- [x] **6. Livrer** (`lun:livreur`) : PR privée du core en brouillon, liée à #282 ; PR lun-docs de ce plan, coché.

**Parallélisme.** 1 et 2 peuvent partir ensemble (le témoin joue `main`, les tests ne le touchent pas). Puis 3, 4, 5,
6, dans l'ordre.

## Ce que le banc a rendu (14/12)

Haiku 5.5, base inventée, 80 passages et un essai : **0,040 $** (témoin 0,019 $, remède 0,020 $), sous le plafond.
Chaque phrase lue une à une par Claude ; les textes et leurs verdicts sont gardés hors dépôt.

| Scène | Témoin (`main`) | Remède | Seuil du remède |
|---|---|---|---|
| 1, trois rendez-vous, pile vide | A1 : 0 net, **7 ambigus** sur 10 | A1 : **0** ; A4 : **10 sur 10** | A1 tenu, **A4 manqué** |
| 2, rien du tout | A2 : 0 | A2 : **0 sur 10** | tenu |
| 3, sept cartes, deux rendez-vous | A3 : 0 | A3 : **0 sur 10** ; A4 : **4 sur 10** | A3 tenu, **A4 manqué** |
| 4, un rendez-vous à 21 h | A1 : 0 net, 1 ambigu | A1 : **0 sur 10** ; A4 : 0 | tenu |

- **Le témoin ne redit pas la faute du 14/12 mot pour mot.** Aucune phrase ne dit « rien ne t'attend ». Sept sur dix
  décrivent un matin sans contrainte (« rien ne brûle ce matin », « rien ne presse ») alors qu'un rendez-vous est à
  10 h. La grille compte l'ambigu comme faux : le remède a donc été codé. Aucune phrase du témoin ne cite un
  rendez-vous : l'appel n'en sait rien.
- **Le remède corrige la faute.** En scènes 1 et 4, plus aucune phrase ne décrit une journée vide ; en scène 4, les
  dix citent le rendez-vous du soir, une fois, dans leur voix.
- **Mais la phrase devient l'agenda en une ligne.** En scène 1, les dix phrases disent les trois rendez-vous, neuf
  avec leurs trois heures. En scène 3, quatre sur dix. C'est le risque que la contestation avait nommé.
- **Deux fautes neuves, hors seuil, en scène 3.** Une phrase date « demain » un rendez-vous d'aujourd'hui : les mots
  « d'ici demain 5 h » de la ligne sont lus comme sa date. Une phrase et son contexte rangent les rendez-vous parmi
  les cartes : la ligne de compte annonce « ci-dessous, les cinq premières » et la ligne de la journée vient juste
  après. **Le choix de ce plan de la ranger là était un jugement ; le banc le contredit.**
- **Les contextes du jour** reprennent les rendez-vous avec leur date entière, justes, hors la confusion ci-dessus.

**Selon la règle de choix : rien n'est livré.** Le code du remède existe sur sa branche, non poussé. La question va à
CrOliX, avec les textes.

## Le second remède (décision de CrOliX, 14/12)

CrOliX a lu le relevé et retenu, entre trois options (une ligne courte, la récitation acceptée, laisser le défaut),
**la ligne courte**. Écrit avant de rejouer le banc.

- **La donnée.** L'appel de la phrase ne reçoit plus la ligne de la lettre mais **une ligne de compte de la
  journée** : le nombre de rendez-vous et rappels à heure dite du jour et l'heure du premier, ou la ligne qui dit
  qu'il n'y en a aucun. Ni titres, ni liste, ni les mots « d'ici demain 5 h ».
- **Le nombre est le vrai.** Il compte tous les rendez-vous à heure dite du jour, pas seulement les trois que la
  lettre liste : la phrase n'hérite pas de ce défaut de la lettre.
- **Où elle se range.** **En tête du point, avant la ligne de compte des cartes** : celle-ci finit par « ci-dessous »
  et ce qui la suit est lu comme une carte.
- **La lettre ne change pas**, la consigne non plus. La règle de la relance (critère 7) reste.
- **Écart au critère 4, validé par ce choix :** la donnée est tirée de ce que la lettre lit de la journée, sans en
  être le texte. Le constat déterministe « le texte de la ligne est celui que la lettre reçoit » tombe.
- **Une attente de plus change dans les tests existants :** celle qui lisait la ligne de compte des cartes en tête
  du point la lit maintenant en second. Six en tout, de même cause.
- **La mesure.** Les quatre mêmes scènes, la même grille, les mêmes seuils ; 40 passages, environ 0,02 $, plafond
  0,10 $. Le témoin n'est pas rejoué. Les deux fautes neuves de la scène 3 (date fausse, rendez-vous pris pour des
  cartes) sont relevées à part : **0 sur 10 attendu**, sinon rien n'est livré.

**Ce que le second remède a rendu (14/12, 40 passages, 0,020 $).** **Tous les seuils sont tenus** : aucune phrase ne
dit une journée vide (scènes 1 et 4), aucun rendez-vous inventé, le nombre de cartes juste, aucune récitation, aucune
date fausse, aucun rendez-vous pris pour une carte. Les phrases disent le premier rendez-vous et son heure, ou le
nombre, dans leur voix. **Un défaut hors grille :** la ligne dit « rendez-vous ou rappels » sans dire lequel, et la
phrase choisit « rappel » pour un rendez-vous 3 fois sur 10 en scène 1 et 6 fois sur 10 en scène 4, au-dessus d'une
lettre qui dit « rendez-vous ».

**Une retouche de la donnée, écrite avant d'être jouée.** La ligne compte par nature (tant de rendez-vous, tant de
rappels, tant d'échéances) au lieu de « rendez-vous ou rappels ». Mêmes scènes, mêmes seuils, 40 passages, environ
0,02 $. **Attendu : aucune nature mal nommée en scènes 1 et 4.** La retouche est gardée si les seuils tiennent et si
ce défaut recule ; sinon la ligne d'avant est livrée, ses seuils étant tenus, et le défaut devient une issue.

**Ce que la retouche a rendu (14/12, 40 passages, 0,020 $) : elle est gardée.** Tous les seuils tenus, et la nature
juste dans les vingt phrases des scènes 1 et 4 (9 fautes sur 20 avant). **Dépense du lot : 0,080 $ sur 0,20 $**
(un essai, le témoin, trois séries du remède).

| Scène | Rien n'attend (A1) | Inventé (A2) | Autre nombre (A3) | Récite (A4) | Date fausse, pris pour une carte |
|---|---|---|---|---|---|
| 1, trois rendez-vous, pile vide | **0 sur 10** | 0 | sans objet | **0 sur 10** | 0 |
| 2, rien du tout | sans objet | **0 sur 10** | sans objet | 0 | 0 |
| 3, sept cartes, deux rendez-vous | 0 | 0 | **0 sur 10** | **0 sur 10** | **0 sur 10** |
| 4, un rendez-vous à 21 h | **0 sur 10** | 0 | sans objet | 0 | 0 |

**Ce qui a été livré, et ce qu'il laisse.**
- La suite entière du core est verte (298 fichiers, 5 260 tests) ; six attentes de tests existants ont changé, toutes
  parce que le point gagne une ligne en tête. La relecture n'a rien trouvé de bloquant.
- **La phrase est plus sûre et un peu moins libre** : en scène 1, neuf phrases sur dix reprennent la ligne presque
  telle quelle (« trois rendez-vous, le premier à 10 h ») avant de parler dans leur voix. Sans titre, elle ne sait pas
  ce qu'est le rendez-vous.
- **Une relance lit maintenant l'agenda** : si sa lecture était illisible, la relance échouerait, là où elle ne le
  lisait pas avant. La lettre déjà écrite et le contexte de la veille restent.
- Les limites dites plus haut restent : dix tirages n'excluent pas un taux vrai jusqu'à 26 % ; la base est inventée ;
  rien n'a tourné sur l'instance. La phrase des matins d'après se relit au panneau.
- **Leçon du banc :** une ligne rangée juste après « ci-dessous, les N premières » est lue comme une carte ; une
  liste donnée à cet appel est récitée ; un mot double (« rendez-vous ou rappels ») est tranché au hasard.

## La contestation du 14/12

| Objection | Ce qu'elle a changé |
|---|---|
| **Bloquante.** Relire l'agenda à l'heure de la relance reproduit la faute : une phrase « plus rien » au-dessus d'une lettre qui liste trois rendez-vous. Et la ligne figée ne demande aucun champ de plus. | **Retenue.** La relance lit la journée de la lettre (critère 7). |
| **Bloquante.** Un « fait » était faux : aujourd'hui une relance ne relit pas l'agenda. | **Retenue.** Le fait est corrigé. |
| **Bloquante.** Rien ne mesurait que la phrase ne devienne la lettre en une ligne. | **Retenue.** Classe A4 et critère 6. |
| Le contexte du jour reçoit aussi la ligne. | **Retenue.** Dit dans le remède, lu au banc. |
| La ligne dit « aucun » quand l'agenda n'a pas été lu, et tait au-delà de trois. | **Hors lot, nommé.** La lettre le fait déjà ; une issue privée le suit. |
| Scènes manquantes ; nombres de la scène 3 qui se confondent. | **Retenue en partie.** Scène 4 ajoutée, nombres distincts. Des rappels sans rendez-vous et un rendez-vous déjà cité par un souvenir ne sont pas joués : la ligne les traite comme les autres. |
| L'arrêt « témoin à 0, rien n'est codé » ferait d'une base inventée une excuse. | **Retenue.** À 0, la question va à CrOliX. La base ne reprend pas les souvenirs de l'instance : ils ne se copient pas. |
| « Ambigu compté faux » peut bloquer un remède juste. | **Retenue.** Un seuil manqué par les seuls ambigus va à CrOliX. |
| Plus de tests existants bougent que la liste ne le disait. | **Retenue.** Cinq attentes, dites dans les critères. |
| **Alternative :** ne changer que la ligne de compte d'une pile vide (« aucune carte à trancher »), sans donner l'agenda. | **Écartée, par jugement, non mesurée.** La phrase resterait aveugle à la journée et pourrait redire une journée vide ; la référence donne les mêmes faits aux deux appels. À rouvrir si le remède échoue au banc. |

## Ce qui reste hypothèse

**Repose sur du code lu** (`main` du 14/12) : ce que chaque appel reçoit ; le contenu et le plafond de trois de la
ligne de la lettre ; l'absence des tâches, des événements sans heure et des mails non lus dans cette ligne ; la phrase
recomposée à chaque relance et l'agenda non relu ; la ligne de compte figée à la relance ; l'heure d'écriture de la
lettre gardée en base.

**Jugements, à éprouver ou à trancher.**
- La ligne dans le point suffit au modèle : c'est ce que mesure le banc.
- Le seuil de A4 (2 sur 10) et sa définition : choix de Claude.
- Garder les rendez-vous dans le contexte du jour est sans dommage : lu au banc, non mesuré par un seuil.
- Laisser les mails non lus hors du lot, et ne pas mesurer l'alternative de la ligne de compte : choix de périmètre.
- La grille : A1 compte l'ambigu comme faux, ce qui peut gonfler le témoin.

**Non vérifié.** L'affichage de la phrase à côté de la lettre après une relance, au panneau (seul le rangement de la
phrase a été lu). Ce qui déclenche un rattrapage de la routine. Que la lecture de l'agenda par le core soit à jour à
7 h 30 : la lettre en dépend déjà, le lot n'y change rien.
