# Le lot « les heures » : les jours et les heures dits au bon fuseau. Plan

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
> dépôts, un écran (le Journal) et une décision visible (T1). Le niveau ne descend à `trivial` que pour la part
> Lun'Acedia, si CrOliX la sépare.
>
> **État :** brouillon du 07/12, écrit par Claude, attaqué par le contradicteur le même jour et amendé (voir « Les
> objections du contradicteur »). À valider par CrOliX, T1 d'abord. Rien n'est codé.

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
- La base : aucune migration, aucun champ ajouté.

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
jour. Le critère de fin de lun-anima#232 (« une entrée de 00:09 tombe sous son jour de Paris ») contredit le
découpage voulu : voir T1.

**Fait, les autres écrans qui datent.**
- Le Bureau (les trois dernières lignes faites, « Depuis ce matin »), la lettre, le bilan et les filtres du Journal
  utilisent la journée de Natsume, à 5 h. Ils sont cohérents entre eux.
- Le filtre « Aujourd'hui » du Journal montre donc la journée de Natsume ; entre minuit et 5 h, il montre la journée
  d'hier, que le titre de groupe appelle « Hier ». Fait, par lecture : à rejouer en test.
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

**T1. Le Journal du core : quel jour porte une ligne de 00:09 ?**
- *Su :* le découpage à 5 h est voulu (source, 02/11) ; le titre « Hier » le contredit ; le critère de lun-anima#232
  suppose l'autre découpage.
- *a. Garder la journée de Natsume, dire vrai.* Les titres « Aujourd'hui » et « Hier » suivent la journée de
  Natsume (comme le filtre et le Bureau), et une ligne dont le jour civil n'est pas celui de son groupe porte le
  jour de la semaine abrégé devant son heure (« lun. 00:09 »). Aucune migration ; rien de changé pour le Bureau,
  la lettre, le bilan. Coût : un écran, une marque.
- *b. Grouper par jour civil de Paris.* Une ligne de 00:09 tombe sous le lundi, comme le demande #232. Coût : le jour
  stocké sert aussi à la journée de Natsume (Bureau, relecture de la veille, bilan) : il faut un second jour stocké
  et une migration des lignes existantes ; le filtre « Aujourd'hui » et le Bureau diraient deux choses.
- *Ce que chacun change à 9 h le lundi.* Avec a, les lignes de 00:00 et de 01:33 restent sous « Hier dimanche 6 »,
  marquées « lun. ». Avec b, elles montent sous « Aujourd'hui lundi 7 ». Ne changer que le titre du groupe, sans
  marque, ne change rien à ce que CrOliX a vu à 9 h : cette lecture plus courte ne répond pas à l'issue.
- *Ce qui pèse pour a :* aucune migration, le serveur intact, le Journal cohérent avec le Bureau et la lettre. Mais
  la marque est un changement d'écran qui demande l'avis de CrOliX sur sa forme, et le critère qu'il a écrit dans
  #232 dit l'inverse.
- *Ce qui pèse pour b :* c'est ce que l'issue demande et ce qu'un journal fait d'ordinaire ; l'écran titre déjà par
  jour civil et n'a rien à changer. Le coût est côté serveur : un jour civil gardé à côté de la journée de Natsume,
  rempli pour les lignes existantes, et le Journal groupe, pagine et filtre dessus. Les autres lecteurs gardent la
  journée de Natsume. Entre minuit et 5 h, le filtre « Aujourd'hui » du Journal et le Bureau ne montrent pas la
  même journée : c'est voulu, et dit.
