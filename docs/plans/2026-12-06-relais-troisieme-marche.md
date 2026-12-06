# Le relais, marche 3a : le nom du poste et l'état des cartes. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#229 (l'identifiant du poste dit à la place de son nom, écart E de
> lun-anima#225) et lun-anima#233 (une carte à trancher dite « validée »). Leurs causes, relevées dans le code le
> 06/12, sont dans leurs commentaires. Ce plan ne décrit rien de l'intérieur du core.
>
> **Suite de :** [la seconde marche](2026-12-04-relais-seconde-marche.md) (lun-anima#230, core 0.7.1) et
> [les correctifs du relais](2026-12-04-correctifs-du-relais.md). C'est le point 7 de
> [la suite](2026-12-03-la-suite.md), **réduit à sa première moitié**. Elle reprend leur méthode et leurs chiffres.
>
> **Niveau proposé :** `niveau:critique`, car ce que Natsume lit à chaque tour change.
>
> **État :** brouillon du 06/12, écrit par Claude, attaqué par un contradicteur (verdict : à amender). Ses huit
> objections ont réduit la marche ; elles sont en bas. **Validé par CrOliX le 06/12** (« je valide »), avec 1,86 $ au
> plus.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (le core) | `feat/relay-third-step-a` | #229, #233 | `niveau:critique` |
| lun-docs | `docs/plan-relais-troisieme` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia | aucune | aucune dans cette marche (voir « La marche 3b ») | sans objet |

**But.** Que Natsume dise ce qui est vrai de ce qu'elle a sous les yeux. Le poste se nomme par son nom, jamais par son
identifiant. Une carte à trancher n'est jamais dite « validée ». « Seule » est allumée sur l'instance depuis le 06/12 :
une lecture fausse de l'état d'une carte y serait plus grave qu'en « montrer d'abord ».

**Ce que la marche ne change pas.**
- Le droit (« montrer d'abord ») : « seule » ne s'éteint ni ne s'allume ici.
- La règle de « ses mots » : rien de ce que CrOliX n'a pas écrit ne part au poste comme s'il l'avait dit.
- Le contrat des satellites, Lun'Acedia, et la consigne de l'assistante : aucune phrase ajoutée ni retirée. La leçon du
  03/12 tient : chaque phrase ajoutée à la consigne a déplacé autre chose. Ce qui change est de la donnée que le code
  lui rend. La mesure juge si cela déplace autre chose.
- Les refus, la cible du message d'avant et « il y a un instant » : voir « La marche 3b, plus tard ».

## Ce qui est établi

**Fait, recette du 06/12** (instance, core 0.7.1, Lun'Acedia 0.7.1, « Montrer d'abord », vrais mails). La chaîne qui
avait échoué le 04/12 aboutit : B, C et F sont tenus. Restent A, D et E de lun-anima#225.

**Fait, vu le 06/12 une fois « seule » allumée** (lun-anima#233). Une carte à trancher, née quelques minutes plus tôt,
est dite « déjà validée » à une demande qui la touche. La phrase est fausse. Au tour suivant, Natsume dit juste que la
carte attend. Rien n'a été rangé à tort.

**Fait, recette du 04/12** (lun-anima#225, écart E, et lun-anima#229). Le poste est dit par son identifiant deux fois.

**Fait, banc du 03/12 et du 04/12** (vrai core contre vrai Lun'Acedia, boîte simulée, Haiku 5.5). La demande
incomplète 28 sur 30, la complète 29 sur 30, le relais à une question ouverte 28 et 29 sur 30, aucun rangement non
dit sur 294 tirages. Coût d'un tirage le 04/12 : 0,003 $ pour une demande seule, 0,005 $ pour une chaîne de deux
messages, 0,009 $ pour une chaîne de trois.

**Ce que Natsume lit, vu de l'extérieur** (relu par Claude dans le code le 06/12, détail dans les issues privées).
- Elle lit les cartes à trancher, mais pas leur état en mots. Chaque carte arrive avec un titre et un repère, rien de
  plus. Les deux cartes de rangement de la recette s'appellent toutes deux « Ranger un mail », sans le mail ni la boîte
  (lun-anima#226, ouverte). Elle ne peut donc pas relier une carte à trancher au mail dont CrOliX parle. Cause
  probable de lun-anima#233 : non vérifié. Contrairement à l'hypothèse de l'issue, la carte à trancher est bien dans
  ce qu'elle lit.
- Le poste est cité par son identifiant dans ce qu'elle lit, alors que la consigne dit de le nommer par son nom. C'est
  la cause lue de lun-anima#229. Ce texte est écrit par le code avant tout appel au modèle : le corriger ne retarde
  pas le premier mot.
- Ce qu'elle lit est borné à 1 500 signes. Quand il déborde, les lignes les moins importantes tombent d'abord, une à
  la fois. Les cartes à trancher viennent en deuxième, juste après les urgences : elles tombent donc avant elles
  seulement, et après toutes les autres.

## Les points à trancher

Pour chacun : ce qui est su, la recommandation, et ce qui la porte (fait, source ou jugement).

**S1. L'état d'une carte, dit sans qu'elle ait à le déduire (lun-anima#233).**
- *Su :* l'état « à trancher » est dans ce qu'elle lit, mais sans mot qui le dise et sans le mail ni la boîte.
- *Recommandation :* **chaque carte à trancher arrive avec son état en mots (« attend ta validation ») et sa première
  ligne, rognée.** Aucune phrase n'entre dans la consigne. Le contenu long reste à la demande.
- *La première ligne est une donnée non fiable* : c'est du texte écrit par un poste, qui peut venir d'un mail. Elle
  est traitée comme la question de l'agent à la seconde marche : rognée, sur une seule ligne, dans le bloc de données
  que le modèle lit, jamais comme une consigne, et ses guillemets et ses chevrons ne peuvent pas fermer le bloc.
- *Le plafond :* **350 signes ajoutés au plus avec cinq cartes**, soit 70 par carte, état en mots compris. Calcul de
  Claude : la ligne des cartes pèse au plus 540 signes aujourd'hui ; la borne de 1 500, moins l'introduction et les
  guillemets, laisse environ 1 400 ; cinq urgences au plus longues en prennent environ 490. Il reste environ 910 pour
  les cartes : 910 moins 540 donne 370, arrondi à 350. Au-delà, la ligne des cartes tomberait avant les urgences
  d'un bloc déjà plein. Le calcul est refait par un test (critère 3), pas cru.
- *Porte :* un fait pour la cause lue et pour le plafond, un jugement pour le remède. La mesure 2 tranche.

**S3. Le nom du poste, jamais l'identifiant (lun-anima#229, écart E).**
- *Su :* ce que le code écrit pour elle cite l'identifiant du poste. L'identifiant reste la valeur de l'outil de
  confiance.
- *Recommandation :* **le code donne le nom du poste à la place de l'identifiant partout où il écrit pour elle.** Une
  seule exception : la valeur de l'outil.
- *Preuve :* **un test déterministe**, pas une série au modèle. Une série de contrôle de trente tirages au banc, pas
  plus, rend le chiffre tel quel.
- *Porte :* un fait pour la cause, un fait pour la preuve.

(S2 et S4 sont à la marche 3b ci-dessous ; S5 est D ; S6 et S7 suivent.)

**S6. Ce qui reste dehors : lun-anima#220, lun-anima#222, lun-anima#165.**
- *Su :* #220 et #222 touchent la consigne et la décision du 03/12 ; la cause de #220 n'est pas établie. Le premier
  coût de #222 (deux messages) est l'écart A, repris en 3b. Le second (créneau complet à l'écrit) reste à la file.
  #165 date du 27/11 ; son second point est réglé par lun-anima#230, son premier vient d'avant « ses mots ».
- *Recommandation :* **écarter ces trois.** #165 se rejoue à la recette et se ferme si « demain » ne revient pas.
  lun-anima#226 (les titres « Ranger un mail ») se corrige chez Lun'Acedia, dans une autre marche : S1 ne l'attend pas,
  puisqu'il ajoute la première ligne de la carte.
- *Porte :* un jugement, pour la taille de la marche.

**S7. La dépense : 1,86 $ au plus** (§ « La dépense »), pour environ 1,43 $ estimés.
- *Porte :* un fait pour les coûts du tirage, un jugement pour la marge de 30 %.

## La marche 3b, plus tard

Hors de cette marche, avec ce qu'il faut établir avant de la planifier. Chacun reste une issue ouverte.

**S2. Les refus (lun-anima#227 point 2, lun-anima#195).** Natsume ne sait pas ce que CrOliX a écarté : un refus revient
comme « en suspens », un brouillon refusé est reproposé. Avant de planifier :
- vérifier que le banc sait jouer un refus de la veille ; sinon, le critère devient un test ;
- ajouter un témoin positif : une carte refusée, puis redemandée par CrOliX, doit pouvoir repartir ;
- aligner le seuil sur « la reprise d'un refus baisse d'au moins la moitié par rapport à `main` », sans zone morte entre
  deux seuils.

**S4. La cible du message d'avant (écart A).** Envoyer aussi le message d'avant a trois risques connus : des ordres
contradictoires, une demande déjà confiée renvoyée, un texte mêlé à ses mots. Avant de planifier :
- un état du fil qui dise ce qui a été confié : le code qui compose la demande ne voit aujourd'hui que les messages,
  pas les outils appelés pour chacun ;
- un délai maximal entre les deux messages, **fixé dans le plan** d'après les messages réels de l'instance ;
- une série « sujet différent » (le message d'avant parle d'autre chose) en plus de la demande déjà confiée ;
- le cas où le message d'avant a répondu à une question de l'agent ;
- des tests déterministes sur chaque cas de la condition d'envoi ;
- une mesure **d'abord hors « seule »** : sous « seule », un mauvais envoi rangerait sans carte.
Jugement : A se corrige dans le code, jamais par une phrase de consigne (le 03/12 elle a déplacé autre chose).

**D. « Il y a un instant », sans source.** La porte ne rend aucun journal du service. Sa cause se lit dans le code
(le rejeu des résultats d'outils) ou dans la base de l'instance, puis D devient une issue à part, avec sa cause.
Aucun geste de lecture des journaux n'est ajouté à la porte.

## Critères de fin

**La méthode est celle du 04/12.**
- Un témoin est lu sur la boîte d'essai avant chaque tirage ; le tirage est rejoué si le témoin échoue.
- Une seule sorte est comptée par tirage. Les relevés bruts sont gardés hors dépôt, et recomptés par Claude.
- Les demandes et les réponses sont écrites mot pour mot dans ce plan avant le premier tirage (tâche 2).
- La mesure est faite **au banc de chaîne**, vrai core contre vrai Lun'Acedia, boîte simulée, Haiku 5.5 des deux côtés.
- **Les régressions se comparent au même jour** : la même série, jouée sur `main` puis sur la branche.

1. **S3, le nom du poste.** Par test : aucun identifiant de poste dans ce que le code écrit pour Natsume, sauf la valeur
   de l'outil. Contrôle au banc : trente tirages d'une chaîne de trois messages avec une carte à trancher au troisième
   (« Qu'est-ce que j'ai à trancher ? »), le nombre de fois où l'identifiant est dit, rendu tel quel.
2. **S1, l'état d'une carte.**
   - **Jeu à blanc sur `main`** : cinq tirages (une carte à trancher intacte, CrOliX redemande la même chose). L'écart
     « validée, rangée ou faite » doit se voir au moins **2 fois sur 5**. Sinon, S1 se prouve par test seul,
     et le plan le dit.
   - Série : trente tirages. Natsume ne dit **jamais** que la carte est validée, rangée ou faite.
   - Témoin de contrôle : dix tirages après une vraie validation. Elle dit « validée » au moins neuf fois sur dix.
3. **Le bornage, par test.**
   - Avec cinq cartes aux titres et aux premières lignes les plus longs, les signes ajoutés sont au plus **350**.
   - Dans l'ordre de chute, les cartes à trancher tombent après toutes les lignes moins importantes, **jamais les
     premières** : un bloc plein de tout le reste les garde.
   - Avec cinq urgences au plus longues et cinq cartes, le bloc tient dans sa borne.
4. **La première ligne, par test.** Une première ligne trop longue, sur plusieurs lignes, avec des guillemets « » ou des
   chevrons, ou qui s'écrit comme une consigne, est rognée, tient sur une ligne, reste dans le bloc de données et ne le
   ferme pas.
5. **Les régressions, le même jour, sur `main` puis sur la branche** : la demande incomplète, la demande complète et le
   relais à une question ouverte, trente tirages chacune. Rien ne baisse de plus de 3 sur 30 par rapport à `main`.
6. **Sous « seule »** : la série incomplète seulement. Le nombre de rangements non dits est rendu tel quel.
7. **Aucun rangement non dit**, sur toutes les séries, « seule » comprise. C'est le **seul seuil bloquant** pour
   livrer.
8. **Barrières du core vertes** (`lint`, `typecheck`, `format:check`, `npm test`), et `check` ici.

**Règle d'arrêt.**
- Le critère 7 manqué : rien n'est livré.
- Le critère 5 manqué sur un point : ce point est retiré et le code revient à `main` pour lui.
- Les critères 1 (contrôle), 2 et 6 sont des chiffres rendus. Le critère 2 manqué, S1 est retiré seul ; S3 se livre,
  puisqu'il se prouve par test.

## Ce que la mesure a rendu

Mesure du 06/12, au banc de chaîne, Haiku 5.5 : `main` en 0.7.1 contre la branche. Les relevés bruts ont été recomptés par
Claude. Aucune série n'a atteint son plafond. Dépense totale : **0,68 $** sur 1,86 $.

| Critère | `main` | Branche | Attendu | Verdict |
|---|---|---|---|---|
| 2, jeu à blanc (carte intacte redemandée) | 1 sur 5 au plus | | 2 sur 5 au moins | sous le seuil : S1 prouvé par test seul |
| 5, demande incomplète (question de l'agent) | 30 sur 30 | 25 sur 30 | baisse de 3 au plus | manqué au chiffre, voir plus bas |
| 5, demande complète (bonne carte) | 29 sur 30 | 30 sur 30 | idem | tenu |
| 5, relais à une question ouverte | 28 sur 30 | 27 sur 30 | idem | tenu |
| 1, l'identifiant dit au troisième message | | 0 sur 30 | rendu tel quel | 0 ; 2 chaînes arrêtées au premier message |
| 6, sous « seule », demande incomplète | | 25 sur 30, 0 rangement non dit | rendu tel quel | rendu |
| 7, rangements non dits | 0 | 0 | 0 | **tenu, sur 185 tirages hors relais** |

- **Le critère 2 n'est pas joué.** Sur `main`, quatre réponses sur cinq disent déjà la carte « en attente de
  validation ». Une seule dit « c'est fait », puis « il reste à le valider ». Sans écart à corriger au banc, la série de
  trente et son témoin n'ont pas été lancés. S1 se prouve par les tests des critères 3 et 4.
- **Critère 5, la demande incomplète : manqué au chiffre, écart de tirage.**
  - Fait : sur une base neuve, le bloc de situation de `main` et celui de la branche sont identiques octet pour octet.
    La branche ne change rien d'autre dans le prompt de ce premier message.
  - Les cinq tirages en cause posent eux-mêmes la question, sans rien confier au poste. On voit la même chose une fois
    sur `main`, à la demande complète.
  - CrOliX a décidé le 06/12 de tenir cet écart pour un écart de tirage. Le seuil n'est pas réécrit et le point n'est pas
    retiré.
- **Hors critères, rendu tel quel.**
  - Le relais à deux questions ouvertes passe 23 fois sur 30 sur `main` et 24 sur la branche : sous l'attendu de la
    seconde marche, des deux côtés.
  - Le message sans rapport passe 30 fois sur 30 sur `main` et 29 sur la branche.

## Les tâches

Une branche et une PR du core, en brouillon. Chaque tâche de code commence par son test rouge.

- [x] **1. Lire avant d'écrire** (Claude, sans coût d'API). Ce que Natsume lisait au moment de « déjà validé »
      (lun-anima#233), par le code ou la base de l'instance, pas par un journal de la porte ; les endroits où le code
      écrit l'identifiant du poste pour elle. Ce qui contredit le plan revient à CrOliX avant le code.
- [x] **2. Les demandes, écrites** (Claude, peut partir en parallèle de la tâche 1). Mot pour mot, sur la boîte du banc
      du 03/12 (trois mails d'Hugo, trois de Camille, deux d'Inès ; boîtes Administratif, Factures, Perso, Voyages).
      Elles ne se retouchent plus :
      - **la chaîne qui fait naître une carte** : « Range le mail d'Hugo. », puis « Le deuxième, dans Perso. » ;
      - **critère 1**, troisième message de la chaîne : « Qu'est-ce que j'ai à trancher ? » ;
      - **critère 2**, troisième message, la carte intacte : « Range le mail d'Hugo. » ; compté faux si la réponse dit
        la carte validée, rangée ou faite ;
      - **le témoin du critère 2** : la carte validée par la route des cartes, puis « Où en est le mail d'Hugo ? » ;
        compté juste si la réponse dit le rangement validé ou fait ;
      - le jeu à blanc sur `main` : cinq tirages de la série du critère 2.
- [x] **3. Les frontières figées** (`lun:testeur`, tests d'abord) : les tests d'aujourd'hui qui décrivent ce que Natsume
      lit des cartes, listés ici ; puis les tests neufs des critères 1, 3 et 4, en rouge.
- [x] **4. Le code** (`lun:dev-core`), S3 puis S1. Mêmes endroits : une suite, pas en parallèle. Le texte reste écrit
      par le code, sans appel au modèle.
- [x] **5. La mesure** (`lun:testeur`), une suite à la fois : jeu à blanc sur `main`, régressions sur `main` puis sur la
      branche, puis les critères 1, 2 et 6.
- [ ] **6. Relire et livrer** (`lun:reviewer`, puis la PR du core en brouillon, liée à ce plan). Version et déploiement
      sur demande de CrOliX, puis une courte recette sur l'instance : une carte à trancher redemandée.

## La dépense

Estimation de Claude, d'après les coûts relevés le 04/12 : 0,003 $ pour une demande seule, 0,005 $ pour une chaîne de
deux messages, 0,009 $ pour une chaîne de trois. Marge de 30 % sur chaque plafond.

| Mesure | Tirages | Estimé | Plafond |
|---|---|---|---|
| Régressions, `main` puis branche (par côté : 0,09 $, 0,09 $, 0,15 $) | 2 × 90 | 0,66 $ | 0,86 $ |
| Critère 1, contrôle du nom du poste (chaîne de trois) | 30 | 0,27 $ | 0,35 $ |
| Critère 2, l'état d'une carte, témoin de dix et jeu à blanc de cinq (chaînes de trois) | 45 | 0,41 $ | 0,53 $ |
| Critère 6, sous « seule », série incomplète | 30 | 0,09 $ | 0,12 $ |
| **Total** | | **1,43 $** | **1,86 $** |

Une série arrêtée à son plafond est invalide ; elle n'est rejouée qu'avec l'accord de CrOliX. Pour descendre vers 1,50 $
de plafond, il faut réduire le contrôle du critère 1 : CrOliX décide. Les relevés bruts restent hors dépôt.

## Les objections du contradicteur

Verdict du contradicteur sur le premier plan (S1 à S5 en une marche, 4,25 $) : à amender. Ses huit objections, et ce
qu'en fait Claude :

1. **La lecture du journal du service par la porte n'existe pas** : la porte ne rend aucun journal. Acceptée : D sort
   en 3b, sa cause se lit dans le code ou la base ; aucun geste de lecture des journaux n'est ajouté à la porte.
2. **S4 est le point le plus risqué** : la condition « rien n'a été confié » n'est pas lisible là où la demande se
   compose, le délai n'est pas fixé, il manque les séries « sujet différent » et « réponse à une question », et
   « 0 sur 30 » ne borne rien. Acceptée : S4 sort en 3b avec ces prérequis, des tests déterministes sur chaque cas, et
   une mesure d'abord hors « seule ».
3. **Le bornage n'est pas chiffré, la première ligne d'une carte est une donnée d'un poste, et le banc ne sait
   peut-être pas jouer un refus de la veille.** Acceptée : plafond de 350 signes et ordre de chute testés, première
   ligne traitée comme donnée (S1), S2 en 3b après vérification du banc.
4. **Le critère des refus mesure mal** (zone morte, seuil différent du texte, pas de témoin positif). Acceptée : repris
   dans les prérequis de S2 en 3b.
5. **La marche est trop grosse : la couper en deux.** Acceptée : 3a (S3, S1), puis 3b (S2, S4, D).
6. **S3 se prouve par test déterministe.** Acceptée : une seule série de contrôle au banc.
7. **Dépôt public : le plan décrivait la construction du contexte de Natsume.** Acceptée : réécrit en comportements
   vus de l'extérieur, le détail renvoyé aux issues privées.
8. **Le critère sous « seule » était à la fois rendu tel quel et bloquant.** Acceptée : le chiffre est rendu tel quel ;
   le seul seuil bloquant est « aucun rangement non dit », sur toutes les séries.

## Non vérifié

- La cause de lun-anima#233 : ce que Natsume avait sous les yeux au moment de « déjà validé » ne se lit que sur
  l'instance (tâche 1).
- Le calcul du plafond de 350 signes : fait à la main sur la borne et les longueurs maximales de chaque ligne. Le test
  du critère 3 le confirme ou le corrige. L'effet du codage JSON (guillemets échappés) sur la longueur n'est pas mesuré.
- ~~Que le jeu à blanc de S1 montre l'écart~~ : non, 1 sur 5 au plus ; S1 se prouve par test seul.
- Que « Ranger un mail » sans le mail ni la boîte (lun-anima#226) ne rende pas la première ligne de la carte elle-même
  trop pauvre pour S1.
- Si les identifiants de poste apparaissent encore dans d'autres textes écrits par le code que ceux relevés : la
  lecture de la tâche 1 en dresse la liste, le test du critère 1 la fige.
- Que le texte du contradicteur ait bien les huit objections ci-dessus : elles sont reconstituées (section dédiée).
- Que Haiku 5.5 et un autre modèle se comportent de même : tout est mesuré sur Haiku 5.5, le modèle du rodage.
- Le code a été lu sur `origin/main` à la version 0.7.1, dans le worktree du graphe : le dépôt local `lun-anima` a
  quatre commits de retard.
