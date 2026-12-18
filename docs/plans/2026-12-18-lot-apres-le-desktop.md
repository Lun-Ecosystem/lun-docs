# Le lot d'après le desktop : le jour juste, la toux, les raccourcis. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#318.
>
> **PR qui livrent :** lun-anima#302 (A), lun-luxuria#132 (B), Lun-Ecosystem/lun-docs#319 (C et ce plan).
>
> **Source :** le relevé de la première soirée au desktop (17/12), lun-luxuria#131, et la
> [feuille jouée](2026-12-17-feuille-du-desktop.md). Issues privées : lun-anima#301,
> lun-luxuria#129, #130, #50. Le plan ne décrit que des comportements vus de l'extérieur ; fichiers, lignes et tests
> du core sont dans lun-anima#301 (commentaire « détail du lot »).
>
> **Statut :** lot validé par CrOliX le 17/12 au soir (« je valide »), dans l'ordre A, B, C, D. Plan contesté le
> 18/12 : huit objections, dont trois bloquantes, toutes intégrées (« Ce que la contestation a changé »). **Deux des
> critères annoncés le 17/12 sortent du lot**, c'est dit plus bas. Plan validé par CrOliX le 18/12 (« je valide »).
> Échéance du VIP : 31/12/2026 ; la deuxième soirée au desktop au plus tard le 23/12.
>
> **Niveau :** `niveau:standard`. Aucune migration. Aucune version dans les tâches de code (D la nomme).

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (privé, le core) | `fix/apres-le-desktop` | #301 | `niveau:standard` |
| lun-luxuria (privé) | `fix/apres-le-desktop` | #129, #130 | `niveau:standard` |
| lun-docs (public) | `docs/apres-le-desktop` | ce plan | `niveau:trivial` |
| lun-acedia | **aucune PR** (voir A) | | |

**But.** Qu'une demande née d'une phrase dite arrive au poste avec les mots de CrOliX et le jour où il les a dits ;
que la toux ne soit plus une phrase ; que F9 et les deux raccourcis marchent après la liaison, sans relancer l'exe.

## Critères de fin

1. **À la voix, le poste lit d'abord les mots de CrOliX et l'horloge du core.** Une demande née d'une phrase dite
   arrive au poste précédée, par le code seul, de la phrase telle qu'elle a été entendue, du jour et de l'heure de
   Paris où elle l'a été, et de ceci : pour un jour ou une heure, ses mots font foi. La demande écrite par le modèle
   suit, jamais remplacée ; le Journal la garde seule, comme aujourd'hui. Prouvé par des tests sans modèle.
2. **La demande du 17/12, donnée à un vrai agent de poste, rend le bon jour.** Un corpus inventé : « demain » dit un
   jeudi soir, une demande du modèle qui écrit le jeudi. Contre un Lun'Acedia de démonstration, 20 tirages avec la
   demande seule (avant), 20 avec la ligne du code derrière, 20 avec la ligne devant : l'agent rend l'agenda du
   vendredi. Chiffres dans la PR.
3. **La lettre du matin porte son jour et son heure quand elle est relue dans le fil.** Prouvé par un test sans
   modèle. **Son effet n'est pas mesuré** : c'est le correctif d'une hypothèse, jugé à l'oreille à la deuxième soirée.