- **La décision est à CrOliX.** Le rédacteur du plan recommandait a (le moins de code). Après le contradicteur,
  **Claude recommande b** : la décision du 02/11 date d'avant le 30/11, donc à éprouver, et le critère de l'issue
  est le dernier mot de CrOliX. *Ce qui la porte :* source (#232), fait (l'écran titre déjà par jour civil),
  jugement pour le coût de la migration.
- *Selon le choix :* avec a, les tâches 4 et 5 se jouent et le critère de #232 est amendé dans l'issue. Avec b, les
  tâches 4 et 5 sautent, les critères 1 à 4 et 6 se réécrivent pour le jour civil, une tâche « le jour civil du
  Journal » s'ajoute au core, et la ligne « aucune migration » de ce plan tombe.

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
et Chrome. Les entrées sont exactes et rejouables. Les critères 1 et 2 supposent la recommandation a de T1.

**Le Journal du core (écran et serveur).**

1. **Une ligne d'après minuit, l'hiver.** Une ligne datée du lundi 7 décembre 2026 à 00:09 heure de Paris
   (`2026-12-06T23:09:00Z`) et une à 01:33 (`2026-12-07T00:33:00Z`), un jour où « maintenant » est le lundi 08:00
   heure de Paris : elles sont dans le groupe du dimanche 6, titré « Hier », avec le jour de la semaine « lun. »
   devant leur heure ; une ligne de 21:44 le dimanche n'a pas de marque. Triées par instant.
2. **La même, l'été.** Lundi 6 juillet 2026, 00:09 heure de Paris (`2026-07-05T22:09:00Z`) : même résultat.
3. **La coupe à 5 h.** Une ligne à 04:59 heure de Paris (`2026-12-07T03:59:00Z`) est dans le groupe du dimanche, une
   ligne à 05:00 (`04:00:00Z`) dans celui du lundi. Pareil l'été.
4. **Le titre entre minuit et 5 h.** Avec « maintenant » à 03:00 heure de Paris le lundi 7 décembre : le groupe du
   dimanche est titré « Aujourd'hui » et le filtre « Aujourd'hui » le montre ; à 08:00, il est titré « Hier ». Un
   test de l'écran et un test du serveur disent le même jour.
5. **Les changements d'heure.** Le jour de Natsume de l'écran est celui du serveur pour chaque demi-heure du
   27 au 31 mars 2026 et du 23 au 27 octobre 2026, dont : `2026-03-29T03:30:00Z` (05:30 à Paris) donne le 29 mars ;
   `2026-10-25T03:30:00Z` (04:30 à Paris) donne le 24 octobre ; `2026-03-29T02:30:00Z` (04:30) donne le 28 mars.
6. **Le jour de changement d'heure dans le Journal.** Le dimanche 29 mars 2026, une ligne à 01:59 (`00:59Z`) et une à
   03:00 (`01:00Z`) sont dans le même groupe, dans l'ordre des instants : celui du samedi 28 avec a (elles sont
   avant 5 h, marquées « dim. »), celui du dimanche 29 avec b. Le dimanche 25 octobre 2026, une ligne à 02:59 heure
   d'été (`00:59Z`) et une à 02:00 heure d'hiver (`01:00Z`) de même : groupe du samedi 24 avec a, du dimanche 25
   avec b.

