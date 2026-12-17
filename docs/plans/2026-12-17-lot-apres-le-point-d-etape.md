# Le lot d'après le point d'étape du 17/12 : trois lignes, trois services. Plan

> **Issues :** lun-docs#315 (le chapeau, critères figés) ; les issues privées lun-avaritia#73, lun-anima#294,
> lun-luxuria#126. Ce plan ne décrit que des comportements vus de l'extérieur ; le détail privé (fichiers, lignes,
> forme exacte, tests touchés) est posté en commentaire de chacune des trois issues privées.
> **Source :** le point d'étape du 17/12 ([le point](2026-12-17-point-d-etape.md)), sept recommandations validées par
> CrOliX.
>
> **Cadre :** un lot court avant la version, sans décision de produit, sans mesure payante, sans desktop ni NAS.
> **Aucune version, aucun déploiement, aucune migration.** Toute preuve se fait en local.
>
> **Niveau :** `niveau:standard` pour le lot ; la ligne de la permission réseau (Lun'Luxuria) avec le soin
> du niveau critique : chaque écriture de la boucle locale testée, chaque refus testé.
> **PR :** à ouvrir en brouillon à l'exécution. **État :** contesté le 17/12 (douze objections, toutes intégrées, voir
> « La contestation »). **Validé par CrOliX le 17/12** (« je valide ») : les cinq choix de la PR
> Lun-Ecosystem/lun-docs#316 et le niveau standard. **Exécuté le 17/12**, livré en brouillon : Lun-Ecosystem/lun-docs#316,
> lun-avaritia#76, lun-anima#297, lun-luxuria#128. Voir « Ce que l'exécution a montré ».

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-avaritia (privé) | `fix/lot-apres-point-d-etape` | #73 | `niveau:standard` |
| lun-anima (privé, le core) | `fix/lot-apres-point-d-etape` | #294 | `niveau:standard` |
| lun-luxuria (privé) | `fix/lot-apres-point-d-etape` | #126 | `niveau:standard`, soin du critique |
| lun-docs (public) | `docs/point-etape-1712` | #315 | `niveau:trivial` |

**But.** Chaque ligne se lit en une phrase : une carte qui remplace un fait ne se valide plus en lot ; une carte du
Bureau dit son jour ; la fenêtre ne joint en clair que ce poste. Les trois services ne se touchent pas : ils avancent
en parallèle, les tests d'abord.

## Critères de fin

Ceux de lun-docs#315, recopiés tels quels. Ils sont figés.

1. Une carte de la bibliothèque qui remplace un fait n'entre plus dans la validation groupée du Bureau, et son
   libellé dit qu'elle remplace. Les autres cartes de fiche se valident en lot comme avant.
2. Au Bureau, au bureau comme au téléphone, une carte née un autre jour dit son jour ; une carte du jour garde son
   heure seule.
3. La fenêtre de Lun'Luxuria ne joint en clair que la boucle locale ; en https, comme avant. Les briques locales et
   un serveur en https restent joints.
4. Rien d'autre ne change. Chaque comportement changé a son test. Barrières vertes dans les trois dépôts. Aucun appel
   payant.

## Ce que le code fait aujourd'hui

Relu sur `main` des quatre dépôts le 17/12, graphe d'abord, puis les fichiers. Chaque constat est un fait relu, sauf
mention.

### Lun'Avaritia : une carte qui remplace un fait (lun-avaritia#73)

- **La carte.** Un brouillon de fiche dont un fait en remplace un autre est servi comme n'importe quelle carte
  d'écriture : même effet (`write`), même libellé (« Fiche enrichie »), avec une ligne « Remplace : ancien → nouveau ».
  Rien ne la distingue d'une fiche qui s'enrichit sans rien barrer. À la validation, l'ancien fait est barré (jamais
  effacé, voir le [dictionnaire](../../standards/dictionnaire.md)).
- **Le Bureau.** Le core met une carte seule dans la validation groupée quand elle est d'écriture, sans envoi et sans
  question, et que son poste parle le contrat 1.4 ou plus. **Il ne lit pas le drapeau `bulk`** : la règle est celle de
  l'effet. Fait relu sur `main` et sur la version en service (0.9.0), où la règle est la même. Lun'Avaritia ne pose
  jamais `bulk`.
