# Axe présence, première marche : une annonce d'urgence de bout en bout. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#261 (« Axe présence et émotion : la parole comme traitement, les signaux du
> corps »), étape 1 de son cadrage. **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md`, sur le socle
> `docs/specs/2026-11-30-cycle-de-vie-des-traitements.md` (appelé « socle »). Ces deux documents sont validés par
> CrOliX le 01/12, sur la branche du chantier #258 : ils entrent dans `main` avec elle. Ce plan ne les rouvre pas.
>
> **Niveau :** à fixer avec CrOliX. Avis : `niveau:critique`, parce que la liaison entre le core et le corps change
> et que le core garde un nouveau genre de fait.
>
> **État :** rédigé le 01/12, **pas encore contesté** (voir « Non vérifié »). À valider par CrOliX.

**Besoin :** aujourd'hui, une annonce d'urgence part du core vers le corps, qui la dit ou la jette, et rien ne revient.
Le core ne sait ni si elle a été dite, ni coupée où, ni jetée pourquoi. Cette marche en fait un traitement du core, avec
ses faits, sur les signaux du corps, sans retarder le premier mot.

## Critères de fin

Tous vérifiables en local, sans oreille : le banc de présence de Lun'Luxuria joue et mesure, le core se lit par ses
tests et par une route de lecture. Aucun écran, aucun déploiement.

- [ ] **Le comportement actuel est figé avant toute réécriture.** Tests de caractérisation écrits d'abord, côté core et
      côté corps, verts sur `main` (tâches 1 et 2). Preuve : leur commit précède les commits qui changent le code.
- [ ] **Dite en entier :** la parole finit « fait » au core, sur le signal de fin du corps. Preuve : scénario
      `urgence-dite` au banc, et le test du core qui rejoue la même suite de signaux.
- [ ] **Coupée :** elle finit « fait » avec ce qui a été entendu. Son texte écrit, au fil, n'est pas modifié (c'est un
      changement voulu : la coupure d'une réponse ordinaire, elle, ne change pas ici). Preuve : `urgence-coupee`.
- [ ] **Écartée :** elle finit « retirée » avec sa raison, et l'urgence retourne à la porte d'attention : le téléphone
      est notifié avec son, comme pour une urgence que le poste ne dit pas. Preuve : `urgence-ecartee`. **Voir la
      question 1 : la cause qui joue ici est le réglage « urgences dites » coupé, pas la sourdine.**
- [ ] **Liaison perdue :** elle reste « incertaine » (aucun signal en 90 s), puis se tranche quand le corps renvoie ce
      qu'il a gardé. Rien n'est rejoué : un corps qui revient ne réentend aucune annonce. Preuve :
      `urgence-liaison-perdue`
      au banc, et le test du core sur l'incertain.
- [ ] **Le premier mot n'a pas bougé.** Le délai entre la phrase reçue et le premier son d'une annonce est le même avant
      et après, au banc, y compris quand le serveur répond aux signaux en 5 s ou jamais (`urgence-signaux-lents`).
- [ ] **Les quatre fins se lisent au core** : une route de lecture rend les faits d'une parole, dans l'ordre de leur
      rang.
- [ ] **Compatibilité dans les deux sens** (voir « La liaison ») : un test de chaque côté.
- [ ] **Les écrits** : la famille de flux 8 dit ce qui est vrai après la marche ; la feuille de route est cochée.
      `npm run check` vert dans lun-docs.

## Ce qui est exclu

La réponse ordinaire de Natsume et sa coupure (étape 2) ; le rappel, la parole spontanée et le résultat qui revient
(étape 3) ; les modes en faits (étape 4, la sourdine n'est lue ici que comme elle existe) ; l'émotion (étape 5) ; la
mémoire de la relation ; toute place au Journal, au panneau ou à l'écran ; la voix et la scène ; tout déploiement, toute
version. Les étapes 2 à 6 se lisent dans le cadrage, § 6.

Hors de ce qui est exclu mais écarté ici aussi : faire lire à Natsume que l'annonce n'a pas été dite (le fait existe, sa
lecture par elle vient avec l'étape 3) ; le rappel d'agenda, qui passe par le même chemin que l'urgence et que cette
marche
ne change pas de comportement (il garde ses tests, il n'a pas de scénario).

## Dépôts touchés

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/axe-presence` | #261 : ce plan, la famille de flux 8, la feuille de route | à fixer |
| lun-luxuria | `feat/presence-parole` | #261 (tâches 1, 7, 8, 9) | à fixer |
| lun-anima (core, privé) | `feat/presence-parole` | #261 (tâches 2 à 6) | à fixer |

Une branche et une PR par dépôt, chacune partie de `main`, jamais empilées. Le détail du dépôt privé ne figure pas ici :
le core s'y décrit par son comportement, et ses références sont dans l'annexe du dossier de travail du core.

## Ce que le code fait aujourd'hui

