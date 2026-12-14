# Le lot d'avant version : neuf petites lignes dans trois services, plus deux ajouts. Plan

> **Issues :** lun-docs#306 (le chapeau, critères figés) ; les issues privées lun-acedia#153, #74, #108, #132,
> lun-avaritia#41, #36, lun-anima#143, #120, #79. Deux ajouts sans issue : la route d'appairage du core et la montée de
> `cross-spawn` dans les trois dépôts ; la montée de Hono n'a pas d'issue non plus. **Trois lignes du chapeau sortent
> du lot** (lun-anima#175, #153, #117) : voir « Sorti du lot ». Ce plan ne décrit que des comportements vus de
> l'extérieur ; le détail privé (fichiers, lignes, tests touchés, appelants) est posté en commentaire d'une issue
> privée de chaque dépôt.
> **Source :** le tri du 14/12 de toutes les issues ouvertes (voir [la suite](2026-12-03-la-suite.md)).
>
> **Cadre (CrOliX, 14/12) :** avant de regrouper une version, un lot court de petites lignes, sans décision de
> produit, sans mesure payante, sans desktop ni NAS. **Aucune version, aucun déploiement :** CrOliX demandera la
> version après le lot. Toute preuve se fait en local.
>
> **Niveau proposé :** `niveau:standard` pour le lot ; les trois lignes de l'appairage (`POST /lun/v1/pair` chez
> Lun'Acedia et Lun'Avaritia, `POST /api/pair` chez le core) avec le soin du niveau critique : cas limites testés,
> preuve de bout en bout décrite dans la PR.
> **PR :** lun-docs#307 ; lun-acedia#174, lun-avaritia#71, lun-anima#285, en brouillon. **État :** contesté le
> 14/12, objections intégrées ; **validé par CrOliX le 14/12** (« je valide »), avec ses quatre écarts aux
> critères. **Exécuté le 14/12** : voir « Ce que l'exécution a montré ». À fusionner par CrOliX.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-acedia (privé) | `fix/avant-version` | #153, #74, #108, #132, Hono, `cross-spawn` | `niveau:standard` |
| lun-avaritia (privé) | `fix/avant-version` | #41, #36, Hono, `cross-spawn` | `niveau:standard` |
| lun-anima (le core, privé) | `fix/avant-version` | #143, #120, #79, son appairage, Hono, `cross-spawn` | `niveau:standard` |
| lun-docs | `docs/lot-avant-version` | ce plan, le contrat, deux scènes de flux, la suite, les coches | `niveau:standard` |
| lun-luxuria | aucune | sans objet | sans objet |

**But.** Neuf des douze lignes d'origine, plus l'appairage du core et `cross-spawn` étendu : chaque ligne se lit en une
phrase. Les trois dépôts ne se touchent pas : ils avancent en parallèle, un agent par dépôt, les tests d'abord.

## Critères de fin

Ceux de lun-docs#306, recopiés tels quels. Ils sont figés. Les écarts que ce plan propose sont dans la section
suivante : CrOliX les valide avec le plan, ou les refuse.

1. Hono est en 4.13.23 dans les trois services ; `cross-spawn` en 7.1.0 dans Lun'Acedia. Les suites passent.
2. L'appairage d'un poste (`POST /lun/v1/pair`) refuse, chez Lun'Acedia et chez Lun'Avaritia, un corps qui n'est pas
   déclaré en JSON. Un appairage normal passe comme avant.
3. Lun'Acedia : le tri ne traite plus un mail déjà en corbeille ou en indésirables, sans appel au modèle ; une vue
   d'étiquette n'affiche plus les indésirables.
4. core : la clé d'un fournisseur qui expire est notifiée à son juste niveau ; « clé rétablie » a l'importance de sa
   ligne de journal ; le masque des secrets ne prend plus « … » pour une valeur ; une carte introuvable chez le poste
   n'est dite « Retirée » que si le poste le dit ; le message d'un modèle inconnu ne nomme plus de variable ;
   l'adresse d'exemple du core est celle de la boucle locale.
5. Lun'Avaritia : son guide de dépôt dit la règle des modèles en entier ; lun-avaritia#36 se ferme.
6. Rien d'autre ne change. Chaque comportement changé a son test. Barrières vertes dans les trois dépôts.

## Écarts aux critères, validés par CrOliX le 14/12

1. **Critère 1 : `cross-spawn` en 7.1.2 (7.1.1 au moins), dans les trois dépôts.** La 7.1.0 corrige l'avis critique et
   l'un des deux avis élevés, pas le second (injection de commande sous Windows), corrigé en 7.1.1. Le même 7.0.6 est
   verrouillé chez Lun'Avaritia et chez le core, en développement : un geste de verrou, sans code, dans des dépôts
   déjà ouverts par le lot.
2. **Critère 2 : la route d'appairage du core entre aussi.** Même défaut que chez les satellites (corps lu sans regarder
   son type, un verrou qui compte les échecs), même parade, mêmes cas limites, même refus non compté.
3. **Critère 4 : trois lignes en sortent** : la clé qui expire, « clé rétablie », la carte introuvable. Voir « Sorti du
   lot » : deux sont des décisions de produit, la troisième n'est pas une petite ligne.
4. **Critère 4 : s'y ajoutent les valeurs par défaut des commandes du terminal du core**, que l'issue lun-anima#79 vise
   aussi, avec l'adresse d'exemple.

