# Le lot « les points de tension de l'assistant ». Plan

> **Livré par :** lun-acedia#186 (le code) et Lun-Ecosystem/lun-docs#329 (ce plan, la ligne du contrat).
>
> **Issues :** lun-acedia#144, #131, #104, #171. Relevée sans correctif : lun-acedia#172. Sorties du lot après
> contestation : lun-acedia#103, et les trois issues du core relues (lun-anima#225, #220, #215). Chapeau :
> Lun-Ecosystem/lun-docs#324.
>
> **Source :** la décision de CrOliX du 18/12 ([le point d'étape](2026-12-18-point-d-etape-recadrage.md), sections 4,
> 6 et 7) : retirer ce qui gênerait le plus la semaine d'usage relevée du 24 au 31/12, pour le critère du VIP de
> `vision.md` (« utilisable de bout en bout sur une semaine sans point de tension »). Sa consigne : un lot de
> correctifs reste court et borné.
>
> **Cadre :** CrOliX est hors de chez lui. Toute preuve se fait en local, sans le NAS ni le desktop. Aucune version,
> aucun déploiement. Une mesure contre un vrai modèle est payante : chiffrée plus bas, annoncée avant d'être lancée.
>
> **Niveau :** `niveau:standard`. **PR :** une en brouillon par dépôt : lun-acedia et lun-docs. Aucune PR du core.
> **État :** contesté le 18/12 (section « Contestation »), **validé par CrOliX le 18/12** (« je valide »).

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-acedia (code fermé) | `fix/lot-tension-assistant` | #144, #131, #104, #171 | `niveau:standard` |
| lun-docs (public) | `docs/lot-tension-assistant` | ce plan, une ligne de contrat | `niveau:trivial` |

**But.** Quatre défauts qui se verraient dans une semaine d'usage : l'assistant ne dit plus « aucun mail » quand le
tri les a rangés ; une lecture des non lus dit si elle a tout vu ; le bloc « Compte Google » ne dit plus « Connecté »
quand Google a refusé le renouvellement ; le Journal défile.

## Critères de fin

1. **#144, la donnée.** Une lecture de la réception, alors que le tri a rangé des mails aujourd'hui, reçoit dans la
   réponse de l'outil le nombre de mails rangés, le même que celui de l'écran ; la description de l'outil dit ce que
   la réception ne contient pas. Prouvé par des tests.
2. **#144, la mesure** (payante). Sur une scène inventée où le tri a vidé la réception : la part des tirages dont la
   réponse dit que des mails ont été rangés et ne dit pas « aucun mail », avant et après, vingt tirages par série.
   Le critère ne promet pas que le modèle ne se trompe plus jamais.
3. **#131.** `mail.list` avec `unread` dit aussi si le cache tient toute la boîte (`complete`). Sans `unread`, la
   réponse ne change pas d'un octet, et celle des écrans non plus. Prouvé par des tests.
4. **#104.** Un renouvellement refusé par Google se voit : le bloc « Compte Google » dit « À reconnecter » et porte
   un bouton qui relance la connexion, sans passer par « Déconnecter ». Tests (serveur et écran), puis le navigateur
   à 390 px.
5. **#171.** Le Journal défile à 390 px et à 1280 px avec 120 lignes ; « Plus ancien » reste atteignable ; les autres
   écrans n'ont pas bougé aux deux largeurs. Le défaut est **rejoué avant d'être corrigé**.
6. **#172.** Relevée pendant ce même passage au navigateur, sans correctif : l'issue reçoit ce qui a été vu.
7. Tests d'abord, vus rouges. Barrières vertes. Un seul appel payant : la mesure de #144.

## Ce que le code fait aujourd'hui

Relu le 18/12 sur `main` de lun-acedia, graphe d'abord, puis les fichiers. Aucune ligne n'a été exécutée.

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

### #171 et #172 : le défilement

- **Une pagination existe déjà** : « Plus ancien » charge la page suivante avec un curseur
  (`views/src/lib/mail/Journal.svelte:117-129`, `:326-332`). Ce qui manque est le défilement.
- **La cause lue.** `.journal` est une section en `flex: 1` + `overflow-y: auto` (`Journal.svelte:263-270`). Son parent
  `.lieu` est un bloc de hauteur 100 % (`app/src/App.svelte:310-313`), pas un conteneur flex, dans un `main` en
  `overflow: hidden` (`app/src/shell/Shell.svelte:371-375`). Le `flex: 1` n'agit donc pas : la section grandit avec sa
  liste, ne défile jamais, et le `main` coupe le reste. Les autres écrans mettent `height: 100%` (`Mailbox.svelte:654`,
  `Pending.svelte:733`, `Settings.svelte:419`, `Agenda.svelte:372`). **Lu dans le CSS, jamais rejoué** dans un
  navigateur : c'est la première chose que le lot fait (tâche A4).
- **#172 n'est pas expliqué par la lecture.** La coque est à `100dvh` en `overflow: hidden`
  (`Shell.svelte:262-267`), la barre de navigation ajoute la marge de sécurité du bas
  (`views/src/lib/ui/BottomNav.svelte:38-39`), la page déclare `viewport-fit=cover` (`app/index.html:5`). Rien dans ce
  code ne produit une barre globale ni une barre qui passe sous les boutons du téléphone. Le défaut pourrait être
  celui du Journal (une seconde barre venue d'un écran qui déborde), ou dépendre de l'appareil (navigateur ou
  application installée, boutons de navigation à trois touches). **Non rejoué.**

## Ce qui est tranché ici

1. **#144 : donner la donnée, pas une règle.** Un champ `filedToday` sur la première page de la réception, seulement
   s'il est plus grand que zéro, et un fait dans la description de l'outil. Aucune phrase dans la consigne de
   l'agent : sous ce modèle une règle de plus échoue souvent, la bonne donnée tient. Le nombre est celui que l'écran
   montre déjà : il compte la journée civile de Paris. Juste après minuit il retombe à zéro : limite acceptée, dite.
2. **#131 : `complete`, pas un autre mode de lecture.** La réponse dit si le cache est complet ; la description dit
   ce que « faux » veut dire (le cache peut ne pas tout tenir). Le lecteur de ce champ est l'agent du poste. Aucune
   mesure : prouvé par des tests seulement, c'est dit dans les limites.
3. **#104 : un champ `reauth` au statut, un bouton sur le bloc.** Le badge passe à « À reconnecter », une ligne
   « Reconnecter » ouvre la page de Google comme « Connecter ». L'état s'efface seul au retour. Aucune migration.
   **Pourquoi il reste dans le lot :** selon le mode du projet Google, les jetons expirent au bout de sept jours
   (`docs/brancher-google.md`) : un refus dans la semaine d'usage est plausible, et l'assistant deviendrait aveugle
   sans que rien le dise.
4. **#171 : réparer le défilement, garder « Plus ancien ».** La pagination existe déjà. Pas de pages numérotées.
5. **Aucune migration, aucun comportement existant du contrat changé.** Deux champs facultatifs sur la réponse de
   `mail.list`, une ligne dans `standards/contrat-satellite.md`.

## Hors du lot

- **lun-acedia#103** (un consentement partiel) : jamais vu avec un vrai compte, et comparer les droits rendus par
  Google sans avoir lu une vraie réponse pourrait refuser une connexion valide, la seule porte de l'application.
  Elle reste ouverte, avec ce constat.
- **lun-acedia#172** : non expliquée par la lecture du code. Relevée, pas corrigée.
- **Les issues du core** relues pour ce lot (lun-anima#225, #220, #215) : leur état relu est en commentaire de
  chacune, privé. Aucune ne se ferme ici ; la mesure de #220 se décide à part.
- Une version, un déploiement ; une vue « tout » au catalogue ; des pages numérotées ; lun-acedia#124.

## Les tâches

Tests d'abord (`lun:testeur`), vus rouges ; puis le code ; relecture (`lun:reviewer`) après chaque tâche. Agents sous
Sonnet. Trois chaînes de fichiers disjoints, en parallèle : S (#144, #131), G (#104), J (#171).

- [x] **A1 (S). Tests de `complete`.** `server/src/contract/catalog.test.ts` : cache sans marque de complétude,
  `unread` répond `complete: false` ; après une synchronisation qui tient toute la boîte, `true`. Garde : sans
  `unread`, aucun champ de plus.
- [x] **A2 (S). Tests de `filedToday`.** Même fichier : deux mails rangés aujourd'hui, réception vide : `filedToday: 2`
  sur la première page. Gardes : zéro rangé, une page suivante, une boîte, un rangement annulé, un rangement d'hier :
  pas de champ ; la description contient le fait sur la réception ; le test de parité du contrat reste vert, et la
  réponse de la route des écrans est comparée à celle d'avant.
- [x] **A3 (G). Tests de #104.** `server/src/google/oauth.test.ts` : jetons présents et renouvellement refusé : le
  statut répond `connected: true, reauth: true` ; un consentement réussi l'efface. `views/src/lib/settings/
  Settings.test.ts` : le bloc dit « À reconnecter », porte « Reconnecter », garde « Déconnecter ».
- [x] **A4 (J). Le relevé du navigateur, avant tout code.** La démo avec un Journal de 120 lignes inventées, à
  390 px puis à 1280 px : la hauteur de la section contre celle de la page, le nombre de barres de défilement, la
  position de la barre de navigation. Même relevé sur les réglages, les mails, l'agenda et les tâches (#172).
  **Si le défaut du Journal ne se rejoue pas, B3 ne part pas.**
- [x] **B1 (S, après A1 et A2).** Les deux champs dans la réponse de `mail.list`, les deux faits dans la description
  de l'outil. `listMail` et la route des écrans ne changent pas.
- [x] **B2 (G, après A3).** `reauth` au statut ; le badge et la ligne « Reconnecter » ; la liste des thèmes ; la
  phrase de `docs/brancher-google.md`. Cible de geste de 44 px à 390 px.
- [x] **B3 (J, après A4).** Le défilement du Journal, puis le même relevé qu'en A4, aux deux largeurs, tous écrans.
- [x] **C1. Le navigateur.** Le Journal défile, « Plus ancien » est atteignable ; le bloc Google en état « À
  reconnecter » ; captures à 390 px, sans compte ni donnée réels.
- [x] **D1. La mesure de #144**, après B1 et après l'accord de CrOliX sur son coût. Jouée le 18/12 sur Haiku 5.5 :
  **0 réussi sur 20 avant, 20 sur 20 après**, les quarante réponses relues, 0,075 $. L'« avant » rejoue le défaut
  (« ta boîte de réception est vide », sans un mot du tri) ; l'« après » dit chaque fois ce que le tri a rangé.
- [ ] **E1. lun-docs.** La ligne du contrat (faite) ; ce plan coché (fait) ; une ligne dans « la suite » à la fusion.

## La mesure de #144

- **Scène inventée :** la démo, le tri ayant rangé trois mails, la réception vide ; « J'ai des mails ? ». Réussi si
  la réponse dit que des mails ont été rangés par le tri **et** ne dit pas qu'il n'y a aucun mail.
- **Outil :** `npm run agent:eval` ne joue chaque scénario qu'une fois ; la tâche lui ajoute de quoi en jouer un
  seul, plusieurs fois, avec un plafond obligatoire.
- **Deux séries de vingt tirages**, avant et après, même modèle (Haiku 5.5, celui du rodage). Ordre de grandeur :
  0,20 $, plafond 0,40 $ ; le coût réel sort du premier tirage et sera annoncé avant la suite.
- **Lecture :** un écart de moins de six tirages sur vingt ne conclut rien. Si l'« avant » réussit déjà, la scène ne
  rejoue pas le défaut : #144 reste ouverte. Si l'« après » échoue, #144 reste ouverte avec ses chiffres, et le lot
  n'ajoute **pas** une phrase de consigne.

## Contestation

Attaqué le 18/12. Intégré : le lot réduit (#103 et les issues du core sortent, #172 n'est que relevée, une seule
mesure) ; le relevé du navigateur bloquant avant le correctif du Journal, aux deux largeurs ; la mesure à vingt
tirages avec un critère strict ; le jour que compte `filedToday` ; aucune décision technique posée à CrOliX.
Réfuté : sortir #104. Elle ne dépend pas d'une case décochée, mais de l'expiration des jetons, que le mode du projet
Google peut ramener à sept jours.

## Limites

- **Aucune exécution** dans ce plan : le défaut du Journal et ce que l'agent reçoit n'ont pas été rejoués.
- **#131 n'a pas de mesure** : rien ne prouve que le modèle dira « je n'ai pas tout vu » sur `complete: false`.
- **#104 :** l'état refusé est posé par le service dans la démo, jamais produit par un vrai refus de Google ; le
  mode du projet Google de l'instance n'a pas été relu.
- **`filedToday`** compte les rangements du journal du tri sur la journée de Paris : le même chiffre que l'écran,
  avec les mêmes limites.