Relu le 01/12 sur `main` : Lun'Luxuria `8afe402`, le core `7026439`. Le relevé du cadrage (§ 2) se confirme sur ce
périmètre ; ce qui suit le précise. C'est ce qui existe, pas ce qu'il faut faire.

**Le core, pour une annonce d'urgence.**

- Un poste envoie un événement « urgent ». À son arrivée, la porte d'attention décide : dire à voix haute, écrire au
  fil,
  ou rien. Elle lit la présence, l'appel en cours, le réglage « urgences dites » du poste (drapeau `silentAnnounce` du
  battement), la plage de nuit et l'âge de l'événement. **La sourdine n'y change rien** : le dictionnaire dit qu'une
  urgence « se dit malgré la sourdine », et le code le fait.
- Si la décision est « dire », le core écrit au fil un message de Natsume, d'état « ok », la phrase fixe « Urgent :
  titre. »
  (ou « Rappel : … »), puis publie sur le flux `/api/live` une phrase `speech` (`why: p0`, `id` = celui de ce message),
  `speech-end`, puis `message`. Il n'attend rien et ne garde rien de plus. Un second abonné au flux ne reçoit rien de ce
  qui
  a été publié avant son arrivée : le flux ne rejoue pas.
- La ligne de notification du téléphone existe pour toute urgence, et se tranche à un battement de 15 s : une urgence
  dite
  à voix haute y finit comme « dite, présence », sans notification, la première fois que le battement la voit.
- La coupure par le corps (`POST /api/threads/main/messages/<id>/cut`, `{ said }`) **remplace le texte du message par ce
  qui a été entendu** et y ajoute « (coupée ici) ». Pour une annonce, c'est donc le texte écrit qui est modifié.
- Aucun accusé, aucune table de paroles, aucune route de signaux. Le flux de présence refuse un champ qu'il ne connaît
  pas.

**Lun'Luxuria, pour la même annonce.**

- `src/conversation.ts:165-182` (`onLive`) : une phrase `speech` est jetée si la sourdine est posée et que le motif
  n'est
  pas `p0` ; jetée aussi si le réglage de son motif est coupé (`speak.p0`) ; sinon donnée au haut-parleur avec le
  drapeau
  « urgente », qui la passe devant ce qui attend, après la phrase qui sonne (`src/speech/speaker.ts:110-120`).
- `src/conversation.ts:184-199` (`onSpeaker`) : le premier son d'un tour est un événement `first-sound`, écrit à la
  trace
  (`premier_son`). Le haut-parleur n'a aucun événement de **fin de tour** : un tour qui a tout dit sort de la file en
  silence (`speaker.ts:197-210`).
- `src/conversation.ts:676-683` (`silence`) : « Faire taire » appelle `speaker.stop()`, qui rend l'id et ce qui a été
  entendu, puis `brain.cut(id, said)`. `src/session.svelte.ts:699-710` (`toggleMute`) fait de même si elle parle.
- `src/session.svelte.ts:331-345` : le flux `/api/live` perdu, `speaker.stop()` est appelé et **son résultat est jeté**
  :
  rien ne part. À la reprise du flux (toutes les 3 s, `src/core.ts:124-143`), rien n'est rejoué ni relu.
- `src/brain.ts:78-93` : l'interface `Brain` n'a que `presence`, `send`, `cut`, `withdraw`, `thread`, `live`.
- Le banc : `src/presence/fakes.ts:217-252` (`parler()`) sait déjà faire parler le faux serveur « de lui-même »
  (`pourquoi`
  `p0`, ids 51, 52…) ; `src/presence/scenario.ts` décrit un scénario ; `src/presence/scenarios.test.ts:30` compte les
  scénarios (31). Les ancres de temps (`Apres`, `scenario.ts:162`) ne savent viser que la réponse à un texte envoyé, pas
  une
  parole du faux serveur. Les délais (`src/trace.ts`, `delays()`) se calculent par tour de phrase de CrOliX ; une parole
  du
  serveur sans phrase de CrOliX n'a pas de délai nommé.

**Déjà couvert par des tests, à ne pas redoubler.** Côté core : l'annonce dite, écrite seulement (appel, réglage coupé,
nuit, âge), la sourdine sans effet, l'événement rejoué, le titre rejoué comme donnée. Côté corps : une annonce dite
malgré
la sourdine et jetée par le réglage (`conversation.test.ts:1309-1329`), une annonce lue puis la liaison perdue
(`pannes.test.ts:812`).

## Les choix techniques

Chacun est un **[choix du plan]** : CrOliX le corrige à la validation.

1. **Les signaux repartent par ce qui existe déjà, plus une route.** La coupure garde sa route (`/cut`) : le corps la
   connaît, l'envoie déjà, et le core la lit autrement pour une annonce. Les trois autres signaux (commencée, finie, pas
   dite) passent par **une route nouvelle** : `POST /api/speeches/<id>/signals`. Raison : le battement de présence
   refuse
   les champs inconnus (un vieux core répondrait 400 à tout le battement) et n'a pas d'identifiant de parole ; une route
   inconnue d'un vieux core répond 404, qui se traite sans casser rien.