4. **Après la liaison à un serveur, F9, Ctrl+Maj+L et Ctrl+Maj+M marchent sans relancer l'exe** (#129).
5. **Une toux écrite `*tousse*` est un bruit** : rien dans le fil, aucun tour ; sa voix, suspendue le temps de
   transcrire, reprend après un blanc (#130). « Mesures de cette session » affiche deux décimales au plus.
6. Tests d'abord, barrières vertes dans les trois dépôts. Les seuls appels payants sont ceux de A3, annoncés à
   CrOliX avant d'être lancés, plafond posé.

**Sortis du lot, à dire nettement.** Le 17/12, deux points étaient annoncés avec le défaut d'agenda ; la lecture du
code et la contestation les en séparent.

- **« Un poste qui répond pour un autre jour ne lui fait pas conclure que le fait n'existe pas. »** Il ne se tient que
  par une consigne, et une consigne de plus a échoué deux fois sous ce modèle. Avec le critère 1, le poste reçoit de
  quoi répondre pour le bon jour : le cas ne devrait plus se présenter. Rien d'autre n'est promis.
- **« Le bavardage ne ramène pas les cartes »** (lun-anima#97, point 5). La cause n'est pas celle du jour faux : à
  chaque tour, Natsume a sous les yeux la liste des cartes à trancher, quelle que soit la question. Y toucher, c'est
  décider de ce qu'elle voit en parlant : cela se cadre avec la personnalité, après le VIP. L'issue reste ouverte.

## Ce que le code fait aujourd'hui

Relu le 18/12 sur `main` des trois dépôts, graphe d'abord, puis les fichiers. Rien exécuté.

### Le core : ce que le soir du 17/12 a fait (lun-anima#301)

- **À l'écrit, la demande est faite des mots de CrOliX.** Le modèle cite des passages de ses messages ; le code les
  retrouve mot pour mot et les envoie. Le modèle n'écrit pas la demande (lun-anima#218, fusionné le 04/12).
- **À la voix, la demande est le texte que le modèle écrit.** Choix du même plan : une transcription écorche parfois un
  nom, le modèle la remet d'aplomb. Entre le texte du modèle et le poste, **aucun contrôle de date**. Le seul garde est
  une phrase de consigne (« reprends ses mots exacts, sans date chiffrée ni jour calculé »). Elle n'a pas tenu le
  17/12 : le modèle a écrit « demain, jeudi 17 décembre » un jeudi 17.
- **Le contrôle existe, mais seulement dans l'outil de mesure.** Une fonction y compte les dates et heures d'une demande
  qui ne sont pas dans la phrase de CrOliX (jours, mois, « demain », heures). Le service de conversation ne
  l'appelle pas.
- **Le modèle a pourtant le bon jour.** Chaque tour porte « Nous sommes le … » et « Il est … » (heure de Paris).
- **Le fil du jour garde la lettre du matin.** Le fil principal repart à 5 h ; la lettre (vers 7 h 30) y est donc
  encore le soir. Elle est rejouée comme une donnée, sans son propre jour. Les seuls repères de temps du fil sont des
  lignes d'écart, après 20 minutes de silence (« [22:17, 14 h plus tard] »). La lettre est écrite par le modèle depuis
  des faits qui disent l'heure du rendez-vous (« à 10:00 ») sans le jour.
- **Les cartes à trancher et les urgences sont dans la situation de chaque tour**, une ligne chacune, sans lien avec la
  question posée. C'est vrai pour une question de bavardage comme pour une demande.
- **Le résultat d'un poste est rendu au modèle sans la demande qui l'a produit** : il lit la réponse du poste, pas ce
  qui lui avait été demandé.

### Lun'Acedia : l'agent du poste

Il connaît le jour : sa consigne porte « Nous sommes le … , heure de Paris ». Il a répondu juste le 17/12 (« cet agenda
est celui d'aujourd'hui »). Le défaut est dans la demande reçue, pas chez lui : **aucun changement, aucune PR**, sauf si
la mesure de A3 dit le contraire (alors seulement, et ce serait dit à CrOliX).

### Ce que le code dit de l'hypothèse de la lettre rejouée

**Non contredite, non prouvée.** Le fil garde bien la lettre du matin, sans son jour ni son heure. Mais deux défauts
se sont suivis le 17/12, et un seul est établi : la demande fausse est née du texte que le modèle écrit à la voix, que
rien n'encadre (critères 1 et 2). Que la lettre ait fait dire « avant 10 h demain » dès 22 h 17, avant toute demande à
un poste, reste une hypothèse : le critère 3 lui donne sa date, sans promettre l'effet.

### Lun'Luxuria (lun-luxuria#129, #130)

- **#129, cause confirmée par lecture, non jouée.** La page se recharge à trois endroits de `src/session.svelte.ts`
  (changer de cerveau, changer d'adresse, oublier l'appareil). `src/desktop/keys.svelte.ts` tient la liste de ce que
  **cette page** a pris (`taken`, vide au départ) et ne libère que celle-là. Les raccourcis pris par la page d'avant
  restent enregistrés côté Rust, avec un rappel mort : la page neuve trouve les trois « déjà pris », la scène dit quand
  même « Disponible », et F9 ne fait rien. La capacité `allow-unregister` est accordée à la fenêtre ; `unregisterAll`
  ne l'est pas.
- **#130, cause confirmée.** `isNoise` (`src/listen/filter.ts`) écarte un texte sans lettre et une liste de phrases
  qu'invente Whisper. `*tousse*` a des lettres : il passe. Le banc de présence ne peut pas le jouer : il rejoue des sons
  et ses transcriptions n'ont pas de texte. Le test de la conversation (fausse transcription) le prouve.
- **Décimales.** L'affichage « Mesures de cette session » passe par `secs` (`src/Reglages.svelte`), qui sert aussi aux
  champs saisis et ne doit pas changer.
- **« Disponible » en mode « Touche ».** Le message d'un raccourci pris n'est que dans Réglages › Écoute
  (`keysSaid`). La scène (`src/Scene.svelte`) ne le lit pas.

## Ce qui est tranché ici

- **Solution de A : ajouter, ne jamais remplacer.** À la voix, le code fait précéder la demande du modèle d'une ligne
  qu'il écrit seul : sa phrase telle qu'entendue, le jour et l'heure de Paris où CrOliX a parlé, et « pour un jour ou
  une heure, ses mots font foi ». Le poste, qui a sa propre horloge, lit « demain » dit un jeudi avant le « jeudi »
  du modèle. C'est une donnée datée posée à côté de la demande, la voie qui a tenu le 07/12 et le 08/12.
  À l'écrit, rien ne change : la demande est déjà faite de ses mots.
- **La ligne devant, et hors du Journal** (relecture puis mesure du 18/12). La relecture a voulu que le Journal, qui
  garde les 200 premiers signes d'une demande, continue de montrer ce que le modèle a écrit, la seule part qui peut
  être fausse : la ligne est passée derrière. La mesure a tranché contre : derrière, le poste lit « dit par CrOliX le
  jeudi 17 décembre » comme la confirmation de la date. La ligne part donc devant, au poste seulement ; le Journal
  garde la demande du modèle seule, et le modèle ne relit jamais la ligne du code.
- **Alternative écartée : envoyer sa phrase seule quand le modèle écrit une date qu'il n'a pas dite** (premier jet de
  ce plan). À la voix, « et pour demain ? » partirait sans le tour d'avant, que seul le modèle avait. Et le contrôle
  de dates de l'outil de mesure se trompe sur du texte innocent (« 10 mails », « ce soir », une heure dite en toutes
  lettres) : il aurait déclenché ce repli à tort.
- **Alternative écartée : durcir la phrase de consigne.** Deux échecs sous ce modèle.
- **Alternative écartée : faire citer le modèle aussi à la voix.** Elle rouvre le choix de #218 (la transcription
  écorchée) et change la forme de l'outil, donc la consigne mise en cache et les mesures du premier mot.
