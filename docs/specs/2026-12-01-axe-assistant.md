# L'axe assistant : ce que les postes font

> Cadrage de lun-docs#258, premier axe. **État : validé par CrOliX le 01/12, après une contradiction.** Rien n'est codé.
> Le socle commun et l'emboîtement avec l'axe présence sont dans `2026-11-30-cycle-de-vie-des-traitements.md`,
> appelé ici « socle ». Les mots, les états et la forme d'un fait y sont définis.
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé.

## 1. Ce que cet axe couvre

- **Dedans** : Lun'Acedia (mails, agenda, tâches, agent du poste), Lun'Avaritia (brouillons, lots, fiches, import),
  et au core le Journal, « À trancher », les cartes, les gestes, la demande confiée, les routines.
- **Ses sources** : la veille Jarvis et la décision d'octobre de l'ancien écosystème (socle § 2).
- **Ce qu'il rend à l'autre axe** : des faits, par la porte d'attention, et une vue que Natsume lit (socle § 7).
- **Ce qu'il ne touche pas** : la conversation, la parole, la présence, l'émotion.

## 2. Le modèle

### 2.1 L'objet

- **Un objet ne s'écrit que de deux façons** : par l'exécution d'un traitement, ou par la synchronisation avec sa
  source. Aucun écran, aucune route n'écrit un mail à côté.
- **Un changement venu de la source n'est pas un traitement.** Il produit un signal « l'objet a changé », avec la
  cause « la source ». Ce signal met à jour les compteurs ; il n'entre pas au Journal comme une action.
- **Chaque changement d'un objet fait réévaluer ses traitements non finis** : un mail supprimé dans Gmail retire sa
  proposition, avec sa raison.
- **Un mode est un état d'objet** : la sourdine, la pause, un plafond atteint. Il a un seul écrivain, et chaque
  changement est un fait. Un traitement qu'un mode écarte ou met en attente en porte la raison.

### 2.2 Un seul écrivain

Chez chaque poste, **un seul module écrit l'état des traitements et exécute leurs effets sur les objets**. Il ne
reçoit que des transitions, chacune avec sa cause.

- **Tous les chemins l'appellent** : l'écran du poste, le catalogue d'actions, l'agent du poste, le geste relayé
  par le core, une règle, une horloge, la synchronisation.
- **La cause** dit qui et par où : une règle, un modèle, CrOliX, Natsume, l'agent du poste, une horloge, la source ;
  et la surface : l'écran du poste, le panneau du core, la voix, le catalogue.
- **C'est aussi le seul endroit qui refuse.** Une sorte qui passe par une carte (§ 2.4) ne s'exécute pas sans être
  passée par « proposé », quel que soit le chemin. Aujourd'hui, une suppression demandée par le catalogue s'exécute
  sans carte.
- **Un test garantit** qu'aucun autre fichier n'écrit ni les tables des traitements, ni les objets, chez le
  fournisseur comme dans la copie locale. Un chemin neuf qui écrirait à côté fait échouer la suite.

**Ce n'est pas un journal d'événements à rejouer.** Le poste garde l'état courant de chaque traitement dans une
table ordinaire, et ajoute un fait à chaque transition, dans la même transaction. Il lit son état directement. Les
sources lues déconseillent de tout recalculer depuis les faits dans un petit système.

### 2.3 Les effets, dérivés une seule fois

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

### 2.4 Ce que chaque sorte déclare

Dans le catalogue du poste, une sorte d'action dit, une fois :

- **les états qu'elle emploie** ;
- **comment elle se défait** : un inverse, une tenue, ou « définitif » (§ 2.5) ;
- **son empreinte** : ce qu'on regarde de l'objet pour savoir s'il a changé. Pour un mail, ses boîtes, pas « lu »
  ni les étiquettes que Gmail pose seul ;
- **ce que son inverse couvre** : défaire une correction retire-t-il la règle créée, l'exemple appris ;
- **quand sa proposition expire**, et ce qu'elle devient alors : « retirée », avec sa raison ;
- **si elle passe par une carte**, selon la cause. C'est la prise des droits de Natsume (§ 8).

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

### 2.5 Défaire, tenir, définitif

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

### 2.6 Au core : le Journal est une vue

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
- **Le Journal dit l'état vrai** (lot 4b, lun-docs#313) : un traitement défait se lit « Défait » ; une entrée à
  plusieurs cartes porte la pire issue quand plus rien n'attend ; un geste fait seul par une règle ou par le tri a
  sa ligne, calculée depuis son fait, avec la phrase du poste ; l'importance d'un fait est écrite une fois, à
  l'arrivée.
- **La porte d'attention voit un traitement une fois**, à son premier fait, puis une seconde fois seulement s'il
  finit « échoué » ou « incertain ». Sans cette règle, un traitement notifierait à chaque transition.