2. **L'identifiant d'une parole est l'`id` du message que le core écrit.** Il voyage déjà dans chaque `speech`, le corps
   l'a donc sans changement de protocole, et il est unique. Une parole n'a ni numéro de session ni identifiant propre en
   plus.
3. **Le core garde le traitement dans une table à ajout seul**, une ligne par fait, jamais modifiée. Clé : (parole,
   rang).
   L'état d'une parole est celui de son dernier fait. Forme : celle du socle § 6.3 (voir « Les faits »). Conservation :
   30 jours, comme la trace de la porte, purgés avec elle.
4. **« Commencée » est un fait, pas une transition.** L'état reste « en cours », le fait porte le délai que le corps a
   mesuré (`after_ms`, de la phrase reçue au premier son). Raison : c'est la seule mesure du premier mot que le core
   puisse lire, sans comparer deux horloges. Le corps ne date jamais ses signaux avec son heure : un délai relatif,
   c'est
   tout ce qui traverse la liaison (le socle § 6.3 interdit de ranger par l'heure).
5. **Une parole est « incertaine » 90 s après sa remise sans signal de fin.** 90 s est la durée déjà prise pour dire
   qu'un
   corps ne bat plus (battement de 30 s, trois manqués). Une annonce dite en entier prend moins de 30 s, file d'attente
   comprise. Le core regarde à son battement de 15 s, avant la lecture des abonnements, et une fois au démarrage : aucun
   minuteur neuf, et un core redémarré retrouve ses paroles « en cours ».
6. **Ce qui tranche une parole incertaine : le corps, jamais le core.** Le corps garde en mémoire les signaux qu'il n'a
   pas
   pu poser (64 au plus) et les renvoie quand la liaison revient. Un signal de fin, de coupure ou de « pas dite » reçu
   d'une parole incertaine la rend « fait » ou « retirée ». Sans rien du corps (page fermée, machine éteinte), elle
   reste
   « incertaine » : c'est la vérité, et rien ne la rejoue.
7. **« Retourne à la porte d'attention » veut dire :** pour une parole « retirée » ou « échouée », la porte relit la
   décision de l'urgence en la traitant comme une urgence que le poste ne dit pas (son choix « écrire au fil, notifier
   avec
   son »). Le fil a déjà la phrase : seule la notification du téléphone manque, et elle part. Pour que la ligne de
   notification existe encore à ce moment, **elle attend la fin de la parole** (au plus ses 90 s) au lieu de se terminer
   au
   premier battement ; une parole « faite » (dite ou coupée) la termine comme aujourd'hui, une parole « incertaine »
   aussi
   (on ne notifie pas ce qui a peut-être été entendu). Rien d'autre n'est changé dans la porte, et la décision rejouée
   est
   écrite à sa trace.
8. **Le corps n'attend jamais ses signaux.** Chaque signal part après le fait qu'il dit (premier son joué, tour fini),
   sans `await` dans le chemin de la voix, dans un tour de boucle suivant. Une erreur ou un 404 ne remonte à aucun
   écran.
   Un 404 sur la route désactive les signaux pour la session ; un échec réseau les met en attente dans le sac du choix
   6.
9. **Une coupure de liaison est un signal du corps, pas un silence.** Aujourd'hui `session.svelte.ts:335-337` arrête la
   voix et jette ce qu'elle a entendu. Pour une annonce seulement, le corps garde ce qui a été entendu et le renvoie au
   retour de la liaison (coupée) ou, si rien n'a sonné, renvoie « pas dite, liaison » (retirée). Pour les réponses
   ordinaires rien ne change (étape 2).
10. **Mesure du premier mot :** (a) un délai nommé `parole_premier_son` (de la phrase reçue au premier son, par parole
    du
    serveur) est ajouté à `delays()` ; (b) le scénario de base `urgence-dite` est joué **sur `main`, avant tout code**,
    et
    ses bornes sont écrites telles quelles (au banc exact, l'horloge est fausse : le résultat est exact, pas
    statistique) ;
    (c) le même scénario après les tâches 7 et 8 doit tenir les mêmes bornes ; (d) `urgence-signaux-lents` rejoue
    le scénario avec un faux serveur qui met 5 s à répondre aux signaux, ou jamais : mêmes bornes. (e) Facultatif, au
    desktop : le banc de la chaîne (vrai Chrome, vraie voix, le core avec un faux modèle) répète le scénario, avant puis
    après, et compare la médiane.

## La liaison entre le core et le corps