- **Le Journal montre ce qui est parti**, la ligne comprise : c'est ce que le poste a lu.
- **La mesure porte sur le poste, pas sur le modèle du core.** Le défaut n'a été vu qu'une fois : trente tirages de
  la conversation n'en montreraient peut-être aucun, et faire jouer un tour à la voix à l'outil de mesure coûterait
  autant que le correctif. La demande fausse est donc donnée telle quelle au vrai agent du poste, avant et après.
- **#129 : libérer au départ de la page, une combinaison à la fois.** Avant d'enregistrer, la page libère chacune des
  trois combinaisons courantes par son propre appel, et ignore l'erreur d'une combinaison jamais prise : un appel
  groupé peut tout laisser pris si une seule ne l'était pas. Alternative écartée : ne plus recharger, trois
  enchaînements à refaire pour un défaut d'une dizaine de lignes.
- **#130 : la forme, pas une liste de mots.** Bruit : un texte fait seulement d'annotations entre astérisques,
  parenthèses ou crochets (`*tousse*`, `(rires)`, `[Musique]`, plusieurs de suite). Une phrase qui mêle annotation et
  mots passe. Un « (oui) » seul est un bruit : Whisper ne met pas de parenthèses autour d'une parole.
- **« Disponible » sans F9 : une inbox, pas ce lot.** Le cas n'arrive plus qu'avec un vrai conflit avec une autre
  appli une fois #129 réglé ; c'est une ligne de plus sur la scène, donc un choix d'écran à faire par CrOliX.

