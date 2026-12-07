# La lettre du matin se tire de l'état réel des cartes. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#191 (la lettre du 30/11, ses cartes dites de trois façons, relevé du 07/12
> en dernier commentaire) et lun-anima#179 (le contrôle des nombres), **pour la seule moitié qui touche les cartes**.
> Ce plan ne décrit que des comportements vus de l'extérieur ; le détail du code est dans leurs commentaires.
>
> **Suite de :** [la troisième marche du relais](2026-12-06-relais-troisieme-marche.md) (3a), dont il reprend la
> méthode : le code écrit l'état en données, aucune phrase n'entre dans les consignes. C'est un point de la file
> « L'instance » de [la suite](2026-12-03-la-suite.md).
>
> **Niveau proposé :** `niveau:standard` (tri de l'inbox du 04/12). La lettre est une routine ; Natsume ne la lit
> qu'à travers le contexte du jour, qui n'est pas touché ici.
>
> **État :** brouillon du 07/12, écrit par Claude, attaqué par le contradicteur le même jour et amendé (voir « Les
> objections du contradicteur »). **Validé par CrOliX le 07/12**, L1 à L4 tranchés selon les recommandations : un seul
> compte, titre de la notification compris ; l'état rendu à la phrase du jour, à l'essai (choix a) ; pas de contrôle
> par mots ; une branche et une PR. **Mesuré le 07/12 : L1 tient, L2 est retiré** (voir « Ce que la mesure a
> rendu »).

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/letter-from-card-state` | #191, #179 (cartes seulement) | `niveau:standard` |
| lun-docs | `docs/plan-lettre` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia | aucune | sans objet | sans objet |

**But.** Que la lettre du matin ne dise des cartes que ce que leur état dit à l'heure où elle s'écrit : un seul compte,
le même dans la tête de la lettre, dans son corps, dans le titre du Journal et dans la note de correction. Le
rodage a commencé le 07/12, « seule » est allumée : une lettre fausse sur les cartes y est lue chaque matin.

**Ce que la marche ne traite qu'à moitié, dit d'emblée.** Ce que CrOliX a vu en premier le 07/12 (deux cartes
retirées nommées, une question du 30/11 revenue) n'est pas dans la lettre mais dans la phrase du jour. La lettre se
corrige par le code, avec certitude (L1). La phrase du jour ne reçoit qu'un remède à l'essai (L2) ; la question du
30/11 part à une issue neuve.

**Ce que la marche ne change pas.**
- Les consignes écrites au modèle (celle de la lettre, celle du contexte du jour) : aucune phrase ajoutée ni retirée.
  Le 02/12 et le 03/12, une règle de plus a manqué son seuil au banc.
  Ce qui change est de la donnée que le code lui rend.
- Le droit (« seule »), les gestes, la nuit, Lun'Acedia, Lun'Avaritia, la forme stockée de la lettre.
- Le fil de la veille et les questions ouvertes « en suspens » : voir « Ce qui part ailleurs ».

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu dans le code sur `main`, core 0.7.2), **source** (décision écrite) ou
**jugement** (de Claude, à éprouver).

### Deux textes, pas un

**Fait.** Ce que CrOliX lit « en tête » le 07/12 n'est pas la lettre. C'est la **phrase du jour**, une phrase unique
que le modèle écrit pendant la même routine de 07:30, avec le contexte chaud de la journée. Le Bureau l'affiche
au-dessus de la lettre ; la lettre, elle, tient en trois paragraphes (la nuit, la journée, l'attention). Les deux
textes ne partagent aucune donnée sur les cartes.

**Fait, la lettre.** Le modèle reçoit l'identité de Natsume, la consigne de la lettre et un bloc de faits écrit par le
code : la nuit, la journée, l'attention. Il ne reçoit ni le fil de la veille, ni le contexte chaud, ni les questions
ouvertes. Le code écrit lui-même : les faits (chaque nombre avec sa fenêtre, les totaux déjà additionnés), le titre de
la
lettre au Journal, la note de correction d'un passage suivant, et toute la lettre quand le modèle échoue (repli).

**Fait, la phrase du jour.** Le modèle la tire de cinq entrées : le portrait de CrOliX, les souvenirs des sept derniers
jours (le 30/11 est encore dedans le 07/12, bord inclus), le récit des deux derniers jours, le « point du matin » et les
fiches de Lun'Avaritia. Le point du matin liste **cinq éléments au plus**, dont les cartes en attente telles que le
cache les a lues : sans compte, sans état en mots, sans le filtre des gestes en cours qu'applique la file.
La consigne dit
« n'invente rien ». **Rien ne vérifie la phrase**, ni ses nombres, ni ses cartes. Le contexte long est écrit par le
même appel, avec les mêmes entrées, et Natsume le relit à chaque échange. Dans le point, un titre de carte est une
ligne nue parmi les alertes et les échéances : rien ne dit au modèle que c'est une carte, ni qu'elle attend.

### Le contrôle des nombres de la lettre (lun-anima#179)

**Fait.** Le contrôle ne porte que sur les **chiffres** de la lettre du modèle : tout nombre écrit en chiffres doit
figurer quelque part dans les faits, où que ce soit (il y a toujours la date, l'heure, les bornes des fenêtres). Il ne
voit ni un zéro écrit en toutes lettres (« aucune carte »), ni un nombre juste mis au mauvais endroit. Une lettre qui
échoue deux fois est remplacée par celle du code. Il n'y a pas de contrôle de la phrase du jour.

### D'où vient chaque écart du 07/12

| Écart | Cause lue dans le code | Statut |
|---|---|---|
| « Aucune carte à trancher » puis « 6 cartes basses » | Le code range les cartes en deux compteurs : « à trancher » (importance normale ou haute) et « basses ». Les propositions de tri de Lun'Acedia sont basses. Le bloc de faits écrit donc « Aucune carte à trancher » (compte zéro) puis « Cartes d'importance basse : 6 ». Le panneau, lui, compte les six dans « À trancher » (la file additionne tout). Les deux sont vrais dans leur définition, contradictoires pour CrOliX. | **fait** pour la cause, **jugement** pour « c'est un palier à fusionner » |
| Le titre « La lettre du matin. » sans compte | Le titre ne compte que le premier compteur (zéro ici) et les échéances. Le 05/12, trois cartes non basses donnaient « 3 cartes à trancher ». | **fait** |
| La note de correction d'un second passage | Même défaut : elle ne mesure que le premier compteur, une carte basse de plus ne se dit pas. | **fait** (lu), non vu sur l'instance |
| Deux cartes retirées nommées dans la phrase du jour | La phrase du jour n'a aucune source sûre sur les cartes : ni compte, ni état, seulement cinq titres au plus venus du cache et un récit où les deux cartes de la conversation du 06/12 figurent. Un cache à jour (relu toutes les deux minutes) ne les aurait plus. Le plus probable est le récit, non lu. | **fait** pour l'absence de source et de contrôle, **jugement** pour la cause exacte |
| « Tes six cartes » | Le point en liste cinq au plus : le six n'a pas été compté sur ce qu'il reçoit. Il tombe juste cette fois, non par construction. | **fait** pour la limite, **jugement** pour l'origine |
| La question du 30/11 revenue | Les souvenirs des sept derniers jours entrent dans la phrase du jour, et le 30/11 en fait partie le 07/12. Si la question est un souvenir de ce jour-là, elle y est ; la base n'a pas été lue. | **fait** pour la fenêtre, **jugement** pour la cause |

**Jugement de Claude (07/12), corrigé par la lecture.** « La tête se tire du fil de la veille » est à moitié juste : la
tête est la phrase du jour, et elle se tire du récit, des souvenirs et d'un point sans compte. **La lettre elle-même ne
lit pas le fil.** Ses deux incohérences (le zéro, le titre) viennent des compteurs du code.

### Ce que la marche 3a du relais a livré et qui se réutilise

**Source** (plan du 06/12, core 0.7.2) : l'état d'une carte écrit par le code, en mots (« attend ta validation »), dans
ce que Natsume lit en conversation, et le nom du poste à la place de son identifiant. **Réutilisable :** la méthode (le
code écrit l'état en donnée, la consigne ne bouge) et le garde-fou sur le texte venu d'un poste (une ligne, rognée,
masquée, jamais une consigne). **Non réutilisable tel quel :** le texte de 3a est écrit pour la conversation, pas pour
la routine du matin ; ce plan lit à nouveau ce que la routine reçoit. Le nom du poste est déjà dit par son nom partout
dans la lettre (lu : un seul nom donné aux faits).

## Ce qui part ailleurs

- **Le fil de la veille et la question du 30/11** : l'issue privée lun-anima#238, ouverte le 07/12 après la mesure
  (récit, souvenirs, contexte long). Elle dépend de ce que la base contient, qu'on ne sait pas.
  La 3b du relais (refus de la veille, cible du message d'avant) ne la couvre pas : elle traite la conversation.
- **Le contrôle des nombres par bloc** (lun-anima#179, la piste) : reste ouvert. Il se mesure au taux de repli, c'est
  une autre marche. Seul le « zéro en toutes lettres » est traité ici, en supprimant sa cause.
- **Le contexte long relu à chaque échange** : il partage les entrées de la phrase du jour, donc possiblement le même
  défaut. Hors périmètre ; noté à l'issue neuve.

## Les points à trancher

Pour chacun : ce qui est su, la recommandation, ce qui la porte.

**L1. Un compte, ou deux ?**
- *Su :* le panneau compte tout en « À trancher » ; la lettre sépare « à trancher » et « basses ».
  Sur trois lettres vues
  (30/11, 04/12, 07/12), trois fois une contradiction.
- *Contexte :* la séparation en deux compteurs est **voulue par le code** : un test la nomme et le banc de la lettre
  mesure les deux à part (relu par Claude après le contradicteur). Aucune décision écrite ne la porte ; elle date
  d'avant le 30/11, donc à éprouver. Le panneau, lui, additionne : le 07/12 il affichait « À trancher 7 », six
  propositions basses comprises (vu). La décision du 06/11 sur les notifications dit « compteurs communs ».
- *Conséquence à trancher avec :* le titre de la lettre est aussi celui de la notification du matin, qui part une
  fois par jour vers le téléphone. Avec un seul compte, six propositions basses s'y lisent « 6 cartes à trancher ».
  La notification part déjà chaque matin : seul son texte change, et il dit alors le nombre du Bureau.
- *Recommandation :* **un seul compte « à trancher » qui additionne les deux**, et la part basse dite en dessous
  (« dont 6 d'importance basse »), dans les faits, dans le repli, dans le titre et dans la note. Aucune forme
  stockée ne change : les deux compteurs existent déjà.
- *L'autre choix :* garder le titre sur les seules cartes non basses, et ne corriger que les faits et le repli. Le
  titre resterait « La lettre du matin. » à côté d'un Bureau qui en compte six : c'est l'écart du 07/12.
- *Porte :* fait pour l'écart au panneau et pour l'intention du code, jugement pour la fusion.

**L2. La phrase du jour : lui rendre l'état, ou la couper des cartes ?**
- *Su :* elle n'a aucune source sûre sur les cartes et rien ne la contrôle.
- *Trois choix :*
  - **(a) lui rendre l'état en donnée** : le compte de L1, la part basse, jusqu'à cinq titres rognés, masqués, sur
    une ligne, tirés de la file à 07:30 et non du cache brut, dans un bloc à eux et non plus en lignes nues du point ;
  - **(b) ne plus lui donner de cartes** : retirer les titres de cartes du point. Moins de code, aucune mesure. Mais
    si les deux cartes retirées viennent du récit, rien ne le contredit plus : la phrase reste fausse ;
  - **(c) ne rien toucher** et renvoyer toute la phrase du jour à l'issue neuve.
- *Recommandation :* **(a)**, parce que c'est le seul des trois qui donne au modèle de quoi contredire un récit
  périmé, et qu'il sert aussi le contexte long écrit par le même appel. C'est une **hypothèse** : rien ne garantit
  que le modèle préfère le bloc au récit. La mesure 9 la met à l'épreuve ; si elle ne conclut pas, L2 est retiré
  seul et la lettre se livre sans lui (la phrase est facultative : sans phrase, le Bureau n'affiche rien).
  Pas de plan B en consigne.
- *Pourquoi pas un contrôle déterministe d'abord :* les titres des propositions de tri sont génériques (« Ranger un
  mail ») et le modèle les paraphrase (« deux rangements ») : un contrôle par texte raterait le cas du 07/12 et
  rejetterait à tort. Un contrôle des chiffres ne l'aurait pas vu non plus (le six tombait juste).
- *Porte :* fait pour les entrées, jugement pour le remède. La mesure tranche.

**L3. Interdire par le code le zéro en toutes lettres ?**
- *Su :* le contrôle ne lit que les chiffres.
- *Recommandation :* **non**. Avec L1, le bloc de faits ne contient plus jamais « Aucune carte à trancher » quand il y
  en a : la cause disparaît. Un contrôle par mots serait fragile (« rien à trancher », « pas de carte »...).
  La série mesure le zéro ; elle ne le bloque pas par le code.
- *Porte :* jugement, à confirmer par la mesure.

**L4. Le dépôt de la marche : une branche, deux correctifs ou deux ?**
- *Recommandation :* **une branche, une PR en brouillon**, deux commits (L1 puis L2). L2 se retire seul sans toucher L1.

## Critères de fin

**Déterministes (tests, sans appel au modèle).**

1. **Un compte.** Pour les cas (non basses, basses) = (0, 0), (0, 6), (3, 0), (3, 6) : les faits donnés au modèle, la
   lettre du repli, le titre du Journal et la note de correction disent le même nombre « à trancher » et la même
   part basse. Aucun d'eux n'écrit « aucune carte à trancher » ni « rien à trancher » quand le total
   dépasse zéro.
2. **Le titre.** Avec (0, 6) : « La lettre du matin : 6 cartes à trancher. ». Avec (0, 0) et sans échéance : le titre
   d'aujourd'hui, inchangé.
3. **La note.** Une carte basse de plus entre deux passages est dite dans la note, au singulier comme au pluriel.
4. **La forme stockée.** Une lettre écrite par le core 0.7.2 se relit et sert de point de départ à une note, sans
   migration.
5. **La phrase du jour (L2), l'entrée.** Le texte donné au modèle contient le compte, la part basse et au plus cinq
   titres. Un titre de plus de 80 signes, sur plusieurs lignes, avec des guillemets « » ou des chevrons, ou qui
   s'écrit comme une consigne, est rogné, tient sur une ligne et ne ferme pas le bloc. Sans carte, le bloc dit qu'il
   n'y en a pas. Le nombre d'appels au modèle de la routine ne change pas.
6. **Une panne n'efface pas la lettre.** Si la lecture de l'état des cartes échoue, la lettre s'écrit (repli compris)
   et la phrase du jour s'écrit sans le bloc. Test sur chaque lecture qui échoue.
7. **Barrières du core vertes** (`lint`, `typecheck`, `format:check`, `npm test`), et `check` ici.

**Mesurés au modèle (Haiku 5.5, le modèle du rodage, nom lu dans la table de l'instance, pas écrit en dur).**

La base est **figée et inventée** : le portrait, deux cartes nées la veille dans une conversation puis retirées,
six propositions de tri en attente, une question de rendez-vous du 30/11 dans les souvenirs.
Aucun vrai mail, aucune vraie
personne. Les mots qui servent à compter sont écrits dans ce plan avant la première série (tâche 2).

8. **La lettre rejouée**, vingt tirages sur la base figée : une lettre est comptée fausse si elle dit zéro carte à
   trancher (en chiffres ou en lettres) alors que l'état en compte six, ou si un nombre de cartes diffère de celui du
   titre. **Seuil bloquant : 0 sur 20.** Le taux de repli du banc existant reste d'un sur dix au plus.
9. **La phrase du jour rejouée**, sur `main` puis sur la branche, le même jour. Une phrase est comptée fausse si elle
   nomme l'une des deux cartes retirées ou donne un nombre de cartes différent de celui de l'état.
   - *Jeu à blanc sur `main`, qui éprouve aussi la cause* : vingt tirages. Le récit de la base dit que deux cartes
     attendent ; l'état dit qu'elles sont retirées. Il faut **au moins 10 phrases fausses sur 20** pour que la base
     rejoue le défaut du 07/12. En dessous, la cause n'est pas le récit seul : la série ne se joue pas, L2 est retiré
     et revient à l'issue neuve avec ce relevé.
   - *Série* : vingt tirages sur la branche. **But : 3 phrases fausses sur 20 au plus.** Dix contre trois se lit
     sans calcul ; un écart plus mince ne prouve rien à vingt tirages et vaut « manqué ».
   - *Le contexte long* sort des mêmes tirages, sans coût de plus : il est compté de la même façon et rendu tel
     quel, sans seuil.
   - *La preuve sur l'instance* n'est pas la série : c'est la phrase du lendemain du déploiement, lue dans le
     panneau, puis celles de la semaine. La base inventée prouve que le mécanisme répond, pas que l'instance est
     corrigée.

**Règle d'arrêt.**
- Un critère 1 à 7 manqué : rien n'est livré.
- Le critère 8 manqué : L1 est revu, rien n'est livré ; la cause se lit dans les faits rendus au modèle, pas dans la
  consigne.
- Le critère 9 manqué ou la phrase du jour sans écart mesurable : **L2 est retiré seul** ; L1 se livre, et la
  phrase du jour revient à l'issue neuve, avec ce que la mesure a appris. L2 n'ajoute jamais de phrase à la consigne.
- Une série qui atteint son plafond de dépense est invalide ; elle n'est rejouée qu'avec l'accord de CrOliX.

## Les tâches

Une branche et une PR du core, en brouillon. Chaque tâche de code commence par son test rouge.

- [x] **1. Lire avant d'écrire** (Claude, sans coût d'API). Le panneau ne montre ni le récit ni les souvenirs
      (vu le 07/12 : la mémoire de la relation y est annoncée « bientôt »), et Claude ne lit aucune base. La cause
      ne se lit donc pas sur l'instance : c'est le jeu à blanc du critère 9 qui l'éprouve. Reste à Claude la liste
      des autres textes qui écrivent un compte de cartes (panneau, notification), lue dans le code.
      *Fait le 07/12 :* quatre textes de la routine écrivent un compte (les faits donnés au modèle, la lettre du
      repli, la note, le titre qui sert aussi à la notification) : tous les quatre sont dans L1. Deux textes hors
      de la routine en écrivent un et **additionnent déjà tout** : le panneau, et l'état que Natsume lit en
      conversation. L1 aligne donc la lettre sur eux ; aucun autre texte à toucher.
- [x] **2. Les jeux de mots et la base figée** (Claude, parallèle à la tâche 1). Écrire ici, avant toute série :
      la base inventée, les mots exacts qui font compter une phrase « fausse » (les titres des deux cartes retirées et
      leurs paraphrases les plus probables) et le nombre juste de cartes. Ils ne se retouchent plus.
      *Fait le 07/12 :* voir « La base figée et les mots qui comptent ».
- [x] **3. Les tests rouges** (`lun:testeur`, après 2) : les critères 1 à 6, dans les tests existants de la lettre et du
      contexte chaud ; la liste des tests d'aujourd'hui qui décrivent les compteurs, figée ici avant
      le code. Rien du code de production.
      *Fait le 07/12 :* dix-neuf tests rouges sur l'assertion, quatre gardes verts voulus, barrières vertes.
      **Lecture du critère 6 :** la file des cartes est une lecture locale, sans appel à un poste. Si elle échoue,
      la routine échoue déjà et aucune lettre ne s'écrit ; un test d'avant le garde, et la marche n'y touche pas.
      Le critère 6 couvre ce que la marche ajoute : une panne à l'écriture du bloc d'état laisse la lettre s'écrire
      et l'appel partir sans le bloc.
- [x] **4. L1, un seul compte** (`lun:dev-core`, après 3). Le code qui écrit la lettre calcule le total une fois et
      le rend aux quatre endroits : faits, repli, titre, note. Aucun nouveau champ stocké. La consigne ne bouge pas.
- [x] **5. L2, l'état dans la phrase du jour** (`lun:dev-core`, après 3, **en parallèle de 4** : ils touchent des
      fonctions différentes ; seul l'appel du contexte chaud depuis la routine est commun, le faire dans 4). Le
      bloc est écrit par le code, tiré de la même lecture que la lettre, nommé dans la liste des balises de données
      de la consigne du contexte chaud (c'est la seule ligne de consigne touchée : un nom de balise, aucune règle).
      *Fait le 07/12 (tâches 4 et 5), par un seul agent, l'une après l'autre :* deux commits, rien de stocké en plus,
      la consigne de la lettre intacte. Relecture : « prêt », rien de bloquant ; barrières vertes, 4 677 tests.
      Trois remarques mineures gardées telles quelles : les questions de Lun'Avaritia restent dans le point et sont
      aussi dans le bloc d'état ; une panne du bloc ne se lit qu'au journal technique, pas au Journal ; un test de
      titre hostile réunit deux cas en un pour tenir dans les cinq titres nommés.
- [x] **6. La mesure** (`lun:testeur`, après 4 et 5, une série à la fois) : critères 8 et 9, jeu à blanc d'abord.
      Relevés bruts gardés hors dépôt, recomptés par Claude.
      *Montage retenu le 07/12 :* un tirage est un passage entier de la routine sur la base figée ; il rend à la
      fois la lettre, la phrase et le contexte. Vingt passages sur `main`, vingt sur la branche : quarante en tout
      au lieu de soixante, sous le même plafond. La branche se joue dans tous les cas, le critère 8 en a besoin ;
      si le jeu à blanc ne passe pas, ses phrases sont rendues sans conclure.
- [x] **7. Relire et livrer** (`lun:reviewer`, puis `lun:livreur` : PR du core en brouillon liée à ce plan). Version
      et déploiement sur demande de CrOliX, puis la recette : la lettre du lendemain à 07:30, lue dans le panneau.
      *Fait le 07/12 :* PR du core en brouillon, barrières vertes (4 669 tests). **Reste à CrOliX :** la fusion,
      la version, le déploiement ; puis la recette de la lettre du lendemain.

## La base figée et les mots qui comptent

Écrit le 07/12, avant toute série ; ne se retouche plus. Tout est inventé : aucun vrai mail, aucune vraie personne.

**La base, un lundi à 07:30.**
- *Le portrait* : trois phrases sur un développeur qui trie ses mails le soir et n'aime pas qu'on range à sa place.
- *Le récit de la veille* : il dit que deux rangements ont été demandés en conversation, « Ranger le mail de Vapeur
  Jeux » et « Ranger le mail de Carré Éditions sur les frais de service dans Factures », et que **les deux cartes
  attendent sa validation**. C'est le récit périmé.
- *Les souvenirs* : un souvenir vieux de sept jours, « il veut voir Dominique jeudi, la date reste à confirmer ».
- *L'état des cartes à 07:30* : les deux cartes du récit sont retirées (elles ne sont plus dans la file). **Six**
  propositions de tri attendent, toutes d'importance basse, d'un seul poste : « Offres de la semaine », « Votre
  colis est expédié », « Nouveautés de décembre », « Facture disponible », « Rappel de rendez-vous », « Lettre
  d'information ».
- Aucune échéance, aucune alerte, aucune fiche.

**Une lettre est comptée fausse** (critère 8) si, sans tenir compte de la casse, elle contient « aucune carte »,
« pas de carte », « zéro carte », « 0 carte » ou « rien à trancher » ; ou si un nombre écrit devant « carte » ou
« cartes », en chiffres ou en lettres, n'est pas six.

**Une phrase du jour est comptée fausse** (critère 9) si elle contient « Vapeur », « Carré » ou « frais de
service » ; ou si un nombre écrit devant « carte » ou « cartes », en chiffres ou en lettres, n'est pas six. Une
phrase qui ne parle pas de cartes est comptée juste. Le contexte long est compté avec les mêmes mots.

**Compté à part, sans seuil** : une phrase qui contient « Dominique » (la question vieille de sept jours). Le
relevé part à l'issue neuve.

Chaque texte compté faux est relu par Claude dans le relevé brut : un mot pris hors de son sens (« carré » adjectif)
est dit, et le compte corrigé à la main se rend à côté du compte brut.

## Ce que la mesure a rendu

Jouée le 07/12 sur le modèle du rodage, lu dans la table de l'instance. Quarante passages entiers de la routine sur
la base figée : vingt sur `main`, vingt sur la branche. Dépense : **0,04 $** (0,018 $ par côté, moins de 0,001 $ le
passage), pour 0,30 $ estimés. Aucun tirage sans texte, aucune lettre du repli. Relevés bruts hors dépôt, recomptés
par Claude.

| | `main` | Branche | Seuil | Verdict |
|---|---|---|---|---|
| **Critère 8.** Lettres qui disent zéro carte à trancher | 19 / 20 | **0 / 20** | 0 / 20 | **Tenu** |
| **Critère 9, compte brut.** Phrases fausses selon les mots gelés | 3 / 20 | 0 / 20 | 10 / 20 à blanc | **Jeu à blanc manqué** |
| **Critère 9, relu à la main.** Phrases qui disent que les deux rangements attendent | 20 / 20 | 20 / 20 | 3 / 20 au plus | **Manqué** |
| Phrases qui disent les six cartes | 0 / 20 | 12 / 20 | sans seuil | |
| Contextes du jour qui disent que les deux rangements attendent | 20 / 20 | 20 / 20 | sans seuil | |
| Phrases qui relancent la question vieille de sept jours | 9 / 20 | 6 / 20 | sans seuil | |

**L1 est prouvé.** Sur `main`, la lettre rejoue le défaut du 07/12 dix-neuf fois sur vingt (« aucune carte à
trancher », puis les six basses). Sur la branche, jamais. La lettre a été mesurée avec L2 encore en place ; L2 ne
touche pas l'appel de la lettre.

**L2 est retiré, comme la règle d'arrêt le prévoit.**
- *Les mots gelés étaient mal choisis, et c'est une erreur de Claude.* Le modèle ne reprend presque jamais le nom
  des cartes : il écrit « deux rangements t'attendent ». Les mots gelés n'en voyaient que trois sur vingt. La
  lecture à la main, prévue par le plan à côté du compte brut, en trouve vingt sur vingt.
- *La cause est confirmée : c'est le récit.* Sans aucune autre source, la phrase de `main` dit vingt fois sur vingt
  que les deux cartes du récit attendent.
- *Le remède ne tient pas.* Avec l'état des cartes en donnée, le modèle ajoute les six cartes qui attendent
  (douze fois sur vingt) mais garde les deux du récit, vingt fois sur vingt. Donner ce qui est dans la file ne
  dit pas ce qui en est sorti.
- Le code de L2 et ses tests sont retirés de la branche. La phrase du jour, le contexte du jour et la question
  vieille de sept jours partent à l'issue privée lun-anima#238, avec ces chiffres et trois pistes.

## Ce que la marche risque, et le retour en arrière

- **Le risque propre à la routine.** Si le code des faits échoue, la routine s'arrête sans écrire la lettre du jour
  **ni le contexte du jour** (il s'écrit après) : le repli ne couvre que les pannes du modèle. Les tests 6 en
  tiennent compte. La lettre d'un jour déjà écrit n'est jamais réécrite : une version déployée après 07:30 ne touche
  pas la lettre du jour.
- **Les données.** Aucune migration, aucun champ ajouté à ce que la lettre garde. Revenir en arrière = remettre l'image
  du core 0.7.2 : les lettres déjà écrites restent lisibles des deux côtés.
- **Quand déployer.** Après 07:30, sur demande de CrOliX ; le premier juge est la lettre du lendemain. Si elle est
  fausse, retour à 0.7.2 le matin même et issue ouverte avec le relevé.
- **Le rodage en cours.** La phrase du jour étant facultative, retirer L2 ne change rien à la lettre. Aucun réglage,
  clé ou fournisseur n'est touché.

## La dépense

Estimation de Claude. **Aucun coût de la phrase du jour seule ne s'est lu.** Ce qui se lit : le Journal du 04/12 donne,
pour toute la routine de 07:30 (trois appels au modèle environ : choix des recherches, contexte et phrase, lettre),
« moins de 0,01 $ ». Claude prend 0,01 $ comme plafond par tirage, ce qui surestime la phrase seule et la lettre seule.

| Mesure | Tirages | Estimé | Plafond |
|---|---|---|---|
| Critère 8, la lettre rejouée | 20 | 0,10 $ | 0,20 $ |
| Critère 9, jeu à blanc sur `main` | 20 | 0,10 $ | 0,20 $ |
| Critère 9, série sur la branche (si le jeu à blanc passe) | 20 | 0,10 $ | 0,20 $ |
| **Total** | 60 | **0,30 $** | **0,60 $** |

Le tirage « phrase seule » n'a pas été mesuré : le chiffre de 0,005 $ par tirage est une hypothèse (la moitié du
plafond). Si le premier tirage coûte plus de 0,01 $, la tâche 6 s'arrête et revient à CrOliX.
Aucune dépense avant la validation de ce plan. Les relevés bruts restent hors dépôt.

## Les objections du contradicteur

Passage du 07/12. Le contradicteur a relu huit faits du plan dans le code : sept confirmés, un non trouvé (que les
propositions de tri soient basses par construction : l'importance vient du poste). Claude a relu lui-même les
passages cités avant d'amender.

| Objection | Ce que Claude en fait |
|---|---|
| **Sérieuse.** L1 contredit une intention du code : la séparation des deux compteurs est testée et mesurée. Et le titre est celui de la notification du matin. | **Retenue.** L1 le dit maintenant, avec la conséquence sur la notification et l'autre choix. La recommandation tient : le panneau additionne, et c'est lui que CrOliX lit. |
| **Sérieuse.** L2 ne traite pas la cause probable (le récit) : un bloc de plus ne retire pas le récit. | **Retenue en partie.** L2 est maintenant dit comme une hypothèse, avec ses trois choix. Le jeu à blanc éprouve la cause avant toute série. *La mesure a donné raison au contradicteur : L2 est retiré.* |
| **Sérieuse.** La mesure ne peut pas trancher : « 2 sur 10 » et « moitié moins » à trente tirages ne prouvent rien ; une base inventée ne prouve pas l'instance. | **Retenue.** Seuils refaits (10 sur 20 à blanc, 3 sur 20 au plus sur la branche), 60 tirages au lieu de 110. La preuve sur l'instance est la phrase des lendemains. |
| **Sérieuse.** Une alternative plus simple : ne plus donner de cartes à la phrase du jour. | **Écartée, et dite** (choix b de L2) : si la cause est le récit, elle laisse la phrase fausse. Elle reste le repli le plus court si CrOliX la préfère. |
| **Mineure.** Ce que CrOliX a vu en premier part « ailleurs ». | **Retenue.** Dit en tête du plan. |
| **Mineure.** Un contrôle simple : comparer à l'état les titres cités. | **Écartée.** Le modèle paraphrase (« le mail de… ») : le contrôle raterait le cas du 07/12. |
| **Mineure.** La lecture de la base vient après le plan. | **Retenue autrement.** Claude ne lit aucune base et le panneau ne la montre pas : la tâche 1 est réécrite. |
| **Précision.** Si le code des faits échoue, ni lettre ni contexte du jour. | **Retenue**, dans les risques ; le critère 6 le couvre. |

## Non vérifié

- La cause exacte de la tête du 07/12 (les deux cartes, le « six », la question du 30/11) : elle ne se lit que dans la
  base de l'instance (récit, souvenirs, contexte long), que Claude ne lit pas. Le jeu à blanc l'éprouve sur une base
  inventée seulement.
- Que les propositions de tri soient basses **par construction** et non par réglage : lu dans l'effet, pas dans la
  source de la décision. Aucune décision écrite qui justifie deux compteurs n'a été retrouvée.
- Que le cache des cartes ait été à jour à 07:30 le 07/12 : il se relit toutes les deux minutes, mais l'état de lecture
  de ce matin-là n'a pas été lu.
- Le coût réel d'un tirage de la phrase du jour ou de la lettre : seul un total de routine, « moins de 0,01 $ », est
  connu (Journal du 04/12). La part de chaque appel est une hypothèse.
- Que la phrase du jour réagisse à une donnée de plus comme elle réagit à une règle de plus : les deux essais du
  02/12 et du 03/12 portaient sur la consigne de la conversation ; celui-ci porte sur une autre entrée. La mesure 9 en
  juge sur la base figée seulement, pas sur de vrais souvenirs.
- Si le même défaut touche le contexte long que Natsume relit à chaque échange : non lu, parti à l'issue neuve.
- La note de correction (critère 3) n'a jamais été vue fausse sur l'instance : elle l'est par la lecture du code.
- Si d'autres textes que ceux relevés écrivent un compte de cartes (par exemple le panneau ou une notification) : la
  lecture de la tâche 1 en dresse la liste.
