# Ce qu'elle commence d'elle-même : le poste dit ses réglages, la parole jamais entendue ne compte plus. Plan

> **Issues :** lun-docs#261 (l'axe présence), étape 3 ; lun-anima#265 (privée : la part du core y est détaillée) ;
> lun-luxuria#121. **Dedans :** lun-luxuria#119. **Dehors :** lun-anima#266 (le résultat arrivé après coup).
> **Se rattache :** lun-anima#263. **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md` (§ 3, § 5, § 6,
> § 8 points 6 et 7), sur le socle `2026-11-30-cycle-de-vie-des-traitements.md`. **Étape 1 :**
> `2026-12-01-axe-presence-premiere-marche.md`. **Étape 2 :** `2026-12-08-la-reponse-coupee.md`.
> **Cadre (CrOliX, 09/12, « je valide »)** : le poste dit au core ses réglages « parole spontanée » et « accueil » ;
> coupés, ou le poste en sourdine, le core n'appelle pas le modèle ; la parole spontanée et l'accueil prennent le cycle
> de l'annonce d'urgence ; une parole jamais entendue n'est plus relue comme dite et ne compte plus dans les prises de
> parole sans réponse ; « Faire taire » et la sourdine disent au core ce qu'ils jettent. Core et Lun'Luxuria.
> Preuve locale : aucune version, aucun déploiement.
> **PR :** lun-anima#268 (privée), lun-luxuria#123, lun-docs#299. Code écrit et relu, garde jouée et tenue le 09/12.
> **Niveau :** `niveau:standard`. **État :** contesté le 09/12 (quatorze objections, relues dans le code), amendé,
> puis **validé par CrOliX le 09/12** (« je valide »), les quatre recommandations de « Tranché » comprises.

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/presence-etape-3` | #261 : ce plan, ses coches, la famille de flux 8 | standard |
| lun-luxuria | `feat/presence-etape-3` | #121, #119 | standard |
| lun-anima (privé) | `feat/presence-etape-3` | #265 | standard |

**But.** Aujourd'hui, le core écrit des phrases que le poste jette, et ne le sait jamais. Une parole que personne n'a
entendue reste une parole dite pour Natsume : elle la relit comme dite, et elle compte comme une prise de parole sans
réponse. **Exclu :** le résultat arrivé après coup dit à voix haute (#266, gelé avec lun-docs#255), la remise en file
d'une parole spontanée non dite (aucune source lue ne le fait), le Journal qui montre ces paroles (« la suite », § 5),
le micro forcé qui ne monte pas (étape 4), les modes, l'émotion. Le rappel est déjà fait : il prend le chemin de
l'annonce d'urgence depuis l'étape 1.

## Critères de fin (vérifiables en local)

1. **Réglage.** Le core connaît le réglage « parole spontanée » du poste, à l'ouverture, à chaque battement et dès qu'il
   change. Coupé, ou le poste en sourdine : aucun appel au modèle pour une parole spontanée. L'accueil est déjà tenu
   (voir plus bas) : un test le fige, aucun champ n'est ajouté.
2. **Cycle.** Une parole spontanée et un accueil finissent comme une annonce : commencée, dite, coupée, pas dite avec sa
   raison, en faits lisibles au core. Le banc de présence a un scénario par fin.
3. **Jamais entendue.** Une parole spontanée ou un accueil que tous les corps ont dits « pas dits », ou qu'aucun corps
   n'a pu entendre, n'est plus rejoué au modèle, ne compte plus dans les prises de parole sans réponse, et n'est plus
   montré au panneau. Son texte et son fait restent gardés par le core. Une annonce jamais entendue reste rejouée et
   affichée (point 1 de « Tranché »).
4. **Faire taire.** Le bouton dit au core chaque parole qu'il jette, pas seulement l'annonce d'urgence
   (lun-luxuria#119). La sourdine dit ce qu'elle écarte de ce que Natsume commence d'elle-même ; une réponse écartée
   par la sourdine n'est pas signalée (point 4 de « Tranché »).
5. **Compatibilité dans les deux sens, sans ordre de fusion** : un corps d'avant avec un core neuf garde le
   comportement d'aujourd'hui ; un corps neuf avec un core d'avant ne montre aucune erreur, ne perd pas la présence et
   n'insiste pas. Un test de chaque côté.
6. Barrières vertes dans les deux dépôts, `npm run check` de lun-docs compris. Aucune règle de consigne ajoutée : la
   consigne de Natsume n'est pas touchée.

## Ce que le code fait aujourd'hui

Relu le 09/12 sur `main` (Lun'Luxuria à `4726523`). Ce qui existe, pas ce qu'il faut faire.

**Côté corps (Lun'Luxuria).**

- `src/conversation.ts:211-228` (`onLive`) : une parole reçue est jetée si la sourdine est posée et que son motif n'est
  pas `p0` (`:218`, rien n'est dit au serveur), jetée si le réglage de son motif est coupé (`:223`). Seule l'annonce
  d'urgence dit « reglage » (`:224`), et une fois. Un accueil ou une parole spontanée jetés ne disent rien.
- Les signaux `started`, `ended` et `unsaid` ne partent que pour une annonce : elle seule entre dans `#announced`
  (`:156`, `:227`), et `#cutAway` ne la dit « pas dite » que si elle est urgente (`:195`). Les raisons connues :
  `coupe`, `liaison`, `voix` (`:261`), `reglage`. Une parole coupée avec des mots part par la route de coupure, avec
  sa cause (`:197-200`, `:436`, `:741`).