## Ce que la contestation a changé

1. Le repli « sa phrase seule » perdait le tour d'avant à la voix : remplacé par l'ajout (bloquant).
2. Le contrôle de dates de l'outil de mesure a de vrais faux positifs et ne voit pas une date omise : il ne sert plus
   à rien dans le service (bloquant).
3. Deux critères étaient écrits pour sortir du lot sans le dire : ils en sortent ouvertement (bloquant).
4. La mesure : plus d'outil étendu, plus de séries de trente sur un défaut vu une fois ; une mesure courte sur le poste.
5. #129 : libération une à une, et un repli pour la soirée (« Le calendrier »).
6. #130 : la voix est suspendue avant le filtre, donc un blanc reste ; le critère le dit. « (oui) » est tranché.
7. La ligne ajoutée change ce que le Journal affiche et pèse dans la borne de 4 000 signes : tests de A1.
8. Le calendrier casse par la version, pas par le code : B part le premier.

## Les tâches

Une PR en brouillon par dépôt, jamais empilées. Tests d'abord (agent testeur), puis le code, relecture après chaque
tâche. Les agents tournent sous Sonnet. **A et B sont indépendants et partent en parallèle** ; C est de la
documentation, dans la PR de ce plan.

### A. Le core (lun-anima#301) : le détail est dans l'issue, commentaire « détail du lot »

- [x] **A1. Les tests, sans modèle (testeur).** Un tour dit : ce qui part au poste est la ligne (jour, heure de Paris,
  phrase entendue, « ses mots font foi »), puis la demande du modèle, entière. Le Journal montre ce qui est parti.
  Une phrase dite qui porte des guillemets ou un retour à la ligne ne casse pas la ligne. La somme au-delà de 4 000
  signes : même refus qu'à l'écrit, rien n'est envoyé. Une réponse dite à une question ouverte d'un poste : même
  ligne, au moment de la réponse. Un tour écrit : inchangé, les tests existants restent verts tels quels. La lettre
  du matin relue dans le fil porte son jour et son heure. Ces tests échouent avant A2.
- [x] **A2. Le code (dev-core).** La ligne devant la demande dite, hors du Journal ; le jour et l'heure devant la
  lettre relue. Aucun changement de contrat : le poste reçoit du texte. Exclu : la consigne, la forme de l'outil, le chemin écrit, le
  contrôle de dates de l'outil de mesure.
- [x] **A3. La mesure sur le poste (testeur).** Corpus inventé, agenda de démonstration avec un conflit le vendredi.
  20 tirages de la demande fausse seule, 20 avec la ligne derrière, 20 avec la ligne devant, contre un Lun'Acedia de
  démonstration. Rendre : le nombre de réponses qui portent sur le vendredi, et la lecture des cas douteux, jamais un
  compte seul. **Coût annoncé à CrOliX avant de lancer, plafond posé** : soixante tours d'agent de poste, à chiffrer
  par le testeur avant le premier appel (ordre de grandeur attendu : moins de 0,50 $). Si l'« après » ne fait pas
  mieux que l'« avant », le dire et s'arrêter : le plan se rouvre.
- [x] **A4.** Barrières vertes du core, relecture, chiffres de A3 dans la PR.

**La mesure, le 18/12.** Le vrai agent d'un Lun'Acedia 0.9.0 de démonstration, agenda inventé, la demande fausse du
17/12, 20 tirages par texte ; compté sur le jour que l'agent lit dans l'agenda, chaque réponse relue.

| Texte confié | Lit le vendredi et rend le conflit | Lit le jeudi seul |
|---|---|---|
| La demande seule (avant) | 1 | 19 |
| La ligne du code devant | 17 | 3 |
| La ligne du code derrière | 0 | 20 |

Le défaut est fortement réduit, pas supprimé : dans les 3 fautes, l'agent suit la date écrite par le modèle et note
seulement que « demain » serait le vendredi. Coût : 0,14 $ (estimé 0,10 $, plafond 0,20 $).

