# Axe assistant, marche 3b-2 : la sortie sans décision. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Livré par :** Lun-Ecosystem/lun-docs#311 (ce plan, le contrat, les fiches de flux), lun-acedia#178 et
> lun-anima#290 (dépôts privés), en brouillon.
>
> **Issues :** Lun-Ecosystem/lun-docs#309 (le chapeau de la marche 3b, public). Précisions privées : lun-acedia#176
> (le tri tel que le code l'écrit) et lun-anima#175 (ce que le core fait des faits). **Cadrage :**
> `docs/specs/2026-12-01-axe-assistant.md` (§ 2.1, § 2.3 point 6, § 2.4, § 4 point 3).
>
> **Suite de :** [la marche 3b-1](2026-12-14-axe-assistant-3b-1-la-decision.md), fusionnée le 15/12 (lun-docs#310,
> lun-acedia#177, lun-anima#289), sans version. Elle a fait de la décision d'une proposition un seul chemin.
>
> **Niveau :** `niveau:critique` (le contrat entre le core et un poste, un état stocké neuf, un stockage qui change,
> plusieurs chemins refaits).
>
> **Statut : validé par CrOliX le 15/12** (« je valide les recommandations ») : les dix choix de forme (a à j) tels
> que recommandés, après la contestation. **Exécuté le 15/12** (voir « Ce que l'exécution a montré »), livré en
> brouillon. Écrit le 15/12. Le cadre (sept critères, sept décisions) est **validé le
> 15/12** : ce plan ne le rouvre pas. Il ne décrit que des comportements vus de l'extérieur ; le détail des
> dépôts privés (fichiers, lignes) est dans leurs issues.
>
> **Ce que Claude a relu.** Le cadre validé, les relevés et la confrontation du 15/12, le plan de 3b-1 et sa section
> « Ce que l'exécution a montré », la spec, le contrat, les fiches de flux 03 et 04, les standards d'écriture ; puis le
> code du poste (`main`, et l'étiquette de la version en service pour le retour arrière) et du core, par le graphe puis
> les fichiers. **Chaque constat est marqué : fait (code ou contrat relu), relevé (pris d'un relevé, non relu),
> source (cadre validé) ou jugement (Claude).**

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/axe-assistant-3b-2` | #309 : ce plan, le contrat, les fiches de flux, les coches | critique |
| lun-acedia | `feat/assistant-retrait` | #176 (privée) | critique |
| lun-anima (le core) | `feat/assistant-retrait` | #175 (privée) | standard |

Une branche et une PR par dépôt, en brouillon, jamais empilées. **Aucune version, aucun déploiement dans ce lot.**
Une seule marche en code à la fois.

**But.** Qu'une proposition du tri **ne reste jamais en attente quand son mail a quitté la boîte de réception**, et que
le Journal dise pourquoi. Qu'elle revienne quand le mail revient. Qu'un rangement automatique défait redonne une
carte. Les écrans ne changent pas.

## Critères de fin (figés le 15/12)

1. Une proposition en attente dont le mail quitte la boîte de réception devient « retirée », avec sa raison, écrite
   par le module seul. Pour chaque cause : geste à la main (archiver, corbeille, spam), rangement sans personne,
   changement chez Google, suppression chez Google.
2. Aucune proposition ne reste en attente sans mail en boîte de réception, les lignes déjà anciennes comprises.
3. Le mail revient : la proposition retirée revient en attente, sans appel au modèle, signalée une fois.
4. Défaire un rangement automatique donne une carte en attente, sans appel au modèle.
5. Le core écrit la raison à la place de « sans décision ». Un core d'avant lit un poste neuf, et l'inverse.
6. Les écrans du poste ne changent pas.
7. Les frontières sont figées par des tests avant d'être rebranchées, les barrières sont vertes, le banc à blanc ne
   montre aucun rangement non dit. Dépense : 0 $.

**Les sept décisions du cadre (15/12), non rouvertes.**
1. « Retirée » est stockée, pas calculée à la lecture.
2. La « copie reliée » : la même proposition revient en attente ; le lien est la ligne neuve que le core ouvre déjà
   pour une carte revenue. Pas de seconde ligne en base, pas de nouvel identifiant de carte. Écart assumé à la lettre
   de la spec (« une proposition neuve »).
3. Ce qui revient : une proposition retirée ou rangée automatiquement. Une proposition déjà décidée (validée,
   corrigée, refusée) ne revient pas quand le mail est remis en boîte chez Google.
4. Le stockage change (la raison et sa date) : le retour arrière sous la version d'avant n'est plus acquis ; ce qui
   tient est prouvé, la limite est écrite avant la fusion.
5. Les lignes déjà anciennes sont rattrapées à la première synchronisation, raison « sortie avant cette marche »,
   sans signal.
6. Le core ne fait que dire la raison. Ce que Natsume relit d'une carte retirée reste à l'étape 4.
7. Niveau : critique.

Déjà tranché le 14/12 et non rouvert : une proposition n'expire jamais par le temps ; seule une décision de CrOliX
enseigne, un retrait n'enseigne rien ; le core change le moins possible.

## Validé par CrOliX le 15/12

Dix choix de forme, que le cadre ne tranche pas, **validés tels que recommandés**. Chacun a sa recommandation et dit
si elle repose sur un fait testé ou sur un jugement. Le détail est dans « Les choix de forme ».

| # | Choix | Recommandation | Porte |
|---|---|---|---|
| a | Les mots de la raison | Sept codes, sept phrases, le texte d'aujourd'hui quand la raison manque | jugement |
| b | Comment la raison voyage | `status: 'expired'` gardé, un champ optionnel `withdrawn`, sans numéro, sans fait | faits |
| c | Le stockage | Un état « retirée », la raison, la date du dernier mouvement ; rien pour l'état d'avant | jugement |
| d | Qui écrit et quand | Une fonction du module, seule à signaler ; la synchronisation laisse un mail qu'un geste vient de toucher | faits |
| e | Le retour | Retirée toujours, automatique seulement si le retour est vu ; un signal, zéro appel au modèle | jugement |
| f | Les lignes anciennes | Première synchronisation, raison `before`, sans signal, lignes sans mail comprises | source |
| g | Les écrans | Aucune ligne de code ; la puce disparaît d'un mail archivé listé | faits |
| h | Le retour arrière | Prouvé par un script ; limite écrite ; une requête de remise avant de revenir en arrière | faits |
| i | Décider une proposition retirée | Refus avec le texte d'aujourd'hui ; la décision relit Google d'abord | faits |
| j | La carte revenue | Jamais prise par « Tout valider » ; datée de son retour | faits, jugement |

## Ce que le code fait aujourd'hui

Relu le 15/12 sur `main` (poste 0.8.2 et suites de 3b-1, core 0.9.0 et suites). Ce que CrOliX voit de l'extérieur.

- **Fait.** Un mail archivé, mis à la corbeille ou marqué spam **à la main** laisse sa proposition « en attente » en
  base. Le poste ne la sert plus (la liste « À valider » exige la boîte de réception) et la carte lue seule est
  servie « expirée », **sans raison** : « expirée » est calculée à la lecture. Le poste signale que la carte a quitté
  l'attente, une fois.
- **Fait.** Un mail changé chez Google (archivé, déplacé, corbeille) est vu par la synchronisation : la copie locale
  suit, **rien d'autre ne bouge**, la proposition reste « en attente ». Un test le fige.
- **Fait.** Un mail **supprimé** chez Google est retiré de la copie locale. Sa proposition reste en base, sans mail,
  « en attente » pour toujours. **Aucun test** ne la couvre. Le poste la sert encore, avec un titre vide, si le core la
  demande par son identifiant.
- **Fait.** Un rangement fait **sans personne** (le droit « seule », le mode « immédiat », une action du catalogue sans
  la cause `crolix`) ne règle pas la proposition : elle reste « en attente », mail hors de la boîte (3b-1, P4 et P8).
- **Fait.** Défaire un archivage à la main remet l'état d'avant, mais **ne signale pas** la carte redevenue servie. Le
  mail remis en boîte chez Google la rend servie sans aucun signal propre.
- **Fait.** Défaire un rangement **automatique** remet le mail en boîte de réception, laisse la proposition
  « automatique » et le mail n'est **jamais reproposé** : il n'est plus jamais trié, et aucune carte n'existe.
- **Fait.** Une décision (valider, corriger, refuser) refuse un mail hors de la boîte parce que la proposition est
  « en attente » : le test porte sur cet état. Avec un état neuf, ce refus doit être gardé (choix i).
- **Fait (core).** Une carte lue `expired`, ou inconnue du poste (404), donne la même étape au Journal : « Retirée par
  <agent du poste>, sans décision. », issue « retirée ». Le core refuse un état de carte qu'il ne connaît pas, et
  ignore un champ en plus. Une carte revenue en attente après « retirée » ouvre une ligne neuve, reliée à l'ancienne.
- **Fait (écrans).** Les écrans ne comparent l'état d'une proposition qu'à « en attente » et « automatique ». Un état
  neuf est lu comme ni l'un ni l'autre.
- **Source.** Aucune expiration par le temps (chapeau, point 1). Aucune des références lues ne retire une proposition
  parce que son objet a changé ; Renovate la garde visible avec la raison, SaneBox lit le retour comme un signal.

## Les choix de forme

### a. Les mots de la raison

- *La question.* Quelles raisons le core écrit-il à la place de « sans décision », et dans quels mots ?
- *Ce que disent les sources.* Le cadre veut une raison par cause ; la confrontation n'en donne aucune à copier
  (MyAlfred ne garde qu'un texte libre d'erreur, Renovate écrit « abandoned » au titre). Le standard d'écriture veut un
  registre neutre, sans « je » ni « tu », un fait par ligne, la raison d'un échec toujours dite. Le core écrit déjà
  ses étapes en code, avec le nom de l'agent du poste.
- *Notre contexte.* Le poste connaît la cause, le core connaît les mots. Une liste fermée de codes laisse le poste
  d'avant et le core d'avant se lire sans erreur, puisqu'un code inconnu retombe sur le texte d'aujourd'hui. Le mot
  « spam » est celui de l'écran du poste et du contrat ; « indésirable » n'y figure pas.
- **Recommandation : sept codes, une phrase chacun.** Le badge reste « Retirée ».

| Code | Quand | Phrase du core |
|---|---|---|
| `archived` | Archivé par une personne (écran, lot, catalogue de cause `crolix`) | Retirée : mail archivé à la main. |
| `trashed` | Mis à la corbeille par une personne | Retirée : mail mis à la corbeille à la main. |
| `spam` | Marqué spam par une personne | Retirée : mail marqué comme spam à la main. |
| `alone` | Rangé sans personne : droit « seule », mode « immédiat », catalogue sans cause de personne | Retirée : mail rangé sans décision par <agent du poste>. |
| `moved` | Changé chez Google : hors de la boîte de réception (archivé, déplacé, corbeille, spam) | Retirée : mail changé chez Google, hors de la boîte de réception. |
| `deleted` | Supprimé chez Google | Retirée : mail supprimé chez Google. |
| `before` | Sortie de la boîte avant cette marche (rattrapage) | Retirée : mail sorti de la boîte de réception avant cette version. |

- **Quand la raison manque** (poste d'avant, code inconnu, carte 404) : le texte d'aujourd'hui, mot pour mot,
  « Retirée par <agent du poste>, sans décision. ». Une carte 404 garde ce texte : le corps de la réponse n'est pas lu
  (lun-anima#175, hors de cette marche).
- *Écarté.* Distinguer corbeille et spam chez Google, ou un rangement de l'agent d'un rangement de Natsume : la cause
  de Natsume ne dit que qui a transmis la demande, et c'est l'agent du poste qui range. Deux codes de plus, aucune
  information de plus.
- *Porte :* jugement (les mots) ; faits (le texte de repli, les causes).

### b. Comment la raison voyage

- *La question.* Dans quel champ de la carte, avec quelles valeurs, avec ou sans numéro de version, avec ou sans fait ?
- *Ce que disent les sources.* La règle du contrat : un champ optionnel n'est pas une rupture. 3b-1 a ajouté sans
  numéro. Le core refuse un **état** de carte inconnu mais ignore un **champ** en plus.
- **Recommandation.** La carte garde `status: 'expired'` (le core d'avant le lit). Elle gagne un champ optionnel,
  `withdrawn`, qui porte l'un des sept codes ci-dessus, **seulement** sur une carte « expirée » issue d'un retrait.
  Pas de date sur la carte : le core date l'étape à sa lecture, la date reste en base. **Sans numéro de version** :
  « ajout du 15/12/2026, sans numéro de version », une phrase dans le paragraphe des ajouts, et le champ dans la
  ligne de `Card`. Le contrat tient aujourd'hui **150 lignes** : l'ajout se fait dans des lignes existantes, aucune
  ligne de plus.
- **Pas de fait.** Le geste à la main a déjà son fait (archiver, corbeille, spam) ; un changement venu de Google n'est
  pas un traitement (spec § 2.1) ; un retrait n'enseigne rien et ne se défait pas lui-même. Un fait de plus demanderait
  un traitement de plus, et le core lit déjà la carte. *Autre option :* un fait « retirée » par retrait : plus de code
  des deux côtés, aucun lecteur.
- **Le signal ne change pas** : l'événement « boîte mise à jour » qui nomme le mail, puis le core relit la carte.
- *Porte :* faits (la règle du contrat, la lecture du core) ; jugement (pas de fait, pas de date).

### c. Le stockage

- *La question.* Que garde la base pour une proposition retirée ?
- *Ce que disent les sources.* Décision 1 du cadre : l'état est stocké. La base n'a aucune contrainte sur l'état de
  la proposition, et le poste ne refuse pas une base plus neuve que lui. Les migrations sont une liste qu'on allonge.
- **Recommandation.** Un état neuf « retirée » ; **une colonne pour le code de la raison, une pour la date du dernier
  mouvement** (le retrait, puis le retour) ; une migration, en fin de liste. **Rien pour l'état d'avant** : seule une
  proposition « en attente » est retirée, et elle revient toujours « en attente », de même qu'une proposition
  automatique qui revient (choix e). À son retour, la raison est **effacée** et la date devient celle du retour
  (choix j) : elles disent le dernier mouvement, pas un historique, que le Journal du core garde. **L'effacement vit
  dans l'écriture de l'état par le module**, pas dans un seul de ses appelants : tout passage à un autre état que
  « retirée » efface la raison. Aucune ligne n'est supprimée, aucune convertie, hors du rattrapage (choix f).
- *Porte :* jugement (pas d'état d'avant, effacer au retour) ; faits (pas de contrainte, ouverture d'une base neuve).

### d. Qui écrit et quand

- *La question.* Par où passe un retrait, pour que le module reste le seul écrivain ?
- *Ce que disent les sources.* Spec § 2.1 : un objet ne s'écrit que par un traitement ou par la synchronisation, et
  chaque changement fait réévaluer ses traitements non finis. Toute écriture locale d'un geste passe par une seule
  fonction d'enregistrement, qui écrit le traitement, le fait, les étiquettes locales puis les effets de l'appelant.
- **Recommandation : une fonction du module, « mettre en ordre la proposition d'un mail »**, dans un fichier du module
  qui ne dépend ni de la synchronisation ni du déplacement (pas de cycle d'imports). Elle lit l'état réel du mail et
  fait **une transition au plus**, avec son signal, **une seule fois** :
  - proposition « en attente », mail hors de la boîte (ou absent) : « retirée », avec le code ;
  - proposition « retirée », mail revenu en boîte : « en attente », raison et date effacées ;
  - proposition « automatique », mail **revenu** en boîte (le retour est vu, pas supposé) : « en attente » ;
  - tout autre cas : rien.
- **« En boîte »** a un seul sens, celui que le poste applique déjà partout : l'étiquette de la boîte de réception,
  sans la corbeille ni le spam.
- **Un seul émetteur par mouvement.** Aujourd'hui le rangement à la main signale déjà « la carte a quitté l'attente »
  pour tout geste, réglé ou non, et le défaire signale le retour d'une décision. Après la marche : une décision
  signale sa décision et son défaire (3b-1, inchangé) ; **le retrait et le retour ne sont signalés que par la fonction
  de mise en ordre**. Chaque ligne de la table des tests compte **un** événement par geste, jamais deux.
- **Trois appelants.**
  1. **Un geste du poste** : dans la transaction du fait, **après** les effets de l'appelant. Une décision a déjà réglé
     sa proposition, il ne reste rien à retirer. Le code vient du geste **seulement si c'est lui qui a sorti le mail
     de la boîte** (en boîte avant, plus après) : corbeille, spam ou archive par une personne ; `alone` sans personne
     (le champ de 3b-1). Un geste sur un mail déjà sorti chez Google retire avec `moved`. Aucune écriture de plus pour
     un geste qui ne change aucune étiquette.
  2. **La synchronisation**, **à la fin de chaque passe, avant d'annoncer ses changements** : un seul **balayage** des
     propositions en attente dont le mail n'est pas en boîte (`deleted` si le mail n'existe plus, `moved` sinon) et des
     retirées dont le mail y est revenu ; plus, pour les propositions automatiques, les mails qu'elle vient de **voir
     revenir** (étiquettes d'avant sans la boîte, d'après avec). Le balayage couvre aussi un mail lu entre-temps par
     une recherche, un tri qui finit après un geste, la double panne. Les identifiants retirés ou revenus s'ajoutent à
     son événement, sans doublon.
  3. **Une décision**, après qu'elle a relu le mail chez Google (choix i).
- **La synchronisation ne met pas en ordre un mail dont le verrou est tenu, ni un mail qu'un geste a touché depuis
  le début de sa passe** : elle le reprend à la passe suivante (une minute au plus). Le verrou seul ne suffit pas :
  la synchronisation lit Google puis écrit sa copie plus tard, et un geste **fini entre les deux** laisse une copie
  périmée d'une passe. Sans cette règle, une proposition tout juste retirée reviendrait, puis serait retirée de
  nouveau, avec deux signaux et deux lignes au Journal du core. *Fait :* le verrou se consulte, chaque traitement
  porte sa date. *Repli, si la date ne suffit pas :* relire le mail chez Google avant un mouvement décidé par la
  synchronisation (un appel par mouvement, rare).
- **Le tri** peut écrire une proposition « en attente » pour un mail sorti pendant qu'il classait (son appel au
  modèle est long). Le balayage la retire à la passe suivante : le critère 2 est vrai **après une passe**, et son
  test en déclenche une.
- **La double panne** (3b-1, P7 : Gmail a déplacé le mail, l'enregistrement local et la remise ont échoué) : un
  traitement « échoué » reste, la copie locale est fausse. La synchronisation la corrige, le balayage retire la
  proposition avec `moved`. C'est la vérité : le mail a changé chez Google.
- **Le rangement fait sans personne** passe par le chemin 1 et dit `alone` ; il n'enseigne rien, comme en 3b-1.
  Le tri qui range lui-même (règle ou modèle) donne une proposition « automatique », jamais « en attente » : aucun
  retrait.
- *Porte :* faits pour les chemins, le verrou, l'ordre des effets ; jugement pour le balayage comme filet.

### e. Le retour

- *La question.* Quand une proposition sortie revient-elle, laquelle, et que devient-elle ?
- *Ce que disent les sources.* Décisions 2 et 3 du cadre. La confrontation : aucune référence ne ressuscite l'ancienne
  proposition ; SaneBox lit une remise en boîte comme un entraînement, et le rappel d'un autre outil y est piégé.
- **Recommandation.**
  - **Les causes :** défaire par le module (le bouton « annuler » de l'ancien journal, ou `treatment.undo` du core) ;
    mail remis en boîte chez Google, **vu par la synchronisation**.
  - **Ce qui revient :** « retirée » : toujours, dès que le mail est en boîte. « Automatique » : seulement quand la
    **mise en boîte est vue** (par un défaire, ou par la synchronisation qui compare les étiquettes d'avant et
    d'après). Pas d'état supposé : une proposition automatique dont le mail est déjà en boîte au déploiement ne
    redevient pas une carte (sinon un lot de cartes anciennes tomberait d'un coup).
  - **Ce qui ne revient pas :** « validée », « corrigée », « refusée » : le mail remis en boîte à la main ou par un
    outil tiers ne rouvre pas une décision de CrOliX. Le défaire d'une décision, lui, a son chemin de 3b-1.
  - **Le signal :** « boîte mise à jour », **une fois** par retour, jamais deux (le défaire de l'ancien journal avait
    déjà le sien : un test compte). Le core relit la carte, qui est « en attente », et ouvre sa ligne neuve reliée à
    l'ancienne (lun-anima#257).
  - **Aucun appel au modèle :** la proposition est la même, avec sa source, sa confiance, sa raison de tri et sa
    synthèse. Un test place un faux classifieur qui compte ses appels et la dépense : zéro.
  - **Une proposition automatique défaite devient une carte « en attente »**, avec sa source (règle ou modèle) et sa
    confiance, **sans exemple** (rien n'en a appris, un rangement automatique n'enseigne pas). Une règle y compris :
    un seul chemin, sans cas à part.
- **Limites écrites.**
  - Un mail remis en boîte chez Google, **lu par une recherche avant la synchronisation**, n'est pas vu comme un
    retour pour une proposition « automatique » (la « retirée » revient quand même, par le balayage).
  - **Une ligne de l'ancien journal écrite avant le 06/12** (sans traitement) : défaire un rangement automatique de
    cette époque remet le mail en boîte **sans carte**, comme aujourd'hui ; une « retirée » revient à la passe
    suivante. Les rangements automatiques faits depuis la version du 06/12 portent tous un traitement. *Autre
    option :* un quatrième appelant dans cette branche d'avant, que 3b-1 a gardée intacte exprès. Jugement.
  - **Une proposition retirée depuis longtemps** peut revenir avec une boîte ou une étiquette supprimée depuis : la
    valider est refusé avec la raison d'aujourd'hui, la corriger ou la refuser la règle. Ce cas existe déjà pour toute
    proposition en attente ; il n'est pas traité ici.
- *Porte :* jugement (limiter l'automatique au retour vu) ; faits (le chemin du défaire, le signal, la ligne neuve).

### f. Le rattrapage des lignes anciennes

- *La question.* Comment les propositions déjà « en attente » hors de la boîte sortent-elles, et avec quelle raison ?
- *Source.* Décision 5 : à la première synchronisation, raison `before`, sans signal (le core a déjà dit ces cartes
  « retirées » : il les a lues absentes).
- **Recommandation.** **La première passe de synchronisation qui suit le déploiement** balaye toute proposition en
  attente dont le mail n'est pas en boîte **ou n'existe plus** (les lignes sans mail), les retire avec `before`, **sans
  signal**, puis note dans l'état de la synchronisation qu'elle l'a fait, **dans la même transaction** : une passe
  interrompue recommence entière. Le balayage ne lit que les propositions en attente, pas toute la base. Les passes
  suivantes retirent avec la raison d'après leur cause.
- *Écarté :* le faire dans la migration. La copie locale d'un mail peut retarder sur Google (le poste arrêté), donc la
  synchronisation reste nécessaire : deux mécanismes pour un.
- *Porte :* source (le moment, la raison) ; jugement (la marque dans l'état de la synchronisation).

### g. Les écrans

- *Fait (relu).* Leur code ne change pas : ils ne comparent l'état d'une proposition qu'à « en attente » et
  « automatique ». La copie des types des écrans suit celle du serveur (une valeur de plus dans une union).
- **Conséquence visible, à décider par CrOliX.** Un mail archivé qu'on **liste** (Archive, une recherche, Corbeille)
  porte aujourd'hui sa proposition « en attente » et **montre la puce de proposition**. Avec « retirée » stockée,
  **la puce disparaît**. Un geste de rangement sur un tel mail, qui tentait de valider une proposition périmée, se
  fait comme pour tout mail. C'est ce que le critère 2 dit (aucune proposition en attente sans mail en boîte), et le
  critère 6 reste vrai (le code des écrans ne change pas), mais **ce que l'écran montre change**. Vu à la lecture du
  code, non rejoué : la démo le montrera (tâche 13).
- **Recommandation :** l'accepter. *Autre option :* une alerte « puce périmée » : un écran à toucher, hors critère 6.
- *Porte :* faits (la lecture), jugement (l'acceptation).

### h. Le retour arrière

- *La question.* Que fait la 0.8.2 d'une base écrite par la branche ?
- *Fait (relu sur l'étiquette).* Elle ouvre la base : elle ne rejoue que les migrations qui manquent, ne refuse pas
  une base plus neuve, lit ses lignes sans lister les colonnes. Les colonnes en plus sont ignorées. **Un état qu'elle
  ne connaît pas** : sa route de carte le lit « faite » (tout état autre qu'« en attente » et « refusée »), la liste
  « À valider » ne le montre pas, les écrans ne montrent pas de puce. **Elle ne remet jamais en attente** : une
  proposition « retirée » dont le mail revient reste retirée tant qu'on est sous la 0.8.2. Une décision sur une carte
  retirée dirait « déjà traitée ».
- **Ce qui se prouve** par un script hors dépôt, comme en 3b-1 : la 0.8.2 ouvre une base de la branche qui contient
  une proposition retirée, une revenue et une automatique revenue ; elle sert la carte retirée « faite » (la limite
  attendue) ; **après la requête de remise ci-dessous**, elle la sert « expirée » comme avant ; la branche relit
  la base.
- **La limite à écrire** (avant la fusion, dans la PR et les fiches) : *revenir en arrière, c'est perdre les retours.*
  Procédure : **le poste arrêté** (sinon sa synchronisation retire de nouveau entre la requête et l'arrêt), remettre
  « en attente » les propositions retirées (une requête de deux lignes, écrite dans la PR), puis lancer la 0.8.2 ;
  la base redevient celle d'avant, la 0.8.2 les sert comme elle le faisait. Les propositions automatiques revenues
  restent des cartes en attente. Sans cette
  requête, le Journal du core pourrait lire « Validée dans <poste> » pour une carte retirée.
- *Porte :* faits (le code relu de la 0.8.2) ; la preuve est la tâche 12.

### i. Décider une proposition retirée

- *La question.* Valider, corriger ou refuser une carte déjà retirée (le core la tient encore « en attente » le temps
  d'une lecture, ou un écran ancien).
- *Fait.* Aujourd'hui le refus « Ce mail n'est plus en boîte de réception » porte sur une proposition « en attente » ;
  une correction par le catalogue accepte une proposition réglée. Avec un état neuf, la correction **déplacerait**
  un mail archivé : une régression des critères 3 et 4 de 3b-1.
- **Recommandation.** Une proposition « retirée » compte comme en attente pour les décisions. Après la relecture chez
  Google que toute décision fait déjà, la fonction du module remet en ordre : mail revenu, la proposition est « en
  attente » et la décision se fait ; sinon la décision est **refusée avec le texte d'aujourd'hui** (409 sur la carte,
  `{ ok: false, error }` à l'action), sans écriture chez Gmail et sans fait. Aucun texte, aucune route ne change.
- *Porte :* faits (les tests de 3b-1 le gardent) ; jugement (le texte conservé).

### j. La carte revenue : « Tout valider » et sa date

- *La question.* Une carte revenue (retirée puis revenue, ou née d'un rangement automatique défait) est-elle prise par
  « Tout valider », et quelle date porte-t-elle ?
- *Fait.* Une proposition est « en lot » dès que sa confiance atteint le seuil du lot, qui ne dépasse jamais le seuil
  du rangement automatique. Un rangement automatique a par construction une confiance au moins égale à ce seuil, et
  une règle vaut 100. **Une carte née d'un rangement défait serait donc toujours en lot** : « Tout valider » rangerait
  de nouveau le mail que CrOliX vient de remettre en boîte. *Fait.* Une carte porte la date de création de sa
  proposition ; le core écrit la ligne d'une carte jamais vue à cette date, et sa porte d'attention juge son âge.
- **Recommandation.** Une carte revenue par cette marche **n'est jamais en lot** : elle se valide une à une. Elle porte
  **la date de son retour**, pas celle du tri d'origine : sa ligne au Journal du core arrive au jour du retour, pas
  enfouie des jours plus tôt. Les deux se lisent sur la date du dernier mouvement (choix c). Le retour d'une décision
  défaite (3b-1) ne change pas : même carte, même date, en lot comme avant.
- *Porte :* faits (les seuils, la date de la carte) ; jugement (hors du lot, la date du retour).

## Ce que défaire emporte, après la marche

- Défaire un archivage, une corbeille, un spam à la main : remet les étiquettes, **remet la proposition en attente et le
  dit une fois** (ce que 3b-1 laissait). Le bouton « annuler » de l'ancien journal et `treatment.undo` donnent le même
  résultat.
- Défaire un rangement automatique, par l'une ou l'autre entrée : remet le mail en boîte, **la proposition devient une
  carte en attente**, signalée une fois.
- Le reste ne change pas : refuser si le mail a bougé, les cinq textes du contrat, un seul inverse vit.

## Critères de fin, et leur preuve

1. **Le retrait par le module seul, pour chaque cause.** Une table cause × chemin : archive, corbeille, spam à la main
   (écran, lot, catalogue de cause `crolix`) ; rangement sans personne (droit « seule », mode « immédiat », catalogue
   sans cause) ; changé chez Google ; supprimé chez Google. Chaque ligne exige : l'état, le code, **un** signal, aucun
   exemple, aucune règle. Le test du seul écrivain **mord** sur tout fichier qui écrit l'état, la raison ou la date
   hors du module (tâche 3).
2. **Aucune proposition en attente sans mail en boîte.** Un test balaie la base d'une démo après chaque scénario ; un
   autre rejoue une base d'avant (lignes anciennes, lignes sans mail) et exige zéro ligne en attente hors boîte.
3. **Le retour.** Défaire par chaque entrée ; remis en boîte chez Google ; un décidé ne revient pas ; **un signal** ;
   le faux classifieur ne compte aucun appel, dépense zéro.
4. **Défaire un automatique.** Règle et modèle ; une carte en attente ; aucun appel au modèle ; une proposition
   automatique dont le mail est déjà en boîte ne change pas.
5. **Le core écrit la raison.** Sept phrases ; un code inconnu, une carte 404 et un poste d'avant gardent le texte
   d'aujourd'hui. Un core d'avant lit un poste neuf (le schéma de `main` accepte la carte, la fixture le prouve) ; un
   core neuf lit un poste d'avant (carte sans champ : texte d'aujourd'hui). **Les cartes de la fixture sont produites
   par les routes du poste**, comparées octet pour octet à celles que le core lit.
6. **Les écrans ne changent pas.** Le code des écrans est identique à `main` (hors la copie des types) ; la conséquence
   du choix g est montrée et décrite dans la PR.
7. **Frontières figées, barrières vertes, banc à blanc.** Voir « La mesure ». Niveau critique : cas limites testés,
   preuve de bout en bout décrite dans la PR, **le retour arrière prouvé (tâche 12)**.

## Les tests existants dont l'attente change

**CrOliX exige d'être prévenu de chaque attente changée.** Liste fermée : tout autre test figé qui rougit est une
régression. Chacun porte, dans son nom, « change en 3b-2 : » et son motif. Les noms viennent des relevés ; le testeur
les confirme au commit de figement (tâche 2), et la liste ne grandit pas sans un mot à CrOliX. **Avant de figer, le
testeur cherche tout test qui compte les migrations ou leur rang** (le contradicteur en a trouvé deux, ligne 10).

**Liste confirmée le 15/12 par le commit de figement** (45 tests neufs, verts sur le code d'avant). Le testeur a
trouvé des tests de plus, tous pour un motif déjà dans la table : trois tests des lignes 2 et 5 dans d'autres
fichiers, deux tests de migration de plus (ligne 10), et les lignes 11 et 12, ajoutées. Le détail, test par test, est
dans l'issue privée du poste. Les lignes 3 et 6 sont confirmées telles quelles ; un test de cartes « expirées » de la
ligne 3 ne bouge finalement pas.

| # | Test (par ce qu'il fige) | Attente d'aujourd'hui | Attente demain | Motif |
|---|---|---|---|---|
| 1 | Mail archivé ou déplacé chez Google, vu par la synchronisation | La proposition reste en attente, non servie | « Retirée » (`moved`), carte « expirée » avec `withdrawn` | Critères 1, 2 |
| 2 | Archiver, corbeille, spam à la main d'un mail en attente (état et carte lue après) | Proposition « en attente » | « Retirée » (`archived`, `trashed`, `spam`) ; un signal, comme avant | Critère 1 |
| 3 | Cartes « expirées » servies, et la carte lue d'un mail hors boîte | La carte sans champ | Le même champ `withdrawn` en plus | Critère 5 |
| 4 | Défaire un rangement automatique | La proposition reste automatique, carte inconnue | « En attente », carte servie | Critère 4 |
| 5 | Rangement sans personne (mode « immédiat », droit « seule ») : proposition après le geste | « En attente » (3b-1 : « 3b-2 la retire ») | « Retirée » (`alone`) | Critère 1 |
| 6 | Défaire un archivage à la main : signal | Aucun signal | Un signal, une fois | Critère 3 |
| 7 | Le test du seul écrivain, ses listes de fichiers | Les listes de 3b-1 | Le fichier neuf du module, et l'écriture de la raison | Critère 1 |
| 8 | Le test des migrations (leur nombre, les colonnes) | Vingt-six, sans colonne de raison | Une de plus | Choix c |
| 9 | La copie des types des écrans (le contrôle de la copie) | Cinq états | Un de plus | Choix g |
| 10 | Quatre tests qui ramènent une base à une version d'avant (deux comptent depuis la fin de la liste, deux visent une version fixe) | Les colonnes d'aujourd'hui | Les deux colonnes neuves retirées à la main, un cran de plus pour les deux premiers | Choix c |
| 11 | Un mail archivé à la main puis validé ou corrigé par le catalogue : l'état après le refus | « En attente » | « Retirée » ; le refus, son texte et l'absence d'écriture chez Gmail ne bougent pas | Critère 1, choix i |
| 12 | Décider une proposition dont le mail est sorti chez Google sans que le poste le sache encore : l'état après le refus | « En attente », aucun signal | « Retirée » (`moved`), un signal ; le refus et son texte ne bougent pas | Choix i |

**Attendus qui ne bougent pas** (des gardes, nommées dans les tests de figement) :
- les refus de 3b-1 pour un mail hors boîte : mêmes textes, mêmes codes, aucune écriture chez Gmail (choix i) ;
- le défaire d'une décision (retour « en attente », un signal) et d'une ligne d'avant sans traitement ;
- une proposition « automatique » remise en place par le défaire d'une correction, sans signal ;
- la double panne jusqu'à la synchronisation ; le tri d'un mail déjà hors boîte ; les compteurs du jour et de
  « À valider » ; la forme des cartes, des réponses et des erreurs ;
- **le core** : les textes « Retirée par <agent>, sans décision. » pour une carte **sans champ**, la carte revenue
  (lun-anima#257), la fixture des faits de 3b-1 : **aucun attendu du core ne change**, seules des phrases s'ajoutent.

## Les tâches

Chaque tâche de code commence par ses tests. Le graphe se lit avant tout fichier. **Aucune tâche ne rend rouge un test
existant, sauf pour un changement de la liste ci-dessus.** Il n'existe pas d'agent propre à Lun'Acedia : un
développeur général (Sonnet), briefé par ce plan et les précisions privées (lun-acedia#176, lun-anima#175), prend le
code du poste ; `lun:dev-core` prend le core. `lun:reviewer` relit chaque tâche de code avant la suivante. **Une
seule suite complète à la fois, lancée par la session.**

| Tâche | Dépôt | Qui | Critère | Dépend de | Preuve |
|---|---|---|---|---|---|
| 1. Contrat et fiches | lun-docs | Claude (`lun:redacteur-plan`) | 5, 6 | | `npm run sync:check` vert |
| 2. Figer l'existant | poste | `lun:testeur` | 7 | | Commit de tests seul, vert sur `main` |
| 3. Seul écrivain étendu | poste | `lun:testeur` | 1 | 2 | Test vert, mord sur un écrivain ajouté |
| 4. Tests rouges | poste, core | `lun:testeur` | 1 à 5 | 3 | Tests rouges pour la bonne raison |
| 5. Le module et ses gestes | poste | développeur général | 1, 2 | 4 | Tests de la table verts |
| 6. La synchronisation | poste | développeur général | 1, 2 | 5 | Tests Google, verrou, balayage |
| 7. Le retour | poste | développeur général | 3 | 5 | Tests du retour, un signal |
| 8. L'automatique défait | poste | développeur général | 4 | 5 | Tests, zéro appel au modèle |
| 9. Le rattrapage | poste | développeur général | 2 | 6 | Test d'une base d'avant |
| 10. La fixture | poste, core | `lun:testeur` | 5 | 6, 7, 9 | Octet pour octet, empreinte |
| 11. La retouche du core | core | `lun:dev-core` | 5 | 1 ; 10 pour la fixture | Sept phrases, repli, retours |
| 12. Le retour arrière | poste | `lun:testeur` | 7 | 9, 10 | Script, limite écrite |
| 13. La démo dans Chrome | poste | `lun:dev-front` | 6 | 12 | Écrans identiques, puce décrite |
| 14. Le banc à blanc | core | `lun:testeur` | 7 | 13 | 0 $, scènes jouées |
| 15. Fiches, coches, PR | les trois | Claude, `lun:livreur` | tous | 14 | Trois PR en brouillon |

**Parallèle :** 1 avec 2 ; 11 (ses tests rouges, avec des cartes écrites à la main) peut partir **dès la tâche 1**,
en parallèle de 5 à 9, et ne se ferme qu'à la fixture (tâche 10) ; 7 avec 8 (mêmes écrivains, fichiers voisins : le
relecteur vérifie qu'ils ne se marchent pas dessus). Tout le reste est en série : un seul écrivain du module, une
seule fonction de mise en ordre.

- [x] **1. Le contrat et les fiches** (Claude, sans coût d'API). `standards/contrat-satellite.md` : un « ajout du
  15/12/2026, sans numéro de version », **dans le paragraphe existant** (le fichier tient 150 lignes), qui dit le champ
  `withdrawn` et ses sept codes sur une carte `expired`, un core d'avant qui l'ignore, un poste d'avant qui ne l'envoie
  pas, le retour en attente et son signal ; le champ dans la ligne de `Card`. Puis `npm run sync` et
  `npm run sync:check`. Les fiches de flux 03 et 04 (la carte retirée, la raison, le retour, le rattrapage) sont
  **écrites à la tâche 15**, une fois le comportement prouvé, comme en 3b-1. **Exclu :** une version ; un champ sur
  le fait ; l'état de carte neuf.
- [x] **2. Figer l'existant** (`lun:testeur`, poste), **sur `main`, sans toucher au code**, un commit seul :
  `test: pin what a proposal does when its mail leaves the inbox`. Figer, par chemin : archiver, corbeille, spam à la
  main (écran, lot, catalogue de cause `crolix`, carte de l'agent) ; rangement sans personne ; mail changé chez Google ;
  **mail supprimé chez Google (aucun test aujourd'hui)** ; défaire un archivage ; défaire un rangement automatique ;
  décider une proposition dont le mail a quitté la boîte (les textes de 3b-1) ; la double panne ; le tri d'un mail hors
  boîte. Pour chaque test dont l'attente change : « change en 3b-2 : » et son motif, dans son nom. **Exclu :**
  modifier un test existant.
- [x] **3. Le test du seul écrivain, étendu** (`lun:testeur`, poste). Liste exacte des fichiers qui écrivent l'état
  d'une proposition **et sa raison** ; il mord sur un chemin ajouté à côté ; **livré vert**, avec le module de 3b-1 pour
  seule exception. La tâche 5 y ajoute le fichier neuf (un changement de la liste ci-dessus).
  **Exclu :** lun-acedia#147.
- [x] **4. Les tests rouges** (`lun:testeur`, poste puis core). Les critères 1 à 5 en tests : la table cause × chemin ;
  le retour (défaire par chaque entrée, remis en boîte chez Google, un décidé ne revient pas, **un seul signal**) ; le
  rangement automatique défait ; la synchronisation qui évite un mail dont le verrou est tenu ; le balayage ; le
  rattrapage d'une base d'avant ; décider une proposition retirée (choix i) ; **un faux classifieur dont le nombre
  d'appels est zéro** ; la double panne suivie d'une synchronisation ; **un geste qui finit entre la lecture et
  l'écriture de la synchronisation** (aucun aller-retour) ; un geste sur un mail déjà sorti chez Google (`moved`) ;
  défaire un geste fait sur une proposition déjà retirée (elle reste retirée, avec sa raison) ; la carte revenue hors du
  lot et datée de son retour (choix j) ; **un événement par geste**, jamais deux. Côté core : les sept phrases, le
  repli, un code inconnu. **Rouges pour la bonne raison** (le comportement manque), pas pour une faute de test. **Exclu
  :** du code.
- [x] **5. Le module et ses gestes** (développeur général, poste). Un état « retirée », deux colonnes et une migration ;
  la fonction de mise en ordre (choix d), dans un fichier neuf du module ; **appelée dans la transaction de chaque fait
  réussi, après les effets de l'appelant** ; le code d'un geste (corbeille, spam, archive par une personne ; `alone`
  sinon) ; la carte lue d'une proposition retirée : `expired` et `withdrawn` ; les décisions qui comptent « retirée »
  comme en attente (choix i). La copie des types des écrans suit. **Exclu :** la synchronisation, le
  retour, un écran, une version.
- [x] **6. La synchronisation** (développeur général, poste). À la fin de chaque passe, avant son événement : le
  balayage (`deleted` sans mail, `moved` sinon) ; un mail dont le verrou est tenu, ou qu'un geste a touché depuis le
  début de la passe, est laissé à la passe suivante ; les identifiants retirés rejoignent son événement, sans doublon.
  **Exclu :** le retour, le rattrapage.
- [x] **7. Le retour** (développeur général, poste). La fonction de mise en ordre remet « en attente » une proposition
  retirée dont le mail est en boîte, par un geste (défaire, sortir de la corbeille) et par la synchronisation ; **un
  seul signal** (le défaire de l'ancien journal n'en émet pas un second) ; une proposition décidée ne revient pas ;
  aucun appel au modèle. **Exclu :** l'automatique.
- [x] **8. Le rangement automatique défait** (développeur général, poste). Une proposition « automatique » dont le mail
  **revient** en boîte (défaire par le module, ou étiquettes vues par la synchronisation) redevient « en attente »,
  signalée une fois, sans exemple, **hors du lot et datée de son retour** (choix j) ; une proposition automatique dont
  le mail est déjà en boîte ne bouge pas. Règle et modèle : le même chemin. **Exclu :** reproposer par le modèle ; un
  état supposé.
- [x] **9. Le rattrapage des lignes anciennes** (développeur général, poste). Première passe qui suit le déploiement :
  toute proposition en attente dont le mail n'est pas en boîte ou n'existe plus est retirée avec `before`, **sans
  signal**, puis la passe est notée comme faite ; une base d'avant, jouée en test, finit sans ligne en attente hors
  boîte. **Exclu :** la migration comme moyen ; un signal.
- [x] **10. La fixture** (`lun:testeur`, poste puis core). Le poste produit, **par ses routes**, les cartes retirées
  de chaque code (et la carte sans champ d'avant) ; copiées **octet pour octet** dans le core, avec l'empreinte codée
  en dur comme la fixture de 3b-1. Le core les lit avec son schéma de `main` (un core d'avant lit un poste neuf) puis
  avec son code neuf. **Exclu :** un JSON écrit à la main des deux côtés.
- [x] **11. La retouche du core** (`lun:dev-core`). Le champ `withdrawn` lu (une valeur mauvaise lui retire le champ,
  pas la carte) ; les sept phrases ; le repli sur le texte d'aujourd'hui pour un champ absent, un code inconnu, une
  carte 404 ; une carte revenue ouvre sa ligne neuve (déjà là) ; la ligne d'une carte automatique défaite arrive
  comme toute carte. **Exclu :** le corps du 404, la borne des relectures (lun-anima#175, étape 4), ce que Natsume
  relit d'une carte retirée, un nouvel état de carte, un écran du panneau.
- [x] **12. Le retour arrière** (`lun:testeur`, poste). Script hors dépôt, comme en 3b-1 : la 0.8.2 ouvre une base de la
  branche (une retirée, une revenue, une automatique revenue), sert la retirée « faite » (limite attendue), la sert «
  expirée » après la requête de remise, jouée poste arrêté ; la branche relit la base. La limite et la requête sont
  **écrites dans la PR et dans les fiches** avant la fusion. **Exclu :** une migration descendante.
- [x] **13. La démo dans Chrome** (`lun:dev-front`, poste). En bureau, écrans **identiques** à `main` (pas de passage
  à 390 px : le code des écrans ne change pas, comme en 3b-1) : archiver, corbeille, spam d'un mail en attente
  (carte retirée, signal, liste « À valider ») ; défaire ; un mail remis en boîte par la synchronisation de la démo ;
  **la puce qui disparaît d'un mail archivé listé** (conséquence du choix g) ; « Tout valider » qui laisse une carte
  revenue (choix j). La raison au Journal du core est prouvée par la fixture et les tests du core, pas rejouée ici.
- [x] **14. Le banc à blanc** (`lun:testeur`, core). Le jeu à blanc de 3b-1 contre la branche du poste, 0 $. Voir « La
  mesure ».
- [x] **15. Les écrits et la livraison** (Claude, puis `lun:livreur`). Les fiches de flux 03 et 04 ; la coche dans « la
  suite » et la section « Ce que l'exécution a montré » de ce plan ; les constats à poster sur les issues privées.
  **Trois PR en brouillon** (lun-docs, le poste, le core). **Pas de version, pas de déploiement.**

## Ce que l'exécution a montré

Exécuté le 15/12, les quinze tâches faites. Suites complètes vertes sur les branches : le poste, 126 fichiers et
2 172 tests ; le core, 300 fichiers et 5 298 tests. Dépense : 0 $.

- **Critère 1.** Une seule fonction du module met en ordre la proposition d'un mail : une transition au plus, un
  signal. Elle est appelée dans l'écriture de chaque fait, à la fin de chaque passe de la synchronisation, et par la
  décision après sa relecture chez Google. Le test du seul écrivain la liste, et ne laisse aucun autre fichier
  écrire l'état « retirée », sa raison ou sa date.
- **Critère 2.** Vrai après une passe : un balayage des seules propositions, en fin de passe. Un mail sorti pendant
  son classement reçoit une proposition en attente que la passe suivante retire (limite écrite, tenue par un test).
- **Critère 3.** Le retour par un geste (défaire, sortie de la corbeille) et le retour vu par la synchronisation
  passent par la même fonction ; aucun appel de modèle, compté dans les tests par un faux classifieur.
- **Critère 4.** Défaire un rangement automatique, d'une règle ou du modèle, donne une carte en attente, hors de
  « Tout valider », datée de son retour.
- **Critère 5.** Dix cartes servies par les routes du poste sont copiées octet pour octet dans le core (même
  empreinte des deux côtés). Le core écrit les sept phrases, et le texte d'avant pour une carte sans champ ; le
  schéma de cartes de `main` accepte chacune des dix.
- **Critère 6.** Seule la copie générée des types des écrans a changé. Dans Chrome, en bureau : archiver un mail en
  attente le sort de « À valider » et sa puce disparaît dans « Archives » ; défaire le fait revenir ; « Tout
  valider » prend la carte à 88 % et laisse la carte revenue à 100 %.
- **Critère 7.** Les tests de figement et les tests rouges ont précédé le code ; le banc à blanc est monté et joué
  contre la branche du poste, 0 $.

**Ce que l'exécution a changé ou précisé.**

- **Un geste ne relit pas Google avant d'agir.** La raison est celle du geste tant que la copie du poste croit le
  mail en boîte ; « changé chez Google » ne vaut que pour un mail que le poste sait déjà sorti. Une relecture avant
  chaque geste a été écrite puis retirée : un appel de plus à chaque archivage, pour un cas rare.
- **La règle de la synchronisation** compare « à partir du début de la passe », début compris.
- **Par la carte du panneau**, décider une proposition retirée garde le refus d'aujourd'hui (« Cette carte n'est plus
  en attente ») : la carte lit la copie du poste avant de relire Google.
- **Retirée, puis un autre geste :** la première raison reste.
- **Le retour arrière**, joué par un script contre la 0.8.2 : elle ouvre la base de la branche sans erreur, lit une
  proposition retirée « faite », puis « expirée » après la requête de remise, jouée poste arrêté ; la branche relit la
  base. **Limite trouvée :** revenue en 0.8.2, une carte revenue est de nouveau prise par « Tout valider ». La
  requête et les limites sont dans la PR du poste et dans la fiche S4.24.
- **Tests dont l'attente a changé, hors de la liste ci-dessus** (mêmes motifs) : le test de la démo, dont la vue
  « À valider » gagne le rangement de règle que la démo défait (critère 4).

**Non rejoué.** Rien sur l'instance. Dans Chrome : la corbeille, le spam et le retour vu par la synchronisation
(tests de routes seulement). Les relectures ont laissé trois remarques mineures, non corrigées, dites dans la PR du
poste.

## L'ordre de fusion et de déploiement

- **Fusion :** les trois PR sont indépendantes pour leurs barrières (la fixture est copiée dans le core). Ordre
  conseillé : le core, le poste, puis lun-docs (le contrat décrit ce qui est servi). Rien n'est empilé.
- **Déploiement, le jour où CrOliX le demande : le core d'abord, puis le poste.** *Raison (fait) :* le core écrit une
  étape du Journal **une seule fois**, quand il lit la carte absente. Un poste neuf devant un core d'avant ferait écrire
  « sans décision » pour chaque retrait de l'intervalle, et ce texte ne se réécrit pas. Un core neuf devant un poste
  d'avant ne change rien (le repli est le texte d'aujourd'hui). Les deux ordres sont sans casse (critère 5) ; un seul
  perd des mots.
- **Le rattrapage** (tâche 9) se joue à la première passe du poste neuf : il ne dit rien au core, qui a déjà tout lu
  « retiré ».

## La règle d'arrêt

La marche s'arrête, et revient vers CrOliX, si :
- un critère 1, 2, 3, 4 ou 5 manque, ou le retour arrière (tâche 12) n'est pas prouvé ;
- un test de la liste « ne bouge pas » rougit (en particulier un refus de 3b-1) ;
- le retrait ne peut s'écrire dans la transaction du fait sans changer ce que le fait dit, ou si un aller-retour
  (retirée, revenue, retirée) ne peut être évité sans un verrou de plus ;
- le code d'un écran doit changer (le critère 6 serait faux) ;
- une proposition « automatique » reviendrait en lot au déploiement (elle ne doit revenir que sur un retour vu) ;
- la retouche du core demande autre chose qu'un champ lu et des phrases (« le core change le moins possible ») ;
- un appel au modèle apparaît dans un test.

## La mesure

Le banc de chaîne ne touche **aucune proposition** : ses scènes sont une question sur un mail et un déjeuner à
l'agenda ; la démo joue un tri scripté. Cette marche ne change ni consigne ni donnée lue par le modèle. **Le seuil
« aucun rangement non dit » ne peut pas bouger.** Comme en 3b-1, **un jeu à blanc** : les scènes de chaîne jouées contre
la branche du poste montée par le core, sans appel de modèle, avec le résultat de la 0.8.2 et de la version en service.
C'est ce que le critère 7 demande (« le banc à blanc ») ; le retrait et le retour sont prouvés par les tests des
tâches 4 à 10 et par la démo.

## La dépense

**Toute la marche : 0 $.** Texte, tests, script de retour arrière, démo, jeu à blanc : aucun modèle ; chaque test de
retour le prouve avec un faux classifieur. *Autre option, si CrOliX veut la série réelle du banc :* la même que pour
3b-1 (90 passages, 0,45 $ estimés, 0,60 $ au plus), qui ne prouverait rien de plus ici. Aucune dépense avant l'accord.

## Hors de cette marche

- Ce que Natsume relit d'une carte retirée, le corps du 404 et la borne des relectures (étape 4, lun-anima#175).
- Une expiration par le temps ; un fait « retirée » ; une seconde proposition en base ; un nouvel identifiant de carte.
- Une alerte de puce périmée, ou tout changement d'un écran ; un texte de la synchronisation à l'écran.
- Un nouvel état de carte au contrat ; une version du contrat ; un déploiement.
- Les restes de 3b-1 qui ne servent pas un critère : le fait de cause `natsume` invisible au Journal du core, l'en-tête
  sur les actions (lun-acedia#149), le cycle d'imports de l'ancien journal.
- Retrier un mail par le modèle ; un apprentissage tiré d'un retrait ou d'un retour (SaneBox, écarté).

## Issues

Relues le 15/12 : **lun-docs#309** reste ouverte jusqu'à la fin de la marche ; **lun-acedia#176** avancée (reste :
« retenir » exposé, restes de 3b-1) ; **lun-anima#175** avancée par le point (a), restent (b), (c), (d) à l'étape 4.
Non touchées : lun-anima#217 et #251 (étape 4), lun-acedia#173, lun-acedia#149, lun-acedia#147.

## Les objections du contradicteur

Contestation du 15/12 (`lun:plan-challenger`), verdict « à amender » : douze objections, relues dans le code par la
session. Onze intégrées, une retenue en partie.

1. **La liste des tests était incomplète** (bloquante) : deux tests ramènent une base en arrière en comptant depuis
   la fin de la liste des migrations. *Intégré :* ligne 10 de la liste, et une recherche avant de figer.
2. **Une carte née d'un rangement défait est toujours en lot** (bloquante), pas « peut-être » : « Tout valider »
   annulerait le geste. *Intégré :* choix j, hors du lot.
3. **Plusieurs signaux et deux écrivains pour un mouvement** : le rangement à la main signale déjà la sortie, et
   l'effacement de la raison ne vivait que chez un appelant. *Intégré :* un seul émetteur (choix d), l'effacement
   dans l'écriture de l'état (choix c), un test du défaire sur une proposition déjà retirée.
4. **Un aller-retour par la synchronisation** : un geste fini entre sa lecture et son écriture la ferait revenir puis
   repartir. *Intégré :* la règle « touché depuis le début de la passe », son repli, son test (choix d).
5. **Une cause fausse** : un geste sur un mail déjà sorti chez Google aurait dit `alone`. *Intégré :* le code du
   geste seulement s'il a lui-même sorti le mail (choix d).
6. **Les lignes de l'ancien journal sans traitement** ne passent par aucun des trois appelants. *Retenu en partie :*
   écrit comme une limite à valider (choix e), sans quatrième appelant.
7. **Une proposition retirée depuis longtemps revient périmée**, et une carte jamais vue arrive au Journal à sa date
   d'origine. *Intégré :* la date du retour (choix j) ; la boîte supprimée écrite comme limite déjà existante.
8. **Le critère 2 est faux pendant un tri en cours.** *Intégré :* la fenêtre d'une passe est écrite, le test en
   déclenche une (choix d).
9. **La requête du retour arrière doit se jouer poste arrêté.** *Intégré* (choix h, tâche 12).
10. **Ce qui se simplifie.** *Intégré :* la synchronisation ne fait plus qu'un balayage et la détection du retour
    d'une automatique ; la démo ne relie plus le core. *Non retenu :* retirer le code `before`, que la décision 5 du
    cadre nomme.
11. **Le rattrapage :** la marque dans la transaction du balayage, et un seul sens de « en boîte ». *Intégré.*
12. **Le core et le contrat tiennent** : un core d'avant lit un poste neuf, l'ordre « le core d'abord » est juste.

## Ce qui reste hypothèse

**Code lu (fait).** Le poste ne règle une proposition qu'à la décision ; archiver, corbeille et spam la laissent en
attente ; la synchronisation ne touche aucune proposition ; un mail supprimé laisse une proposition sans mail ; le
refus hors boîte porte sur l'état « en attente » ; la fonction d'enregistrement écrit les effets de l'appelant dans la
transaction du fait ; le verrou d'un mail se consulte ; le core écrit « Retirée par <agent>, sans décision. » pour toute
carte lue `expired` ou 404, refuse un état inconnu, ignore un champ en plus, ouvre une ligne neuve pour une carte
revenue ; la 0.8.2 lit un état inconnu « fait » et ouvre une base plus neuve ; les écrans ne comparent qu'à « en
attente » et « automatique ».

**Source.** Le cadre du 15/12 (sept décisions, sept critères) ; la règle du contrat ; la précédente 3b-1.

**Jugement.** Les sept phrases (a) ; pas de fait, pas de date sur la carte retirée (b) ; pas d'état d'avant, la
raison effacée au retour (c) ; la règle « touché depuis le début de la passe » (d) ; le retour automatique limité au
retour vu, la limite des lignes d'avant le 06/12 (e) ; la marque du rattrapage (f) ; l'acceptation de la puce (g) ;
le texte conservé (i) ; la carte revenue hors du lot et datée de son retour (j) ; le jeu à blanc.

**Non vérifié.**
- Le nombre de propositions « en attente » hors boîte sur l'instance réelle (aucune base lue) : la taille du
  rattrapage ; et s'il existe des propositions « automatiques » dont le mail est en boîte aujourd'hui.
- Ce que la porte d'attention du core fait d'une carte née d'un rangement défait, datée de son retour (choix j) :
  elle la juge neuve ; si elle notifie ou non n'est pas relu.
- Que chaque rangement automatique de l'instance porte un traitement (aucune base lue) : la limite du choix e.
- Les noms et lignes des tests de la liste « attentes qui changent » : relevés, non relus.
- Un succès partiel de la remise des étiquettes, et le comportement exact d'une synchronisation qui lit un mail déjà
  mis à jour par une lecture : relevé, non rejoué.
- La conséquence du choix g sur un geste de rangement d'un mail archivé listé : lue, non rejouée.
- Si le signal du geste sans changement d'étiquette (un archivage d'un mail déjà hors boîte) devient mort et peut
  disparaître : à regarder à la tâche 5.
