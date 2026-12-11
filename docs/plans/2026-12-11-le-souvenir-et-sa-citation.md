# Le souvenir garde sa citation, et la rend au rappel. Plan

> **Issues :** lun-docs#261 (l'axe présence), étape 6, lot 1 ; lun-anima#277 (privée : la part du core y est détaillée).
> **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md` (§ 4, § 6, § 8 point 5) ; la décision d'origine :
> `docs/specs/2026-10-29-core-memoire-routines-design.md` § 4. **Étape d'avant :** `2026-12-10-l-emotion.md`.
> **Flux :** `docs/flux/06-nuit-et-lettre.md` (S6.1), `docs/flux/01-conversation.md` (le rappel).
> **Cadre (CrOliX, 11/12, « je valide »)** : le souvenir garde sa citation et la rend au rappel ; ce qui a été entendu
> d'une réponse coupée nourrit la mémoire, pas ce qui n'a pas été dit (déjà vrai, voir plus bas : des tests le
> fixent) ; un souvenir neuf qui en remplace un ancien est le lot 2 (lun-anima#278) ; voir la mémoire au panneau est
> lun-anima#279. Rien à coder dans le corps ni dans le panneau. Preuve locale : aucune version, aucun déploiement.
> **PR :** lun-docs#303 ; lun-anima#281 (privée). **Niveau :** `niveau:standard`.
> **État :** contesté le 11/12, objections intégrées (voir « La contestation ») ; **validé par CrOliX le 11/12**
> (« je valide »), renversement d'une ligne du plan du 25/11 compris. Exécuté le 11/12 : voir « Ce que l'exécution a
> montré ». Deux PR en brouillon, CI vertes, à fusionner par CrOliX.

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/presence-etape-6` | #261 : ce plan, ses coches, la scène de flux, la suite | standard |
| lun-anima (privé) | à créer au premier code | #277 | standard |
| lun-luxuria | aucune | aucune : le corps ne garde rien de la relation | sans objet |

**But.** La nuit demande au modèle, pour chaque souvenir « dit », les mots exacts du message, puis les vérifie mot à
mot. Ensuite elle les jette : il ne reste du souvenir qu'une reformulation et le renvoi au message. Au rappel,
Natsume relit donc sa propre phrase, jamais ce qui a été dit, ni par qui. OpenAmika, la référence de la présence,
garde la citation avec le fait et la rend au rappel. Ce lot garde ce que le core vérifie déjà, et le rend.

## Critères de fin (vérifiables en local)

Ceux de lun-anima#277, repris tels quels. Ils sont figés.

1. Un souvenir « dit » dont la citation a été retrouvée la garde, masquée comme son texte, avec qui l'a dite (CrOliX
   ou Natsume). Un souvenir « déduit » n'en garde aucune.
2. Les souvenirs déjà écrits ne changent pas : une base d'avant s'ouvre, ses souvenirs sont relus sans citation,
   aucun n'est réécrit.
3. Le rappel d'un tour donne, pour un souvenir qui en a une, sa citation et qui l'a dite, dans une borne de longueur.
   Un souvenir sans citation se rend comme aujourd'hui : les tests existants du rappel passent sans que leur attente
   change.
4. La purge des secrets en ligne de commande couvre la citation.
5. Tests de garde, verts avant le code : la journée lue par la nuit contient ce qui a été entendu d'une réponse
   coupée, avec sa marque, et jamais la partie non dite ; une réponse dont rien n'a été entendu n'y est pas ; une
   citation prise dans la partie entendue est retrouvée.
6. Rien d'autre ne change : la consigne du tri, le contexte du jour, le portrait, le tempérament, le nombre d'appels
   au modèle. Barrières vertes.

## Ce que le code fait aujourd'hui

Relu le 11/12 sur le core à `0825fc0`. Ce qui existe, pas ce qu'il faut faire. Le détail privé est dans lun-anima#277.

- **La nuit demande et vérifie la citation.** Le tri rend, pour chaque souvenir, une provenance (« dit » ou « déduit »)
  et une citation. La citation est masquée dès que le tri est reçu, puis rangée avec lui. À l'écriture, un souvenir
  « dit » n'est gardé « dit » que si sa citation, de trois mots au moins, se retrouve dans le message que son renvoi
  désigne, à la casse, aux accents, aux apostrophes et aux blancs près. Sinon il passe en « déduit » et le journal
  d'exécution le compte. Seuls les messages de la conversation peuvent fonder un « dit » : une alerte ou un bilan, non.
