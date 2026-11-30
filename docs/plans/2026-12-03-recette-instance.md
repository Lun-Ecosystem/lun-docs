# La recette sur l'instance : la feuille du jeudi 03/12

Cette feuille ne change aucune décision. Elle **ordonne** en une soirée les gestes que
[l'agenda du 29/11](2026-11-07-feuille-de-route-mvp.md#le-point-détape-du-2911--lagenda-jusquau-rodage) place au jeudi
03/12 : la lettre, une carte refusée, un chevauchement, une pause, les coûts et les plafonds, une notification,
l'export de la bibliothèque. Tout se joue par les écrans, dans le navigateur et au téléphone, sur l'instance en
service. Aucun geste ne demande le terminal.

Les libellés sont relus le 30/11 dans le code des trois apps sur `main`. Aucun écran n'a été ouvert pour l'écrire : un
libellé qui diffère à l'écran est un écart à noter, pas une erreur de CrOliX.

**Ce que la soirée rend.** Pour chacune des promesses 1, 2, 4 et 5 de `vision.md`, un « tenue » ou un écart nommé. La
promesse 3 (le corps) se juge au desktop, pas ici.

**La règle.** Un écart devient une issue `inbox`, pas un chantier, sauf s'il casse la semaine de rodage. La recette
ne corrige rien.

## Avant de commencer

- **En service** : le core 0.6.0, Lun'Acedia 0.6.0, Lun'Avaritia 0.4.1. L'étape 8 demande une version du core qui
  porte les correctifs du 30/11 (lun-anima#198) ; sans elle, l'étape se saute et se dit « non jouée ».
- **Deux gestes se préparent avant jeudi**, parce que leur preuve attend une nuit :
  - refuser une carte de fiche dès qu'une nuit en propose une (étape 2) ;
  - laisser activées les notifications du téléphone (étape 6), pour voir ce qui arrive seul d'ici jeudi.
- **L'heure.** La nuit tourne à 5 h et la lettre part à 7 h 30. La pause de l'étape 4 et le plafond de l'étape 5 se
  jouent le soir et se lèvent le soir même : une pause oubliée donne « Pas de lettre ce matin : Natsume était en
  pause à 07:30. »
- **Les données d'essai** (deux événements, une tâche) se retirent à la fin, à la main.

## Déjà joué

| Point | Quand | Résultat |
|---|---|---|
| Les notes de départ importées par l'écran « Dépôts » | 29/11 | tenu : 27 notes, chacune à son type |
| Les champs à demander : une question quand il manque le jour ou le destinataire, aucune sinon ; un événement sans fin dure une heure | 30/11 | tenu |
| La liste des mails garde sa page après un événement (lun-acedia#127) | 30/11 | tenu |
| La pause de Lun'Acedia dans ses propres réglages | 30/11 | rien n'a été écrit pendant la pause ; ce que Natsume en dit était faux (lun-anima#196, corrigé par lun-anima#198, à rejouer à l'étape 8) ; la reprise n'est vue qu'après « Vérifier maintenant » (lun-anima#197) |
| La lettre du 30/11 | 30/11 | trois écarts (lun-anima#191) : à comparer à celle du 03/12, étape 1 |

## Les étapes, dans l'ordre

Des lectures d'abord, les gestes qui changent un réglage ensuite. Une étape qui ne peut pas se jouer se note « non
jouée », avec sa raison, et la suivante commence.

### Étape 1. La lettre du matin

Promesse 2. Le matin du 03/12, puis le soir pour le Journal.

| | |
|---|---|
| **Où** | l'app du core, le Bureau, en tête : la date, puis « lettre de » et l'heure ; le même écran au téléphone |
| **Ce qu'on lit** | ce que la bibliothèque a fait du lot de la nuit ; ce qui attend CrOliX ; ce qui demande son attention. Les cartes à trancher, les mails rangés seuls et les échéances comptés à part. Au Journal : le coût de la lettre et l'entrée de la délégation de nuit |
| **Tenu si** | la lettre parle de la nuit même quand elle s'est bien passée ; ses nombres sont ceux des écrans (cartes de « À trancher », fiches de Lun'Avaritia) ; elle se lit au bureau et au téléphone |
| **À comparer** | lun-anima#191 : une consigne adressée à CrOliX en tête, les cartes dites de trois façons, aucune observation envoyée. Les boîtes « Travail » et « École » sont inscrites depuis le 30/11 : la lettre doit maintenant dire ce que la nuit en a tiré |
| **Sinon** | la lettre collée dans une issue, avec l'écart. « Pas de lettre ce matin : la routine a échoué à 07:30. » casse la semaine : à dire le jour même |

Limite connue : le contrôle des nombres de la lettre laisse passer un nombre juste placé au mauvais endroit
(lun-anima#179). Les nombres se relisent donc à l'œil.

### Étape 2. Une carte refusée ne revient pas

Promesse 2. Le refus se fait avant jeudi ; la preuve se lit le matin suivant.

| | |
|---|---|
| **Où** | l'app du core, « À trancher », bouton « Refuser » (touche R) ; ou Lun'Avaritia, « À valider », bouton « Refuser » |
| **Geste** | refuser une carte de fiche proposée par la nuit ; noter son titre et la date |
| **Tenu si** | les nuits suivantes ne la reproposent pas ; **prouvé** seulement si une lettre dit « déjà refusé » pour ce fait |
| **Sinon** | la même carte revenue : une issue, avec les deux dates |

Ce que le geste ne prouve pas : le refus tient trente jours, il ne retient ni un fait reformulé ni une information
nouvelle sur une fiche existante, et il ne vaut que pour les lots de la nuit. Une carte qui ne revient pas parce
qu'aucune nuit n'a relu le même fait se note « pas revenue, non prouvé ».

### Étape 3. Un chevauchement sur le vrai compte

Promesse 1. Ferme la case « le même conflit sur un agenda Google réel » des
[trois promesses](2026-11-19-trois-promesses.md).

| | |
|---|---|
| **Préparer** | dans l'agenda principal, deux événements d'essai qui se chevauchent, dans les sept jours, pas commencés, sans invité. Lun'Acedia hors pause |
| **Attendre** | une synchronisation, environ une minute |
| **Ce qu'on voit** | une carte « Déplacer un événement qui en chevauche un autre », avec « Événement », « Chevauche », « Début », « Fin » ; dans le panneau de l'agent de Lun'Acedia et dans « À trancher » du core |
| **Geste** | « Valider » |
| **Tenu si** | la carte dit « Événement déplacé » ; dans Google Agenda, l'événement est au créneau annoncé (le premier libre de même durée, le même jour, au quart d'heure, entre 8 h et 22 h) ; son titre n'a pas changé ; l'écran de l'agenda de Lun'Acedia le montre à sa nouvelle heure |
| **Second cas** | le même chevauchement avec un événement d'un agenda secondaire ou partagé : la carte dit « Deux événements se chevauchent », avec un « Pourquoi », et son bouton est « Vu ». Rien n'est déplacé ; la carte dit « Conflit vu » |
| **Sinon** | aucune carte après cinq minutes, un événement déplacé ailleurs qu'annoncé, ou un déplacement proposé sur un agenda partagé : une issue. Un déplacement fait sans « Valider » casse la semaine |

Trois cartes de conflit au plus par jour, les plus proches d'abord : un agenda déjà chargé de conflits peut retenir
la carte d'essai. « Valider » n'a jamais été joué contre Google ; c'est le premier essai.

### Étape 4. La pause du core

Promesse 5. Le soir, hors de l'heure qui précède 5 h.

| | |
|---|---|
| **Où** | l'app du core, l'en-tête de la colonne de Natsume, « Mettre en pause » ; au téléphone, la feuille de l'étoile de Natsume |
| **Ce qu'on voit** | « Natsume en pause. », puis la bande : « Natsume est en pause […]. Rien d'automatique ne tourne, sauf les urgences ; tu peux toujours lui écrire. » |
| **Gestes** | lui écrire un message ; ouvrir Lun'Acedia et Lun'Avaritia et noter ce que chacune montre ; puis « Reprendre » |
| **Tenu si** | elle répond au message ; aucune carte nouvelle n'arrive pendant la pause ; « Natsume reprend. » à la reprise ; le Journal garde « Mise en pause » |
| **À noter** | ce que les deux postes affichent pendant la pause du core : aucun texte n'a été trouvé dans leur code pour la dire |
| **Sinon** | un poste qui travaille pendant la pause (un mail trié, une carte créée) : une issue ; une reprise qui échoue (« Natsume n'a pas pu reprendre. ») casse la semaine |

Les deux pauses n'ont pas la même force (lun-docs#243) : celle d'un poste, essayée le 30/11, n'arrête que lui.

### Étape 5. Les coûts et les plafonds

Promesse 5. Un relevé d'abord ; le déclenchement est au choix de CrOliX.

| | |
|---|---|
| **Les coûts** | l'app du core, l'Atelier, « Dépenses et plafonds », carte « Aujourd'hui » : « Natsume et ses postes », une ligne par poste, « Natsume seule » ; puis « Les sept derniers jours » |
| **Les plafonds du core** | même écran, carte « Plafonds » : « Par jour », « Par mois », « Quand un plafond est atteint » (« Prévenir seulement » ou « Mettre en pause ») |
| **Le plafond d'un poste** | l'Atelier, « Postes », « Plafond du poste » |
| **Ceux des postes** | Lun'Acedia, Réglages, « Agent » : « Plafond quotidien » ; « Tri par l'IA » : « Plafond du jour des synthèses ». Lun'Avaritia, Réglages, « Fournisseurs d'IA » : « Plafond de coût mensuel » |
| **Tenu si** | le coût de chaque poste se lit ; les six valeurs sont notées ici, avec la dépense du jour et celle des sept jours |
| **Sinon** | un poste sans ligne, ou un plafond introuvable à l'écran : une issue |

**Au choix : atteindre un plafond.** Descendre « Par jour » sous la dépense du jour. L'écran prévient : « Sous la
dépense du jour (…) : pause jusqu'à 05:00. » La bande dit « Plafond du jour atteint : … », son bouton est « Relever le
plafond », et le champ de conversation dit quand elle répondra de nouveau. Remettre aussitôt la valeur notée. Ce geste
ne se joue pas pendant la pause de l'étape 4 : les deux bandes se mêlent.

Le plafond de Lun'Luxuria seule, septième de la liste de lun-docs#243, se lit au desktop.

### Étape 6. Une notification sur le téléphone verrouillé

Promesse 4.

| | |
|---|---|
| **Où** | l'app du core au téléphone, l'Atelier, « Notifications » : « Recevoir les notifications » allumé |
| **L'essai** | « Envoyer un essai » : « Essai envoyé. », puis une notification « Essai de notification » ; verrouiller le téléphone aussitôt après le geste |
| **La vraie** | d'ici jeudi, noter la première notification arrivée seule, téléphone verrouillé : son heure, son texte, et ce qui s'ouvre quand on la touche |
| **Tenu si** | l'essai arrive, et une notification née d'un vrai événement est arrivée téléphone verrouillé |
| **Sinon** | « Cet appareil ne reçoit pas de notifications » ou « Le service de notification n'a pas répondu » : une issue ; aucune notification réelle en trois jours : à dire, la promesse 4 n'est pas prouvée |

L'essai ne prouve que le dernier maillon, du core au téléphone. Aucun bouton connu ne fait naître un événement urgent
à la demande : la notification réelle s'attend.

### Étape 7. L'export de la bibliothèque

Promesse 2, « l'export qui se télécharge ». Dans Chrome.

| | |
|---|---|
| **Où** | Lun'Avaritia, Réglages, « Import et export », carte « Données », ligne « Exporter en Markdown », bouton « Exporter » |
| **Tenu si** | un fichier `avaritia-export-<date>.zip` est téléchargé ; l'écran dit combien de fiches il contient ; l'archive s'ouvre, un fichier Markdown par fiche, et leur nombre est celui de l'écran des fiches |
| **Sinon** | « L'export a échoué. », une archive vide ou un nombre qui diffère : une issue |

### Étape 8. Les correctifs du 30/11, rejoués

Seulement si le core en service les porte (lun-anima#198). Ferme la case « T19 » des
[champs à demander](2026-11-29-prerequis-avant-action.md).

| Geste | Tenu si |
|---|---|
| « Ajoute une tâche : racheter du café » | elle dit « Lun'Acedia », jamais l'identifiant du poste (lun-anima#194) ; sa bulle dit en une ou deux phrases ce que la carte prépare, elle n'est pas vide (lun-anima#192) |
| Lun'Acedia mise en pause dans ses réglages, puis « J'ai des mails ? » | « Lun'Acedia est en pause de son côté. Rien n'a été fait. », sans essai ni « injoignable » (lun-anima#196) ; le Journal le garde |
| Lever la pause, puis la même question | elle relit la boîte sans passer par « Vérifier maintenant » ; sinon lun-anima#197 tient toujours, c'est noté |

Les deux premiers correctifs sont des consignes données au modèle : ils n'ont été rejoués contre aucun vrai modèle
avant cette étape.

## À trancher par CrOliX

**Les deux vérifications par le tailnet** du [premier contact](2026-11-16-premier-contact.md) (la requête forgée qui
doit rendre 404, le téléphone en onglet privé qui ne montre aucun code) étaient écrites pour une installation sans
aucun appareil. L'instance en a maintenant plusieurs : la route ne donne plus de code à personne, et le 404 est acquis
quel que soit le réglage du relais. Les jouer jeudi ne prouverait rien. Deux suites possibles :

- les noter « acquises par construction, non prouvées » et fermer le point ;
- les jouer à part, sur une installation neuve, après le rodage.

## Ce que la soirée décide

Une proposition ; CrOliX tranche.

| Constat | Suite |
|---|---|
| Les étapes 1 à 7 tiennent | les promesses 1, 2, 4 et 5 sont dites tenues sur l'instance dans la feuille de route |
| Un écart qui ne casse pas la semaine | une issue ; la promesse est dite tenue avec sa réserve |
| Une écriture sans carte validée, une reprise impossible, ou pas de lettre | corrigé avant le 08/12, ou le rodage glisse au 15/12 ; c'est dit le soir même |

## Non vérifié

- Aucun écran n'a été ouvert pour écrire cette feuille ; les libellés viennent du code sur `main`, qui précède de peu
  les versions en service.
- « Valider » sur une carte de conflit n'a jamais écrit dans un vrai agenda Google.
- Qu'un refus fait dans l'app du core arrive jusqu'à Lun'Avaritia : non relu, c'est l'étape 2 qui le dira.
- Que l'instance envoie des notifications : aucune n'a été relevée jusqu'ici.
- Le délai entre « Envoyer un essai » et l'arrivée de la notification, donc si l'on a le temps de verrouiller.