**Ce qui change** : une route ajoutée (signaux), une route de lecture ajoutée, la coupure d'une annonce qui ne réécrit
plus
son texte, un message d'annonce qui devient un traitement. Rien ne change dans le flux `/api/live` (mêmes événements,
mêmes
champs), dans le battement de présence ni dans le contrat des postes `/lun/v1`. **Pas de numéro de contrat** : la
liaison
du corps n'en a pas, et la marche est additive.

**Les signaux du corps** (corps vers core, `POST /api/speeches/<id>/signals`, corps JSON, réponse 204) :

| Signal | Corps de la requête | Quand le corps l'envoie |
| --- | --- | --- |
| commencée | `{ "kind": "started", "after_ms": 412 }` | Après le premier son joué de la parole |
| finie | `{ "kind": "ended", "after_ms": 3180 }` | Quand le dernier mot est sorti de la file, rien coupé |
| pas dite | `{ "kind": "unsaid", "reason": "reglage" }` | Quand le corps jette ou n'a pas pu dire la parole |
| coupée | (route existante) `{ "said": "Urgent : la banque" }` | « Faire taire », sourdine posée en parlant, liaison perdue |

Raisons de « pas dite », en minuscules, 24 signes au plus : `reglage` (le réglage « urgences dites » est coupé), `voix`
(la
synthèse a échoué sur toute la parole), `liaison` (la liaison s'est perdue avant le premier son). `sourdine` n'y figure
pas :
voir la question 1. Une raison inconnue d'un core ancien ou neuf est gardée telle quelle.

**Les faits d'une parole** (forme du socle § 6.3, un fait par ligne, jamais modifié) :

| Champ du socle | Pour une annonce d'urgence |
| --- | --- |
| le traitement | l'`id` du message de l'annonce |
| le rang | 1, 2, 3 : donné par le core, dans l'ordre où il reçoit |
| la sorte | « parole » |
| l'état | en cours, incertain, fait, retiré, échoué |
| la cause | « le core » pour la remise, « le corps » pour un signal, « le temps » pour l'incertain |
| l'objet | l'urgence : le poste, le titre reçu (une donnée du poste) |
| le résultat | deux lignes au plus : « dite en entier », « coupée, entendu : … », « pas dite : réglage » |
| le lien | le fait qu'un signal tardif tranche (celui de l'incertain) |
| le parent | l'événement d'urgence qui l'a fait naître |
| les deux heures | celle du core à l'écriture ; celle du corps n'existe pas (voir le choix 4) |

**Les quatre fins, ce que le core écrit** :

| Fin | Signaux reçus | Faits, dans l'ordre |
| --- | --- | --- |
| Dite en entier | commencée, finie | en cours (remise) ; en cours (commencée) ; fait « dite en entier » |
| Coupée | commencée, coupée | en cours ; en cours (commencée) ; fait « coupée, entendu : … » ; texte du fil intact |
| Écartée | pas dite, `reglage` | en cours ; retiré « pas dite : réglage » ; la porte relit, le téléphone est notifié |
| Liaison perdue | aucun, puis tardif | en cours ; incertain (90 s) ; puis fait ou retiré, selon ce que le corps renvoie |

Transitions, du socle § 6.2 : un état final ne se quitte jamais (un signal reçu après est ignoré, la réponse est 204,
rien
n'est écrit) ; « incertain » se quitte vers « fait », « retiré » ou « échoué ». Un signal rejoué (même parole, même
genre)
n'écrit rien de plus. Un signal pour une parole inconnue, ou qui n'est pas une annonce d'urgence, répond 404.

**Combinaisons de versions** (chacune a son test, tâches 4 et 8) :

| Corps | Core | Ce qui se passe |
| --- | --- | --- |
| neuf | ancien | La route de signaux répond 404 : le corps désactive ses signaux pour la session et n'affiche rien. La coupure part comme avant et réécrit le texte, comme avant. |
| ancien | neuf | Aucun signal n'arrive. Une annonce dite devient « incertaine » 90 s plus tard ; une annonce coupée devient « fait » par la route de coupure, texte intact. La ligne de notification attend 90 s de plus, sans rien envoyer. Aucune erreur. |
| neuf | neuf | Le déroulé ci-dessus. |
| neuf, cerveau seul | aucun | `Brain.speech` n'existe pas dans le cerveau local : rien ne part, rien ne change. |

## Tâches

Les tâches 1 et 2 passent en premier et en parallèle : on fige ce qui existe, puis on le change. Après elles, la chaîne
du
core (3 à 6) et la chaîne du corps (7 à 9) sont **indépendantes** : leur seul point commun est le tableau des signaux
ci-dessus. Les tâches 10 et 11 viennent après. Chaque tâche est une seule PR de son dépôt, ou un seul commit de la PR du
dépôt, au choix du relecteur.

