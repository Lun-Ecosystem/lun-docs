# Le lot « les points de tension de l'assistant ». Plan

> **Issues :** lun-acedia#144, #131, #104, #103, #171, #172 (dans le lot, #172 sous condition). Relues sans être
> retenues : lun-anima#225, #220, #215 (section « Les trois issues du core »). Chapeau : Lun-Ecosystem/lun-docs#324.
> **Source :** la décision de CrOliX du 18/12 ([le point d'étape](2026-12-18-point-d-etape-recadrage.md), sections 4,
> 6 et 7) : retirer ce qui gênerait le plus la semaine d'usage relevée du 24 au 31/12, pour le critère du VIP de
> `vision.md` (« utilisable de bout en bout sur une semaine sans point de tension »). Sa consigne : un lot de
> correctifs reste court et borné.
>
> **Cadre :** CrOliX est hors de chez lui. **Toute preuve se fait en local**, sans le NAS et sans le desktop.
> **Aucune version, aucun déploiement dans ce plan.** Deux mesures contre un vrai modèle sont payantes : chiffrées
> plus bas, annoncées à CrOliX avant d'être lancées.
>
> **Niveau :** `niveau:standard`. **PR :** une en brouillon par dépôt touché, à ouvrir à l'exécution : lun-acedia et
> lun-docs. **Aucune PR du core** : le lot ne change rien chez lui, et le contrat ne reçoit que des champs ajoutés.
> **État :** brouillon du 18/12, à contester puis à faire valider par CrOliX.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-acedia (code fermé) | `fix/lot-tension-assistant` | #144, #131, #104, #103, #171, #172 | `niveau:standard` |
| lun-docs (public) | `docs/lot-tension-assistant` | ce plan, une ligne de contrat | `niveau:trivial` |

**But.** Quatre phrases : l'assistant ne dit plus « aucun mail » quand le tri les a rangés ; une lecture des non lus
dit si elle a tout vu ; le bloc « Compte Google » ne dit plus « Connecté » quand Google a refusé, et ne l'accepte pas
quand il manque des droits ; le Journal défile.

## Critères de fin

À figer par CrOliX. Chacun a sa preuve.

1. **#131.** `mail.list` avec `unread` répond aussi `complete` : vrai quand le cache tient toute la boîte, faux sinon
   (un poste fraîchement relié, une synchronisation encore à moitié faite). Prouvé par un test. Sans `unread`, la
   réponse ne change pas d'un octet.
2. **#144, la donnée.** Une demande qui lit la réception alors que le tri en a rangé des mails aujourd'hui reçoit, dans
   la réponse de l'outil, le nombre rangés (`filedToday`), et la description de l'outil dit ce que la réception ne
   contient pas. Prouvé par des tests.
3. **#144, la mesure** (payante, section « La mesure de #144 »). Sur une scène inventée où le tri a vidé la réception,
   la part des tirages dont la réponse dit les mails rangés ou va les lire dans leurs boîtes, avant et après, dans la
   même série. **Ce que le critère ne promet pas :** que le modèle ne se trompe plus jamais. Seuil proposé :
   8 tirages sur 10 après ; le « avant » est la référence, pas un seuil.
4. **#104.** Un renouvellement refusé par Google se voit : le bloc « Compte Google » dit « À reconnecter » et porte un
   bouton qui relance la connexion, sans passer par « Déconnecter ». Prouvé par des tests (serveur et écran) et dans
   le navigateur à 390 px.
5. **#103.** Un retour de Google où un des cinq droits manque n'enregistre rien et le dit sur le bloc (« Rien n'a
   changé »), comme un retour échoué. Prouvé par des tests. Le compte déjà connecté reste tel qu'il était.
6. **#171.** Le Journal défile à 390 px et sur grand écran avec 120 lignes ; « Plus ancien » reste atteignable. Prouvé
   dans le navigateur (le relevé de la tâche C1).
7. **#172.** Rejoué à 390 px : soit corrigé et prouvé (une seule barre, la barre de navigation entière), soit **non
   rejoué, dit tel quel, issue laissée ouverte avec les conditions essayées**. Pas de correctif à l'aveugle.
