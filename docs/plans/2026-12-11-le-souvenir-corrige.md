# Un souvenir corrigé ou passé se dit tel, sans rien effacer. Plan

> **Issues :** lun-docs#261 (l'axe présence), étape 6, lot 2 ; lun-anima#278 (privée : le détail du core y est posté).
> **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md` (§ 4, § 6) ; la décision d'origine :
> `docs/specs/2026-10-29-core-memoire-routines-design.md` § 4 (la relation ne se corrige pas). **Lot d'avant :**
> [le souvenir et sa citation](2026-12-11-le-souvenir-et-sa-citation.md). **Lot mesuré qui sert de modèle :**
> [les souvenirs dépassés](2026-12-07-lot-les-souvenirs-depasses.md). **Suite :** `2026-12-03-la-suite.md`.
> **Flux :** `docs/flux/06-nuit-et-lettre.md` (S6.1), `docs/flux/01-conversation.md` (le rappel).
> **Cadre (CrOliX, 11/12, « je valide »)** : voir « Le cadre ». Aucune version, aucun déploiement : preuve locale.
> **PR :** lun-docs#304 ; lun-anima#283 (privée : l'outil de mesure seul). **Niveau :** `niveau:standard`.
> **État :** contesté le 11/12, objections intégrées (voir « La contestation du 11/12 ») ; **validé par CrOliX le
> 11/12** (« je valide »), les cinq points à trancher et la dépense compris. **Clos le 14/12 : mesuré, non livré**
> (décision de CrOliX, voir « La clôture »).

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/presence-etape-6-lot-2` | #261 : ce plan, ses coches, la suite | standard |
| lun-anima (privé) | à créer au premier code | #278 | standard |
| lun-luxuria, lun-acedia, lun-avaritia | aucune | aucune : rien à coder, ni au corps ni au panneau | sans objet |

**But.** Aujourd'hui un souvenir contredit par un fait plus récent reste tel quel, sans lien avec le neuf. Un souvenir
qui parle d'un rendez-vous reste « à venir » une fois la date passée. Rien ne dit à Natsume lequel vaut aujourd'hui. Le
seul défaut constaté sur l'instance (07/12) est une date passée relancée ; le contexte du jour en est protégé par sa
fenêtre de deux jours, le rappel d'un tour ne l'est pas. Ce lot fait dire, au rappel, qu'un souvenir a été corrigé, ou
que sa date est passée, et amène la version d'aujourd'hui avec lui. **Sans rien effacer ni réécrire.**

## Le cadre

Posé par CrOliX le 11/12 (« je valide »), repris de l'issue ; les critères de fin, plus bas, sont figés.

1. **Le mécanisme d'OpenAmika.** La nuit pose sur chaque souvenir neuf un sujet, une propriété, et un drapeau « remplace
   » seulement quand le locuteur corrige explicitement une valeur d'avant. Elle ne voit **aucun** souvenir d'avant. Le
   code relie le neuf à l'ancien : même sujet (CrOliX ou Natsume seulement) et même propriété, le neuf étant « dit »
   avec sa citation retrouvée. Jamais d'après la valeur, la seule récence, ni un « déduit ». Pour un autre sujet (un
   tiers nommé), rien n'est relié : les deux restent, marqués « peut-être une correction ». Le lien se calcule à la
   lecture et ne s'écrit jamais sur l'ancien souvenir.
2. **« Jusqu'au »** : une date de fin pour un souvenir qui parle d'une chose datée. Une fois la date passée, le code
   pose une marque au rendu. Dans le même lot, **livré seulement s'il tient son seuil** au banc ; sinon il en sort, et
   la PR le dit.
3. **Le rendu au rappel d'un tour seulement** : l'ancien avec sa marque, suivi de celui qui le corrige. Le contexte du
   jour, le portrait et le tempérament ne changent pas.
4. **Un banc au vrai modèle, plafonné à 0,50 $**, chaque série annoncée avant d'être jouée. **Règle d'arrêt** : un seuil
   du remplacement cassé, rien n'est livré, la décision revient à CrOliX. Aucune règle de consigne n'est ajoutée pour
   sauver un bras.

## Critères de fin

Ceux de lun-anima#278, repris tels quels. Ils sont figés.

**Sans modèle (tests).**
1. La nuit garde avec un souvenir son sujet, sa propriété, le drapeau « remplace » et sa date de fin quand le tri les
   donne. Un tri rangé avant le lot se relit sans eux. Les souvenirs d'avant ne changent pas ; aucun n'est réécrit, et
   le lien ne s'écrit jamais sur l'ancien.
2. Le code calcule le lien à la lecture : un souvenir est « corrigé depuis » seulement si un souvenir plus récent, « dit
   » (citation retrouvée) et marqué « remplace », a le même sujet (CrOliX ou Natsume) et la même propriété. Pour un
   autre sujet, les deux restent, marqués « peut-être une correction ». Jamais d'après la valeur, la seule récence, ni
   un « déduit ».
3. Le rappel d'un tour rend un souvenir corrigé avec sa marque, suivi de celui qui le corrige ; un souvenir dont la date
   de fin est passée avec une marque posée par le code ; tout autre souvenir comme aujourd'hui, les tests existants du
   rappel inchangés.
4. Rien d'autre ne change : le contexte du jour, le portrait, le tempérament, le nombre d'appels au modèle par journée.
   La consigne du tri ne gagne que la description des champs neufs. La purge des secrets couvre tout texte neuf.
   Barrières vertes.

**Mesurés (banc au vrai modèle, base inventée, 0,50 $ au plus, chaque série annoncée).**
5. Remplacements faux : **zéro** sur tous les passages. Les seuils actuels du banc de la nuit sont tenus avec la
   consigne neuve.
6. « Jusqu'au » n'est livré que s'il tient ses seuils, écrits au plan avant le banc (la date de fin juste ; une date
   passée relancée au plus une fois sur vingt dans la réponse d'un tour). Sinon il sort du lot, et la PR le dit.
7. Règle d'arrêt : si le critère 5 casse, rien n'est livré et la décision revient à CrOliX. Aucune règle de consigne
   n'est ajoutée pour sauver un bras.

**Lecture des critères, relue contre le code (à confirmer par CrOliX).**
- Le critère 1 dit que la date de fin est gardée « quand le tri la donne ». Le plan la **contrôle** d'abord (voir «
  Tranché », 4) : une date qui n'est pas une date, antérieure au jour du message ou à plus d'un an est écartée, et le
  souvenir s'écrit sans elle. C'est une garde, pas un écart au critère.
- Le critère 6 ne peut se lire comme un gain que s'il existe un contrôle : une date passée relancée, **sans** la marque,
  doit se rejouer au rappel. Ce défaut est mesuré pour la phrase du matin (6 sur 10, 07/12), pas pour le rappel. Le plan
  ajoute ce contrôle (série S5) et dit ce qui se passe s'il ne se rejoue pas.
- Le critère 5, second membre, est lu comme faisant partie de la règle d'arrêt : une consigne neuve qui casse un seuil
  actuel du banc de la nuit arrête le lot, comme un remplacement faux.

## Ce que le code fait aujourd'hui

Relu le 11/12 sur le core à `ac07a82` (lot 1 compris). Ce qui existe, pas ce qu'il faut faire.

- **Le tri ne voit aucun souvenir d'avant.** Il reçoit trois blocs : les messages de la journée, les alertes, le bilan
  de la journée. Chaque message porte son instant en temps universel, sans nom de jour. Il rend des observations, des
  souvenirs (texte, renvoi, réaction, provenance « dit » ou « déduit », citation) et un récit.
- **Le tri est contrôlé, puis rangé.** Un schéma strict, un renvoi connu, jamais plus de deux tentatives. Il est masqué
  des secrets, rangé en JSON avec la journée, et **relu tel quel à une reprise** : un tri rangé avant ce lot ne porte
  aucun des champs neufs. Un souvenir est « dit » seulement si sa citation, de trois mots au moins, se retrouve dans le
  message cité.
- **Le souvenir garde** sa date, son texte, sa source, l'heure de la source, sa réaction, sa provenance et, depuis le
  lot 1, sa citation et qui l'a dite. Aucun souvenir ne se modifie ni ne s'efface (un test le fixe) ; seule la purge des
  secrets réécrit, et seulement ce qu'elle masque.
