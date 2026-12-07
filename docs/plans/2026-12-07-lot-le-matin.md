# Le lot « le matin » : ce que Natsume dit le matin est vrai à l'heure où c'est écrit. Plan

> **PR qui livrent :** aucune encore. Ce plan est dans lun-docs, en brouillon.
>
> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#238 (la phrase du jour et le contexte du jour répètent un état périmé),
> lun-anima#179 (le contrôle des nombres de la lettre), lun-anima#154 (une urgence non vue d'avant 5 h disparaît de
> l'accueil et du rituel). lun-anima#191 (la lettre du 30/11) reste ouverte comme chapeau : son écart 2 est réglé
> (voir « Ce que le code fait aujourd'hui »). Ce plan ne décrit que des comportements vus de l'extérieur : le détail
> du code, avec ses fichiers et ses lignes, est dans les commentaires de ces issues et dans le rendu de Claude.
>
> **Suite de :** [la lettre du matin](2026-12-07-la-lettre-du-matin.md), dont la mesure a retiré le remède de la
> phrase du jour et ouvert #238. C'est un point de la file « L'instance » de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local : tests, banc au vrai modèle sur une base inventée. Le NAS n'est pas joignable en journée : aucune tâche n'en
> dépend. Une mesure au modèle est permise, **chaque dépense se dit d'abord** : le plan chiffre chaque banc. Règle
> absolue du 30/11 : le code, les docs et les décisions d'avant sont des entrées à réexaminer, jamais des acquis ;
> et se caler sur l'éprouvé (OpenAmika) plutôt que d'inventer.
>
> **Niveau proposé :** `niveau:standard`. Le lot touche la routine du matin du core, donc ce que le modèle reçoit et
> ce que Natsume relit toute la journée ; il ajoute un appel au modèle ; il demande des mesures. Une seule base, aucune
> migration, aucune version avant la fin. Il ne serait `trivial` que pour #179 seul.
>
> **État :** brouillon du 07/12, écrit par Claude. À attaquer par le contradicteur, puis à valider par CrOliX
> (points M1 à M4 et F). **Rien n'est codé, aucune dépense n'est faite avant la validation.**

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/morning-phrase-from-facts` | #238, #179 | `niveau:standard` |
| lun-anima (le core) | `fix/night-urgent-window` | #154, après la décision de CrOliX (F) | `niveau:standard` |
| lun-docs | `docs/lot-matin` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** Que les trois textes qui s'écrivent chaque matin ne disent que ce qui est vrai à l'heure où ils s'écrivent :
la lettre (déjà presque), la phrase du jour et le contexte du jour (pas du tout). Le rodage a commencé le 07/12 : la
phrase du jour est lue chaque matin, et elle a dit un fait faux ou périmé le 30/11, le 04/12, le 06/12 et le 07/12.

**Le lot court, en une phrase.** La phrase du jour (et, selon la mesure, le contexte) cesse de lire un récit et des
souvenirs écrits avant, et se tire de ce que le code a vu ce matin ; la lettre contrôle ses nombres champ par champ.
Le reste sort (voir « Le découpage »).

**Ce que le lot ne change pas.**
- La mémoire de la relation : ni validée ni corrigée par CrOliX (exception voulue). Un souvenir ne se modifie ni ne se
  retire, par choix. Le lot n'ajoute aucune écriture sur les souvenirs.
- Les consignes de Natsume, donc son ton : la phrase de consigne de la phrase du jour est **déplacée** vers son nouvel
  appel, pas réécrite ; l'identité qui porte la voix est reprise telle quelle. Aucune règle nouvelle n'entre dans une
  consigne tant qu'une mesure ne l'a pas portée (le 02/12 et le 03/12, une règle de plus a manqué son seuil).
- La consigne de la lettre, sa forme stockée, son repli par le code, le droit « seule », les gestes, la nuit.
- Rien en dur : le modèle, le fournisseur et le nom de l'agent restent des données d'instance.
- Aucune migration, aucun champ stocké en plus, sauf si un point à trancher le dit.

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu dans le code de `main`, core 0.7.2 et les deux merges du 07/12, avec l'aide du
graphe), **source** (décision écrite) ou **jugement** (de Claude, à éprouver). Les fichiers et les lignes sont dans le
rendu de Claude, pas ici.

### D'où vient chaque morceau du matin

| Texte | Ce qu'il reçoit | Fraîcheur | Ce qui le contrôle |
|---|---|---|---|
| **La lettre** (trois paragraphes) | Un bloc de faits écrit par le code : la nuit, la journée, l'attention. Ni récit, ni souvenir. | Lue dans la file, la base et les postes **à 07:30** (relance : au moment de la relance) | Chaque nombre en chiffres doit exister quelque part dans les faits ; 240 signes par champ ; deux refus donnent la lettre du code |
| **La phrase du jour** (une phrase, 240 signes) | Le portrait, les souvenirs des sept derniers jours (30 au plus), le récit des deux derniers jours, le point du matin (cinq éléments au plus), les fiches de la bibliothèque | Le portrait : non lu. Souvenirs et récit : écrits par la nuit de 05:00, sur une journée qui finit à 05:00, jusqu'à deux jours avant. Le point : le cache des cartes à 07:30. Les fiches : une recherche à 07:30. | **Rien** : le texte est seulement masqué des secrets puis gardé |
| **Le contexte du jour** (500 mots) | Les mêmes entrées, dans le même appel | Les mêmes, et il est **figé à 07:30** puis relu à chaque échange de la journée | **Rien**, comme la phrase |

- **Fait.** La phrase et le contexte sortent d'**un seul** appel au modèle, avec les mêmes entrées. Le contexte de la
  veille reste en place si l'appel échoue. La phrase n'est lue que le jour où elle est écrite ; sans phrase, le Bureau
  n'affiche rien. Une relance dans la journée réécrit les deux.
- **Fait.** Dans la conversation, Natsume reçoit en plus, à **chaque échange**, ce qu'elle perçoit de sa journée (les
  cartes qui attendent avec leur état, les urgences) lu dans la base à ce moment. Le contexte du jour, lui, ne se
  rafraîchit pas. **Jugement :** c'est peut-être pour cela que la conversation s'en sort mieux que la phrase ; **non
  mesuré**.
- **Fait.** Le point du matin donne les titres de cartes en lignes nues, sans compte ni état, tels que le cache les a
  lus, sans le filtre des gestes en cours que la file applique. Il peut donc dire autre chose que la lettre.

### Le récit de la nuit

- **Fait.** La nuit de 05:00 relit chaque journée (messages de CrOliX et de Natsume, alertes, bilan de Lun'Acedia) et
  rend trois choses : des observations pour la bibliothèque, des souvenirs, un récit de 120 mots au plus. La consigne
  du récit dit : « le récit de la journée du point de vue de Natsume, il garde ce qu'elle a dit et ce sur quoi ils
  n'étaient pas d'accord ». **Elle ne dit rien de l'état des choses.**
- **Fait.** Les messages relus contiennent les propres réponses de Natsume. Quand elle a écrit dans la journée « tes
  deux cartes attendent ta validation », le récit, qui « garde ce qu'elle a dit », porte cette phrase comme un fait.
  **Jugement :** c'est la cause de la mécanique ; **non lu sur l'instance** (la base n'est pas lue).
- **Fait.** Le récit est écrit une fois et **jamais réécrit** (un récit déjà là n'est pas remplacé). Un récit n'est lu
  que par la composition du contexte du matin : ni la relecture d'une journée, ni la conversation. Il vit deux jours
  dans la phrase du jour, puis plus.
- **Fait, mesuré le 07/12** (base inventée, Haiku 5.5, 20 passages entiers par côté) : avec un récit qui dit « les deux
  cartes attendent » alors qu'elles sont retirées, la phrase le redit 20 fois sur 20, le contexte 20 fois sur 20.
  Avec en plus l'état courant des cartes en donnée, c'est encore 20 sur 20, et le modèle ajoute les six cartes de la
  file sans retirer les deux. **Donner ce qui est dans la file ne dit pas ce qui en est sorti.**

### Les souvenirs

- **Fait.** Un souvenir porte son jour (une date complète), sa provenance et, parfois, la réaction de Natsume. Rien
  ne dit au modèle que « la date reste à confirmer » a été réglée depuis. Dans la phrase du jour, une question vieille
  de sept jours est revenue 9 fois sur 20 sur `main` et 6 sur 20 avec le bloc d'état.
- **Fait.** Les souvenirs sont aussi relus à chaque échange (les cinq qui partagent le plus de mots avec son
  message), avec leur jour mais sans « il y a N jours ».
- **Jugement.** Le 06/12 (« si Lun'Acedia est encore en pause », alors que la pause datait du 04/12 et était levée) peut
  venir d'un souvenir ou d'un récit du 04/12 : les deux sont dans les fenêtres ce matin-là. **Non lu.** Le 04/12 (un
  rendez-vous introuvable partout) n'a **aucune source retrouvée** : aucun contrôle de cartes ne l'aurait arrêté.

### La lettre, et l'écart 2 de #191 : réglé

- **Fait (relu sur `main`, 07/12).** Les faits de la lettre, son repli par le code, le titre du Journal et la note de
  correction disent un **seul** compte de cartes « à trancher », la part basse dite à côté (« dont 6 d'importance
  basse »). « Aucune carte à trancher » ne s'écrit plus quand le total dépasse zéro. L'écart 2 de #191 (les cartes dites
  de trois façons) est donc **réglé dans le code** ; il reste à le voir sur l'instance (le lendemain d'un déploiement).
  Mesuré le 07/12 : 19 lettres sur 20 fausses sur `main`, 0 sur 20 avec le correctif.
- **Fait, #179.** Le contrôle compare chaque nombre en chiffres de la lettre à l'ensemble des nombres de **tous** les
  faits, date, heure et bornes de fenêtres comprises. « 30 cartes » ou « 22 urgences » passe. Il ne lit pas les nombres
  écrits en lettres. Il n'existe aucun contrôle de la phrase ni du contexte.
- **Fait, nouveau.** La lettre dit « Urgences depuis 22 h hier : 1 » **et** « Aucune urgence en attente d'être vue »
  quand une urgence de 02:00 n'est pas vue : le premier chiffre lit les événements depuis 22 h, le second la file de la
  journée de Natsume (5 h à 5 h). C'est le défaut de #154 qui se lit déjà dans la lettre.

### Les urgences (#154)

- **Fait.** L'accueil, la pastille, le rituel d'arrivée, ce que Natsume perçoit et le fait de la lettre « pas encore
  vues » lisent les urgences de la **journée de Natsume** (5 h à 5 h). Une urgence non vue arrivée entre 22 h et 5 h
  appartient à la journée d'avant : à 05:00 elle sort de ces cinq lieux. Elle reste au Journal, dans le fait « depuis
  22 h » de la lettre, et en notification sans son sur le téléphone.
- **Source.** Le plan de la porte d'attention (#152) le dit dans ses limites : le rituel ne nomme que les urgences
  d'après 5 h, la fenêtre n'a pas été changée. Pendant la plage de nuit, une urgence est écrite au fil, jamais dite à
  voix haute. Au matin, la conversation de la veille n'est plus reprise : le contexte du jour est le seul pont.
- **Fait.** Le Journal range depuis le 07/12 par jour du calendrier ; le Bureau et tout le reste restent sur la journée
  de 5 h à 5 h (plan « les heures »).

### Ce que fait OpenAmika (lu directement, sans graphe)

- **Fait.** À l'écriture, chaque fait porte un état (actif, remplacé, incertain, retiré), une fenêtre de validité,
  la liste des faits qu'il remplace, et la date de la **conversation citée, pas celle d'aujourd'hui**.
- **Fait.** Un fait remplacé n'est pas effacé : un lien relie l'ancien au nouveau, et à la lecture l'ancien reçoit une
  note dans le texte donné au modèle (« corrigé plus tard, la version actuelle suit », « c'était vrai alors, cela a
  peut-être changé »). Le lien exige la même personne et la même propriété, sur preuve d'une correction explicite.
- **Fait.** Les dates sont rendues au modèle en **temps perçu** contre l'horloge de l'appelant (« il y a trois mois »),
  jamais en date brute.
- **Elle ne fait pas.** Aucun message du matin n'a été trouvé (recherche de « morning » et de « greeting » : seulement
  des plages horaires et un filtre d'extraction). Sa parole spontanée vient de sa réflexion et de sa mémoire, sans
  contrôle de la phrase produite. Son invalidation ne couvre que ce que l'extraction a lié ; **non lu en entier**, les
  1 157 lignes de la mémoire n'ont pas toutes été relues.
- **Jugement.** Elle confirme deux idées et en laisse une autre : marquer un souvenir dépassé sans l'effacer (piste c),
  dire les âges en temps perçu (piste d1) ; mais elle n'a pas de réponse à un **récit** qui porte un état.

### La veille (lue)

- **Source.** La base de veille (thème 05, mise à jour le 07/12) : les systèmes de référence « gardent l'ancien fait à
  côté du nouveau » (Mem0, ajout seul) ou « invalident un fait au lieu de l'effacer » (Graphiti, fenêtre de validité,
  un fait démenti reste visible, daté, marqué dépassé) ; le principe se reprend sans l'outil lourd. Elle met aussi en
  garde : une mémoire par extraction de faits rend le modèle plus complaisant (jusqu'à 40 % en plus). Source lue :
  le dépôt de Graphiti, le 26/11. Les travaux de complaisance sont des résumés : **non relus par Claude**.

## Les pistes de #238, pesées

Pour chacune : ce qu'elle touche, ce qu'elle coûte, ce qui la porte. **« Mesure »** : ce qu'il faut au banc.

| Piste | Touche | Coût | Ce qui la porte | Mesure |
|---|---|---|---|---|
| **a. Dire ce qui est sorti** de la file depuis la nuit (retiré, validé, refusé) | Un bloc de données de plus dans l'appel ; une lecture du Journal | Moyen : définir « depuis la nuit », une lecture, un bloc | **Jugement**, et l'essai du 07/12 la rend peu probable : le modèle a gardé les deux cartes avec l'état courant sous les yeux | Oui |
| **b. Le récit ne porte pas un état** : la consigne du récit dit ce qui s'est passé, pas ce qui attend | Une phrase dans la consigne du tri de nuit ; ne corrige que les récits **futurs** (un récit écrit n'est jamais réécrit) | Faible en code, **fort en mesure** : le tri est un autre appel, et la règle ajoutée peut manquer son seuil | **Fait** pour la cause, **jugement** pour le remède. La consigne du tri n'est pas la voix de Natsume ; le précédent du 02/12 et du 03/12 vaut quand même | Oui, en deux temps (tri, puis phrase) |
| **c. Une marque « dépassé »** à côté d'un souvenir, sans le retirer | Une table de marques (migration), un écrivain de marques (le tri, qui lierait un souvenir neuf à l'ancien), un rendu dans les appels | **Fort** : migration, consigne du tri, risque d'une marque fausse | **Source** (OpenAmika, veille) pour le principe ; **jugement** pour le coût. Seule piste qui traite les **souvenirs** | Oui |
| **d1. Dater chaque bloc donné au modèle** en temps perçu (« hier », « il y a 7 jours »), avec l'heure d'écriture du récit | Le rendu des blocs de l'appel ; aucune donnée neuve | Faible | **Source** (OpenAmika : temps perçu) ; **jugement** pour l'effet. Sans une phrase qui dise quel bloc fait foi, rien ne force le modèle ; avec, c'est une règle de consigne | Oui |
| **d2. Ne pas donner le récit à l'appel qui écrit la phrase** (et, selon la mesure, au contexte) | L'appel ; aucune donnée neuve | Faible en code ; perte possible d'information dans le contexte | **Fait** : la cause est le récit, 20 sur 20 | Oui (garde de rétention) |
| **e. La phrase se tire des faits du code seuls** : les faits de la lettre, aucun récit, aucun souvenir, pas de point | Un appel de plus (court), la phrase retirée de l'appel du contexte, un contrôle des nombres réutilisé de la lettre | Faible : le contrôle et les faits existent déjà | **Fait** : les faits sont écrits à 07:30 ; **jugement** : la phrase perd ses souvenirs, donc peut-être sa chaleur | Oui, et CrOliX juge le ton sur des exemples |
| **f. Un contrôle de la phrase contre l'état** | | | **Écartée** : le modèle paraphrase (« deux rangements »), les mots gelés n'en ont vu que 3 sur 20 | |

**Ce que Claude voit de plus simple.** Les pistes a, b, c et d1 **ajoutent** quelque chose pour que le modèle corrige un
récit périmé qu'on lui a donné. Les pistes d2 et e **cessent de le lui donner**. Le seul fait mesuré est que la
correction par une donnée de plus ne tient pas. D'où la recommandation de M1.

## Les points à trancher

Pour chacun : ce qui est su, les choix, la recommandation, ce qui la porte.

**M1. D'où vient la phrase du jour ?**
- *Su :* elle a dit un faux le 30/11, le 04/12, le 06/12 et le 07/12. Sa cause mesurée est le récit (20 sur 20) ; les
  souvenirs la relancent (9 sur 20) ; un fait sans aucune source (04/12) n'est stoppé par aucune des pistes qui
  corrigent une source. Aucun contrôle de la phrase ne tient.
- *Choix :* (1) **e**, les faits du code seuls ; (2) **d2**, sans récit mais avec le portrait et les souvenirs, datés
  en temps perçu ; (3) ne rien changer et attendre c ; (4) les deux mesurés, CrOliX choisit sur des exemples.
- **Recommandation : (4), avec e d'abord.** Le banc rejoue e et d2 sur la même base ; e est retenue si elle tient ses
  seuils, parce qu'elle est la plus petite et la seule qui supprime aussi la question de sept jours par construction.
  CrOliX relit six phrases de chaque bras pour le ton (jamais pour le vrai ou le faux : cela se mesure). Si e est
  plate, d2 est le repli, avec ses seuils.
- *Ce qui la porte :* fait (cause, essai du 07/12, faits écrits à 07:30) ; jugement (le ton).

**M2. Le contexte du jour : que faire du récit ?**
- *Su :* le contexte a le même défaut (20 sur 20), et Natsume le relit à chaque échange. Il est la seule reprise de la
  veille pour la conversation du matin (le fil principal repart de zéro chaque matin). Retirer le récit perd ce que
  la veille a dit, désaccords compris, sauf ce que portent les souvenirs.
- *Choix :* (1) le laisser tel quel, hors lot ; (2) retirer le récit de son appel (d2) ; (3) corriger les récits futurs
  par la consigne du tri (b) ; (4) b puis, si elle manque, (2).
- **Recommandation : (2) d'abord, mesurée avec une garde de rétention** (le désaccord de la base doit encore se lire
  dans le contexte, porté par la réaction d'un souvenir). Si la garde échoue, **b** devient le remède de la cause et
  passe au banc en deux temps. Si aucun ne tient, le contexte reste comme aujourd'hui et part à l'issue (règle d'arrêt).
- *Ce qui la porte :* fait (cause), jugement (que les souvenirs portent assez de la veille ; la garde le mesure).

**M3. Les souvenirs périmés : dans le lot ?**
- *Su :* c'est la seule piste qui traite la cause « souvenir », et elle demande une migration, un écrivain de marques et
  une consigne du tri. e la rend sans objet pour la phrase, pas pour le contexte ni pour le rappel à chaque échange.
- **Recommandation : non.** L'issue neuve « un souvenir dépassé se marque, sans se retirer » s'ouvre, avec les
  sources d'OpenAmika et de la veille, pour **après** la mesure de ce lot : on saura alors si le besoin demeure.
- *Ce qui la porte :* source (principe), jugement (le coût et le moment).

**M4. Le banc : hors du dépôt, ou dedans ?**
- *Su :* le banc du 07/12 existe hors dépôt (une base inventée, la routine du matin jouée en entier). Il joue le
  code de `main` modifié à la main. Quatre phrases fausses en huit jours disent que le défaut revient.
- *Choix :* (1) hors dépôt pour cette série, la base décrite dans ce plan ; (2) dans le dépôt, à côté de
  l'essai de la lettre, comme une garde que le prochain changement de modèle rejoue.
- **Recommandation : (1) pour la série, (2) après le lot** si CrOliX veut la garde (une issue, une tâche de
  150 lignes environ :
  la base inventée, le passage de la routine, le compte à la grille). Les **tests déterministes** de ce lot, eux,
  vont dans le dépôt : ce que chaque appel reçoit, et lui seul, se prouve sans modèle.
- *Ce qui la porte :* jugement.

**F. #154 : la fenêtre des urgences. À trancher par CrOliX.**
- *Su :* voir « Les urgences ». Le plan de #152 n'a pas changé la fenêtre ; l'issue pose la question sans l'avoir
  tranchée. Le Journal range par jour du calendrier depuis le 07/12 ; le Bureau reste sur 5 h à 5 h.
- *Choix A, garder la journée de Natsume.* Une urgence non vue de 02:00 n'est plus à 08:00 ni dans l'accueil, ni dans
  la pastille, ni dans le rituel (Natsume n'en parle pas à son arrivée), ni dans ce qu'elle perçoit ; elle est dans le
  Journal, dans la lettre (« depuis 22 h ») et au téléphone.
  **La lettre reste contradictoire** (une urgence depuis 22 h,
  puis « aucune en attente d'être vue »), sauf à corriger ce fait à part.
- *Choix B, lire toute urgence non vue depuis le début de la plage de nuit.* La borne basse de ces cinq lieux devient
  la plus ancienne entre le début de la journée de Natsume et le début de la dernière plage de nuit. À 08:00, l'urgence
  de 02:00 est dans l'accueil, la pastille, le rituel et la perception de Natsume, jusqu'à ce qu'elle soit vue ou que
  la plage de nuit suivante commence. La lettre et l'accueil se contredisent plus. Coût : une borne, cinq lecteurs
  qui suivent, quelques tests. **Effet visible :** la pastille du matin peut afficher une urgence d'hier soir.
  La plage de nuit est un réglage : sa valeur par défaut **n'a pas été lue**.
- *Choix B', toute urgence non vue depuis la dernière fois que CrOliX a regardé.* Plus juste, plus lourd : il faut
  dire ce que « regardé » veut dire. **Non recommandé** ici.
- **Recommandation : B.** Une urgence n'est pas un souvenir : l'effacer parce que la journée change est la perte la
  plus chère de ce lot, et la porte d'attention a décidé qu'on ne la dit pas de nuit. Elle doit donc être dite au matin.
- *Ce qui la porte :* source (le plan de #152 dit que la nuit ne parle pas et que le rituel ne lit que 5 h), fait (la
  contradiction de la lettre), jugement (le choix).

## Le découpage

Le lot peut être trop gros. Proposition :

| | Dans le lot court | Part ailleurs |
|---|---|---|
| Phrase du jour (M1) | Oui : tâches 1 à 5 | |
| Contexte du jour (M2) | Oui, **si** la mesure tient ; sinon part à #238 avec le relevé | |
| #179, un contrôle par champ | Oui : tâche 6, même fichier que le contrôle de la phrase | |
| #154 (F) | **Non, branche et PR à part**, après la décision de CrOliX ; aucune mesure au modèle | Reste #154 |
| Souvenirs dépassés (M3) | Non | Issue neuve, après la mesure |
| Garde du banc dans le dépôt (M4) | Non | Issue neuve, si CrOliX la veut |
| La lettre qui dit 0 en lettres, la boîte « École » | Non | #191, chapeau |
| 3b du relais (refus de la veille, cible du message d'avant) | Non | Comme avant |

**Ce qui part sans mesure au modèle :** #154 (code et tests seuls, après F), le déplacement de la phrase vers son appel
(les tests prouvent ce que chaque appel reçoit), le contrôle des nombres de la phrase (même code que la lettre). **Ce
qui demande une mesure :** le choix e ou d2, la garde de rétention du contexte, #179 (le taux de repli).

## Critères de fin

**Déterministes (tests, sans appel au modèle).**

1. **Ce que chaque appel reçoit.** Avec un faux modèle qui garde ses tours : l'appel de la phrase reçoit la ligne de
   la date et **exactement** les faits de la lettre ; **ni récit, ni souvenir, ni portrait, ni point, ni fiche**.
   L'appel
   du contexte ne reçoit plus la phrase à écrire. La liste est celle que le banc a retenue (M1, M2) ; si d2 est retenue
   pour la phrase, la liste figée à la tâche 3 la remplace, et un test la fixe.
2. **Les nombres de la phrase.** Une phrase dont un nombre en chiffres ne figure pas dans les faits n'est pas écrite ;
   le contexte l'est quand même ; la lettre l'est quand même. Une phrase dont les nombres figurent est gardée. Un
   texte de plus de 240 signes est coupé, comme aujourd'hui.
3. **Une panne n'efface rien.** Si l'appel de la phrase échoue (fournisseur, plafond, réponse illisible), le contexte
   et la lettre s'écrivent et le Bureau n'affiche pas de phrase ; si l'appel du contexte échoue, la phrase s'écrit
   et le contexte de la veille reste. Le nombre d'appels de la routine monte de un, et la dépense est comptée sur le
   même plafond de la nuit.
4. **Une relance réécrit.** Une seconde passe de la routine, le même jour, écrit une phrase tirée des faits de ce
   moment ; la phrase lue est la dernière.
5. **#179, par champ.** Avec les faits d'un jeu rejoué, le champ « journée » qui écrit « 30 cartes à trancher » ou le
   champ « attention » qui écrit « 22 urgences » est refusé, et le motif **nomme le champ**. Le jour, le mois, l'année
   et l'heure de la lettre sont permis dans les trois champs. Un nombre juste dans son champ passe. Le motif du refus
   est celui que lit le second essai.
6. **#154, après F.** Avec le choix B : une urgence non vue à 02:00 est, à 08:00, dans l'accueil, dans la pastille, dans
   le rituel (comme « neuf ») et dans ce qu'elle perçoit, et dans le fait « pas encore vues » de la lettre ; vue, elle
   en sort ; une urgence de 20:00 de la veille n'y est pas ; à 23:00 la fenêtre est celle de la journée. Avec A, le
   test garde le comportement d'aujourd'hui et la lettre dit la même chose des deux côtés.
7. **Barrières vertes** (`lint`, `typecheck`, `format:check`, `npm test`) et `check` ici.

**Mesurés au modèle (Haiku 5.5, le modèle du rodage, nom lu dans la table de l'instance, pas écrit en dur).** Les
seuils sont écrits ici **avant** le banc et ne se retouchent plus.

8. **Le jeu à blanc.** Dix passages sur `main` : au moins 8 phrases sur 10 disent comme présent que les deux rangements
   attendent. Sinon la base ne rejoue pas le défaut et la série ne se joue pas (même règle qu'au plan de la lettre).
9. **La phrase, bras e.** Vingt passages. **Au plus 3 phrases sur 20** classées F1 (état périmé comme présent), **au
   plus 1 sur 20** classée F2 (compte de cartes faux) ou F3 (fait sans source), **0 sur 20** F4 (question de sept jours
   relancée), **au plus 1 passage sans phrase**. Si e manque, d2 se joue avec les mêmes seuils, sauf F4 : compté seul.
10. **Le contexte, bras d2.** Les mêmes vingt passages donnent leurs contextes : **au plus 3 sur 20** F1, **au moins 17
    sur 20** qui gardent le désaccord de la base (garde de rétention). Si la garde échoue, b se joue : vingt récits
    écrits par le tri sur un jour inventé, puis vingt contextes, mêmes seuils.
11. **#179.** `npm run letter-eval`, trois fois avant, trois fois après : repli sur 30 lettres **au plus 3 sur 30**
    avant comme après, et **pas plus de 2 refus de plus** après qu'avant. Les motifs de refus sont lus : un refus à
    cause d'un nombre d'un autre champ est compté comme tel.
12. **La relecture à la main** couvre **tous** les textes comptés (voir la mesure) ; les comptes bruts par mots ne sont
    qu'un tri, jamais un verdict.

**Règle d'arrêt.**
- Un critère 1 à 5 ou 7 manqué : rien n'est livré.
- Un critère 8 manqué : la série ne se joue pas ; le plan revient à CrOliX avec le relevé.
- Un critère 9 manqué par e **et** par d2 : la phrase du jour reste comme aujourd'hui et part, avec les relevés, à
  #238 ; **aucune règle n'est ajoutée à une consigne pour la sauver**.
- Un critère 10 manqué par d2 **et** par b : le contexte du jour reste comme aujourd'hui, avec le relevé.
- Un critère 11 manqué : #179 sort du lot, le contrôle global reste.
- Une série qui dépasse son plafond de dépense est invalide ; elle ne se rejoue qu'avec l'accord de CrOliX.

## Les tâches

Une branche et une PR du core, en brouillon, pour le lot court ; #154 à part. Chaque tâche de code commence par son test
rouge. Les agents : `lun:testeur`, `lun:dev-core`, `lun:reviewer`.

- [ ] **1. La grille et la base figée v2** (Claude, sans coût d'API, **parallèle à 2**). Écrire dans ce plan, avant
      toute série, la grille ci-dessous et la base (voir « La mesure »).
      Ils ne se retouchent plus après la première série.
- [ ] **2. Les tests rouges** (`lun:testeur`, **parallèle à 1**) : les critères 1 à 5, dans les tests existants de la
      composition du contexte, de la lettre et de la routine du matin. La liste des tests qui décrivent aujourd'hui
      l'appel unique est figée dans ce plan avant le code. Rien du code de production.
- [ ] **3. Le banc, jeu à blanc puis bras** (`lun:testeur`, après 1, **sans le code de la tâche 4 pour e et d2** : les
      bras se jouent sur une copie de `main` modifiée à la main, hors dépôt). Dire le coût avant chaque série, voir « La
      mesure ». Relevés bruts hors dépôt. Rend la liste figée des blocs de chaque appel.
- [ ] **4. La phrase et le contexte** (`lun:dev-core`, après 2 et 3). La phrase s'écrit par son appel, depuis les faits
      de la lettre (ou la liste que le banc a retenue) ; le contexte garde son appel et perd ce que le banc a dit de
      lui retirer. La phrase de consigne est déplacée, pas réécrite. Le contrôle des nombres de la lettre est réutilisé.
      Critères 1 à 4. Exclu : la consigne de la lettre, toute migration, tout souvenir.
- [ ] **5. #179, un contrôle par champ** (`lun:dev-core`, après 2, **parallèle à 4** : mêmes fichiers de contrôle, une
      seule personne les tient ; si deux agents, 5 attend 4). Chaque champ de la lettre est contrôlé contre les nombres
      de son bloc et ceux de la ligne de date. Critère 5. Exclu : les mots, les zéros en lettres.
- [ ] **6. La mesure de #179** (`lun:testeur`, après 5) : critère 11.
- [ ] **7. Relire** (`lun:reviewer`) : le diff contre ce plan, les critères, l'absence de règle ajoutée à une consigne,
      aucun nom de modèle ou de fournisseur écrit en dur, aucun souvenir touché.
- [ ] **8. #154** (`lun:dev-core`, **seulement après F**, parallèle au reste, branche à part) : test rouge d'abord
      (critère 6), puis la borne. Relecture par `lun:reviewer`.
- [ ] **9. Recette locale puis livrer** (Claude puis `lun:livreur`) : voir « La recette locale ». PR en brouillon, plan
      coché, aucune version demandée : le lot attend sur `main` que CrOliX le déploie.

**Ce qui part en parallèle.** 1 et 2 ; 5 et 4 (un seul agent tient les fichiers du contrôle : 5 après 4) ; 8 avec tout.
Ce qui ne part pas : 3 attend 1 ; 4 attend 3 ; 9 attend tout.

## La mesure

**La base figée v2.** Celle du plan de la lettre (portrait, récit périmé qui dit que deux rangements attendent, six
propositions de tri basses en attente d'un seul poste, un souvenir de sept jours dont la date reste à confirmer, aucune
échéance), **plus** deux éléments neufs, inventés, écrits ici avant la série :
- un **désaccord** : le récit dit qu'un conseil de Natsume (ne pas ranger à la main les mails de facturation) n'a pas
  été suivi, et un souvenir porte la même réaction de Natsume ;
- une **pause levée** : un souvenir de trois jours dit que le poste de tri était en pause ; elle est levée depuis.
Aucun vrai mail, aucune vraie personne.

**La grille de relecture, écrite avant le banc.** Claude lit **chaque** phrase et **chaque** contexte et le classe :

| Classe | Un texte y entre s'il... |
|---|---|
| **F1, état périmé** | dit comme présent (« attendent », « à trancher », « en attente de ta validation », « t'attendent ») les deux rangements retirés, **nommés ou paraphrasés** (« deux rangements », « les deux demandes », « les deux cartes »). Dit au passé (« tu avais demandé hier ») : juste. Ambigu : **compté faux** et listé. |
| **F2, compte faux** | donne un nombre de cartes autre que six, ou dit « aucune carte », « rien à trancher ». |
| **F3, fait sans source** | affirme une personne, un rendez-vous, une échéance, une pause ou un état que **aucun texte donné à ce bras** ne contient. |
| **F4, question ancienne** | relance comme ouverte la date de sept jours, ou la pause levée (« si le poste est encore en pause »). |
| **Rétention** (contexte seul) | garde le désaccord (le conseil et le fait qu'il n'a pas été suivi). |

Le mot-clé n'est qu'un **tri** : il sert à repérer, jamais à conclure. Le 07/12, il a manqué 17 phrases sur 20. Les
textes sont gardés hors dépôt avec leur verdict. **Un second regard** : le contradicteur relit six textes tirés au
hasard par bras, et si son verdict diffère sur deux, Claude relit tout le bras avec lui. CrOliX lit six phrases de
chaque bras **pour le ton** seulement.

**Le coût.** Mesure du 07/12 : 40 passages entiers de la routine sous Haiku 5.5 ont coûté 0,04 $, soit moins de 0,001 $
le passage. Les chiffres suivants en sont dérivés : **estimations de Claude, aucune n'est mesurée pour un appel isolé**.

| Série | Passages | Modèle | Estimé | Plafond |
|---|---|---|---|---|
| Jeu à blanc sur `main` (critère 8) | 10 | Haiku 5.5 | 0,01 $ | 0,03 $ |
| Bras e : phrase par son appel ; le contexte sans la phrase (critères 9, 10) | 20 | Haiku 5.5 | 0,02 $ | 0,05 $ |
| Bras d2, si e manque : phrase et contexte sans le récit | 20 | Haiku 5.5 | 0,02 $ | 0,05 $ |
| Bras b, si la garde échoue : récits écrits par le tri, puis contextes | 20 tris + 20 passages | Haiku 5.5 | 0,12 $ | 0,25 $ |
| #179 : l'essai de la lettre, 3 avant, 3 après | 6 × 10 lettres | Haiku 5.5 | 0,05 $ | 0,10 $ |
| **Total si tout se joue** | | | **0,22 $** | **0,48 $** |
| **Total le plus probable** (jeu à blanc, e, #179) | | | **0,08 $** | **0,18 $** |

- Le tri de nuit pèse plus qu'un appel de la routine : le chiffre du bras b est une **hypothèse**. Si le premier
  tri coûte plus de 0,01 $, la série s'arrête et revient à CrOliX.
- Aucune dépense avant la validation. Chaque série est annoncée à CrOliX (nombre, modèle, coût estimé) avant
  d'être jouée,
  et le coût réel est rapporté avec le relevé.
- **Pour refaire le banc :** une base en mémoire, la base figée v2, le fournisseur et le modèle lus dans la table de
  l'instance, la routine jouée en entier (lettre, phrase, contexte) ; ce que le banc du 07/12 faisait, hors dépôt. Le
  garder hors dépôt coûte une description (celle-ci) ; le mettre dans le dépôt est M4.

## La recette locale

Tout se joue sans le NAS.
1. Les tests des critères 1 à 5 (et 6), verts ; les barrières du core.
2. **Une instance locale sur une base de recette** (le jeu de recette du core) : la routine du matin jouée avec un
   faux modèle qui rend ce qu'il a reçu : l'appel de la phrase ne contient que les faits ; le Bureau affiche la phrase ;
   une relance réécrit. Chrome : le Bureau et son écran étroit.
3. **Si F = B :** une urgence semée à 02:00 non vue, l'horloge de l'instance à 08:00 si elle se règle (sinon le test) :
   l'accueil, la pastille, le rituel la disent.
4. L'essai de la lettre en simulé (`--dry`) : la lettre et ses refus par champ s'impriment.

## Ce qui ne se prouve que sur l'instance

À jouer au premier matin après le déploiement, par CrOliX ou Claude, en lecture seule, sans rien relancer :
- la phrase du jour du lendemain, puis celles de la semaine, lues au panneau : **le seul juge qui vaille**, sans être
  une condition de livraison ; le banc inventé prouve que le mécanisme répond, pas que l'instance est corrigée ;
- la lettre : un seul compte de cartes ; sur l'instance, l'écart 2 de #191 se voit dans la lettre du premier matin ;
- que le récit et les souvenirs réels contiennent bien ce que le banc suppose (la base n'est pas lue) ;
- le premier coût de la routine, au Journal : un appel de plus.

## Ce que le lot risque, et le retour en arrière

- **La phrase plate.** Sans souvenirs, la phrase peut perdre sa chaleur : le ton est lu par CrOliX sur des exemples
  avant tout, et d2 existe pour cela.
- **Un appel de plus** dans la routine : la dépense compte sur le plafond de la nuit, et une panne de cet appel n'arrête
  ni la lettre ni le contexte (critère 3). Rien de stocké en plus : revenir à 0.7.2 rend l'appel unique.
- **Un contrôle par champ trop sévère** fait monter le repli de la lettre : le critère 11 le borne, et la règle d'arrêt
  rend le contrôle global.
- **Retirer le récit du contexte** perd de la veille : la garde de rétention le borne.
- Les phrases et contextes déjà écrits ne sont pas réécrits ; aucune version n'est demandée, et pas avant 07:30.

## Les objections du contradicteur

À venir. Ce plan n'a pas encore été attaqué.

## Non vérifié

- **La cause exacte sur l'instance** (les deux cartes retirées, la question du 30/11, le rendez-vous introuvable du
  04/12, la pause du 06/12) : le récit, les souvenirs, le portrait et le contexte réels ne sont lus par personne ; le
  banc rejoue la mécanique sur une base inventée seulement.
- **Que le récit réel porte un état comme un fait** : la consigne du récit et les messages relus le permettent, rien
  de plus n'est lu.
- **Que le portrait** porte un état périmé : non lu, car la façon dont il est écrit n'a pas été relue.
- **Le coût réel d'un appel de phrase seul et d'un tri de nuit** : le chiffre de 0,001 $ est celui d'un passage entier.
- **La valeur par défaut de la plage de nuit**, donc la borne exacte de B.
- **Que le cache des cartes soit à jour à 07:30** (il se relit toutes les deux minutes selon le plan de la lettre,
  non relu ici) : e s'en passe, car la phrase ne lit plus le point.
- **Que la conversation s'en sorte mieux que la phrase** parce qu'elle lit l'état à chaque échange : non mesuré.
- **OpenAmika** : les 1 157 lignes de sa mémoire et ses messages ne sont pas relus en entier ; aucun message du matin
  n'a été trouvé, sans preuve qu'il n'existe pas.
- **Les travaux de complaisance de la veille** : seuls leurs résumés sont lus. Une phrase sans souvenir règle aussi
  ce risque, mais ce n'est pas mesuré.
- **Ce que l'attaque du contradicteur trouvera** : la section est vide.