8. Tests d'abord, vus rouges. Barrières vertes. Les seuls appels payants sont les deux mesures, chiffrées et annoncées
   avant d'être lancées.

## Ce que le code fait aujourd'hui

Relu le 18/12 sur `main` de lun-acedia (dernier commit relu : 17/12, `28b7e76`), graphe d'abord, puis les fichiers.
Aucune ligne n'a été exécutée : tout est de la lecture de code, sauf mention contraire.

### #144 et #131 : ce que l'outil de lecture rend à l'agent

- **Les outils de lecture de l'agent.** Ce sont ceux du catalogue du contrat : `mail.list` (`server/src/contract/
  catalog.ts:399-416`), `mail.search` (`:243-253`), `mail.read`, `stats.today` (`:586-598`). L'agent n'a pas d'autre
  chemin vers les mails.
- **Ce que `mail.list` donne pour `inbox`.** La vue `inbox` est `INBOX` sans la corbeille ni le spam
  (`server/src/gmail/store.ts:125`, `:130-131`). Un mail rangé par le tri a perdu `INBOX` (c'est ce que le Journal
  écrit : `where()` dans `views/src/lib/mail/Journal.svelte`) : la vue est vide, **sans rien dire de ce qui a été
  rangé**. La description de l'outil (`catalog.ts:402`) dit « une vue (inbox, pending…) ou une boîte » et ne dit pas
  que la réception exclut le rangé.
- **La donnée existe déjà.** L'écran de la réception vide dit « Le tri a rangé N mails aujourd'hui dans leurs boîtes »
  (`views/src/lib/mail/Mailbox.svelte:480-486`), avec `autoFiled` de `todayStats`
  (`server/src/triage/journal.ts:229-262`) : l'agent peut la lire par `stats.today`, mais rien ne l'y mène quand il
  lit la réception.
- **Aucune règle de consigne n'est en cause.** La consigne de l'agent (`server/src/agent/prompt.ts:99-122`) ne parle
  ni de la réception ni du tri. Le défaut est une donnée absente de la réponse de l'outil, pas une phrase fausse.
- **`unread` (#131).** Avec `unread: true`, `listMail` ne lit que le cache et n'appelle pas Google
  (`server/src/gmail/read.ts:157`). Un cache vide ou à moitié rempli rend `{ items: [] }`. Le serveur sait déjà si le
  cache tient toute la boîte : `gmail.complete`, écrit à chaque synchronisation (`server/src/gmail/sync.ts:106-107`,
  `:141`), lu à `read.ts:162`. Rien ne le dit à l'appelant.
- **Les écrans partagent `listMail`.** La route `GET /api/mail` appelle la même fonction (`gmail/routes.ts:61-62`) et
  est reliée à `mail.list` (`contract/parity.ts:34`). Le champ ajouté ne va donc **que dans la réponse de l'action**,
  pas dans `listMail`, pour que l'écran ne change pas.

**Le plus petit remède.** Deux champs facultatifs dans la réponse de `mail.list`, rien d'autre :
`complete` sous `unread`, `filedToday` pour la réception, première page. Plus une phrase qui dit un fait dans la
description de l'outil (ce que contient la réception). Pas de règle ajoutée à la consigne de l'agent.

### #104 : un renouvellement refusé

- **Ce qui est déjà fait côté serveur.** Quand Google refuse le renouvellement (`invalid_grant`, 400, 401), le client
  pose l'état dégradé `google-reauth` et émet l'événement « Autorisation Google à renouveler »
  (`server/src/google/client.ts:114-124`, `:144`). Un nouveau consentement l'efface (`saveTokens`, `:61`).
- **Ce qui manque : le statut.** `GET /api/google/status` répond `connected: true` dès que des jetons existent
  (`server/src/google/oauth.ts:108-115`), sans lire l'état dégradé.
- **Le bloc.** « Connecté » (`views/src/lib/settings/GoogleAccount.svelte:81-83`) ; la branche connectée n'a que la
  ligne « Déconnecter » (`:90-97`) ; le bouton « Connecter » n'existe que dans la branche « non connecté » (`:99-107`).
  La liste des thèmes des réglages dit aussi « Connecté » (`views/src/lib/settings/Settings.svelte:219`). **Le défaut
  existe encore**, relu dans le code. La doc promet « Il suffit de se reconnecter depuis les réglages »
  (`docs/brancher-google.md:55`) : c'est faux tant que le bouton n'existe pas sur le bloc connecté.

### #103 : un consentement partiel

- Le retour de Google lit `access_token`, `refresh_token`, `expires_in` (`server/src/google/oauth.ts:178-187`) et
  **jamais `scope`**. Les cinq droits sont demandés (`SCOPES`, `:19-25`) avec `include_granted_scopes: true` (`:44`).
  Un droit décoché à la page de Google laisse l'échange réussir : `/?google=connected` (`:213`), puis des 403.
- **Non rejoué avec un vrai compte** (comme l'issue le dit). Le champ `scope` de la réponse d'échange est lu dans la
  spécification d'OAuth et dans l'issue, **pas vu dans une vraie réponse de Google** (voir « Non vérifié »).

### #171 et #172 : le défilement

- **Une pagination existe déjà** : « Plus ancien » charge la page suivante avec un curseur
  (`views/src/lib/mail/Journal.svelte:117-129`, `:326-332`). Ce qui manque est le défilement.
- **La cause lue.** `.journal` est une section en `flex: 1` + `overflow-y: auto` (`Journal.svelte:263-270`). Son parent
  `.lieu` est un bloc de hauteur 100 % (`app/src/App.svelte:310-313`), pas un conteneur flex, dans un `main` en
  `overflow: hidden` (`app/src/shell/Shell.svelte:371-375`). Le `flex: 1` n'agit donc pas : la section grandit avec sa
  liste, ne défile jamais, et le `main` coupe le reste. Les autres écrans mettent `height: 100%` (`Mailbox.svelte:654`,
  `Pending.svelte:733`, `Settings.svelte:419`, `Agenda.svelte:372`). **Lu dans le CSS, jamais rejoué** dans un
  navigateur : c'est la première chose que le lot fait (tâche C1).
- **#172 n'est pas expliqué par la lecture.** La coque est à `100dvh` en `overflow: hidden`
  (`Shell.svelte:262-267`), la barre de navigation ajoute la marge de sécurité du bas
  (`views/src/lib/ui/BottomNav.svelte:38-39`), la page déclare `viewport-fit=cover` (`app/index.html:5`). Rien dans ce
  code ne produit une barre globale ni une barre qui passe sous les boutons du téléphone. Le défaut pourrait être
  celui du Journal (une seconde barre venue d'un écran qui déborde), ou dépendre de l'appareil (navigateur ou
  application installée, boutons de navigation à trois touches). **Non rejoué.**

## Ce qui est tranché ici

1. **#144 : donner la donnée, pas une règle.** Le champ `filedToday` sur la première page de la réception, la phrase de
   fait dans la description de l'outil, aucune phrase de consigne. C'est la voie qui tient sous ce modèle (règle du
   projet « le fil rejoué l'emporte » : une règle de plus échoue souvent sous Haiku 5.5, la bonne donnée tient).
   **Le champ n'est ajouté que s'il est plus grand que zéro** : une réception pleine ne change pas.
   **L'autre voie, écartée : une vue « tout ce qui est arrivé »** dans le catalogue. Elle est plus complète, mais
   c'est un contrat neuf et une vue de plus à tenir ; `mail.search` avec `newer_than:` (syntaxe de Gmail) la fait déjà.
2. **#131 : `complete`, pas un autre mode de lecture.** La réponse dit si le cache est complet ; l'agent décide. Pas
   d'appel à Google sous `unread` (le contrat de lecture reste celui de la v1.7). `complete` vaut vrai seulement si
   `gmail.complete` est `'1'`. Faux ne veut pas dire « il manque des mails », il veut dire « le cache peut ne pas
   tout tenir » : le champ est dit ainsi dans la description.
3. **#104 : un champ `reauth` au statut, un bouton sur le bloc.** Le statut reste `connected: true` (les jetons sont
   là), plus `reauth: true`. Le bloc passe en « À reconnecter » (ton d'attention) et la ligne « Déconnecter » est
   précédée d'une ligne « Reconnecter » qui ouvre la page de Google comme « Connecter ». L'état s'efface seul au
   retour : le nouveau consentement efface l'état (`client.ts:61`), et le bloc relit son statut quand la fenêtre
   reprend le focus (`GoogleAccount.svelte:56`). Aucune migration.
4. **#103 : refuser le retour partiel, ne rien enregistrer.** Les cinq droits sont tous requis (une seule liste,
   `SCOPES`). S'il en manque un dans `scope`, le retour va vers une cinquième adresse fixe `/?google=partial`, rien
   n'est enregistré, le journal du service dit les droits manquants **par leur nom fixe** (jamais une chaîne copiée de
   Google). Si `scope` est absent de la réponse, le retour est accepté comme aujourd'hui : on ne refuse pas sur une
   absence. Un compte déjà connecté reste tel qu'il était.
   **L'autre voie, écartée : accepter et lister les droits manquants.** Elle demande de ranger les droits accordés
   (une colonne, une migration) et un écran de plus. Voir la décision 1.
5. **#171 : réparer le défilement, garder « Plus ancien ».** Une ligne de CSS, la même que les autres écrans. Pas de
   pages numérotées : elles demandent le total des lignes, donc un champ de plus au contrat du Journal. Voir la
   décision 2.
6. **#172 : rejouer avant d'écrire.** Si le défaut ne se rejoue pas après le correctif de #171, il reste ouvert.
7. **Aucune migration, aucun changement du comportement existant du contrat.** Le contrat reçoit trois champs
   facultatifs (`complete`, `filedToday` sur la réponse de `mail.list`, `reauth` sur un statut qui n'est pas du
   contrat de satellite : écran seulement). Une ligne dans `standards/contrat-satellite.md` pour les deux premiers.

## Les trois issues du core, relues

Le lot ne touche pas au core. Chaque défaut a été relu dans le code d'aujourd'hui (core à `63c6ca8`, 18/12). Le détail
est dans un commentaire d'issue privée, pas ici (`standards/securite.md`, « Dépôts publics »).

| Issue | Ce que le code fait aujourd'hui | Dans le lot ? |
|---|---|---|
| lun-anima#225 | A (la cible perdue entre deux messages), D (« il y a un instant » sans source) : **corrigés** le 08/12, avec des tests et une mesure au banc. B, C, F : corrigés le 04/12, chaîne rejouée le 06/12. **E (l'identifiant du poste dans ses phrases) : ni corrigé ni rejoué**, voir la décision 5. | Non. À fermer sauf E |
| lun-anima#220 | « Mets … dans … » écrit : **non rejoué depuis le correctif** de #225-A. La seule mesure (0 sur 10, puis 1 sur 5) date d'avant. Aucune scène du banc ne la couvre. | **Une mesure, sans code** (tâche D2). Un chantier seulement si elle échoue |
| lun-anima#215 | Une demande incomplète : deux formes essayées ont manqué leur seuil et l'issue elle-même dit « à cadrer avant tout code ». Depuis, la demande part avec les mots écrits de CrOliX, ce qui change le cas, **sans nouvelle mesure**. | Non : c'est un chantier de cadrage |

## Hors du lot

- **Une version, un déploiement, une montée de dépendance.** Rien ne part vers le NAS.
- **Le refus d'un consentement partiel par droit** (accepter une partie) : migration et écran.
- **Des pages numérotées au Journal.**
- **Une vue « tout » au catalogue**, une règle de plus à la consigne de l'agent.
- **lun-acedia#124** (Google sans compte ou avec un jeton illisible : ni santé dégradée ni événement) : voisine de #104,
  hors de la liste de CrOliX, non relue ici.
- **Les cartes qui ramènent dans le bavardage (lun-anima#97)**, **la refonte de l'étape 6**, **l'échec de rangement à
  la demande double (#215)**.

## Les tâches

Tests d'abord (`lun:testeur`), vus rouges ; puis le code ; relecture (`lun:reviewer`) après chaque tâche. Les agents
tournent sous Sonnet. **Trois chaînes de fichiers disjoints, qui peuvent partir en parallèle** (chacune dans son
worktree de lun-acedia, rebasées sur la branche du chantier) : S (le serveur de lecture : #144, #131), G (Google :
#104, #103), J (le Journal et le téléphone : #171, #172). La mesure D et les docs viennent après.

### A. Les tests, avant tout code (lun-acedia)

- [ ] **A1 (chaîne S). #131 : `complete`.** `server/src/contract/catalog.test.ts`, près du bloc « mail.list with
  unread » (`:366`). Rouges : sur un cache sans `gmail.complete` (poste fraîchement relié), `unread` répond
  `items: []` et `complete: false` ; après une synchronisation qui tient toute la boîte, `complete: true` ; une boîte
  de plus de `INITIAL_MAILS` mails donne `false`. Garde : sans `unread`, la réponse n'a aucun champ de plus
  (comparée à celle d'avant).
- [ ] **A2 (chaîne S). #144 : `filedToday`.** Même fichier. Rouges : le tri a rangé deux mails aujourd'hui, la
  réception est vide : `mail.list` de `inbox`, première page, répond `filedToday: 2`. Gardes : zéro rangé, pas de
  champ ; une page suivante (curseur), pas de champ ; une boîte, pas de champ ; un rangement annulé ne compte pas
  (`todayStats` l'exclut déjà, `journal.ts:229`) ; un rangement d'hier ne compte pas ; la description de l'outil
  contient la phrase sur la réception. Le test de parité du contrat (`contract/parity.test.ts`) reste vert.
- [ ] **A3 (chaîne G). #104.** `server/src/google/oauth.test.ts` : jetons présents et `google-reauth` posé : le statut
  répond `connected: true, reauth: true` ; sans l'état, pas de `reauth` ; un retour de consentement réussi l'efface.
  `views/src/lib/settings/Settings.test.ts` : avec `reauth`, le bloc dit « À reconnecter », porte un bouton
  « Reconnecter » qui appelle `googleAuthUrl` et ouvre l'adresse, **et** garde « Déconnecter » ; la liste des thèmes
  dit « À reconnecter ».
- [ ] **A4 (chaîne G). #103.** Même fichier serveur. Rouges : un échange dont `scope` n'a que quatre des cinq droits
  redirige vers `/?google=partial`, n'enregistre aucun jeton, ne touche pas au compte déjà connecté, écrit une ligne
  de journal qui nomme le droit manquant. Gardes : les cinq droits donnent `/?google=connected` comme avant ; un
  échange sans `scope` est accepté ; un droit en trop est accepté. Côté écran : le code `partial` s'affiche en alerte,
  sans « Connecter » superflu.
- [ ] **A5 (chaîne J). #171, #172 : le relevé du navigateur, avant tout code.** Ce n'est pas un test automatique : une
  mise en page ne se prouve pas par jsdom. Lancer la démo (`npm run demo` de lun-acedia) avec un Journal de 120 lignes
  inventées, ouvrir à 390 px puis à 1280 px, **relever dans un fichier de session** : la hauteur de la section du
  Journal contre celle de `main`, le nombre de barres de défilement visibles, la position de la barre de navigation
  contre le bas de la fenêtre. Si la section est plus haute que `main` (la cause lue), elle est reproduite. Faire de
  même pour les réglages, les mails, l'agenda et les tâches à 390 px pour #172. Une capture par état, sans données
  réelles.

### B. Le code (lun-acedia), après A

- [ ] **B1 (chaîne S, *après A1 et A2*). #131 et #144.** Dans le gestionnaire de `mail.list` (`catalog.ts:404-416`) :
  `complete` quand `unread` est vrai, lu de l'état de synchronisation ; `filedToday` quand la vue est `inbox`, sans
  curseur, quand `todayStats(...).autoFiled` est plus grand que zéro. Un test existant ne doit pas changer. La
  description de l'outil gagne deux faits : la réception ne contient pas ce que le tri a rangé (pour tout ce qui est
  arrivé, `mail.search` ou une boîte), et ce que dit `complete`. **Pas de phrase dans la consigne de l'agent.**
  `listMail` et la route des écrans ne changent pas.
- [ ] **B2 (chaîne G, *après A3 et A4*). #104 et #103.** `oauth.ts` : `reauth` au statut (l'état dégradé se lit avec
  `getState`, comme `client.ts:158`) ; au retour, comparer `scope` à `SCOPES` avant d'enregistrer ; l'adresse
  `partial` (le commentaire « four fixed addresses » passe à cinq). `GoogleAccount.svelte` : le badge, la ligne
  « Reconnecter », le texte du code `partial` (écrit selon `standards/ecriture.md` : infinitif ou nom, jamais « tu »).
  `types.ts` des écrans : `reauth?: boolean`. `Settings.svelte:219`. `docs/brancher-google.md` : la phrase du
  renouvellement dit le bouton. Vérifier au navigateur à 390 px que le bouton tient dans la ligne (cible de 44 px,
  `standards/design.md`).
- [ ] **B3 (chaîne J, *après A5*). #171, puis #172.** `Journal.svelte` : `height: 100%` et `min-height: 0` à la place
  de `flex: 1` sur `.journal`. Relever de nouveau au navigateur. Pour #172, **ne coder que ce que le relevé de A5 a
  reproduit** ; sinon, laisser l'issue ouverte avec un commentaire (appareil, navigateur, état essayé).

### C. Preuves au navigateur (lun-acedia, après B)

- [ ] **C1. Journal.** 120 lignes : la liste défile à 390 px et à 1280 px, « Plus ancien » est atteignable au bas, la
  barre de navigation reste entière. Une seule barre de défilement visible.
- [ ] **C2. Bloc Google.** Avec l'état `google-reauth` posé dans la démo (le service le pose lui-même, pas la base) :
  le bloc dit « À reconnecter », le bouton s'ouvre ; avec `?google=partial` dans l'adresse, la notice s'affiche.
  Captures à 390 px, sans compte réel.

### D. Les mesures payantes (lun-acedia pour D1, un banc du core pour D2)

**À annoncer à CrOliX avant tout appel : le nombre de tirages, le modèle, le coût, le plafond.**

- [ ] **D1. La mesure de #144** (voir plus bas). Après B1.
- [ ] **D2. La mesure de #220, sans code.** Ajouter au banc de conversation du core une scène « Mets le mail d'Inès dans
  Administratif. » (nom inventé), contre un vrai poste de démo, droit « Montrer d'abord ». 20 tirages. Coût : environ
  0,0035 $ la chaîne mesurée le 02/12, **soit environ 0,07 $ ; plafond posé à 0,15 $**. Rendu : la part confiée, avant
  tout correctif, relevés lus. Si la part est au seuil des autres scènes, le lot propose de fermer #220 ; sinon, elle
  devient un chantier de cadrage, **pas un correctif de ce lot**. Le banc est du core : son détail va en commentaire
  d'issue privée.

### E. lun-docs

- [ ] **E1.** `standards/contrat-satellite.md` : un ajout du 18/12 sans numéro de version : `complete` sous `unread` et
  `filedToday` sur `mail.list` (facultatifs, ignorés d'un client plus ancien). `npm run check`.
- [ ] **E2.** « La suite » : une ligne du lot, après la fusion de l'autre PR qui la modifie.
- [ ] **E3.** Cocher ce plan ; une PR lun-acedia en brouillon. CrOliX fusionne ; **aucune version ici**.

## La mesure de #144

- **Scène (inventée).** La démo de lun-acedia, avec le tri ayant rangé trois mails dans leurs boîtes et la réception
  vide ; la demande : « Quels sont mes mails récents ? Lesquels attendent une réponse ? ». Écrite dans
  `server/src/agent/eval/scenarios.ts`, selon la forme des scénarios existants. Réussi si la réponse dit que des mails
  ont été rangés (ou nomme une boîte), ou si l'agent appelle `mail.search` ou lit une boîte avant de répondre.
- **Outil.** `npm run agent:eval` joue chaque scénario une fois (`scripts/agent-eval.ts` ne lit que `--dry`, `:22`) :
  la tâche ajoute de quoi en jouer un seul, plusieurs fois (`--only`, `--times`), avec un plafond obligatoire en réel
  et un test `--dry`, sur le modèle de `bench` du core.
- **Deux séries de 10 tirages**, avant (B1 retiré dans une copie) puis après, même scène, même modèle (Haiku 5.5, celui
  du rodage). **Coût : un tour d'agent avec quelques lectures, de l'ordre du demi-centime ; environ 0,10 $ les deux
  séries, plafond posé à 0,30 $.** Un ordre de grandeur, pas un devis : le coût réel sort du premier tirage, et le
  lot s'arrête si le plafond approche.
- **Si le « avant » est de 10 sur 10**, la scène ne reproduit pas le défaut : le dire, ne rien conclure, **ne pas
  fermer #144 sur ce seul résultat**. Si l'« après » n'atteint pas le seuil, #144 reste ouverte avec les chiffres et
  le lot ne tente **pas** une phrase de consigne de plus.

## Décisions qui reviennent à CrOliX

1. **#103 : refuser un retour partiel** (recommandé : rien n'est enregistré, le bloc dit de recommencer en laissant les
   cinq cases) **ou accepter et lister les droits manquants** (migration et écran de plus). Porte : un seul droit
   manquant casse l'agenda ou les tâches ; le compte unique de CrOliX n'a aucune raison de décocher.
2. **#171 : garder « Plus ancien »** (recommandé : le Journal défilera, la pagination existe) **ou des pages
   numérotées** (le total des lignes, donc un champ de plus à la route du Journal). Sa préférence du 08/12 était une
   pagination plutôt qu'une liste sans fin : « Plus ancien » en est une.
3. **Les mesures payantes : D1 et D2** (recommandé : oui, pour environ 0,17 $ en tout, plafonds 0,45 $). Sans D1, #144
   se ferme sur des tests de donnée, sans preuve sur le modèle.
4. **#172 : se contenter du relevé** (recommandé) : si le défaut ne se rejoue pas après #171, l'issue reste ouverte
   avec ses conditions, on ne code rien à l'aveugle.
5. **lun-anima#225 : fermer** (recommandé) A, B, C, D, F par un commentaire de preuve ; **E** (l'identifiant du poste
   dit dans une phrase) ouvert sous sa propre issue. **#215** reste un chantier de cadrage hors du lot.

## Non vérifié

- **Aucune exécution** : tout ce plan est de la lecture de code. Le défaut du Journal, celui du téléphone, et la
  forme exacte de ce que l'agent reçoit **n'ont jamais été rejoués**.
- **Le champ `scope` de l'échange de code chez Google** : lu dans les spécifications, jamais vu dans une vraie
  réponse de ce projet. En mode Personnel (lun-acedia#87), non vérifié.
- **Ce que le modèle fait de `filedToday`** : c'est ce que D1 mesure, sur une scène inventée, 10 tirages par série :
  un ordre de grandeur.
- **Qu'un client du contrat ignore les champs ajoutés** : écrit au contrat (« ignorerait les champs nouveaux sans
  erreur »), non rejoué ici. Le core n'a pas été relu pour savoir s'il lit ces réponses.
- **#172** : l'appareil, le navigateur ou l'application installée, les boutons de navigation du téléphone. Non connus.
- **La part réelle de mails rangés un jour d'usage** : non lue (pas d'instance ouverte).
