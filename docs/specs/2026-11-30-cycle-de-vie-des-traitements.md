# Un cycle de vie par traitement

> Cadrage de lun-docs#258. **État : proposé, contesté une fois (§ 12), à valider par CrOliX.** Rien n'est codé.
> Périmètre : complet, sur deux axes. L'automatisation : les postes, ce qu'ils font, les cartes, le Journal, le
> contrat. La présence et l'émotion : la voix, la parole, l'attention, ce que Natsume commence d'elle-même.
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
temps et ses deux horloges. Sa première marche est la même que celle de l'approche 1 (§ 10) : le choix peut se
confirmer après elle.

## 5. Le modèle

### 5.1 Les mots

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

### 5.2 Les états d'un traitement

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

### 5.3 L'objet

- **Un objet ne s'écrit que de deux façons** : par l'exécution d'un traitement, ou par la synchronisation avec sa
  source. Aucun écran, aucune route n'écrit un mail à côté.
- **Un changement venu de la source n'est pas un traitement.** Il produit un signal « l'objet a changé », avec la
  cause « la source ». Ce signal met à jour les compteurs ; il n'entre pas au Journal comme une action.
- **Chaque changement d'un objet fait réévaluer ses traitements non finis** : un mail supprimé dans Gmail retire sa
  proposition, avec sa raison.
- **Un mode est un état d'objet** : la sourdine, la pause, un plafond atteint. Il a un seul écrivain, et chaque
  changement est un fait. Un traitement qu'un mode écarte ou met en attente en porte la raison.

### 5.4 Un seul écrivain

Chez chaque poste, **un seul module écrit l'état des traitements et exécute leurs effets sur les objets**. Il ne
reçoit que des transitions, chacune avec sa cause.

- **Tous les chemins l'appellent** : l'écran du poste, le catalogue d'actions, l'agent du poste, le geste relayé
  par le core, une règle, une horloge, la synchronisation.
- **La cause** dit qui et par où : une règle, un modèle, CrOliX, Natsume, l'agent du poste, une horloge, la source ;
  et la surface : l'écran du poste, le panneau du core, la voix, le catalogue.
- **C'est aussi le seul endroit qui refuse.** Une sorte qui passe par une carte (§ 5.6) ne s'exécute pas sans être
  passée par « proposé », quel que soit le chemin. Aujourd'hui, une suppression demandée par le catalogue s'exécute
  sans carte.
- **Un test garantit** qu'aucun autre fichier n'écrit ni les tables des traitements, ni les objets, chez le
  fournisseur comme dans la copie locale. Un chemin neuf qui écrirait à côté fait échouer la suite.

**Ce n'est pas un journal d'événements à rejouer.** Le poste garde l'état courant de chaque traitement dans une
table ordinaire, et ajoute un fait à chaque transition, dans la même transaction. Il lit son état directement. Les
sources lues déconseillent de tout recalculer depuis les faits dans un petit système.

### 5.5 Les effets, dérivés une seule fois

À chaque transition, ce module en tire une fois ce qui en découle. Plus aucun chemin ne le redécide.

1. **Le fait.**
2. **Ce qui part vers le core** : ce fait.
3. **Ce que les écrans du poste rafraîchissent.**
4. **La notification du poste**, quand il marche seul.
5. **Les effets de métier** : l'exemple appris, la règle créée par « retenir pour cet expéditeur », le règlement de
   la proposition. Aujourd'hui ils dépendent du chemin pris.
6. **La réévaluation des autres traitements non finis du même objet** : archiver un mail dont une proposition
   attend la retire, avec sa raison. Aujourd'hui elle reste en attente.

« Tout monte » (CrOliX, le 30/11) devient vrai par construction pour ce qui est décidé. Le tri de ce qui se montre
se fait à l'affichage ; c'est ainsi que Home Assistant enregistre tout et filtre son journal.

### 5.6 Ce que chaque sorte déclare

Dans le catalogue du poste, une sorte d'action dit, une fois :

- **les états qu'elle emploie** ;
- **comment elle se défait** : un inverse, une tenue, ou « définitif » (§ 5.7) ;
- **son empreinte** : ce qu'on regarde de l'objet pour savoir s'il a changé. Pour un mail, ses boîtes, pas « lu »
  ni les étiquettes que Gmail pose seul ;