**Le tri par instant (lun-anima#174).**

7. **Une date avec décalage.** Une carte de poste datée `2026-12-07T01:33:00+01:00` (00:33Z) et une datée
   `2026-12-07T00:40:00.000Z` : dans le Journal, la première vient **avant** la seconde dans l'ordre des étapes et
   dans l'ordre du jour ; en `+02:00` l'été, de même. Une date illisible reste remplacée par l'heure du core, comme
   aujourd'hui.
8. **La date stockée est en `Z`.** Après lecture d'une carte datée avec décalage, la date de la ligne et celle de son
   étape sont l'instant en `Z`. Une date déjà en `Z` ne change pas d'un caractère.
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
15. **Capture de l'instance locale (base de recette du core).** Le Journal affiche, avec des lignes semées à 00:09 et
    01:33 du jour civil courant : le titre de groupe, la marque « lun. » (ou le jour réel), l'ordre. Une seconde
    capture pour l'écran étroit (390 px). La capture n'est pas un critère de logique : elle montre la marque posée et
    lisible. Elle ne prouve ni le titre entre minuit et 5 h ni la coupe à 5 h, sauf jouée à ces heures : ceux-là
    restent prouvés par les tests.

**Règle d'arrêt.**
- Un critère 1 à 14 manqué : rien n'est livré.
- Si T1 reste sans réponse, les critères 1 à 6 et les tâches 4 et 5 attendent ; les autres partent.
- Si une tâche demande une mesure au modèle pour être jugée, elle sort du lot et part dans une issue.
- Pas de migration : si elle devient nécessaire (T1, b), le plan se réécrit et repasse chez le contradicteur.

## Les tâches

Une branche et une PR par dépôt de code, en brouillon, une seule version par dépôt à la fin. Chaque tâche de code
commence par son test rouge.

- [ ] **1. Les tests rouges** (`lun:testeur`, d'abord, après la réponse à T1) : les critères 1 à 13, dans les tests
      existants du Journal, de l'écran, des événements et de Lun'Acedia. Les entrées sont celles écrites ci-dessus,
      sans variante. Deux listes sont figées ici avant le code : les tests existants qui décrivent le titre
      « Hier » ou le jour de Natsume de l'écran, et ceux qui comparent une date de poste au caractère près. Le
      testeur relève aussi chaque endroit du core où une date de poste est comparée comme un texte : la tâche 2 ne
      se dit faite que si tous lisent une date déjà écrite en `Z`. Rien du code de production.
- [ ] **2. Les dates des postes en `Z`** (`lun:dev-core`, **en parallèle des tâches 3 à 5 et 6**, fichiers distincts).
      Une date de carte ou d'événement lisible est écrite en instant `Z` à l'endroit où elle entre dans le core ;
      une date illisible garde son comportement actuel. Aucune abstraction : la conversion d'une date en instant
      existe déjà dans le langage. Critères 7 à 10. Exclu : la liste des événements du Journal et l'écran.
- [ ] **3. Le jour de Natsume de l'écran, juste** (`lun:dev-front`, **en parallèle de 2 et 6**). L'écran calcule la
      journée de Natsume comme le serveur : heure de Paris avant 5 h, jour d'avant ; l'aide d'heure de Paris de
      l'écran existe. Critère 5. Exclu : tout autre usage du jour civil de l'écran (il est juste).
- [ ] **4. Les titres du Journal** (`lun:dev-front`, après 3). Le titre « Aujourd'hui » / « Hier » compare le jour du
      groupe à la journée de Natsume. Critères 3 et 4. Le serveur n'est pas touché.
- [ ] **5. La marque « lun. »** (`lun:dev-front`, après 4, **seulement si T1 = a**). Une ligne dont le jour civil de
      Paris n'est pas celui de son groupe porte le jour de la semaine abrégé devant l'heure, dans l'écran large et
      l'écran étroit, au gabarit existant, sans nouvelle couleur ni composant. Critères 1, 2, 6 et la capture 15.
      L'accessibilité : la marque est lue par un lecteur d'écran (« lundi 00:09 »). Exclu : l'écran de détail d'une
      ligne.
- [ ] **6. Lun'Acedia** (un agent général, sous Sonnet : aucun agent n'est dédié à ce dépôt ; **en parallèle de 2
      et 3**).
      La ligne « Date : » du texte donné au modèle passe par l'aide d'heure de Paris déjà utilisée pour
      l'agent (tri et digest : un seul endroit). L'heure limite du code d'appairage passe par l'aide d'heure de
      Paris existante (T3). Critères 11 à 13. Exclu : le fuseau en dur, l'agenda, le Journal de Lun'Acedia.
- [ ] **7. Relire** (`lun:reviewer`, pour chaque branche) : le diff contre ce plan, les critères, et l'absence de
      fuseau écrit en dur de plus. Un défaut de plus de jour ou d'heure vu dans le diff est noté, pas corrigé.
- [ ] **8. Recette locale** (`lun:dev-front` ou Claude, après 5 et 6) : lancer l'instance locale du core sur la base de
      recette, semer les lignes de la capture, ouvrir le Journal dans Chrome à deux largeurs, lire le titre, la
      marque et l'ordre. Une capture par largeur.
- [ ] **9. Livrer** (`lun:livreur`) : une PR par dépôt de code en brouillon, liée à ce plan et aux issues ; lun-docs
      coche. Fusion, version et déploiement sur demande de CrOliX, le soir, une version pour les deux dépôts.

## La recette locale

Tout se joue avant la fusion, sans le NAS :
1. Les tests des critères 1 à 13, verts.
2. L'instance locale du core, base de recette : le Journal à deux largeurs, avec les lignes de 00:09 et de 01:33
   du jour civil courant et un « maintenant » réel. L'écran ne montre « Aujourd'hui » à 03:00 que si l'horloge
   de l'instance locale se règle : sinon ce critère reste un test d'écran, et la capture ne le prouve pas.
3. Une carte de poste envoyée avec une date en `+01:00` à l'instance locale (un poste simulé) : sa ligne se range
   par instant.
4. Lun'Acedia en local : un mail daté en UTC, tri lancé avec un modèle simulé qui rend le texte reçu ; la ligne
   « Date : » est en heure de Paris.

## Ce qui ne se prouve que sur l'instance

À jouer le soir où le lot est déployé, par CrOliX ou par Claude, en lecture seule :
- le Journal après minuit sur de vraies lignes (la première nuit) : la marque et le titre ;
- un vrai mail du soir : sa ligne « Date : » dans le tri (visible au journal du tri, si Lun'Acedia le garde) ;
- l'heure limite du code d'appairage au prochain appairage, contre l'horloge ;
- que les postes rendent des dates en `Z` en pratique : un coup d'œil à une carte réelle du Journal.

Ce que le lot ne prouve pas du tout : que le modèle redise l'heure de Paris du tri et du digest (aucune mesure au
modèle). C'est l'affaire de la première synthèse du digest lue au panneau.

## Ce que le lot risque, et le retour en arrière

- **Aucune migration, aucune donnée réécrite.** Les lignes déjà au Journal restent telles quelles ; une date
  stockée avec décalage, s'il en existe, garde son ordre d'aujourd'hui. **Non vérifié :** qu'il n'y en ait aucune.
- **Retour en arrière :** remettre l'image précédente de chaque dépôt ; rien dans la base n'en dépend.
- **Le risque propre à l'écran :** la marque ajoute un mot devant l'heure ; sur 390 px, elle ne doit pas casser la
  ligne : la capture le vérifie.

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

## Non vérifié

- Le fuseau du processus de l'image de Lun'Acedia (le texte de #125 et un commentaire du code se contredisent) : seul
  le serveur le dit. Le plan n'en dépend pas ; T3 le dit.
- Que tous les chemins d'un poste écrivent des dates en `Z` : lu en partie pour Lun'Acedia, pas pour les autres.
- Qu'aucune ligne du Journal de l'instance n'ait déjà une date avec décalage : la base n'est pas lue.
- Si l'horloge de l'instance locale peut se régler : sinon la coupe à 5 h ne se prouve que par les tests.
- La fenêtre des souvenirs récents après un changement d'heure : jugement, le point de départ n'a pas été lu.
- Qu'un agent d'exécution existe pour Lun'Acedia : la liste ne le propose pas ; la tâche 6 s'écrit pour un
  développeur général, à confirmer.
- Que le modèle du tri et le digest lisent mieux une date avec décalage qu'une date en UTC : non mesuré, sorti du lot
  par le cadre. L'agent l'a déjà reçue ainsi le 04/12.
