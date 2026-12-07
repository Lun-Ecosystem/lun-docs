# Le lot « les heures » : les jours et les heures dits au bon fuseau. Plan

> **PR qui livrent :** lun-anima#241 (le core et son écran) et lun-acedia#169, en brouillon ; ce plan dans lun-docs#289.
>
> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#232 (le Journal range sous la veille les lignes d'après minuit),
> lun-anima#174 (les étapes d'une entrée triées par chaînes), lun-acedia#162 (le modèle du tri et le digest lisent
> l'UTC), **pour leur moitié « heure » seulement**. lun-anima#227 (point 1) et lun-anima#125 sont lues, et sortent.
> Ce plan ne décrit que des comportements vus de l'extérieur ; le détail du code est dans les commentaires des issues.
>
> **Suite de :** [les correctifs du relais](2026-12-04-correctifs-du-relais.md), dont il reprend l'aide d'heure de
> Lun'Acedia. C'est un point de la file « L'instance » de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local : tests, instance locale sur base de recette, Chrome. Le NAS n'est pas joignable en journée : aucune tâche
> n'en dépend. Le lot est sans appel au modèle : tout point qui demande une mesure au modèle en sort.
>
> **Niveau proposé :** `niveau:standard`. Chaque issue a été triée `niveau:trivial` seule, mais le lot touche deux
> dépôts, une migration du Journal et une décision visible (T1). Le niveau ne descend à `trivial` que pour la part
> Lun'Acedia, si CrOliX la sépare.
>
> **État :** **validé par CrOliX le 07/12, T1 = jour civil, T2 à T4 selon les recommandations.** Écrit par Claude,
> attaqué par le contradicteur le même jour et amendé, puis réécrit pour T1 (voir « Les objections du
> contradicteur »). Codé et prouvé en local le 07/12 (voir « Ce que la recette locale a rendu ») ; les PR sont en
> brouillon. Aucune version n'est demandée : le lot attend sur `main`.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core et son écran) | `fix/hours-journal-days` | #232, #174 | `niveau:standard` |
| lun-acedia | `fix/hours-triage-paris` | #162 (heures seulement) | `niveau:standard` (lot) |
| lun-docs | `docs/lot-heures` | ce plan, puis ses coches | `niveau:standard` |
| lun-avaritia | aucune | sans objet | sans objet |

**But.** Qu'un jour et une heure dits à CrOliX, ou au modèle qui lui parle, soient ceux de Paris, et qu'un tri par date
tienne même si un poste écrit sa date avec un décalage. Le rodage a commencé le 07/12 : les lignes d'après minuit du
Journal y sont lues chaque matin sous le mauvais jour.

**Ce que le lot ne change pas.**
- La journée de Natsume (5 h à 5 h) : ni sa définition, ni ce qu'elle découpe ailleurs (le Bureau, la lettre, le
  bilan, les plafonds).
- Les consignes écrites au modèle : aucune phrase ajoutée ni retirée. Ce qui change est la forme d'une date donnée.
- Aucun réglage de fuseau, aucune abstraction neuve : lun-anima#125 reste après le rodage (voir « Ce que le lot
  frôle »).
- La base, sauf **une** migration du Journal : un jour civil de Paris gardé à côté de la journée de Natsume (T1).
  Aucune autre table, aucun autre champ. L'écriture d'une ligne du Journal ne change pas.
- Tous les lecteurs de la journée de Natsume, sauf la vue du Journal et le mot que Natsume en lit : le Bureau, la
  relecture de la nuit, la lettre, le bilan, les plafonds.

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu dans le code sur `main`, core 0.7.2 et Lun'Acedia sur `main`, avec l'aide du
graphe), **source** (décision écrite) ou **jugement** (de Claude, à éprouver).

### Le Journal du core range par journée de Natsume, et titre par jour civil

**Fait.** Chaque ligne du Journal reçoit, à son écriture, un jour : celui de Natsume (le jour de Paris, ou la veille
avant 5 h). Le serveur groupe, pagine et filtre (« Aujourd'hui », « 7 jours ») sur ce jour. L'écran écrit l'heure de
chaque ligne en heure de Paris, et titre chaque groupe « Aujourd'hui » ou « Hier » en comparant le jour du groupe au
**jour civil** de Paris. Les deux ne coïncident pas entre minuit et 5 h.

**Fait, ce que CrOliX a vu le 07/12.** Sous « Hier dimanche 6 décembre », trois lignes du lundi 7 (01:33, 00:00,
00:00) : elles sont avant 5 h, donc de la journée du dimanche. Le titre dit « hier » à partir de minuit, la journée
court jusqu'à 5 h. L'hypothèse de lun-anima#232 (un regroupement en UTC) est **fausse** : 01:33 à Paris est
00:33 UTC, déjà le lundi. Les lignes sont bien triées par instant, rangées sous le dimanche **exprès**.

**Source.** Le découpage est voulu : le plan du Journal du 02/11 le décrit (« le Journal par journée de Natsume,
coupe à 05:00 »), et les flux disent que les messages, la nuit, la lettre, les plafonds et les urgences suivent la
même journée. **Aucune source ne dit que le titre « Hier » suit le jour civil** : c'est l'écran qui compare à l'autre
jour. Le critère de fin de lun-anima#232 (« une entrée de 00:09 tombe sous son jour de Paris ») contredisait le
découpage voulu : CrOliX a tranché le 07/12 (T1) pour le jour civil, dans le Journal seulement.

**Fait, qui lit le jour stocké du Journal** (le jour que la ligne reçoit à son écriture : celui de Natsume).
- *La vue du Journal* (groupes, pages, filtres « Aujourd'hui » et « 7 jours », nombre de lignes, ligne la plus
  ancienne) le lit à une dizaine d'endroits, pour la table, et ajoute des lignes calculées (celles des demandes en
  cours) qui ont leur propre jour de Natsume, calculé en mémoire. C'est le seul lecteur qui change.
