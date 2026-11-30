# Un cycle de vie par traitement

> Cadrage de lun-docs#258. **État : proposé, à contester, puis à valider par CrOliX.** Rien n'est codé.
> Périmètre : l'aspect « Jarvis » de l'écosystème (les postes, ce qu'ils font, les cartes, le Journal, le contrat).
> La présence et le compagnon se verront plus tard (CrOliX, le 30/11).
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé. Ses mots sont entre
> guillemets.

## 1. Le besoin, dans ses mots

- « La priorité est de recartographier les flux et scénarios de traitement des données. […] Il faut tout reprendre à
  la base pour éviter les effets de bord d'un patch trop local. Structure complète à revoir. »
- « Règle absolue : ne te fie pas à notre code, il est entièrement à éprouver. » Et : « mes derniers retours et choix
  sont aussi à éprouver. »
- Sur les trois approches du § 4 : « Ok va pour la 1. Ce chantier de restructuration se limite à l'aspect Jarvis du
  projet, on verra l'axe présence et compagnon plus tard. »

## 2. Ce qui a été lu

Trois sources, lues le 30/11. Aucune n'a été rejouée : tout vient de la lecture de code et de documents.

**Le relevé de notre code**, sur `main`, par domaine, repris par un second agent contre le code.

| | |
|---|---|
| Domaines | 18 (6 pour Lun'Acedia, 3 pour Lun'Avaritia, 7 pour le core, 1 pour Lun'Luxuria, 1 pour les écrans) |
| Traitements relevés | 240 |
| Corrections faites à la vérification | 161 |
| Chemins ou traitements que le premier relevé avait manqués | 140 |
| Incohérences confirmées dans le code | 267 |
| Traitements dont l'état final peut être quitté | 57 |
| Éléments du code absents de tout relevé | 69 sur 860 contrôlés |

Ce relevé dit ce que le code fait. Il ne fonde pas le modèle : il est ce qu'on lui confronte.

**Une veille sur des projets d'automatisation de type Jarvis**, en huit familles : la domotique ouverte (Home
Assistant, openHAB), les assistants vocaux ouverts, les assistants personnels à modèle de langage, l'exécution
durable avec un humain dans la boucle (Temporal, LangGraph), les assistants de mails et d'agenda (Inbox Zero, le
protocole JMAP), les protocoles entre un agent central et des agents distants (A2A, MCP), le journal et les
événements, un centre et des modules autonomes. Chaque rapport a été contre-lu par un second agent, qui a rouvert
174 sources, corrigé 77 affirmations et en a retiré 30.

