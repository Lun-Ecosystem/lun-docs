# Un cycle de vie par traitement : le socle

> Cadrage de lun-docs#258. **État : validé par CrOliX le 01/12, après une contradiction (§ 8).** Rien n'est codé.
> Le chantier a deux axes, chacun avec son document : l'axe assistant (`2026-12-01-axe-assistant.md`) et l'axe présence
> et émotion (`2026-12-01-axe-presence-emotion.md`). Ce document garde ce qui leur est commun, et la façon dont ils
> s'emboîtent.
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé. Ses mots sont entre
> guillemets.

## 1. Le besoin, dans ses mots

- « La priorité est de recartographier les flux et scénarios de traitement des données. […] Il faut tout reprendre à
  la base pour éviter les effets de bord d'un patch trop local. Structure complète à revoir. »
- « Règle absolue : ne te fie pas à notre code, il est entièrement à éprouver. » Et : « mes derniers retours et choix
  sont aussi à éprouver. »
- Sur les trois approches du § 4 : « Ok va pour la 1. »
- Sur le périmètre : « quand je parlais de Jarvis c'était pour ne pas oublier le second axe très important qu'est la
  présence et l'émotion, pas pour limiter le chantier ou couper des éléments, il doit être complet ».
- Sur la méthode, le 01/12 : « divise de façon méthodique le travail de l'axe assistant Jarvis et de l'axe présence
  émotionnelle. Ils peuvent vivre indépendamment, in fine ils devront s'emboîter pour que leurs flux se rejoignent ».

## 2. Ce qui a été lu

Quatre sources, lues le 30/11 et le 01/12. Aucune n'a été rejouée : tout vient de la lecture de code et de
documents, par des agents.

**Le relevé de notre code**, sur `main`, par domaine, repris par un second agent contre le code.

| | |
|---|---|
| Domaines | 19 : 6 pour Lun'Acedia, 3 pour Lun'Avaritia, 8 pour le core, 1 pour Lun'Luxuria, 1 pour les écrans |
| Traitements relevés | 240, plus l'émotion et l'humeur, relevées à part le 01/12 |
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
boîte », validée par CrOliX et livrée en code le 16/10.

**OpenAmika**, la référence de CrOliX pour la présence, lue deux fois dans son code : pour la façon dont son
assistante agit et dont un résultat lui revient ; puis pour la parole, l'émotion, la présence et la mémoire.

**Limites.**

- Aucun des projets lus n'a exactement notre forme, un centre privé et des postes autonomes : leurs façons de faire
  sont des appuis, pas des preuves.
- Pour la présence, les assistants vocaux lus n'ont ni proposition durable ni défaire. L'appui est OpenAmika, dont
  les deux plus gros fichiers ont été lus par plages, pas en entier.
- La décision d'octobre a été déployée le 18/10 et mise en observation. Aucun bilan de cette observation n'a été
  trouvé : rien ne prouve qu'elle a tenu à l'usage.
- Les sources de la veille n'ont pas été rouvertes une troisième fois. Les 267 incohérences n'ont pas été relues
  une à une.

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
- **Le Journal du core joue deux rôles** : il garde les faits, et il porte l'état de ce qui est en cours.
- **Une réponse de Natsume finie se modifie** : quand CrOliX la coupe, son texte est remplacé par ce qui a été
  entendu. Ce qu'elle commence d'elle-même part vers le corps sans que rien n'en revienne.
- **L'émotion d'une phrase est produite, puis jetée** : le modèle la choisit, le core la transmet, le corps la
  reçoit, et rien ne la lit. Ni la voix, ni la scène, ni le fil. Elle n'est gardée nulle part.

**Ce que le modèle ne règle pas.** Sur 66 incohérences prises dans dix tables et classées par un contradicteur, 19
disparaissent par construction, 39 restent des défauts ordinaires, 8 sont hors sujet. Rapporté aux 267 : environ
80 supprimées, environ 190 à corriger une par une. L'échantillon n'a pas été tiré au hasard.

## 4. Les approches

