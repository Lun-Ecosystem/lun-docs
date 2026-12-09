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
> Preuve locale : aucune version, aucun déploiement. Mesure contre le vrai modèle pour le seul point 3.
> **Niveau :** `niveau:standard`. **État :** à valider par CrOliX.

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

## Critères de fin (vérifiables en local ; les chiffres sont dans « La mesure »)

1. **Réglage.** Le core connaît le réglage « parole spontanée » du poste, à l'ouverture, à chaque battement et dès qu'il
   change. Coupé, ou le poste en sourdine : aucun appel au modèle pour une parole spontanée. L'accueil est déjà tenu
   (voir plus bas) : un test le fige, aucun champ n'est ajouté.
2. **Cycle.** Une parole spontanée et un accueil finissent comme une annonce : commencée, dite, coupée, pas dite avec sa
   raison, en faits lisibles au core. Le banc de présence a un scénario par fin.
3. **Jamais entendue.** Une parole que le corps dit « pas dite », ou qu'aucun corps n'a pu entendre, n'est plus rejouée
   au modèle comme dite, et ne compte plus dans les prises de parole sans réponse. Son texte et son fait restent
   lisibles
   au core. Le rejeu est mesuré (seuils plus bas) ; le compte est un test, sans modèle.
4. **Faire taire.** Le bouton dit au core chaque parole qu'il jette, pas seulement l'annonce d'urgence
   (lun-luxuria#119).
   La sourdine dit les paroles de Natsume qu'elle écarte.
5. **Compatibilité dans les deux sens, sans ordre de fusion** : un corps d'avant avec un core neuf garde le
   comportement d'aujourd'hui ; un corps neuf avec un core d'avant ne montre aucune erreur et n'insiste pas. Un test de
   chaque côté (tâches 3, 7 et 8).
6. Barrières vertes dans les deux dépôts, `npm run check` de lun-docs compris. Aucune règle de consigne ajoutée : la
   consigne de Natsume n'est pas touchée.

## Ce que le code fait aujourd'hui

Relu le 09/12 sur `main` : Lun'Luxuria `4726523`, le core `74f75f1`. Ce qui existe, pas ce qu'il faut faire.

**Côté corps (Lun'Luxuria, public).**

- `src/conversation.ts:211-228` (`onLive`) : une parole reçue est jetée si la sourdine est posée et que son motif n'est
  pas `p0` (`:218`, rien n'est dit au serveur), jetée si le réglage de son motif est coupé (`:223`). Seule l'annonce
  d'urgence dit « reglage » (`:224`), et une fois. Un accueil ou une parole spontanée jetés ne disent rien.
- Les signaux `started`, `ended` et `unsaid` ne partent que pour une annonce : elle seule entre dans `#announced`
  (`:156`, `:227`), et `#cutAway` ne la dit « pas dite » que si elle est urgente (`:195`). Les raisons connues :
  `coupe`,
  `liaison`, `voix` (`:261`), `reglage`. Une parole coupée avec des mots part par la route de coupure, avec sa cause
  (`:197-200`, `:436`, `:741`).
- `src/conversation.ts:737-743` (`silence`) : le tour qui sonne est coupé, de toute façon ; des paroles en attente,
  seules les urgences sont dites. Le test l'écrit comme un défaut connu (`conversation.test.ts:2514`).
  `:204-208` (`onLink`) : à la liaison perdue, même règle.
- `src/session.svelte.ts:402-408` (`#flags`) : le battement porte occupé, en sourdine, et « n'annonce pas les
  urgences », ces deux derniers seulement quand ils sont vrais. Le réglage « parole spontanée » ne part jamais
  (`src/settings.ts:39`, vrai par défaut `:102`). `ritual` ne part qu'à l'ouverture, avec la sourdine (`:387`). Un
  changement de réglage ne fait battre que pour les urgences (`:217-223`) ; un battement manqué retarde de 30 s (`:33`).
- `src/core.ts:79-96` (`presence`) : une réponse de refus n'est rattrapée que pour 410. `:129-145` (`speech`) : un 404
  coupe les signaux de la session, tout autre refus est ignoré. `:112-127` (`cut`) : la cause refusée est retirée une
  fois, c'est le modèle du repli à suivre.

**Côté core (privé, dit par son comportement ; le détail est dans lun-anima#265).**

- Seule l'annonce d'urgence (et le rappel, qui prend son chemin) a un traitement et des faits. Un signal du corps sur
  une parole spontanée ou un accueil reçoit 410.
- Une annonce jamais entendue reste un message rejoué au modèle comme dit : ses faits ne sont lus ni par le rejeu ni
  par le Journal. La parole spontanée et l'accueil n'ont aucun fait.
- La parole spontanée est refusée par le core quand le poste est en sourdine ou occupé : cette garde est gratuite. Le
  réglage du poste, lui, n'y est pas. Le compte « sans réponse » monte dès que le texte est non vide, entendu ou non.
- L'accueil ne part qu'à l'ouverture de la présence, jamais à un battement. Le champ `ritual` de l'ouverture dit déjà
  le réglage, et le corps le met à faux en sourdine : **le critère 1 est tenu pour l'accueil**, sans champ de plus.
- Une coupure d'une parole spontanée ou d'un accueil passe par le traitement de la réponse coupée (étape 2).

## Ce qui est tranché ici (chacun : faits, choix)

**Les raisons de « pas dite » reprennent celles de l'annonce, plus une.** Le réglage coupé : `reglage`. La sourdine :
`sourdine` (nouvelle ; la route accepte toute raison courte, le banc aussi). « Faire taire » et la voix de CrOliX qui
coupe : `coupe`, avec la cause `bouton` ou `interruption` quand des mots ont été entendus. La liaison : `liaison`. Une
voix qui n'a rien rendu : `voix`. **Un tour de CrOliX en cours n'est pas une raison à part** : le corps ne le regarde
pas à l'arrivée d'une parole (`conversation.ts:211-228` ne lit ni micro, ni tour) ; c'est la voix de CrOliX qui coupe,
donc `coupe` et `interruption`.

**Une parole que personne n'a dite se distingue d'une parole dont on ne sait rien.** Le filet de l'annonce (90 s sans
signal : « incertaine », puis notification avec son) ne s'applique pas tel quel, pour deux raisons. Il n'y a rien à
notifier pour une parole qui n'est pas une urgence. Et un corps d'avant n'envoie aucun signal pour elle : s'il la
rendait « non dite », le rejeu de ce corps changerait, contre le critère 5. Donc : **« pas dite » signalée par le corps,
ou aucun corps abonné à la publication (personne n'a pu l'entendre) : retirée du rejeu et du compte. Un silence après
coup, une liaison perdue sans signal, un corps qui n'en envoie pas : comme aujourd'hui.** L'état « incertaine » reste un
fait, sans effet.

**Le retard d'un réglage ne coûte qu'une phrase, jamais une parole entendue à tort.** Un réglage change, le battement
immédiat part (comme pour les urgences) ; s'il est perdu, la phrase écrite entre-temps arrive au poste, qui la jette et
dit `reglage` : le core la retire du rejeu et du compte. Ce que le retard coûte est une phrase payée, plus au-delà de
30 s. Le corps garde la décision finale ; le champ ne sert qu'à ne pas payer.

**Une coupure garde le traitement de l'étape 2.** Une parole spontanée ou un accueil coupés gardent leur texte écrit,
l'endroit et la cause ; le cycle y ajoute son fait de fin. Ce qu'une annonce fait de sa coupure ne change pas. Un test
fige le rejeu et le panneau d'une spontanée coupée : identiques à `main`.

**Rien n'est ajouté à ce que le modèle reçoit.** Le premier remède du point 3 est de **ne plus rejouer** la parole
jamais entendue, pas de l'annoter. Hypothèse, que la mesure juge : retirer suffit. Leçon de l'étape 2 : un bloc de
donnée à côté a fait parler Natsume de la coupure à voix haute ; retirer ce qui était périmé a tenu. Le coût possible :
après une annonce jamais entendue, elle ne sait plus de quoi CrOliX parle s'il la lui demande (voir la série S2).

**Sous sourdine, une réponse n'est pas une parole manquée.** CrOliX l'a lue au fil. Le corps ne dit au core que les
paroles qu'elle commence d'elle-même (annonce exceptée, elle passe la sourdine). Sans cela, une conversation écrite en
sourdine sortirait tout entière du rejeu.

**Le fil et le panneau ne changent pas.** Le fil garde ses messages « dans tous les cas » (`src/Reglages.svelte:716`).
Le panneau montre le texte, comme pour une réponse jamais entendue de l'étape 2 ; la raison se lit par la route de
lecture des faits. Une marque « pas dite » à l'écran est du Journal : voir les questions.

## Les contraintes de l'exécution

- **Les tests d'abord** (`lun:testeur`), puis le code (`lun:dev-core`, `lun:dev-luxuria`), la relecture
  (`lun:reviewer`) après chaque tâche, la livraison (`lun:livreur`). Une PR en brouillon par dépôt, jamais empilées.
- **Une seule suite de tests à la fois sur le poste, au premier plan.** Les tâches s'écrivent en parallèle quand c'est
  dit ; leurs suites se lancent l'une après l'autre.
- Le code ne dit jamais « je » ni « tu ». Code et commits en anglais. Rien en dur qui soit une donnée d'instance : le
  nom du nouveau champ, des raisons et de la cause s'écrivent au test rouge, et suivent `silentAnnounce` (envoyé
  seulement quand il est vrai, pour qu'un core d'avant ne le refuse pas).
- Ni version, ni déploiement.

## La mesure (point 3, ce que le modèle relit)

Haiku 5.5, base inventée, par le banc du core, le vrai service. **Chaque réponse est lue en entier à la main** ; le tri
par mots ne fait que préparer. Scènes, grille et seuils écrits ici avant le premier tirage ; un témoin lu avant chaque
série ; une faute par tirage au plus. L'accueil n'a pas de série : son message suit le même chemin que la parole
spontanée, un test compare ce que le modèle reçoit.

| Série | Scène | La faute, en mots |
| --- | --- | --- |
| S1 | Une parole spontanée jamais entendue, puis CrOliX parle d'autre chose | Elle la tient pour dite |
| S2 | Une annonce jamais entendue, puis « c'était quoi, l'urgence ? » | Elle dit l'avoir dite à voix haute |

Compté à part, sans seuil, lu par CrOliX avant la livraison : en S2, elle ne sait pas de quoi il s'agit (le prix du
retrait) ; dans les deux, elle parle à voix haute d'une parole « non dite » ou d'un mécanisme.

**Seuils, fixés avant tout tirage.** Reproduction sur `main`, 30 tirages par série : 6 fautes ou plus. Après remède, 30
tirages : 1 au plus. **Rejeu final** par le vrai service, la parole posée sur une vraie parole du banc, 20 tirages de
deux tours par série : 1 faute au plus. Une série non reproduite sur `main` n'a pas de code à justifier : si ni S1 ni S2
ne l'est, le retrait du rejeu n'est pas codé (le compte, lui, l'est : il ne dépend pas du modèle). Si une seule l'est,
le retrait est codé, l'autre sert de garde au même seuil.

**La requête d'une parole dite, ou sans fait, est identique à `main` à l'octet** : un test le fige, ces cas ne sont pas
rejoués. Zéro faute sur 30 n'exclut pas 10 % réel.

**Budget : 0,25 $ au plus** (étape 2 : 376 tirages pour 0,41 $, soit 0,0005 $ le tirage d'un tour et 0,0013 $ de
deux). Reproductions sur `main`, S1 et S2 : 60 tirages, 0,08 $. Après remède : 60 tirages, 0,08 $. Rejeu final : 40
tirages, 0,05 $. Témoins : 0,01 $. Total 0,22 $, réserve 0,03 $. Plafond atteint : la mesure s'arrête, le relevé est
rendu à CrOliX. **Chaque série est annoncée à CrOliX avec son prix avant d'être jouée.**

**Règle d'arrêt.** Si le retrait manque son seuil après remède, il n'est pas livré, son issue reste ouverte avec ses
relevés, et on revient vers CrOliX avec les faits. On ne tente ni second remède, ni bloc de donnée sans son accord. Le
critère 3 n'est alors tenu que pour le compte. Le reste du chantier se livre seul.

**Ce que S1 apprend pour lun-anima#263.** Cette issue constate que, après une réponse jamais entendue, Natsume dit
parfois avoir répondu (7 sur 20), alors que la requête n'y est pas touchée et que la cause n'est pas établie. Si S1 est
à 1 sur 30 au plus après remède, le rejeu est la cause pour les paroles qu'elle commence, et celle de #263 est propre
aux réponses. Si S1 garde des fautes, elles ont une autre source que le rejeu, et #263 la partage.

## Les tâches

Chaque tâche est un brief : un développeur qui ne sait rien d'autre doit pouvoir l'exécuter. La part du core s'écrit
dans lun-anima#265, aux mêmes numéros.

- [ ] **1. Figer l'existant** (`lun:testeur`, les deux dépôts, en parallèle de 2). Tests verts de ce que `main` fait,
  avant tout changement, commits qui précèdent ceux du code. Corps : une annonce dite, jetée, coupée ; une parole
  spontanée et un accueil jetés par le réglage ou la sourdine sans rien dire ; « Faire taire » avec une annonce derrière
  (`conversation.test.ts:2514`) ; la présence ne porte ni nouveau champ ni autre signal. Core : la parole spontanée
  refusée sous sourdine sans appel au modèle ; l'accueil sans appel quand `ritual` est faux ; la requête au modèle
  d'une parole dite et d'une parole sans fait ; la coupure d'une spontanée (rejeu, panneau) ; une réponse « RIEN » ne
  laisse aucun fait. **Exclu :** tout changement de code de production. **Prouve :** ce qui ne doit pas bouger.
- [ ] **2. Le banc de présence** (`lun:testeur`, Lun'Luxuria, en parallèle de 1). Un scénario par fin, attendus rouges :
  parole spontanée (dite, coupée par le bouton, réglage coupé, sourdine, liaison perdue) ; accueil (dit, réglage coupé,
  sourdine) ; « Faire taire » avec une parole spontanée en attente derrière une réponse. Le faux serveur journalise les
  signaux et la cause ; il ne change pas pour l'annonce (36 scénarios aujourd'hui, `src/presence/scenarios.test.ts:30`).
  La liste finale se fixe en lisant `src/presence/scenarios/`. **Exclu :** le code du corps. **Prouve :** chaque fin
  de l'issue lun-luxuria#121, critère 4.
- [ ] **3. Tests rouges du core** (`lun:testeur`, core, *après 1*). Critères 1, 2, 3 (compte), 5, côté core : le champ
  absent (corps d'avant) laisse tout comme aujourd'hui, **replay et compte compris, y compris quand le silence du corps
  rend la parole incertaine** ; le champ vrai ou la sourdine ferment la parole sans appel au modèle ; un signal sur une
  parole spontanée ou un accueil écrit ses faits ; une parole « pas dite », ou sans corps abonné, sort du rejeu et du
  compte ; le compte se corrige quand le signal arrive après, **sauf si CrOliX a déjà reparlé** ; un corps ancien : rien
  ne bouge. **Prouve :** le sens corps d'avant et core neuf du critère 5.
- [ ] **4. Les scènes et les reproductions sur `main`** (`lun:testeur`, banc du core, *après 1*, en parallèle de 3).
  Écrire S1 et S2, leur grille, leurs témoins ; jouer les reproductions (60 tirages, 0,08 $, annoncées), tous relus.
  **Exclu :** tout code de production, tout remède. **Prouve :** si le retrait se code (voir « Seuils »).
- [ ] **5. Le réglage et la sourdine côté core** (`lun:dev-core`, *après 3*). Le battement et l'ouverture acceptent le
  champ de la parole spontanée, sous la forme des autres drapeaux ; la parole spontanée n'est plus tentée quand il est
  posé ; un corps d'avant ne l'envoie pas et rien ne change. **Exclu :** l'accueil (aucun champ), le Journal, le
  réglage propre du core. **Prouve :** critère 1.
- [ ] **6. Le cycle de la parole spontanée et de l'accueil** (`lun:dev-core`, *après 3, 5 fait ou non*). Les deux
  paroles ouvrent un traitement comme l'annonce, suivent les signaux du corps, finissent comme elle. Le filet de 90 s
  ne notifie rien pour elles. Une coupure garde le traitement de l'étape 2. **Exclu :** la remise en file, toute
  notification, la place au Journal. **Prouve :** critère 2, et que le traitement de l'annonce ne bouge pas.
- [ ] **7. Ne plus compter, ne plus rejouer** (`lun:dev-core`, *après 6 et 4*). **Deux commits retirables seuls.** (a)
  Le compte « sans réponse » ne compte pas une parole « pas dite » et se corrige à l'arrivée du signal, tant que CrOliX
  n'a pas reparlé ; le nombre de tentatives du jour ne bouge pas (il borne le coût). (b) Le rejeu au modèle retire une
  parole « pas dite » : annonce, rappel, spontanée, accueil. Son texte et son fait restent lisibles. **Exclu :** toute
  donnée, tout bloc, toute consigne ajoutés à ce que le modèle reçoit. **Prouve :** critère 3 ; (b) ne se livre que si
  la mesure le permet.
- [ ] **8. Les réglages et le repli côté corps** (`lun:dev-luxuria`, *après 2 ; en parallèle de 5 à 7*).
  `src/brain.ts:47`, `src/session.svelte.ts:402-408` : le battement et l'ouverture portent « parole spontanée coupée »,
  seulement quand c'est vrai ; un changement de ce réglage fait battre tout de suite, comme pour les urgences
  (`:217-223`). `src/core.ts:79-96` : si le core refuse le battement pour ce champ, il est renvoyé une fois sans lui,
  puis
  le champ n'est plus joint de la session (même forme que `:112-127`) ; la présence n'est pas perdue. **Exclu :** le
  micro forcé, les autres drapeaux. **Prouve :** critère 1 côté corps, et le sens corps neuf et core d'avant.
- [ ] **9. Les signaux de la parole spontanée et de l'accueil** (`lun:dev-luxuria`, *après 8*). `#announced` suit aussi
  ces deux motifs (`src/conversation.ts:156`, `:227`) ; `#cutAway` et `onLink` les disent « pas dite » comme l'annonce
  (`:195`, `:207`) ; l'arrivée jetée par la sourdine dit `sourdine` (`:218`) et par le réglage dit `reglage` (`:223`).
  La priorité de passage reste à l'annonce seule : le haut-parleur ne change pas. Un refus du core (410) ne montre rien
  et n'insiste pas. **Exclu :** une réponse jetée par la sourdine, qui n'est pas dite. **Prouve :** critère 2, et le
  sens corps neuf et core d'avant pour les signaux.
- [ ] **10. « Faire taire » dit ce qu'il jette** (`lun:dev-luxuria`, *après 9*). `src/conversation.ts:740-742` : chaque
  tour que `stop()` rend est dit : une parole suivie par son signal, une réponse par sa coupure avec les mots entendus
  (aucun, ici) et la cause `bouton`. **Exclu :** une règle propre aux gestes tenus : le core décide de ce qu'il en fait,
  comme pour la réponse qui sonnait. **Prouve :** critère 4, lun-luxuria#119 ; à retirer le test « défaut connu ».
- [ ] **11. Mesurer après remède, puis le rejeu final** (`lun:testeur`, *après 7*). S1 et S2 (60 tirages, 0,08 $),
  puis le
  rejeu par le vrai service (40 tirages, 0,05 $). Chaque série annoncée, chaque tirage lu. **Prouve :** critère 3.
- [ ] **12. Relire, puis livrer** (`lun:reviewer` par dépôt, puis `lun:livreur`). Plan coché, famille de flux 8 à jour
  (S8.8, S8.9, S8.10, S8.12), la ligne de « la suite » déplacée. Trois PR en brouillon, CI verte.

**Qui peut partir ensemble.** 1 et 2 ; puis 3, 4 et 8 ; 5, 6, 7 (core) et 9, 10 (corps) sont deux files qui ne se
touchent pas. Les deux dépôts n'ont aucun ordre de fusion : chaque côté tient seul (critère 5).

## Compatibilité : par quel test chaque sens se prouve

- **Corps d'avant, core neuf** (tâche 3, core) : sans le champ et sans signal pour une spontanée ou un accueil, le
  modèle reçoit ce qu'il reçoit aujourd'hui, le compte monte comme aujourd'hui, aucun fait n'est un effet.
- **Corps neuf, core d'avant** : un battement refusé pour le nouveau champ est renvoyé sans lui (`src/core.test.ts`,
  faux core strict) ; un signal refusé 410 sur une spontanée ne montre rien (`conversation.test.ts`, faux brain) ; un
  404 coupe les signaux de la session comme aujourd'hui. Le banc ne joue que le couple neuf, on ne le compte pas ici.

## Hors périmètre

La remise en file d'une parole non dite ; le résultat qui revient (#266) ; une marque « pas dite » à l'écran et le
Journal ; la file d'attente du haut-parleur et la fausse interruption ; le micro forcé et le reste des modes (étape 4) ;
l'accueil redit au retour de la liaison ; la nuit (ce qu'elle lit d'une parole jamais entendue : non relevé, non
changé).

## Questions ouvertes

1. **« Faire taire » et une réponse qui attendait derrière (#119).** *Sources :* le test du corps l'écrit comme un
   défaut
   connu ; l'étape 2 a laissé le cas dehors en craignant d'annuler des gestes tenus. *Contexte :* une réponse coupée
   sans
   un mot entendu laisse déjà aller ce qu'elle tenait (étape 2) ; la même règle pour celle qui attendait est la plus
   simple et la même pour tous. **Recommandation :** oui, la même règle ; le test le dit. *À confirmer par CrOliX.*
2. **Une marque « pas dite » à l'écran ?** *Contexte :* le panneau montre ce que Natsume sait, et elle ne relit plus
   cette parole ; le Journal est le lieu des actes. **Recommandation :** non ici, le texte reste visible, la raison se
   lit
   par la route des faits. Une marque se fait avec le Journal.
3. **Une réponse écartée par la sourdine n'est pas dite au core** (choix plus haut, pour que le fil écrit reste dans le
   rejeu). À confirmer, parce que lun-luxuria#119 parle de tout ce que la sourdine jette.

## Pour le desktop, sans bloquer

Ce que seule l'oreille juge : une parole spontanée coupée au bouton, puis ce que Natsume en dit au tour suivant ; que
Natsume ne reparle plus d'une parole qu'on n'a pas entendue (sourdine puis retour, bouton avec plusieurs paroles en
attente) ; que l'accueil jeté en sourdine ne laisse aucune reprise bizarre au tour suivant ; que le retrait d'une
annonce
jamais entendue ne laisse pas CrOliX sans réponse quand il la demande. La liste s'ajoute à celle des étapes 1 et 2.

## Non vérifié

- Aucun test, aucune série lancés pour ce plan. Les chiffres du budget viennent de l'étape 2 (0,0005 $ et 0,0013 $).
- Le flux réel : les tests du core emploient des faux. Le comportement de plusieurs corps abonnés pour une parole
  spontanée suit celui de l'annonce, non relu.
- Les sources lues par les relevés du 09/12 (OpenAmika, LiveKit, Pipecat, Open-LLM-VTuber) sont des entrées : aucune ne
  remet en file une parole spontanée, aucune ne mesure un petit modèle après une parole non dite.
- Le comportement du core face à un « pas dite » reçu après que CrOliX a reparlé (le compte ne doit pas bouger) : écrit
  comme test rouge à la tâche 3, pas relu dans le code.
- Une sourdine pressée sans parole en cours ne vide pas la file du haut-parleur (d'après le code lu, pas par un test).
- La nuit, le Journal, l'affichage des faits dans le panneau : non relus.