- **Puis le souvenir ne la reçoit pas.** À l'écriture, le texte, la source, l'heure, la réaction et la provenance
  sont gardés ; la citation n'est pas passée au souvenir. Elle reste dans le tri rangé de la journée, masquée, où
  personne ne la relit comme citation.
- **C'était voulu.** Le [plan du 25/11](2026-11-25-gestes-de-presence.md) disait : la citation « n'entre jamais dans
  les souvenirs », sans en donner la raison, et un test du core le fixe. Ce lot renverse cette ligne et ce test
  (voir « Tranché », 7).
- **Le souvenir ne sait pas qui parlait.** Il garde un renvoi au message, mais le message peut quitter le fil
  (la nuit purge le fil) : le rôle du message se perd avec lui.
- **Le rappel rend quatre champs.** À chaque tour de CrOliX, le core rend au plus cinq souvenirs, choisis aux mots
  communs, sans appel au modèle : le jour, le texte (400 signes au plus), la réaction (200) et la provenance. Un test
  mesure la taille du bloc, sans citation et aux bornes.
- **Les autres lecteurs ne lisent pas le souvenir en entier.** Le contexte du jour, le portrait et le tempérament
  recopient chacun des champs choisis dans leur message au modèle. Un champ de plus sur le souvenir n'y arrive pas.
- **Les noms.** La nuit écrit « CrOliX » et « Natsume » en dur dans la journée qu'elle donne au tri, et le rappel
  écrit « CrOliX » en dur dans sa liste de mots vides. C'est la dette de lun-anima#149, ouverte : ce lot ne la traite
  pas et ne la creuse pas (voir « Tranché », 3).
- **La purge des secrets** masque le texte et la réaction des souvenirs, les portraits, les récits, les tempéraments et
  les résumés de poste. Pas de citation, puisqu'il n'y en a pas.
- **Aucun souvenir ne se modifie ni ne s'efface.** Un test le fixe.
  Seule la purge réécrit, et seulement ce qu'elle masque.
- **Une réponse coupée, vue de la nuit (étape 2, fusionnée).** Si des mots ont été entendus, le message garde le statut
  « ok » et son texte devient ce qui a été entendu, suivi d'une marque « (coupée ici) » ; le texte écrit va ailleurs et
  la nuit ne le lit pas. Si rien n'a été entendu, le statut est « partielle » et le texte vide : la nuit ne le lit pas.
  **Le constat contraire donné à CrOliX le 10/12 au soir était faux.** Aucun test de la nuit ne le fixe : c'est le
  critère 5.

## Ce qui est tranché ici