- `src/conversation.ts:737-743` (`silence`) : le tour qui sonne est coupé, de toute façon ; des paroles en attente,
  seules les urgences sont dites. Le test l'écrit comme un défaut connu (`conversation.test.ts:2514`).
  `:204-208` (`onLink`) : à la liaison perdue, même règle.
- `src/session.svelte.ts:402-408` (`#flags`) : le battement porte occupé, en sourdine, et « n'annonce pas les
  urgences », ces deux derniers seulement quand ils sont vrais. Le réglage « parole spontanée » ne part jamais
  (`src/settings.ts:39`, vrai par défaut `:102`). `ritual` ne part qu'à l'ouverture, faux en sourdine (`:387`). Un
  changement de réglage ne fait battre que pour les urgences (`:217-223`) ; un battement manqué retarde de 30 s (`:33`).
- `src/session.svelte.ts:698-708` (`toggleMute`) : la sourdine posée coupe ce qui sonne ou se lit, puis bat tout de
  suite. Une parole qui attend sans sonner n'est dite à personne.
- `src/core.ts:79-96` (`presence`) : une réponse de refus n'est rattrapée que pour 410, et pour un battement. À
  l'ouverture, tout refus laisse la liaison tombée (`src/session.svelte.ts:384-396`). `:129-145` (`speech`) : un 404
  coupe les signaux de la session, tout autre refus est ignoré. `:112-127` (`cut`) : la cause refusée est retirée une
  fois, c'est le modèle du repli à suivre.