- **Ce que le core fait d'une carte `delete`.** Elle n'entre jamais dans le lot ; son feuillet s'ouvre sur le ton du
  danger ; rien d'autre ne lit l'effet (recherche sur tout le code du core). Le cas est déjà testé côté core.
- **L'écart au contrat.** Le contrat dit que la validation groupée porte sur les cartes `bulk` ; le code du core lit
  l'effet. L'écart est déjà noté à la scène 3.7 des flux (T12). Ce lot ne touche pas au core : il s'appuie sur ce que
  le core fait.
- **Ce qui change.** Une carte de fiche **dont au moins un fait remplace un autre** est servie en effet `delete`,
  sous le libellé **« Fait remplacé »**, sa ligne « Remplace : … » inchangée. Une seule règle, sans cas à part : une
  nouvelle fiche qui porterait un remplacement (sans sens métier, mais rien ne l'interdit) la suit aussi, et ne lève
  pas.
- **Le sens de `delete` s'élargit, et c'est écrit.** Un fait barré n'est jamais effacé (dictionnaire). L'effet
  `delete` gagne donc un second cas : « retire quelque chose de ce qui se lit », en plus de « supprime ». Le contrat
  le dira (tâche D1). Sans cette phrase, un lecteur futur prendrait `delete` pour un effacement ; et si le core
  traitait un jour les `delete` autrement (une confirmation de plus, un refus sous un droit), cette carte suivrait
  sans que personne l'ait voulu : le risque est dit ici pour être relu ce jour-là. Toute autre carte de la bibliothèque est servie comme
  avant : nouvelle fiche, fiche enrichie sans remplacement, import, question. Le libellé change aussi sa pile : deux
  cartes qui remplacent, de même nom, restent une pile ; une carte qui remplace ne se pile plus avec une carte qui
  enrichit.
- **Dans les deux sens de version.** Le core en service (0.9.0) face à un Lun'Avaritia neuf : il lit déjà `delete`
  et n'en fait pas un lot. Un core neuf face à Lun'Avaritia 0.4.3 : rien ne change pour lui, sa carte reste
  « Fiche enrichie », groupable : le défaut vu le 17/12 dure jusqu'au déploiement du service, dit sans détour. Aucun
  numéro de contrat neuf, aucune ligne de plus chez le core.
- **Le prix, dit.** Le feuillet d'une carte qui remplace s'ouvre sur le ton du danger (le rouge d'une suppression),
  et la carte perd la mention « Fiche enrichie », même quand elle ajoute aussi des faits. Non vu à l'écran.
- **Test et rouge.** Une carte qui remplace est `delete` et « Fait remplacé » ; une carte à un seul fait qui remplace
  parmi d'autres faits aussi ; une carte sans remplacement, une nouvelle fiche, un import, une question : inchangés.
  Rouge avant : la carte qui remplace est `write`.

### Le core : une carte ne dit pas son jour (lun-anima#294)

- **Aujourd'hui.** Une ligne du Bureau n'écrit que l'**heure** de la carte, pour une carte seule et pour une pile (la
  pile prend la plus ancienne de ses cartes, déjà la première). Une carte qui attend depuis deux jours se lit comme
  une carte du matin. Les mêmes lignes servent au Bureau du bureau et à celui du téléphone (390 px).
- **Ce qui existe.** Le fichier de temps du Bureau sait déjà dire « 14:10 » pour aujourd'hui, « hier, 14:10 », puis
  « lundi 2 novembre, 14:10 » (déjà testé). Les lignes de rappel et d'échéance écrivent déjà leur jour ou leur délai.
- **Ce qui change.** Une carte seule et une pile disent leur moment par cette aide : l'heure seule le jour même,
  « hier, » puis l'heure la veille, le jour en toutes lettres puis l'heure au-delà. Une pile dit le moment de sa plus
  ancienne carte. La feuille ouverte d'une carte le dit aussi, par la même ligne.
- **Quel jour.** Le jour civil de Paris, pas la journée de Natsume (qui commence à 05:00) : une carte née à 02:00
  est « hier » le lendemain matin, comme le disent déjà l'urgence et le rappel.
- **Ce qui ne change pas.** Les urgences, les rappels et les échéances gardent leur ligne : l'issue ne vise que les
  cartes et les piles. Aucune route, aucun contrat, aucun texte du core.
- **Le risque est la largeur.** Une ligne plus longue (« mardi 15 décembre, 05:00, Lun'Avaritia propose ») à 390 px :
  à voir dans Chrome aux deux largeurs, sans coupure illisible ni débordement. C'est une vérification de largeur ; la
  preuve du critère 2 est le test du texte de ligne. Le dépôt n'a pas de test de bout en bout.
- **Test et rouge.** Le texte de ligne est testé à l'heure fixée : carte du jour, carte de la veille, carte plus
  ancienne, pile (la plus ancienne), changement d'heure d'été. Rouge avant : le jour manque.

### Lun'Luxuria : la permission réseau de la fenêtre (lun-luxuria#126)

- **Aujourd'hui.** La permission réseau de la fenêtre admet n'importe quelle adresse, en clair comme en https. Un
  filtre côté Rust s'y ajoute et refuse déjà tout hors de la boucle locale ou d'une origine que la personne a
  confirmée, sans proxy ni redirection. **La permission seule est donc plus large que ce que la fenêtre fait**, comme
  le dit l'issue ; le filtre est la seule barrière, et il l'était par choix (le test l'écrit : « change de sens le
  jour où la portée se resserre »).
- **Ce que la fenêtre joint vraiment.** Un seul appelant : le serveur (qui se règle) et le modèle. Leurs défauts sont
  sur la boucle locale. Les réglages refusent déjà une adresse de serveur en clair hors du poste, et une clé de
  modèle en clair. La voix, l'écoute et les briques locales (reconnaissance, RVC) passent par la page, pas par cette
  permission.
- **Ce que le moteur de la permission impose** (observé, déjà testé dans le dépôt). Une adresse `[::1]` écrite telle
  quelle rend illisible **toute** la permission de la fenêtre, pas seulement elle : la forme à écrire est celle dont
  les deux-points sont échappés. Les formes avec port joker admettent l'adresse avec et sans port.
- **Ce qui change.** En clair : seulement les trois écritures de la boucle locale (le nombre, `localhost`, `[::1]`),
  avec ou sans port. En https : toute adresse, comme avant (le filtre et la confirmation de la personne restent).
  Rien d'autre dans la liste des permissions.
- **Ce que la personne perd, dit.** Une origine confirmée **en clair, hors de ce poste** (un modèle sans clé sur une
  autre machine du réseau, par exemple) n'est plus jointe : c'est le but du critère 3. Elle se joint en https. Le
  message de la fenêtre reste celui de la permission refusée. Non vu à l'écran.
- **La règle pour une écriture rare de la boucle locale** (un nombre en hexadécimal, un nom en capitales), si la
  permission la refuse alors que le filtre l'admet : le refus est accepté quand aucun réglage par défaut ni aucun champ
  de la fenêtre ne produit cette écriture ; le test garde son attente neuve et le commit en dit la raison. Sinon, arrêt
  et question à CrOliX.
- **Test et rouge.** Les tests de portée du dépôt passent par le vrai canal de la page, sur la configuration lue telle
  qu'elle est sur le disque : le test qui écrit « toute adresse » devient le test du resserrement. Rouge avant : un
  hôte en clair hors du poste est admis.

## Ce qui est tranché ici

1. **Le remède de lun-avaritia#73 est de l'effet, chez Lun'Avaritia seul**, pas une lecture de `bulk` par le core.
   Raison : le core en service ne lit pas `bulk`, et lui faire lire un drapeau obligerait à le poser sur toutes les
   autres cartes de fiche pour qu'elles gardent le lot. Un effet `delete` est dans le contrat, lu par le core en
   service, et ne coûte rien aux autres cartes. **L'autre voie, écartée :** une ligne chez le core et un drapeau
   neuf qui dit « jamais en lot ». Elle garde `write` et le ton ordinaire, mais elle ajoute un champ à un contrat
   déjà à sa limite de lignes, touche deux dépôts, et ne règle rien tant que les deux ne sont pas déployés. Le prix
   de la voie gardée : le sens élargi de `delete` et le ton du danger.
2. **Le libellé est « Fait remplacé »**, qui reprend le mot de la ligne « Remplace : … » ; il ne parle pas de
   « correction » (c'est un geste de CrOliX sur une carte, voir le dictionnaire) et son dernier mot donne « carte »
   aux toasts, comme tout libellé qui n'est pas « fiche », « tâche » ou « note ».
3. **Le jour d'une pile est celui de sa plus ancienne carte.**
4. **Le resserrement coupe une origine confirmée en clair, hors du poste.** Le critère 3 le dit ; le plan l'écrit.
5. **Le contrat dit ce que le core fait** : une phrase corrigée dans une ligne qui existe (le fichier tient déjà ses
   150 lignes), sans numéro de version.

## Ce qui bouge chez les voisins

Les attentes de test existantes qui changent, par dépôt (le détail est dans les commentaires privés) :

| Dépôt | Attentes qui changent | Raison |
|---|---|---|
| Lun'Avaritia | aucune trouvée : aucun test existant ne regarde l'effet ni le libellé d'une carte qui remplace | l'effet et le libellé ne se lisent que sur des cartes sans remplacement |
| core | une ligne de Bureau d'un test d'écran (« 05:41, … propose »), dont l'horloge n'est pas fixée | la carte de 2026-11-03 dirait son jour |
| Lun'Luxuria | le test « la fenêtre admet tout hôte aujourd'hui » ; peut-être quelques cas du filtre dont l'adresse en clair passait la permission | la permission se resserre |

**Ordre de fusion et de déploiement.** Aucun ne compte. Les trois lignes sont indépendantes et chacune tient dans
les deux sens de version (voir plus haut). Les trois PR peuvent être fusionnées dans n'importe quel ordre ; l'effet
de la ligne Lun'Avaritia se voit quand le service est déployé, après la version que CrOliX demandera.

## Les contraintes de l'exécution

- Les tests d'abord, par le testeur de la tâche, vus rouges avant le code ; le développeur de chaque dépôt ensuite ;
  le relecteur après chaque tâche. **La session lance chaque suite entière, une à la fois** : le poste n'en tient
  qu'une.
- Aucun appel payant, aucun modèle, aucun déploiement.
- Ce qui ne se prouve qu'à la main est dans « Pour le desktop, sans bloquer ».

## Les tâches

Les lignes A, B et C sont indépendantes et partent **en parallèle** (un agent par dépôt). D suit.

### A. Lun'Avaritia (développeur général briefé : le dépôt n'a pas de spécialiste)

- [x] **A1. Les tests, avant tout code** (`lun:testeur`, lun-avaritia). Rouges : la carte d'un brouillon de fiche dont
  au moins un fait remplace un autre est `delete`, libellée « Fait remplacé », ligne « Remplace : … » gardée ; un
  seul fait qui remplace parmi des faits simples suffit ; chaque autre sorte de carte est inchangée (nouvelle fiche,
  fiche enrichie sans remplacement, import, question de contradiction, question de doublon), effet et libellé. Un
  test par la route des cartes du contrat. **Exclu :** ce que la nuit appelle « remplacer » (lun-avaritia#75).
- [x] **A2. Le code** (développeur général, *après A1*). Brief : la carte d'un brouillon de fiche qui porte un fait
  remplaçant est `delete` sous « Fait remplacé » ; rien d'autre ne change, ni la ligne « Remplace : », ni la liaison,
  ni le contrat, ni l'écran du dépôt. Le guide du dépôt suit si une ligne décrit l'effet des cartes.
- [x] **A3. Relire** (`lun:reviewer`, *après A2*). Le diff contre ce plan ; qu'aucune autre carte n'a changé.

### B. Le core, l'écran du Bureau

- [x] **B1. Les tests, avant tout code** (`lun:testeur`, lun-anima). Rouges : le texte de ligne d'une carte seule et
  d'une pile, à l'heure fixée (jour même, veille, plus ancien, pile de cartes de deux jours, jour de changement
  d'heure) ; les lignes de l'urgence, du rappel et de l'échéance inchangées ; l'attente existante de l'écran changée
  avec son horloge fixée, raison dite dans le message du commit. **Exclu :** les urgences, les rappels, tout texte du
  core.
- [x] **B2. Le code** (`lun:dev-front`, *après B1*). Brief : la ligne d'une carte et d'une pile dit son moment par
  l'aide de temps du Bureau qui existe, la pile par sa plus ancienne carte. Rien d'autre. **Vérifier dans Chrome**, au
  bureau et à 390 px, sur des données jetables : carte du jour, de la veille, plus ancienne, pile ; ligne lisible,
  sans débordement, la feuille ouverte comprise.
- [x] **B3. Relire** (`lun:reviewer`, *après B2*). Le diff contre ce plan ; aucune autre ligne de l'écran n'a bougé.

### C. Lun'Luxuria

- [x] **C1. Les tests, avant tout code** (`lun:testeur`, lun-luxuria). Rouges, par le vrai canal de la page, sur la
  configuration lue telle qu'elle est : admis, en clair, le nombre, `localhost` et `[::1]`, avec et sans port ;
  admis, en https, un hôte quelconque ; refusés, en clair, un hôte hors du poste, un nom qui commence comme la
  boucle locale, une autre adresse de la même famille, avec ou sans port. L'attente existante qui dit « toute
  adresse » est changée avec sa raison. Lancer chaque test seul, constater le rouge.
- [x] **C2. Le code** (`lun:dev-luxuria`, *après C1*). Brief : la permission réseau de la fenêtre garde les entrées
  https, et ne garde en clair que les trois écritures de la boucle locale, avec port joker, `[::1]` échappé comme le
  moteur le veut. Les pages du dépôt qui disent « toute adresse » suivent le code. Rien d'autre : ni le filtre, ni la
  confirmation, ni les autres permissions.
- [x] **C3. Relire** (`lun:reviewer`, *après C2*). Que la liste des autres permissions n'a pas bougé, et que chaque
  forme de la boucle locale est testée.

### D. lun-docs

- [x] **D1. La doc qui suit** (*après A2, B2 et C2*, agent de la session). Le contrat satellite : la phrase de la
  validation groupée dit la règle du core (une carte d'écriture, sans envoi ni question, `bulk` n'y décide pas) dans
  une ligne qui existe, sans numéro de version ; **le fichier tient ses 150 lignes**, puis `npm run sync` et
  `npm run sync:check`. La même ligne dit le second cas de `delete` (retirer de ce qui se lit). Les scènes de flux, au
  plus court : seulement les lignes qui disent `write` ou « Fiche enrichie » pour une carte qui remplace, et l'écart
  T12 (scènes 2, 3.7, 7 et 13). Aucune autre page. Le critère 4 vise le comportement : ces lignes de doc le suivent.
- [x] **D2. La suite.** `2026-12-03-la-suite.md` : une ligne du lot.
- [x] **D3. Livrer** (`lun:livreur`, *après les PR de code ouvertes et la suite entière de chaque dépôt*). Cocher ce
  plan, une PR lun-docs en brouillon, les trois PR de code en brouillon. « Closes » #73, #294, #126 dans chaque PR de
  code. **À fusionner** par CrOliX ; aucune version.

## Ce qui se ferme, ce qui reste ouvert

| Issue | À la fusion | Reste ouvert pour |
|---|---|---|
| lun-avaritia#73 | se ferme | rien |
| lun-anima#294 | se ferme | rien |
| lun-luxuria#126 | se ferme | la preuve au desktop (voir plus bas) |
| lun-avaritia#75 | reste ouverte | ce que la nuit appelle « remplacer » |
| lun-docs#315 | se ferme avec la PR lun-docs | rien |

## Pour le desktop, sans bloquer

À jouer à la main sur le poste, quand CrOliX y sera, sans retarder la fusion :

- La fenêtre rejoint toujours le serveur et le modèle sur la boucle locale, et un serveur en https.
- Une origine confirmée en clair hors du poste dit son refus à l'écran (le message de la permission), sans se figer.
- L'écran de réglages de la fenêtre : le texte qui propose de confirmer une adresse hors du poste reste vrai pour
  une adresse en clair (il ne l'est plus tout à fait ; le texte seul, **hors lot**, à voir).

## Exclu

- **La version et son déploiement**, la montée de Hono, le lot 4b de l'axe assistant, l'écoute au desktop.
- **Ce que la nuit appelle « remplacer »** (lun-avaritia#75).
- **Le jour des urgences, des rappels et des échéances** : leur ligne dit déjà ce qu'il faut.
- **Une lecture de `bulk` par le core**, ou tout numéro de contrat neuf.
- **Un message neuf pour une adresse en clair refusée** par la fenêtre.

## Ce qui reste hypothèse

- **Le ton du danger** sur le feuillet d'une carte qui remplace : relu dans le code, non vu à l'écran.
- **Les formes de la boucle locale** que le moteur de la permission ne normalise peut-être pas (un nombre écrit en
  hexadécimal, un nom en capitales) : le filtre les lit déjà comme la boucle locale ; le test dira si la permission
  en fait autant. Non reproduit.
- **La largeur à 390 px** d'une ligne qui porte un jour : à voir dans Chrome.
- **Le tableau des attentes** est relu par recherche dans les tests, pas par une exécution : chaque tâche de tests
  confirme en lançant le fichier avant de le changer.
- **Aucune exécution** : rien n'a tourné dans cette rédaction.

## Ce que l'exécution a montré (17/12)

- **Lun'Avaritia.** Quatre tests rouges avant le code, pour la bonne raison (la carte restait d'écriture), verts
  après ; les gardes des autres sortes de carte vertes avant et après. Un fait sans remplacement n'arrive jamais vide
  autrement que par son absence : aucune garde de plus. Suite entière : 712 tests. Relecture : « prêt » ; aucun
  lecteur de la carte, dans le dépôt, ne lit son effet ni son libellé.
- **Le core.** Cinq tests rouges avant le code (le jour manquait), verts après. Vu dans Chrome sur un core jetable,
  à 1280 px et à 390 px : « lundi 14 décembre, 08:05, … propose », une pile au jour de sa plus ancienne carte,
  « hier, 16:10, … propose », « 09:30, … propose » ; lignes et feuille ouverte lisibles, sans débordement. Suite
  entière : 5 342 tests. Relecture : « prêt ». L'horloge réelle est désormais rendue après chaque test du fichier
  d'écran (remarque de la relecture).
- **Le Bureau du téléphone, à trancher.** Sa ligne compacte ne montre que le type, le poste et le titre : ni heure
  ni jour, avant comme après. Chaque ligne mène à « À trancher », qui dit le jour. Le critère 2 est tenu là où une
  ligne montrait son heure ; ajouter le moment à la ligne compacte change un écran du téléphone et attend la décision
  de CrOliX.
- **Lun'Luxuria.** Deux tests rouges avant le code (un hôte en clair hors du poste était admis ; le fichier portait
  deux entrées en clair ouvertes), verts après. Suite Rust entière : 221 tests ; suite de la page : 1 763 tests.
  **Les écritures rares de la boucle locale restent admises** (leurs tests passent par la fenêtre, donc par la portée
  neuve) : la règle écrite d'avance n'a pas eu à jouer. Relecture : « prêt ».
- **Sorti du lot :** le texte des réglages qui propose encore de confirmer une adresse en clair hors du poste
  (lun-luxuria#127).
- **Non joué :** rien sur l'instance ; la fenêtre réelle (« Pour le desktop, sans bloquer ») ; le ton du danger sur
  le feuillet d'une carte qui remplace, contre un vrai core.

## La contestation du 17/12

Un contradicteur a relu le plan contre le code : « à amender », aucune objection bloquante, douze points, tous
intégrés.

- **Vérifié par lui, le plan tient :** l'effet d'une carte n'est lu par le core qu'à deux endroits (la validation
  groupée, le ton du feuillet) ; ni Natsume, ni les notifications, ni le Journal, ni les toasts ne le lisent ; la
  ligne du Bureau n'a que trois lecteurs, le téléphone compris ; la forme échappée de `[::1]` est la bonne ; le mode
  « seul » de la fenêtre reste joint ; aucun ordre de fusion ne compte.
- **Intégré :** le sens élargi de `delete` écrit ici et au contrat ; l'autre voie (une ligne chez le core) nommée et
  écartée avec sa raison ; la tâche D1 tenue au plus court ; le jour civil de Paris dit ; la largeur à 390 px donnée
  pour une vérification, pas pour une preuve ; l'absence de test de bout en bout relue ; la nouvelle fiche qui
  remplace sous la même règle ; la mention « Fiche enrichie » perdue, dite ; la règle d'avance pour une écriture rare
  de la boucle locale.
- **Resté non vérifié :** les écrans de Lun'Avaritia ligne à ligne ; ce que le moteur de la permission fait d'une
  écriture rare ; la forme d'un fait sans remplacement à l'entrée de la carte. Chaque tâche de tests le dira.