**1. La forme gardée.** Le souvenir reçoit deux champs, **optionnels**, ajoutés par une migration de plus : sa
citation, et qui l'a dite. Qui l'a dite est gardé sous une forme neutre (la personne, ou l'assistante), pas sous un
nom. Les lignes d'avant gardent ces deux champs vides, et personne ne les réécrit. Les souvenirs d'avant ne sont pas
repris pour leur trouver une citation : leur journée n'est plus relue, et le plan ne l'invente pas.
- *Pourquoi un champ et non le renvoi au message :* le fil est purgé, le message disparaît, le rôle avec lui. La
  citation et son auteur doivent tenir seuls.
- *Pourquoi neutre :* le nom qui s'affiche est un autre sujet (lun-anima#149). Garder le rôle laisse ce sujet entier.

**2. L'écriture.** La nuit passe la citation à l'écriture, avec le souvenir, dans la même transaction. Elle la passe
**seulement** quand la provenance finale est « dit » : un souvenir « déduit », qu'il ait été rétrogradé ou que le modèle
l'ait donné tel quel, n'en garde aucune, même si le modèle en a écrit une.
- **L'ordre entre le masque et la vérification.** Le masque passe d'abord, à la réception du tri. La vérification passe
  ensuite, sur la citation masquée, contre le message tel qu'il a été dit, non masqué. Conséquence, voulue : une
  citation que le masque a changée ne se retrouve pas dans le message, le souvenir passe en « déduit », et la citation
  n'est pas gardée. Le secret n'est donc jamais écrit, ni en clair, ni sous forme de citation tronquée.
- **Ce que l'on perd :** un souvenir « dit » dont la citation contenait un secret devient « déduit ». C'est déjà le
  comportement d'aujourd'hui pour sa provenance : le lot n'y ajoute rien. Il est compté au journal d'exécution comme
  les autres citations non retrouvées.
- **Ce qui est gardé** est la citation telle que le modèle l'a rendue, masquée, et non le morceau du message : la
  vérification tolère la casse, les accents et les blancs, le gardé peut donc les différer du message. C'est une
  limite connue (voir « Ce qui reste hypothèse »), pas un défaut caché.
- **Qui l'a dite** vient du message que le renvoi désigne : le rôle de ce message, relu à l'écriture, depuis la
  journée que la nuit a déjà figée.
- **La citation est masquée de nouveau à l'écriture**, comme le texte et la réaction le sont déjà. Un tri rangé
  avant que la liste des motifs s'allonge porte une citation masquée par l'ancienne liste : elle se retrouve dans le
  message, le souvenir reste « dit », et sans ce second masque le secret entrerait en clair. Un test le fixe.
- **Une nuit reprise** (étape déjà marquée) n'écrit pas deux fois : rien ne change. Un tri rangé avant ce lot, relu
  par une nuit d'après, porte déjà sa citation : elle est gardée de même, masquée de nouveau.
- **« Exacte » veut dire aux mots près**, pas au signe près : c'est ce que la vérification prouve.

**3. Le rendu au rappel.** Un souvenir qui a une citation rend deux champs de plus : la citation et qui l'a dite.
Un souvenir sans citation rend exactement les mêmes champs qu'aujourd'hui, sans champ vide : la taille du bloc des
tests existants ne bouge pas.
- **La borne :** 300 signes pour la citation, comme le texte (400) et la réaction (200) ont la leur. Une citation
  plus longue est coupée **au dernier mot entier, suivie de « … »**, par la règle qui borne déjà les champs du tri :
  une citation coupée ne se lit jamais comme entière. Les deux champs neufs viennent après les champs d'aujourd'hui,
  dont l'ordre ne change pas. Cinq souvenirs au bout de leurs bornes ajoutent 1 715 signes au bloc, au pire (mesuré
  par la tâche 1 : 3 682 sans
  citation, 5 397 avec ; le plan disait 1 500, sans compter les noms des champs).
  C'est un jugement de taille, mesuré par un
  test, pas par un modèle. OpenAmika réserve la moitié de son bloc aux paroles d'origine ; ici elles restent le plus
  petit des trois champs.
- **Les noms.** Les deux valeurs de « qui l'a dite » sont écrites à un seul endroit, à l'écriture du bloc, avec les
  noms que la nuit et la liste de mots vides emploient déjà. Quand lun-anima#149 les prendra dans les données de
  l'instance, ce sera cet endroit, un seul, qui changera. Le lot ne lit aucun nom nulle part de neuf et n'en ajoute
  aucun dans une consigne.
- **L'en-tête du rappel ne change pas.** Il dit déjà de répondre depuis le souvenir et de dire un « déduit » comme une
  supposition. Ajouter une règle pour la citation serait une règle de consigne de plus : le modèle échoue sur
  celles-là (07/12 et 08/12), et ce que la citation change à ses réponses n'est pas mesuré ici.

**4. Les autres lecteurs.** Contexte du jour, portrait, tempérament : rien ne change, et un test le dit. Chacun
recopie des champs choisis : un souvenir qui porte une citation donne le même message au modèle qu'un souvenir qui n'en
porte pas. Le lot ne touche à aucun des trois fichiers. Si la citation devait un jour y entrer, ce serait un autre lot
et une autre décision : ce que le portrait fait d'une citation n'est pas su.