1. **Un cycle de vie par traitement, un seul écrivain, les effets dérivés.** Retenue par CrOliX le 30/11.
2. **Garder la structure et combler les trous un à un.** La plus rapide vers le rodage. C'est la voie qui a produit
   les 13 correctifs d'octobre et les cinq écarts trouvés le 30/11 dans du code écrit le jour même.
3. **Le core tient l'état, les postes exécutent.** Une seule vérité, la cohérence la plus simple ; c'est la voie de
   Home Assistant et de la plupart des projets lus. Un poste ne marche plus seul, et c'est la réécriture la plus
   lourde.

Un contradicteur a relevé **une voie entre la 1 et la 2**, que CrOliX n'a pas vue : l'écrivain unique chez
Lun'Acedia, avec l'accusé de parole côté présence, en gardant le Journal du core et les délais du chantier #255.
Elle coûte quelques jours de plus que la branche gelée. Elle laisse les états finaux qui se quittent, la fin par le
temps et ses deux horloges. Sa première marche est la même que celle de l'approche 1 (assistant § 7) : le choix peut se
confirmer après elle.

## 5. Deux axes, un socle

| | L'axe assistant | L'axe présence et émotion |
|---|---|---|
| Ce qu'il couvre | Ce que les postes font : mails, agenda, tâches, bibliothèque ; les cartes ; le Journal ; le contrat | Ce que Natsume dit, entend, remarque et ressent : la parole, la présence, la sourdine, l'émotion, le tempérament |
| Qui exécute | Les postes, et le core pour ses routines | Le core, qui écrit ; le corps, Lun'Luxuria, qui dit |
| Par où ça passe | Le contrat des postes | La liaison du core avec le corps |
| Sa référence | La veille Jarvis, la décision d'octobre | OpenAmika |
| Ce qu'il touche au core | Le Journal, les cartes, les gestes | La conversation, la parole, la présence |
| Sa preuve | Des tests, puis les écrans dans Chrome | Le banc de présence, puis le desktop |
| Son document | `2026-12-01-axe-assistant.md` | `2026-12-01-axe-presence-emotion.md` |

- **Chaque axe a son document, son plan, ses étapes, ses points à trancher**, et sa branche dans chaque dépôt qu'il
  touche. Un axe ne modifie pas le code de l'autre.
- **Ce document garde le commun** : les mots, les états, la forme d'un fait (§ 6), et l'emboîtement (§ 7).
- **La porte d'attention est la charnière.** Elle n'appartient à aucun des deux : elle reçoit de l'un et décide pour
  l'autre. Sa règle est écrite au § 7.

## 6. Le socle

### 6.1 Les mots

| Mot | Ce que c'est | Où il vit |
|---|---|---|
| **un objet** | La donnée : un mail, un événement d'agenda, une tâche, une fiche, une réponse de Natsume | Chez le poste, ou chez son fournisseur |
| **un traitement** | Une chose décidée et faite à un objet, de son début à sa fin. Il a un identifiant, une sorte, un état | Chez celui qui exécute |
| **un fait** | Ce qui s'est passé à un changement d'état d'un traitement. Écrit une fois, jamais modifié | Chez celui qui exécute, puis au core |
| **une vue** | Ce qu'un écran ou Natsume lit : calculé, jamais écrit à la main | Au core, et à l'écran du poste |

**Ce qui fait un traitement : un auteur et un effet décidé.** Ranger un mail en est un. Ouvrir un mail, qui le
marque lu, n'en est pas un : c'est l'état de l'objet qui change. Un mail déplacé dans Gmail, hors de nous, non
plus.

**Il y a donc deux cycles**, et la décision d'octobre les distinguait déjà :

- **celui de l'objet** : où est le mail, s'il est lu, s'il existe encore. Il n'a pas de fin : un objet part et
  revient ;
- **celui du traitement** : ce qu'on a décidé de lui faire. Il a une fin.

Deux choses faites au même objet sont deux traitements (CrOliX, le 30/11).

### 6.2 Les états d'un traitement

Un seul vocabulaire, pour tous les postes et le core. **Chaque sorte déclare ceux qu'elle emploie** : ranger un
mail n'en a que quatre.