### B. Le corps, une seule PR (lun-luxuria)

- [x] **B1. #129 (testeur puis dev-luxuria).** Test : un faux greffon qui refuse une combinaison déjà prise tant
  qu'elle n'est pas libérée, et dont la libération groupée échoue en entier si une seule n'était pas prise ; une
  première page prend les trois, une seconde page (même session recréée) doit les reprendre, et son rappel doit
  répondre ; même chose quand F9 n'était pas prise. Le test échoue aujourd'hui. Correctif : au départ de la page,
  libérer chaque combinaison courante par son propre appel, erreur ignorée, puis enregistrer.
  `src/desktop/keys.svelte.ts` seulement ; aucune capacité de plus.
- [x] **B2. #130.** Tests de `isNoise` : `*tousse*`, `(rires)`, `[Musique]`, `*tousse* *tousse*`, avec majuscules,
  accents et espaces, et « (oui) » seul sont du bruit ; « *tousse* oui d'accord » et « Oui (enfin) » ne le sont pas.
  Test de la conversation (fausse transcription, `src/conversation.test.ts`, près du test de la toux) : un tour qui
  transcrit `*tousse*` n'envoie rien, n'entre pas dans le fil, et sa voix suspendue reprend. Puis la forme dans
  `isNoise`. Pas de scénario du banc : il rejoue des sons, pas des textes (voir « Non vérifié » pour le rejeu au
  desktop).
- [x] **B3. Décimales.** « Mesures de cette session » : médiane et dernier tour à deux décimales au plus, virgule.
  Test sur 3 130,4000000059604 ms. Les champs saisis (`secs`) ne changent pas.