## Ce que le code fait aujourd'hui

Relu sur `main` des trois dépôts le 14/12, graphe d'abord, puis les fichiers. Chaque constat est un fait relu, sauf
mention. Pour chaque ligne : ce qui est, ce qui change vu de l'extérieur, le test, ce qui est rouge avant le code.

### Hono et cross-spawn (les trois services)

- **Hono.** Les trois services déclarent `^4.13.19` et verrouillent 4.13.19. La 4.13.23 (26/11) corrige trois avis
  de sécurité : un contournement de middleware par le routeur, une pollution de prototype par un nom de méthode, un
  chemin amputé sous Bun. Fait vérifié aux avis publiés de Hono. **Trois autres avis ont été publiés le 14/12**
  (montage d'une application, `except()`, routeur `hono/quick`), corrigés en 4.13.27, publiée le même jour : elle
  est refusée par la quarantaine de sept jours des dépôts jusqu'au 21/12. Une recherche dans le code des trois
  services ne trouve aucun de ces trois emplois. **Le lot monte en 4.13.23 maintenant ; la montée en 4.13.27 se fera
  avec la version, si CrOliX la demande après le 21/12 : un second geste de verrou, dit d'avance.**
- **`@hono/node-server`.** Verrouillé en 2.1.9, dernière 2.1.12 (14/12). Aucun avis trouvé pour la 2.1.9 ; son
  paquet accepte tout Hono 4. **Il ne suit pas** : hors lot.
- **`cross-spawn`.** Verrouillé en 7.0.6 dans les trois dépôts (dépendance de développement, outils de contrôle).
  Le lot le monte en **7.1.2**, la dernière de la série 7 (29/11), qui passe la quarantaine, dans le verrou seulement.
  Non vérifié : que les outils qui le tirent acceptent cette série sans autre mouvement du verrou ; si un autre
  paquet devait bouger, l'agent s'arrête et le dit.
- **`glob` et `minimatch`.** Verrouillés en 11.1.0 et 10.2.6, tirés à la construction par `vite-plugin-pwa`. Chaque
  avis publié (quatre, sévérité moyenne) n'a **aucune version corrigée** à ce jour ; la dernière `workbox-build`
  demande encore `glob ^11`. **Hors lot** : l'issue lun-acedia#153 reste ouverte pour eux.
- **Test.** Aucun comportement ne change : la preuve est la version lue dans le verrou, la suite entière, le contrôle
  des types et la construction. Rien n'est rouge avant le code, et le plan le dit plutôt que d'inventer un test.

### L'appairage : lun-acedia#74, lun-avaritia#41 et la route du core

- **Aujourd'hui.** `POST /lun/v1/pair` chez chaque satellite, et `POST /api/pair` chez le core, lisent leur corps
  comme du JSON **sans regarder son type**. Une page d'un autre site peut donc y poster un faux code par une requête
  simple (type `text/plain`, sans requête préalable) ; chaque faux code compte au verrou, où cinq échecs en dix
  minutes annulent les codes en cours. Même défaut chez les trois : les satellites et le core ont chacun leur verrou,
  qui compte les échecs.
- **Ce qui change.** Chaque route refuse, **avant** de lire le corps et **sans compter un échec**, tout corps dont le
  type n'est pas `application/json`. Réponse **415** et `{ error }` lisible. Le type se compare sans la casse et sans
  ses paramètres : `application/json; charset=utf-8` et `APPLICATION/JSON` passent ; absent, `text/plain`,
  `application/jsonx`, `application/json, text/plain`, `multipart/form-data` sont refusés. Un corps vide déclaré en
  JSON reste ce qu'il est aujourd'hui. Les autres routes ne bougent pas : elles portent un jeton, la requête simple
  d'un autre site n'y a pas de prise.
- **Les appelants légitimes envoient du JSON partout** (relu dans les trois dépôts et chez Lun'Luxuria).
  - Côté core vers un satellite : la liaison, par code ou par autorisation, envoie `application/json`.
  - Côté postes : l'écran d'appairage de Lun'Acedia et celui de Lun'Avaritia ; les démonstrations, les bancs et les
    tests ; le seul `curl` des docs l'annonce.
  - Côté route du core : l'écran du panneau, la commande de conversation du terminal, le corps Lun'Luxuria et son
    banc, le banc de la chaîne, le harnais de tests.
  - Aucun appelant à corriger. Un client inconnu qui enverrait sans type serait refusé : c'est le but.
- **Le risque du lot** est un refus qui casserait un appairage réel : voir « La preuve de l'appairage ».
- **Reste dehors.** Le second point des deux issues des satellites (l'icône d'erreur à 390 px sur la page
  d'appairage) est de l'écran : **hors lot**, elles restent ouvertes pour lui.
- **Test et rouge.** Dans chaque dépôt, les cas limites ci-dessus : avant le code, `text/plain` et l'absence de type
  sont acceptés (rouge) ; après, refusés, et le compteur d'échecs ne bouge pas.

### lun-acedia#108 : le tri laisse un mail déjà en corbeille ou en indésirables

- **Aujourd'hui.** L'état d'un mail est celui du **cache**, tenu à jour par la synchronisation avec Gmail. Au moment de
  trier, le tri ne regarde qu'une chose : le mail porte-t-il l'étiquette de la boîte de réception ? Un mail qui porte
  aussi corbeille ou indésirables passe donc, et paie un appel au modèle. La synchronisation, elle, n'ajoute à la
  file que ce qui porte cette étiquette ; elle ne regarde pas non plus la corbeille.
- **Ce qui change.** Le tri écarte le mail **au plus court, au moment de le traiter** : un mail en corbeille ou en
  indésirables sort de la file **sans proposition et sans appel au modèle**, comme un mail déjà rangé aujourd'hui.
  La synchronisation ne bouge pas (son signal « nouveau mail » reste le même).
- **Le gain est étroit, dit sans détour.** Avec le vrai Gmail, un mail mis en corbeille perd sa boîte de réception :
  le cas ne se pose que dans une course entre la synchronisation et le tri. Un mail sorti de la corbeille ensuite
  n'est pas re-proposé, comme tout mail revenu en boîte aujourd'hui : rien de neuf.
- **Ce que deviennent les mails déjà proposés.** Rien : une proposition en attente d'un mail qui a quitté la boîte
  n'est déjà plus servie dans « À valider » ; son état côté poste est « expirée ». Ce lot ne la touche pas.
- **Limite dite.** Le cache peut retarder sur Gmail : un mail mis en corbeille dans Gmail après la dernière
  synchronisation reste vu en boîte. Relire Gmail avant chaque appel est plus que ce lot : hors périmètre.
- **Test et rouge.** Un mail livré avec boîte de réception et corbeille, puis un avec boîte de réception et
  indésirables, passent le tri avec un classeur espion : zéro appel, aucune proposition, file vidée. Rouge avant : le
  classeur est appelé.

### lun-acedia#132 : une vue d'étiquette ne garde pas les indésirables

- **Aujourd'hui.** La vue d'une étiquette exclut la corbeille mais pas les indésirables : un mail non lu qui porte
  l'étiquette et les indésirables est listé, avec ou sans le filtre « non lus », et **compté** par l'écran.
- **Décidé ici** (le tri du 14/12 le recommande) : **exclure**, comme la corbeille. La liste et le compte des non lus
  par étiquette l'excluent ; sans le compte, l'écran afficherait une liste et un compte qui se contredisent.
- **La lecture au-delà du cache, chez Gmail, ne change que si un test le prouve** avec le faux Gmail du dépôt (qui sait
  lire la requête). Si le faux Gmail écarte déjà les indésirables par défaut, ou si le test ne peut pas être rouge
  avant le code, cette partie **sort du lot** et le dit dans la PR : pas de précaution non prouvée.
- **Test et rouge.** Une étiquette avec un mail lu et un non lu en indésirables : la liste, la liste filtrée sur les
  non lus et le compte les écartent. Rouge avant : le mail est listé et compté. Un test existant exige déjà que
  liste filtrée et compte s'accordent : il se garde.

### lun-avaritia#36 : la règle des modèles, en entier

- **Aujourd'hui.** Le guide du dépôt dit, à la fin de sa ligne sur le dépôt public, « aucun modèle non tracé ». La
  règle d'origine (`standards/structure-projet.md`) est : un modèle est admis s'il est **petit, libre, nécessaire à
  l'app et tracé**.
- **Ce qui change.** La règle des modèles est écrite en entier dans cette ligne. **Le mot « public » de la ligne ne
  se touche pas** : les quatre dépôts de code sont privés aujourd'hui, et la mention « dépôt public » des guides de
  Lun'Acedia et de Lun'Avaritia est périmée ; elle est suivie par lun-docs#264, pas par ce lot. Aucun comportement.
- **Reste dehors.** L'autre point de l'issue (le NAS dans l'image, le README et l'export) est contraire à l'ADR 0014 :
  il **tombe**, dit dans le commentaire de fermeture. L'issue **se ferme** à la fusion.
- **Test.** Aucun, c'est un texte. Les barrières du dépôt passent.

### lun-anima#143 : le masque des secrets prend « … » pour une valeur

- **Aujourd'hui.** Après « mot de passe est », le masque lit le mot suivant. Un mot fait de lettres seules n'est pas
  une valeur ; **« … » n'est pas une lettre** : « mot de passe est changé… » (un texte coupé à 25 signes) est lu
  comme une valeur et devient « mot de passe est [masqué] ». Le mot est perdu.
- **Ce qui change.** « … » ne compte comme signe de fin de phrase **qu'en fin de mot**. Un « … » au milieu d'une valeur
  (« abc…def ») garde la valeur : elle se masque comme avant. Une vraie valeur (un chiffre, un signe, ou après « : »
  ou « = ») se masque comme avant.
- **Test et rouge.** Un test par cas : la phrase de l'issue, coupée, reste entière (rouge avant : le mot est masqué) ;
  une valeur avec « … » au milieu se masque encore ; une valeur coupée en fin de mot se masque encore ; les phrases
  déjà gardées (« mot de passe est changé ») ne bougent pas.

### lun-anima#120 : le message d'un modèle inconnu nomme une variable

- **Aujourd'hui.** Dans les réglages, un modèle sans tarif connu, et un modèle sans réglage de raisonnement chez un
  fournisseur qui l'exige, sont refusés (400) par un message qui dit d'ajouter une ligne dans une **variable
  d'environnement**. L'écran juge ce texte trop technique et montre « Ce réglage ne s'est pas enregistré ».
- **Ce qui change.** Les deux messages ne nomment plus de variable : « Le modèle X n'a pas de tarif connu » et « Le
  modèle X n'a pas de réglage de raisonnement ». **Plus aucune trace ne dit comment corriger**, hors la documentation
  du core : le détail technique n'est pas ajouté au journal du serveur (la route n'a pas de journal à elle). À
  contester si le détail doit être gardé.
- **Le nom du modèle est repris dans le message, et l'écran juge « trop technique » un texte qui porte certains mots
  en capitales.** Un test d'écran avec un nom de modèle en capitales dit si le message s'affiche. S'il est rouge, la
  cause est la règle de l'écran, pas le message : l'agent s'arrête et le dit, sans élargir.
- **Ne change pas.** L'événement « conversation non configurée » (même famille, texte pour CrOliX au Journal) et la
  commande de mesure du terminal nomment aussi une variable : **hors lot**, l'issue ne vise que le message du
  réglage.
- **Test et rouge.** Les messages des refus ne contiennent aucune variable (aucun mot en capitales avec un tiret bas) ;
  l'écran les rend lisibles, y compris avec un nom de modèle en capitales. Rouge avant : les quatre attentes de texte
  existantes nomment la variable.

### lun-anima#79 : l'adresse d'exemple du core

- **Aujourd'hui.** L'exemple de configuration et la valeur par défaut des commandes du terminal qui parlent au core
  (le chat, la veille nocturne et le matin) disent `localhost`. Le standard des environnements tient le core sur
  `127.0.0.1:8788` partout.
- **Ce qui change.** L'exemple et les deux valeurs par défaut disent `http://127.0.0.1:8788`. Une seule valeur, partagée
  par les deux commandes, pour qu'elles ne divergent plus. Un client qui fixe sa propre adresse n'est pas touché.
- **Pourquoi c'est plus qu'un texte.** Selon le système, `localhost` peut se résoudre en `::1` quand le core n'écoute
  que sur `127.0.0.1` : un refus de connexion. Non reproduit ici ; la règle du standard suffit à décider.
- **Test et rouge.** Un test lit l'exemple et la valeur par défaut des commandes : les deux valent
  `http://127.0.0.1:8788`. Rouge avant : `localhost`.

## Sorti du lot

Trois lignes du chapeau sortent. **Elles restent ouvertes**, avec le constat du jour, pour leur issue.

- **lun-anima#175 : une carte introuvable est dite « Retirée » sans que le poste le dise.** Pas une petite ligne.
  - *Aujourd'hui :* toute réponse 404 du poste à la lecture d'une carte vaut « Retirée par le poste, sans décision ».
    Les postes réels rendent 404 et `{ "error": "Carte inconnue" }` quand la carte n'existe plus ; une route
    inconnue ou un poste d'une autre version rend un 404 en texte brut. Le contrat fixe la forme du corps d'erreur,
    pas son texte.
  - *Règle envisagée :* « Retirée » pour une 404 au corps JSON portant un `error` de type texte ; toute autre 404 est
    une lecture échouée. **Ce qui la rend plus grosse :** une carte ni dans la liste ni rendue « retirée » n'est
    écrite nulle part, est relue à chaque passe avec une ligne de journal à chaque fois, et rien ne la fait finir : la
    demande de conversation qui l'attend ne se ferme jamais. Il faut une **borne** (un nombre d'essais ou une durée,
    puis un état dit) : un petit chantier à cadrer. Le comportement d'aujourd'hui a au moins le mérite de finir.
  - *Les onze cartes « retirées » des 07 et 08/12* : cette ligne ne les explique pas par elle seule, et rien ne le
    prouve. Une carte de mail qui quitte la boîte est lue « expirée » par un autre chemin. Cause non établie.
- **lun-anima#153 : la clé qui expire part en « normal » à J-14.** Le contrat et le standard des notifications disent
  `low` à J-14, le code dit `normal`. **Décision de produit, pas une ligne** : à CrOliX de dire lequel suit l'autre.
  - *En `low` (le contrat) :* le seul avertissement à J-14 serait une ligne du Journal : ni notification, ni lettre, et
    la pastille n'a aucun lecteur aujourd'hui. Rien d'actif entre J-14 et J-3.
  - *En `normal` (le code, aujourd'hui) :* une notification sur le téléphone à J-14 et une à J-3 ; le contrat et le
    standard changent.
- **lun-anima#117 : « clé rétablie » part en `info`, le standard dit `log`.** Même nature.
  - *En `log` (le standard) :* ni dite, ni dans la lettre, ni au Journal : aucune trace visible du retour de la clé.
  - *En `info` (le code, aujourd'hui) :* une ligne au Journal et dans la lettre du matin ; le standard change.

## Ce qui est tranché ici

1. **L'appairage refuse en 415**, sans compter d'échec, avant de lire le corps, chez les deux satellites et chez le
   core. Le contrat le dit à la ligne de la route et au tableau des erreurs, comme « ajout du 14/12/2026, sans numéro
   de version » (voir la tâche D1).
2. **Hono 4.13.23 et `cross-spawn` 7.1.2** dans les trois dépôts, pas 4.13.27 (quarantaine jusqu'au 21/12) ni 7.1.0
   (avis élevé resté). Un second geste de verrou pour Hono attend la version.
3. **Les indésirables sont exclus** d'une vue d'étiquette et de son compte ; sa lecture au-delà du cache seulement si un
   test le prouve.
4. **Le message d'un modèle inconnu ne garde aucune trace technique** ajoutée ; la documentation la garde.
5. **Les restes sont nommés hors lot** (voir « Exclu ») ; une issue qui garde un point ouvert ne se ferme pas.

## Ce qui bouge chez les voisins

Relu pour chaque ligne : les tests existants qui affirment le comportement d'aujourd'hui, les appelants, les
`toEqual` d'objets entiers, les fichiers d'instantané. **Toute attente existante qui change est dite ici, avec sa
raison ; CrOliX en est prévenu.**

| Ligne | Attente existante qui change | Raison |
|---|---|---|
| core#120 | Quatre attentes de texte, dans trois suites de réglages, citent la variable | le message n'en nomme plus |
| core#120 | L'attente de la commande de mesure et celle de « conversation non configurée » nomment une variable | **ne changent pas** |
| core, la documentation du dépôt | Une ligne décrit l'adresse d'exemple du core | alignée sur le code, même PR |

**Aucune autre attente ne change.** Relu :
- **L'appairage, chez les satellites.** Tous les appels des suites déclarent déjà le JSON ; la réponse en 200 et en 401
  ne change pas. Les tests du verrou comptent les échecs : le refus de type n'en ajoute pas.
- **L'appairage, chez le core.** Les appels de ses tests (la route, le harnais, la chaîne) déclarent tous le JSON.
  Le test qui envoie un corps illisible le déclare aussi : il garde sa réponse 400. L'écran du panneau et la commande
  du terminal posent l'en-tête eux-mêmes. **Aucun test existant du core n'envoie un corps sans type** : aucune attente
  ne bouge.
- **Le tri et les vues d'Acedia.** Deux suites livrent déjà un mail « boîte de réception et corbeille » ou « et
  indésirables » (les vues, le résumé du jour) ; leurs attentes portent sur les vues et le compte, pas sur le tri, et
  ne bougent pas. Le test du compte par étiquette garde ses valeurs : le cas des indésirables s'y ajoute en nouveau
  test. Un fichier d'instantané existe chez Acedia ; il porte sur la consigne de l'agent et ne cite ni étiquette
  ni indésirables.
- **Le masque et les adresses du core.** Les tests du masque listent des phrases qui restent telles quelles : elles se
  gardent. Aucun test ne lit l'adresse par défaut des commandes. Les fichiers d'instantané du core (rejeu de la porte,
  textes de délégation, historique d'outils) ne citent ni clé, ni adresse, ni message de réglage.
- **Les écrans du core.** Un test d'écran donne un refus sans variable et attend le texte clair : il se garde.

## La preuve de l'appairage

C'est le seul vrai risque : un refus qui casse l'appairage d'un vrai poste. Elle se fait en trois étages, et se décrit
dans la PR.
1. **Les cas limites** (niveau critique), dans chacun des trois dépôts : type absent, `text/plain`,
   `application/json; charset=utf-8`, `APPLICATION/JSON`, `application/json ;charset=utf-8` (espace avant le
   point-virgule), `application/jsonx`, `application/json, text/plain`, `multipart/form-data`, corps vide déclaré en
   JSON. Pour chaque refus : 415, aucun échec compté, un code valide encore utilisable ensuite. Pour chaque cas
   accepté : le comportement d'aujourd'hui.
2. **Le client légitime, de bout en bout, sans port local.** Dans chaque satellite, un test donne au **vrai client de
   l'écran d'appairage** une fonction d'appel qui passe sa requête telle quelle à la **vraie application** du
   satellite. Le client réel construit la requête, l'application la reçoit : un jeton revient. Même preuve qu'avec un
   serveur, moins chère. Exigence gardée : le client réel, pas une requête écrite à la main.
3. **La liaison du core à un satellite.** Aujourd'hui, **aucun test du core ne lit l'en-tête** que la liaison envoie à
   un satellite, et son faux satellite ne contrôle pas le type. À écrire : (a) un test **neuf** lit l'en-tête de
   l'appel d'appairage vers un satellite, par code et par autorisation ; (b) le faux satellite refuse un type non JSON
   **comme le vrai** (415), si bien que chaque test de liaison du dépôt passe ensuite par ce contrôle. Pour la route
   du core elle-même : un test pour chaque appelant qui vit dans son dépôt (l'écran du panneau, la commande du
   terminal, le harnais, la chaîne).

## Les contraintes de l'exécution

- **Un agent par dépôt**, en parallèle ; dans chaque dépôt, les tests d'abord, puis le code, puis la revue.
- **Les agents ne lancent que des tests ciblés** (un fichier). La session principale lance la suite entière de chaque
  dépôt, **une à la fois**, avec le contrôle des types et la construction.
- **Aucun appel à un vrai modèle**, aucune dépense, aucun déploiement, aucune version. Le classeur du tri est un
  espion.
- **Ni `.env`, ni base, ni dossier de données** : bases en mémoire seulement.
- **Une PR par dépôt**, en brouillon, titre en Conventional Commits en anglais, corps au gabarit (`lun:lun-livrer`).
  Les issues qui se ferment portent « Closes » ; celles qui gardent un reste portent « Refs ».
- Les commandes sans `&&`.

## Les tâches

Chaque tâche est un brief. Les trois groupes A, B, C sont **parallélisables** entre eux ; au sein d'un groupe, l'ordre
est celui des numéros. Le groupe D suit.

### A. lun-acedia (agent généraliste briefé, voir plus bas)

- [x] **A1. Les tests, avant tout code** (`lun:testeur`, lun-acedia). Écrire, sans toucher au code de production, les
  tests rouges : (a) la route d'appairage refuse en 415, sans compter d'échec et sans consommer un code valide, tout
  type autre que `application/json` (les neuf cas de « La preuve de l'appairage », étage 1), et accepte ceux qui sont
  déclarés ; (b) le test de l'étage 2 (le vrai client de l'écran, la vraie application, sans port), qui doit passer
  avant et après ; (c) un mail livré avec boîte de réception et corbeille, puis avec boîte de réception et
  indésirables, passe le tri avec un classeur espion : zéro appel, aucune proposition, file vidée ; (d) une
  étiquette avec un mail non lu en indésirables : la liste, la liste filtrée sur les non lus et le compte des non
  lus l'écartent ; (e) la lecture au-delà du cache : un test avec le faux Gmail, **seulement s'il peut être rouge
  avant le code** (sinon le dire, et cette partie sort). Lancer chaque fichier seul, constater le rouge, le dire.
  **Exclu :** l'icône d'erreur à 390 px, toute modification de test existant.
- [x] **A2. Le code** (agent généraliste briefé, *après A1*). Pourquoi pas `lun:dev-core` ni `lun:dev-front` :
  `lun:dev-core` est le développeur du core (Natsume, cartes, routines) ; `lun:dev-front` ne fait que des écrans ;
  aucun des deux ne porte la connaissance du serveur d'un satellite. Brief : (1) l'appairage lit le type avant le
  corps et refuse en 415 (sans compter d'échec), les autres routes ne changent pas ; (2) le tri écarte au traitement
  un mail en corbeille ou en indésirables, sans proposition et sans modèle ; (3) une vue d'étiquette et son compte de
  non lus excluent les indésirables comme la corbeille, et la lecture au-delà du cache si A1 (e) l'a prouvé ; (4) la
  montée de Hono à 4.13.23 (le plancher de la plage monte, le verrou suit) et de `cross-spawn` à 7.1.2, **dans le
  verrou seulement**, avec la quarantaine du dépôt respectée, sans autre paquet qui bouge. Au plus simple, un seul
  garde par lieu. Faire passer A1.
- [x] **A3. Relire** (`lun:reviewer`, *après A2*). Le diff contre ces critères et contre « Exclu ». Regarder avec soin
  l'appairage : aucun appel légitime n'est cassé, aucun refus n'est compté, aucune autre route ne change.
- [x] **A4. Livrer** (`lun:livreur`, *après A3 et la suite entière de la session*). PR en brouillon. Dire dans la PR la
  preuve de bout en bout. « Closes » #108, #132 ; « Refs » #153 (reste `glob` et `minimatch`), #74 (reste l'icône à
  390 px).

### B. lun-avaritia (agent généraliste briefé)

- [x] **B1. Les tests, avant tout code** (`lun:testeur`, lun-avaritia). Les mêmes neuf cas de l'appairage et le même
  test de l'étage 2 que A1 (a) et (b), adaptés à ce satellite, en rouge. **Exclu :** l'icône d'erreur à 390 px.
- [x] **B2. Le code** (agent généraliste briefé, *après B1*). Même raison qu'en A2 pour ne pas prendre `lun:dev-core`.
  Brief : l'appairage lit le type avant le corps et refuse en 415, sans compter d'échec ; Hono 4.13.23 et
  `cross-spawn` 7.1.2 dans le verrou ; la règle des modèles dite en entier (« petit, libre, nécessaire à l'app et
  tracé ») dans la ligne du guide du dépôt, **sans toucher au mot « public »** de cette ligne. Rien d'autre : ni le
  NAS de l'image, du README ou de l'export, ni la mention « public », suivie par lun-docs#264.
- [x] **B3. Relire** (`lun:reviewer`, *après B2*). Même regard qu'en A3 ; les barrières du dépôt passent.
- [x] **B4. Livrer** (`lun:livreur`, *après B3 et la suite entière*). « Closes » #36 (le point du NAS tombe, dit dans le
  commentaire de fermeture) ; « Refs » #41 (reste l'icône à 390 px).

### C. lun-anima, le core

- [x] **C1. Les tests, avant tout code** (`lun:testeur`, lun-anima). Écrire, sans toucher au code de production, les
  tests rouges : (a) l'appairage du core : les neuf cas de l'étage 1, 415, aucun échec compté ; (b) le test **neuf**
  de l'en-tête de la liaison à un satellite, par code et par autorisation (étage 3 a), et le faux satellite qui
  refuse un type non JSON en 415 (étage 3 b) ; un test pour chaque appelant de la route qui vit dans le dépôt
  (l'écran du panneau, la commande du terminal, le harnais, la chaîne) ; (c) « mot de passe est changé… » reste
  entière, une valeur avec « … » au milieu se masque, une valeur coupée en fin de mot se masque encore, un test par
  cas ; (d) les deux messages de refus du réglage ne nomment aucune variable, et l'écran les rend lisibles, y compris
  avec un nom de modèle en capitales ; (e) l'exemple de configuration et la valeur par défaut des commandes valent
  `http://127.0.0.1:8788`. **Les attentes existantes à changer** (tableau de « Ce qui bouge chez les voisins ») : les
  poser ici, avec leur raison dite dans le message du commit. Lancer chaque fichier seul, constater le rouge.
  **Exclu :** la commande de mesure, l'événement « conversation non configurée », la clé qui expire, « clé rétablie »,
  les cartes retirées.
- [x] **C2. Le code** (`lun:dev-core`, *après C1*). Brief : la route d'appairage du core lit le type avant le corps et
  refuse en 415, sans compter d'échec ; le faux satellite refuse comme le vrai ; « … » parmi les signes de fin de
  phrase du masque, **en fin de mot seulement** ; les deux messages de refus sans variable ; une seule valeur
  partagée pour l'adresse par défaut des deux commandes, et l'exemple de configuration ; Hono 4.13.23 et
  `cross-spawn` 7.1.2 dans le verrou. La documentation du dépôt qui décrit l'adresse d'exemple et la route
  d'appairage suit le code. Un garde par lieu, au plus simple.
- [x] **C3. Relire** (`lun:reviewer`, *après C2*). Le diff contre ces critères et « Exclu » ; vérifier qu'aucune attente
  existante n'a changé hors du tableau et que la porte d'attention n'a pas bougé.
- [x] **C4. Livrer** (`lun:livreur`, *après C3 et la suite entière*). « Closes » #143, #120, #79 ; « Refs » #175, #153,
  #117 (sorties du lot, dire leur constat dans le commentaire de l'issue). Dire dans la PR les attentes de test
  changées et leur raison.

### D. lun-docs

- [x] **D1. La doc qui suit** (*après A2, B2 et C2*, agent de la session). **Le contrat satellite** : la ligne de la
  route d'appairage dit « corps déclaré en JSON, sinon 415, non compté au verrou » ; le tableau des erreurs gagne le
  415 ; et un « **Ajout du 14/12/2026, sans numéro de version** » rejoint la liste des ajouts du contrat, dans sa
  forme (Lun'Acedia et Lun'Avaritia le servent en déclarant leur contrat actuel). **Le fichier tient déjà ses 150
  lignes, la limite de `npm run check` :** les ajouts se font dans des lignes existantes, ou en jumelant deux lignes
  sans rien perdre. **Les scènes de flux :** la 12 (S12.3, le verrou : « corps sans code » reste compté, « corps
  non JSON » ne l'est pas ; et l'appairage par la page du core), et la 13 (le satellite seul : ses erreurs et cas
  limites). Puis **`npm run sync`, puis `npm run sync:check`** : les copies du plugin sont générées depuis le
  standard. Aucune autre page.
- [x] **D2. La suite.** `2026-12-03-la-suite.md` : une ligne du tri du 14/12 (déjà posée avec ce plan).
- [x] **D3. Livrer le plan** (`lun:livreur`, *après toutes les PR de code ouvertes*). Cocher ce plan, donner dans sa
  tête le lien de chaque PR, une PR lun-docs en brouillon. **À fusionner** par CrOliX ; aucune version.

## Ce que l'exécution a montré (14/12)

**Les suites entières, lancées une à une par la session, après une installation réelle depuis chaque verrou.**

| Dépôt | Suite entière | Barrières | CI de la PR |
|---|---|---|---|
| Lun'Acedia | 115 fichiers, 1 842 tests passés | lint, typage, format verts | verte |
| Lun'Avaritia | 75 fichiers, 702 tests passés | lint, typage, format verts | verte |
| core | 298 fichiers, 5 246 tests passés, 2 ignorés d'avant | lint, typage, format, construction verts | verte |

- **L'appairage.** Les trois routes répondent le même refus en 415, avant toute lecture, sans échec compté ni code
  consommé. Chaque dépôt prouve ses cas limites (six types refusés, quatre écritures acceptées, cinq refus d'affilée
  sans verrou) et son appairage de bout en bout : le vrai client de l'écran contre la vraie application, sans port.
  Les trois relectures n'ont trouvé aucune autre route publique qui lise un corps. Le corps de Lun'Luxuria, lu dans
  son dépôt, déclare déjà du JSON.
- **Un test qui ne prouvait pas son titre, trouvé à la relecture.** Chez Lun'Avaritia, le cas « type absent »
  envoyait en fait du texte : une requête pose ce type toute seule sur un corps texte. Corrigé, le corps part en
  octets.
- **La vue d'étiquette de Lun'Acedia : une part sort du lot, comme ce plan le prévoyait.** La lecture au-delà du
  cache n'a pas bougé : aucun test ne peut être rouge d'abord, le faux Gmail du dépôt, comme le vrai, écarte déjà
  corbeille et indésirables par défaut. La liste et le compte, qui étaient faux, sont corrigés.
- **Six attentes de texte changent pour le refus d'un modèle inconnu, et non quatre.** Les deux de plus sont de même
  nature : l'ancien texte nommait une variable. Une requête de test du core a reçu son type JSON (elle appairait le
  faux satellite avec un corps texte), sans qu'aucune attente ne bouge.
- **Un nom de modèle en capitales reste illisible à l'écran du core** : la règle qui masque un texte jugé trop
  technique se déclenche sur quatre capitales d'affilée. Aucun nom des tables du dépôt n'est dans ce cas. Hors du
  lot, suivi par lun-anima#284.
- **Le masque des secrets.** Une valeur faite seulement de lettres, sans « : » ni « = », coupée par « … » n'est
  plus masquée ; sans le « … » elle ne l'était déjà pas. C'est la tolérance déjà voulue pour le texte courant.
- **Les dépendances.** Dans les trois verrous, seuls Hono et `cross-spawn` bougent, avec la même empreinte partout.
  `npm` ne monte pas seul un paquet transitif : dans deux dépôts son entrée du verrou a été écrite à la main, puis
  vérifiée par une installation réelle.
- **Le contrat.** La ligne du 415 tient dans les 150 lignes du fichier : deux lignes d'un même paragraphe ont été
  jointes, sans rien perdre.

**Non vérifié.** Aucun appairage réel n'a été rejoué (panneau, bureau, satellite) ; rien n'a tourné sur l'instance.

## Ce qui se ferme, ce qui reste ouvert

| Issue | À la fusion | Reste ouvert pour |
|---|---|---|
| lun-acedia#108, #132 | se ferment | rien |
| lun-acedia#153 | reste ouverte | `glob` et `minimatch`, sans correctif amont |
| lun-acedia#74 | reste ouverte | l'icône d'erreur à 390 px (écran) |
| lun-avaritia#41 | reste ouverte | l'icône d'erreur à 390 px (écran) |
| lun-avaritia#36 | se ferme | rien (le point du NAS tombe) |
| lun-anima#143, #120, #79 | se ferment | rien |
| lun-anima#175 | reste ouverte | la borne des lectures d'une carte sans réponse du poste, à cadrer |
| lun-anima#153 | reste ouverte | décision de CrOliX : `low` ou `normal` à J-14 |
| lun-anima#117 | reste ouverte | décision de CrOliX : `log` ou `info` |
| lun-docs#306 | se ferme avec la PR lun-docs | rien |

## La contestation du 14/12

Aucune objection bloquante. Neuf sont intégrées ; une seule proposition est remplacée, aucune n'est réfutée.

| Objection | Ce qu'elle a changé |
|---|---|
| La preuve de l'appairage, étage 3, était fausse | Un test neuf du core lit l'en-tête ; le faux satellite refuse comme le vrai |
| lun-anima#175 n'est pas petite | Sortie du lot ; son constat et sa règle sont gardés pour l'issue |
| #153 et #117 sont des décisions de produit | Sorties du lot, avec ce que chaque choix ferait voir |
| La route d'appairage du core a le même défaut | Entrée dans le lot, mêmes cas limites, un test par appelant |
| `cross-spawn` 7.1.0 garde un avis élevé | 7.1.2 dans les trois dépôts, au lieu de 7.1.0 dans un seul |
| Le contrat tient 150 lignes et note ses ajouts sans version | D1 : le 415 à la ligne et au tableau, « ajout du 14/12 » ; `sync`, flux 12 et 13 |
| lun-acedia#132 : la lecture au-delà du cache est une précaution | Modifiée seulement si un test la prouve |
| #108 et #143 : gain étroit, « … » au milieu d'une valeur | Course dite ; « … » en fin de mot seulement, un test par cas |
| #120, #79, #36 : nom en capitales, proxy du panneau, mot « public » | Test d'écran ; ces deux restes en « Exclu » ; « public » non touché |
| Le test de bout en bout sur un port local est trop lourd (**remplacé**, pas abandonné) | Étage 2 : le vrai client, la vraie application, sans port |

## Exclu

- **La version et son déploiement**, que CrOliX demandera après le lot. La montée de Hono en 4.13.27 en fait partie.
- **Les vingt-deux autres petites issues du tri du 14/12** : les écrans de Lun'Acedia, la consigne de l'agent, la
  purge des secrets, Lun'Luxuria, les textes de lun-docs.
- **Les trois lignes sorties** (lun-anima#175, #153, #117), voir « Sorti du lot ».
- **Les restes des lignes du lot :** l'icône d'erreur à 390 px (deux issues) ; `glob` et `minimatch` ;
  `@hono/node-server` ; le NAS dans l'image, le README et l'export de Lun'Avaritia ; la mention « dépôt public » des
  guides de Lun'Acedia et de Lun'Avaritia, périmée depuis que les quatre dépôts de code sont privés, suivie par
  lun-docs#264 ; les messages du core qui nomment encore une variable hors du réglage ; le détail technique d'un
  modèle inconnu au journal ; **le mandataire de développement du panneau, qui dit aussi `localhost`**, et **le
  commentaire de l'exemple de configuration, qui cite une commande qui ne lit pas cette variable**.
- **Relire Gmail avant chaque appel du tri**, et ce que deviennent les cartes déjà proposées.

## Ce qui reste hypothèse

- **La montée suivante de Hono (4.13.27)** : trois avis du 14/12, aucun emploi trouvé dans le code, mais refusée par
  la quarantaine jusqu'au 21/12. Elle appartient à la version.
- **`cross-spawn` 7.1.2 et le reste du verrou** : que la montée ne tire aucun autre paquet n'est pas vérifié.
- **Gmail et les indésirables d'une lecture par étiquette** : non vérifié ; la partie n'entre que si un test la prouve.
- **`localhost` et `::1`** : non reproduit.
- **Un nom de modèle en capitales à l'écran** : non rejoué ; le test d'écran le dira.
- **Les avis des paquets** sont lus aux bases d'avis publiques du 14/12 ; un avis publié ensuite n'y est pas.
- **Le tableau des attentes** est relu par recherche dans les tests, pas par une exécution : A1 et C1 confirment
  chaque attente en lançant le fichier avant de la changer.
