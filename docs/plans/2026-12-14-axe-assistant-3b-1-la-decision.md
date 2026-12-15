# Axe assistant, marche 3b-1 : la décision. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Livré par :** Lun-Ecosystem/lun-docs#310 (ce plan, le contrat, les fiches de flux), lun-acedia#177 et
> lun-anima#289 (dépôts privés), en brouillon.
>
> **Issues :** Lun-Ecosystem/lun-docs#309 (le chapeau de la marche 3b, public). Précisions privées : lun-acedia#176
> (le tri tel que le code l'écrit) et lun-anima#175 (ce que le core fait des faits). **Cadrage :**
> `docs/specs/2026-12-01-axe-assistant.md` (§ 2.2 à 2.5, § 7 l'ordre, § 9 ce qui est tranché).
>
> **Suite de :** [la seconde marche](2026-12-07-axe-assistant-seconde-marche.md), qui a fait passer les gestes à la
> main par un seul module et laissé le tri « après le rodage ». Le rodage est tenu depuis le 14/12.
>
> **Niveau :** `niveau:critique` (le contrat entre le core et un poste, ce qui est appris, plusieurs chemins refaits).
>
> **État :** écrit le 14/12, **contesté et amendé le 14/12** (voir « Les objections du contradicteur »), **validé par
> CrOliX le 14/12** avec les cinq recommandations de « À valider par CrOliX » et la précision du critère 6. Le cadrage
> de la marche, ses six points et ses sept critères sont **validés le 14/12** (chapeau) : ce plan ne les rouvre pas.
> **Exécuté les 14 et 15/12** (voir « Ce que l'exécution a montré »), livré en brouillon. Le plan ne décrit que des
> comportements vus de l'extérieur : le détail des dépôts privés est dans leurs issues.
>
> **Ce que Claude a relu.** Le cadrage, le contrat, la seconde marche et le chapeau ; le code de Lun'Acedia (0.8.2) et
> du core (0.9.0), par le graphe puis les fichiers, deux fois pour ce qui porte l'amendement. **Chaque constat est
> marqué : fait (code ou contrat), source (cadrage validé) ou jugement (Claude).**

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/axe-assistant-3b-1` | #309 : ce plan, le contrat, les fiches de flux, les coches | critique |
| lun-acedia | `feat/assistant-decision` | #176 (privée) | critique |
| lun-anima (le core) | `test/assistant-decision` | #175 (privée) | standard |

Une branche et une PR par dépôt, en brouillon, jamais empilées. **Aucune version, aucun déploiement dans ce lot** : la
version se demandera après (méthode des lots). Une seule marche en code à la fois.

**But.** Qu'une proposition du tri ait **un seul écrivain** pour son état, et que valider, corriger, refuser, ou ranger
à la main le mail qui l'attend, donnent **les mêmes effets par tous les chemins** : l'état, un fait, ce qui est appris,
le signal, l'origine. Qu'une décision se défasse partout de la même façon, y compris un refus, et que ce qu'elle
emporte soit écrit une fois. Les écrans ne changent pas.

## À valider par CrOliX

Cinq choix et une précision, repris ici d'un coup. Chacun a sa recommandation ; l'autre option tient en deux lignes.

1. **La forme (P1).** *Recommandé :* une validation ou une correction qui déplace le mail garde le fait du
   déplacement, tel qu'il est (sa sorte, son lien à la proposition, sa surface). **Une seule sorte neuve**,
   `mail.decision`, pour une décision qui ne déplace rien : un refus, ou un « valider » qui ne change aucune
   étiquette. *Autre option :* trois sortes `mail.validate`, `mail.correct`, `mail.refuse` pour toutes les décisions :
   plus lisible, mais le fait de chaque validation change de sorte (90 attentes de tests à réécrire) et le fait ne dit
   plus où le mail est parti. **Écart à la lettre du cadrage § 2.4** (pas de traitement « proposé » dès la création,
   c'est l'étape 4) ; aucun fait déjà écrit n'aura à être converti.
2. **Qui a décidé, via le core (P3).** *Recommandé :* le core pose `x-lun-cause` sur le geste de carte, le poste le lit
   pour tout jeton du contrat, **sans en-tête personne n'a décidé** : la décision se fait, elle n'enseigne rien.
   Le core change d'une ligne (`lun:dev-core`). *Autre option :* lire la route (aucun changement du core) ; tout
   porteur d'un jeton passerait pour CrOliX et rien ne distinguerait plus Natsume le jour où elle aura des droits.
   **C'est une règle de confiance** et elle touche le cadre « le core change le moins possible ».
3. **Ce qui revient après un défaire (P5).** *Recommandé :* la même carte revient en attente, sans copie. *Autre
   option :* la copie reliée du chapeau, qui demande plusieurs propositions par mail (un changement de stockage).
4. **Le banc de chaîne.** *Recommandé :* un jeu à blanc seulement, 0 $. *Autre option :* la série réelle de 90
   passages (0,45 $ estimés, 0,60 $ au plus). Le seuil « aucun rangement non dit » **ne peut pas bouger** avec cette
   marche : aucune scène du banc ne touche une proposition. C'est un allègement du point 6 du cadre.
5. **Le mode « immédiat » de l'agent n'enseigne plus (P4).** *Recommandé :* c'est un réglage du poste (ses écritures
   partent sans carte), pas le droit « seule » ; « jamais l'agent agissant seul » s'y applique. *Autre option :* il
   enseigne comme aujourd'hui, au prix d'un exemple appris sans personne.
6. **Une précision du critère 6 à lire.** Le critère dit « ce que le core montre ne change pas ». **Rien ne change pour
   ce qui se montrait aujourd'hui. Une ligne neuve existe : le défaire d'un refus**, qu'on ne pouvait pas faire.

## Le découpage

| Marche | Ce qu'elle fait | Dans ce plan |
|---|---|---|
| **3b-1, la décision** | Un seul écrivain ; un fait par décision ; mêmes effets par chaque chemin ; défaire dit une fois | oui |
| **3b-2, la sortie sans décision** | « Retirée » avec sa raison (mail rangé à la main, changé ou supprimé chez Google) ; ce qui revient quand le mail revient ; le rangement automatique défait ; le core dit la raison | non, nommée seulement |

## Ce que le code fait aujourd'hui

Relu le 14/12 sur `main` (Lun'Acedia 0.8.2, core 0.9.0). Ce que CrOliX voit de l'extérieur ; l'intérieur est dans les
précisions privées.

- **Fait.** L'état d'une proposition s'écrit hors du module des traitements, en plusieurs endroits, après le
  déplacement du mail et sans écriture commune. **Un refus ne laisse aucun fait** : le core ne peut ni le montrer ni le
  défaire ; sa ligne d'ancien journal dit « à la main », même quand le panneau ou l'agent a refusé.
- **Fait.** Seul le refus vérifie que le mail est encore en boîte de réception : par le catalogue, une proposition
  dont le mail a été archivé à la main peut encore être validée, et le mail est alors déplacé.
- **Fait.** Ce qui est appris dépend du chemin (valider, corriger, rangement à la main : oui ; refus : non ; « seule » :
  non ; **mode « immédiat » de l'agent : oui**). Un rangement à la main règle la proposition sur la boîte seule.
- **Fait.** Défaire remet l'état, l'exemple, retire la règle créée si elle est intacte, mais **ne signale rien**.
- **Fait.** Le geste du core sur une carte part sans `x-lun-cause` ; le poste ne le lit sur les actions que pour
  un jeton d'appareil (lun-acedia#149).
- **Fait (core).** Il ne montre que les causes `crolix` et `core`, n'ajoute pas de ligne pour une carte déjà inscrite
  au Journal, affiche tel quel un état inconnu (seuls `done` et `failed` sont servis), et reçoit tout fait en `log`.
  Un geste de carte du core vient du panneau, ou de Natsume quand le **code** du core reconnaît un geste dans le
  message.
- **Source.** Aucune expiration : l'état garde, pas l'horloge (chapeau, point 1).

## Les points à trancher

Les choix de forme que le plan ajoute à ceux du chapeau. Les cinq premiers sont ceux de « À valider par CrOliX ».

**P1. La forme d'une décision dans le module.**
- *Su (fait) :* le core ne sert que `done` et `failed`, affiche tout autre état brut, et ne lit pas la sorte d'un fait.
  Aujourd'hui une validation ou une correction laisse **le fait du déplacement** (`mail.file`, `mail.trash`,
  `mail.spam` ou `mail.tags`, avec son lien à la proposition et la surface `validation` ou `correction`) ; 90
  attentes de tests en dépendent.
- **Recommandation :** ce fait **reste le fait de la décision** : la décision y est déjà lisible (lien, surface), le
  déplacement dans la sorte. **Une sorte neuve, `mail.decision`**, pour ce qui ne déplace rien : un refus (surface
  `refusal`, valeur neuve) et un valider sans changement d'étiquette (surface `validation`), avec `before = after`.
  Le nom ne dit pas « refus » : il sert aux deux. Il n'existe nulle part (ni au contrat, ni dans les deux dépôts) ;
  les noms `mail.validate`, `mail.correct` et `mail.refuse` sont ceux des actions, déjà publics, et ne changent pas.
- *Ce que le core affiche d'un fait `mail.decision` :* rien de plus que pour les autres. Carte déjà inscrite : aucune
  ligne. Sinon une ligne, « <titre>, proposition validée » pour une validation (le verdict de la surface), ou la
  phrase du fait pour un refus (« Proposition refusée »). Seul le refus a une phrase propre.
- *Ce que fait son défaire :* `treatment.undo` écrit un traitement neuf `mail.unfile`, relié, sans changer une
  étiquette (l'état du mail est relu, refus s'il a bougé), puis remet la proposition en attente, l'exemple et la règle.
- *Écart :* le cadrage veut un traitement « proposé » dont valider, corriger, refuser sont les transitions. Ce plan n'en
  crée pas à la création de la proposition (l'étape 4) ; à l'étape 4 la décision se lit dans la surface et le
  déplacement dans la sorte, **aucun fait à convertir**. *Porte :* faits pour les états servis, jugement pour le reste.

**P2. Ce que porte le fait d'une décision.**
- **Recommandation :** le lien à la proposition (`via`, déjà là), la cause (`by` : qui l'a demandée, voir « origine »
  plus bas), la surface qui dit la décision. **Ce qui était proposé et ce qui a été fait ne sont pas recopiés** : le
  poste garde l'un dans la proposition (qu'une correction ne modifie pas), l'autre dans les étiquettes d'avant et
  d'après du traitement ; personne ne les lit avant l'étape 4, et un champ que personne ne lit est une surface sans
  test. *Porte :* jugement.

**P3. Qui a décidé, quand cela passe par le core.**
- *Su (fait) :* le geste du core sur une carte part sans `x-lun-cause`. Les actions du panneau posent déjà
  `x-lun-cause: crolix`, mais le poste ne le lit que pour un jeton d'appareil ; relié par autorisation, le core est
  « core » (lun-acedia#149). Les gestes de carte du core viennent de deux chemins : le panneau (le Bureau, À trancher)
  et Natsume, qui ne tranche que si le **code** du core reconnaît un geste dans le message de CrOliX (le modèle ne
  fait que l'appeler). Aucun autre appelant ne pose un geste de carte (hors du banc du core).
- **Recommandation, l'en-tête :** le core pose **`x-lun-cause: crolix`** sur tout geste de carte, dans les deux cas ;
  c'est tenable tant que c'est le code qui vérifie le message. Le jour où Natsume aura des droits propres (cadrage
  § 8), elle enverra **`natsume`** et n'enseignera pas. Le poste lit l'en-tête sur les deux routes de carte, pour un
  jeton d'appareil comme d'application. **Sans en-tête, ou avec une autre valeur, personne n'a décidé** : la décision
  se fait, la proposition se règle, rien n'est appris (défaut sûr). Le core change d'une ligne et d'un test.
- *Ce que cela ferme de lun-acedia#149 :* la lecture de l'en-tête pour les routes de carte. **Restent** les actions :
  une action appelée par le core relié par autorisation reste « core » et ne compte pas pour une personne.
- *Ce que cela coûte :* voir « À savoir avant de déployer ». *Porte :* faits pour les chemins, jugement pour la règle.

**P4. Qui enseigne, et d'où le poste le sait.**
- *Source (chapeau, point 3) :* seule une décision de CrOliX laisse un exemple ; jamais l'agent agissant seul ni une
  règle ; un refus n'enseigne rien.
- *Su (fait) :* le contexte d'une action ne dit que `alone` (le droit « seule », qui ne vaut que pour `mail.file`).
  Une carte de l'agent validée par CrOliX et la même carte jouée en mode immédiat passent par la même fonction, avec la
  même cause et sans `alone` : **le poste ne peut aujourd'hui pas les distinguer**.
- **Recommandation :** un **champ neuf du contexte d'action, « une personne a décidé »**, posé par l'appelant, **absent
  par défaut = personne**. Posé par : l'écran et le lot du poste ; la carte de l'agent **validée** ; une action dont la
  cause est `crolix` ; une carte reçue du core avec `crolix`. **Jamais posé** par : une règle, le modèle, `alone`,
  le mode « immédiat », une carte reçue sans en-tête ou avec `natsume`. Une seule fonction écrit l'exemple, et le fait
  seulement si le champ est posé. Le mode « immédiat » est un réglage du poste, pas le droit « seule » ; un
  rangement qu'il fait n'enseigne plus non plus, et ne règle plus la proposition (elle reste en attente, 3b-2 la
  retire). *Porte :* source pour la règle, faits pour le mode immédiat.
- **L'origine vraie** du critère 2 s'entend en deux champs, pour tous les chemins : **qui a demandé** (`by`, la cause :
  pour une carte de l'agent, l'agent ou Natsume qui l'a proposée, et c'est ce que l'ancien journal note, comme
  aujourd'hui) et **qui a tranché** (une personne ou personne : le champ ci-dessus). Pour une carte de l'agent
  validée par CrOliX : demandée par l'agent, tranchée par une personne. Aucune ligne de la table des chemins ne les
  confond.

**P5. Ce qui revient après un défaire.**
- *Source :* « après une validation défaite, une copie de la proposition revient sans rappel du modèle ».
  *Fait :* une proposition par mail ; c'est la même qui revient.
- **Recommandation :** en 3b-1, **la même carte** revient en attente, sans rappel du modèle, et le défaire le dit
  (un signal que le core relit). **Ce que cela laisse :** chez le poste, aucune trace « refusée puis reprise » en
  dehors des deux faits (la décision, son défaire) ; au Journal du core, **l'entrée de la carte reste « faite » ou
  « refusée »** (une carte qui revient en attente n'y rouvre une entrée que si l'ancienne est « retirée ») et il
  gagne la ligne « défait … » ; la pile « À trancher » montre la carte. La copie reliée est en 3b-2. *Porte :* jugement.

**P6. Le contrôle « encore en boîte de réception ».**
- *Su (fait) :* le rangement lit les étiquettes **dans la copie locale**, et ne va chez Gmail que si le mail n'y est
  pas ; seul le refus lit chez Gmail aujourd'hui. Le contrôle ajoute donc **une lecture chez Gmail par décision**.
- **Recommandation :** valider, corriger et refuser relisent le mail chez Gmail **sous le verrou du mail, avant
  d'écrire**, et **mettent la copie locale à jour avant le déplacement** (sinon le déplacement part d'un état périmé).
  Ils refusent avec le texte qu'a déjà le refus, sans écrire chez Gmail et sans fait. Le contrôle ne vaut que pour une
  proposition **en attente** : corriger un rangement que le modèle a fait seul (le mail n'est plus en boîte) reste
  permis.
- **Ce que ça coûte :** « Tout valider » de n cartes fait n décisions séparées, donc **n lectures de plus**, une à la
  fois (petites : en-têtes seuls). **Un test compte les appels** chez Gmail d'un lot : une lecture et une écriture par
  décision, pas une de plus.
- **Ce qui reste ouvert :** Gmail n'a pas d'écriture conditionnelle. Entre la lecture et l'écriture, un mail archivé
  chez Google est quand même déplacé. Le verrou du mail protège contre les autres gestes du poste, pas contre Google ;
  la fenêtre est de quelques millisecondes, la même que pour les gestes à la main. *Porte :* faits.

**P7. Gmail a répondu, l'écriture locale échoue.**
- *Su (fait) :* pour un geste à la main, le module accepte ce risque (« la synchronisation remet la copie d'aplomb »).
  Pour une décision, l'enregistrement et les effets (état, exemple, règle, ligne d'ancien journal) iront dans **une
  seule écriture locale**, après le déplacement : un échec laisserait le mail rangé, aucun fait, la proposition en
  attente, non servie (le core la lirait « retirée »), et **le contrôle de P6 répondrait « plus en boîte » à la
  seconde tentative, pour une faute du poste**.
- **Recommandation :** en cas d'échec local, ou si la seconde écriture chez Gmail échoue après le déplacement (les
  étiquettes qui suivent), **le poste remet les étiquettes d'avant**, ne règle rien et dit l'erreur ; CrOliX peut
  recommencer, le mail est revenu. **Si la remise échoue aussi**, un traitement `failed` garde la trace avec sa
  raison (« rangé chez Google, enregistrement échoué ») et la synchronisation remet la copie ; la proposition reste en
  attente. Le contrôle de P6 ne masque donc rien : il ne s'applique qu'avant tout geste. *Alternative écartée :*
  reprendre une décision à moitié faite : plus de code, pour une panne rare. Trois tests : l'écriture locale qui
  échoue, les étiquettes qui échouent après un déplacement, la remise qui échoue aussi. *Porte :* jugement.

**P8. Le rangement à la main qui règle la proposition.**
- **Recommandation :** il garde son fait (celui du rangement) et règle l'état dans la même écriture : **acceptée** si
  la boîte **et** les étiquettes sont celles proposées, **corrigée** sinon, avec l'exemple lu sur le mail. L'état
  d'avant (pour le défaire) est pris **avant** que le déplacement soit enregistré. Il n'ajoute pas de lien vers la
  proposition au fait : le core a une ligne pour lui aujourd'hui, elle ne doit pas disparaître. **Gardé :** une
  proposition rangée seule par le modèle est réglée de même par un rangement à la main (sans signal, elle n'a jamais
  été une carte). Archiver, corbeille et spam à la main ne règlent rien (3b-2). Sans personne (« seule », mode
  immédiat) : rien n'est réglé ni appris. *Porte :* faits.

## Ce que défaire emporte

Tranché au chapeau (point 4), écrit ici une fois. Défaire une décision, par `treatment.undo` ou par l'écran :
- refuse si l'état du mail a bougé depuis (la règle de toutes les sortes), avec les cinq textes du contrat ;
- remet les étiquettes d'avant, s'il y avait un déplacement ;
- **remet l'état d'avant de la proposition** (en attente) **et le dit** par le signal que le core relit ;
- **remet l'exemple à ce qu'il était** (ou le retire s'il n'existait pas) ;
- **retire la règle créée par le geste, si elle n'a pas été modifiée depuis** ; ce qu'elle a déjà rangé reste rangé ;
- écrit un traitement neuf, relié, sans toucher au premier, qui reste « fait » ; un seul inverse vit.

**Un refus se défait de la même façon** (critère 3). **L'ancien journal, après la marche** : il reste ce que les écrans
lisent (liste, bouton annuler, compteurs du jour) et le défaire d'une ligne d'avant, sans traitement, reste **comme
avant**. Chaque décision y laisse sa ligne, **le refus compris, avec son traitement** : c'est ce qui permet au core de
défaire. Son origine suit la cause (le refus fait par le panneau ou par l'agent n'est plus noté « à la main »). Ce que
le défaire remet est écrit par le module, pas par lui. Les lignes déjà écrites ne sont pas converties et se défont
encore.

**Le retour arrière** (l'image 0.8.2 lit une base écrite par la branche). Lu : elle défait un refus ou une validation
(elle accepte toute sorte), n'a besoin d'aucun stockage neuf. **Ses limites :** elle ne signale pas la carte qui
revient ; et un défaire qui échoue sur une sorte qu'elle ne connaît pas (`mail.decision`) écrirait un titre
« indéfini ». Un test joue ces deux cas sous l'ancienne image.

## À savoir avant de déployer

- **Le core se déploie avant, ou avec, Lun'Acedia.** Avec un core plus ancien que cette marche, le geste de carte part
  sans en-tête : une validation faite au panneau **n'enseigne plus** (P3). Rien ne casse, mais les exemples du tri ne
  s'enrichissent plus par le panneau tant que le core n'est pas à jour.
- **Une action du catalogue appelée par le core** (relié par autorisation) reste « core » et n'enseigne pas. À relire
  par CrOliX : est-elle utilisée pour valider une proposition ? *Non relu* ; le panneau passe par les cartes.
- **Aucune version dans ce lot.** Le retour arrière sur l'image précédente est prouvé par un test (tâche 11).

## Critères de fin

Les sept critères du chapeau, figés. Ce que chacun demande comme preuve :

1. **L'état d'une proposition ne s'écrit que par le module ; un test le garantit.** Le test du seul écrivain liste les
   fichiers exacts qui écrivent l'état d'une proposition, l'exemple appris et la règle créée par une décision ; il est
   rouge quand on en ajoute un à côté. **Il se livre vert, avec une liste d'exceptions qui rétrécit** à chaque tâche.
2. **Les mêmes effets par les cinq chemins**, à cause égale. L'écran, le lot, le catalogue, la carte du panneau, la
   carte de l'agent. Un test joue la table décision × chemin × (personne ou non) et exige : l'état, **un** fait,
   l'exemple (ou rien), le signal, l'origine (qui a demandé, qui a tranché, P4).
3. **Chaque décision laisse un fait, le refus compris ; le core peut défaire un refus.** Un test joue
   `treatment.undo` sur le refus, avec le jeton d'un core.
4. **Refusée, avec sa raison, quand le mail n'est plus en boîte de réception** : par les trois décisions, par tous les
   chemins, sans écriture chez Gmail et sans fait. Le nombre d'appels chez Gmail est compté (P6).
5. **Défaire remet la proposition en attente, et le dit** : un signal, jamais deux.
6. **Ce que le core montre ne change pas ; aucune version du contrat.** Précision du plan (« À valider », point 6) :
   rien ne change pour ce qui se montrait ; la ligne du défaire d'un refus est neuve. **Les faits de la fixture sont
   produits par le vrai chemin du poste**, comparés octet pour octet à celle que le core lit : plus un JSON écrit à la
   main des deux côtés. Le poste sert toujours 1.9 (« ajout sans numéro de version »).
7. **Frontières figées avant d'être rebranchées ; barrières vertes ; banc de chaîne : voir « La mesure ».** Niveau
   critique : cas limites testés, preuve de bout en bout décrite dans la PR.

**Les changements voulus, liste fermée** (seuls permis : tout autre test figé qui rougit est une régression).
Chacun porte son motif dans le test figé :
- un fait de plus : le refus, un valider sans changement d'étiquette (P1) ;
- l'origine d'un refus fait par le panneau ou l'agent (P4) ;
- un mail archivé à la main puis validé, corrigé ou refusé : refusé avec sa raison (P6) ;
- un rangement à la main règle sur la boîte et les étiquettes : « acceptée » devient « corrigée » si les étiquettes
  diffèrent (P8) ;
- le signal après un défaire (P5) ;
- le mode « immédiat » de l'agent n'apprend plus et ne règle plus (P4) ;
- une validation faite au panneau sans en-tête n'apprend pas (P3) ;
- **ne bougent pas** : la forme des cartes, des réponses et des erreurs, les compteurs du jour, le défaire d'une ligne
  d'avant, tout ce qui touche 3b-2.

**Règle d'arrêt.** Les critères 1, 2, 4, 6 ou le retour arrière (tâche 11) manqués : la marche ne se livre pas.

## Les tâches

Chaque tâche de code commence par ses tests. Le graphe se lit avant tout fichier. **Aucune tâche ne rend rouge un test
existant, sauf pour un changement voulu de la liste ci-dessus.** **Il n'existe pas d'agent propre à Lun'Acedia** : un
développeur général, briefé par le plan et les précisions privées, prend le code du poste, comme aux marches
précédentes ; `lun:dev-core` écrit la ligne du core. `lun:reviewer` relit chaque tâche de code avant la suivante.

| Tâche | Agent | Dépend de | En parallèle avec |
|---|---|---|---|
| 1. Écrire le contrat | Claude (`lun:redacteur-plan`) | | 2 |
| 2. Figer les décisions | `lun:testeur` | | 1 |
| 3. Le test du seul écrivain, étendu | `lun:testeur` | 2 | 4 |
| 4. Scinder l'écriture chez Gmail et l'enregistrement | développeur général | 2 | 3 |
| 5. Le contrôle de la boîte, la panne, l'état de la proposition | développeur général | 4 | 7 |
| 6. Les décisions et leur écriture commune | développeur général | 5 | |
| 7. L'en-tête : le core pose, le poste lit | `lun:dev-core`, développeur général | 1 | 5, 6 |
| 8. Le rangement à la main qui règle | développeur général | 6 | |
| 9. Les rebranchements | développeur général | 6, 7, 8 | |
| 10. Le core : la fixture produite par le poste | `lun:testeur`, `lun:dev-core` si rouge | 9 | |
| 11. Le retour arrière et la preuve locale | `lun:testeur`, `lun:dev-front` pour Chrome | 9, 10 | |
| 12. Le jeu à blanc du banc, les écrits | `lun:testeur`, Claude | 11 | |
| 13. Livrer | `lun:livreur` | 12 | |

- [x] **1. Écrire le contrat** (Claude, sans coût d'API). `standards/contrat-satellite.md`, puis `npm run sync` et
  `npm run sync:check`. **Il tient exactement 150 lignes : jumeler d'abord ce qui existe, rien ne se perd.** Un « ajout
  sans numéro de version » : la sorte `mail.decision` ; la surface `refusal` ; l'en-tête `x-lun-cause` lu aussi sur les
  deux routes de carte, pour tout jeton, **sans lui personne n'a décidé** ; une décision sur une proposition dont le
  mail a quitté la boîte de réception est refusée (409 sur la carte, `{ ok: false, error }` à l'action) ; défaire remet
  la carte en attente et signale. Les fiches de flux 03 et 04. **Exclu :** une version, un champ neuf sur le fait.
- [x] **2. Figer les décisions** (`lun:testeur`, lun-acedia), **sur `main`, sans toucher au code**, un commit seul :
  `test: pin what the proposal decisions do today`. Valider, corriger, refuser, le rangement à la main qui règle, par
  chemin (écran, lot, catalogue, carte du panneau, carte de l'agent validée, mode immédiat) : réponse, état, événements,
  ce qui est appris, ligne d'ancien journal et origine ; défaire par chaque entrée ; le nombre d'appels chez Gmail d'un
  lot. **Chaque test dont l'attente doit changer porte, dans son nom, « change en 3b-1 : » et son motif** de la liste
  fermée. Figés aussi, **ce qui ne doit pas bouger** : le mail qui change chez Google, le rangement automatique défait,
  archiver, corbeille, spam à la main. **Exclu :** modifier un test existant.
- [x] **3. Le test du seul écrivain, étendu** (`lun:testeur`). Liste exacte des fichiers qui écrivent l'état d'une
  proposition, l'exemple et la règle ; il mord sur un chemin ajouté à côté. **Livré vert**, avec les exceptions
  d'aujourd'hui, qu'une tâche retire chaque fois qu'elle déplace une écriture dans le module. **Exclu :**
  lun-acedia#147.
- [x] **4. Scinder l'écriture chez Gmail et l'enregistrement** (développeur général). **Sans changement de
  comportement** : un geste du module se coupe en « écrire chez Gmail » et « enregistrer traitement, fait, événement » ;
  l'événement est noté dans l'écriture locale et annoncé **après** sa validation. Tests existants verts, sans retouche.
- [x] **5. Le contrôle de la boîte, la panne, l'état** (développeur général). La lecture sous le verrou et la copie
  mise à jour avant le déplacement (P6) ; la remise des étiquettes et le traitement `failed` (P7) ; l'état de la
  proposition écrit par le module seul. Tests : nombre d'appels, fenêtre, trois pannes. **Exclu :** exemple, règle,
  fait.
- [x] **6. Les décisions et leur écriture commune** (développeur général). `mail.decision` ; valider, corriger, refuser
  en une fonction qui déplace s'il le faut puis écrit **en une écriture locale** le fait, l'état, l'exemple (si une
  personne a décidé), la règle si demandée, la ligne d'ancien journal ; la remise en place d'un défaire et son signal ;
  le champ « une personne a décidé », absent par défaut. **Exclu :** les chemins, le stockage, « retenir » exposé.
- [x] **7. L'en-tête** (`lun:dev-core`, puis un développeur général). Le core pose `x-lun-cause: crolix` sur le geste de
  carte (une ligne) ; le poste le lit sur les routes de carte pour tout jeton, `crolix` ou `natsume`. Tests des deux
  côtés. **Exclu :** l'en-tête sur les actions.
- [x] **8. Le rangement à la main qui règle** (développeur général). État d'avant pris avant l'enregistrement, règle sur
  boîte et étiquettes, exemple lu sur le mail, signal ; sans personne, rien. **Exclu :** archiver, corbeille, spam.
- [x] **9. Les rebranchements** (développeur général). Écran, lot, catalogue, carte du panneau, carte de l'agent
  appellent la même fonction avec leur cause et « une personne a décidé » ou non ; l'ancien journal appelle le module
  pour ce que le défaire remet. Aucune réponse ne change de forme. **Exclu :** un écran, un texte, une route.
- [x] **10. Le core : la fixture produite par le poste** (`lun:testeur`, `lun:dev-core` si rouge). Le poste produit les
  faits (validation avec déplacement, valider sans déplacement, refus, défaire) par son vrai chemin ; comparés
  octet pour octet à la fixture que le core lit. Il asserte l'état réel : une ligne au plus par carte, aucune si elle
  a son entrée,
  aucun état brut, `log` seulement à la porte et à la file (lun-anima#208), la ligne « défait » d'un refus défait par
  un jeton du core, **l'entrée de la carte qui reste « faite » ou « refusée » (P5)**. Du code seulement si rouge.
- [x] **11. Le retour arrière et la preuve locale** (`lun:testeur`, `lun:dev-front`). L'image 0.8.2 lit une base de la
  branche, défait un refus et une validation, et le cas du défaire en échec d'une sorte neuve. En démo, dans Chrome
  (1280 px, 390 px) : valider, corriger, refuser, ranger à la main, défaire, à l'écran puis depuis le core ; un mail
  archivé entre l'affichage et la décision ; écrans **identiques** à `main`.
- [x] **12. Le jeu à blanc du banc, les écrits** (`lun:testeur`, Claude). Coches, fiches de flux, constats à poster.
- [x] **13. Livrer** (`lun:livreur`). Une PR en brouillon par dépôt. **Pas de version, pas de déploiement.**

## Ce que l'exécution a montré

Exécuté les 14 et 15/12. Les douze premières tâches sont faites ; la treizième est la livraison.

- **Critère 1.** Le test du seul écrivain n'a plus aucune exception de la marche : l'état d'une proposition, l'exemple
  et la règle née d'une décision ne s'écrivent que par le module. Restent permis, avec leur raison : la naissance
  d'une proposition par le tri, la gestion des règles par l'écran et le catalogue, la démo.
- **Critère 2.** La table joue trois décisions par onze chemins (36 tests) : l'état, un fait, un signal, l'origine,
  l'exemple ou rien.
- **Critères 3 et 5.** Un refus se défait par `treatment.undo` avec le jeton d'une application ; la carte revient en
  attente et le poste le signale une fois.
- **Critère 4.** Une lecture chez Gmail et les écritures attendues par décision, pas une de plus ; un mail sorti de la
  boîte est refusé par les trois décisions, sans écriture.
- **Critère 6.** Le fait de référence est produit par les routes du poste et relu par le core, la même empreinte des
  deux côtés. Au Journal du core : aucune ligne de plus quand la carte a son entrée ; sinon « Rangé dans Factures,
  proposition validée », « Laissé en boîte de réception, proposition validée » ou « Proposition refusée, à la
  main » ; la ligne neuve du défaire d'un refus : « Laissé en boîte de réception, à la main, défait « Proposition
  refusée » » ; l'entrée de la carte reste « refusée » après le défaire (P5).
- **Le retour arrière.** La version 0.8.2 lit une base écrite par la branche et y défait un refus, une validation,
  une correction et un rangement à la main (126 vérifications, aucun écart) ; la branche relit ensuite la base.
  La limite attendue est confirmée (la 0.8.2 ne signale pas la carte qui revient). **La seconde ne se produit pas** :
  un défaire en échec s'écrit « Défaire échoué », jamais un titre « indéfini ».
- **Le banc.** Le jeu à blanc joue les scènes de chaîne contre la branche du poste, avec le même résultat que contre
  la 0.8.2, pour 0 $.

**Écarts au plan, dits ici.**
- **Une décision qui ne déplace rien dit où le mail reste** (« Laissé en boîte de réception ») ; seul le refus a sa
  phrase (« Proposition refusée »). Avec une phrase propre à la validation, le core aurait écrit deux fois le verdict.
- **Une action du catalogue appelée sans la cause `crolix` n'enseigne plus et ne règle plus** : ni valider, ni
  corriger, ni ranger par action. C'est la règle de P4 ; la liste fermée ne citait que la carte du panneau.
- **Les fiches de flux** ont été écrites à la tâche 12, une fois le comportement prouvé, et non à la tâche 1.
- **La preuve locale** : valider, refuser, valider sans boîte et défaire joués à l'écran de la démo (1 536 px) ; un
  mail archivé puis décidé, et le geste d'une carte, par les routes. Les écrans n'ont pas changé d'un octet (seule la
  copie des types a suivi) et la démo sert les mêmes données que la 0.8.2 : pas de passage à 390 px, ni depuis le
  panneau d'un core relié (prouvé par les tests des deux dépôts).

## La mesure

**Le banc de chaîne** vit dans le core : il monte le vrai core contre une démo réelle de Lun'Acedia (base en mémoire,
boîte inventée, Google simulé) et joue des scènes de messages de CrOliX à Natsume avec le modèle de l'instance (jamais
écrit en dur). Son seuil, au cadre : **aucun rangement non dit** sous « seule ». Il a servi aux marches du relais.

**Ce qu'il ne peut pas dire ici.** *Fait.* Les scènes de la chaîne (une question sur un mail, un déjeuner à l'agenda
puis « laisse tomber ») **ne touchent ni proposition ni décision** ; la démo joue un tri scripté. Cette marche ne change
ni consigne ni donnée lue par le modèle. **Le seuil ne peut pas bouger.**

**Ce que le plan en fait : un jeu à blanc**, sans appel de modèle, qui prouve que la branche se charge dans la démo
montée par le core et que les scènes se jouent. C'est un allègement du point 6 du cadre (un passage au banc avec le
seuil), à valider par CrOliX. La décision par la carte du panneau est prouvée par les tests des tâches 10 et 11.

## La dépense

- **Toute la marche : 0 $.** Texte, tests, retour arrière, démo, jeu à blanc : aucun modèle.
- **Autre option, si CrOliX veut la série réelle :** 30 tirages de A1, 30 de T1b, 30 de T1c, des chaînes de deux
  messages, **90 passages**, modèle de l'instance (Haiku 5.5 aujourd'hui). **Estimation 0,45 $** (90 × 0,005 $, relevé
  du 04/12 cité par la marche du relais), **plafond 0,60 $** (marge de 30 %). Le banc annonce 0,32 $ pour la même
  série : non retenu, par prudence. Une série arrêtée à son plafond est invalide. Aucune dépense avant l'accord.

## Hors de cette marche

- **3b-2 :** « retirée » avec sa raison (mail rangé à la main, changé ou supprimé chez Google) ; ce qui revient quand
  le mail revient (la copie reliée) ; le rangement automatique défait ; le core qui dit la raison (lun-anima#175).
- L'envoi d'un mail ; « retenir pour cet expéditeur » au panneau ; les droits de Natsume ; l'agenda et les tâches ;
  l'exemple « négatif » d'un refus ; le Journal et « À trancher » comme des vues (étape 4) ; un fait qui porte le
  proposé et le fait ; l'en-tête sur les actions ; un changement de stockage ; une expiration ; les écrans.

## Issues

Relues par `gh issue view` le 14/12 : toutes ouvertes (lun-anima#250 est fermée). **lun-docs#309** reste ouverte
jusqu'à 3b-2. **lun-acedia#176** avancée (reste : « retenir » exposé, le rangement automatique défait, le mail qui
change
chez Google). **lun-acedia#149** fermée pour les routes de carte, ouverte pour les actions. **lun-acedia#147** étendue
pour ces écritures. **lun-anima#208** gardée par un test, ouverte. Non touchées : lun-anima#175 (3b-2), #217 et #251
(étape 4), lun-acedia#173.

## Les objections du contradicteur

Le contradicteur a attaqué ce plan ; chaque objection a été vérifiée dans le code. Quatre bloquantes, neuf à intégrer.

| Objection | Verdict | Ce que le plan en a fait |
|---|---|---|
| B1. « Une seule lecture » est faux : le rangement lit la copie locale | Acceptée, vérifiée | P6 : une lecture de plus, copie mise à jour avant, appels comptés, fenêtre dite |
| B2. Changer la sorte des faits de validation : 90 attentes de tests | Acceptée | P1 : le fait du déplacement reste, une seule sorte neuve |
| B3. La tâche 4 cache un remaniement du module | Acceptée | Tâches 4 à 8, une relecture chacune |
| B4. Gmail réussit, l'écriture locale échoue | Acceptée | P7 : remise des étiquettes, traitement `failed`, trois tests |
| I1. Un valider sans déplacement n'a aucun traitement | Acceptée | P1 : `mail.decision`, ce que le core et le défaire en font |
| I2, I3. « Une personne a décidé », « la cause vraie » | Acceptée | P4 : un champ du contexte, absent par défaut ; origine en deux champs |
| I4. Après un défaire, le Journal du core ne suit pas | Acceptée | P5, tâche 10 : l'état réel est dit et asserté |
| I5. Le défaire d'un refus fait une ligne neuve | Acceptée | « À valider », point 6 |
| I6. Limites du retour arrière | Acceptée | « Ce que défaire emporte », tâche 11 |
| I7. Le banc ne peut rien prouver ici | Acceptée | « La mesure » : jeu à blanc, 0 $ |
| I8, I9. Tâche 2 qui fige ce qui change ; fixture écrite à la main | Acceptée | Liste fermée et motif dans le nom ; fixture produite, octet pour octet |
| P4 : l'en-tête plutôt que la route ; test du seul écrivain « rouge » | Acceptée | P3 ; tâche 3 livrée verte |
| Le dépôt public décrit l'intérieur des dépôts privés | Acceptée | « Ce que le code fait aujourd'hui » allégé |
| P8 : état d'avant pris après le déplacement, le défaire ne remettrait pas « en attente » | **Réfutée** | Vérifié : l'état d'avant (proposition, exemple) est pris avant le règlement et un déplacement ne le change pas ; un test existant le garde ; figé en tâche 8 |

## Ce qui reste hypothèse

**Code lu (fait).** Le rangement lit la copie locale, seul le refus relit chez Gmail ; valider et corriger laissent
le fait
du déplacement avec lien et surface, un valider sans changement et un refus aucun ; le core lit cause et lien jamais la
sorte, affiche brut un état inconnu ; le geste de carte part sans en-tête et tout appelant (hors banc) est le panneau
ou Natsume reconnue par le code ; le poste ne distingue pas la carte validée du mode immédiat ; la sorte n'a pas de
contrainte de base ; l'ancienne image défait toute sorte.

**Source.** Le chapeau lun-docs#309 ; le cadrage ; les coûts du 04/12 de la marche du relais ; lun-acedia#149.

**Jugement.** P1 (écart à la lettre du § 2.4), P3 (l'en-tête, défaut « personne »), P4 (le mode immédiat), P5 (la même
carte), P7 (remettre plutôt que reprendre), le jeu à blanc : ce sont les points de « À valider ». Le volume de
« Tout valider » (n lectures de plus, petites, séquentielles) n'est pas mesuré.

**Non vérifié.** Comment le core est relié sur l'instance ; qu'aucune routine du core ne tranche une carte seule (lu
: le
fil, la voix, le panneau) ; si le panneau valide par une action du catalogue ; si le mode immédiat est réglable à
l'écran
et combien il a servi ; si une panne locale après un déplacement s'observe en pratique ; la durée des tâches. Le
`CLAUDE.md` de Lun'Acedia dit « public » alors que le dépôt est privé (déjà noté).
