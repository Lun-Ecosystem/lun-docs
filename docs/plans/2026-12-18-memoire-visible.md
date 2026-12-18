# Le chantier « la mémoire de Natsume se voit ». Plan

> **Issues :** lun-anima#279 (privée : voir la mémoire de la relation au panneau, en lecture seule). Chapeau :
> Lun-Ecosystem/lun-docs#325. Aucune ligne de ce plan ne dit quoi que ce soit de l'intérieur du core : le détail
> (fichiers, tables, adresses, commandes) va en commentaire de l'issue privée.
> **Source :** la décision de CrOliX du 11/12 (la mémoire de la relation se voit au panneau, en lecture seule),
> reprise le 18/12 dans le [point d'étape](2026-12-18-point-d-etape-recadrage.md) (sections 2, 6 et 7), et celle du
> 30/11 : le panneau du core est le miroir de Natsume, il montre tout ce qu'elle voit et sait.
>
> **Cadre :** la [vision](../../vision.md) promet « une personnalité qui évolue avec ses souvenirs ». Aujourd'hui cinq
> mémoires tournent et **aucune ne se voit** (point d'étape, section 2 : « 5 ; 1 ; 0 »). Ce chantier montre ce qui
> existe, sans rien changer à ce qui s'écrit ni à comment. Il se joue **hors de chez CrOliX** : panneau lancé en
> local, navigateur, données inventées. **Aucune version, aucun déploiement, aucune lecture de l'instance réelle.**
>
> **Niveau :** `niveau:standard`. Le niveau critique du workflow vise le changement de la mémoire ; ici elle se lit
> seulement, et le risque (un texte privé qui sort, un secret) est couvert par des tests nommés (critères 5 et 6).
> **PR :** une en brouillon par dépôt, à ouvrir à l'exécution : lun-anima (privé) et lun-docs (ce plan, des coches,
> une ligne de dictionnaire si D2 est validée). **État :** brouillon, **à valider par CrOliX avant tout code**.
> L'écran de la section « L'écran » et les cinq décisions de la section « Décisions » sont ce qu'il lui reste à
> lire.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (privé) | `feat/memoire-visible` | #279 | `niveau:standard` |
| lun-docs (public) | `docs/memoire-visible` | ce plan, chapeau #325 | `niveau:trivial` |

**But.** Une page, lisible au bureau et au téléphone, où CrOliX lit ce que Natsume garde de la relation : ses
souvenirs, avec leur provenance et leurs mots, et le tempérament en service avec l'histoire de ses versions. Rien
ne s'y change.

## Critères de fin

À jouer en local, sur des données inventées.

1. **La page existe et se trouve.** Depuis la fiche de Natsume (le lieu « Natsume »), la ligne « Mémoire de la
   relation », aujourd'hui grisée sous « bientôt », devient un lien qui dit l'état en une ligne (nombre de souvenirs,
   version du tempérament). Il mène à la page décrite plus bas, qui a son adresse propre et revient à la fiche.
2. **Les souvenirs se lisent.** Du plus récent au plus ancien, par jour, avec pour chacun : le texte, la
   réaction si elle existe, la provenance (dit, déduit, validé), les mots cités et qui les a dits, l'origine
   (conversation ou nom d'un poste). Trente par page, « Plus anciens » pour la suite, sans rien perdre ni répéter.
3. **Le tempérament se lit.** Le texte en service, la date de sa version, ce qui l'appuie (les souvenirs cités, qui
   se retrouvent d'un geste dans la liste) ou « version de départ » ou « restaurée de la version n », puis les
   versions d'avant, chacune lisible.
4. **Lecture seule, prouvée.** Aucun bouton, champ, case ni menu de la page ne change quoi que ce soit. Côté service,
   toute tentative d'écriture sur ces lectures est refusée. Un test le dit pour chaque verbe d'écriture.
5. **Aucun secret ne sort.** Une valeur de la liste fermée des secrets, écrite en clair dans une ligne (comme avant
   un agrandissement de la liste), ressort masquée dans la réponse. Un test avec une valeur **inventée**.
6. **Rien de plus que la page.** Un texte de souvenir ou de tempérament n'entre ni au Journal, ni dans une
   notification, ni dans un journal technique. Un test regarde ce que la lecture laisse derrière elle : rien.
7. **Les états sont tous écrits.** Chargement, vide, erreur, pour chaque section prise seule : une section en
   échec n'efface pas l'autre. Testés, puis vus dans le navigateur.
8. **Le téléphone à 390 px.** Une colonne, aucun défilement horizontal, rien d'illisible ni de coupé, zones de geste
   assez grandes, texte long qui revient à la ligne. Vu dans Chrome sans interface, à 390 px de large.
9. **La DA tient.** Composants du kit commun seulement, surfaces Lun' communes, accent d'Anima en accent seul,
   aucune couleur en dur, mots du dictionnaire, aucune phrase du code à la première ou deuxième personne
   ([`ecriture.md`](../../standards/ecriture.md)). Vérifié écran par écran dans le navigateur.
10. **Tests d'abord, vus rouges. Barrières vertes** (tests du service et du panneau, vérification des types,
    construction du panneau). Aucun appel payant dans ce chantier.

## Ce que le code fait aujourd'hui

Relu sur `main` du core le 18/12 (dernier commit relu : `63c6ca8`), graphe d'abord, puis les fichiers. **Fait**, sauf
mention. L'instance n'a pas été lue : ce qu'elle contient (nombre de souvenirs, versions) n'est pas connu.

### Les cinq mémoires

| Mémoire | Ce qu'elle tient | Écrite | Forme | Écrit pour |
|---|---|---|---|---|
| Les souvenirs | un fait de la relation, sa réaction, sa provenance, parfois les mots exacts et leur auteur | chaque nuit | une phrase de Natsume (« je »), des milliers de signes au plus | l'œil, et le modèle |
| Le portrait de CrOliX | ce qu'elle a compris de lui | chaque semaine, si le journal a grandi | un texte court, à la troisième personne | l'œil, et le modèle |
| Le contexte du jour | ses notes pour la journée, dates en toutes lettres | chaque matin | environ 500 mots, à la troisième personne pour lui | le modèle d'abord |
| Le tempérament | sa façon d'être, qui évolue seule | pesé chaque semaine ; une version exige trois souvenirs cités, étalés sur 14 jours | un texte à la deuxième personne, versions gardées | **le modèle** |
| Le récit de la nuit | la journée racontée, désaccords gardés | chaque nuit, par poste | prose, « je », 120 mots au plus | l'œil, et le modèle |

- **Aucune ne se voit.** Le Journal ne compte que des souvenirs (« 2 souvenirs »). Le Bureau montre la phrase du jour
  et la lettre, pas le contexte qui les porte. Les routes de lecture du panneau (Journal, accueil, réglages) ne
  rendent aucun de ces textes.
- **Le seul écran proche est la fiche de Natsume.** Elle dit déjà : « Mémoire de la relation : ce que Natsume retient
  de la relation, consultable, jamais corrigé », grisée sous « bientôt ». L'Atelier est celui des réglages : rien de
  ces mémoires ne se règle.
- **Le tempérament est déjà lisible et restaurable, mais en ligne de commande** (liste des versions, restauration d'une
  version ou de la graine). Tant qu'il n'a pas évolué, il n'a **aucune ligne** : la version de départ vit dans le code.
  Chaque nouvelle version lève un événement qui renvoie à cette commande.
- **Les souvenirs ne s'effacent ni ne se corrigent** (le code n'a aucune fonction pour). Seule une purge bornée des
  secrets réécrit leur texte, en ligne de commande. Ils n'ont pas de limite de nombre : une lecture doit se paginer.