**L'ancien écosystème**, gardé en archive : sa décision du 12/10/2026, « un seul cycle de vie pour un élément de la
boîte » (ADR-033 de l'archive), validée par CrOliX et livrée en code le 16/10.

**Limites.** Aucun des projets lus n'a exactement notre forme, un centre privé et des postes autonomes : leurs
façons de faire sont des appuis, pas des preuves. Les sources de la veille n'ont pas été rouvertes une troisième
fois. Les 267 incohérences n'ont pas été relues une à une.

## 3. Le défaut, en une phrase

**Chaque chemin d'écriture décide seul de ce que l'objet devient et de qui l'apprend.**

C'est la phrase de la décision d'octobre, écrite après 13 correctifs en 30 jours sur trois fichiers de l'ancien
écosystème. Le nouvel écosystème a refait le défaut. Exemples relevés sur `main` :

- **Ranger un mail a cinq chemins** : l'écran du poste, le catalogue d'actions appelé par le core, une carte de
  l'agent du poste, un geste relayé par le core, le tri automatique. Par l'écran, rien ne part vers le core ; par le
  catalogue, rien non plus ; par une carte de l'agent, un signal part ; par le tri, un événement part, mais pas
  toujours.
- **Annuler n'a pas de règle.** Le core retient ses gestes 5 secondes avant de les envoyer. Lun'Acedia exécute tout
  de suite puis laisse défaire sans délai, tant que le mail n'a pas changé. Ses cartes d'agent se défont une fois,
  sans délai. Lun'Avaritia laisse 30 secondes à son serveur et 5 à son écran. « Annule » dit à Natsume ne contrôle
  aucun délai.
- **Un état final se quitte** dans 57 traitements : une proposition validée redevient « en attente » par une
  annulation, « corrigée » par une correction, et personne n'en est prévenu de la même façon.
- **Le Journal du core joue deux rôles** : il garde les faits, et il porte l'état de ce qui est en cours. Le
  chantier #255 a voulu modifier une même entrée tout au long d'un traitement ; il a fallu une « fin nette », puis
  un délai, puis une marge entre deux horloges, puis une règle pour les faits arrivés en retard.

## 4. Les approches

1. **Un cycle de vie par traitement, un seul écrivain, les effets dérivés.** Retenue par CrOliX le 30/11.
2. **Garder la structure et combler les trous un à un.** La plus rapide vers le rodage. C'est la voie qui a produit
   les 13 correctifs d'octobre et les cinq écarts trouvés le 30/11 dans du code écrit le jour même.
3. **Le core tient l'état, les postes exécutent.** Une seule vérité, la cohérence la plus simple ; c'est la voie de
   Home Assistant. Un poste ne marche plus seul, et c'est la réécriture la plus lourde.

## 5. Le modèle

### 5.1 Quatre mots

| Mot | Ce que c'est | Où il vit |
|---|---|---|
| **un objet** | La donnée : un mail, un événement d'agenda, une tâche, une fiche | Chez le poste, ou chez son fournisseur |
| **un traitement** | Une chose faite à un objet, de son début à sa fin. Il a un identifiant, une sorte, un état | Chez celui qui exécute |
| **un fait** | Ce qui s'est passé à un changement d'état d'un traitement. Écrit une fois, jamais modifié | Chez celui qui exécute, puis au core |
| **une vue** | Ce qu'un écran ou Natsume lit : calculé depuis les faits, jamais écrit à la main | Au core, et à l'écran du poste |

Deux choses faites au même objet sont deux traitements (CrOliX, le 30/11).

### 5.2 Les états d'un traitement

Les mêmes pour toutes les sortes, chez tous les postes et au core.

| État | Ce que ça veut dire | Final |
|---|---|---|
| **proposé** | Il attend une décision de CrOliX : c'est une carte | non |
| **retenu** | Décidé, pas encore parti : le temps d'annuler ce qui ne se défait pas | non |
| **en cours** | Il s'exécute | non |
| **fait** | Exécuté. Il porte son résultat | oui |
| **refusé** | CrOliX a dit non | oui |
| **échoué** | L'exécution a raté. Il porte la raison | oui |
| **retiré** | Il n'a plus lieu d'être : l'objet a changé, la proposition a expiré. Il porte la raison | oui |
| **annulé** | Retiré pendant la retenue, quand il n'y avait pas de proposition où revenir | oui |

- **Un état final ne se quitte jamais.** Ce qui vient après est un traitement neuf, relié au premier (§ 5.5).
- Un état final dit toujours pourquoi : un résultat, ou une raison.
- Passer de « retenu » à « proposé » est permis : c'est une décision retirée avant d'être partie.

Ces états sont ceux des protocoles lus (A2A, MCP : des états terminaux d'où l'on ne sort plus, et un état « attend
l'humain » à part) et ceux des actions de l'ancien écosystème (en attente, puis une issue avec sa raison).

### 5.3 Un seul écrivain

Chez chaque poste, **un seul module écrit l'état des traitements**. Il ne reçoit que des transitions, chacune avec
sa cause.

- **Tous les chemins l'appellent** : l'écran du poste, le catalogue d'actions, l'agent du poste, le geste relayé
  par le core, une règle, une horloge, la synchronisation avec le fournisseur.
- **La cause** dit qui et par où : une règle, un modèle, CrOliX, Natsume, l'agent du poste, une horloge, la source ;
  et la surface : l'écran du poste, le panneau du core, la voix, le catalogue.
- **Un test garantit** qu'aucun autre fichier n'écrit ces tables. Un chemin neuf qui les écrirait à côté fait
  échouer la suite.

Le core est lui aussi quelqu'un qui exécute, pour ce qui est à lui : une demande confiée à un poste, le passage
d'une routine. Il a le même module, pour ses traitements à lui.

### 5.4 Les effets, dérivés une seule fois

À chaque transition, ce module en tire une fois ce qui en découle. Plus aucun chemin ne le redécide.

1. **Le fait**, écrit dans la même transaction que le changement d'état.
2. **Ce qui part vers le core** : ce fait, par le flux d'événements du contrat.
3. **Ce que les écrans du poste rafraîchissent.**
4. **La notification du poste**, quand il marche seul.

« Tout monte » (CrOliX, le 30/11) devient vrai par construction : un changement d'état ne peut pas avoir lieu sans
son fait. Le tri de ce qui se montre se fait à l'affichage, pas à l'émission ; c'est ainsi que Home Assistant
enregistre tout et filtre son journal.

### 5.5 Annuler et défaire

Deux choses différentes, qui portent aujourd'hui le même nom.

**Défaire ce qui se défait.** La plupart des gestes se défont : ranger un mail, l'archiver, le mettre à la
corbeille, cocher une tâche, valider une fiche.

- Chaque sorte d'action déclare son **inverse** dans le catalogue du poste.
- Le geste s'exécute tout de suite. Défaire est **un traitement neuf**, de la sorte inverse, qui pointe vers celui
  qu'il défait.
- Il est accepté **tant que l'objet est dans l'état où le premier l'a laissé**. Sinon il est refusé, avec sa
  raison (« le mail a changé depuis »). **Aucun délai n'est compté** : c'est l'état qui garde, pas l'horloge.
- Le premier traitement reste « fait », pour toujours. La vue dit qu'il a été défait depuis (§ 5.7).

**Retenir ce qui ne se défait pas.** Envoyer un mail, supprimer pour de bon.

- La sorte d'action déclare une **retenue** au lieu d'un inverse.
- **Celui qui exécute retient** : le traitement passe par « retenu » avant de partir. Un seul délai, tenu à un
  seul endroit, vérifié par son serveur.
- Annuler pendant la retenue le ramène à « proposé », ou le clôt « annulé ». Après, la réponse est une erreur
  nommée : « trop tard ».

C'est ce que font les projets lus : une messagerie retient un envoi avant qu'il parte et répond « trop tard »
ensuite (JMAP, « annuler l'envoi ») ; ce qui est fait se corrige par une action neuve qui laisse l'ancienne intacte
(Temporal, A2A). Aucun projet lu n'empile des délais à l'écran, au module et au centre. L'ancien écosystème ne
comptait aucun délai après l'exécution non plus.

**Ce que ça remplace.** Le délai de 5, 10 et 15 secondes du chantier #255 ; les 30 secondes de Lun'Avaritia ; la
retenue de 5 secondes que le core applique à tous ses gestes, y compris à ceux qui se défont.

### 5.6 Les faits, et le contrat

Un fait est un événement du contrat, avec en plus de ce qu'il porte aujourd'hui :

| Champ | Ce qu'il dit |
|---|---|
| le traitement | L'identifiant du traitement, donné par celui qui exécute. Quand il y a une carte, c'est le sien |
| la sorte | La sorte d'action, celle du catalogue |
| l'état | L'état atteint par cette transition |
| la cause | Qui, et par quelle surface |
| l'objet | Ce que le traitement concerne, et de quoi il parle |
| le résultat | Ce qui a été fait, en deux lignes au plus, écrit par celui qui exécute |
| le lien | Le traitement que celui-ci défait, ou celui qu'il suit |

- Un fait arrive **au moins une fois** : le core le garde une seule fois, par son identifiant. C'est déjà le cas.
- Un fait rejoué, en retard ou dans le désordre ne casse rien : il s'ajoute à sa place, par son heure.
- **Tout état se relit** : les cartes restent chez le poste, le core les relit sur un signal et, plus lentement,
  de lui-même. C'est la voie des protocoles lus : les signaux se perdent ou se répètent, la lecture fait foi.
- L'importance d'un fait ne change pas : le poste la propose, le core décide de l'attention. Ce chantier ne touche
  pas à la porte d'attention.

Ces champs s'ajoutent au contrat. S'ils tiennent sans rupture ou s'il faut une version 2, le plan le dira.

### 5.7 Au core : le Journal est une vue

- **Les faits ne se modifient jamais.** Le core garde déjà chaque événement une fois.
- **Une ligne du Journal est un traitement**, calculé depuis ses faits : son état est celui du dernier fait, son
  résultat aussi, ses étapes sont ses faits.
- **Les traitements reliés se replient en une ligne** : une validation, puis ce qui la défait, puis la proposition
  qui revient. La ligne montre le dernier état ; dépliée, elle montre toute l'histoire. Deux traitements sans lien
  sur le même mail restent deux lignes.
- **« À trancher » est une vue** : les traitements « proposés », relus chez les postes.
- **Une pastille se calcule**, depuis l'état : elle ne s'écrit pas.
- Il n'y a plus d'entrée « close », plus de délai compté au core, plus de règle pour un fait arrivé en retard.

Si le calcul à chaque lecture coûte trop, le core tient une table de travail remplie depuis les faits et
reconstructible à tout moment. C'est une affaire de plan, pas de modèle.

### 5.8 Natsume

- **Elle lit la même vue que le panneau** : pas de chemin à part pour elle.
- **Elle agit par la même porte** : ses outils appellent le catalogue du poste, qui appelle le module, avec la cause
  « Natsume ». Ce qu'elle fait monte donc comme le reste, et se défait comme le reste.
- Ce qu'elle a le droit de faire seule reste hors de ce chantier (§ 10) ; le modèle en donne la prise : une sorte
  d'action et une cause.

## 6. Ce que CrOliX verra changer

- **Annuler une validation ne dépend plus d'un délai.** Le bouton « Annuler » de la notification reste 5 secondes
  à l'écran, par commodité ; après, défaire reste possible depuis le Journal du poste tant que l'objet n'a pas
  changé.
- **Une validation défaite ramène la carte.** C'est une proposition neuve, reliée à la première ; dans le Journal
  du core, une seule ligne, « À trancher », avec son histoire dépliable.
- **Un geste fait à l'écran du poste est au Journal du core**, comme un geste fait depuis le core ou demandé à
  Natsume, avec la même phrase.
- **Un geste parti du panneau du core s'exécute tout de suite** quand il se défait. Seuls l'envoi et la suppression
  attendent, chez le poste.
- **Un poste injoignable se dit tout de suite**, et non au bout de 5 secondes.
- **Lun'Avaritia** : rétablir un brouillon refusé n'a plus de limite de 30 secondes.

## 7. Nos choix, après la veille

| Choix | Ce qu'il devient |
|---|---|
| Le poste exécute et écrit son résultat | Gardé |
| Une entrée du Journal modifiée tout au long d'un traitement | **Changé** : des faits jamais modifiés, une ligne calculée |
| La fin nette | Gardée, et plus simple : un état final ne se quitte pas, sans délai à attendre |
| Défaire plus tard est une chose neuve | Gardé : un traitement neuf, relié au premier |
| Un délai d'annulation par le temps, à trois endroits | **Changé** : l'état garde ce qui se défait ; une retenue, à un endroit, pour le reste |
| « Tout monte » | Gardé, par construction ; le tri se fait à l'affichage |
| Le poste choisit la clé d'un traitement | Gardé, avec en plus un lien vers ce qu'il défait ou suit |
| Les cartes vivent au poste, le core les relit | Gardé |
| La pastille calculée à la lecture | Gardé, et étendu : toute la ligne se calcule |
| La sécurité passe par les cartes | Gardé |
| Un poste marche seul | Gardé : c'est lui qui tient l'état |
| Natsume peut tout faire | Hors périmètre ; la veille dit : des droits par sorte d'action |

## 8. Ce que devient le chantier #255

Son besoin tient toujours : le résultat de ce qu'un poste fait monte au core, et Natsume le lit.

- **Gardé** : la phrase du résultat, écrite par le poste, la même à son écran et au core ; « De : … » ; le nom du
  groupe ; les pastilles « À savoir » et « Sans suite » ; la ligne de résultat et le groupe dans les écrans du
  Journal.
- **À refaire sur le modèle** : la clé de traitement ; l'entrée modifiée et sa fin par le temps ; les délais de
  10 et 15 secondes ; la règle du signal qui entre au Journal quand il porte un résultat ; les gestes de l'écran
  ajoutés un à un.
- Sa PR lun-docs#256 reste en brouillon ; ses branches de code ne sont pas poussées. Le plan dira ce qui se
  reprend.

## 9. L'ordre proposé

Chaque étape se livre seule et se termine par le test du § 5.3.

1. **Le contrat et les mots** : les états, la forme d'un fait, l'inverse ou la retenue dans le catalogue.
2. **Lun'Acedia, les mails** : le tri, les gestes à la main, l'annulation. C'est là qu'il y a le plus de chemins.
3. **Le core** : le Journal et « À trancher » comme des vues.
4. **Lun'Acedia, le reste** : les cartes de l'agent, l'agenda, les tâches.
5. **Lun'Avaritia** : les brouillons, les lots, les notes.
6. **Les traitements du core** : ses gestes, la demande confiée, les routines.

La durée n'est pas estimée : c'est le travail du plan. **Le rodage du 08/12 ne tient pas tel quel.**

## 10. Hors périmètre

- La présence et le compagnon : la voix de Lun'Luxuria, la porte d'attention, la parole spontanée, le tour de
  parole, la personnalité.
- Les droits de Natsume et la table des ordres.
- Ce que le relevé a trouvé et qui n'est pas un traitement : les 267 incohérences se trient au plan, étape par
  étape ; celles qui restent deviennent des issues.
- Les fronts des satellites.

## 11. Ce que CrOliX a à trancher

1. **Défaire sans délai, gardé par l'état.** Le 30/11, il avait demandé un délai aligné « pour éviter tout cas hors
   de contrôle ». Ici le cas disparaît autrement : défaire ne modifie plus rien, c'est un traitement neuf.
2. **La retenue passe du core à celui qui exécute**, et ne vaut plus que pour ce qui ne se défait pas.
3. **Une validation défaite ramène une proposition neuve**, repliée dans la même ligne du Journal.
4. **Le rodage** : sa date, une fois le plan écrit.

## 12. Non vérifié

- Que les champs du § 5.6 tiennent dans le contrat sans rupture.
- Le coût d'un Journal calculé à la lecture, sur le volume d'une vraie journée.
- Que chaque sorte d'action du catalogue de Lun'Acedia a bien un inverse ou une retenue : à dresser au plan.
- Le code de l'ancien écosystème qui applique sa décision d'octobre : seule la décision a été relue.
- La raison pour laquelle Inbox Zero a abandonné ses propositions à valider : non trouvée.