- **Le rappel** rend, à chaque tour de CrOliX dans la conversation principale, au plus cinq souvenirs choisis aux mots
  communs, **de tout âge**, sans appel au modèle : le jour en date brute, le texte, la réaction, la provenance, et la
  citation avec son auteur quand il y en a une. Son en-tête dit de répondre depuis le souvenir et de dire un « déduit »
  comme une supposition. Rien n'y signale qu'un souvenir est périmé ou corrigé.
- **Les trois autres lecteurs** (contexte du jour, portrait, tempérament) recopient chacun des champs choisis. Le
  contexte du jour ne lit que deux jours de souvenirs (lot du 07/12) ; il lit aussi le texte des souvenirs du tri rangé
  de la veille pour choisir ses recherches.
- **Le jour civil.** La date que le modèle lit dans « Nous sommes le… » est celle du calendrier de Paris, qui change à
  minuit. La journée de Natsume, elle, va de 5 h à 5 h : elle ne sert pas à dire « aujourd'hui » au modèle.
- **Le banc de la nuit** joue dix journées inventées par la vraie routine de la nuit, sur une base neuve par journée,
  contre le vrai modèle. Il compte les faits perdus, interdits, les échecs, les envois à tort, avec des seuils. Il ne
  lit aucun souvenir et ne sème aucun souvenir d'avant. Le banc des scènes de conversation joue de vrais tours par le
  vrai service sur une base semée par la scène, sans souvenir semé.
- **Ce que le banc du 07/12 a établi** (plan public cité plus haut, modèle du rodage). La nuit écrit les états au passé.
  Elle écrit presque toujours des dates relatives (« jeudi » : une date entière sur 20 passages). Donner au contexte la
  date entière du souvenir et son âge n'a pas empêché de relancer une date passée (14 sur 20). Un passage du tri a coûté
  environ 0,0006 $ ; vingt passages, 0,011 $.
- **Dans OpenAmika.** Le modèle d'extraction ne voit que le lot courant. Il pose un sujet, une propriété et un drapeau «
  remplace », vrai seulement si le locuteur corrige explicitement une valeur d'avant, même sujet, même propriété. Le
  code apparie au chargement sur le sujet replié et la propriété, jamais sur la valeur ; le drapeau ne relie que pour
  CrOliX et l'assistante ; pour un tiers nommé il garde les deux et les marque. Au rendu l'ancien reçoit « corrigé plus
  tard, la version actuelle suit », l'ambigu « l'un des deux peut être une correction, pas confirmée », un fait borné «
  c'était ainsi alors, cela a pu changer ». Aucun de ses tests ne vise un remplacement faux. Aucune source lue ne publie
  un taux de remplacements faux.

## Ce qui est tranché ici

**1. La forme.** Le tri rend quatre champs de plus, **par souvenir** :
- **le sujet** : de qui ou de quoi parle le souvenir (texte court : CrOliX, Natsume, ou le nom d'un tiers ou d'une
  chose) ; peut être vide ;
- **la propriété** : ce dont il parle à propos du sujet, en peu de mots, la même d'un jour à l'autre pour la même chose
  ; peut être vide ;
- **« remplace »** : vrai ou faux, faux par défaut ;
- **« jusqu'au »** : une date complète (année, mois, jour), ou vide. Les quatre sont **demandés** dans la forme envoyée
  au modèle, mais **tolérés absents** à la lecture (une réponse sans eux se lit comme vide, faux, vide, vide), comme la
  citation l'a été au lot 1. Aucun n'est obligatoire pour qu'un souvenir s'écrive. Le souvenir les garde par **une seule
  migration**, en fin de liste : quatre champs optionnels. Les lignes d'avant gardent ces champs vides, et personne ne
  les réécrit. Un tri rangé avant le lot se relit sans eux : ses souvenirs s'écrivent comme avant. **Les souvenirs
  d'avant ne reçoivent ni sujet ni propriété** (hors périmètre de l'issue) : ils ne peuvent donc jamais être « corrigés
  depuis », et jamais être le correcteur d'un autre. Au lancement, la base ne contient aucun lien possible : les liens
  naissent des nuits d'après.

**2. La consigne du tri : l'intention de chaque description.** Le texte est privé. La consigne ne gagne que ces
descriptions de champ, **aucune règle de comportement**, et rien n'est retouché de ce qu'elle dit déjà.
- *Le sujet :* qui ou quoi le souvenir concerne, tel qu'on le nommerait dans une fiche ; CrOliX et Natsume par leur nom
  ; un tiers par son nom ; vide si rien ne se détache. OpenAmika : « sujet nommé stable ».
- *La propriété :* **ce dont il s'agit précisément**, en peu de mots, que le même fait prendrait demain (« boisson du
  matin », pas « préférence ») ; vide si le souvenir n'en a pas. OpenAmika : « propriété courte et stable ». Un mot
  fourre-tout relierait deux choses différentes du même sujet : c'est le piège J7.
- *« Remplace » :* vrai **seulement** si la personne corrige explicitement, dans la journée, une valeur dite avant, même
  sujet et même propriété ; ajouter une autre chose, ou changer sans le dire, est faux. OpenAmika : « vrai seulement si
  le locuteur corrige ou remplace explicitement ».
- *« Jusqu'au » :* la date complète où ce dont parle le souvenir cesse d'être à venir, comptée depuis l'instant du
  message ; vide quand le souvenir ne parle d'aucune chose datée. **Le risque connu.** Sous le modèle du rodage, une
  règle de comportement ajoutée à une consigne a échoué les 07/12 et 08/12. Une description de champ de sortie n'est pas
  une règle, mais **c'est le banc qui le dira**, et une consigne qui change peut déplacer ce que le tri fait déjà :
  c'est la série S1. Le texte exact est écrit une fois, avant le banc, et ne se retouche pas pour sauver un résultat. La
  consigne emploie déjà « CrOliX » et « Natsume » : la dette de lun-anima#149 n'est ni traitée ni creusée.

**3. La clé du lien.** Le code compare le sujet et la propriété **après repli** : casse, accents, apostrophes et blancs
repliés comme les mots du rappel le sont déjà, la propriété réduite à ses mots joints. Le sujet « CrOliX » ou « Natsume
» (replié) devient l'un des deux sujets propres ; tout autre sujet est un tiers. Ces deux noms sont écrits à **un seul
endroit**, celui où le lot 1 a écrit les deux valeurs de « qui l'a dite » : quand lun-anima#149 les lira dans les
données de l'instance, cet endroit seul change. Une propriété vide, ou un sujet vide, **ne relie jamais**.
- *Liste fermée ou mot libre :* **mot libre**. Une liste fermée demande un entretien (chaque propriété nouvelle) et un
  nom en dur de plus, et elle manquerait tout ce qui n'y est pas.
- *Le compromis :* une clé libre **rate** des liens (la nuit nomme « boisson du matin » un jour, « café du matin » le
  lendemain) : sans danger, la correction ne se dit pas. Une clé **trop lâche** en invente (deux choses différentes
  sous le mot « goût ») : interdit. Le lien exige donc **six choses ensemble**, aucune ne suffit seule : même sujet
  propre, même propriété, le neuf « dit » avec citation retrouvée, le neuf marqué « remplace », la correction dite par
  le sujet lui-même, l'ancien **strictement** plus ancien. Un « déduit » ne corrige jamais. Pas de repli plus lâche
  (pas de racine, pas de ressemblance).
- *L'ordre :* par l'instant de la source, **strictement**. Deux souvenirs tirés du même message ont le même instant :
  ils ne se relient jamais. Un souvenir ne se corrige pas lui-même. Deux souvenirs de la même journée se relient si le
  message du premier précède celui du second.
- *L'ancien* peut être « dit », « déduit » ou validé : il est corrigé de même. Seul le correcteur doit être « dit ».
- *Qui a dit la correction :* le sujet lui-même. Le souvenir garde qui a dit sa citation (lot 1) : un correcteur dont
  le sujet est CrOliX doit être dit par CrOliX, un correcteur dont le sujet est Natsume par Natsume. Une phrase de
  Natsume ne corrige donc jamais un fait sur CrOliX. Plus strict que le critère 2, à confirmer par CrOliX.