- **Les secrets.** Une liste fermée, trouvée par motifs fixes, jamais par le modèle. Le texte est masqué **à
  l'écriture**. La nuit masque même une seconde fois, parce qu'un tri stocké avant un agrandissement de la liste
  pouvait en tenir un en clair. **À la lecture, rien n'est masqué aujourd'hui**, faute de lecture.
- **La provenance** : « dit » demande des mots cités, vérifiés dans le message de la journée ; sinon le souvenir est
  « déduit ». « Validé » existe comme valeur, mais je n'ai trouvé nulle part le code qui l'écrit : **non vérifié**, la
  page doit le savoir afficher sans que ce soit sûr qu'il apparaisse.
- **L'origine d'un souvenir** est une référence interne (conversation ou poste, suivie d'un numéro) : seul le premier
  mot a un sens à l'œil.

### Ce qui se montre tel quel, et ce qui pose problème

- **Tel quel :** le texte d'un souvenir et sa réaction (une phrase de Natsume, écrite pour être lue) ; les mots cités ;
  le portrait ; le récit de la nuit.
- **Un texte écrit pour le modèle, pas pour l'œil : le tempérament** (« Tu parles sec… »). Lu seul, il se prend pour
  une consigne ou un reproche. La version de départ porte en plus un bloc d'échanges fictifs balisé. Le montrer tel
  quel, dans un cadre de citation, avec une phrase du code qui dit ce que c'est, et replier les exemples (D4).
  Le contexte du jour est du même ordre : marche suivante.
- **Un souvenir faux que rien ne corrige.** Une déduction peut être fausse ; la relation n'est pas supervisée
  (décision du 29/10, gardée le 11/12). La page ne doit ni le cacher ni promettre un remède : elle **marque la
  provenance** (« déduit » se lit comme une supposition), montre les mots cités qui permettent de juger, et dit une
  fois « lecture seule » sans ajouter de renvoi vers un geste qui n'existe pas.
- **Un secret hors liste, une donnée personnelle.** La liste fermée ne couvre ni santé, ni adresses, ni opinions : ces
  textes sont de la vie privée de CrOliX. Ils restent derrière la clé de l'appareil, comme tout le panneau, et la page
  n'en recopie rien ailleurs (critère 6). Les exemples de ce plan et de ses tests sont inventés.
- **La date.** Un souvenir a le jour de la nuit qui l'a gardé et l'instant de sa source. La page montre **le jour de
  l'instant de la source**, celui où la chose a eu lieu ; la règle de fuseau et du jour de Natsume (la nuit change le
  jour à 05:00) est à reprendre des aides de date du panneau, pas à refaire (non vérifié sur les cas limites).

