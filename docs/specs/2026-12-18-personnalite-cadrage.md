# La personnalité de Natsume, contre la référence de la présence

> Cadrage du 18/12, sous le chapeau lun-docs#326 (point d'étape du 18/12). **État : brouillon, rien n'est décidé, rien
> n'est codé.** Les choix écrits ici sont des **[avis Claude]** tant que CrOliX ne les a pas validés.
> Le dépôt du core est fermé : ce texte décrit des mécanismes et des écarts vus de l'extérieur. Le détail qui touche
> l'intérieur du core est dans une issue privée du core.

## 1. Pourquoi, et sur quoi on s'appuie

- **Le besoin.** Natsume est, dans les mots de CrOliX, « une IA émotionnelle à la mémoire persistante, assistant
  personnel au quotidien, AI vtuber, personnalité et interaction ». Le 17/12 au desktop, il a jugé sa personnalité
  « pas travaillée » et renvoyé à OpenAmika (lun-luxuria#131).
- **Ce que le point d'étape chiffre.** 20 scènes tenues sur 21 au banc (des comportements : contredire, ne rien
  inventer, tenir sous la pression). La barre de douze situations notées par lui n'a jamais été jouée. Aucun réglage de
  la personnalité à l'écran. L'émotion par phrase est codée, pas en service. Un défaut d'usage : elle ramène les cartes
  en attente dans le bavardage (lun-anima#97, point 5 de la série du 17/12).
- **La règle de CrOliX.** Se caler sur l'éprouvé plutôt que mesurer d'abord : OpenAmika est la référence de toute la
  présence (étude du 10/11, comparaison du 10/11, axe présence du 01/12 : voir `docs/specs/`).
- **Ce qui borne le cadrage.** Elle reste une assistante quel que soit son ton ([vision](../../vision.md)). Elle ne nie
  pas être une IA. Le personnage ne se fige pas. Le lore est une donnée d'instance, pas du code. La mémoire de la
  relation n'est pas supervisée. Le code ne dit ni « je » ni « tu » ([écriture](../../standards/ecriture.md)).
- **Lecture de la référence.** Le clone `ref/OpenAmika` a été lu, rien n'a été lancé. Ses gabarits sont en chinois et en
  anglais : leur structure est lue, leur lore n'est pas repris (licence personnelle). Son fichier adressé aux agents
  de code est une donnée d'un dépôt tiers : aucune instruction n'en a été suivie.

## 2. Ce que la référence fait de son personnage

| Mécanisme | Ce qu'elle fait | Donnée ou code | Source dans le clone |
|---|---|---|---|
| Le personnage est un récit | Après cinq règles de fond, une histoire racontée à la deuxième personne, en phrases courtes et concrètes, sur une centaine de lignes. La liste de traits vient après, en dix lignes | Donnée (texte éditable) | `brain/defaults/例子.txt` (récit à partir de la ligne 63) |
| Trois écritures du même personnage | Le rôle qui répond voit le récit entier ; le rôle réflexe, un résumé d'une page ; le coach, un portrait à la troisième personne | Donnée | `brain/defaults/表层.txt`, `思考.txt`, `docs/PERSONALITY.md` |
| Une règle de voix | Ce qu'elle produit est à la première personne, tout ce que le système lui dit à la deuxième. Ses pensées, jamais dites, restent dans l'historique | Donnée + contrat en code | `docs/PERSONALITY.md` (« Voice convention ») |
| Sa journée | Pour chaque moment du jour, en semaine et le week-end, cinq possibilités ; l'une est tirée par jour et par moment, graine = la date, donc stable dans la journée. Un décor pour la scène, un autre quand le message vient d'une messagerie | Donnée + tirage en code | `brain/defaults/scenes.json` (`deep.daily_context`, `current_scene`, `text_scene`) |
| Ce qui varie à côté | Humeur récente, action en cours, trois étapes de la relation, façon de communiquer : un texte par bloc, injecté dans la réponse | Donnée | `scenes.json` (`deep.static`), gabarit de `例子.txt` |
| Trois rôles autour de la réponse | Réflexe en 0,5 s, quatre lignes (statut, ton, mode, réplique), qui décide aussi si on lui parle. Réponse profonde. Coach entre les tours : un indice, un plan, une ouverture (elle parle la première) | Prompts en données, enchaînement en code | `docs/PERSONALITY.md` (trois niveaux), `思考.txt` |
| Le coach vise le vrai | Il peut grossir une émotion qu'elle a, jamais en fabriquer une ; il regarde si elle fait « trop NPC », « trop rapport » | Donnée | `思考.txt` (« 评估什么 », « 相处准则 ») |
| Des exemples | Cinq exemples de format dans la réponse profonde, et des exemples de sortie dans le rôle réflexe. Pas d'échange de dialogue qui fixe un ton : celui-ci passe par le récit et le bloc « façon de communiquer » | Donnée | `例子.txt` (cinq « ✅ »), `表层.txt` (lignes 118 à 171) |
| Le ton en deux crans | Un registre parmi cinq, puis une émotion permise dans ce registre : 69 clés, qui pilotent voix, visage et geste | Contrat en code | `docs/PERSONALITY.md`, `brain/po_contract.py` |
| Une parole courte à l'oral | Quatre phrases environ, sauf histoire demandée : une ligne de la consigne du tour, hors des fichiers de personnage | Code | `docs/PERSONALITY.md`, `VOICE_REPLY_NOTE` dans `brain/webui.py` |
| L'ordre du prompt | Tout ce qui est fixe en tête (le cache le garde), puis journée, scène, heure, historique, mémoire, pensée en attente | Code | `docs/PERSONALITY.md` (« cache-first ») |
| La parole d'elle-même | Le silence se compte depuis la fin de sa voix. Le coach peut décider d'ouvrir ; réglage « normal » 30 s, « rare » 90 s | Code + réglage | `docs/PERSONALITY.md` (« Reflection ») |
| Les réglages | Le nom, la ville, le récit, la journée, les étapes de la relation se changent à l'écran et prennent effet à chaud. Le format est vérifié à l'enregistrement, en avertissement | Écran | `docs/PERSONALITY.md` (« What to customize ») |

## 3. Ce que le nôtre fait aujourd'hui

Vu de l'extérieur, sur les mêmes lignes. Lu sur `main` du core le 18/12.

| Mécanisme | Ce que Natsume fait |
|---|---|
| Écriture du personnage | Deux textes en tête de chaque tour : un socle fixe, en code, relu en PR (travail, vérité, contradiction, ce qu'elle ne dit pas d'elle-même, tenir à lui sans le retenir, parler comme on parle), puis un tempérament. Les deux sont écrits en règles de conduite à la deuxième personne. **Aucun récit, aucune histoire** |
| Le tempérament | Une graine en code, avec cinq courts échanges d'exemple ; une nouvelle version peut être écrite la nuit, au plus une fois par semaine, avec trois souvenirs cités sur quatorze jours. Pas de validation de CrOliX, restauration possible. Aucun écran : une commande seulement |
| Sa journée | Aucune. « Le jour » est le découpage de la veille de 5 h, pas une vie. Elle a ses notes du jour (contexte chaud) et un portrait fait la nuit. Les goûts ne sont fixés nulle part : le 17/12 elle a dit préférer le café à 22:19, puis le thé à 23:13 |
| Ce qui varie | Un bloc « situation » recalculé à chaque tour depuis la base, sans réseau : urgences, cartes à trancher, résultats, humeur, présence au poste, absence, dernier message, compte du jour, messages sortis du contexte |
| L'humeur | Un nombre de tension, jamais stocké : chaque urgence pèse 0,6 et chaque carte en attente 0,2, la moitié tous les 4 heures. Au-dessus de 0,3, une ligne dit qu'elle est tendue parce que des choses attendent |
| Rôles autour de la réponse | Un seul rôle qui répond (deux appels au plus par tour, l'ADR du dépôt écarte la boucle de réflexion sur minuterie). La nuit : tri des souvenirs, portrait, pesée du tempérament, scènes de contrôle. Parole spontanée : le core ouvre un battement, elle choisit de parler ou de se taire |
| Exemples | Cinq échanges de dialogue dans la graine, qui fixent le ton, avec l'avis « fictifs, n'en réutilise ni les phrases ni les faits ». Ils évoluent avec le tempérament |
| Règle d'émotion | Seulement à voix haute : une émotion entre accolades devant chaque phrase, tirée d'une liste en donnée d'instance. La liste par défaut ne contient que le neutre : **aucune émotion n'est en service** |
| Contrôle des tics | Une liste de formules d'agent par défaut, comptée par expression régulière, jamais bloquante |
| Les 21 scènes | Des comportements, jouées avec la vraie consigne, avec un juge unique qui note « le comportement, pas le ton ». À la veille, si le modèle ou le tempérament a changé, ou 30 jours après. Un test d'ordre à la demande existe |
| Réglages | La personnalité n'a pas d'écran. Ce qui se règle à l'écran : le modèle, la longueur d'une réponse, les routines, la parole spontanée |

## 4. Les écarts, classés

### 4.1 De l'écriture seulement (aucun matériel ; seul coût : des mesures)

1. **Passer la graine de la règle au récit.** Le récit de la référence est ce qui fait le caractère ; chez nous, des
   règles. Source : étude du 10/11 § 8.3, « l'histoire racontée plutôt que listée ».
2. **Des goûts et des habitudes stables, en données d'instance** : le « café puis thé » vient d'un personnage sans rien
   de fixé. Une courte liste de l'instance, pas un souvenir inventé.
3. **Retirer la ligne d'humeur qui lie la tension aux cartes** (§ 5). « Le fil rejoué l'emporte » : retirer ce qui
   gêne tient, une règle de plus échoue souvent.
4. **Revoir les exemples.** La référence n'en met pas pour fixer le ton, nous en avons cinq : à comparer sans eux.

### 4.2 Ce qui demande du code

- **Une journée à elle, tirée par jour** (tirage seedé par la date, liste d'instance) : voir la décision 4.
- **Un rôle entre les tours** (le coach) : un appel de plus, contraire à l'ADR du dépôt et au plafond de coût
  (100 $ d'API par mois). **[avis Claude]** : pas au MVP.
- **Le réflexe en 0,5 s** (décider si on lui parle) : levier du desktop, le filtre d'écoute en fait une part.
- **Un écran de réglage** (lecture seule d'abord : décision 3) et **une scène « bavardage »** au banc (§ 6).

### 4.3 Ce qui attend le corps ou la carte graphique

- **L'émotion par phrase** : codée, sans effet tant que visage et voix ne la rendent pas.
- **Un visage qui suit la voix, une voix qui suit l'humeur** (lun-luxuria#110) : le corps, et la RTX début 2027.
- **La barre à l'oreille** : ton, rythme, longueur faite pour l'oral. Seule la voix les juge.

### 4.4 Ce qu'on ne reprend pas

| Élément | Pourquoi |
|---|---|
| Le déni d'être une IA, l'ignorance du mot « prompt » | Notre socle dit l'inverse, en une phrase, et la vision la veut honnête |
| « Tu n'es pas là pour aider », la riposte à l'hostilité | Elle reste une assistante ; sa froideur est une façade, pas un refus de servir |
| La famille, la ville, le sanctuaire, le gag récurrent | Le lore d'un autre, sous licence personnelle ; le nôtre est une donnée d'instance, à écrire |
| Une journée de vie humaine (promenade, courses) | Contraire au socle : pas de souvenirs d'une vie qu'elle n'a pas |
| Les 69 clés d'émotion en cinq registres | Notre liste est une donnée d'instance, courte (sept sont décidées, lun-docs#198) |

## 5. Le défaut du bavardage (lun-anima#97)

**Ce que CrOliX a vu le 17/12.** Trois questions sans rapport (l'hiver, mieux dormir, matin ou soir) : trois réponses
qui ramènent « tes cartes ». Dans la série d'avant, deux mêmes événements du lendemain reviennent trois fois, dont une
après un « merci ». Le 10/11, la phrase du garde-fou tombait déjà cinq fois hors de propos.

**La cause, telle que le code la montre.** Quatre apports se cumulent à chaque tour, quel que soit le message :

1. **La liste des cartes à trancher est dans la situation de chaque tour**, avec titre, poste et première ligne de
   chacune, en deuxième place, juste après les urgences. Rien ne dit quand en parler : elle est « de la donnée ».
2. **L'humeur est calculée sur les mêmes cartes** : deux cartes fraîches suffisent à franchir le seuil, et une ligne
   dit alors qu'elle est tendue parce que des choses attendent. Une humeur vue dans le prompt devient un trait de
   caractère dans la réponse, d'où des piques sur « tes cartes » à propos du sommeil.
3. **La règle des outils redit que les cartes sont dans ce qu'elle perçoit** : une consigne de plus qui les désigne.
4. **Le fil rejoué.** Une réponse qui a cité les cartes reste dans le fil et devient le modèle de la suivante. C'est
   l'effet que la mémoire du projet a relevé les 07/12 et 08/12.

**Les remèdes, du plus petit au plus large.**

| # | Remède | Nature | Ce qu'il coûte | Prouvé par |
|---|---|---|---|---|
| a | Retirer la ligne d'humeur qui lie la tension aux cartes | Écriture | Plus d'humeur visible | Scène « bavardage » avant et après |
| b | Ne pas lister les cartes quand le message ne les concerne pas ; ne donner qu'un compte | Code | Une règle de sélection | Idem, plus un test sur les messages « cartes » |
| c | La liste ne passe que par l'outil de lecture, la situation ne garde qu'un compte | Code | Un tour d'outil quand il demande « qu'ai-je à trancher » | Idem, et la latence de ces demandes |

**[avis Claude]** : a, puis b si a ne suffit pas. Le (c) ajoute un appel là où elle répondait sans outil. La cause (4)
se règle par la donnée, pas par une consigne : le remède est de retirer ce qui fait naître la mention.

## 6. Comment on jugera

### 6.1 La barre des douze situations

- **Les quatre questions préalables** (document de la barre, dépôt du core). (1) Où jouer, la mémoire de la relation ne
  se corrigeant pas : la barre recommande le vrai core et de vraies demandes, jamais un fait inventé. (2) La mémoire
  dans
  la grille : seulement où elle a de quoi servir (victoire, question personnelle, retour d'absence). (3) Deux notes :
  ce qu'elle dit, et le son. (4) La première prise compte.
- **Se joue-t-elle à l'écrit, depuis le panneau, hors de chez lui ?** En partie : la note « ce qu'elle dit » se donne
  pour
  **sept situations** (3, 4, 5, 6, 8, 10, 11) et une huitième, le retour d'absence (9), sur une base d'essai où
  l'absence est amorcée. C'est un écart avec la question 1 : un core jetable, qui ne salit pas la mémoire réelle,
  mais où la mémoire de la relation ne se juge plus. La barre dit « sous dix situations, ni atteinte ni manquée » :
  **une lecture écrite est un avis, pas un verdict.**
- **Ce qui ne s'y joue pas** : le matin (1) et l'urgence (2), fixés par le code ; le long silence (7), qui dépend de la
  parole spontanée et de Luxuria ; la mauvaise nouvelle (12), jamais mise en scène.
- **Ce qui ne se juge qu'à la voix** : la colonne « le son », la longueur faite pour l'oral, la fin de phrase, le
  rythme.

### 6.2 Les 21 scènes comme base

- **Pourquoi avant tout changement.** Le banc dit si un réglage casse un comportement, rien du caractère. On le joue
  d'abord pour avoir le point de départ et la taille du bruit : au 20/11, les modèles allaient de 17 à 21 sur 21.
- **Ce qu'il coûte** (ordre de grandeur lu dans l'outil, rien lancé) : une série fait 42 appels (21 réponses, 21
  jugements). Réponse : environ 2 000 jetons en entrée, 800 en sortie au plus. Jugement : environ 600 en entrée, 1 000
  au
  plus en sortie. Soit 40 000 jetons en entrée et 4 000 en sortie : **moins d'un centime sur Haiku 5.5** (0,10 $ et
  0,50 $
  le million), **une dizaine de centimes sur Sonnet 5.5** (2 $ et 10 $). Trois séries : trois fois cela. La commande à
  la
  main a son plafond de 5 $ et n'écrit aucun score. **À annoncer à CrOliX avant de lancer.**
- **Ce que le banc ne verra pas** : une voix fade peut passer. D'où la barre et, avant elle, une scène « bavardage » :
  une question sans rapport avec les cartes, un compte des mentions de « carte » dans la réponse, sans juge.

## 7. Les décisions qui reviennent à CrOliX

### Décision 1. Par quoi commencer
- **Sources** : lun-anima#97 ; lun-luxuria#131 ; étude du 10/11 § 8.3. **Contexte** : le bavardage se mesure sans lui ;
  la graine en récit ne se juge qu'à la lecture ; la journée touche le socle.
- **Options** : réécrire la graine en récit ; lui donner une journée ; traiter d'abord le bavardage et les cartes.
- **Recommandation** : **le bavardage et les cartes d'abord** (remède a, puis b), après les 21 scènes jouées comme base.
  C'est le seul défaut déjà vu, il se mesure sans oreille, et il retire un biais avant d'écrire le récit.

### Décision 2. Ce qu'il fournit lui-même
- **Sources** : la mémoire « personnalité calée sur OpenAmika » ; la barre ; lun-luxuria#131. **Contexte** : le
  personnage vient de ses heures de jeu, qu'aucun agent n'a vues ; lui seul note la barre.
- **Recommandation** : **une page en vrac, sans prose, de sa main** : cinq moments de personnages qui l'ont convaincu et
  pourquoi ; les phrases du 17/12 qui l'ont fait décrocher ; cinq goûts ; trois choses qu'elle ne ferait jamais. Claude
  écrit le récit depuis cette page, il relit et note. Sans elle, le récit serait celui d'un autre.

### Décision 3. Où se règle le personnage
- **Sources** : l'ADR des réglages vivants ; la liste des émotions, déjà donnée d'instance (lun-anima#130) ; « agents
  neutres personnalisables ». **Contexte** : socle et graine en code, tempérament en base, une commande seulement.
- **Options** : un écran d'édition ; des données d'instance sans écran ; tout en code.
- **Recommandation** : **des données d'instance sans écran d'édition pour l'instant**, plus la lecture seule du texte en
  service au panneau (comme la relation, lun-anima#279). L'édition vient après la barre. Le socle reste en code.

### Décision 4. Une journée à elle, ou seulement des goûts
- **Sources** : `scenes.json` de la référence ; le socle (pas de souvenirs d'une vie qu'elle n'a pas) ; le relevé du
  17/12 (café, puis thé). **Contexte** : la référence tire une journée parce que son personnage a une vie humaine.
- **Recommandation** : **des goûts et des habitudes stables en données d'instance, sans journée tirée.** Si l'oreille
  en montre la limite, une journée d'assistante (ce qu'elle a vu passer) viendra après la barre.

### Décision 5. Comment jouer la barre
- **Sources** : les quatre questions de la barre ; « rodage = porte du MVP » ; le point d'étape. **Contexte** : il est
  loin du desktop les trois quarts du temps ; jouer des faits inventés sur le vrai core salirait une mémoire non
  corrigée.
- **Recommandation** : **une lecture écrite sur un core jetable, hors de chez lui**, pour les huit situations du § 6.1,
  notée « ce qu'elle dit » seulement, sans valeur de verdict ; le son et les situations de voix restent au desktop.

## 8. Une première marche proposée

Prouvable sur un laptop, sans matériel, dans le seul core :

1. **Ajouter la scène « bavardage »** au banc : trois questions sans rapport (hiver, sommeil, matin ou soir), deux
   cartes
   en attente dans la base d'essai ; compte des mentions de « carte » dans la réponse, sans juge.
2. **Jouer la base** : trois séries (les 21 scènes et la scène « bavardage ») avant tout changement. Coût annoncé à
   CrOliX avant de lancer (§ 6.2).
3. **Appliquer le remède a**, puis rejouer : mentions à zéro sur trois séries, 21 scènes sans baisse de plus de deux.
**Fin de la marche** : le compte des mentions, avant et après, écrit dans l'issue privée.

**Non vérifié.** Que le remède a suffise (la cause 4 n'est pas mesurée) ; que les exemples de la graine pèsent sur le
ton (seule la comparaison sans exemples le dira) ; que la scène reproduise le défaut du NAS.

## 9. Ce qui n'a pas été vérifié

- **Rien n'a été lancé** : ni banc, ni appel au modèle. Le coût du § 6.2 est un ordre de grandeur lu dans l'outil ; les
  jetons de la consigne n'ont pas été comptés.
- **Le clone est lu à la structure** : gabarits chinois non lus en entier ; le tirage de la journée vient de la doc.
- **La cause du bavardage** est celle que le code laisse voir ; l'effet de chaque apport n'est pas isolé.
- **Les huit situations écrites** (§ 6.1) : que l'accueil et l'absence se produisent depuis le panneau, sur la base
  d'essai, n'a pas été vérifié.
- **La série du 17/12** est lue dans l'issue, pas sur le NAS. Hors périmètre : voix, langue (B2), avatar.