- *La relecture de la nuit* (Natsume relit une journée) lit le jour stocké, avec les messages de la même journée : elle
  **garde la journée de Natsume**.
- *Le mot du Journal* (les décomptes « aujourd'hui » et « hier » du Bureau) et *les trois dernières lignes faites du
  Bureau* le lisent : ils **gardent la journée de Natsume**.
- *L'accueil* et les *lignes des traitements* ne le lisent pas : l'accueil borne des événements par instant, les
  traitements calculent leur jour en mémoire. Rien à changer pour eux.
- Les autres écritures (une seule : l'ajout d'une ligne) fixent le jour ; l'index de la table suit le jour de Natsume.

**Fait, les autres écrans qui datent.**
- Le Bureau (les trois dernières lignes faites, « Depuis ce matin »), la lettre, le bilan et les filtres du Journal
  utilisent la journée de Natsume, à 5 h. Ils sont cohérents entre eux.
- Le filtre « Aujourd'hui » du Journal montre donc la journée de Natsume ; entre minuit et 5 h, il montre la journée
  d'hier, que le titre de groupe appelle « Hier ». Fait, par lecture : à rejouer en test. Avec T1, le filtre suit le
  jour civil et le titre, qui le suivait déjà, redit vrai.
- Le Journal de Lun'Acedia ne fait pas pareil : il groupe par jour civil **du navigateur** et écrit les heures dans le
  fuseau du navigateur. Cohérent avec lui-même, hors lot (voir « Ce que le lot frôle »).

### Le jour de Natsume de l'écran n'est pas celui du serveur, deux fois par an

**Fait, rejoué à la main le 07/12.** L'écran calcule la journée de Natsume en retirant cinq heures à l'instant puis en
prenant le jour civil ; le serveur lit l'heure de Paris et retire un jour avant 5 h. Les deux diffèrent les jours de
changement d'heure :
- 29/03/2026 à 05:30 heure de Paris : le serveur dit le 29, l'écran le 28 ;
- 25/10/2026 à 04:30 heure de Paris : le serveur dit le 24, l'écran le 25.
Ailleurs dans l'année, ils concordent. L'écran s'en sert pour dire « demain » d'une alerte et pour le mois de la page
des dépenses : une heure d'erreur, deux jours par an. **Jugement :** gravité faible.

### Les étapes d'une entrée : un tri par chaînes, une date de poste gardée telle quelle (lun-anima#174)

**Fait.** La date d'une carte rendue par un poste est vérifiée lisible (elle se convertit), puis **gardée telle
quelle** comme date de la ligne du Journal et de son étape « propose ». Les étapes sont lues triées par cette chaîne,
et les lignes d'un jour sont triées par chaîne en dehors de la base. Une date écrite avec décalage (`+01:00`) se range
mal à côté des dates en `Z` écrites par le core : à 01:33+01:00 (00:33 UTC), elle passe avant 00:40Z.

**Fait, le même défaut ailleurs.** Dans la file des cartes, le point du matin, la liste des événements et leurs fenêtres
de lecture (la lettre, la nuit), la date d'un poste est comparée comme une chaîne, ou rangée telle quelle puis
comparée à des bornes écrites en `Z`. La date d'un **événement** est stockée telle que le poste l'envoie.
**Fait, ce qui limite le dégât :** les postes lus (Lun'Acedia, en ses chemins relus) écrivent des dates en `Z`. Rien
dans le contrat ne l'impose. Un poste futur (Lun'Avaritia ? Lun'Luxuria ?) pourrait écrire autrement : **non vérifié**
pour ceux-là.

### Lun'Acedia : le modèle du tri et le digest lisent l'UTC (lun-acedia#162)

**Fait.** Le texte du mail donné au modèle porte une ligne « Date : » avec l'instant en UTC (`...Z`), la même pour le
tri et pour la synthèse du digest : un seul endroit l'écrit. Le modèle peut convertir lui-même, ou dire l'heure UTC.

**Fait, ce qui a déjà été fait le 04/12 et se réutilise.** Pour l'agent, tout instant en UTC rendu par un outil est
réécrit en heure de Paris avec son décalage (« 2026-12-04T00:06:00.000+01:00 ») avant que le modèle le lise, par une
aide qui existe et qui est testée sur un hiver et un été. **L'agent le fait déjà ; le tri et le digest, non.**

**Fait, l'heure de Paris du moment** est déjà dite à l'agent par sa consigne. Celle du tri ne l'est pas, et n'a pas
à l'être : la date du mail suffit.

### lun-anima#227, point 1 : réglé, hors du lot

**Fait.** Les heures des mails rendues à Natsume sont décalées d'une heure (23 h 06 contre 00 h 06) : la cause relevée
le 04/12 (l'heure UTC passait telle quelle de la réponse de l'agent à la phrase) est corrigée côté Lun'Acedia, par
l'aide ci-dessus. Les heures des cartes de l'agent sont écrites en heure de Paris explicitement (le doute de #227
« suit le fuseau du processus, non vérifié » est levé : **fait**). **Non vérifié :** que le modèle lise et redise
bien l'heure du décalage (aucune mesure au modèle dans ce lot ; le banc du 04/12 la mesurait). Les points 2 à 4 de
#227 sont ailleurs (lun-anima#225 et #238, ou déjà réglés par le relais).

### Les autres défauts de jour ou d'heure, lus dans les deux dépôts

| Défaut | Dépôt | Statut | Dans le lot ? |
|---|---|---|---|
| Heure limite d'un code d'appairage dite dans le fuseau du processus, deux endroits (la ligne imprimée et le journal de démarrage) ; le core, lui, dit Paris | Lun'Acedia | **fait** pour le code ; **non vérifié** pour le fuseau de l'image | oui (T3) |
| Date d'un événement de poste stockée telle quelle puis comparée à des bornes en `Z` | core | **fait** | oui (T2) |
| Jour de l'écran (journée de Natsume) faux deux jours par an | core, écran | **fait** | oui |
| Fuseau « Europe/Paris » écrit en dur (une dizaine d'endroits par dépôt) | les deux | **fait** | non : #125 |
| Jours de l'agenda calculés dans le fuseau du processus (début de jour, fin d'un événement d'un jour) | Lun'Acedia | **fait** | non : frôle #125 |
| Le Journal de Lun'Acedia groupé par jour du navigateur | Lun'Acedia | **fait** | non : voulu local |
| La fenêtre des souvenirs récents retranche sept fois 24 h : un jour de plus ou de moins après un changement d'heure, si le point de départ est à 5 h pile | core | **jugement**, départ non lu | non : issue à ouvrir |
| Un jour de sauvegarde écrit dans le fuseau du processus (nom de fichier) | les deux | **fait** | non : sans effet |

### Ce que le lot frôle de lun-anima#125

#125 (le fuseau en une donnée d'instance) est reportée à l'après-rodage par CrOliX (tri du 04/12). Le lot en est
voisin à trois endroits, et ne s'y étend pas :
- il **réutilise** l'aide de Paris de Lun'Acedia au lieu d'écrire un fuseau de plus ;
- il n'ajoute aucun « Europe/Paris » (les tests y passent le fuseau du processus à UTC, ce qui n'est pas du code) ;
- la seconde moitié de #162 (le fuseau écrit à plusieurs endroits) **est laissée à #125** : T4.

## Les points à trancher

Pour chacun : ce qui est su, la recommandation, ce qui la porte.

**T1. Le Journal du core : quel jour porte une ligne de 00:09 ? Tranché par CrOliX le 07/12 : b, le jour civil de
Paris.** Mémoire de la pesée, en trois lignes :
- *a.* Garder la journée de Natsume et dire vrai (titres suivant la journée de Natsume, jour de la semaine devant
  l'heure d'une ligne d'après minuit) : aucune migration, mais un changement d'écran, et le critère de #232 amendé.
- *b.* Grouper par jour civil de Paris, comme #232 le demande : un jour de plus stocké, une migration, un écran qui
  n'a rien à changer.
- *Pourquoi b :* c'est ce que l'issue demande et ce qu'un journal fait d'ordinaire ; la décision du 02/11 date
  d'avant le 30/11 et se réexamine. Le coût (la migration) est assumé, sans le NAS.

**Ce que la décision change, en comportement.**
- La vue du Journal groupe, pagine et filtre par jour civil de Paris. Une ligne de 00:09 le lundi est sous le lundi.
  Le jour stocké de Natsume reste, pour tous les autres lecteurs.
- « Aujourd'hui » est le jour civil en cours, de minuit à minuit ; « 7 jours » est les sept jours civils qui finissent
  aujourd'hui. Entre minuit et 5 h, « Aujourd'hui » montre donc les lignes depuis minuit (avant : la journée
  d'hier), et le plus ancien jour de « 7 jours » commence cinq heures plus tôt.
- **L'écart assumé avec le Bureau :** entre minuit et 5 h, le Bureau et la relecture de la nuit parlent encore de
  la journée d'hier ; le Journal parle du jour qui a commencé. Une ligne de 01:33 le lundi est sous le lundi au
  Journal, et dans la journée du dimanche pour le Bureau et pour la nuit. Aucun écran ne montre les deux côte à côte.
- **Le mot que Natsume lit du Journal suit le Journal**, donc le jour civil : elle compte « aujourd'hui » et
  « hier » comme l'écran les titre. **Jugement de Claude**, tiré du principe que le panneau montre ce que Natsume
  voit ; CrOliX peut le renverser, c'est un lecteur de moins à changer.
- **L'écran n'a rien à changer pour le titre :** il compare déjà le jour du groupe au jour civil de Paris. Les
  anciennes tâches d'écran (titres, marque) sont retirées. Seule reste la correction du jour de Natsume de l'écran,
  qui sert au Bureau et aux dépenses, pas au Journal.

**T2. Les dates d'événements de poste : dans le lot ?**
- *Su :* même défaut que #174, mêmes dégâts (une fenêtre de lecture mal bornée), même correction (lire la date comme
  un instant, l'écrire en `Z`, une ligne).
- **Recommandation : oui**, la même tâche. Sinon une date d'un poste ordonne bien le Journal, mais déborde d'une
  fenêtre de la lettre. *Ce qui la porte :* fait pour le défaut, jugement pour le « une ligne ».

**T3. L'heure limite du code d'appairage de Lun'Acedia : dans le lot ?**
- *Su :* une heure dite à CrOliX dans le fuseau du processus ; si l'image est en UTC, elle est dite avec une
  ou deux heures de retard. Le texte de #125 dit que la pile fixe le fuseau du processus ; un commentaire du code dit
  qu'elle n'en fixe aucun. **Non tranché sans le serveur.**
- **Recommandation : oui**, avec l'aide d'heure de Paris qui existe, sans toucher au fuseau. Deux lignes, aucun
  fuseau de plus.

**T4. La seconde moitié de lun-acedia#162 (le fuseau écrit à plusieurs endroits, en une constante) ?**
- *Su :* CrOliX l'avait validée le 04/12 (« fuseau en une constante d'instance »), et le même jour il a laissé
  lun-anima#125 (le fuseau en donnée d'instance) à l'après-rodage. Écarter cette moitié du lot est une proposition
  de Claude, pas une décision de CrOliX.
- **Recommandation : la laisser à #125.** Une constante partagée sans réglage déplace six littéraux sans rien
  changer pour l'utilisateur, et #125 la refera avec le réglage. *Ce qui la porte :* source (le tri du 04/12 pour
  #125) ; jugement pour le coût.

## Critères de fin

Tous se jouent en local : tests déterministes sans appel au modèle, puis l'instance locale sur la base de recette
et Chrome. Les entrées sont exactes et rejouables. Les jours sont ceux du calendrier de Paris (T1 = b).

**Le Journal du core (le serveur ; l'écran n'a rien à changer pour ces critères, un test le garde).**

1. **Une ligne d'après minuit, l'hiver.** Une ligne du lundi 7 décembre 2026 à 00:09 heure de Paris
   (`2026-12-06T23:09:00Z`), une à 01:33 (`2026-12-07T00:33:00Z`) et une du dimanche à 21:44
   (`2026-12-06T20:44:00Z`), avec « maintenant » le lundi à 08:00 heure de Paris (`2026-12-07T07:00:00Z`) : les deux
   premières sont dans le groupe du **lundi 7**, titré « Aujourd'hui », la troisième dans celui du dimanche 6, titré
   « Hier ». Dans le groupe du lundi, 01:33 est au-dessus de 00:09 (instant décroissant).
2. **La même, l'été.** Lundi 6 juillet 2026, 00:09 heure de Paris (`2026-07-05T22:09:00Z`) : sous le lundi 6.
3. **La coupe est à minuit, plus à 5 h.** 23:59 le dimanche 6 décembre (`2026-12-06T22:59:00Z`) est sous le 6 ;
   00:00 le lundi (`2026-12-06T23:00:00Z`) sous le 7. L'été : 23:59 le 5 juillet (`2026-07-05T21:59:00Z`) sous le 5,
   00:00 le 6 (`2026-07-05T22:00:00Z`) sous le 6. À 04:59 (`2026-12-07T03:59:00Z`) et à 05:00 (`04:00:00Z`), les deux
   lignes sont sous le même jour, le 7.
4. **Les filtres entre minuit et 5 h.** Avec « maintenant » le lundi 7 décembre à 03:00 heure de Paris
   (`2026-12-07T02:00:00Z`) : « Aujourd'hui » montre les lignes de 00:09 et de 01:33 et pas celle du dimanche à 21:44 ;
   « 7 jours » va du 1er décembre à aujourd'hui, avec une ligne du 1er à 00:00 (`2026-11-30T23:00:00Z`) et sans
   celle du 30 novembre à 23:59 (`2026-11-30T22:59:00Z`). Le nombre de lignes et la ligne la plus ancienne
   suivent. Une demande en cours du lundi à 01:33, ajoutée par la vue, est rangée comme les lignes de la table.
5. **Les changements d'heure, côté écran.** Le jour de Natsume de l'écran est celui du serveur pour chaque demi-heure
   du 27 au 31 mars 2026 et du 23 au 27 octobre 2026, dont : `2026-03-29T03:30:00Z` (05:30 à Paris) donne le 29 mars ;
   `2026-10-25T03:30:00Z` (04:30 à Paris) donne le 24 octobre ; `2026-03-29T02:30:00Z` (04:30) donne le 28 mars.
6. **Les changements d'heure, côté Journal.** Le dimanche 29 mars 2026, une ligne à 01:59 (`2026-03-29T00:59:00Z`) et
   une à 03:00 (`2026-03-29T01:00:00Z`) sont sous le 29, dans l'ordre des instants ;
   23:59 le 28 (`2026-03-28T22:59:00Z`) est sous le 28, 00:00 le 29 (`2026-03-28T23:00:00Z`) sous le 29,
   23:59 le 29 (`2026-03-29T21:59:00Z`) sous le 29.
   Le dimanche 25 octobre 2026, une ligne à 02:59 heure d'été (`2026-10-25T00:59:00Z`) et une à 02:00 heure d'hiver
   (`2026-10-25T01:00:00Z`) sont sous le 25, dans l'ordre des instants ; 00:00 le 25 (`2026-10-24T22:00:00Z`) est sous
   le 25, 23:59 le 24 (`2026-10-24T21:59:00Z`) sous le 24, 23:59 le 25 (`2026-10-25T22:59:00Z`) sous le 25.

**Le tri par instant (lun-anima#174).**

7. **Une date avec décalage.** Une carte de poste datée `2026-12-07T01:33:00+01:00` (00:33Z) et une datée
   `2026-12-07T00:40:00.000Z` : dans le Journal, la première vient **avant** la seconde dans l'ordre des étapes et
   dans l'ordre du jour ; en `+02:00` l'été, de même. Une date illisible reste remplacée par l'heure du core, comme
   aujourd'hui.
8. **La date stockée est en `Z`.** Après lecture d'une carte datée avec décalage, la date de la ligne et celle de son
   étape sont l'instant en `Z`, millisecondes comprises. Une date déjà écrite ainsi ne change pas d'un caractère ;
   une date en `Z` sans millisecondes les reçoit, pour que deux dates se comparent juste même lues comme du texte.
9. **Les événements (T2).** Un événement envoyé à `2026-12-07T04:30:00+01:00` (`2026-12-07T03:30Z`) est compté dans la
   fenêtre de la journée du dimanche, qui finit à `2026-12-07T04:00Z`. Comparée comme un texte, cette date passe
   après la borne : le test échoue aujourd'hui. L'événement se range dans l'ordre des instants avec ceux en `Z`,
   et il est dédoublonné comme avant (même identifiant).
10. **La file et le point du matin** rangent deux cartes, l'une en `+01:00`, l'autre en `Z`, par instant.

**Lun'Acedia (lun-acedia#162, T3).**

11. **Le tri et le digest lisent Paris.** Un mail dont la date est `2026-12-03T23:06:00.000Z` donne au modèle du tri
    « Date : 2026-12-04T00:06:00.000+01:00 » ; `2026-07-03T22:06:00.000Z` donne `2026-07-04T00:06:00.000+02:00`.
    Le digest écrit la même ligne, par le même endroit. Au changement d'heure : `2026-03-29T00:59:00.000Z` donne
    `01:59:00.000+01:00`, `2026-03-29T01:00:00.000Z` donne `03:00:00.000+02:00`, `2026-10-25T00:59:00.000Z` donne
    `02:59:00.000+02:00`, `2026-10-25T01:00:00.000Z` donne `02:00:00.000+01:00`.
12. **Ce qui ne change pas.** Une date illisible est donnée telle quelle. Le texte, l'objet, l'expéditeur du mail sont
    inchangés, et une ligne « Date : » écrite dans le corps du mail n'est pas touchée.
13. **L'heure limite du code d'appairage** s'écrit en heure de Paris : `2026-12-07T09:00:00Z` donne « 10:00 »,
    `2026-07-07T09:00:00Z` donne « 11:00 », le processus de test étant en UTC.

**Pour les deux dépôts.**

14. **Barrières vertes** (`lint`, `typecheck`, `format:check`, `npm test` de chaque dépôt), et `check` ici.
15. **Capture de l'instance locale (base de recette du core, voir « La recette locale »).** Le Journal affiche les
    lignes d'après minuit **sous le bon jour** après la migration d'une base écrite avant elle. Une seconde capture
    pour l'écran étroit (390 px). La capture montre la migration à l'œuvre ; elle ne prouve ni le titre entre minuit
    et 5 h ni la coupe à minuit, sauf jouée à ces heures : ceux-là restent prouvés par les tests.

**La migration et les lecteurs qui gardent la journée de Natsume (T1 = b).**

16. **Une base d'avant.** Une base construite avec le code d'avant la migration, avec une ligne à 00:09 le lundi 7
    décembre 2026 (`2026-12-06T23:09:00Z`), une à 21:44 le dimanche, une carte de poste datée
    `2026-12-07T00:33:00+01:00` (décalage), est ouverte par le code de la branche, puis le Journal est lu : les trois
    lignes sont sous leur jour civil (le 7, le 6, le 7) ; leur jour de Natsume n'a pas bougé (le 6, le 6, le 6) ;
    leurs identifiants et leurs étapes sont intacts. Une ligne dont la date est illisible (construite à la main) se
    lit sous le jour de Natsume qu'elle avait, et ni l'ouverture ni la lecture ne s'arrêtent. Une seconde lecture
    n'écrit plus rien.
17. **Le retour en arrière, simulé.** Sur la base migrée, une ligne écrite comme l'image précédente l'écrit (avec les
    colonnes d'avant, sans jour civil) est acceptée ; à la lecture suivante du Journal par la branche, elle est sous
    son jour civil.
18. **Les lecteurs.** Avec une ligne à 01:33 le lundi 7 décembre (`2026-12-07T00:33:00Z`) : la relecture de la nuit
    du dimanche 6 la contient, celle du lundi ne la contient pas ; avec « maintenant » le lundi à 08:00
    (`2026-12-07T07:00:00Z`), les trois dernières lignes faites du Bureau ne la contiennent pas, et le mot du
    Journal la compte dans « aujourd'hui », pas dans « hier ». Une demande en cours du lundi à 01:33, avec
    « maintenant » le lundi à 03:00 (`2026-12-07T02:00:00Z`) : sous le lundi au Journal, et encore dans la journée
    du Bureau. Un test chacun.
19. **Le retour en arrière, joué.** Le code de `main`, dans une copie de travail à part, ouvre une copie de la base
    de recette migrée : il démarre, écrit une ligne, rend le Journal, et une commande d'administration lit la base,
    sans erreur. La branche rouvre ensuite cette base : la ligne écrite par `main` est sous son jour civil.
20. **L'histoire rejouée.** Une base arrêtée avant l'import de l'ancien historique, avec de l'historique à rejouer,
    puis ouverte en entier par la branche, s'ouvre sans erreur : l'écriture d'une ligne, que cette migration passée
    appelle, ne nomme pas le jour neuf.

**Règle d'arrêt.**
- Un critère 1 à 14 ou 16 à 20 manqué : rien n'est livré.
- Le second passage du contradicteur sur la migration est fait (07/12). Si elle devait toucher une autre table que
  le Journal, ou une ligne autrement qu'en lui ajoutant son jour civil, le plan se réécrit et repasse chez lui.
- Si une tâche demande une mesure au modèle pour être jugée, elle sort du lot et part dans une issue.

## Les tâches

Une branche et une PR par dépôt de code, en brouillon, une seule version par dépôt à la fin. Chaque tâche de code
commence par son test rouge.

- [x] **1. Les tests rouges** (`lun:testeur`, d'abord) : les critères 1 à 13, 16 à 18 et 20, dans les tests
      existants du Journal, de l'écran, des événements, de la base et de Lun'Acedia. Les entrées sont celles écrites
      ci-dessus, sans variante. Trois listes sont figées ici avant le code : les tests existants qui décrivent le
      jour du Journal (groupes, filtres, pages), ceux qui comparent une date de poste au caractère près, et ceux de
      la base qui comptent les migrations pour construire une base d'avant (une migration de plus décale ce
      compte). Le testeur relève aussi chaque
      endroit du core où une date de poste est comparée comme un texte : la tâche 2 ne se dit faite que si tous lisent
      une date déjà écrite en `Z`. Rien du code de production.
- [x] **2. Les dates des postes en `Z`** (`lun:dev-core`, après 1, **en parallèle de 3, 4 et 5**). Une date de carte ou
      d'événement lisible est écrite en instant `Z` à l'endroit où elle entre dans le core ; une date illisible
      garde son comportement actuel. Aucune abstraction : la conversion d'une date en instant existe déjà dans le
      langage. Critères 7 à 10. Exclu : la vue du Journal et l'écran. **Ordre avec 4 :** les deux touchent
      l'écriture d'une ligne ; la tâche 4 prend la date de la tâche 2 pour calculer son jour, donc 2 se fusionne
      d'abord dans la branche.
- [x] **3. Le jour de Natsume de l'écran, juste** (`lun:dev-front`, après 1, **en parallèle de 2, 4 et 5**). L'écran
      calcule la journée de Natsume comme le serveur : heure de Paris avant 5 h, jour d'avant ; l'aide d'heure de
      Paris de l'écran existe. Critère 5. Exclu : le Journal (son titre compare déjà au jour civil, rien à y
      changer) et tout autre usage du jour civil de l'écran.
- [x] **4. Le jour civil du Journal** (`lun:dev-core`, après 1 et 2). Une migration, la dernière de la liste ordonnée,
      sans toucher les précédentes : elle **ajoute** un jour à la table (vide permis) et son index, et ne remplit
      rien : elle ne peut pas échouer sur une ligne. L'écriture d'une ligne ne change pas. Le jour civil est une
      valeur dérivée : chacun de ses deux lecteurs (la vue du Journal, le mot que Natsume en lit) remplit d'abord les
      lignes qui n'en ont pas, depuis leur instant, date avec décalage comprise, en une transaction ; une date
      illisible reçoit le jour de Natsume de la ligne. La vue du Journal (groupes, pages, filtres, nombre de lignes,
      ligne la plus ancienne) et le mot du Journal passent au jour civil ; « aujourd'hui » et « sept jours » se
      calculent avec l'aide de jour civil du core, qui existe. Les lignes calculées hors table portent deux jours :
      celui de Natsume, inchangé, et le civil, que seule la vue du Journal lit. **Aucun autre lecteur ne change.**
      Critères 1 à 4, 6, 16 à 18, 20. Exclu : la table des messages, les index existants, tout réglage de fuseau.
- [x] **5. Lun'Acedia** (un agent général, sous Sonnet : aucun agent n'est dédié à ce dépôt ; après 1, **en parallèle
      de 2, 3 et 4**). La ligne « Date : » du texte donné au modèle passe par l'aide d'heure de Paris déjà utilisée
      pour l'agent (tri et digest : un seul endroit). L'heure limite du code d'appairage passe par l'aide d'heure de
      Paris existante (T3). Critères 11 à 13. Exclu : le fuseau en dur, l'agenda, le Journal de Lun'Acedia.
- [x] **6. Relire** (`lun:reviewer`, pour chaque branche) : le diff contre ce plan, les critères, l'absence de
      fuseau écrit en dur de plus, et que la migration n'altère aucune ligne sauf pour y ajouter son jour. Un défaut de
      plus de jour ou d'heure vu dans le diff est noté, pas corrigé.
- [x] **7. Recette locale** (`lun:dev-front` ou Claude, après 4 et 5) : voir « La recette locale ». Une capture par
      largeur.
- [x] **8. Livrer** (`lun:livreur`) : une PR par dépôt de code en brouillon, liée à ce plan et aux issues ; lun-docs
      coche. Fusion, version et déploiement sur demande de CrOliX, le soir, une version pour les deux dépôts.

**Ce qui part en parallèle sans toucher les mêmes fichiers.** Après les tests rouges : la tâche 3 (écran), la
tâche 5 (Lun'Acedia) et la tâche 2 (dates des postes, core) ne partagent aucun fichier. La tâche 4 attend la 2 : elles
touchent toutes deux l'écriture d'une ligne du Journal. Les tâches 2 et 4 sont dans la même branche du core et se
commitent l'une après l'autre.

## La recette locale

Tout se joue avant la fusion, sans le NAS :
1. Les tests des critères 1 à 13, 16 à 18 et 20, verts.
2. **La preuve de la migration.** Une base de recette est écrite **avant** la migration, par le code de `main` (le
   jeu de recette du core, qui sème des lignes), avec des lignes à 00:09 et à 01:33 du jour civil courant, et une
   carte de poste datée avec décalage. Elle est copiée. L'instance locale du core, sur la branche, l'ouvre : le Journal,
   dans Chrome à deux largeurs, montre ces lignes **sous le jour civil**, la ligne la plus récente du jour en haut.
   La copie, rouverte par le code de `main`, puis par la branche : c'est le critère 19, le retour en arrière joué.
3. L'horloge de l'instance locale : si elle se règle, la capture de 03:00 le prouve ; sinon, le critère 4 reste un
   test.
4. Une carte de poste envoyée avec une date en `+01:00` à l'instance locale (un poste simulé) : sa ligne se range
   par instant.
5. Lun'Acedia en local : un mail daté en UTC, tri lancé avec un modèle simulé qui rend le texte reçu ; la ligne
   « Date : » est en heure de Paris.

## Ce que la recette locale a rendu

Jouée le 07/12, sans le NAS, sur des bases jetables aux données inventées.

**Les barrières.** Le core : 274 fichiers de tests, 4 699 tests passés, 2 ignorés ; lint, typage et format verts.
Lun'Acedia : 111 fichiers, 1 821 tests passés ; lint, typage, format et contrôle de dépôt public verts. Les tests
d'abord : 22 tests neufs rouges dans le core et 15 dans Lun'Acedia avant le code, verts après.

**La migration, sur une base écrite par le code de `main`** (lignes à 21:44 le dimanche 6 décembre, puis à 00:09,
00:40, 01:33 et 09:00 le lundi 7) :
- lue par `main` : quatre lignes sous le dimanche, une sous le lundi. C'est le défaut de lun-anima#232, rejoué ;
- ouverte par la branche : quatre lignes sous le lundi 7, une sous le dimanche 6. Cinq lignes remplies à la première
  lecture du Journal, aucune à la seconde ; cinq lignes et cinq étapes avant comme après.

**Le retour en arrière, joué (critère 19).** Le serveur de `main` démarre sur la base migrée et y écrit lui-même une
ligne ; son code en écrit une autre ; le Journal se lit, groupé par journée de Natsume comme avant ; une commande
d'administration lit la base ; rien au journal d'erreurs. La branche rouvre ensuite la base : les deux lignes écrites
par `main` reçoivent leur jour civil et se rangent sous le lundi.

**L'écran (critère 15).** L'instance locale de la branche, dans Chrome à 1440 px et à 390 px : « Aujourd'hui lundi 7
décembre » porte les lignes de 00:09 et de 01:33, « Hier dimanche 6 décembre » celle de 21:44.

**Ce que la recette a montré en plus.**
- Une ligne **déjà écrite** avec un décalage avant le lot garde sa date brute : elle est sous le bon jour, mais mal
  rangée dans ce jour (00:40 au-dessus de 01:33). Le lot ne réécrit pas les lignes existantes, c'était écrit ; aucune
  ligne de ce genre n'est connue sur l'instance. Suivi : lun-anima#240.
- En relisant le diff, Claude a corrigé un effet de bord : la boucle de lecture comparait la réponse brute d'un
  poste aux cartes sauvées, désormais normalisées ; un poste qui daterait avec un décalage aurait fait republier la
  file à chaque lecture. Un test le garde.

**Ce qui s'est fait autrement que prévu.** Les tâches 3 et 5 étaient triviales (une ligne à l'écran, trois dans
Lun'Acedia) : Claude les a codées lui-même, sans agent ; chacune a été relue. La recette n'a pas simulé de poste
envoyant une date avec décalage à l'instance locale (point 4 de la recette) : les tests le prouvent seuls. Le titre
du Journal entre minuit et 5 h n'est prouvé que par les tests, l'horloge de l'instance locale ne se réglant pas.

**La relecture** n'a rien de bloquant. Elle a vérifié que les deux seuls lecteurs du jour civil remplissent d'abord,
et relevé des restes, hors lot, dans lun-anima#240 et lun-acedia#168 : un événement à date non canonique rejoué
après la mise à jour serait gardé deux fois ; l'outil par lequel Natsume relit une journée reste sur la journée de
5 h à 5 h alors que l'écran range par jour civil.

## Ce qui ne se prouve que sur l'instance

À jouer le soir où le lot est déployé, par CrOliX ou par Claude, en lecture seule :
- **la migration sur la vraie base** : elle ajoute le jour au démarrage du core déployé, et la première lecture du
  Journal le remplit. Le Journal après minuit sur de vraies lignes (celles du 06/12 et du 07/12 d'abord) : sous
  leur jour de Paris ; le nombre total de lignes inchangé ; la porte de prod copie la base avant chaque mise à
  jour, c'est le filet ;
- un vrai mail du soir : sa ligne « Date : » dans le tri (visible au journal du tri, si Lun'Acedia le garde) ;
- l'heure limite du code d'appairage au prochain appairage, contre l'horloge ;
- que les postes rendent des dates en `Z` en pratique : un coup d'œil à une carte réelle du Journal.

Ce que le lot ne prouve pas du tout : que le modèle redise l'heure de Paris du tri et du digest (aucune mesure au
modèle). C'est l'affaire de la première synthèse du digest lue au panneau.

## Ce que le lot risque, et le retour en arrière

- **Une migration du Journal, une seule.** Elle ajoute un jour vide à la table et un index, sans lire ni réécrire
  aucune ligne : elle ne dépend pas des données, donc elle ne peut pas arrêter le démarrage sur une ligne. La porte
  de prod copie la base avant chaque mise à jour : c'est le retour sûr, qui rend la base d'avant.
- **Le remplissage se fait à la lecture.** La première lecture du Journal après la mise à jour parcourt toutes les
  lignes une fois, en une transaction ; les suivantes ne remplissent que les lignes neuves. Une lecture écrit donc
  dans la base : c'est le prix d'une écriture de ligne laissée intacte et d'une migration qui ne peut pas échouer.
  Le Journal tient en milliers de lignes. **Non vérifié :** le nombre réel sur l'instance.
- **Retour en arrière sans restaurer la copie.** Lu dans l'ouverture de la base : une image plus ancienne ne refuse
  pas une base dont le numéro de version est plus grand, elle ne joue simplement pas la migration ; ses écritures
  ne nomment pas le jour neuf et restent valides. Elle range le Journal par journée de Natsume, comme avant.
  Remonter ensuite ne laisse rien de travers : les lignes écrites entre-temps reçoivent leur jour civil à la
  lecture. **À prouver :** critères 17 (simulé) et 19 (joué avec le code de `main`).
- **Une migration déjà passée n'est jamais réécrite** (règle de la liste), et le code qu'elle appelle non plus :
  l'import de l'ancien historique écrit des lignes par l'écriture commune, qui ne nomme donc pas le jour neuf
  (critère 20).
- **Une date de ligne illisible** ne peut pas être écrite aujourd'hui (l'ajout d'une ligne calcule déjà un jour sur
  elle) : si une telle ligne existait, elle se lirait sous son jour de Natsume.
- **L'écart avec le Bureau** (voir T1) est un choix, pas un risque ; il se relit à la recette.

## Les objections du contradicteur

Passage du 07/12. Le contradicteur a relu neuf faits du plan dans le code : six confirmés, trois non lus (les
événements de poste, les dates en `Z` des postes, le point réglé de lun-anima#227). Claude a relu lui-même le jour
gardé par le Journal et le titre de l'écran.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** Le critère 6 annonçait le dimanche pour des lignes d'avant 5 h, qui sont de la journée du samedi. | **Retenue.** Critère 6 réécrit, pour a et pour b. |
| **Bloquante.** Le critère 9 passait sans correctif : son entrée se range bien même comparée comme un texte. | **Retenue.** Entrée remplacée par une date que le texte range mal. |
| **Sérieuse.** T1 amende le critère écrit par CrOliX sans qu'il ait tranché. | **Retenue.** T1 est réécrit : la décision est à CrOliX, les deux choix sont pesés, et Claude recommande maintenant b. |
| **Sérieuse.** Une lecture plus courte : ne changer que le titre. | **Écartée, et dite** dans T1 : à 9 h, elle ne change rien à ce que CrOliX a vu. |
| **Sérieuse.** La marque « lun. » est un changement d'écran sans avis de design. | **Retenue.** Elle n'existe que dans le choix a, que CrOliX tranche sur maquette. |
| **Sérieuse.** La capture ne prouve pas le titre de nuit. | **Retenue.** Le critère 15 dit ce qu'elle prouve. |
| **Sérieuse.** Les dates comparées comme un texte sont plus nombreuses qu'« une ligne ». | **Retenue.** La tâche 1 en fige la liste ; la tâche 2 ne se dit faite que si toutes lisent du `Z`. |
| **Mineure.** La tâche 6 sans agent ; le niveau de la part Lun'Acedia. | **Retenue** pour l'agent. Le niveau reste celui du lot. |
| **Décision.** CrOliX a tranché T1 le 07/12 : **b, le jour civil.** | **Retenue.** La marque « lun. » et le titre par journée de Natsume disparaissent ; une migration du Journal, un jour de plus, entre. L'écran n'a plus rien à changer pour le Journal. |

**Second passage, sur la migration (07/12).** Claude a relu chaque objection dans le code : toutes tiennent.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** Une migration passée rejoue l'ancien historique par l'écriture commune d'une ligne : si cette écriture nomme le jour neuf, une base ancienne ne s'ouvre plus. | **Retenue.** L'écriture d'une ligne ne change pas ; le jour civil est rempli à la lecture. Critère 20. |
| **Bloquante.** Une ligne sans jour civil (date illisible, ligne de l'image précédente) disparaît de la vue. | **Retenue.** Aucune ligne n'est lue sans jour civil : le lecteur remplit d'abord. |
| **Sérieuse.** Remplir à chaque démarrage est inutile. | **Retenue.** Plus de remplissage au démarrage, ni dans la migration. Le repli à la lecture proposé est remplacé par le remplissage à la lecture, qui ne laisse aucune ligne sous le mauvais jour. |
| **Sérieuse.** Les lignes calculées hors table n'ont qu'un jour, lu par le Journal et par le Bureau. | **Retenue.** Elles en portent deux ; critère 18. |
| **Sérieuse.** Les critères 16 et 17 ne font que simuler le retour en arrière. | **Retenue.** Critère 19 : le code de `main` ouvre la base migrée. |
| **Sérieuse.** Un échec de la migration sur une ligne bloque le démarrage. | **Retenue.** La migration ne lit plus aucune ligne. |
| **Mineure.** L'écart avec le Bureau est dit trop doucement ; le mot du Journal dirait « hier » pour une ligne titrée « Aujourd'hui ». | **Retenue.** Le mot du Journal suit le Journal (jugement de Claude, dit dans T1). |
| **Une voie sans jour stocké** (calculer à la lecture) existe, au prix d'un balayage par page et de bornes comparées comme du texte. | **Écartée**, comme le contradicteur : le jour stocké évite ces comparaisons. |

## Non vérifié

- Le fuseau du processus de l'image de Lun'Acedia : son image n'en fixe aucun (lu) ; ce que le lancement fixe sur le
  serveur n'est pas lu. Le plan n'en dépend pas ; T3 le dit.
- Que tous les chemins d'un poste écrivent des dates en `Z` : lu pour les événements de Lun'Acedia et de
  Lun'Avaritia, qui écrivent la forme canonique ; pas relu pour chaque carte.
- Qu'aucune ligne du Journal de l'instance n'ait déjà une date avec décalage : la base n'est pas lue.
- Si l'horloge de l'instance locale peut se régler : sinon le filtre entre minuit et 5 h ne se prouve que par les tests.
- Que l'image précédente relise sans erreur la base migrée : **lu** (elle ne joue pas la migration et n'en refuse
  pas la base), **non joué** : c'est le critère 17.
- Que la liste des lecteurs du jour stocké soit complète : lue dans le code de `main` à l'aide du graphe et d'une
  recherche du nom de la colonne ; les tests et les jeux de recette qui écrivent une ligne à la main n'ont pas tous été
  lus.
- Le nombre de lignes du Journal de l'instance, donc la durée du remplissage : la base n'est pas lue.
- La fenêtre des souvenirs récents après un changement d'heure : jugement, le point de départ n'a pas été lu.
- Qu'un agent d'exécution existe pour Lun'Acedia : la liste ne le propose pas ; la tâche 6 s'écrit pour un
  développeur général, à confirmer.
- Que le modèle du tri et le digest lisent mieux une date avec décalage qu'une date en UTC : non mesuré, sorti du lot
  par le cadre. L'agent l'a déjà reçue ainsi le 04/12.