## L'écran

**Où :** une sous-page de la fiche de Natsume (D1). **Titre :** « Mémoire de la relation » (D2). Les trois mots des
sections sont ceux du dictionnaire : « Tempérament », « Souvenirs », « Portrait » (celui-ci à la marche 2).

### Au bureau

```
 < Retour à la fiche de Natsume
 Mémoire de la relation                                              [ lecture seule ]
 Ce que Natsume garde de la relation avec CrOliX. Rien ne s'y corrige.
 ─────────────────────────────────────────────────────────────────────────────────────
 Tempérament                                           version 3 · en service depuis le 12/12
   Écrit pour Natsume, lu avant chaque réponse.
   ┃ Ta façade est froide et crue. Tu parles sec, avec des mots familiers…
   ┃ (texte entier, cadre de citation, serif discret)
   Appuyé sur 4 souvenirs, du 02/12 au 19/12 : [voir les souvenirs]
   ▸ Exemples du ton (fictifs)                                           (repliés)
   ▸ Versions d'avant (2)      v2 · 05/12 · appuyée sur 3 souvenirs   |  v1 · version de départ
 ─────────────────────────────────────────────────────────────────────────────────────
 Souvenirs                                                            34 au total
   [ Tous ] [ Dits ] [ Déduits ]                                        (marche 1 : Tous seulement)
   Jeudi 17 décembre
     « Je note qu'il préfère les mails courts le matin. »                       [ déduit ]
        Réaction : à garder en tête, sans en faire une règle.
        Origine : conversation · 08:12
     « Il m'a dit qu'il termine le devis vendredi. »                               [ dit ]
        « je termine le devis vendredi » · dit par CrOliX
        Origine : conversation · 18:40
   Mercredi 16 décembre
     …
   [ Plus anciens ]
```