- **ce que son inverse couvre** : défaire une correction retire-t-il la règle créée, l'exemple appris ;
- **quand sa proposition expire**, et ce qu'elle devient alors : « retirée », avec sa raison ;
- **si elle passe par une carte**, selon la cause. C'est la prise des droits de Natsume (§ 11).

Valider, corriger et refuser ne sont pas des sortes : ce sont les décisions d'un traitement « proposé ». Corriger
est une validation qui porte une entrée modifiée ; le fait garde ce qui était proposé et ce qui a été fait.

**Les mails de Lun'Acedia**, premier jet, à vérifier au plan :

| Sorte | Un traitement | Se défait par |
|---|---|---|
| Ranger dans une boîte | oui | son inverse : le remettre où il était |
| Archiver | oui | son inverse |
| Mettre à la corbeille | oui | son inverse : l'en sortir |
| Signaler comme spam | oui | son inverse, qui n'existe pas aujourd'hui |
| Poser ou retirer une étiquette | oui | son inverse |
| Lu, non lu | non : l'état de l'objet | |
| Créer une règle de tri | oui | son inverse : la retirer. Ce qu'elle a déjà rangé reste rangé |
| Envoyer un mail | oui | une tenue |
| Supprimer pour de bon, jeter un brouillon | oui | une tenue, et une carte pour un agent |