| État | Ce que ça veut dire | Final |
|---|---|---|
| **proposé** | Il attend une décision de CrOliX : c'est une carte | non |
| **tenu** | Décidé, pas encore parti : le temps d'annuler ce qui ne se défait pas. Le core dit déjà « geste tenu » | non |
| **en attente** | Il attend une ressource : un plafond, une pause, un nouvel essai. Il porte la raison | non |
| **en cours** | Il s'exécute | non |
| **incertain** | Il est parti, sa fin n'est pas connue : poste tombé, délai dépassé. Jamais rejoué : une relecture le tranche | non |
| **fait** | Exécuté. Il porte son résultat, entier ou partiel | oui |
| **refusé** | CrOliX a dit non | oui |
| **échoué** | L'exécution a raté. Il porte la raison | oui |
| **retiré** | Il n'a plus lieu d'être : l'objet a changé, la proposition a expiré, un mode l'écarte. Il porte la raison | oui |
| **annulé** | Retiré pendant la tenue, quand il n'y avait pas de proposition où revenir | oui |

- **Un état final ne se quitte jamais.** Ce qui vient après est un traitement neuf, relié au premier.
- Un état final dit toujours pourquoi : un résultat, ou une raison.
- **Une transition est conditionnelle** : de tel état vers tel autre, sinon elle est refusée avec « déjà tranché ».
  Deux décisions prises au même instant sur deux écrans n'en font qu'une.
- De « tenu » à « proposé » est permis : la décision est retirée avant d'être partie, aucun final n'est quitté.
- Un client qui lit un état qu'il ne connaît pas le montre tel quel, sans pastille.

**D'où ils viennent.** L'ancêtre direct est le magasin d'actions de l'ancien écosystème : en attente, puis
confirmée, annulée, expirée, échouée ou refusée, avec sa raison. « Un final ne se quitte pas » vient des protocoles
A2A et MCP. « Tenu » vient des messageries qui retiennent un envoi. « Incertain » vient de ce que les moteurs lus
font d'une exécution coupée : ils la marquent, et ne rejouent jamais une écriture distante.

### 6.3 Les faits

La forme d'un fait vaut pour tout l'écosystème : le contrat des postes, et la liaison du core avec le corps, qui
ne passe pas par ce contrat.

| Champ | Ce qu'il dit |
|---|---|
| le traitement | Son identifiant, donné par celui qui exécute. Quand il y a une carte, c'est le sien |
| le rang | Le numéro du fait dans son traitement : 1, 2, 3 |
| la sorte | Celle du catalogue |
| l'état | L'état atteint par cette transition |
| la cause | Qui, et par quelle surface |
| l'objet | Ce que le traitement concerne, et de quoi il parle |
| le résultat | Ce qui a été fait, en deux lignes au plus, écrit par celui qui exécute |
| le lien | Le traitement que celui-ci défait, ou celui qu'il suit |
| le parent | Le traitement qui a fait naître celui-ci : une demande confiée, un tour de Natsume |
| le groupe | Le lot auquel il appartient |
| deux heures | Celle où la chose s'est passée, et celle où le fait a été écrit |

- Un fait arrive **au moins une fois** : le core le garde une seule fois, par son identifiant. C'est déjà le cas.
- **Les faits d'un traitement s'ordonnent par leur rang**, pas par leur heure : deux machines n'ont pas la même
  horloge, et le chantier #255 a buté là-dessus. Un fait rejoué ou en retard se range à son rang.
- **Les faits se gardent un temps déclaré**, puis se purgent par âge. « Jamais modifié » n'interdit pas la purge.
- Un poste d'une version d'avant envoie des faits sans traitement : chacun fait une ligne seule, comme aujourd'hui.
- « Fait » est **constaté** chez la source quand elle le permet, pas supposé du seul succès de l'appel.

Ces champs s'ajoutent au contrat, optionnels, ignorés par un core plus ancien. Si une version 2 est nécessaire, la
première marche le dira (assistant § 7).

## 7. L'emboîtement

Les deux axes se touchent en six points, tous au core. Chaque point a un côté par axe et une règle, écrite une
fois.