Pas de table de travail au core : la vue se calcule à la lecture, depuis les faits (cadre du 16/12, lun-docs#313).
L'idée d'une table remplie depuis les faits est annulée.

### 2.7 Natsume

- **Elle lit la même vue que le panneau** : pas de chemin à part pour elle.
- **Elle agit par la même porte** : ses outils appellent le catalogue du poste, qui appelle le module, avec la cause
  « Natsume ». Ce qu'elle fait monte donc comme le reste, et se défait comme le reste.
- Ce qu'elle demande à un poste est le parent de ce qui en naît : la chaîne se lit de sa phrase jusqu'à la carte.
- Ce qu'elle a le droit de faire seule n'est pas encore écrit (§ 8) ; le modèle en donne la prise : une sorte, une
  cause, et le module qui refuse.

## 3. Ce que CrOliX verra changer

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

## 4. Nos choix, après la veille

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
| Natsume peut tout faire | À nuancer : des droits par sorte d'action | À écrire (§ 8) |

## 5. Ce que devient le chantier #255

Son besoin tient toujours : le résultat de ce qu'un poste fait monte au core, et Natsume le lit.

- **Gardé** : la phrase du résultat, écrite par le poste, la même à son écran et au core ; « De : … » ; le nom du
  groupe ; les pastilles « À savoir » et « Sans suite » ; la ligne de résultat et le groupe dans les écrans du
  Journal.
- **À refaire sur le modèle** : la clé de traitement ; l'entrée modifiée et sa fin par le temps ; les délais de
  10 et 15 secondes ; la règle du signal qui entre au Journal quand il porte un résultat ; les gestes de l'écran
  ajoutés un à un.
- Sa PR lun-docs#256 reste en brouillon ; ses branches de code ne sont pas poussées. Le plan dira ce qui se
  reprend.

## 6. La bascule

Les postes et le core tournent sur l'instance, avec des données. Trois choses changent de nature dans cet axe : le
journal de Lun'Acedia, dont une ligne est aujourd'hui marquée « annulée » après coup ; ses cartes d'agent et ses
propositions ; le Journal du core.

- **Les champs neufs s'ajoutent au contrat**, optionnels. Un poste nouveau peut donc sortir avant le core.
- **Une sorte bascule d'un coup**, jamais deux écrivains pour la même. Les sortes basculent une par une.
- **Les lignes déjà écrites ne sont pas converties** : elles restent lisibles, figées. Une ligne calculée, elle,
  n'est jamais écrite : elle dit le vrai pour hier comme pour demain (lot 4b).
- **Le Journal du core garde ses lignes et ne repart pas vide** : point 4 du § 9, changé le 16/12 (lun-docs#313).
- **Le retour arrière** : une sauvegarde des bases avant chaque bascule, et les images précédentes gardées.

## 7. L'ordre

**Avant de réécrire une sorte, ses frontières sont figées par des tests** : ses routes, ses événements, ses cartes,
tels qu'ils répondent aujourd'hui. Les chemins sont rebranchés sur le module avant que le stockage change. C'est
ainsi que la décision d'octobre a été livrée.

1. **La première marche : une seule sorte, de bout en bout.** Ranger un mail, par l'écran, le catalogue et une
   carte de l'agent. Un seul écrivain, et le test qui l'impose. Le fait monte avec les champs neufs ; le core en
   fait une ligne calculée, et garde l'ancien Journal pour tout le reste. Défaire depuis le core crée un traitement
   neuf. La preuve, en local : ranger à l'écran, la ligne arrive au Journal du core, on défait depuis le core,
   deux lignes reliées, une seule notification. **C'est après elle que se confirment l'approche et la version du
   contrat.**
2. **La forme d'un fait et ce que chaque sorte déclare**, écrits au contrat.
3. **Lun'Acedia, les mails** : le tri, les gestes à la main, défaire.
4. **Le core** : le Journal et « À trancher » comme des vues, la règle de la porte d'attention.
5. **Lun'Acedia, le reste** : les cartes de l'agent, l'agenda, les tâches.
6. **Lun'Avaritia** : les brouillons, les lots, les fiches.
7. **Les traitements du core** : « Vu », « Plus tard », la demande confiée, les routines.

Les étapes 5, 6 et 7 ne dépendent pas l'une de l'autre. La durée n'est pas estimée : c'est le travail du plan.

## 8. Ce que cet axe ne règle pas encore

- **Les droits de Natsume et la table des ordres** : ce qu'elle peut faire seule, sorte par sorte. Le modèle en
  donne la prise : une sorte, une cause, et le module qui refuse.
- **La liste des sortes** de l'agenda, des tâches, de Lun'Avaritia et du core, comme celle des mails au § 2.4.
- **Le dessin des écrans** : ils lisent des vues ; leur forme est un travail de design, après le modèle.
- **Les incohérences que le modèle ne supprime pas** : environ 190 sur les deux axes, à trier au plan, étape par
  étape ; celles qui restent deviennent des issues.

## 9. Ce qui a été tranché

**Le 01/12, CrOliX a validé les quatre recommandations ci-dessous** (« Ok je valide »). Chaque point dit ce
que les sources lues en disent, ce que notre contexte y ajoute, et la recommandation retenue.

**1. Défaire sans délai, gardé par l'état de l'objet.**

- *La question.* Un geste qui se défait (ranger, archiver, mettre à la corbeille) peut-il se défaire sans limite de
  temps, tant que le mail n'a pas bougé ?
- *Les sources.* Aucun projet lu ne le fait tel quel. Temporal et A2A défont par une action neuve, qui laisse
  l'ancienne intacte. JMAP et Gmail ne comptent un délai que pour ce qui ne se défait pas : l'envoi. L'ancien
  écosystème ne défaisait rien après coup. Le plus proche est notre propre code : Lun'Acedia défait déjà ses mails
  sans délai à son serveur, et refuse si les boîtes du mail ont changé.
- *Notre contexte.* Une seule personne ; Gmail fait foi, et tout ce que ces gestes y font se défait. Le délai
  aligné demandé le 30/11 visait les cas « hors de contrôle » : ils venaient d'une entrée close qu'un fait tardif
  modifiait. Ici plus rien ne se modifie.
- **Recommandation : oui.** Sans délai, gardé par l'empreinte ; l'écran garde son bouton de 5 secondes. C'est aussi
  le moins de code, la règle existant déjà chez Lun'Acedia. À surveiller : ce que l'inverse couvre, quand le geste
  a créé une règle ou appris un exemple.

**2. La tenue passe du core à celui qui exécute.**

- *La question.* Le core tient aujourd'hui tous ses gestes 5 secondes avant de les envoyer. La tenue passe-t-elle
  au poste, pour ne valoir que pour envoyer et supprimer ?
- *Les sources.* C'est le point le mieux appuyé. JMAP, la norme des messageries, fait tenir l'envoi par le serveur
  qui envoie, et répond « trop tard » ensuite ; Gmail et Fastmail font de même. MCP a rendu l'annulation
  coopérative : seul celui qui exécute peut la garantir. Aucune source ne tient au centre un geste qui se défait.
- *Notre contexte.* Chaque geste du panneau et de la voix attend 5 secondes pour rien, et un poste injoignable ne
  se dit qu'après. Aucun agent n'a aujourd'hui le droit d'envoyer un mail : la tenue ne servira d'abord qu'à la
  suppression.
- **Recommandation : oui.** Une durée par sorte, tenue par le poste. « Annule » dit à voix haute n'en a plus besoin
  pour un geste qui se défait : il le défait.

**3. Ce qui revient après une validation défaite.**

- *La question.* La carte revient comme une copie de la première, ou le mail repart dans la file du tri ?
- *Les sources.* Aucune ne tranche. A2A relie une tâche neuve à l'ancienne plutôt que de la rouvrir, ce qui vaut
  pour les deux réponses. Inbox Zero a abandonné les propositions à valider, sans raison trouvée.
- *Notre contexte.* Aujourd'hui c'est la même proposition qui revient. Repasser par le tri paie un appel au modèle
  et peut rendre une autre proposition, alors que CrOliX vient de défaire un geste et attend la même carte.
- **Recommandation : la copie.** Une proposition neuve, au même contenu, reliée à la première, sans appel au modèle.
  Retrier un mail reste un geste à part, s'il est voulu un jour.

**4. Le Journal du core garde ses lignes à la bascule.** (Le 01/12 : « repart vide » ; annulé le 16/12, lun-docs#313.)

- *La question.* Convertir les entrées déjà écrites, repartir d'un Journal vide, ou les garder telles quelles ?
- *Les sources.* Elles ne parlent pas de cette bascule. Elles déconseillent seulement, pour un petit système, de
  tout recalculer depuis d'anciens faits. L'architecture du MVP prévoit des bases neuves au rodage.
- *Notre contexte.* Le rodage n'a pas commencé : le Journal ne contient que des essais. La conversation, la
  mémoire, le tempérament et la bibliothèque ne sont pas touchés ; les mails font foi chez Google.
- **Recommandation retenue le 16/12 : garder les lignes.** Aucune migration ni table au core ;
  la vue se calcule à la lecture. La recommandation du 01/12 (repartir vide, avec une sauvegarde) est annulée.

## 10. Non vérifié

- Le volume d'un Journal où tout ce qui est décidé monte, et le coût du calcul à la lecture, sur une vraie journée.
- La table des sortes du § 2.4 : écrite depuis le relevé, pas depuis le code.
- Qu'un fournisseur accepte une clé contre le double envoi : non regardé.
- La raison pour laquelle Inbox Zero a abandonné ses propositions à valider : non trouvée.
- Les sources de la veille n'ont pas été rouvertes par Claude.