**5. La purge des secrets.** Elle couvre la citation du souvenir, comme son texte et sa réaction : même règle, mêmes
motifs, mêmes lignes réécrites seulement si elles changent. Elle rend un compte de plus, et la ligne que la commande
affiche le dit. Elle sert quand la liste des motifs s'allonge : une citation écrite avant l'allongement se masque
alors comme le reste. **Elle ne couvre pas le tri rangé de la journée**, aujourd'hui comme après ce lot : c'est un
manque d'avant, relevé par la contestation, suivi par une issue à part du core.

**6. Les tests de garde du critère 5** se posent du côté de la nuit, avec les tests de la journée lue. Ils
n'appellent pas le vrai modèle. Ils sont **verts avant le code** : ils fixent ce que l'étape 2 a livré et que personne
n'a prouvé. Si l'un est rouge, c'est une découverte, et la tâche s'arrête.

**7. Une ligne du 25/11 est renversée, et son test avec elle.** Le plan du 25/11 posait que la citation n'entre
jamais dans les souvenirs ; un test du core l'affirme en trois points (aucun champ de ce nom, aucun mot de la citation
dans les souvenirs, rien à la lecture). Le cadre du 11/12 décide l'inverse. Ce test est **réécrit à la tâche 1**, pour
dire ce que le critère 1 demande. C'est la **seule** attente existante qui change, et CrOliX le valide avec ce plan.
- **Ajout du 11/12, à l'exécution.** Deux tests existants de la purge comparent la liste entière de ses comptes : le
  compte de plus (« Tranché », 5) leur ajoute une ligne, à zéro. Leur sens ne change pas ; c'est la conséquence
  mécanique du critère 4. Trouvé par la tâche 1, écrit ici avant le code, dit à CrOliX.

## La confrontation

OpenAmika, relu les 10 et 11/12 dans son code : elle garde avec chaque fait une ou plusieurs citations, chacune
avec qui l'a dite. Une citation qui n'est pas une sous-chaîne exacte du tour attribué fait rejeter le fait, et une
affirmation de l'assistante ne fonde pas un fait sur la personne. Au rappel, elle réserve la moitié de son bloc
(3 600 signes) aux paroles d'origine. Graphiti renvoie chaque fait à son épisode d'origine, Mem0 ajoute seulement :
lus sur leurs pages, pas dans leur code.

Ce que ce plan reprend, et ce qu'il ne reprend pas.
- **Repris :** garder la citation avec le souvenir, avec qui l'a dite ; la rendre au rappel.
- **Déjà chez nous, plus sévère ou égal :** la vérification (trois mots au moins, dans le message cité, jamais dans un
  bilan ni une alerte) existe. Le « qui l'a dite » nous sert surtout à une chose : un « dit » de Natsume ne se lit pas
  comme un « dit » de CrOliX.