| Le point | Côté assistant | Côté présence | La règle |
|---|---|---|---|
| 1. La forme d'un fait | Un poste l'émet à chaque transition | Le core l'écrit pour une parole, sur les signaux du corps | Les mêmes champs (§ 6.3) |
| 2. La porte d'attention | Elle reçoit les faits des traitements | Elle décide : rien, une notification, une parole, la lettre du matin | Un traitement y passe une fois ; décider de parler ouvre une parole ; elle lit les modes du poste |
| 3. Natsume agit | Le catalogue du poste, avec la cause « Natsume » | Sa phrase, dite ou écrite, est le parent | Le champ « parent » relie la phrase au traitement |
| 4. « Annule », dit ou écrit | Défaire le dernier traitement dont elle est la cause, ou annuler une tenue | La phrase de CrOliX | Une seule règle (assistant § 2.5), quelle que soit la surface |
| 5. Un résultat revient | Le fait final d'un traitement qu'elle a lancé | Une parole qui le dit, ou un fait « pas dite » | Il passe par la porte, comme le reste : aucun chemin à part |
| 6. Ce que Natsume lit | La vue des traitements | Ses paroles, les modes, son humeur | Une seule vue ; l'humeur se calcule depuis ce qui attend côté assistant |

**Vivre indépendamment.**

- **L'axe assistant se livre sans l'axe présence** : la porte d'attention reste ce qu'elle est, à la règle « une
  fois par traitement » près.
- **L'axe présence se livre sans l'axe assistant** : une parole est un traitement du core, qui ne dépend d'aucun
  poste.
- **Ce qui se décide avant, une fois pour les deux** : les états (§ 6.2) et la forme d'un fait (§ 6.3). La première
  marche de l'axe assistant les éprouve ; l'axe présence les reprend tels quels.
- **Ce qui se fait en dernier**, quand chaque axe a prouvé sa première marche : les points 3, 4 et 5, où un flux
  passe d'un axe à l'autre.

## 8. La contradiction

Trois contradicteurs ont attaqué la première version le 30/11 : contre les cas réels (35 traitements passés un par
un), contre ses sources, contre son périmètre et son coût. Aucun n'a relu le code : ils ont lu les relevés.

| Objection | Suite |
|---|---|
| Le test du seul écrivain protège l'état, pas l'objet | Intégrée : assistant § 2.2 |
| Rien ne dit ce qu'est un traitement ; l'objet et le traitement se confondent | Intégrée : § 6.1, assistant § 2.1 |
| La garde « l'objet n'a pas changé » est floue, sans verrou | Intégrée : l'empreinte, assistant § 2.4 et assistant § 2.5 |
| Il manque la famille « ni inverse ni tenue » ; « valider une fiche se défait » était faux | Intégrée : assistant § 2.5 |
| Les états ne disent ni « issue inconnue » ni « en attente » ; « retenu » se confond avec un mot de Lun'Avaritia | Intégrée : § 6.2 |
| Ni groupe ni parent ; une demande confiée se lirait « fait » avec des cartes en attente | Intégrée : § 6.3, assistant § 2.6 |
| Un traitement peut vivre en mémoire, avec deux exécutants | Intégrée : présence § 3 |
| Les modes n'existent pas dans le modèle | Intégrée : assistant § 2.1 |
| Deux décisions au même instant, deux « défaire » du même fait | Intégrée : § 6.2, assistant § 2.5 |
| Ranger les faits par leur heure mélange deux horloges | Intégrée : le rang, § 6.3 |
| Corriger une carte change ce que le traitement va faire | Intégrée : assistant § 2.4 |
| Un inverse ne défait que l'objet, pas la règle ni l'exemple appris | Intégrée : assistant § 2.4 |
| La tenue chez le poste : pas de route, la voix, le redémarrage | Intégrée : assistant § 2.5 ; la route est à écrire au contrat |
| Une proposition n'a pas d'identité ; qui produit la proposition neuve | Tranchée : § 9 |
| Les effets de métier manquent à la liste | Intégrée : assistant § 2.3 |
| La sécurité : une suppression s'exécute sans carte | Intégrée : assistant § 2.2 |
| La porte d'attention recevrait chaque fait | Intégrée : assistant § 2.6 |
| La forme d'un fait ne vaut que pour le contrat des postes | Intégrée : § 6.3 |
| Aucune bascule n'est écrite | Intégrée : assistant § 6 |
| Pas de liste des sortes pour les mails | Intégrée en premier jet : assistant § 2.4 |
| Aucun test de frontière avant de réécrire | Intégrée : assistant § 7 |
| « Les cartes au poste » présenté comme la voie des sources : faux | Intégrée : assistant § 2.6, assistant § 4 |
| « Défaire sans délai » présenté comme la voie des sources : faux | Intégrée : assistant § 2.5 |
| « Aucun projet n'empile des délais » : faux, Fastmail | Intégrée : assistant § 2.5 |
| Les états présentés comme ceux des protocoles : forcé | Intégrée : § 6.2 |
| Le résultat incertain, l'exécution unique | Intégrée : § 6.2, assistant § 2.5 |
| L'expiration d'une proposition n'a pas de règle | Intégrée : assistant § 2.4 |
| Deux vérités pour « À trancher » | Intégrée : le poste fait foi, assistant § 2.6 |
| Tout recalculer depuis les faits est déconseillé | Intégrée : assistant § 2.2 |
| La décision d'octobre portait sur l'objet, pas sur le traitement | Intégrée : deux cycles, § 6.1 |
| Le repli en une ligne, le module générique au core, huit états : de trop | Intégrées : assistant § 2.6, § 6.2 ; le module du core est une affaire de plan |
| La cause en deux parties est de trop | Réfutée par le contradicteur lui-même : elle dit le vrai lieu |
| Une première marche plus petite | Intégrée : assistant § 7 |
| Une voie entre combler et réécrire | Écrite au § 4 ; se confirme après la première marche |
| Le volume d'un Journal où tout monte n'est pas mesuré | Ouverte : assistant § 10 |
| L'axe présence n'est appuyé par presque rien | Reprise : deux relevés faits le 01/12, présence § 3 |