- [x] **B4. Une inbox, pas de code :** « Disponible » sans F9 pris, ouverte à la fin du lot avec le relevé de #131.
- [ ] Barrières vertes de lun-luxuria, dont les tests Rust si le dossier `src-tauri` est touché (il ne l'est pas).

### C. lun-docs, dans la PR de ce plan

- [x] **C1. Discord sort des gestes bloquants** (geste 12). Le registre Windows du micro ne note plus rien sur le poste
  depuis le 07/11, pour aucune appli (lun-luxuria#50, 17/12) : la détection est à refaire autrement, **après le VIP**.
  La promesse 3 de `vision.md` ne promet que la sourdine et l'absence, qui tiennent (gestes 8, 9, 11). **Aucune ligne
  de `vision.md` ne change.** La feuille du 17/12 et « la suite » le disent dans la même PR.
- [x] **C2. La feuille de la deuxième soirée** (section suivante), reprise telle quelle dans la PR.
- [x] **C3. Le délai, sans code** (section suivante).
- [x] `npm run check` de lun-docs vert (aucune adresse interne, aucun chemin du core).

## La deuxième soirée au desktop (au plus tard le 23/12)

Une seule étape par message en recette. Rien ne se corrige le soir même : un écart devient une issue.

- [ ] Exe reconstruit depuis `main` avec le correctif de B (la seule étape au terminal).
- [ ] **Redémarrer le poste** : les anciennes tâches de novembre ne repartent pas, les ports sont libres (case
  restée ouverte de la feuille du 17/12).
- [ ] **Liaison puis raccourcis** : relier à un serveur, changer l'adresse, puis F9, Ctrl+Maj+L, Ctrl+Maj+M sans
  relancer l'exe (critère 4).
- [ ] **Geste 10** : une parole spontanée coupée au bouton ; la sourdine, puis le retour. Elle ne reparle pas d'une
  parole jamais entendue.
- [ ] **Geste 1, les vingt tours**, après la mesure du délai ci-dessous. Noter la touche ou le micro ouvert, les
  réglages (« Normal », 0,7 s de silence), et lire la médiane dans « Mesures de cette session ».
- [ ] **La toux, puis une phrase juste après** (geste 7) : la voix reprend sa phrase, le blanc est noté, rien dans le
  fil.
- [ ] **« Qu'est-ce que j'ai demain ? » à la voix**, le soir, **si la version du core est en service** : au Journal,
  la demande reste celle du modèle, sans la ligne du code ; la réponse parle du lendemain et ne ramène pas une
  affaire du matin (critères 1 à 3 à l'oreille).

**Le délai : un seul levier.** Le temps part dans la transcription (1,3 à 1,9 s contre 0,55 s le 07/11) : une part du
modèle de whisper-server déborde de la carte graphique en mémoire vive. À mesurer sur les vingt tours : faire tenir
Whisper entier sur la carte. Ordre de lancement (la transcription d'abord), applications gourmandes fermées (iCUE,
Wallpaper Engine) ; si ça déborde encore, **la voix sans RVC pour la mesure**. Repères : 3,4 s le 10/11, 3,13 s (quatre
tours) le 17/12, cible 2,5 s. **Aucun changement de modèle de transcription dans ce lot.**

## D. La sortie du lot : la version suivante

Après le 21/12 (quarantaine npm de sept jours) : le core avec Hono 4.13.27 et le correctif de A ; l'exe de Lun'Luxuria
reconstruit au desktop avec B. Pas de version pour tester : preuves en local, versions par lots. La version et son
déploiement sont une décision de CrOliX, hors des tâches de code.

## Le calendrier

Ce qui casse en premier est la version, pas le code : le 22 et le 23/12 portent la version, son déploiement (clé
chargée par CrOliX, chez lui) et l'exe reconstruit.

- **B d'abord** : il ne dépend d'aucun déploiement. Fusionné, il suffit à reconstruire l'exe pour la soirée.
- **A fusionné le 21/12 au plus tard**, pour une version du core le 22. S'il n'est pas en service le 23, la soirée se
  joue sans la dernière étape (« demain » à la voix), qui attend la version : c'est dit à CrOliX avant la soirée.
- **Si #129 résiste sur l'exe réel** : le geste connu du 17/12 reste (quitter puis relancer l'exe après un changement
  de serveur). Le corps est déjà relié : le cas ne revient qu'à un changement d'adresse. Une issue, pas un arrêt.

## Hors du lot

- La personnalité et ses règles : renvoi à l'étude d'OpenAmika (CrOliX, le 17/12). Les cartes qui reviennent dans
  le bavardage (lun-anima#97, point 5) se cadrent avec elle.
- La langue de la voix (un modèle RVC anglais qui parle français).
- La détection de Discord, à refaire autrement après le VIP.
- Le fil en avance sur la voix (geste 8).
- Les erreurs de transcription relevées (« sans viande », « un chat »).
- Le confort de la feuille (appel repris, accueil en sourdine, préréglages, démarrage avec Windows).
- Les étapes 5 à 7 de l'axe assistant.
- Un changement de modèle de transcription ; une consigne de plus au modèle.

## Non vérifié

- **Aucune exécution** : tout ce plan est de la lecture de code.
- **Le tour du 17/12 était-il à la voix ?** Le relevé le dit (soirée à la voix) ; le fil de 22 h 17 à 22 h 36 n'a pas
  été relu. À l'écrit, le modèle n'écrit pas la demande : une date fausse n'aurait pas pu y naître de cette façon.
- **Le texte de la lettre du matin du 17/12** n'est pas relu : on ne sait pas si elle dit « aujourd'hui ».
- **#129 : le comportement du greffon Rust** quand une page libère une combinaison prise par la page d'avant. Lu dans le
  code de la page, pas joué ; seul le desktop (exe réel) le prouve, d'où l'étape de la deuxième soirée.
- **#130 : ce que Whisper écrit d'autre** (rire, soupir, musique) : la forme couvre les annotations entre `*`, `()` et
  `[]`, rien d'autre. Le geste est rejoué au desktop.
- **Le premier mot du core sur le NAS** (et le coût de la soirée) n'ont pas été relevés le 17/12.
- **Ce que l'agent du poste fait de deux jours qui se contredisent** (ses mots, puis le texte du modèle) : c'est ce
  que A3 mesure. Rien ne le garantit avant.
- **Les tests existants de la chaîne** qui comparent la demande reçue mot pour mot à la voix : non relus, A1 les
  trouve.
- **La libération groupée du greffon** sur une liste en partie enregistrée : non lue jusqu'au bout, d'où la
  libération une à une.
- **Les mesures sont celles d'un modèle**, d'un corpus inventé, de 20 tirages : un ordre de grandeur, pas une preuve.