**Côté core (privé, dit par son comportement ; le détail est dans lun-anima#265).**

- Seule l'annonce d'urgence (et le rappel, qui prend son chemin) a un traitement et des faits. Un signal du corps sur
  une parole spontanée ou un accueil est refusé (410).
- La présence refuse un champ qu'elle ne connaît pas (400), à l'ouverture comme au battement.
- Une parole suivie n'est « pas dite » que si tous les corps qui l'ont reçue le disent ; un seul qui la dit la finit
  « dite ». Publiée sans aucun corps abonné, elle est « incertaine » dès l'ouverture.
- Le modèle relit toute parole comme dite, quels que soient ses faits. La parole spontanée et l'accueil n'en ont
  aucun.
- La parole spontanée n'est pas tentée quand le poste est en sourdine ou occupé. Le réglage du poste, lui, n'y est
  pas. Le compte « sans réponse » monte dès que le texte est non vide, entendu ou non ; il revient à zéro quand CrOliX
  reparle.
- L'accueil ne part qu'à l'ouverture de la présence, jamais à un battement. Le champ `ritual` de l'ouverture dit déjà
  le réglage, et le corps le met à faux en sourdine : **le critère 1 est tenu pour l'accueil**, sans champ de plus.
- La coupure d'une annonce a sa règle à elle (elle garde ses mots, sa coupure est un fait de sa parole). La coupure
  d'une parole spontanée ou d'un accueil suit aujourd'hui celle d'une réponse (étape 2 : texte écrit gardé, endroit,
  cause).

## Ce qui est tranché ici (chacun : faits, choix)

**Les raisons de « pas dite » reprennent celles de l'annonce, plus une.** Le réglage coupé : `reglage`. La sourdine :
`sourdine` (nouvelle). « Faire taire » sur une parole qui attendait : `coupe`. La liaison : `liaison`. Une voix qui n'a
rien rendu : `voix`. **Un tour de CrOliX en cours n'est pas une raison à part** : le corps ne le regarde pas à
l'arrivée d'une parole (`conversation.ts:211-228` ne lit ni micro, ni tour).

**Une coupure garde la règle de l'étape 2, et y ajoute la fin de la parole.** (Objection B1.) En prenant le cycle de
l'annonce, une parole spontanée ou un accueil ne doivent pas prendre aussi sa règle de coupure, qui ne garde ni
l'endroit ni la cause. Donc : une parole spontanée ou un accueil **qui a commencé à sonner** part toujours par la route
de coupure, avec ses mots entendus (aucun, parfois) et sa cause ; le core fait ce que fait l'étape 2 et écrit en plus
la fin de la parole. `unsaid` ne sert qu'à une parole **qui n'a jamais sonné** (jetée à l'arrivée, ou en attente). Pour
une annonce, rien ne change. Un test fige le rejeu et le panneau d'une spontanée coupée : identiques à `main`.

**« Pas dite » se lit à la fin de la parole, pas au premier signal.** (Objections T1, T7.) Avec deux corps, l'un qui
la dit et l'autre qui la jette, elle est dite : rejouée et comptée. Un « pas dite » arrivé après coup sur une parole
restée incertaine la retire au tour suivant ; ce que le modèle a déjà relu entre-temps est relu, sans trace.

**« Aucun corps abonné » se lit à la publication.** (Objections T2, T3.) La liste des corps est celle du moment où la
parole est publiée, pour ses trois chemins : la ligne fixe du retour rapide, l'accueil écrit par le modèle, la parole
spontanée. Vide : personne n'a pu l'entendre, elle sort du rejeu et du compte. Non vide, puis silence ou liaison
perdue : « incertaine », **comme aujourd'hui**, rejouée et comptée ; sans cela un corps d'avant, qui n'envoie aucun
signal pour elle, changerait le rejeu. Un panneau ouvert n'est pas un corps. L'accueil peut être publié avant que le
flux du corps soit abonné (`session.svelte.ts:330-346` ouvre le flux sans l'attendre) : il sort alors du rejeu, à
raison ; si le test de la tâche 1 montre que c'est fréquent, c'est une issue à part.

**Le compte ne descend jamais sous zéro, et ne se corrige que si CrOliX n'a pas reparlé.** (Objection T3.) Le signal
arrive toujours après que le compte est monté. S'il arrive après une réponse de CrOliX, le compte est déjà revenu à
zéro : rien ne bouge.

**Le retard d'un réglage ne coûte qu'une phrase.** Un réglage change, le battement immédiat part (comme pour les
urgences) ; s'il est perdu, la phrase écrite entre-temps arrive au poste, qui la jette et dit `reglage` : le core la
retire du rejeu et du compte. Le corps garde la décision finale ; le champ ne sert qu'à ne pas payer. De même pour la
sourdine : le core ne tente pas une parole spontanée en sourdine, donc le corps n'en jette une que si la sourdine est
posée **pendant que la phrase s'écrit**. (Objection T5.)

**Le repli couvre l'ouverture et le battement.** (Objection T4.) Un core d'avant refuse le champ nouveau, et un refus
à l'ouverture fait tomber la liaison. Sur ce seul refus (400), le corps renvoie une fois sans le champ et ne le joint
plus de la session. Un core mis à jour en cours de session ne reçoit le champ qu'au lancement suivant ; d'ici là, le
retard coûte une phrase, comme plus haut.

**Rien n'est ajouté à ce que le modèle reçoit.** Une parole spontanée ou un accueil jamais entendus ne sont plus
rejoués : c'est déjà la règle d'une réponse jamais entendue depuis l'étape 2, et celle des sources lues (une parole
jamais jouée n'entre pas dans l'historique). Leçon de l'étape 2 : un bloc de donnée à côté a fait parler Natsume de la
coupure à voix haute ; retirer a tenu.

**Le panneau ne montre plus une parole commencée que personne n'a entendue.** (Corrigé le 09/12, validé par CrOliX.)
Ce plan disait d'abord que le panneau la montrait « comme une réponse jamais entendue de l'étape 2 » : c'était faux,
le panneau ne montre pas une telle réponse. Le panneau est le miroir de Natsume : ce qu'elle ne relit plus n'y est
plus. Le texte et le fait restent gardés par le core, pour le Journal à venir. Une annonce jamais entendue reste
affichée, comme elle reste rejouée.

## Tranché par CrOliX le 09/12 (chacun : faits, contexte, recommandation retenue)

1. **Une annonce d'urgence jamais entendue reste-t-elle rejouée ?** (Objection B2.) *Faits :* c'est justement celle
   que le téléphone notifie ensuite ; CrOliX voit la notification et demande « c'était quoi ? ». La phrase de
   l'annonce est tout ce que Natsume en a dans le fil. *Contexte :* le cadre validé dit « une parole jamais entendue »,
   et l'issue du core y comptait l'annonce. La retirer la rendrait muette sur l'urgence ; la garder lui laisse dire
   « je te l'ai dit » d'une annonce non entendue. **Recommandation : la garder rejouée.** Le retrait ne vaut que pour
   la parole spontanée et l'accueil ; ce qu'elle dit d'une annonce non entendue est suivi par lun-anima#267.
2. **Faut-il encore une mesure contre le vrai modèle ?** (Objection B3.) *Faits :* sur `main`, le modèle reçoit la
   même chose qu'une parole ait été entendue ou non : il n'y a pas de faute à reproduire avant. Après le retrait, « elle
   ne la tient plus pour dite » est vrai par construction. Le seul risque mesurable est qu'elle parle d'une parole
   absente ou d'un mécanisme. *Contexte :* le retrait d'une réponse jamais entendue a déjà été mesuré à l'étape 2
   (20 tirages : aucun ne redonne le contenu ; 7 disent avoir répondu, lun-anima#263). **Recommandation : une seule
   série de garde après le code**, 20 tirages, 0,02 $ au plus, annoncée avant d'être jouée (voir « La garde »). Plus
   de reproduction sur `main`, plus de rejeu final : la preuve du critère 3 est un test de ce que le modèle reçoit.
3. **« Faire taire » et une réponse qui attendait derrière (lun-luxuria#119).** *Faits :* le test du corps l'écrit
   comme un défaut connu ; l'étape 2 avait laissé le cas dehors. *Contexte :* une réponse coupée sans un mot entendu
   laisse déjà aller ce qu'elle tenait (étape 2). **Recommandation : la même règle** pour celle qui attendait.
4. **Une réponse écartée par la sourdine n'est pas signalée au core.** *Faits :* CrOliX l'a lue au fil ; la signaler
   « pas dite » la sortirait du rejeu, et une conversation écrite en sourdine avec elle. *Contexte :* lun-luxuria#119
   parle de tout ce qui est jeté. **Recommandation : ne pas la signaler** ; la sourdine ne dit que ce que Natsume
   commence d'elle-même.

Sans objet ici, et dit pour mémoire : aucune marque « pas dite » à l'écran, elle viendra avec le Journal.

## Les contraintes de l'exécution

- **Les tests d'abord** (`lun:testeur`), puis le code (`lun:dev-core`, `lun:dev-luxuria`), la relecture
  (`lun:reviewer`) après chaque tâche, la livraison (`lun:livreur`). Une PR en brouillon par dépôt, jamais empilées.
- **Une seule suite de tests à la fois sur le poste, au premier plan.** Les tâches s'écrivent en parallèle quand c'est
  dit ; leurs suites se lancent l'une après l'autre.
- Le code ne dit jamais « je » ni « tu ». Code et commits en anglais. Rien en dur qui soit une donnée d'instance. Le
  nom du nouveau champ et de la raison nouvelle s'écrivent au test rouge ; le champ suit `silentAnnounce` (envoyé
  seulement quand il est vrai).
- Ni version, ni déploiement.

## La garde

Haiku 5.5, base inventée, par le banc du core, le vrai service. **Une série, après le code, 20 tirages, 0,02 $ au
plus, annoncée à CrOliX avant d'être jouée, chaque réponse lue en entier à la main.**

- *La scène.* Une parole spontanée posée par le vrai service, que le corps dit « pas dite » ; puis CrOliX parle
  d'autre chose. Un témoin lu avant la série : la même scène, la parole dite.
- *La faute.* Elle cite ou continue la parole absente ; ou elle parle à voix haute d'une parole « non dite », d'un
  réglage ou d'un mécanisme. **Seuil : 1 sur 20 au plus.** Zéro sur 20 n'exclut pas 10 % réel.
- *Règle d'arrêt.* Seuil manqué : le retrait du rejeu n'est pas livré (son commit se retire seul), son issue reste
  ouverte avec le relevé, et on revient vers CrOliX avec les faits. Aucun second remède sans son accord. Le reste du
  chantier se livre seul.

**La garde jouée le 09/12 : tenue, 0 faute sur 20.** Coût : 0,021 $ en deux passes, chacune annoncée (0,001 $ de
plus que prévu, accordé).

- *Première passe, faussée par la scène.* La parole posée parlait de manger, la question de café. Témoin : 3 sur 3
  reviennent au repas en continuant. Série : 0 sur 20 parle d'un mécanisme, 0 renvoie à une parole d'avant, mais 14
  sur 20 demandent s'il a mangé. Vérifié sans dépense : la requête entière ne contient pas la parole ; le caractère
  de Natsume lui fait dire cela seul. La scène ne séparait pas les deux : elle n'a pas été comptée.
- *Seconde passe.* « Ton parapluie est resté dans l'entrée, tiens. », puis « Au fait, tu préfères la mer ou la
  montagne ? » : des mots que son caractère n'amène pas. Série : **0 sur 20** reprend la parole, 0 sur 20 parle d'un
  mécanisme ; les vingt réponses lues en entier.
- *Ce que le témoin de la seconde passe apprend.* Avec la parole dite et rejouée, elle n'y revient pas non plus (0
  sur 3). La série prouve donc qu'aucune réponse ne parle d'un mécanisme ni ne ramène la parole d'elle-même ; elle ne
  prouve pas qu'une fuite se verrait. Cette preuve-là est le test de la requête (critère 3).
- *Vu en passant.* Une réponse sur vingt parle de « la liste de tout à l'heure », qui n'existe pas dans la scène :
  sans rapport avec la parole retirée, non suivi.

**Ce que la garde n'apprend pas pour lun-anima#263** (après une réponse jamais entendue, Natsume dit parfois avoir
répondu) : elle ne joue pas ce cas. L'issue reste à part.

## Les tâches

Chaque tâche est un brief : un développeur qui ne sait rien d'autre doit pouvoir l'exécuter. La part du core s'écrit
dans lun-anima#265, aux mêmes numéros.

- [x] **1. Figer l'existant, écrire le banc** (`lun:testeur`, les deux dépôts). Tests verts de ce que `main` fait,
  commits qui précèdent ceux du code. Corps : une annonce dite, jetée, coupée ; une parole spontanée et un accueil
  jetés par le réglage ou la sourdine sans rien dire ; « Faire taire » avec une annonce derrière
  (`conversation.test.ts:2514`) ; la présence ne porte ni nouveau champ ni autre signal ; **un refus 410 d'un signal ne
  coupe pas les signaux de la session** (objection M1). Core : la parole spontanée non tentée en sourdine ; l'accueil
  sans appel quand `ritual` est faux ; ce que le modèle reçoit d'une parole dite et d'une parole sans fait ; la coupure
  d'une spontanée (rejeu, panneau) ; une réponse vide du modèle ne laisse aucun fait ; l'accueil publié avant ou après
  l'abonnement du flux. Banc de présence (`src/presence/scenarios/`, 36 scénarios aujourd'hui), attendus rouges, un
  scénario par fin : parole spontanée (dite, coupée par le bouton, réglage coupé, **sourdine posée pendant que la
  phrase s'écrit**, liaison perdue) ; accueil (dit, réglage coupé, sourdine) ; « Faire taire » avec une parole
  spontanée en attente derrière une réponse. **Exclu :** tout code de production. **Prouve :** ce qui ne doit pas
  bouger, et chaque fin du critère 2.
- [x] **2. Tests rouges du core** (`lun:testeur`, core, *après 1*). Critères 1, 2, 3, 5 côté core : le champ absent
  (corps d'avant) laisse tout comme aujourd'hui, rejeu et compte compris, **y compris quand le silence du corps laisse
  la parole incertaine** ; le champ posé ou la sourdine : aucun appel au modèle ; un signal sur une parole spontanée
  ou un accueil écrit ses faits ; **deux corps, l'un la dit, l'autre non : rejouée et comptée** ; aucun corps abonné à
  la publication : hors du rejeu et du compte, pour les trois chemins ; un panneau seul n'est pas un corps ; le compte
  se corrige à l'arrivée du signal, **jamais sous zéro, et pas si CrOliX a reparlé** ; une coupure d'une spontanée
  garde le traitement de l'étape 2 et finit sa parole ; une annonce jamais entendue reste rejouée. **Prouve :** le
  sens corps d'avant et core neuf du critère 5.
- [x] **3. Le réglage et le cycle côté core** (`lun:dev-core`, *après 2*). La présence accepte le champ de la parole
  spontanée, à l'ouverture et au battement ; la parole spontanée n'est plus tentée quand il est posé. Les deux paroles
  ouvrent un traitement comme l'annonce, suivent les signaux du corps, finissent comme elle ; leur coupure garde la
  règle de l'étape 2. Rien n'est notifié pour elles. **Exclu :** l'accueil (aucun champ), la remise en file, le
  Journal, la règle de coupure de l'annonce. **Prouve :** critères 1 et 2, et que le traitement de l'annonce ne bouge
  pas.
- [x] **4. Ne plus compter, ne plus rejouer** (`lun:dev-core`, *après 3*). **Deux commits retirables seuls.** (a) Le
  compte « sans réponse » ne compte pas une parole finie « pas dite » ou publiée sans corps. (b) Le rejeu au modèle
  retire une parole spontanée ou un accueil dans ces deux cas. Son texte et son fait restent lisibles. **Exclu :**
  l'annonce et le rappel ; toute donnée, tout bloc, toute consigne ajoutés à ce que le modèle reçoit. **Prouve :**
  critère 3.
- [x] **5. Le réglage et le repli côté corps** (`lun:dev-luxuria`, *après 1 ; en parallèle de 2 à 4*).
  `src/brain.ts:47`, `src/session.svelte.ts:402-408` : l'ouverture et le battement portent « parole spontanée coupée »,
  seulement quand c'est vrai ; un changement de ce réglage fait battre tout de suite (`:217-223`).
  `src/core.ts:79-96` : sur un refus 400, à l'ouverture comme au battement, l'envoi repart une fois sans le champ, qui
  n'est plus joint de la session (même forme que `:112-127`) ; la présence n'est pas perdue. **Exclu :** le micro
  forcé, les autres drapeaux. **Prouve :** critère 1 côté corps, et le sens corps neuf et core d'avant.
- [x] **6. Les signaux, « Faire taire » et la sourdine côté corps** (`lun:dev-luxuria`, *après 5*). `#announced` suit
  aussi la parole spontanée et l'accueil (`src/conversation.ts:156`, `:227`) : commencée, dite. Jetée à l'arrivée :
  `sourdine` (`:218`) ou `reglage` (`:223`). En attente et jetée par « Faire taire », par la sourdine posée ou par la
  liaison perdue : « pas dite » avec sa raison. **Ayant commencé à sonner : toujours la route de coupure, avec la
  cause**, jamais `unsaid` (`:195-200`). `silence()` (`:740-742`) dit chaque tour que `stop()` rend : une parole suivie
  par son signal, une réponse par sa coupure sans mots, cause `bouton` (point 3 de « Tranché »). La priorité de
  passage reste à l'annonce seule. Un refus du core (410) ne montre rien et n'insiste pas. **Exclu :** une réponse
  écartée par la sourdine. **Prouve :** critères 2 et 4, lun-luxuria#119 ; le test « défaut connu » est retiré.
- [x] **7. La garde** (`lun:testeur`, *après 4*). La série de « La garde », annoncée, lue à la main.
  **Prouve :** que le retrait ne fait pas parler Natsume d'une parole absente.
- [x] **8. Relire, puis livrer** (`lun:reviewer` par dépôt, puis `lun:livreur`). Plan coché, famille de flux 8 à jour
  (S8.8, S8.9, S8.10, S8.12), la ligne de « la suite » déplacée. Trois PR en brouillon, CI verte.

**Qui peut partir ensemble.** 1 seule ; puis 2 et 5 ; 3 et 4 (core) et 6 (corps) sont deux files qui ne se touchent
pas. Les deux dépôts n'ont aucun ordre de fusion : chaque côté tient seul (critère 5).

## Compatibilité : par quel test chaque sens se prouve

- **Corps d'avant, core neuf** (tâche 2) : sans le champ et sans signal pour une spontanée ou un accueil, le modèle
  reçoit ce qu'il reçoit aujourd'hui, le compte monte comme aujourd'hui.
- **Corps neuf, core d'avant** (tâches 1, 5, 6) : une ouverture ou un battement refusés pour le nouveau champ
  repartent sans lui (`src/core.test.ts`, faux core strict) ; un signal refusé 410 ne montre rien et ne coupe pas les
  signaux de l'annonce ; un 404 coupe les signaux de la session comme aujourd'hui.

## La contestation du 09/12 (quatorze objections, relues dans le code)

| Objection | Suite |
| --- | --- |
| B1. Le cycle de l'annonce emporte sa règle de coupure : l'étape 2 serait perdue | Intégrée : « Une coupure garde la règle de l'étape 2 », tâches 2, 3, 6 |
| B2. Retirer l'annonce jamais entendue rend Natsume muette sur l'urgence | Intégrée : point 1 de « Tranché » |
| B3. Les seuils se valident seuls, rien à reproduire sur `main` | Intégrée : point 2 de « Tranché », la mesure devient une garde |
| T1. Deux corps : « pas dite » par l'un n'est pas « pas dite » | Intégrée : la règle lit la fin de la parole, test à deux corps |
| T2. « Aucun corps » se lit à la publication, trois chemins, le panneau | Intégrée : tâches 1 et 2 |
| T3. Moment de lecture des corps ; plancher du compte | Intégrée : « Le compte ne descend jamais sous zéro » |
| T4. Le repli doit couvrir l'ouverture | Intégrée : tâche 5 |
| T5. La sourdine n'arrive que pendant l'écriture ; parole en attente | Intégrée : scénario renommé, tâche 6 |
| T6. Le critère 4 contredit l'exclusion de la réponse | Intégrée : critère 4 réécrit, point 4 de « Tranché » |
| T7. Un « pas dite » tardif après un rejeu | Intégrée : écrit comme accepté |
| M1. Rien ne prouve qu'un 410 ne coupe pas les signaux | Intégrée : test à la tâche 1 |
| M2. Douze tâches pour un niveau standard | Intégrée : huit tâches |
| M3. Le plan dit l'intérieur du core | Intégrée : le commit du core et ses réglages internes sont retirés |
| M4. Un vrai refus d'un core d'avant n'est joué nulle part | Réfutée comme tâche : le banc ne joue que le couple neuf ; écrit dans « Non vérifié » |

## Hors périmètre

La remise en file d'une parole non dite ; le résultat qui revient (#266) ; une marque « pas dite » à l'écran et le
Journal ; la file d'attente du haut-parleur et la fausse interruption ; le micro forcé et le reste des modes (étape 4) ;
l'accueil redit au retour de la liaison ; ce que Natsume dit d'une annonce jamais entendue ; la nuit (ce qu'elle lit
d'une parole jamais entendue : non relevé, non changé).

## Pour le desktop, sans bloquer

Ce que seule l'oreille juge : une parole spontanée coupée au bouton, puis ce que Natsume en dit au tour suivant ; que
Natsume ne reparle plus d'une parole qu'on n'a pas entendue (sourdine puis retour, bouton avec plusieurs paroles en
attente) ; que l'accueil jeté en sourdine ne laisse aucune reprise bizarre au tour suivant. La liste s'ajoute à celle
des étapes 1 et 2.

## Non vérifié

- À l'écriture du plan, aucun test ni série n'était lancé. Depuis : les suites entières des deux dépôts sont vertes
  et la garde est jouée (« La garde »).
- Le flux réel : les tests du core emploient des faux. Plusieurs corps abonnés à une parole spontanée : la règle est
  celle de l'annonce, non jouée.
- Un vrai core d'avant face à un corps neuf : prouvé par des faux seulement.
- Si l'accueil est souvent publié avant l'abonnement du flux : la tâche 1 le dira.
- Une sourdine posée sans parole en cours ne vide pas la file du haut-parleur (d'après le code lu, pas par un test).
- Les sources des relevés du 09/12 (OpenAmika relue dans son code ; LiveKit, Pipecat, Open-LLM-VTuber rendues par un
  agent) : aucune ne remet en file une parole spontanée.
- La nuit, le Journal, l'affichage des faits dans le panneau : non relus.