L'axe présence, repris après les deux relevés du 01/12 et écrit à part, n'a pas été contesté à son tour.

## 9. Ce que CrOliX a tranché

**Le 01/12, CrOliX a validé en bloc les neuf recommandations** (« Ok je valide »). Chacune s'appuie sur
les sources lues et sur notre contexte ; elles sont gardées telles qu'elles lui ont été soumises.

- **L'axe assistant** : quatre points (assistant § 9). Défaire sans délai ; la tenue chez celui qui exécute ; ce
  qui revient après une validation défaite ; le Journal du core vide à la bascule.
- **L'axe présence et émotion** : trois points (présence § 8). Une réponse coupée ; une parole jamais dite ; quelles
  paroles au Journal.
- **Commun** : les deux points ci-dessous.

**Deux chantiers.**

- *Notre contexte.* La règle du projet est une branche et une PR par chantier et par dépôt. Les deux axes touchent
  le core à des endroits différents.
- **Recommandation : deux chantiers sous #258**, chacun avec son issue, son plan et sa PR par dépôt. Ce socle reste
  dans #258.

**Le rodage.**

- *Les sources.* La refonte du même genre, en octobre, a pris quatre jours pour un seul module. Sa règle : refaire
  plutôt que corriger quand un même endroit a déjà été corrigé deux fois.
- *Notre contexte.* Il était visé le 08/12, sans rien de neuf sur l'instance après le 04/12. Le lancer maintenant
  éprouverait des chemins d'écriture qui vont être réécrits.
- **Recommandation : ne pas fixer de date maintenant.** La fixer quand la première marche de l'axe assistant est
  prouvée et que son plan donne des durées. Le rodage peut commencer quand les mails de Lun'Acedia et le Journal du
  core ont basculé (assistant § 7, étapes 1 à 4). L'axe présence n'a pas à être fini : il se rode sur le desktop.

## 10. Non vérifié

- Les relevés et les rapports ont été lus par Claude ; le code et les sources qu'ils citent, non.
- Les objections du § 8 viennent de trois lectures des relevés, pas du code.
- Que les champs du § 6.3 tiennent dans le contrat sans rupture.
- Le code de l'ancien écosystème qui applique sa décision d'octobre : seule la décision a été relue.
- L'emboîtement du § 7 et les documents des deux axes, écrits le 01/12, n'ont pas été contestés.
- Ce qui est propre à un axe est dans son document.