**Un lot** (500 mails rangés d'un coup) est un groupe : un traitement par mail, pour que chacun se défasse sur son
propre état, et une seule ligne au Journal. Ce qui monte au core pour un lot, un fait par mail ou un fait pour le
groupe, se décide au plan, après mesure.

### 5.7 Défaire, tenir, définitif

Trois familles. Elles portent aujourd'hui le même nom, « annuler ».

**Ce qui se défait.** Ranger, archiver, mettre à la corbeille, cocher une tâche.

- Le geste s'exécute tout de suite. Défaire est **un traitement neuf**, de la sorte inverse, qui pointe vers celui
  qu'il défait. Un seul inverse vivant par traitement.
- Il est accepté **tant que l'empreinte de l'objet est celle que le premier a laissée**, relue chez la source et
  non dans la copie locale, sous un verrou par objet. Sinon il est refusé, avec sa raison.
- **Aucun délai n'est compté** : c'est l'état qui garde, pas l'horloge.
- Le premier traitement reste « fait », pour toujours.

**Ce qui se tient.** Envoyer un mail, supprimer pour de bon.

- **Celui qui exécute tient** : le traitement passe par « tenu » avant de partir. Une seule durée, déclarée par la
  sorte, écrite avec son échéance, vérifiée par son serveur. Elle doit suffire à la voix, plus lente que l'écran.
- Un écran peut montrer un délai plus court que la tenue réelle, jamais plus long.
- Annuler pendant la tenue le ramène à « proposé », ou le clôt « annulé ». Après, la réponse est « trop tard ».
- **Seul le poste dit « annulé ».** Une annulation demandée par le core peut arriver trop tard : le core montre ce
  que le poste répond, jamais ce qu'il a demandé.
- **Si le poste redémarre pendant la tenue**, le traitement ne part pas : il revient à « proposé ».
- Un traitement parti dont la fin n'est pas connue est « incertain ». Il n'est jamais rejoué ; il porte une clé
  stable, donnée au fournisseur quand il en accepte une, pour qu'un double envoi soit refusé.

**Ce qui est définitif.** Ni inverse, ni tenue sensée : valider une fiche, fusionner deux fiches, recevoir un lot
de la nuit, « Vu », une parole dite, une notification envoyée.

- La sorte le déclare. Sa règle : une carte quand l'effet compte, rien quand il est sans danger.
- Ce qui peut s'interrompre en cours, une parole, s'interrompt : la fin est « fait », avec un résultat partiel.

**Ce que disent les sources.**

- La tenue chez celui qui exécute, avec « trop tard » : c'est JMAP et « annuler l'envoi ». Fastmail montre 15
  secondes à l'écran pour 20 de tenue réelle : deux durées, la visible la plus courte.
- Défaire par une action neuve qui laisse l'ancienne intacte : c'est Temporal et A2A.
- **Défaire sans délai, gardé par l'état de l'objet : aucun projet lu ne le fait tel quel.** C'est un avis de
  Claude. Le plus proche, selon la veille : un client de mail ouvert où chaque tâche déclare si elle se défait et
  prépare son inverse à l'aller ; et, chez nous, ce que Lun'Acedia fait déjà pour ses mails.
- L'ancien écosystème ne défaisait rien après l'exécution. Il faisait expirer ses propositions, à 2 ou 24 heures
  selon la sorte.

**Ce que ça remplace.** Le délai de 5, 10 et 15 secondes du chantier #255 ; les 30 secondes de Lun'Avaritia ; la
tenue de 5 secondes que le core applique à tous ses gestes, y compris à ceux qui se défont.

**« Annule » dit à Natsume** défait le dernier traitement dont elle est la cause, par son inverse ; ou annule un
traitement tenu ; ou répond « trop tard » s'il est définitif.

### 5.8 Les faits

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
première marche le dira (§ 10).

### 5.9 Au core : le Journal est une vue

- **Les faits ne se modifient jamais.** Le core garde déjà chaque événement une fois.
- **Une ligne du Journal est un traitement** : son état est celui de son dernier fait, son résultat aussi, ses
  étapes sont ses faits.
- **Deux traitements reliés font deux lignes**, chacune disant son lien : « défait par… », « défait… ». Un
  contradicteur a jugé le repli en une seule ligne de trop pour un cas rare ; il se décidera avec le design.
- **Un parent lit ses enfants** : une demande confiée dont une carte attend encore se montre « À trancher », même
  si son dernier fait dit « fait ».
- **« À trancher » est une vue des traitements « proposés ». Le poste fait foi** : le core garde ce que les faits
  lui ont appris, relit les cartes sur un signal et, plus lentement, de lui-même, et se corrige sur le poste. La
  plupart des projets lus font l'inverse et tiennent la proposition au centre ; ce choix est minoritaire, gardé
  parce qu'un poste doit marcher seul.
- **Tout ce qui lit des traitements lit la vue** : la mémoire des refus de Lun'Avaritia aussi, pour qu'un brouillon
  refusé puis rétabli ne reste pas écarté.
- **Une pastille se calcule.** Il n'y a plus d'entrée « close », plus de délai compté au core.
- **La porte d'attention voit un traitement une fois**, à son premier fait, puis une seconde fois seulement s'il
  finit « échoué » ou « incertain ». Sans cette règle, un traitement notifierait à chaque transition.

Le core tient pour cela une table de travail, remplie depuis les faits et reconstructible à tout moment.

### 5.10 Natsume

- **Elle lit la même vue que le panneau** : pas de chemin à part pour elle.
- **Elle agit par la même porte** : ses outils appellent le catalogue du poste, qui appelle le module, avec la cause
  « Natsume ». Ce qu'elle fait monte donc comme le reste, et se défait comme le reste.
- Ce qu'elle demande à un poste est le parent de ce qui en naît : la chaîne se lit de sa phrase jusqu'à la carte.
- Ce qu'elle a le droit de faire seule n'est pas encore écrit (§ 11) ; le modèle en donne la prise : une sorte, une
  cause, et le module qui refuse.

### 5.11 La présence et l'émotion

Le second axe : ce que Natsume dit, entend, remarque et ressent. Les contradicteurs sont d'accord : **le modèle ne
s'y applique pas en entier.** Une partie y gagne, une partie n'a rien à y gagner.

**Ce qui y gagne : la parole, comme un traitement du core.**

Relevé sur `main` : une annonce d'urgence, un rappel, une parole spontanée partent du core vers le corps, qui les
dit ou non, et rien ne revient. Le réglage « parole spontanée », coupé sur le poste, n'est jamais transmis : le
core écrit la phrase, le poste la jette. Natsume ne sait pas pourquoi elle a été coupée, ni qu'une liaison perdue a
fait manquer ses paroles.

| État | Pour une parole |
|---|---|
| en cours | Écrite par le core, remise au corps |
| incertain | Le corps n'a rien renvoyé : liaison perdue |
| fait | Dite, en entier ou jusqu'à une coupure, avec la raison de la fin |
| retiré | Jamais dite, avec la raison : sourdine, absence, réglage, phrase plus récente, rien à dire |
| échoué | Le modèle ou la voix a raté |

- **Le core tient ce traitement ; le corps rend des signaux**, avec l'identifiant de la parole : elle a commencé,
  elle est finie, elle a été coupée à tel endroit, elle n'a pas été dite et pourquoi. Le dernier signal est la
  transition finale.
- **Une parole dite est définitive.** Couper l'interrompt ; se reprendre est une parole neuve, reliée à la
  première.
- **Rien ne ralentit le premier mot** : les signaux partent pendant et après la parole, ils ne s'attendent jamais.
- **L'émotion d'une phrase est une donnée de la parole** : elle voyage avec sa phrase, et se garde dans le
  résultat. Aujourd'hui elle est jetée.
- « Vu », « Plus tard » et la demande confiée deviennent de la même façon des traitements du core. « Plus tard »
  est un effet qui tombe au jour suivant : sa fin est un fait de l'horloge.

**C'est la forme d'OpenAmika**, lue dans son code le 01/12.

- Deux processus : le cerveau garde l'état du tour, la couche de voix émet des signaux qui portent tous
  l'identifiant du tour. Un signal dit que la voix a commencé ; un autre que la voix est réellement finie, ce qui
  n'est pas la fin du texte.
- **Une parole coupée reste**, avec le texte qu'elle avait écrit, marquée « coupée ». Au tour suivant, l'assistante
  lit ce qu'elle s'apprêtait à dire et à peu près où elle a été coupée : un repère estimé par la voix, pas le
  texte joué. Chez nous, le texte écrit est remplacé par ce qui a été entendu.
- **Une parole jamais commencée disparaît** de l'historique, sans raison gardée. Mais quand elle n'a pas pu prendre
  la parole d'elle-même, son journal de réflexion le note, et elle le sait.
- **Elle ne garde en mémoire que les tours dits en entier**, ni coupés ni jetés. Savoir ce qui a vraiment été dit
  décide donc de ce dont elle se souvient.
- **L'émotion va par phrase**, écrite par le modèle : un seul message par phrase porte le son, l'émotion et le
  texte, et le visage change au début de cette phrase. C'est aussi notre découpage.
- Pour parler d'elle-même : quelqu'un de connecté, aucun tour en cours, la voix réellement finie, un silence de 30
  ou 90 secondes, et pas plus de deux prises de parole de suite sans réponse. Sinon elle abandonne, sans file.
- Elle n'a ni humeur calculée, ni présence plus riche que « connecté », ni raison gardée pour une parole jetée.

**Ce qui n'y gagne rien.**

- **Le tour parlé, ses essais, sa retenue, sa reprise, le haut-parleur** : des automates en mémoire, à la
  milliseconde. Ils restent locaux et ne rendent que leurs signaux. Un fait par fragment coûterait du délai et du
  bruit.
- **Présent, absent, occupé, en sourdine** : un état courant, où la dernière valeur l'emporte. Ce sont des modes
  (§ 5.3) : un seul écrivain sur le poste, un fait à chaque changement. Aujourd'hui ils voyagent en drapeaux dans
  un battement, et certains ne partent jamais.
- **La porte d'attention** écrit déjà une ligne par décision, jamais modifiée. Ses défauts sont ordinaires. Reste à
  dire laquelle de ses deux décisions fait foi, à l'arrivée ou à l'envoi, et que « Vu » retire une notification
  encore en file.
- **Le tempérament** tient déjà : chaque version s'ajoute, aucune ne se modifie, une restauration est une version
  de plus, et chaque version laisse un événement.
- **L'humeur** tient déjà : c'est une tension calculée à chaque tour depuis ce qui attend, jamais écrite. Une vue.

**Ce qui manque, et qui n'est pas affaire de modèle.** La liste des émotions n'a aucun écran : elle ne s'écrit que
par un script. Le corps ne fait rien de l'émotion qu'il reçoit. Le tempérament ne se lit sur aucun écran.
L'humeur ne touche ni l'émotion ni le corps. Ce sont des manques de produit, à placer sur l'axe de la présence.

## 6. Ce que CrOliX verra changer

- **Annuler une validation ne dépend plus d'un délai.** Le bouton « Annuler » de la notification reste 5 secondes
  à l'écran, par commodité ; après, défaire reste possible depuis le Journal du poste tant que le mail n'a pas
  bougé.
- **Un geste fait à l'écran du poste est au Journal du core**, comme un geste fait depuis le core ou demandé à
  Natsume, avec la même phrase.
- **Un geste parti du panneau du core s'exécute tout de suite** quand il se défait. Seuls l'envoi et la suppression
  attendent, chez le poste.
- **Un poste injoignable se dit tout de suite**, et non au bout de 5 secondes.
- **Archiver un mail retire sa carte** : elle ne reste plus « à trancher » pour rien.
- **Lun'Avaritia** : rétablir un brouillon refusé n'a plus de limite de 30 secondes.
- **Ce que Natsume n'a pas pu dire se sait** : une parole écartée par la sourdine, jetée par un réglage ou perdue
  avec la liaison laisse un fait. Elle le sait, et CrOliX peut le lire.
- **Une réponse coupée garde son texte**, avec l'endroit où elle a été coupée.

## 7. Nos choix, après la veille

| Choix | Ce que disent les sources | Ce qu'il devient |
|---|---|---|
| Le poste exécute et écrit son résultat | Tient ; un rapport le dit sans équivalent ouvert | Gardé |
| Une entrée du Journal modifiée tout au long | Contredit | **Changé** : des faits jamais modifiés, une ligne calculée |
| La fin nette | Tient | Gardée, sans délai à attendre |
| Défaire plus tard est une chose neuve | Tient | Gardé : un traitement neuf, relié |
| Un délai d'annulation à trois endroits | Contredit | **Changé** : l'état garde ce qui se défait ; une tenue, à un endroit, pour le reste |
| « Tout monte » | Tient | Gardé pour ce qui est décidé ; un objet changé par sa source est un signal |
| Le poste choisit la clé d'un traitement | Partagé : Home Assistant la pose à l'origine | Gardé, avec en plus le parent, posé par qui demande |
| Les cartes vivent au poste, le core les relit | **Minoritaire** : la plupart les tiennent au centre | Gardé, pour qu'un poste marche seul. Le poste fait foi |
| La pastille calculée à la lecture | Tient | Gardé, étendu à toute la ligne |
| La sécurité passe par les cartes | Tient ; la voix seule confirme en parlant | Gardé, et tenu par le module qui refuse |
| Un poste marche seul | Peu de données ; un rapport le contredit | Gardé : c'est un besoin de CrOliX, pas un appui |
| Natsume peut tout faire | À nuancer : des droits par sorte d'action | À écrire (§ 11) |
| Le core décide de parler, le corps dit | OpenAmika : même découpage, avec des signaux en retour | Gardé, avec en plus les signaux |
| Une réponse coupée voit son texte remplacé | OpenAmika garde le texte écrit et note la coupure | **Changé** : à trancher (§ 13) |
| L'émotion par phrase, choisie par le modèle | OpenAmika : même découpage, gardée et montrée | Gardé ; à garder dans le résultat de la parole |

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

## 9. La bascule

Les postes et le core tournent sur l'instance, avec des données. Quatre choses changent de nature : le journal de
Lun'Acedia, dont une ligne est aujourd'hui marquée « annulée » après coup ; ses cartes d'agent et ses
propositions ; le Journal du core ; les réponses de Natsume, qu'une coupure réécrit.

- **Les champs neufs s'ajoutent au contrat**, optionnels. Un poste nouveau peut donc sortir avant le core.
- **Une sorte bascule d'un coup**, jamais deux écrivains pour la même. Les sortes basculent une par une.
- **Les lignes déjà écrites ne sont pas converties** : elles restent lisibles, figées.
- **Le Journal du core repart vide** [avis Claude, à trancher] : le rodage n'a pas commencé et l'architecture du
  MVP prévoit des bases neuves. Cela supprime toute migration au core. Les mails font foi chez Google ; les notes de
  Lun'Avaritia ne sont pas touchées avant son étape.
- **Le retour arrière** : une sauvegarde des bases avant chaque bascule, et les images précédentes gardées.

## 10. L'ordre proposé

**Avant de réécrire une sorte, ses frontières sont figées par des tests** : ses routes, ses événements, ses cartes,
tels qu'ils répondent aujourd'hui. Les chemins sont rebranchés sur le module avant que le stockage change. C'est
ainsi que la décision d'octobre a été livrée.

1. **La première marche : une seule sorte, de bout en bout.** Ranger un mail, par l'écran, le catalogue et une
   carte de l'agent. Un seul écrivain, et le test qui l'impose. Le fait monte avec les champs neufs ; le core en
   fait une ligne calculée, et garde l'ancien Journal pour tout le reste. Défaire depuis le core crée un traitement
   neuf. La preuve, en local : ranger à l'écran, la ligne arrive au Journal du core, on défait depuis le core,
   deux lignes reliées, une seule notification. **C'est après elle que se confirment l'approche et la version du
   contrat.**
2. **La forme d'un fait**, écrite pour tout l'écosystème, et ce que chaque sorte déclare.
3. **Lun'Acedia, les mails** : le tri, les gestes à la main, défaire.
4. **Le core** : le Journal et « À trancher » comme des vues, la règle de la porte d'attention.
5. **En parallèle** : la parole et ses signaux, au core et dans Lun'Luxuria ; le reste de Lun'Acedia (cartes de
   l'agent, agenda, tâches) ; puis Lun'Avaritia.
6. **Les traitements du core** : « Vu », « Plus tard », la demande confiée, les routines.
7. **Les modes** : la présence et la sourdine en faits, décidées à un seul endroit.

La durée n'est pas estimée : c'est le travail du plan. **Le rodage du 08/12 ne tient pas tel quel.**

## 11. Ce que ce document ne règle pas encore

Rien n'est sorti du chantier. Ces points ont leur prise dans le modèle, et leur règle reste à écrire.

- **Les droits de Natsume et la table des ordres** : ce qu'elle peut faire seule, sorte par sorte.
- **La mémoire de la relation** et ce que le compagnon garde seul sur le poste : non relevés comme traitements.
  OpenAmika en donne une forme : des faits avec leur citation, corrigés par un fait neuf, jamais effacés.
- **La liste des sortes** de l'agenda, des tâches, de Lun'Avaritia et du core, comme celle des mails au § 5.6.
- **Le dessin des écrans** : ils lisent des vues ; leur forme est un travail de design, après le modèle.
- **Les manques de produit de la présence** (§ 5.11) : l'émotion à la voix et à la scène, les écrans de l'émotion
  et du tempérament.
- **Les incohérences que le modèle ne supprime pas** : environ 190, à trier au plan, étape par étape ; celles qui
  restent deviennent des issues.

## 12. La contradiction

Trois contradicteurs ont attaqué la première version le 30/11 : contre les cas réels (35 traitements passés un par
un), contre ses sources, contre son périmètre et son coût. Aucun n'a relu le code : ils ont lu les relevés.

| Objection | Suite |
|---|---|
| Le test du seul écrivain protège l'état, pas l'objet | Intégrée : § 5.4 |
| Rien ne dit ce qu'est un traitement ; l'objet et le traitement se confondent | Intégrée : § 5.1, § 5.3 |
| La garde « l'objet n'a pas changé » est floue, sans verrou | Intégrée : l'empreinte, § 5.6 et § 5.7 |
| Il manque la famille « ni inverse ni tenue » ; « valider une fiche se défait » était faux | Intégrée : § 5.7 |
| Les états ne disent ni « issue inconnue » ni « en attente » ; « retenu » se confond avec un mot de Lun'Avaritia | Intégrée : § 5.2 |
| Ni groupe ni parent ; une demande confiée se lirait « fait » avec des cartes en attente | Intégrée : § 5.8, § 5.9 |
| Un traitement peut vivre en mémoire, avec deux exécutants | Intégrée : § 5.11 |
| Les modes n'existent pas dans le modèle | Intégrée : § 5.3 |
| Deux décisions au même instant, deux « défaire » du même fait | Intégrée : § 5.2, § 5.7 |
| Ranger les faits par leur heure mélange deux horloges | Intégrée : le rang, § 5.8 |
| Corriger une carte change ce que le traitement va faire | Intégrée : § 5.6 |
| Un inverse ne défait que l'objet, pas la règle ni l'exemple appris | Intégrée : § 5.6 |
| La tenue chez le poste : pas de route, la voix, le redémarrage | Intégrée : § 5.7 ; la route est à écrire au contrat |
| Une proposition n'a pas d'identité ; qui produit la proposition neuve | À trancher : § 13 |
| Les effets de métier manquent à la liste | Intégrée : § 5.5 |
| La sécurité : une suppression s'exécute sans carte | Intégrée : § 5.4 |
| La porte d'attention recevrait chaque fait | Intégrée : § 5.9 |
| La forme d'un fait ne vaut que pour le contrat des postes | Intégrée : § 5.8 |
| Aucune bascule n'est écrite | Intégrée : § 9 |
| Pas de liste des sortes pour les mails | Intégrée en premier jet : § 5.6 |
| Aucun test de frontière avant de réécrire | Intégrée : § 10 |
| « Les cartes au poste » présenté comme la voie des sources : faux | Intégrée : § 5.9, § 7 |
| « Défaire sans délai » présenté comme la voie des sources : faux | Intégrée : § 5.7 |
| « Aucun projet n'empile des délais » : faux, Fastmail | Intégrée : § 5.7 |
| Les états présentés comme ceux des protocoles : forcé | Intégrée : § 5.2 |
| Le résultat incertain, l'exécution unique | Intégrée : § 5.2, § 5.7 |
| L'expiration d'une proposition n'a pas de règle | Intégrée : § 5.6 |
| Deux vérités pour « À trancher » | Intégrée : le poste fait foi, § 5.9 |
| Tout recalculer depuis les faits est déconseillé | Intégrée : § 5.4 |
| La décision d'octobre portait sur l'objet, pas sur le traitement | Intégrée : deux cycles, § 5.1 |
| Le repli en une ligne, le module générique au core, huit états : de trop | Intégrées : § 5.9, § 5.2 ; le module du core est une affaire de plan |
| La cause en deux parties est de trop | Réfutée par le contradicteur lui-même : elle dit le vrai lieu |
| Une première marche plus petite | Intégrée : § 10 |
| Une voie entre combler et réécrire | Écrite au § 4 ; se confirme après la première marche |
| Le volume d'un Journal où tout monte n'est pas mesuré | Ouverte : § 14 |
| L'axe présence n'est appuyé par presque rien | Reprise : deux relevés faits le 01/12, § 5.11 |

Le § 5.11, repris après les deux relevés du 01/12, n'a pas été contesté à son tour.

## 13. Ce que CrOliX a à trancher

1. **Défaire sans délai, gardé par l'état.** Le 30/11, il avait demandé un délai aligné « pour éviter tout cas hors
   de contrôle ». Ici le cas disparaît autrement : défaire ne modifie plus rien, c'est un traitement neuf. Aucune
   source ne le fait tel quel.
2. **La tenue passe du core à celui qui exécute**, et ne vaut plus que pour ce qui ne se défait pas.
3. **Après une validation défaite** : la carte revient comme une proposition neuve, copie de la première, sans
   nouvel appel au modèle ; ou le mail repart dans la file du tri, qui existe déjà et qui paie un appel.
4. **Le Journal du core repart vide** à la bascule.
5. **Une réponse coupée** : garder le texte écrit et noter où elle a été coupée, comme OpenAmika ; ou ne garder que
   ce qui a été entendu, comme aujourd'hui. Cela change ce que Natsume relit d'elle-même.
6. **Une parole jamais dite** : en garder un fait avec sa raison, ce qu'OpenAmika ne fait pas ; ou la laisser
   disparaître.
7. **Une parole au Journal** : toutes, seulement celles que Natsume commence d'elle-même, ou aucune.
8. **Le rodage** : sa date, une fois le plan écrit.

## 14. Non vérifié

- Le volume d'un Journal où tout ce qui est décidé monte, et le coût de sa table de travail, sur une vraie journée.
- Que les champs du § 5.8 tiennent dans le contrat sans rupture.
- La table des sortes du § 5.6 : écrite depuis le relevé, pas depuis le code.
- Qu'un fournisseur accepte une clé contre le double envoi : non regardé.
- Le code de l'ancien écosystème qui applique sa décision d'octobre : seule la décision a été relue.
- La raison pour laquelle Inbox Zero a abandonné ses propositions à valider : non trouvée.
- OpenAmika : ses deux plus gros fichiers lus par plages ; ses tests, non lus ; rien n'a été lancé.
- L'émotion dans notre code : ce qu'elle devient quand un message est retiré ou rejoué n'a pas été suivi.
- Ce que les signaux d'une parole coûtent au délai du premier mot : non mesuré.
- Les objections du § 12 viennent de trois lectures des relevés, pas du code. Les relevés et les rapports ont été
  lus par Claude ; le code et les sources qu'ils citent, non.