| Tâche | Dépôt | Agent | Après |
| --- | --- | --- | --- |
| 1 Caractériser le corps et étendre le banc | lun-luxuria | `lun:testeur` | rien |
| 2 Caractériser le core | core | `lun:testeur` | rien (parallèle avec 1) |
| 3 Les faits d'une parole et leurs transitions | core | `lun:dev-core` | 2 |
| 4 La remise, la route des signaux, la coupure, la lecture | core | `lun:dev-core` | 3 |
| 5 Le balayage de l'incertain | core | `lun:dev-core` | 4 (parallèle avec 6) |
| 6 La porte relit une parole non dite | core | `lun:dev-core` | 4 (parallèle avec 5) |
| 7 Le cerveau envoie des signaux : interface, client, sac | lun-luxuria | `lun:dev-luxuria` | 1 (parallèle avec 3 à 6) |
| 8 Le corps émet ses signaux | lun-luxuria | `lun:dev-luxuria` | 7 |
| 9 Les quatre scénarios au banc | lun-luxuria | `lun:testeur` puis `lun:dev-luxuria` | 8 |
| 10 Les écrits | lun-docs | `lun:redacteur-plan` | 6 et 9 |
| 11 La mesure de clôture | les deux | `lun:testeur` | 6, 9 et 10 |

### Tâche 1. Caractériser le corps et étendre le banc (lun-luxuria, `lun:testeur`)