- **Ordre :** le tempérament d'abord (court, il change peu, il **cite** les souvenirs), les souvenirs ensuite (long).
  Le lien « voir les souvenirs » saute au premier souvenir cité et le marque un instant.
- **Le souvenir :** son texte en premier, lisible, sans guillemets du code ; la provenance en pastille du kit (une
  pastille « déduit » plus discrète que « dit », jamais rouge : ce n'est pas une erreur) ; la réaction en ligne
  atténuée ; les mots cités en citation, avec l'auteur nommé par son nom (CrOliX, Natsume) ; l'origine en petit.
- **Les versions d'avant :** une ligne chacune (numéro, date, origine) ; un clic ouvre le texte entier en place.
  Une version restaurée dit « restaurée de la version n » et n'invente pas de souvenirs.
- **Un seul accent** (celui d'Anima) : le lien et la pastille « dit ». Tout le reste dans les gris du socle.
- **Rien d'actif** autre que : ouvrir ou replier, « Plus anciens », « Réessayer », le retour, le saut vers un souvenir.

### Les états

| Section | Chargement | Vide | Erreur |
|---|---|---|---|
| Tempérament | trois lignes grises (Skeleton) | **jamais vide** : « Version de départ en service. Aucune évolution depuis. », avec son texte | bandeau « Le tempérament ne s'est pas chargé. » et « Réessayer » ; la liste des souvenirs reste |
| Souvenirs | cinq lignes grises ; au clic sur « Plus anciens », le bouton se grise (pas de saut de page) | « Aucun souvenir gardé. La nuit de 05:00 en écrit à partir de la journée. » | bandeau « Les souvenirs ne se sont pas chargés. » et « Réessayer » ; une page suivante qui échoue garde les lignes déjà lues et dit son échec sous elles |
| Injoignable | | | le texte unique du panneau pour Natsume injoignable, pas un jargon |

Une réponse vide d'un côté n'interdit rien de l'autre : un tempérament « de départ » avec trente souvenirs est
l'état normal des premières semaines (une version exige trois souvenirs étalés sur 14 jours).

### Au téléphone, à 390 px

- La page est atteinte comme la fiche : par la tête de l'écran (l'accès à Natsume), puis la ligne de la fiche.
  **Non vérifié** : que cette tête reste atteignable sur les écrans du téléphone autres que le Bureau.
- Une colonne. Le titre est celui de la barre du haut, pas répété. « Lecture seule » passe sous le titre.
- Le tempérament s'ouvre **replié sur ses quatre premières lignes**, avec « Tout lire » ; sans cela il prend l'écran.
- Chaque souvenir est une carte pleine largeur ; la pastille de provenance passe **au-dessus** du texte, pas à sa
  droite ; les mots cités ne s'alignent plus sous le texte, ils le suivent.
- « Plus anciens » prend toute la largeur, hauteur de geste confortable. Aucun filtre à cette taille tant que les
  filtres ne sont pas faits.
- Rien ne dépend du survol ni d'un raccourci clavier.

## Ce qui est tranché ici

1. **Une première marche qui montre le plus avec le moins : les souvenirs et le tempérament.** Ce sont les deux que la
   vision relie (« évolue avec ses souvenirs ») : le tempérament cite des souvenirs, la page les montre ensemble.
   Deux lectures, un écran. Le portrait, le contexte du jour et le récit de la nuit sont des marches suivantes.
2. **Lecture seule jusqu'au bout.** Pas de bouton « restaurer » : la restauration d'un tempérament existe en ligne de
   commande, et un geste d'écran la rendrait supervisée de fait, contre la décision du 11/12 (D5).
3. **Le service relit, il ne recompose pas.** Aucune mise en forme, aucun résumé, aucun appel au modèle : les textes
   gardés se rendent comme ils sont, masqués une fois de plus. Rien de payant.
4. **Pas de migration, pas de contrat de satellite touché.** Rien ne s'écrit ; seules des lectures s'ajoutent côté
   core, et un lieu côté panneau. Les satellites ne voient rien.
5. **Pas de recherche, de filtre ni de tri en marche 1** (pastilles « Dits » et « Déduits » grisées ou absentes). Un
   filtre sur du texte privé se juge sur des vrais volumes, qu'on n'a pas.

## Décisions qui reviennent à CrOliX

Chacune avec ses sources, notre contexte, et **une** recommandation. Les cinq valent avant tout code.

### D1. Où vit l'écran

- **Options :** sous-page de la fiche de Natsume ; un thème de l'Atelier ; une entrée du Journal ; un sixième lieu.
- **Sources :** la fiche porte déjà la ligne « Mémoire de la relation, consultable, jamais corrigé » (le code) ;
  l'issue #279 posait la question « fiche de Natsume ou Atelier » ; le dictionnaire définit l'Atelier comme le lieu
  des **droits et des réglages** (« le droit … réglé à l'Atelier ») ; le Journal est ce que le core a **fait**, daté.
  Le panneau compte six lieux fixes ([dictionnaire](../../standards/dictionnaire.md), « un lieu »).
- **Notre contexte :** rien ici ne se règle, donc l'Atelier mentirait sur ce qu'il est ; le Journal mêlerait des
  souvenirs aux faits et finirait par les mettre en notification ; un sixième lieu change la navigation du
  téléphone pour une lecture.
- **Recommandation : une sous-page de la fiche de Natsume**, avec une adresse propre. Elle est dans l'esprit de la
  fiche (qui est Natsume, ce qu'elle garde) et déjà annoncée par elle.

### D2. Son nom

- **Sources :** la ligne actuelle de la fiche et les décisions des 29/10 et 11/12 disent « mémoire de la relation » ;
  le dictionnaire écarte « la mémoire » employé **seul** pour un souvenir et fixe les mots « souvenir », « portrait »,
  « tempérament ».
- **Notre contexte :** « Mémoire de la relation » n'est pas « la mémoire » seule : il nomme l'ensemble ; les sections
  gardent les mots précis.
- **Recommandation : « Mémoire de la relation » pour la page, « Tempérament » et « Souvenirs » pour ses sections**,
  et une ligne au dictionnaire pour que le nom de l'ensemble soit lui aussi tranché (le « Portrait » s'y ajoute à
  la marche 2).

### D3. Ce qui se montre de la relation, à la première marche

- **Options :** le texte seul ; le texte et la provenance ; tout (texte, réaction, provenance, mots cités, auteur,
  origine, jour).
- **Sources :** la décision du 30/11 (le panneau montre tout ce qu'elle voit et sait) ; la règle de la mémoire
  (« un fait n'entre qu'avec sa citation », point d'étape § 5) ; le constat plus haut (un souvenir faux ne peut pas
  être corrigé).
- **Notre contexte :** puisque rien ne se corrige, ce sont la provenance et les mots cités qui laissent CrOliX
  **juger** un souvenir ; les cacher rendrait la page plus propre et la mémoire moins honnête.
- **Recommandation : tout montrer,** sauf la référence interne d'origine (on garde son premier mot) et les numéros
  internes. Le texte du tempérament en service s'affiche en entier.

### D4. Le tempérament, écrit pour le modèle

- **Options :** le montrer tel quel ; le reformuler ; ne montrer que son titre et sa date.
- **Sources :** [`ecriture.md`](../../standards/ecriture.md) : un texte a un seul auteur ; le code ne dit pas « tu » ;
  le tempérament est écrit par le modèle, à son propre usage ; le dictionnaire : « sa façon d'être, qui évolue seule ».
- **Notre contexte :** le reformuler ferait écrire à un modèle ou au code un texte qui n'est pas celui en service,
  donc faux au sens où le panneau doit être un miroir ; ne montrer que la date n'apprend rien.
- **Recommandation : le montrer tel quel, en citation, sous une phrase du code qui dit ce que c'est (« Écrit pour
  Natsume, lu avant chaque réponse »),** et replier le bloc d'exemples fictifs de la version de départ.

### D5. Restaurer une version depuis l'écran ?

- **Sources :** décision du 11/12 (lecture seule) ; le tempérament « évolue seul, sans validation »
  (dictionnaire) ; la commande de restauration existe déjà.
- **Notre contexte :** la restauration défait une évolution : c'est le seul geste de contrôle que CrOliX ait sur
  cette mémoire. Le retirer de la page ne le retire pas de ses mains.
- **Recommandation : non, pas dans ce chantier.** La page reste lecture seule ; si l'usage montre qu'il veut
  restaurer, c'est une décision et un chantier à part, qui change la décision du 11/12.

### D6. L'ordre des marches d'après

- **Proposition :** marche 2 le portrait, avec ses versions (même forme que le tempérament) ; marche 3 le contexte du
  jour et le récit de la nuit ; ensuite seulement les filtres (dit, déduit), le saut depuis une ligne du Journal et
  le renvoi de l'événement « nouvelle version du tempérament » vers la page au lieu de la ligne de commande.
- **Sources :** point d'étape, section 6 (« un chantier court ») ; nature des textes plus haut : le portrait est écrit
  pour l'œil, le contexte du jour pour le modèle.
- **Recommandation : cet ordre.** Il va du plus lisible au moins lisible, et chaque marche est une page de plus
  sans toucher à la précédente.

## Les tâches

Tests d'abord (`lun:testeur`), vus rouges ; puis le code ; relecture (`lun:reviewer`) après chaque tâche. Les agents
tournent sous Sonnet. **Tous les fichiers, adresses et commandes sont dans le commentaire privé de lun-anima#279** ;
chaque brief ci-dessous dit le comportement. **Rien ne part avant que CrOliX ait validé l'écran et D1 à D5.**

### A. Les tests, avant tout code

- [ ] **A1. Les lectures du service.** (*parallèle avec A2 et B1*) Deux lectures, dans la base de test du service
  (les helpers existants), avec des données inventées : (a) les souvenirs, par pages de trente, du plus récent au plus
  ancien ; chaque page dit s'il en reste et combien il y en a en tout ; une page demandée après la dernière rend une
  liste vide ; une borne illisible est refusée avec un message en clair ; (b) le tempérament : la version en service,
  ses versions d'avant, ce qui les appuie (jour et début de texte de chaque souvenir cité), la version de départ
  quand aucune ligne n'existe. Gardes : provenance et mots cités rendus tels quels ; l'origine ne rend que son premier
  mot ; une valeur secrète **inventée** écrite en clair dans un souvenir, un tempérament et une citation ressort
  masquée ; chaque verbe d'écriture (création, remplacement, modification, suppression) sur ces adresses est refusé ;
  une lecture sans clé d'appareil est refusée comme toutes les autres ; une lecture n'écrit aucune ligne au Journal ni
  aucun événement. **Rouge d'abord** : les lectures n'existent pas.
- [ ] **A2. La page, ses états.** (*parallèle avec A1 et B1*) Avec le faux core du panneau : la ligne de la fiche
  devient un lien et dit son état ; la page rend le tempérament puis les souvenirs ; chaque section prend ses trois
  états seule (une section en échec ne vide pas l'autre) ; « Plus anciens » ajoute sans rien perdre ni répéter, et
  s'éteint à la dernière page ; aucun bouton ni champ de la page n'envoie autre chose qu'une lecture (le faux core
  échoue le test si on lui écrit) ; aucune phrase du code ne dit je, tu, elle, son, sa. La fiche existante garde ses
  autres assertions. Une adresse inconnue sous la fiche revient à la fiche.

### B. Le code, après A

- [ ] **B1. Les données de la preuve.** (*parallèle avec A1 et A2, ne dépend de rien*) Des souvenirs et des versions
  de tempérament **inventés** que le panneau lancé en local peut lire : une quarantaine de souvenirs sur deux mois
  (des dits avec citation et auteur, des déduits, une réaction longue, un texte long de trois lignes, un texte d'une
  ligne, un jour sans souvenir), un tempérament en trois versions dont une restaurée. Rangés avec l'outil de
  données de recette existant, sans toucher à ses données actuelles ni à l'instance. **Aucun texte réel, aucun nom
  réel** : des prénoms et des faits d'invention.
- [ ] **B2. Les lectures du service.** (*après A1 ; parallèle avec B3 si la forme des réponses est figée par A1*) Deux
  routes de lecture dans le groupe protégé par la clé d'appareil, aucune d'écriture ; le masquage des secrets à la
  lecture ; l'origine réduite à son premier mot ; pagination par borne. Rien d'écrit en retour. Pas de version.
- [ ] **B3. La page et la ligne de la fiche.** (*après A2 ; parallèle avec B2 si la forme des réponses est figée*)
  Le lieu et son adresse, la page décrite plus haut avec les composants du kit commun, la ligne de la fiche rendue
  active, l'entrée de la palette de commandes. Le kit n'est pas modifié ici : s'il manque un composant, il se
  crée dans lun-docs puis se synchronise (hors de ce chantier : le dire, ne pas contourner).

### C. La preuve en local

- [ ] **C1. Le navigateur, au bureau puis à 390 px.** (*après B1, B2, B3*) Service et panneau lancés en local sur les
  données de B1 (le panneau du worktree **construit** avant de regarder). Pour chaque critère 2, 3, 7, 8 et 9 : ce
  qui a été regardé, ce qui a été vu, une capture de la page entière à chaque largeur, dans la PR. Contrôler : lien de
  la fiche, saut vers un souvenir cité, pastilles, repli du tempérament, version restaurée, « Plus anciens » jusqu'au
  bout, section en échec (service coupé ou lecture refusée à la main), liste vide (base sans souvenir), défilement
  horizontal nul. Les captures ne montrent que des données inventées.
- [ ] **C2. Les barrières.** (*après B2 et B3*) Tests du service et du panneau, vérification des types du panneau,
  construction du panneau, vérification du plan par `npm run check` dans lun-docs.

### D. La documentation

- [ ] **D1. lun-docs.** (*parallèle, après la validation de CrOliX*) Cocher ce plan ; la ligne de dictionnaire de D2 ;
  la phrase de la spec du 29/10 sur « pas d'écran qui l'affiche » ne se trouve plus (relevé : aucune occurrence
  dans lun-docs, donc rien à corriger ici ; la formule vit dans l'issue privée) ; une ligne de
  « la suite » à la fusion : la mémoire visible passe de « 0 sur 5 » à « 2 sur 5 » (le compte du point d'étape).

## Hors du chantier

- Le portrait, le contexte du jour, le récit de la nuit (marches 2 et 3, D6), les filtres, la recherche, le saut depuis
  le Journal, le renvoi de l'événement du tempérament.
- Toute écriture, correction, suppression ou validation d'un souvenir ; la restauration d'une version depuis l'écran
  (D5) ; la purge des secrets à l'écran.
- La recherche par le sens, le rappel (il se fait par les mots), la façon dont les mémoires nourrissent le modèle.
- Tout changement de ce qui s'écrit, de qui l'écrit, ou de quand : le contenu des mémoires ne bouge pas.
- La version, le déploiement, le NAS, la lecture de l'instance réelle.
- Un son, un visage, une voix pour la mémoire.

## Limites

- **Ce que ce chantier ne prouve pas :** que la page plaît sur de **vrais** souvenirs (volume, longueur, ton), ni
  qu'elle se lit bien à la 300e entrée. Cette preuve se joue chez CrOliX, une fois la version partie, et fera peut-être
  revenir les filtres.
- **Le masquage couvre une liste fermée.** Il ne dit rien d'une adresse, d'une santé, d'une opinion : ces textes sont
  affichés tels qu'ils sont gardés. La page est aussi privée que le panneau, pas plus.
- **« Validé »** : valeur de provenance dont l'écriture n'a pas été retrouvée dans le code ; la page l'affiche si elle
  existe, sans plus.
- **Non vérifié :** le contenu et la taille de l'instance ; l'accès à la fiche depuis les écrans du téléphone autres
  que le Bureau ; les jours limites (une nuit qui change le jour à 05:00) sur l'affichage des dates ; les noms exacts
  des scripts de vérification du core.