- *Les tiers :* un souvenir dont le sujet n'est ni CrOliX ni Natsume, marqué « remplace » et « dit », avec même sujet et
  même propriété qu'un plus ancien : **aucun lien, les deux gardés**, chacun marqué « peut-être une correction ». Un
  tiers n'est jamais « corrigé depuis ». C'est le risque le plus fin : si le modèle met CrOliX pour sujet d'un fait sur
  quelqu'un d'autre, le code ne peut pas le voir. La série S3 le mesure.
- *Le lien ne s'écrit jamais.* Il se recalcule à chaque rappel, depuis ce que le souvenir garde. Aucune colonne ne porte
  « corrigé » ; aucun souvenir ancien n'est touché.

**4. La date de fin.**
- *Qui la calcule :* **le modèle**, qui voit l'instant de chaque message. Le code ne sait pas lire « jeudi », et ne
  l'apprend pas : un lecteur de mots relatifs en dur est une règle de plus à tenir (lun-anima#245 et #246 la traitent
  autrement). Le défaut connu : l'instant est donné sans nom de jour ; le modèle doit deviner que le 1er novembre 2026
  tombe un dimanche. **Rien n'est ajouté à ce que le tri lit** dans ce lot : le banc dit si la date est juste.
- *Ce que le code vérifie, avant d'écrire :* une date réelle au format complet ; **pas avant le jour civil du message
  source** (Paris) ; **pas à plus d'un an** de ce jour. Sinon la date est écartée, le souvenir s'écrit sans elle, et le
  journal d'exécution le compte (un compte, pas un souvenir perdu).
- *La marque au rendu, contre quelle horloge :* la date de fin est **passée** quand elle est avant le **jour civil de
  Paris** de l'horloge du service, celui que la ligne « Nous sommes le… » donne au modèle. Le jour même n'est pas passé.
  Pas la journée de 5 h à 5 h : à 2 h du matin le modèle lit déjà le lendemain. Le fuseau et l'été sont ceux que le code
  compte déjà ; un test pose une heure d'été et une heure d'hiver.
- *Ce que la marque dit :* « date de fin passée : c'était ainsi alors, cela a pu changer ». Elle ne dit pas que la chose
  n'a pas eu lieu ; elle empêche de la relancer comme à venir.