- [ ] **Ce qui est fait.** Aucun code de production. (a) Des tests qui figent le comportement actuel d'une annonce côté
  corps, sans redoubler `conversation.test.ts:1309-1329` ni `pannes.test.ts:812` : une annonce `p0` passe devant la
  réponse qui attend ; elle est dite sous sourdine ; elle est jetée si `speak.p0` est faux ; « Faire taire » pendant
  l'annonce envoie `cut` avec les mots entendus ; la liaison perdue pendant l'annonce arrête la voix **sans rien
  envoyer**
  (c'est le défaut connu, noté tel quel) ; un tour dit en entier ne produit **aucun** événement du haut-parleur de fin
  de
  tour (ce que la tâche 8 changera). (b) Les extensions du banc, qui ne changent aucun scénario existant : une ancre
  `{ parle: n, phrase?, ms }` à côté de `{ joue }` et `{ envoi }` (`src/presence/scenario.ts`, fonction `ancre`) ; le
  délai
  nommé `parole_premier_son` dans `src/trace.ts` (`delays()`), de la première `phrase_recue` au `premier_son` d'une même
  parole du serveur ; son rapport dans `src/presence/releve.ts`. (c) Le scénario de base `urgence-dite` joué **sur
  `main`** :
  une annonce `p0` à 1 000 ms, dite en entier ; ses bornes de `parole_premier_son` écrites telles qu'on les mesure ;
  l'attendu `premier_son` et `joue` de la parole. C'est la mesure « avant » du choix 10.
- **Fichiers :** `src/presence/scenario.ts`, `src/trace.ts`, `src/presence/releve.ts`, `src/presence/judge.ts` (ancre de
  parole), `src/presence/scenarios/urgence-dite.ts` (nouveau), `src/presence/scenarios.test.ts` (31 passe à 32), tests
  de
  `src/conversation.test.ts` et `src/speech/speaker.test.ts`, test des délais dans `src/trace.test.ts`.
- **Test écrit d'abord :** les tests de (a) et de l'ancre sont la tâche ; la mesure (c) doit passer sans aucun
  changement
  du code de production.
- **Preuve :** `npm test` et `npm run scenarios` verts dans lun-luxuria ; `npm run typecheck`, `npm run lint`.
- **Exclu :** tout changement de `conversation.ts`, `speaker.ts`, `core.ts`, `brain.ts` ; les signaux ; les trois autres
  scénarios.

### Tâche 2. Caractériser le core (`lun:testeur`)

- [ ] **Ce qui est fait.** Aucun code de production. Des tests qui figent, sur `main`, ce que le core fait d'une annonce
  d'urgence et que la marche va toucher, sans redoubler ses tests de la porte. (a) L'ordre des événements publiés : la
  phrase,
  la fin de phrase, puis le message ; l'`id` de la phrase est celui du message écrit au fil. (b) Un abonné qui arrive
  après
  ne reçoit rien (pas de rejeu). (c) **La coupure d'une annonce par le corps remplace le texte écrit** par ce qui a été
  entendu, avec « (coupée ici) » : c'est le comportement que la tâche 4 change, il est figé pour qu'on voie le
  changement.
  (d) Une urgence dite à voix haute termine sa ligne de notification au premier battement, sans rien envoyer ; une
  urgence
  écrite au fil seulement (réglage coupé) est notifiée avec son. (e) La route de présence refuse un champ inconnu (400),
  ce
  qui motive le choix 1. (f) Une annonce n'a aucune ligne de parole nulle part : rien à lire.
- **Fichiers :** à repérer par l'agent dans les dossiers de la porte, du chat, de la file de notifications et du flux ;
  la
  liste est dans l'annexe du dossier de travail du core.
- **Test écrit d'abord :** ce sont les tests. Ils doivent passer sur `main` tels quels.
- **Preuve :** la commande de tests du dépôt du core et son contrôle de types, verts, sans aucun changement de code de
  production.
- **Exclu :** toute modification de comportement ; les faits, les routes, la porte.

### Tâche 3. Les faits d'une parole et leurs transitions (core, `lun:dev-core`)

- [ ] **Ce qui est fait.** Une migration (ajoutée à la fin de la liste, sans toucher aux passées) crée la table à ajout
      seul
  des faits de parole. Un module pur écrit un fait et lit l'état d'une parole : `ouvrir` (rang 1, en cours), `signaler`
  (commencée, finie, coupée, pas dite), `balayer` (incertain), avec les transitions du socle § 6.2 et leurs refus («
  déjà
  tranché » rend sans écrire). Rejouer un signal n'écrit rien. Lecture : les faits d'une parole par rang. Aucun
  branchement :
  rien n'appelle encore ce module.
- **Test écrit d'abord :** les quatre fins en suites de signaux (tableau « Les quatre fins ») ; un état final ne se
  quitte
  pas ; l'incertain se quitte vers fait, retiré, échoué ; un signal rejoué n'écrit rien ; un signal avant l'ouverture
  est
  refusé ; une base ouverte avec les migrations d'avant monte sans perte.
- **Preuve :** les tests du module, et la suite complète du core, verts.
- **Exclu :** la route, `say`, le balayage, la porte, la coupure.

### Tâche 4. La remise, la route des signaux, la coupure, la lecture (core, `lun:dev-core`)

- [ ] **Ce qui est fait.** (a) Quand le core dit une annonce à voix haute, il ouvre la parole **après** avoir publié ses
  trois événements : l'écriture du fait n'est jamais dans le chemin de la voix. (b) `POST /api/speeches/<id>/signals`
  (le
  même jeton d'appareil que les autres routes) : 204 sur un signal valide, 404 sur une parole inconnue ou qui n'est pas
  une
  annonce d'urgence, 400 sur un corps illisible. (c) La route de coupure, pour un message qui est une annonce d'urgence
  :
  écrit le fait « coupée, entendu : … » et **ne modifie pas le texte** ; pour tout autre message, inchangée. (d)
  `GET /api/speeches/<id>` rend les faits dans l'ordre de leur rang, en lecture seule ; pas d'écran. (e) La raison
  `voix`
  donne l'état « échoué », toute autre raison « retiré ».
- **Test écrit d'abord :** le test de la tâche 2 sur la coupure est modifié et dit maintenant « texte intact » pour une
  annonce, « remplacé » pour une réponse ordinaire ; l'ordre « événements puis fait » ; un corps neuf face à un core
  sans
  la route est simulé côté corps (tâche 8) ; ici, un corps ancien qui coupe seulement via l'ancienne route donne « fait
  ».
- **Preuve :** les tests de la route, du fil (texte intact) et de la lecture ; la suite complète du core.
- **Exclu :** le balayage, la porte, la notification, tout autre motif de parole que `p0`.

### Tâche 5. Le balayage de l'incertain (core, `lun:dev-core`)

- [ ] **Ce qui est fait.** Au battement de 15 s de la file de notifications, **avant** le retour anticipé de « aucun
  abonnement », et une fois au démarrage : toute parole « en cours » depuis plus de 90 s (l'horloge du core, injectée
  dans
  les tests) devient « incertaine ». Rien n'est rejoué. Un signal tardif la tranche (tâche 3).
- **Test écrit d'abord :** horloge fausse ; 89 s : en cours ; 91 s : incertain ; un signal de fin à 200 s : fait ; un
  signal de coupure : fait ; « pas dite » : retiré ; un redémarrage à 100 s retrouve la parole et la rend incertaine ;
  aucun
  `speech` n'est republié.
- **Preuve :** tests du balayage ; suite complète du core.
- **Exclu :** la porte ; une purge (les faits suivent la purge de la trace, 30 jours, déjà branchée à la tâche 3).

### Tâche 6. La porte relit une parole non dite (core, `lun:dev-core`)

- [ ] **Ce qui est fait.** La ligne de notification d'une urgence dont la parole est « en cours » **attend** (elle ne se
  termine pas comme « dite, présence ») ; « fait » ou « incertain » la termine comme aujourd'hui ; « retiré » ou «
  échoué »
  fait relire la décision avec « le poste ne la dit pas » : la notification part avec son, une seule fois, et la trace
  de la porte garde la nouvelle décision. Le reste de la porte est inchangé : même table, mêmes entrées, rien d'autre ne
  lit les paroles.
- **Test écrit d'abord :** une urgence dite puis finie : aucune notification, ligne terminée ; une urgence dont le corps
  répond « pas dite » : exactement une notification avec son, aucune seconde au battement suivant ; vue entre-temps :
  rien
  n'est envoyé ; en pause : l'urgence passe comme aujourd'hui ; un corps ancien : la ligne attend 90 s puis se termine
  sans
  envoi ; la trace garde les deux décisions.
- **Preuve :** tests de la file et de la porte ; suite complète du core.
- **Exclu :** une parole d'un autre motif ; le choix de la porte à l'arrivée ou à l'envoi (cadrage § 7, non tranché).

### Tâche 7. Le cerveau envoie des signaux : interface, client, sac (lun-luxuria, `lun:dev-luxuria`)

- [ ] **Ce qui est fait.** `Brain` gagne `speech?(id, signal)`, **optionnel** : les faux cerveaux des tests ne changent
      pas.
  `CoreClient` (`src/core.ts`) l'implémente par la route du choix 1. Un petit module `src/speech/signals.ts` (nouveau)
  tient
  le sac : l'envoi qui ne bloque personne, 64 signaux au plus gardés en mémoire quand l'envoi échoue, le renvoi au
  retour de
  la liaison, la désactivation de la session sur un 404. Le cerveau local ne l'implémente pas.
- **Test écrit d'abord :** envoi sans attente (le signal n'est pas résolu quand l'appelant a rendu la main) ; échec
  réseau :
  gardé puis renvoyé une fois à la reprise ; 404 : plus rien n'est envoyé de la session, aucune erreur visible ; 65e
  signal : le plus ancien part du sac ; un signal rejoué n'est pas dupliqué par le corps.
- **Preuve :** `npm test`, `npm run typecheck`, `npm run lint` dans lun-luxuria.
- **Exclu :** l'appel depuis la conversation ; le haut-parleur.

### Tâche 8. Le corps émet ses signaux (lun-luxuria, `lun:dev-luxuria`)

- [ ] **Ce qui est fait.** (a) `src/speech/speaker.ts` : un événement `turn-end` quand un tour sort de la file à son
      terme,
  avec « a sonné » ou non. (b) `src/conversation.ts` : pour une parole `p0` seulement, `commencée` après le
  `first-sound`
  (avec `after_ms`), `finie` au `turn-end` qui a sonné, `pas dite` : `reglage` quand le réglage la jette, `voix` quand
  aucun morceau n'a sonné. La sourdine ne change rien (question 1). (c) Une méthode `onLink(up)` dans `Conversation`,
  appelée par `src/session.svelte.ts` à la place du `speaker.stop()` seul : pour une annonce en cours, le corps garde
  ce qui a été entendu et l'envoie à la reprise (la coupure par la route existante), ou « pas dite : liaison » s'il n'a
  rien
  dit ; les réponses ordinaires gardent le comportement actuel. (d) Chaque appel passe par le sac de la tâche 7, sans
  attente dans le chemin de la voix.
- **Test écrit d'abord :** les quatre suites de signaux ; l'ordre « le son part avant le signal » ; un 404 ne change pas
  la
  voix ; le test de caractérisation de la tâche 1 sur « un tour dit en entier ne produit aucun événement de fin » est
  mis à
  jour, avec la raison dans le message de commit ; un corps neuf face à un core qui répond 404 : voix et coupure comme
  avant.
- **Preuve :** `npm test`, `npm run scenarios` (aucun scénario existant ne bouge), `npm run typecheck`, `npm run lint`.
- **Exclu :** les motifs `reply`, `ritual`, `spontaneous` ; l'écran ; la sourdine.

### Tâche 9. Les quatre scénarios au banc (lun-luxuria, `lun:testeur` puis `lun:dev-luxuria`)

- [ ] **Ce qui est fait.** Le faux serveur du banc (`src/presence/fakes.ts`) implémente `speech` : il écrit une ligne
  `signal_recu` (`parole`, `kind`, `after_ms`, `reason`) dans le journal du joueur (nom ajouté à `BancNom`). Le scénario
  gagne `liaison: { coupee, revient? }` (le joueur appelle `onLink`) et `signaux: { reponseMs }` (le faux serveur répond
  tard, ou jamais). Quatre scénarios et une variante, avec leurs attendus : `urgence-dite` (déjà posé en tâche 1,
  complété
  de `signal_recu` commencée puis finie), `urgence-coupee` (geste « Faire taire » ancré sur la parole : `coupure_recue`
  avec
  les mots entendus, `signal_recu` commencée), `urgence-ecartee` (réglage `speak.p0` faux : `signal_recu` `pas dite`
  `reglage`, aucun `joue`), `urgence-liaison-perdue` (liaison coupée en parlant, rendue 100 s plus tard : aucun signal
  avant,
  la coupure et ce qui a été entendu après, aucune annonce rejouée), `urgence-signaux-lents` (comme `urgence-dite`, le
  serveur ne répond jamais aux signaux : `parole_premier_son` dans les mêmes bornes que `urgence-dite`).
- **Test écrit d'abord :** les attendus de chaque scénario, qui échouent avant la tâche 8 ; le test de compte passe de
  32 à 36.
- **Preuve :** `npm run scenarios` vert, rapport du banc : les cinq scénarios jugés « tenus », les 31 anciens inchangés
  ;
  `npm test`.
- **Exclu :** le niveau « chaîne » (tâche 11) ; un scénario de sourdine (question 1).

### Tâche 10. Les écrits (lun-docs, `lun:redacteur-plan`)

- [ ] **Ce qui est fait.** `docs/flux/08-presence-et-parole.md` : S8.6 (le core ne tient plus l'urgence « pour dite » :
      il
  tient une parole et ses faits), S8.7 (une urgence non dite retourne à la porte, avec son), S8.10 (inchangé : l'urgence
  se dit malgré la sourdine), S8.14 (une annonce coupée par la liaison perdue est renvoyée au retour), l'en-tête de la
  famille (« Il n'apprend jamais "dit" » n'est plus vrai) ; le diagramme de S8.6 gagne les signaux. Le dictionnaire
  gagne
  « une parole » seulement si CrOliX veut le mot fixé (question 3). La feuille de route est cochée.
- **Preuve :** `npm run check` et `npm run sync:check` dans lun-docs.
- **Exclu :** toute spec nouvelle ; la carte des flux de l'axe assistant.

### Tâche 11. La mesure de clôture (`lun:testeur`)

- [ ] **Ce qui est fait.** Le rapport des critères de fin, en un tableau : chaque case, sa commande, son résultat, la
  date et le commit. Le délai du premier mot avant (tâche 1) et après (tâche 9), au banc exact. **Facultatif, au desktop
  (Chrome, voix locale, le core avec un faux modèle) :** `urgence-dite` et `urgence-coupee` à la chaîne,
  `CHAINE_REPETITIONS`
  au moins 10, avant puis après, médiane et dispersion de `parole_premier_son`, et les faits lus par `GET
  /api/speeches/<id>`.
- **Preuve :** le rapport, joint à la PR.
- **Exclu :** toute correction (le testeur ne corrige pas) ; tout réglage de seuil.

## Questions pour CrOliX

1. **L'urgence et la sourdine.** Le cadrage veut « écartée par la sourdine : retirée, avec sa raison ». Le dictionnaire
   (« une
   urgence se dit malgré la sourdine ») et le code (porte et corps) disent le contraire, et la famille de flux 8 aussi.
   **Avis :** garder la règle actuelle. La marche prouve donc « écartée » par le réglage « urgences dites » coupé, qui
   est la
   seule façon dont un corps jette une urgence aujourd'hui, et la raison `sourdine` entre avec l'étape 4 si CrOliX
   change la
   règle. Si CrOliX veut la sourdine tout de suite, c'est une ligne du corps (`conversation.ts:172`) et un scénario de
   plus,
   mais cela défait une règle écrite au dictionnaire.
2. **Le niveau.** Avis : `niveau:critique` (liaison et type de fait neufs).
3. **Le mot « une parole ».** Il sert déjà dans le cadrage. Faut-il le fixer au dictionnaire dans cette marche, ou à
   l'étape 2
   quand il couvrira aussi les réponses ?

## Non vérifié

- **Le cadrage n'a pas été contesté par un contradicteur.** Les trois relecteurs du 30/11 ont lu une version où cet axe
  tenait en un paragraphe ; le cadrage a été écrit ensuite et validé tel quel. Ce plan ne l'a pas été non plus : il doit
  passer par le contradicteur de plans avant validation.
- Le niveau « chaîne » du banc n'a pas été relu ni lancé : on a seulement lu que le core fournit son serveur avec un
  faux
  modèle. Que ce serveur serve la route de signaux sans autre travail est une hypothèse (tâche 11, facultative).
- Le comportement des signaux avec **plusieurs onglets** ouverts sur le même core n'a pas été étudié : chaque onglet
  voit le
  flux et pourrait signaler la même parole. La règle « un signal rejoué n'écrit rien » le couvre pour un doublon, pas
  pour
  deux avis contraires (un onglet dit, l'autre jette). Le premier signal reçu l'emporte ; à confirmer.
- Le délai de 90 s est une proposition tirée de la durée d'un battement manqué ; aucune annonce réelle n'a été
  chronométrée,
  file d'attente comprise.
- Aucun test n'a été lancé pour ce plan : les « déjà couverts » viennent de la lecture des noms de tests, pas de leur
  exécution. Le total de 31 scénarios vient du test de compte.
- OpenAmika, source de la forme des signaux, n'a pas été relue pour ce plan : seul le résumé du cadrage (§ 4) est
  repris.
- Les notifications du téléphone n'ont pas été éprouvées avec un vrai abonnement : la tâche 6 se prouve sur le faux
  envoi
  des tests.