- **Non repris :** le rejet du fait quand la citation échoue (chez nous, il passe en « déduit » et reste) ; la
  correction par un fait neuf (lot 2) ; le rappel par le sens (lun-anima#146) ; l'écriture après chaque tour.

## La contestation du 11/12

Une objection bloquante, quatre à intégrer, toutes relues dans le code et intégrées ; aucune réfutée.

| Objection | Ce qu'elle a changé |
| --- | --- |
| Un test existant interdit la citation dans les souvenirs (bloquante) | « Tranché », 7 ; tâche 1 ; la règle bornée |
| Un tri rangé sous une liste de motifs plus courte laisserait passer un secret | le second masque ; le test (f2) |
| « Elle est jetée » était inexact : le tri rangé la garde | « Ce que le code fait » ; « Tranché », 5 |
| La borne coupait au milieu d'un mot, sans le dire | la coupe au mot, avec « … » ; le test (h) |
| Deux champs de plus au rappel, sans mesure | le test (h2) : champ distinct, donnée échappée |

Tenu pour vrai après relecture : le masque passe avant la vérification ; les trois autres lecteurs recopient des
champs choisis ; le bloc sans citation reste identique ; une réponse coupée garde ce qui a été entendu ; aucun test
ne compte les migrations ; garder la citation du modèle plutôt que le morceau du message est le plus simple.

## Les contraintes de l'exécution

- **Les tests d'abord** (`lun:testeur`), puis le code (`lun:dev-core`), la relecture (`lun:reviewer`), la livraison
  (`lun:livreur`). Un seul worktree, sans parallèle : le lot est petit. Une PR en brouillon par dépôt.
- Les agents ne lancent que les fichiers de tests ciblés. **La session principale lance la suite entière**, une seule
  à la fois sur le poste, au premier plan.
- Le code ne dit jamais « je » ni « tu ». Code et commits en anglais. **Aucun appel au vrai modèle, aucune dépense,
  aucune version.** Tout se prouve par des tests, avec un modèle simulé.
- **Aucune attente d'un test existant ne change, sauf une** : le test qui interdit la citation dans les souvenirs
  (« Tranché », 7), et la ligne de compte ajoutée à deux tests de la purge (même point). La taille mesurée du bloc
  de rappel ne change pas. Si une autre attente devait changer, la tâche
  s'arrête et l'écrit ici avec sa raison avant.
- **Aucune règle de consigne ajoutée**, ni au tri, ni à l'en-tête du rappel. **Aucun nom en dur de plus**
  (lun-anima#149).
- La migration s'ajoute à la fin de la liste, sans toucher à aucune entrée passée.

## Les tâches

Chaque tâche est un brief : un développeur qui ne sait rien d'autre doit pouvoir l'exécuter. Les fichiers et les lignes
du core sont dans lun-anima#277.

- [x] **1. Les tests, avant tout code** (`lun:testeur`, lun-anima). Deux groupes.
  **Gardes, verts dès maintenant (critère 5, et 6 pour ce qui ne bouge pas).** Du côté de la nuit, sur la journée
  qu'elle lit : (a) une réponse coupée dont des mots ont été entendus y entre avec son texte « entendu » suivi de la
  marque, et le texte écrit non dit n'y est pas ; (b) une réponse dont rien n'a été entendu n'y est pas ; (c) une
  citation prise dans la partie entendue est retrouvée, le souvenir reste « dit » ; une citation prise dans la partie
  non dite n'est pas retrouvée. Aussi gardés, pour le critère 6 : le nombre d'appels au modèle pour une journée est le
  même ; le message que reçoivent le contexte du jour, le portrait et le tempérament est le même, mot pour mot, que le
  souvenir ait une citation ou non.
  **Rouges avant le code (critères 1 à 4).** (d) un souvenir « dit » à citation retrouvée garde sa citation et qui l'a
  dite, pour CrOliX et pour Natsume ; (e) un souvenir « déduit », rétrogradé ou donné tel quel par le modèle, ne garde
  aucune citation, même écrite par le modèle ; (f) une citation que le masque change (un secret dedans) ne se retrouve
  pas : « déduit », rien de gardé, le secret absent de la base ; (f2) un tri rangé avec une citation en clair, que la
  liste des motifs d'aujourd'hui reconnaît : le souvenir s'écrit sans le secret en clair ; (g) une base ouverte avant
  la migration s'ouvre, ses
  souvenirs se lisent sans citation et sans auteur, et aucune ligne n'est réécrite ; (h) le rappel rend, pour un
  souvenir à citation, la citation et qui l'a dite, la citation coupée à sa borne ; pour un souvenir sans citation, le
  même bloc qu'avant ; une citation plus longue que sa borne finit au dernier mot entier, suivie de « … » ; la taille
  de cinq souvenirs aux bornes avec citation est mesurée ; (h2) le bloc rendu pour une citation de CrOliX et pour une
  de Natsume : qui l'a dite est un champ à part de la citation, et un signe qui ouvrirait une balise y est échappé,
  comme dans le reste du bloc ; (i) la purge masque une
  citation qui porte un secret reconnu aujourd'hui, ne réécrit que cette ligne, et rend son compte de plus ; une
  seconde purge ne change rien ; (j) le journal des souvenirs n'offre toujours aucun moyen de modifier ou d'effacer ;
  (k) **le test existant qui interdit la citation dans les souvenirs est réécrit** : pour la même journée, le souvenir
  garde sa citation et qui l'a dite. C'est la seule attente existante changée.
  Le testeur dit, pour chaque test, s'il est rouge ou déjà vert. **Exclu :** le code de production.
- [x] **2. Garder la citation et la rendre** (`lun:dev-core`, lun-anima, *après 1*). La migration de deux champs
  optionnels sur le souvenir ; l'ajout les passe, la lecture les rend s'ils existent ; la nuit les passe à l'écriture
  selon « Tranché », 2 ; le rappel les rend selon « Tranché », 3 ; la purge couvre la citation et son compte.
  **Ne touche pas** à la consigne du tri, au contexte du jour, au portrait, au tempérament, à l'en-tête du rappel, au
  nombre d'appels, à la lecture de la journée par la nuit, au corps, au panneau. **Exclu :** reprendre les souvenirs
  d'avant, remplacer un souvenir par un neuf, un nom lu dans les données de l'instance, une route ou un écran.
  **Prouve :** critères 1 à 4 et 6. **Fini quand** les tests de la tâche 1 sont tous verts, sans qu'aucun autre test
  ancien n'ait changé d'attente.
- [x] **3. Relire** (`lun:reviewer`, *après 2*). Le diff contre ces critères et contre « Exclu » : aucune règle de
  consigne, aucun nom en dur de plus, aucune ligne passée réécrite, aucun secret en clair dans une citation, aucun
  appel au modèle de plus. La suite entière du core, lancée par la session principale, et les barrières.
- [x] **4. La doc qui suit** (lun-docs, *après 3*). `docs/flux/06-nuit-et-lettre.md`, S6.1 : l'étape 6 et le texte
  sur la
  vérification disent que la citation vérifiée est gardée avec le souvenir, avec qui l'a dite, et que le masque passe
  d'abord (une citation changée par le masque fait passer le souvenir en « déduit »). `docs/flux/01-conversation.md` :
  la ligne du rappel dit qu'un souvenir à citation rend sa citation et son auteur ; sa ligne « Non vérifié » ne change
  que si elle devient fausse. Tout autre passage des flux qui dit que la citation est jetée, ou que le rappel ne rend
  que quatre champs, est corrigé. `docs/plans/2026-12-03-la-suite.md` : la ligne de l'étape 5 (« attend la fusion »)
  selon l'état réel, et une ligne pour l'étape 6, lot 1. Plan coché. `npm run check` dans le worktree.
- [x] **5. Livrer** (`lun:livreur`, *après 4*). Une PR en brouillon par dépôt (lun-docs, lun-anima privé), CI verte,
  cases cochées, critères et preuves au corps de la PR. Jamais de fusion par un agent. Aucune version, aucun
  déploiement : le lot se regroupe avec d'autres avant la prochaine version.

## Ce que l'exécution a montré (11/12)

- **Les gardes de la réponse coupée étaient vertes avant le code.** La nuit lit ce qui a été entendu, avec sa marque,
  jamais la partie non dite. L'étape 2 tenait ; rien ne le prouvait du côté de la nuit.
- **Onze tests étaient rouges avant le code**, tous pour la raison attendue. Pour deux d'entre eux (le « déduit » et la
  citation changée par le masque), un souvenir « dit » témoin a été ajouté à la même nuit : sans lui ils étaient verts
  par simple absence du champ, et ne prouvaient rien.
- **Trois sortes d'attentes existantes ont bougé, pas une.** Le test du 25/11, réécrit comme prévu. La ligne de
  compte ajoutée à deux tests de la purge (« Tranché », 7). Et quatre tests qui bâtissent une base « tant de
  migrations avant la dernière », ou qui retirent à la main ce que les migrations suivantes ont ajouté : chacun
  compte une migration de plus, comme à chaque migration ajoutée avant celle-ci. La contestation avait conclu qu'aucun
  test ne comptait les migrations : c'était faux, et seule la suite entière l'aurait montré.
- **Deux tests neufs du rappel attendaient le plus ancien souvenir d'abord** ; le rappel range le plus récent
  d'abord. L'attente des tests neufs a été corrigée, pas le code.
- **Le bloc de rappel grandit de 1 715 signes au pire**, pas de 1 500 (« Tranché », 3).
- **La revue n'a rien bloqué.** Elle a fait renforcer le test des autres lecteurs : il prouve maintenant que le
  souvenir est bien dans le message comparé, et qu'il porte sa citation.
- **Le rappel ne masque rien**, ni le texte, ni la réaction, ni la citation : un secret que la liste des motifs ne
  reconnaissait pas le jour de l'écriture part au modèle tant que la purge n'a pas tourné. C'est un manque d'avant,
  que le lot ne creuse pas plus pour la citation que pour les deux autres champs ; il est suivi avec celui du tri
  rangé, dans la même issue du core.
- **Les chiffres.** Suite entière du core et du panneau : 293 fichiers, 5 192 tests passés, 4 sautés ; lint, typage et
  format verts. Aucun appel au vrai modèle, aucune dépense.

**Non vérifié.** L'effet de la citation sur les réponses du modèle de conversation. Le contenu des vrais souvenirs en
service. Les gardes de la réponse coupée posent le message à la main, tel que le service le range : elles ne passent
pas par le service.

## Compatibilité

Une base d'avant s'ouvre, ses souvenirs se lisent sans citation et se rendent comme aujourd'hui. Aucun message neuf au
corps, aucune route neuve : le corps, Lun'Acedia, Lun'Avaritia ne voient rien. Une base du lot, ouverte par un core
d'avant, garde ses deux champs inconnus de lui : ils ne gênent ni la lecture ni l'écriture.

## Exclu

- **Un souvenir neuf qui en remplace un ancien**, sans rien effacer : le lot 2, lun-anima#278.
- **Voir la mémoire au panneau, en lecture seule** : lun-anima#279.
- **La recherche par le sens** (lun-anima#146), **écrire après chaque tour**, le portrait, le tempérament, le corps.
- **Les noms lus dans les données de l'instance** (lun-anima#149) : ni traitée, ni aggravée.
- **Donner une citation aux souvenirs d'avant** : leur journée n'est plus relue.
- **Une règle de consigne** sur la citation, au tri ou au rappel.
- **La citation dans le contexte du jour, le portrait ou le tempérament.**
- **Rejeter un souvenir dont la citation échoue** : il passe en « déduit » comme aujourd'hui.

## Ce qui reste hypothèse

- **L'effet de la citation sur les réponses du petit modèle n'est pas mesuré par ce lot.** Il rend la citation ; rien ne
  dit qu'il la lit mieux que la reformulation, qu'il cesse d'inventer, ou qu'il distingue le dit de CrOliX de celui de
  Natsume. Ce qui le mesurerait plus tard : des scènes de rappel, jouées par le vrai service, avec et sans citation,
  sur les mêmes souvenirs, comme les scènes de contrôle existantes ; un tirage payant, donc une décision de CrOliX.
- **La borne de 300 signes** est un jugement de taille. Une citation plus longue est coupée, donc plus courte que ce
  qui a été dit. Non mesuré sur de vrais souvenirs.
- **La citation gardée est celle du modèle, pas le morceau du message.** La vérification tolère casse, accents,
  apostrophes et blancs : le gardé peut les différer du message d'origine. Un gardé exact (le morceau du message) serait
  plus proche d'OpenAmika : à décider si une différence se voit en recette.
- **Les « dit » de Natsume.** Une citation de Natsume est rendue avec son auteur, mais rien n'empêche encore qu'un
  souvenir sur CrOliX repose sur une phrase de Natsume (OpenAmika l'interdit). Ce plan ne le traite pas. Et une
  phrase de Natsume peut redire le texte d'un poste : « dite par Natsume » est alors vrai du message, pas de l'idée.
- **Une citation à la première personne dans la donnée d'un tour.** Rien dans l'en-tête du rappel n'oppose « dit ce
  jour-là » à « dit maintenant ». Le jour du souvenir et le champ « qui l'a dite » sont les seuls repères : le petit
  modèle peut encore la réciter ou la prendre pour une parole du tour. Non mesuré.
- **Le contenu des vrais souvenirs en service** n'a pas été lu : ni leur nombre, ni la part de « dit ». Aucune base
  réelle n'a été ouverte pour écrire ce plan.
- **Aucun test ni banc n'a été lancé à l'écriture du plan** : les constats viennent de la lecture du code. La tâche 1
  confirmera les tests verts (garde) et rouges (citation).
- **Le rôle que l'on garde** (neutre) suppose que lun-anima#149 résoudra les noms à l'affichage : si elle choisit de les
  graver à l'écriture, il faudra y revenir.