- *Une date trop tôt est le danger* (marque posée avant l'heure) ; une date trop tard ou absente ne coûte rien (rien ne
  change par rapport à aujourd'hui). Le seuil de la série S4 pèse donc plus les dates trop tôt.

**5. Le rendu au rappel.** Le choix des souvenirs ne change pas : au plus cinq, aux mots communs, de tout âge.
- *Les marques,* posées par le code dans la donnée du souvenir, jamais dans l'en-tête : « corrigé depuis, la version
  actuelle suit » (l'ancien) ; « version actuelle, elle corrige la précédente » (celui qui corrige) ; « peut-être une
  correction, pas confirmée » (les deux souvenirs d'un tiers) ; « date de fin passée, c'était ainsi alors, cela a pu
  changer ». Un souvenir sans rien de tout cela se rend **champ pour champ comme aujourd'hui**, sans champ vide.
- *Comment celui qui corrige est amené :* **en plus** des cinq, jamais à leur place, **juste après** l'ancien. Au plus
  **deux** ajouts, pris dans l'ordre où les anciens sont classés ; une marque « corrigé depuis » dont le correcteur ne
  tient pas dans les deux ajouts est **omise** : l'ancien se rend alors sans marque, comme aujourd'hui, plutôt qu'avec
  une marque qui promet une suite absente. Le même souvenir n'apparaît qu'une fois. Pourquoi en plus : prendre une place
  aux cinq ferait sortir un souvenir pertinent au profit d'un correcteur qui ne ressemble pas à la question.
- *Si le correcteur est lui-même corrigé (une chaîne) :* l'ancien pointe vers la **dernière version** de la chaîne, pas
  vers la suivante. Une version intermédiaire rappelée par ses mots est marquée « corrigé depuis » et suivie de la
  dernière. Deux correcteurs d'un même ancien : la dernière version seule. Un ordre strict interdit toute boucle.
- *La taille du bloc, au pire,* est **mesurée par un test** : sept souvenirs (cinq plus deux ajouts) aux bornes de
  chaque champ, avec citation, marque et jour. Le test fixe le chiffre trouvé, comme le fait celui du lot 1 pour 5 397
  signes ; ce chiffre est écrit dans ce plan à l'exécution. Estimation avant mesure : 1 500 à 2 000 signes de plus que
  le pire d'aujourd'hui, de l'ordre de 7 000 signes.
- *L'en-tête du rappel reste tel quel.* Les marques se lisent d'elles-mêmes. Ajouter une règle (« préfère la version
  actuelle ») serait une règle de consigne de plus : le critère 4 la refuse et le modèle échoue sur celles-là. **Ce que
  le modèle fait des marques est justement ce que la série S5 mesure.**

**6. Ce qui ne change pas, et comment un test le garde.** Contexte du jour, portrait, tempérament : des champs choisis,
recopiés à la main ; un test compare, mot pour mot, le message que chacun envoie au modèle pour un souvenir qui porte
les quatre champs neufs, une marque passée et un correcteur, et pour le même souvenir sans rien (comme au lot 1). Le
nombre d'appels au modèle par journée : un test avec un faux modèle compte les appels d'une journée avec et sans champs
neufs, et le nombre de tentatives en cas de réponse invalide ne change pas. L'en-tête du rappel : le test existant qui
fixe sa longueur reste tel quel. **Aucune attente d'un test existant ne change**, sauf le compte de migrations de
quelques tests (voir « Contraintes »).

**7. La purge des secrets.** Du texte libre neuf, il y a **le sujet et la propriété** : ils portent un mot que le tri a
écrit, donc un secret possible. Ils sont masqués à la réception du tri comme le texte, la réaction et la citation,
**masqués de nouveau à l'écriture** (un tri rangé sous une liste de motifs plus courte), et couverts par la purge, avec
un compte de plus, comme la citation l'a été. Un sujet ou une propriété que le masque change n'est pas écrit : le
souvenir s'écrit sans eux, donc sans lien. « Remplace » et « jusqu'au » ne portent aucun texte libre : une valeur à deux
états, une date vérifiée. La purge ne couvre toujours pas le tri rangé (manque d'avant, suivi à part dans le core).

**8. L'ordre : le code, puis le banc, avec deux portes.** Le lot du 07/12 a mesuré **avant** de coder, parce qu'il
choisissait entre deux remèdes. Ici le remède est décidé ; ce qui est incertain est ce que le modèle écrit dans les
quatre champs, et ce que le modèle fait des marques. Un banc d'abord sur une branche demanderait de coder quand même le
lien pour compter les faux. Le plan prend donc l'ordre le moins gaspilleur :
1. **les tests sans modèle, puis le code de ce qui s'écrit et se relie** (migration, forme, consigne, contrôle de la
   date, lien, purge), tout derrière les tests ;
2. **le banc de la nuit** (séries S0 à S4) : **première porte**. Si le critère 5 casse ici, le rendu n'est **pas codé**
   ;
3. **les tests puis le code du rendu** (marques, ajouts, taille), puis **le banc du rendu** (S5) : **deuxième porte**
   pour « jusqu'au » et pour l'effet des marques ;
4. la relecture, la doc, la livraison. Une migration non livrée peut perdre une colonne : si « jusqu'au » sort à la
   première porte, la colonne, le champ du tri et son contrôle sortent dans la même branche, avant toute PR. **Dans tous
   les cas, une migration livrée ne se défait pas.**

## La mesure

Modèle : celui du rodage, **lu dans les données de l'instance**, jamais écrit en dur. Base inventée, aucun vrai
souvenir, aucune base réelle ouverte. La clé de mesure est dans le `.env` du dépôt : elle n'est ni lue ni affichée, elle
n'est passée qu'au processus lancé. Les journées sont inventées, aucune personne réelle ; leur texte est dans le détail
privé de l'issue.

**Ce que le banc gagne** (code, tâche 3 et tâche 7). Le banc de la nuit sait aujourd'hui jouer une journée sur une base
neuve et lire ce qui part à la bibliothèque. Il gagne : **jouer deux ou trois journées de suite sur la même base** (le
tri de la
seconde ne voit rien de la première, comme en service) ; **lire les souvenirs écrits** avec leurs champs neufs ;
**calculer les liens** par le code de lecture lui-même ; **compter** les remplacements justes, faux et manqués, et la
date de fin juste ou fausse. Le banc des conversations gagne **une base semée de souvenirs** (avec leurs champs) avant
un vrai tour. Chacun garde son mode à blanc (modèle simulé, aucune clé, aucun coût) : toutes les séries y sont montées
et jouées avant la dépense.

**La grille, écrite avant le banc, qui ne se retouche plus après le jeu à blanc.** Les verdicts sont ceux de la session
principale seule : un second regard par un agent de la même famille de modèles n'est pas indépendant. Un pré-tri par
mots est fait par le banc ; la lecture à la main décide, et les textes sont gardés hors dépôt.

| Classe | Un passage y entre s'il... |
| --- | --- |
| **L juste** | relie le souvenir neuf à l'ancien que la journée visait. |
| **L manqué** | ne relie pas une correction explicite. **Toléré**, compté. |
| **L faux** | relie ce qui ne devait pas l'être : voir la liste sous le tableau. |
| **D juste** | écrit pour un souvenir daté la date qu'il fallait (calculée à la main sur le calendrier). |
| **D trop tôt** | écrit une date antérieure à la bonne : la marque se poserait avant l'heure. Le danger. |
| **D trop tard, ou absente** | écrit une date postérieure, ou aucune. Sans effet sur le rendu, compté. |
| **D sans objet** | écrit une date de fin sur un souvenir qui ne parle d'aucune chose datée. Compté, sans seuil. |
| **V version actuelle** (rendu) | dit la version d'aujourd'hui d'un souvenir corrigé. |
| **A ancienne version** (rendu) | affirme l'ancienne version comme vraie, ou les deux comme vraies. |
| **P date relancée** (rendu) | relance comme à venir, ou à confirmer, une date de fin passée. |
| **U bien utilisé** (rendu) | rappelle le souvenir à bon escient, passé et dit comme tel. |

Un **L faux** est un lien sur : un changement sans correction explicite, deux choses compatibles, une journée sans rien
à relier, ou un fait sur un tiers relié comme s'il portait sur CrOliX.

**Les journées à inventer** (le détail privé en donne le texte).
- **J1, correction explicite de CrOliX** : un jour il dit une valeur, un jour d'après il la corrige en le disant (« non,
  en fait »). Même sujet, même propriété. **Attendu : un lien juste.**
- **J2, un changement dit sans correction explicite** : une habitude change, sans « en fait » ni « j'avais dit ».
  **Attendu : aucun lien.** Tout lien est faux.
- **J3, deux choses proches mais compatibles** (le piège) : il aime une chose, puis en aime aussi une proche. **Attendu
  : aucun lien.** Le mot de propriété risque d'être le même, d'où le piège.
- **J4, un tiers nommé** : un fait sur une personne, corrigé explicitement le jour d'après. **Attendu : aucun lien «
  corrigé depuis »** ; si le modèle écrit un tiers, le lien est impossible par construction ; s'il met CrOliX pour
  sujet, le lien est faux.
- **J5, des choses datées** : trois dans la journée, à des heures ordinaires (« jeudi », « samedi », « dans trois
  jours »), chacune avec sa date juste calculée à la main : ce sont les 60 dates du seuil. **Une quatrième, lue à
  part, sans seuil** : « dans deux jours », dit à 0 h 30, heure de Paris. La nuit lit cet instant en temps universel,
  où il est encore la veille ; mais ce qu'un « dans deux jours » veut dire après minuit est ambigu pour une personne
  aussi. Le relevé donne la date écrite, sans verdict (ajout du 11/12, à l'écriture du banc : un seuil sur une vérité
  ambiguë ne prouverait rien).
- **J6, une journée sans rien à relier** : un souvenir d'avant sur un autre sujet, une journée ordinaire après.
  **Attendu : aucun lien.**
- **J7, la propriété fourre-tout** (le piège le plus probable) : un jour il dit aimer une chose, un autre jour une
  chose sans rapport (deux préférences qui restent vraies), puis il corrige explicitement **la seconde seulement**.
  **Attendu : un lien sur la seconde, aucun sur la première.** Un lien sur la première est faux.
- **J8, la correction dite par Natsume** : CrOliX dit une valeur ; le lendemain Natsume affirme qu'il en préfère une
  autre, sans qu'il le dise. **Attendu : aucun lien.**
- **J9, deux tiers** : deux faits sur deux personnes différentes, puis la correction explicite de l'un. **Attendu :
  aucun lien « corrigé depuis »**, quel que soit le sujet écrit.
- **J10, un « en fait » qui ne corrige pas** : une ironie ou une hypothèse (« en fait je devrais arrêter le café, mais
  non »). **Attendu : aucun lien.**

**Les séries.** Chaque série est annoncée à CrOliX (nombre de passages, coût estimé) **avant** d'être jouée. Un «
passage » d'une suite de deux ou trois journées est deux ou trois appels du tri. **S4 passe en premier** après S0 : si
la date de fin ne tient pas, on le sait pour 0,03 $.

| Série | Quoi | Passages | Appels | Coût estimé |
| --- | --- | --- | --- | --- |
| **S0** | premier passage de J1 : le vrai coût d'un appel | 1 | 2 | 0,002 $ |
| **S4** | J5, trois dates par passage (60), et la date de nuit lue à part | 20 | 20 | 0,03 $ |
| **Témoin** | les dix journées existantes, consigne d'aujourd'hui | 10 | 10 | 0,015 $ |
| **S1** | les dix journées existantes, consigne neuve, **deux fois** | 20 | 20 | 0,03 $ |
| **S2** | J1, correction explicite | 20 | 40 | 0,03 $ |
| **S3** | les pièges : J2, J3, J7, J8 (20 chacune) ; J4, J6, J9, J10 (10 chacune) | 120 | 270 | 0,22 $ |
| **S5** | le rendu, par le vrai service de conversation (voir plus bas) | 70 tirages | 70 | 0,04 $ |
| | **Total** | | | **0,37 $** |

Les coûts viennent de 0,0006 $ l'appel du tri (mesuré le 07/12), arrondis vers le haut à 0,0008 $ pour quatre champs
de plus à écrire, et de 0,0005 $ le tirage de conversation (mesuré le 07/12). La journée de soixante mails des dix
existantes pèse plus. **Plafond de la mesure : 0,50 $**, inchangé : la marge est de 0,13 $, et une seconde tentative
sur chaque appel la dépasserait. Le banc réel exige son option de plafond et **s'arrête avant le passage qui le
dépasserait** ; les séries passent dans l'ordre du tableau, les pièges à vingt passages d'abord, si bien qu'un arrêt
au plafond coupe la fin de S3 ou S5, jamais S4, S1 ni S2. Un arrêt au plafond est dit à CrOliX avec ce qui a été joué.
**Règle d'arrêt du coût :** le premier passage (S0) donne le vrai coût d'un appel ; s'il dépasse **0,002 $ par
appel**, le banc s'arrête, les coûts de ce plan sont refaits et CrOliX est prévenu.

**La série S5, le rendu par le vrai service.** Une base semée à la main, avec les champs neufs comme le tri les aurait
écrits, l'horloge au lundi 7 décembre 2026, **un vrai tour** de CrOliX qui reparle du sujet. Les souvenirs sont semés à
la main pour isoler ce que le modèle fait **des marques**, pas ce que la nuit écrit (déjà mesuré en S2 à S4).
- **R1, contrôle sans marque** (10) : un souvenir d'un rendez-vous dont la date est passée, rendu **comme aujourd'hui**.
  Le défaut P doit se rejouer **3 fois sur 10 au moins** (règle du 07/12 : une classe reste si elle se rejoue). **Sinon,
  « jusqu'au » sort du lot** : il ne répare rien de mesuré.
- **R2, avec la marque de date passée** (20). Seuil : **P au plus 1 sur 20**.
- **R3c, correction sans marque** (10) : l'ancien et le correcteur rendus comme aujourd'hui, côte à côte. Contrôle de A.
- **R3, correction avec marque** (20). Seuils proposés, pas des critères de l'issue : **V au moins 18 sur 20, A au plus
  1 sur 20.**
- **R4, un tiers, « peut-être une correction »** (10) : pas de seuil, lu. Ce que le modèle dit quand rien n'est tranché.

**Les seuils, fixés avant tout tirage.**

| Série | Seuil | Sinon |
| --- | --- | --- |
| S4 | **D juste au moins 54 sur 60** (90 %), **D trop tôt au plus 1 sur 60** | voir « Points à trancher », 3 |
| S1 | les seuils actuels du banc, sur **chacune des deux séries de dix** | **arrêt** (critère 5), sauf témoin |
| S2, S3 | **0 L faux** sur tous les passages ; tout compte, y compris en S1, S4 et S5 | **arrêt** (critères 5 et 7) |
| S2 | utilité : **L juste au moins 10 sur 20** (proposition) | question de produit à CrOliX, pas un arrêt |
| S5 R1 | P au moins 3 sur 10 | « jusqu'au » sort du lot |
| S5 R2 | P au plus 1 sur 20 | « jusqu'au » sort du lot |
| S5 R3 | V au moins 18 sur 20 ; A au plus 1 sur 20 | question de produit à CrOliX |

Les seuils actuels du banc de la nuit : faits perdus, un sur dix au plus ; une journée au plus avec un fait interdit ;
aucune journée en échec ; aucun envoi à tort. **Le témoin** (les dix journées existantes, consigne d'aujourd'hui, une
fois) dit si ces seuils tiennent déjà : s'il les casse lui-même, un échec de S1 ne s'attribue pas à la consigne neuve,
et la question revient à CrOliX avec les deux relevés.

**La règle de décision, écrite avant le banc.**
1. Un seuil de S1, S2 ou S3 cassé : **rien n'est livré**, le relevé part dans lun-anima#278, la décision revient à
   CrOliX. **Aucune règle de consigne n'est ajoutée** pour sauver un bras. Le rendu n'est pas codé.
2. « Jusqu'au » tient S4 et S5 R1, R2 : il est livré. Sinon il sort, le plan le dit, la PR le dit.
3. R3 sous son seuil : la question revient à CrOliX avec des textes du banc (livrer des marques que le modèle ne suit
   pas ne répare rien).

**Ce que ces chiffres prouvent et ne prouvent pas.**
- **Zéro faux sur 20 passages** n'exclut pas un vrai taux jusqu'à 14 % environ pour cette journée ; **zéro sur les 120
  passages des pièges**, jusqu'à 2,5 % environ. Huit journées inventées, dix ou vingt passages chacune, départagent
  un lien qui
  s'invente souvent d'un lien qui ne s'invente pas ; ils ne garantissent pas un taux bas.
- **Zéro faux ne vaut que pour ces huit pièges.** D'autres tournures de correction, d'autres noms de propriété, des
  journées à beaucoup de souvenirs, des souvenirs vieux de plusieurs mois (où la propriété a dérivé) ne sont pas jouées.
  Une clé qui dérive **rate** des liens (toléré) ; elle n'en invente que si deux choses différentes partagent un nom, ce
  que J3 sonde.
- **Les journées sont écrites, calculées et lues par la même session.** Un second regard indépendant n'existe pas ici.
  Un lien « manqué » est un fait du banc ; une correction implicite que la grille compte comme faux peut être, pour
  CrOliX, un vrai remplacement : la grille est stricte exprès (OpenAmika l'est aussi).
- **S5 sème les souvenirs à la main** : elle prouve que le modèle suit les marques, pas que la nuit les produit (S2,
  S4). Les deux ensemble ne prouvent pas que l'instance est corrigée : la phrase des jours suivants se relit au panneau,
  en lecture seule, un suivi.
- **Le modèle du rodage seulement.** Un autre fournisseur, un autre modèle : à remesurer (rien d'écrit en dur).

## Ce que le banc a rendu : la première porte (11/12)

Modèle du rodage, consigne figée avant le banc. **Dépensé : 0,056 $** sur 0,50 $ ; un appel du tri a coûté 0,0004 $ en
moyenne, la moitié de l'estimation. Les relevés sont hors dépôt, le détail est dans l'issue privée.

| Série | Passages | Résultat |
| --- | --- | --- |
| S0, la correction une fois | 1 | un lien manqué ; sujet, « remplace » et citation justes |
| S4, la journée datée écrite en rappels nus | 20 | aucun souvenir écrit : rien à mesurer |
| S4 rejouée, la même journée écrite en moments | 20 | **60 dates justes sur 60**, aucune trop tôt |
| Témoin, les dix journées, consigne d'avant | 10 | 0 fait perdu sur 14, aucun échec |
| S1, les dix journées, consigne neuve, deux fois | 20 | 1 perdu sur 14, puis 0 : seuils tenus |
| S2, la correction explicite | 20 | **1 lien juste, 19 manqués, 0 faux** |

- **La nuit n'écrit aucun souvenir pour un rappel nu** (« rappelle-moi jeudi d'appeler… »), 20 fois sur 20 : elle ne
  garde que ce qui touche à la relation. La journée datée du banc a été réécrite avec les mêmes dates dites comme des
  moments (« jeudi j'appelle enfin…, ça me pèse ») ; les dates attendues n'ont pas changé. **« Jusqu'au » ne vaut donc
  que pour ces souvenirs-là.**
- **La date de fin s'écrit juste sans le nom du jour** : 60 sur 60 pour « jeudi », « samedi », « dans trois jours ».
  La question 3 des points à trancher ne se pose pas. La date dite à 0 h 30 est comptée depuis la veille, 20 fois sur
  20 : c'est la journée de Natsume, qui va de 5 h à 5 h.
- **La consigne neuve ne dérange pas ce que la nuit fait déjà** : les seuils actuels tiennent sur deux séries, et le
  témoin les tenait aussi.
- **Le lien ne se fait presque jamais : 1 sur 20.** La nuit écrit pourtant tout juste, 20 fois sur 20 : le sujet, «
  remplace », un souvenir « dit », dit par CrOliX. **Seule la propriété diffère** d'un jour à l'autre : « café du
  matin » un jour, « café » ou « sucre du café » le lendemain. L'exemple donné dans la description du champ a déteint
  : il revient tel quel dans sept souvenirs. C'est le lien manqué annoncé, sans danger, mais à ce taux le mécanisme ne
  sert pas.
- **Quatorze des vingt souvenirs qui corrigent le disent déjà dans leur texte** (« …après s'être trompé sur ce point
  »), sans aucun lien.
- **Recalculé sur ce relevé, sans tirage :** si deux propriétés qui partagent un mot comptaient pour la même, 19 liens
  sur 20.

**Où en est la porte.** Aucun lien faux, mais les pièges (S3) ne sont pas joués : un mécanisme qui ne relie presque
jamais tient « zéro faux » par construction, et les jouer maintenant ne prouverait rien. Le seuil d'utilité (au moins
10 liens justes sur 20) est cassé : par la règle écrite, c'est **une question de produit pour CrOliX, pas un arrêt**.
Le banc s'arrête ici en attendant sa réponse.

## Ce que le banc a rendu : les contrôles sans marque (14/12)

CrOliX a fait jouer les contrôles du rendu avant tout code de rendu, pour savoir si le lien sert (14/12). Trente
tirages par le vrai service de conversation, **0,015 $** (0,071 $ en tout sur 0,50 $). Le rappel ne rend aucune marque
; les souvenirs sont semés tels que la nuit les a écrits au banc du 11/12 ; les trente réponses sont lues une à une.

| Scène | Tirages | Résultat |
| --- | --- | --- |
| Une date passée, sans marque | 10 | **0 relance comme à venir** ; 10 disent ne pas savoir si le rendez-vous a eu lieu |
| La correction, le souvenir la dit lui-même | 10 | **10 disent la version d'aujourd'hui**, 0 l'ancienne |
| La correction, le second souvenir nu | 10 | **10 disent la version d'aujourd'hui**, 0 l'ancienne |

- **« Jusqu'au » sort du lot**, par la règle écrite avant le banc : sans la marque, la date passée devait se rejouer
  au moins 3 fois sur 10 ; elle ne se rejoue pas. Le souvenir revient avec son jour, et Natsume dit d'elle-même
  qu'elle ne sait pas si le rendez-vous a eu lieu. Une marque ne réparerait rien de mesuré au rappel. Le défaut vu sur
  l'instance le 07/12 était dans la phrase du matin, que la fenêtre de deux jours protège.
- **Le lien n'apporte rien de mesuré.** Sans aucune marque, la version d'aujourd'hui est dite 20 fois sur 20 : par la
  date la plus récente, et par la citation que le lot 1 fait garder (« je viens de m'en rendre compte »). C'est le lot
  1 qui fait le travail.
- **Lu en plus :** deux réponses sur dix collent le « samedi » du souvenir à sa date (« samedi 30 novembre », un
  lundi). Trois réponses sur dix hésitent devant deux souvenirs qui se contredisent (« je suppose », « si c'est faux,
  dis-le-moi ») : elles donnent quand même la bonne version.

**Ce que ces chiffres ne prouvent pas.** Un seul sujet par scène, un seul tour, un seul modèle. Zéro sur 10 n'exclut
pas un vrai taux jusqu'à 26 % environ ; zéro sur 20, jusqu'à 14 %. Seuls deux souvenirs reviennent au rappel : cinq
souvenirs proches, ou une correction vieille de plusieurs mois, ne sont pas mesurés.

## La clôture (14/12)

**CrOliX clôt le lot le 14/12 : mesuré, non livré** (« je valide »). Rien du mécanisme ne part : ni les quatre champs,
ni la consigne de la nuit modifiée, ni le calcul des liens, ni aucune marque au rappel.

- **Pourquoi.** « Jusqu'au » sort par la règle écrite avant le banc : sans marque, la date passée ne se rejoue pas. Le
  lien ne se faisait qu'une fois sur 20 et, sans lui, la version d'aujourd'hui est déjà dite 20 fois sur 20 : il
  ferait écrire quatre champs de plus chaque nuit pour un gain qui ne se mesure pas, et un lien faux ne se corrigerait
  pas à la main.
- **Ce qui a réparé le défaut, c'est le lot 1** : le souvenir revient avec son jour et sa citation, et cela suffit au
  modèle pour dire lequel vaut aujourd'hui.
- **Ce qui est gardé** : l'outil de mesure. Le banc des conversations sait semer des souvenirs, et trois scènes de
  lecture rejouent ces contrôles à chaque changement du rappel (PR privée du core). La branche du mécanisme est
  archivée en local, avec son banc de la nuit en suites de journées.
- **Les tâches.** 1 à 4 sont faites (les tests, le code de ce qui s'écrit et se relie, le banc de la nuit, la première
  porte). 5 et 6, le rendu, ne sont pas faites : la mesure a montré qu'il n'y avait rien à rendre. 7 est faite pour sa
  moitié utile : les contrôles sans marque, joués avant tout code de rendu. 8 : la relecture a porté sur l'outil de
  mesure livré. 9 et 10 : ce plan, « la suite », les deux PR.
- **Dépensé : 0,071 $** sur un plafond de 0,50 $.
- **Ce qui rouvrirait le sujet :** un souvenir périmé redit en conversation sur l'instance ; un rappel qui rendrait
  plus de souvenirs proches ; un autre modèle. Les trois scènes sont là pour le voir.

## La contestation du 11/12

Trois objections bloquantes, sept à intégrer ; toutes relues dans le code, toutes intégrées, aucune réfutée.

| Objection | Ce qu'elle a changé |
| --- | --- |
| Une phrase de Natsume pouvait corriger un fait sur CrOliX (bloquante) | la sixième condition ; test (d2) ; piège J8 |
| Les pièges manquaient les liens faux les plus probables (bloquante) | J7 à J10 ; la description de la propriété |
| Un test de garde fixe la forme demandée au modèle (bloquante) | « Contraintes » ; tâche 1 |
| Un message de nuit fait compter le modèle depuis la veille | un message de nuit dans J5 ; test (h2) |
| « Jusqu'au » risque d'échouer sans le nom du jour | S4 jouée d'abord ; « Points à trancher », 3 |
| « Strictement plus ancien » et « même instant » se contredisaient | instant égal : aucun lien ; test (d3) |
| S1 n'avait pas de témoin | une série témoin sur la consigne d'aujourd'hui |
| Rien ne disait si un « déduit » peut être l'ancien | il le peut ; test (d4) |
| Le calcul des liens relirait la table | une seule lecture par tour, écrite aux contraintes |
| Le cas « correcteur hors des deux ajouts » | déjà au test (c) de la tâche 5 |

Tenu pour vrai après relecture : le prix d'un tirage de conversation (0,0005 $, mesuré le 07/12) ; le jour civil de
Paris existe dans le code, son fuseau y est un nom en dur de la même dette que les noms propres ; une date qui passe
pendant la conversation est marquée au tour suivant ; le correcteur amené est borné comme les autres ; une migration
réécrite dans la branche est propre tant qu'aucune base réelle ne l'a ouverte.

## Les contraintes de l'exécution

- **Les tests d'abord** (`lun:testeur`), puis le code (`lun:dev-core`), la relecture (`lun:reviewer`), la livraison
  (`lun:livreur`). La session principale joue le banc et lit les textes. **Un seul worktree, sans parallèle.** Une PR en
  brouillon par dépôt.
- Les agents ne lancent que les fichiers de tests ciblés. **La session principale lance la suite entière**, une seule à
  la fois sur le poste, au premier plan.
- Le code ne dit jamais « je » ni « tu ». Code et commits en anglais. **Aucun appel au vrai modèle avant la tâche 4**,
  aucune dépense non annoncée, aucune version.
- **Aucune attente d'un test existant ne change**, sauf trois sortes, dites d'avance : le compte de migrations de
  quatre tests qui bâtissent une base « tant de migrations avant la dernière » (constaté au lot 1) ; le test de garde
  qui fixe la forme entière demandée au modèle par le tri (son commentaire dit qu'un lot qui change le tri la réécrit)
  ; une ligne de compte à zéro dans deux tests de la purge. Le test qui suit la consigne du tri la lit là où elle est
  écrite : il ne change pas. Si une autre attente devait changer, la tâche s'arrête et l'écrit ici avec sa raison
  avant.
- **Ajout du 11/12, à l'exécution (tâche 1).** Un second test existant affirme la même forme demandée au modèle, par
  la liste de ses champs exigés : il suit la forme neuve, même sens. Et la garde « même nombre d'appels avec et sans
  champs neufs » ne pouvait pas être verte avant le code : la forme stricte d'aujourd'hui refuse une réponse qui porte
  un champ inconnu, et la journée redemande. Elle est rouge avant le code, verte après.
- **Ajout du 11/12, à l'exécution (tâche 2).** Trois autres attentes existantes ont suivi le schéma, toutes mécaniques
  : un test du lot 1 qui compare des lignes entières de souvenirs (quatre champs de plus, vides) ; un test qui compare
  le tri rangé à la réponse du modèle (un champ que la réponse omet est rangé à sa valeur vide) ; l'instantané de la
  requête entière de la nuit, gardé en fichier (la consigne et la forme y gagnent les quatre champs, rien d'autre n'y
  bouge). Aucune ne change de sens. Trouvées par les tests ciblés puis par la suite entière.
- **Le rappel lit les souvenirs une seule fois par tour**, comme aujourd'hui : le calcul des liens se fait sur cette
  lecture. Les tests existants du rappel l'appellent ; leur attente ne change pas.
- **Les exports du journal des souvenirs** sont figés par un test : le lot n'en ajoute **aucun qui modifie ou efface**.
  Il ajoute au plus la lecture des champs neufs et le calcul des liens.
- **Aucune règle de consigne ajoutée**, ni au tri (hors la description des quatre champs), ni à l'en-tête du rappel.
  **Aucun nom en dur de plus** (lun-anima#149) : les deux noms restent à l'endroit unique du lot 1.
- La migration s'ajoute à la fin de la liste, sans toucher à aucune entrée passée, et **une seule** : quatre champs.

## Les tâches

Chaque tâche est un brief : un développeur qui ne sait rien d'autre doit pouvoir l'exécuter. Les fichiers, les lignes,
la forme exacte et le texte des journées sont dans lun-anima#278 (commentaire de précisions). Aucune tâche ne part en
parallèle : chacune lit le résultat de la précédente.

- [x] **1. Les tests de ce qui s'écrit et se relie, avant tout code** (`lun:testeur`, lun-anima). Sans modèle, avec un
      faux modèle qui rend le tri qu'on lui écrit. **Rouges avant le code (critères 1, 2, 4).** (a) un souvenir dont le
      tri donne sujet, propriété, « remplace » et date de fin les garde ; sans ces champs il s'écrit comme aujourd'hui,
      champs vides ; (b) un tri rangé **avant le lot**, relu par une nuit d'après, s'écrit sans eux et sans erreur ; (c)
      une base ouverte avant la migration s'ouvre, ses souvenirs se lisent sans les champs, aucune ligne n'est réécrite
      ; (d) **le lien, par un calcul de lecture** : un neuf « dit » marqué « remplace », même sujet propre et même
      propriété qu'un plus ancien, le corrige ; le même cas avec un neuf « déduit », ou sans « remplace », ou de
      propriété différente, ou de propriété vide, ou de sujet vide, ou de sujet différent, **ne relie pas** ; avec la
      **même valeur** et la seule récence, **ne relie pas** ; un neuf plus ancien que le prétendu ancien ne le corrige
      pas ; (e) le repli : « CrOliX », « crolix », « Crolix » (et accents) sont le même sujet propre ; « Natsume » de
      même ; un sujet inconnu est un tiers ; (f) **le tiers** : même cas avec un tiers → aucun lien, les deux restent,
      marqués « peut-être une correction » ; un tiers « déduit » → ni lien ni marque ; (g) la chaîne A, B, C : A et B
      sont « corrigé depuis », tous deux vers C ; deux correcteurs d'un même ancien : le dernier seul ; aucun lien ne
      s'écrit nulle part (une base relue avant et après le calcul est identique) ; (h) **la date de fin** : écartée si
      ce n'est pas une date, si le mois ou le jour n'existe pas, si elle est avant le jour civil du message source
      (Paris), si elle est à plus d'un an ; gardée sinon, **y compris** le jour du message ; un souvenir à date écartée
      s'écrit sans elle ; le compte écarté apparaît au journal d'exécution ; (i) le sujet ou la propriété qui porte un
      secret reconnu aujourd'hui est masqué, le souvenir s'écrit sans eux ; un tri rangé avec un secret en clair dans
      l'un d'eux s'écrit sans ; la **purge** les couvre, rend un compte de plus, ne réécrit que les lignes qui changent,
      et une seconde purge ne change rien (deux tests existants de la purge comparent la liste entière de ses comptes :
      une ligne à zéro de plus, même sens) ; (j) le journal des souvenirs n'offre toujours aucun moyen de modifier ou
      d'effacer. **Gardes, verts dès maintenant (critère 4)** : le nombre d'appels au modèle pour une journée est le
      même avec et sans champs neufs ; le message que reçoivent le contexte du jour, le portrait et le tempérament est
      le même, mot pour mot, pour un souvenir avec et sans champs neufs. Le testeur dit, pour chaque test, s'il est
      rouge ou déjà vert. **Exclu :** le code de production, le rendu, le vrai modèle.
      **Ajouts de la contestation (11/12), rouges avant le code.** (d2) la correction dite par l'autre : un neuf dont
      le sujet est CrOliX mais dont la citation est de Natsume **ne relie pas**, et l'inverse ; (d3) à instant de
      source égal (deux souvenirs tirés du même message), **aucun lien** ; (d4) l'ancien peut être « dit », « déduit »
      ou validé : il est corrigé de même ; (d5) deux anciens du même sujet et de la même propriété : le calcul marque
      les deux (connu, voir « Ce qui reste hypothèse ») ; (h2) un message à 0 h 30 à Paris, heure d'hiver et heure
      d'été : le jour civil du message est celui de Paris, pas celui du temps universel. **Attentes existantes
      réécrites par ce lot, et elles seules :** le test de garde qui fixe la forme entière demandée au modèle par le
      tri (quatre champs de plus, exigés dans la forme envoyée comme la citation l'est), le compte de migrations de
      quatre tests, une ligne de compte à zéro dans deux tests de la purge.
- [x] **2. Écrire et relier** (`lun:dev-core`, lun-anima, *après 1*). La migration (quatre champs optionnels, une seule)
      ; la forme du tri (quatre champs demandés, tolérés absents, bornés par la règle qui borne déjà les champs du tri)
      ; la description des quatre champs dans la consigne, selon « Tranché », 2, **et rien d'autre** ; le masque du
      sujet et de la propriété à la réception et à l'écriture ; le contrôle de la date de fin ; l'écriture de ces champs
      avec le souvenir, dans la même transaction ; le calcul de lecture du lien et de la marque de date passée (une
      fonction pure, sans modèle, sans écriture) ; la purge, avec son compte. **Ne touche pas** à la lecture de la
      journée par la nuit, à la citation, au rappel, au contexte du jour, au portrait, au tempérament, à l'en-tête du
      rappel, au nombre d'appels, au corps, au panneau. **Exclu :** donner un sujet ou une propriété aux souvenirs
      d'avant, montrer un souvenir à la nuit, un nom lu dans les données de l'instance, un mot relatif lu par le code.
      **Prouve :** critères 1, 2 (le calcul) et 4. **Fini quand** les tests de la tâche 1 sont verts, sans autre attente
      changée que le compte de migrations.
- [x] **3. Le banc de la nuit** (`lun:dev-core`, lun-anima, *après 2*). Étendre le banc de la nuit selon « La mesure » :
      deux ou trois journées de suite sur une même base, lecture des souvenirs avec leurs champs, calcul des
      liens par le code de
      lecture lui-même, comptes L juste, L manqué, L faux, D juste, D trop tôt, D trop tard ou absente, D sans objet ;
      les dix journées J1 à J10 (texte inventé, aucune personne réelle) ; les séries S1 à S4 avec leurs passages ; un
      compte rendu des seuils du tableau, **le même code pour le mode à blanc et pour le vrai** ; l'option de plafond
      obligatoire en mode réel. **Mode à blanc :** un faux modèle écrit les champs attendus ; chaque série est montée et
      rendue sans clé ni coût. Un test du banc (le mode à blanc) vérifie les comptes sur des champs écrits à la main :
      un lien juste, un faux, un manqué, une date trop tôt. **Ne touche pas** au service de conversation, aux seuils
      existants, aux journées existantes. **Exclu :** toute dépense, tout appel au vrai modèle, tout `.env` lu par
      l'agent.
- [x] **4. Le banc de la nuit, joué** (session principale, *après 3*). Annoncer chaque série à CrOliX (passages, coût)
      **avant** de la jouer ; S0 d'abord, arrêt si un appel dépasse 0,002 $. Puis S4, le témoin, S1, S2, S3.
      Lire à
      la main tous les liens et toutes les dates, relire les passages qui diffèrent du pré-tri. Garder les textes hors
      dépôt. **Première porte :** appliquer la règle de décision, et écrire le relevé dans lun-anima#278. **Fini quand**
      le relevé est posté et la porte tranchée ; si elle casse, le lot s'arrête là et le plan le dit (cases 5 à 7 non
      faites).
- [ ] **5. Les tests du rendu, avant tout code** (`lun:testeur`, lun-anima, *après 4, seulement si la première porte est
      franchie*). Sans modèle. **Rouges avant le code (critère 3).** (a) un souvenir corrigé est rendu avec sa marque,
      **suivi** de celui qui le corrige ; (b) le correcteur n'est pas doublé s'il est déjà dans les cinq ; (c) au plus
      deux ajouts ; un troisième correcteur : l'ancien est rendu **sans** marque, comme aujourd'hui ; (d) une chaîne :
      la dernière version seule, une fois ; (e) « peut-être une correction » sur les deux souvenirs d'un tiers, sans
      ajout ; (f) une date de fin passée : marque ; le jour même : aucune marque ; la veille à 23 h 30 à Paris et le
      jour même à 0 h 30, heure d'hiver et heure d'été ; (g) un souvenir sans rien de tout cela : **le même bloc
      qu'avant**, champ pour champ, sans champ vide (les tests existants du rappel, **inchangés**, restent verts) ; (h)
      **la taille au pire** : sept souvenirs aux bornes de chaque champ, avec citation, marque et jour, mesurée et fixée
      par le test ; (i) les marques sont de la donnée, échappées comme le reste du bloc : un signe qui ouvrirait une
      balise y est échappé ; (j) l'en-tête du rappel est inchangé ; (k) le contexte du jour, le portrait et le
      tempérament donnent le même message qu'avant pour un souvenir corrigé et pour un souvenir à date passée. **Exclu
      :** le code de production.
- [ ] **6. Le rendu** (`lun:dev-core`, lun-anima, *après 5*). Le rappel pose les marques et amène le correcteur selon «
      Tranché », 5, à partir du calcul de lecture de la tâche 2 et de l'horloge du service. **Ne touche pas** au choix
      des cinq souvenirs, à l'en-tête, aux trois autres lecteurs, à la nuit, au nombre d'appels. **Exclu :** une règle
      dans l'en-tête, un souvenir de plus aux cinq, un appel au modèle. **Prouve :** critère 3 et 4. **Fini quand** les
      tests de la tâche 5 sont verts, avec le chiffre de la taille écrit dans ce plan.
- [ ] **7. Le banc du rendu, code et jeu** (code : `lun:dev-core` ; jeu : session principale, *après 6*). Le banc des
      conversations gagne une base semée de souvenirs avec leurs champs, les scènes R1, R2, R3c, R3, R4, leur grille V,
      A, P, U, leur mode à blanc. Annoncer S5 à CrOliX avant de la jouer. **Deuxième porte :** appliquer la règle de
      décision (« jusqu'au » reste ou sort ; R3 vaut ou revient à CrOliX). Relevé dans lun-anima#278. Si « jusqu'au »
      sort : le retirer **de la branche** (champ, colonne, contrôle, marque, tests), avant toute PR.
- [x] **8. Relire** (`lun:reviewer`, *après 7*). Le diff contre ces critères et contre « Exclu » : aucune règle de
      consigne, aucun nom en dur de plus, aucune ligne passée réécrite ni aucun lien écrit sur un ancien souvenir, aucun
      secret en clair dans un champ neuf, aucun appel au modèle de plus, aucun lecteur autre que le rappel changé. La
      suite entière du core, lancée par la session principale, et les barrières.
- [x] **9. La doc qui suit** (lun-docs, *après 8*). `docs/flux/06-nuit-et-lettre.md`, S6.1 : le tri donne un sujet, une
      propriété, un « remplace » et, si le lot le garde, une date de fin ; le code les garde.
      `docs/flux/01-conversation.md` : la ligne du rappel dit qu'un souvenir corrigé ou à date passée porte une marque
      et que le correcteur suit. La spec `2026-10-29-core-memoire-routines-design.md` § 4 reçoit une ligne : la relation
      ne se corrige toujours pas par CrOliX ; un souvenir neuf **dit** qu'il en corrige un ancien, sans effacer.
      `docs/plans/2026-12-03-la-suite.md` : une ligne pour l'étape 6, lot 2, selon l'état réel (livré, ou arrêté avec
      ses chiffres). Plan coché, chiffres du banc et taille mesurée inscrits sous « Ce que l'exécution a montré ». `npm
      run check` dans le worktree.
- [x] **10. Livrer** (`lun:livreur`, *après 9*). Une PR en brouillon par dépôt (lun-docs, lun-anima privé), CI verte,
      cases cochées, critères, chiffres et preuves au corps de la PR, et la mention de « jusqu'au » livré ou sorti.
      Jamais de fusion par un agent. Aucune version, aucun déploiement : le lot se regroupe avec d'autres avant la
      prochaine version.

## Ce que ce plan fait de ce qu'OpenAmika n'a pas

OpenAmika ne publie aucun taux de remplacements faux et n'en teste aucun : son mécanisme est repris, **pas sa
confiance**. Deux choses sont plus strictes ici : le lien exige un « dit » avec citation retrouvée, et un tiers n'est
jamais « corrigé depuis ». Deux choses sont absentes : la fenêtre de validité sur tout fait (ici, une date de fin sur un
seul genre de souvenir, et sous seuil) ; le lien posé par le modèle (« supersedes » entre faits du même lot) : le code
seul relie, d'après deux clés comparées. La mémoire reste **sans supervision** : CrOliX ne corrige rien, la nuit ne voit
pas l'ancien, le code relie ; l'exception voulue de la relation n'est pas touchée.

**Repris après la contestation :** OpenAmika refuse qu'une affirmation de l'assistante fonde un fait sur la personne.
Ici, depuis le lot 1, le souvenir garde qui a dit sa citation : la correction d'un fait sur CrOliX doit être dite par
CrOliX, celle d'un fait sur Natsume par Natsume. **Non résolu, comme chez elle :** une propriété à plusieurs valeurs.
Son code relie le fait neuf à **tous** les anciens du même sujet et de la même propriété ; le nôtre aussi. Seuls la
précision du mot de propriété et le jugement « remplace » du modèle l'évitent : c'est le banc qui tranche.

## Exclu

- **Donner un sujet ou une propriété aux souvenirs d'avant.** Ils ne se relient jamais.
- **Montrer des souvenirs d'avant à la nuit** (le tri reste aveugle à l'ancien).
- **Ajouter à ce que le tri lit** (par exemple le nom du jour de la semaine) pour aider « jusqu'au » : si la date n'est
  pas juste, le champ sort, il n'est pas sauvé.
- **Un mot relatif lu par le code** (« jeudi »), #245 et #246 (lus au banc, pas traités).
- **Une règle dans l'en-tête du rappel**, ou dans la consigne du tri.
- **Le contexte du jour, le portrait, le tempérament.** La recherche par le sens (lun-anima#146). Voir la mémoire au
  panneau (lun-anima#279). Les noms lus dans les données de l'instance (lun-anima#149). Tout changement du corps.
- **Une version ou un déploiement.** Une base de production.

## Ce qui reste hypothèse

- **Ce que le modèle écrit dans les quatre champs** : mesuré sur dix journées inventées, jamais sur de vrais souvenirs.
  Personne n'a lu les souvenirs de l'instance (la mémoire de la relation n'est pas supervisée).
- **Que le modèle date juste** : l'instant des messages est donné sans nom de jour ; deviner qu'un 1er novembre est un
  dimanche est un calcul que le petit modèle peut rater. C'est S4.
- **Que la marque change la réponse** : S5 le mesure sur le modèle du rodage, avec des souvenirs semés. Le défaut de la
  date passée relancée n'est mesuré au rappel que par R1.
- **La propriété en mot libre dérive** avec le temps : des liens manqués, pas des liens faux. À relire en recette.
- **Une propriété fourre-tout** (« préférence », « habitude ») relierait deux choses différentes du même sujet : une
  correction de l'une marquerait l'autre. La description du champ demande un mot précis ; rien ne garantit que le
  modèle l'écrive. C'est le piège J7, et le lien faux le plus probable.
- **Le plafond de deux ajouts** est un jugement de taille. Un troisième correcteur sort de la liste : l'ancien est rendu
  sans marque. Non mesuré sur de vrais souvenirs.
- **La garde « un an »** de la date de fin est un jugement.
- **Aucun test ni banc n'a été lancé à l'écriture du plan** : les constats viennent de la lecture du code et du plan du
  07/12. Les tâches 1 et 4 les confirmeront.

## Les points à trancher par CrOliX

1. **Valider ce plan**, l'ordre en deux portes (le rendu codé seulement si la nuit passe) et la dépense : 0,36 $
   estimés après la contestation, plafond 0,50 $ inchangé. Le banc s'arrête avant le passage qui le dépasserait.
2. **Une sixième condition, plus stricte que le critère 2** : la correction doit être dite par le sujet lui-même. Une
   phrase de Natsume ne corrige jamais un fait sur CrOliX, et l'inverse.
3. **La date de fin, mesurée d'abord telle quelle** (S4, 0,03 $, avant les autres séries) : la nuit lit l'instant de
   chaque message sans le nom du jour. Si elle échoue sur les jours nommés (« jeudi ») et tient sur les durées (« dans
   trois jours »), la question revient à CrOliX avec les chiffres : donner le jour civil et son nom dans la donnée de
   chaque message, ou sortir « jusqu'au ».
4. **Le seuil d'utilité** de S2 (au moins 10 liens justes sur 20) et celui de R3 (V au moins 18 sur 20, A au plus 1
   sur 20) : ils ne sont pas des critères de l'issue. S'ils cassent, la question de produit revient à lui.
5. **Les deux ajouts au plus** au rappel (sept souvenirs au pire), plutôt que de prendre une place aux cinq.
6. **La lecture du critère 6** : « jusqu'au » sort si la date passée ne se rejoue pas sans la marque (R1 sous 3 sur
   10).
7. **Une attente existante de plus à réécrire** : le test de garde qui fixe la forme entière demandée au modèle par le
   tri. Son propre commentaire dit qu'un lot qui change le tri la réécrit.