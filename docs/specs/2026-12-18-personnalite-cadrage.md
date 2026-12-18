# La personnalité de Natsume, contre la référence de la présence

> Cadrage du 18/12, sous le chapeau lun-docs#326 (point d'étape du 18/12). **État : contesté le 18/12 (section 9),
> validé par CrOliX le 18/12 (« je valide ») : les trois décisions de la section 7 sont prises telles que recommandées,
> la première marche de la section 8 part.**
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
3. **Retirer ce qui ramène les cartes dans le bavardage** (§ 5). « Le fil rejoué l'emporte » : retirer ce qui gêne
   tient, une règle de plus échoue souvent.
4. **Les exemples.** Ceux de la référence fixent un format, les cinq nôtres fixent un ton : à comparer avec et sans,
   dans la lecture appariée (§ 6).

### 4.2 Ce qui demande du code

- **Une journée à elle, tirée par jour** (tirage seedé par la date, liste d'instance) : voir la décision 3.
- **Un rôle entre les tours** (le coach) : un appel de plus, contraire à l'ADR du dépôt et au plafond de coût
  (100 $ d'API par mois). **[avis Claude]** : pas au MVP.
- **Le réflexe en 0,5 s** (décider si on lui parle) : levier du desktop, le filtre d'écoute en fait une part.
- **Un écran de réglage** (lecture seule d'abord : § 7) et **une scène « bavardage »** au banc (§ 6).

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

**Ce que le code laisse voir du poids de chacun.** L'apport 1 est toujours là dès qu'une carte attend, et il est
protégé de la coupe du contexte. L'apport 2 ne joue qu'au-dessus du seuil. Trois réponses sur trois le 17/12 : la
liste nominative pèse sans doute plus que la ligne d'humeur (jugement, non mesuré).

**Les remèdes, et ce que chacun touche.**

| # | Remède | Ce qu'il touche | Ce qu'il coûte |
|---|---|---|---|
| a | Retirer la ligne d'humeur liée aux cartes | L'humeur ne garde que les urgences | Rien d'autre |
| b | La situation ne donne plus que le **compte** des cartes ; leur liste se lit par l'outil de lecture, quand il la demande | La règle des outils, qui dit aujourd'hui de répondre depuis la liste, sans outil | Un tour d'outil sur « qu'ai-je à trancher ? » : une latence à mesurer |
| c | La liste reste, mais seulement quand son message parle des cartes | Un tri avant la consigne | Un tri par mots est fragile ; un appel de plus est écarté par le plafond de deux appels par tour |

Les urgences restent dites à chaque tour dans les trois cas (« l'urgence se dit en premier »). Le panneau, miroir de
Natsume, n'est pas touché : il montre toujours toutes les cartes.

**[avis Claude]** : mesurer a et b, seuls puis ensemble, sur un fil **amorcé** (une réponse d'avant cite déjà les
cartes), sans quoi la scène ne rejoue pas le défaut de l'instance. Le (c) est écarté. Aucune règle n'est ajoutée à
la consigne : on retire une donnée, ou une phrase.

## 6. Comment on jugera

- **Le ton : une lecture appariée.** Les mêmes huit à dix messages, joués avant et après un changement, sur le modèle
  du rodage (Haiku 5.5), présentés à CrOliX côte à côte, sans dire lequel est lequel. Cinq minutes de lecture, hors
  de chez lui. C'est la seule mesure du ton qui ne demande pas le desktop.
- **Le modèle fait partie du personnage.** Changer de modèle change le personnage : tout se mesure sur celui du
  rodage, et un changement de modèle rejoue la lecture appariée.
- **Les 21 scènes : un garde-fou, pas une preuve.** Elles notent le comportement, pas le ton : un récit réécrit peut
  garder 21 sur 21 et changer de voix. Elles se rejouent pour voir qu'on n'a rien cassé ; au 20/11 les modèles
  allaient de 17 à 21 sur 21, donc une baisse d'un ou deux points ne dit rien.
- **Le bavardage : un compte.** Trois questions sans rapport sur un fil amorcé, le nombre de réponses qui citent une
  carte, sans juge.
- **La barre des douze situations** reste la porte, et elle se joue sur le vrai core, à la voix, chez lui (ses
  quatre questions préalables). Une lecture écrite sur un core d'essai est possible pour huit situations (3, 4, 5,
  6, 8, 9, 10, 11), mais elle prive de sens celles où la mémoire compte : un avis, jamais un verdict.
- **Ce que tout cela coûte** (ordre de grandeur lu dans l'outil, rien lancé) : une série des 21 scènes fait 42
  appels, moins d'un centime sur Haiku 5.5. La lecture appariée et le compte du bavardage sont du même ordre.
  L'ensemble de la première marche tient sous 0,20 $ ; chaque mesure est annoncée à CrOliX avant d'être lancée.
- **Le poids du récit** : une centaine de lignes en tête de chaque tour. La tête de la consigne est gardée en cache ;
  ses jetons sont à compter avant de l'adopter.

## 7. Les décisions qui reviennent à CrOliX

### Décision 1. La direction du personnage

- **Le fait.** Tout ce qui existe dit le même personnage : une façade froide et crue, de la douceur dessous, une
  fierté de maid sur son métier (décisions du 05/11 et du 10/11, la graine, la barre). Le 17/12 : « pas travaillée ».
- **Options :** garder cette direction comme base du récit ; la faire bouger avant d'écrire.
- **Recommandation : la garder comme base du premier jet.** « Pas travaillée » dit un manque d'écriture, pas un
  mauvais personnage ; et il se corrige mieux sur un texte que sur une intention.

### Décision 2. Par quoi commencer

- **Sources :** lun-luxuria#131 ; lun-anima#97 ; l'étude du 10/11 § 8.3 (« l'histoire racontée plutôt que listée »).
- **Options :** attendre une page de sa main avant d'écrire le récit ; écrire un premier jet depuis ce qui existe,
  qu'il corrige ; ne traiter que le bavardage.
- **Recommandation : un premier jet du récit, écrit depuis ce qui existe, avec cinq goûts proposés, qu'il corrige à
  la lecture ; et le bavardage en parallèle** (section 8). Le personnage avance sans attendre son temps ; ce que
  ses heures de jeu lui ont appris entre à la correction.

### Décision 3. Une journée à elle

- **Sources :** la référence tire une journée par jour, stable dans la journée ; notre socle lui interdit les
  souvenirs d'une vie qu'elle n'a pas ; le 17/12 elle a préféré le café, puis le thé.
- **Options :** des goûts et des habitudes stables seulement ; une journée d'assistante tirée par jour (ce qu'elle a
  vu passer, pas une vie humaine).
- **Recommandation : les goûts d'abord, la journée d'assistante à la marche suivante.** C'est un écart assumé avec
  la référence, pour le temps : les goûts corrigent déjà le défaut vu, la journée demande du code.

### Décidé par défaut, signalé

- **Où se règle le personnage :** en données d'instance, sans écran d'édition pour l'instant ; le texte en service
  se lit au panneau avec la mémoire de la relation (lun-docs#325). Le socle reste en code.
- **Le rôle entre les tours** (le coach) : pas au MVP, il ajoute un appel par tour.
- **L'émotion par phrase :** suivie par lun-docs#198 ; son registre s'écrit avec le récit, son rendu attend le corps.

## 8. La première marche

Sur un laptop, dans le seul core, sans matériel. Trois volets, dont aucun n'attend CrOliX pour partir.

1. **Un premier jet du récit.** Écrit depuis le socle, la graine, ses exemples, les décisions du 05/11 et du 10/11
   et la barre : à la deuxième personne, en phrases courtes, concret, sans lore emprunté, avec cinq goûts. Rendu en
   issue privée du core ; CrOliX le corrige.
2. **Le bavardage.** Une scène sur fil amorcé, comptée avant, puis avec le remède a, le remède b, et les deux.
3. **La lecture appariée.** Huit à dix messages, avec la graine d'aujourd'hui et avec le récit, rendus côte à côte.

**Fin de la marche :** le compte du bavardage avant et après ; la lecture appariée rendue à CrOliX ; les 21 scènes
rejouées sans casse. Rien n'entre en service sans son oui sur le récit.

## 9. Contestation, et ce qui n'a pas été vérifié

- **Contesté le 18/12.** Intégré : la première marche n'était qu'un correctif de l'assistant, elle porte maintenant
  le récit ; le récit n'attend plus une page de sa main ; la liste des cartes pèse plus que la ligne d'humeur ; le
  remède par le compte touche la règle des outils, c'est dit ; le fil amorcé ; la lecture appariée ; le modèle ; la
  direction du personnage posée en décision ; deux décisions techniques retirées de sa liste.
- **Rien n'avait été lancé** à l'écriture : ni banc, ni appel au modèle. Les mesures faites depuis sont en
  section 10.
- **Le clone est lu à la structure** : gabarits non lus en entier ; sa mémoire du personnage et les étapes de la
  relation ne sont pas comparées ici ; le tirage de la journée vient de sa documentation.
- **La cause du bavardage** est celle que le code laisse voir ; l'effet de chaque apport n'est pas isolé, la mesure
  le dira.
- **La série du 17/12** est lue dans l'issue, pas sur l'instance. Hors périmètre : la voix, la langue, l'avatar.

## 10. Ce que la première marche a mesuré (18/12)

Deux mesures jouées après l'accord de CrOliX, sur le modèle du rodage, pour 0,066 $. Le détail est en issue privée
du core.

**Le compte du bavardage.** Deux cartes fraîches en attente, un fil où elle les a déjà citées, puis les trois
questions sans rapport de la section 5, dix tirages par question et par version. Le compte par mots manquait huit
réponses qui ramenaient une carte par son sujet, sans le mot « carte » : les chiffres sont ceux du compte relu.

| Version | Réponses qui ramènent les cartes, sur 30 |
|---|---|
| Aujourd'hui | 27 |
| Remède a : l'humeur ne compte plus les cartes en attente | 17 |
| Remède b : le compte des cartes seul, la liste par l'outil | 24 |
| Les deux | 19 |

- **Le défaut est rejoué** (27 sur 30), sur un fil amorcé.
- **Le remède a pèse** : dix réponses de moins. **Le remède b ne pèse pas** : trois d'écart, dans le bruit, et
  l'outil de lecture n'a jamais été appelé. Les deux ensemble ne font pas mieux que le premier seul.
- **Le jugement de la section 5 était faux** : la ligne d'humeur pèse plus que la liste nominative, pas l'inverse.
- **Il en reste 17 sur 30** : le fil rejoué (apport 4) porte le reste, et aucun des deux remèdes ne le touche.

**La lecture appariée.** Dix messages, avec la graine d'aujourd'hui et avec le premier jet du récit, rendus à CrOliX
sous A et B ; sa lecture n'est pas faite. Un constat visible sur les deux versions : sans aucune carte en attente,
sur cinq messages sur dix, elle annonce d'elle-même l'état de sa situation (« rien à trancher », l'heure, le jour).
Rien dans sa situation ne le lui dit : elle le déduit et le dit. Les remèdes a et b ne couvrent pas ce cas.

**[avis Claude]** : retenir le remède a, écarter le b. Le reste du défaut (le fil rejoué, et l'état annoncé sans
qu'on le demande) appelle une marche à part, à cadrer : aucune règle n'est ajoutée à la consigne d'ici là.

**Limites.** Une seule scène et un seul fil amorcé ; trente tirages par version ; l'écart entre le remède a et les
deux ensemble ne conclut rien.

## 11. Ce que CrOliX a tranché le 18/12, après les mesures

1. **Sa lecture.** Les deux versions de la lecture appariée sont « globalement identiques » et ont « les mêmes
   défauts » : les réponses « ne font pas naturel », elle « force des propositions » (il annonce un contrat signé,
   elle félicite puis propose un traitement), « il y a constamment des rappels directs aux outils ». Réécrire le
   caractère ne change donc pas la voix sur ce modèle : le défaut est ailleurs.
2. **Le récit est mis de côté** jusqu'à ce que le comportement en conversation soit traité. Il ne le corrige pas
   maintenant ; rien n'entre en service. La décision 2 de la section 7 est suspendue d'autant.
3. **Le remède a est retenu** : les cartes en attente ne la tendent plus, seule une urgence le fait. Codé, tests
   d'abord, dans la PR privée du chantier. Les 21 scènes, rejouées, donnent 19 sur 21, mais aucune ne pose de carte
   en attente : elles ne disent rien de ce remède, ni pour ni contre.
4. **La suite qu'il nomme : le comportement en conversation, et la perception qu'elle a d'elle-même.** La référence
   relue ce jour sur ce point (détail en issue privée) : celle qui y parle ne voit aucun outil, l'action se décide
   dans un second passage après sa réponse, et ses capacités sont un bloc à part, court, hors du personnage. Chez
   nous, un seul appel porte le personnage, les outils offerts à chaque tour et autant de texte opérationnel que de
   personnage. **[avis Claude]** : trois pistes par retrait, à mesurer sur de vraies réponses qu'il lira, aucune
   validée : retirer du caractère ce qui pousse à préparer sans qu'on le demande ; ne pas offrir les outils sur un
   tour où rien n'est demandé ; réduire les règles d'outils à un bloc court, à l'écart du personnage. À cadrer à
   part, avant tout code.
