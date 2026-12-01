# Axe présence, première marche : une annonce d'urgence de bout en bout. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#261 (« Axe présence et émotion : la parole comme traitement, les signaux du
> corps »), étape 1 de son cadrage. **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md`, sur le socle
> `docs/specs/2026-11-30-cycle-de-vie-des-traitements.md` (appelé « socle »). Ce plan ne les rouvre pas.
> **Part du core :** Lun-Ecosystem/lun-anima#202 (issue privée : ce plan n'en garde que la ligne et ce qu'un corps en
> voit).
> **PR qui livrent :** Lun-Ecosystem/lun-luxuria#117 (le corps) et Lun-Ecosystem/lun-anima#207 (le core), toutes deux
> en brouillon : elles attendent la preuve de bout en bout (voir « Ce qui reste »).
>
> **Niveau :** `niveau:critique` (validé par CrOliX le 01/12), parce que la liaison entre le core et le corps change
> et que le core garde un nouveau genre de fait.
>
> **État :** rédigé le 01/12, révisé le même jour après la contradiction (voir « Ce que le contradicteur a dit »).
> **Validé par CrOliX le 01/12.** **Exécuté le 01/12 :** le texte dit ce qui a été fait là où l'exécution s'est écartée
> du plan (voir « Ce qui reste » pour ce qui n'est pas prouvé).

**Besoin :** aujourd'hui, une annonce d'urgence part du core vers le corps, qui la dit ou la jette, et rien ne revient.
Le core ne sait ni si elle a été dite, ni coupée où, ni jetée, ni même reçue. Cette marche en fait un traitement du
core,
avec ses faits, sur les signaux du corps, sans retarder le premier mot, et sans qu'une urgence se perde.

## Critères de fin

Tous vérifiables en local, sans oreille : le banc de présence de Lun'Luxuria joue, le core se lit par ses tests et par
une
route de lecture. Aucun écran, aucun déploiement.

- [x] **Le comportement actuel est figé avant toute réécriture.** Tests de caractérisation écrits d'abord, côté corps
      (tâche 1) et côté core (lun-anima#202, tâche 1), verts sur `main`. Preuve : leur commit précède ceux qui changent
      le code.
- [x] **Dite en entier :** la parole finit « fait » au core, sur le signal de fin du corps. Preuve : scénario
      `urgence-dite`.
- [x] **Coupée :** elle finit « fait » avec ce qui a été entendu, par « Faire taire » ou par la voix de CrOliX. Son
      texte
      écrit, au fil, n'est pas modifié. Preuve : `urgence-coupee-geste`, `urgence-coupee-voix`.
- [x] **Jetée :** une urgence qui attendait derrière une réponse qu'on fait taire est rendue au core comme « pas dite »
      (retirée, avec sa raison), et le téléphone est notifié avec son. Preuve : `urgence-jetee`.
- [x] **Jamais reçue ou liaison perdue :** la parole devient « incertaine » (aucun corps abonné à la publication, flux
      fermé sans fin, ou 90 s sans signal), la porte la traite comme « pas dite » : notification avec son. Rien n'est
      rejoué. Preuve : `urgence-liaison-perdue` au banc ; le reste dans lun-anima#202.
- [x] **Plusieurs corps :** « dite » par l'un finit la parole ; « pas dite » de l'un ne la finit que si aucun autre
      corps abonné ne peut encore répondre. Preuve : test du core (lun-anima#202). **Un départ ne vaut jamais « pas
      dite » :** il rend la parole incertaine (un corps parti a pu la dire, ses signaux ne passent pas par le flux).
- [x] **Les quatre fins se lisent au core** : une route de lecture rend les faits d'une parole, dans l'ordre de leur
      rang.
- [x] **Le son part avant le signal, et un écouteur qui échoue ne bloque pas la voix.** Preuve : tests de la tâche 3.
- [x] **Compatibilité dans les deux sens** (voir « La liaison ») : un test de chaque côté. Côté corps : un 404 coupe
      les signaux de la session sans rien afficher, 410 et 401 ne coupent rien (`src/core.test.ts`). Côté core, d'après
      la PR : un corps d'avant les signaux (aucun signal) fait notifier une fois vers 90 s, et la coupure par la route
      d'aujourd'hui finit la parole sans toucher au texte du fil. Le couple réel n'est pas joué (voir la fin).
- [x] **Les écrits** : la famille de flux 8 dit ce qui est vrai après la marche ; la feuille de route dit où elle en
      est. `npm run check` vert dans lun-docs.

## Ce qui est exclu

La réponse ordinaire de Natsume et sa coupure (étape 2) ; la parole spontanée et le résultat qui revient (étape 3) ; les
modes en faits (étape 4, la sourdine n'est lue ici que comme elle existe : **elle n'écarte pas une urgence**) ;
l'émotion
(étape 5) ; la mémoire de la relation ; toute place au Journal, au panneau ou à l'écran ; la voix et la scène ; tout
déploiement, toute version. Les étapes 2 à 6 se lisent dans le cadrage, § 6. Aussi exclus : faire lire à Natsume que
l'annonce n'a pas été dite (étape 3), une mesure du délai du premier mot au desktop (voir la tâche 3 : le banc ne peut
prouver que l'absence d'attente).

## Dépôts touchés

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/axe-presence` | #261 : ce plan, la famille de flux 8, la feuille de route | critique |
| lun-luxuria | `feat/presence-parole` | #261 (tâches 1 à 4) | critique |
| lun-anima (privé) | `feat/presence-parole` | lun-anima#202 | critique |

**Lun'Anima : 5 tâches, lun-anima#202.** Une branche et une PR par dépôt, chacune partie de `main`, jamais empilées.

## Ce que le code fait aujourd'hui

Relu le 01/12 sur `main` : Lun'Luxuria `8afe402`, le core `7026439`. Ce qui existe, pas ce qu'il faut faire.

**Ce qu'un corps voit du core, pour une annonce.**

- Un poste envoie un événement « urgent ». La porte d'attention décide : dire à voix haute, écrire au fil, ou rien. Elle
  lit
  la présence, l'appel en cours, le réglage « urgences dites » (drapeau `silentAnnounce` du battement), la nuit, l'âge.
  **La sourdine n'y change rien** : une urgence « se dit malgré la sourdine » (dictionnaire).
- Quand le réglage « urgences dites » est coupé, le battement le porte et le core décide « au fil, notifié avec son » :
  il ne
  publie rien à dire. Le corps ne jette pour cette raison que dans la courte fenêtre entre le changement du réglage et
  le
  battement suivant.
- Sinon le core écrit au fil la phrase fixe « Urgent : titre. », puis publie sur `/api/live` une phrase `speech` (`why:
  p0`,
  `id` = celui du message), `speech-end`, puis `message`. **Le rappel d'agenda part avec le même motif `p0`.** Le flux
  diffuse à chaque onglet ouvert (jusqu'à 8) et ne rejoue rien : une publication sans abonné, ou pendant une reconnexion
  du
  flux, n'est reçue par personne.
- La route de coupure (`/api/threads/main/messages/<id>/cut`, `{ said }`) **remplace le texte du message par ce qui a
  été
  entendu** et ajoute « (coupée ici) » : pour une annonce, le texte écrit est modifié.
- Aucun accusé, aucune route de signaux. Le battement de présence refuse un champ qu'il ne connaît pas (400).
- Une route inconnue d'un core d'avant répond 404 avec un jeton valide et 401 avec un jeton refusé : confirmé par la
  tâche 1 du core (404 avec un jeton valide, 401 avec un jeton refusé) : un 401 ferait croire au corps que son jeton
  est refusé, d'où le choix 8.

**Lun'Luxuria, pour la même annonce.**

- `src/conversation.ts:165-182` (`onLive`) : une phrase est jetée si la sourdine est posée et que le motif n'est pas
  `p0` ;
  jetée si le réglage de son motif est coupé ; sinon donnée au haut-parleur avec le drapeau « urgente » : elle passe
  devant
  ce qui attend, derrière la phrase qui sonne (`src/speech/speaker.ts:110-120`).
- `src/conversation.ts:184-199` (`onSpeaker`) : le premier son est un événement `first-sound`. Le haut-parleur n'a aucun
  événement de fin de tour : un tour qui a tout dit sort de la file en silence (`speaker.ts:193-205`), et ses événements
  partent par un écouteur appelé sans protection.
- `src/conversation.ts:676-683` (`silence`) : « Faire taire » appelle `speaker.stop()` et `brain.cut(id, said)` **pour
  un seul
  tour**. Or `stop()` vide toute la file (`this.#turns = []`, `speaker.ts` fin) : **une urgence qui attendait derrière
  disparaît sans trace**. `src/session.svelte.ts:331-345` : la liaison perdue appelle `stop()` et jette même son
  résultat.
- La voix de CrOliX : `cutSuspended()` (`speaker.ts`) coupe les tours suspendus (une urgence suspendue comprise) et
  `conversation.ts:372-375` envoie leur `cut`. C'est une quatrième façon de couper.
- `src/brain.ts:78-93` : `Brain` n'a que `presence`, `send`, `cut`, `withdraw`, `thread`, `live`.
- Le banc : `src/presence/fakes.ts:217-252` (`parler()`) fait déjà parler le faux serveur (`pourquoi` `p0`, ids 51, 52…)
  ;
  `src/presence/scenarios.test.ts:30` compte les scénarios (31). Les ancres (`Apres`, `scenario.ts:162`) ne visent que
  la
  réponse à un texte envoyé, pas une parole du faux serveur.

**Déjà couvert par des tests, à ne pas redoubler :** une annonce dite malgré la sourdine et jetée par le réglage
(`conversation.test.ts:1309-1329`), une annonce lue puis la liaison perdue (`pannes.test.ts:812`).

## Les choix techniques

Chacun est un **[choix du plan]** : CrOliX le corrige à la validation.

1. **Les signaux repartent par ce qui existe déjà, plus une route.** La coupure garde sa route (`/cut`) : le corps
   l'envoie
   déjà, et son corps de requête strict refuse un champ de plus, donc elle ne porte pas l'onglet. Les autres signaux
   passent
   par **`POST /api/speeches/<id>/signals`** : un vieux core la répond 404, qui se traite sans rien casser.
2. **L'identifiant d'une parole est l'`id` du message que le core écrit, donné par le core, non par le corps.** Le socle
   § 6.3
   et OpenAmika donnent l'identifiant à celui qui exécute. Ici plusieurs corps reçoivent la même publication, et c'est
   le
   core qui écrit la parole : un identifiant né du corps serait en double. L'`id` voyage déjà dans chaque `speech`.
3. **Toute phrase publiée avec le motif d'urgence ouvre une parole, le rappel d'agenda compris.** Aucune parole pour une
   décision « au fil » : rien n'est publié.
4. **Plusieurs corps, une règle.** Chaque signal `commencée`, `finie`, `pas dite` porte l'identifiant de l'onglet. **«
   Dite »
   (finie ou coupée) par un corps l'emporte et finit la parole.** Un « pas dite » est un fait, et ne finit la parole que
   si
   tous les corps abonnés à la publication ont dit « pas dite ». **Exécuté :** un départ ne vaut jamais « pas dite » ;
   si les départs complètent le compte, la parole devient incertaine (un corps parti a pu la dire). Seul un corps
   compte comme abonné (le client de la dernière présence du bureau, un seul est reconnu) : le panneau du core, abonné
   au même flux, ne compte pas. La coupure n'a pas d'onglet : elle finit.
5. **« Incertain » ne perd jamais une urgence.** Une parole devient « incertaine » : à la publication si aucun corps
   n'est
   abonné ; dès que le flux de tous les corps abonnés se ferme sans signal de fin ; en filet, 90 s après la remise sans
   signal de fin (un corps vivant mais muet). 90 s est la durée déjà prise pour dire qu'un corps ne bat plus. **La porte
   traite une parole incertaine, retirée ou échouée comme « pas dite » : la notification part avec son**, même si
   deux avertissements arrivent (mieux vaut deux avertissements qu'aucun). Rien n'est rejoué.
6. **Les signaux partent une fois, sans attente, et sans mémoire.** Aucun sac, aucun renvoi différé : un signal perdu
   laisse la
   parole « incertaine », et la porte la traite comme « pas dite ». Un signal tardif la tranche (incertain vers fait ou
   retiré).
7. **Le corps rend « pas dite » pour chaque urgence qu'il jette.** `stop()` rend désormais **tous** les tours qu'il
   vide, pas
   seulement l'actuel, avec ce qui a été entendu de chacun. Pour une urgence : entendu quelque chose, la coupure par la
   route
   existante ; rien entendu, `pas dite`. Les raisons : `coupe` (« Faire taire », sourdine posée en parlant, voix de
   CrOliX),
   `liaison` (liaison perdue), `voix` (la synthèse a échoué sur toute la parole), `reglage` (fenêtre courte du réglage,
   sans scénario). Une raison inconnue est gardée telle quelle. Les réponses ordinaires gardent leur comportement (étape
   2).
8. **Une route absente coupe les signaux de la session ; rien d'autre.** Une parole inconnue ou non suivie reçoit
   **410**, au signal comme à la lecture, et ne coupe rien. **404 veut dire « core d'avant »** : seul lui coupe. Un 401 ou une erreur réseau ne coupent rien non plus et ne s'affichent pas.
9. **Le premier mot ne se mesure pas par un chiffre au banc** (l'horloge y est virtuelle : un chiffre n'y prouverait que
   l'absence d'un `await`). Il est protégé par structure : l'événement de fin de tour est émis depuis la boucle de la
   voix et
   **un écouteur qui lève ne doit jamais la bloquer** ; chaque signal part dans un tour de boucle suivant le son ; un
   test
   dit « le son part avant le signal », et un autre « un faux serveur qui ne répond jamais n'empêche aucune phrase ».
10. **Le core garde les faits d'une parole dans un magasin à ajout seul**, jamais modifié, conservé 30 jours comme
    la trace de la porte, de la forme du socle § 6.3 (voir « Les faits »). C'est le magasin des traitements que le
    core écrit lui-même, la parole d'abord. Les traitements du core de l'axe assistant (son étape 7) s'y brancheront.
    La première marche de l'axe assistant (lun-docs#260) n'en crée pas : elle garde le fait avec l'événement reçu du
    poste.
11. **« Commencée » est un fait sans changement d'état.** Il porte le délai que le corps a mesuré (`after_ms`, de la
    phrase
    reçue au premier son) : un délai relatif, jamais l'heure du corps (le socle § 6.3 range par rang, pas par heure).
    **Exécuté :** `after_ms` est un nombre de millisecondes, positif ou nul, arrondi des deux côtés (le corps envoyait
    des décimales, le core les arrondit). L'heure d'un fait est celle où le core l'apprend. Une parole « commencée »
    puis « pas dite » est permise : une annonce qui a sonné sans un mot entier reste « pas dite » (côté sûr).

## La liaison entre le core et le corps

**Ce qui change :** une route de signaux ajoutée, une route de lecture ajoutée, la coupure d'une annonce qui ne réécrit
plus
son texte, un message d'annonce qui devient une parole suivie. Rien ne change dans le flux `/api/live`, dans le
battement
ni dans le contrat des postes `/lun/v1`. **Pas de numéro de contrat** : la liaison du corps n'en a pas, et la marche est
additive.

**Les signaux du corps** (`POST /api/speeches/<id>/signals`, corps JSON, réponse 204 ; 410 si la parole est inconnue, de même à la lecture
`GET /api/speeches/<id>`, qui rend les faits dans l'ordre de leur rang) :

| Signal | Corps de la requête | Quand le corps l'envoie |
| --- | --- | --- |
| commencée | `{ "kind": "started", "tab": "…", "after_ms": 412 }` | Après le premier son de la parole |
| finie | `{ "kind": "ended", "tab": "…", "after_ms": 3180 }` | Le dernier mot est sorti de la file, rien coupé |
| pas dite | `{ "kind": "unsaid", "tab": "…", "reason": "coupe" }` | Le corps jette une urgence qui n'a rien fait entendre |
| coupée | (route `/cut` existante) `{ "said": "Urgent : la banque" }` | Une urgence qui a sonné est coupée |

Une urgence coupée l'est de quatre façons : « Faire taire », la sourdine posée pendant qu'elle parle, la voix de CrOliX
qui la suspend puis la coupe, et la liaison perdue. Les quatre rendent le même signal selon ce qui a été entendu.

**Les faits d'une parole** (forme du socle § 6.3, un fait par ligne, jamais modifié) :

| Champ du socle | Pour une annonce d'urgence |
| --- | --- |
| le traitement | `speech:<id du message>` (la route garde l'`id` du message) |
| le rang | 1, 2, 3 : donné par le core, dans l'ordre où il écrit |
| la sorte | `speech` (« parole » à l'affichage) |
| l'état | `running`, `uncertain`, `done`, `withdrawn`, `failed` (en cours, incertain, fait, retiré, échoué) |
| la cause | `core` (remise), `body` (signal), `time` ou `link` (incertain) |
| l'objet | l'urgence : le poste, le titre reçu (une donnée du poste), les corps abonnés |
| le résultat | deux lignes au plus : « dite en entier », « coupée, entendu : … », « pas dite : coupe » |
| le lien | le fait qu'un signal tardif tranche (celui de l'incertain) |
| le parent | l'événement d'urgence qui l'a fait naître |
| les deux heures | celle où le core apprend le fait ; celle du corps n'existe pas (choix 11) |

**Les fins, ce que le core écrit** :

| Fin | Ce que le corps rend | Faits, dans l'ordre |
| --- | --- | --- |
| Dite en entier | commencée, finie | en cours ; en cours (commencée) ; fait « dite en entier » |
| Coupée | commencée, `/cut` | en cours ; en cours (commencée) ; fait « coupée, entendu : … » ; texte du fil intact |
| Jetée derrière une réponse coupée | pas dite, `coupe` | en cours ; retiré « pas dite : coupe » ; notification avec son |
| Jamais reçue ou liaison perdue | rien, ou un signal tardif | en cours ; incertain ; notification avec son ; puis fait ou retiré si un signal arrive |

Les états sont en anglais dans le code, en français à l'affichage. Les raisons que le corps envoie restent `coupe`,
`liaison`, `voix`, `reglage` ; le core range « pas dite : voix » à l'état `failed` et les autres à `withdrawn`.
Une coupure où rien n'a été entendu vaut « pas dite », non « dite ».

Transitions, du socle § 6.2 : un état final ne se quitte jamais (un signal reçu après répond 204 et n'écrit rien) ;
« incertain » se quitte vers « fait », « retiré » ou « échoué ». Un signal rejoué n'écrit rien.

**Ce que le téléphone en voit (la règle visible).** Une urgence dite à voix haute ne fait taire la notification que si
elle a été entendue, c'est-à-dire finie, ou coupée après au moins un mot. Tant qu'elle se dit, elle attend au plus 90
secondes. Sinon elle est notifiée une fois, avec son. Après la mise à jour du core, une urgence arrivée juste avant peut
être notifiée une fois.

**Combinaisons de versions** (chacune a son test) :

| Corps | Core | Ce qui se passe |
| --- | --- | --- |
| neuf | d'avant | La route répond 404 (seul cas où il coupe) : le corps coupe ses signaux pour la session, sans rien afficher. La coupure part comme avant et réécrit le texte, comme avant. |
| d'avant | neuf | Aucun signal. Une annonce dite devient « incertaine » 90 s plus tard et la porte la traite comme « pas dite » : une notification en plus, sans erreur. Une coupure par la route existante finit la parole, texte intact. |
| neuf | neuf | Le déroulé ci-dessus. |
| neuf, cerveau seul | aucun | `Brain.speech` n'existe pas dans le cerveau local : rien ne part. |

## Tâches

La tâche 1 (corps) et la tâche 1 du core (dans lun-anima#202) passent d'abord et en parallèle : on fige ce qui existe,
puis on le
change. Ensuite la chaîne du core et la chaîne du corps (2 à 4) sont indépendantes : leur seul point commun est le
tableau des
signaux ci-dessus. Version réduite : le banc ne joue que ce qu'un corps peut prouver ; l'incertain et la notification se
prouvent au core.

| Tâche | Dépôt | Agent | Après |
| --- | --- | --- | --- |
| 1 Caractériser le corps, étendre le banc | lun-luxuria | `lun:testeur` | rien |
| Lun'Anima : 5 tâches, lun-anima#202 | lun-anima | `lun:testeur` puis `lun:dev-core` | sa tâche 1 en parallèle de 1 |
| 2 Le cerveau envoie des signaux sans attendre | lun-luxuria | `lun:dev-luxuria` | 1 |
| 3 Le haut-parleur rend ce qu'il jette, le corps émet | lun-luxuria | `lun:dev-luxuria` | 2 |
| 4 Les scénarios du banc | lun-luxuria | `lun:testeur` puis `lun:dev-luxuria` | 3 |
| 5 Les écrits | lun-docs | `lun:redacteur-plan` | 4 et lun-anima#202 |

### Tâche 1. Caractériser le corps et étendre le banc (lun-luxuria, `lun:testeur`)

- [x] **Ce qui est fait.** Aucun code de production. (a) Des tests qui figent le comportement actuel côté corps, sans
      redoubler
  `conversation.test.ts:1309-1329` ni `pannes.test.ts:812` : une annonce `p0` passe devant la réponse qui attend ;
  elle est dite sous sourdine ; « Faire taire » pendant l'annonce envoie `cut` avec les mots entendus, **pour un seul
  tour** ;
  « Faire taire » avec une urgence qui attend derrière **ne rend rien pour elle** (c'est le défaut connu, figé tel quel)
  ;
  la liaison perdue arrête la voix **sans rien envoyer** ; la voix de CrOliX (`cutSuspended`) envoie le `cut` d'une
  urgence
  suspendue ; un tour dit en entier ne produit **aucun** événement de fin de tour. (b) Un test à `src/core.test.ts` :
  une
  route inconnue qui répond 404, puis 401, ne change pas ce que fait `CoreClient` aujourd'hui (documente l'hypothèse du
  choix 8). (c) Les extensions du banc, qui ne changent aucun scénario existant : une ancre `{ parle: n, phrase?, ms }`
  à côté
  de `{ joue }` et `{ envoi }` (`src/presence/scenario.ts`, fonction `ancre`). (d) Le scénario de base `urgence-dite`,
  joué
  **sur `main`** : une annonce `p0` à 1 000 ms dite en entier ; les attendus `joue` et `premier_son` de la parole.
- **Fichiers :** `src/conversation.test.ts`, `src/speech/speaker.test.ts`, `src/core.test.ts`,
  `src/presence/scenario.ts`,
  `src/presence/judge.ts` (ancre de parole), `src/presence/scenarios/urgence-dite.ts` (nouveau), `scenarios.test.ts` (31
  à 32).
- **Test écrit d'abord :** ce sont les tests ; ils passent sans aucun changement du code de production.
- **Preuve :** `npm test`, `npm run scenarios`, `npm run typecheck`, `npm run lint` dans lun-luxuria.
- **Exclu :** tout changement de `conversation.ts`, `speaker.ts`, `core.ts`, `brain.ts` ; les signaux ; les autres
  scénarios.

### Lun'Anima : 5 tâches, lun-anima#202

- [x] **Fait, PR Lun-Ecosystem/lun-anima#207 (brouillon).** Caractériser (dont la réponse d'un core d'avant sur une route inconnue), le magasin de faits et ses transitions,
      la
  remise et les routes, l'incertain, la porte qui relit une parole non dite. Le détail est dans l'issue privée. Ce qu'un
  corps
  en attend est fixé dans « La liaison » ci-dessus ; une tâche du corps ne dépend d'aucune autre du core.
  Livré : les deux routes (signaux, lecture), la règle visible et le filet des 90 secondes. Tranché en route : un
  départ ne vaut jamais « pas dite », et « commencée » puis « pas dite » est permis.

### Tâche 2. Le cerveau envoie des signaux sans attendre (lun-luxuria, `lun:dev-luxuria`)

- [x] **Ce qui est fait.** `Brain` gagne `speech?(id, signal)`, **optionnel** : les faux cerveaux des tests ne changent
      pas.
  `CoreClient` (`src/core.ts`) l'implémente par la route du choix 1, avec l'onglet (`TAB`, `src/core.ts:14`). L'envoi ne
  retient personne : il rend la main tout de suite et avale ses erreurs. **Seul un 404 sur la route désactive les
  signaux de
  la session** (choix 8) ; 410, 401, erreur réseau : rien, et rien à l'écran. Le cerveau local ne l'implémente pas.
- **Test écrit d'abord :** l'envoi ne retient pas l'appelant ; 404 : plus rien n'est envoyé de la session, aucune erreur
  visible ; 410 : on continue d'envoyer ; 401 : rien ne coupe, le jeton n'est pas oublié par ce chemin ; erreur réseau :
  perdu,
  une seule fois, sans nouvelle tentative.
- **Preuve :** `npm test`, `npm run typecheck`, `npm run lint`.
- **Exclu :** l'appel depuis la conversation ; le haut-parleur ; toute mémoire de signaux.

### Tâche 3. Le haut-parleur rend ce qu'il jette, le corps émet (lun-luxuria, `lun:dev-luxuria`)

- [x] **Ce qui est fait.** (a) `src/speech/speaker.ts` : `stop()` rend **tous** les tours qu'il vide (id, entendu,
      urgent ou
  non), et un événement `turn-end` est émis quand un tour sort de la file à son terme (a sonné ou non), **depuis la
  boucle de la
  voix, derrière une protection : un écouteur qui lève ne bloque ni la file ni la phrase suivante.** (b)
  `src/conversation.ts`,
  pour une parole `p0` seulement : `commencée` après le `first-sound` ; `finie` au `turn-end` qui a sonné ; pour chaque
  urgence jetée par `stop()` ou coupée par `cutSuspended()` : `cut` si quelque chose a été entendu, sinon `pas dite`
  avec la
  raison (`coupe`) ; `pas dite` `reglage` quand le réglage la jette, `voix` quand aucun morceau n'a sonné. La sourdine
  ne
  change rien. (c) `onLink(up)` dans `Conversation`, appelé par `src/session.svelte.ts` à la place du `speaker.stop()`
  seul :
  le résultat de `stop()` est lu une fois, les urgences jetées partent par les signaux, **sans attente et sans mémoire**
  (la
  raison est `liaison`). Les réponses ordinaires gardent leur comportement actuel.
- **Test écrit d'abord :** une suite de signaux par fin du tableau ; « le son part avant le signal » ; un faux cerveau
  dont
  `speech` ne répond jamais n'empêche aucune phrase ; un écouteur de `turn-end` qui lève : la phrase suivante sonne
  quand même ;
  « Faire taire » avec une urgence derrière : `pas dite` `coupe` pour elle ; la voix de CrOliX qui coupe une urgence
  suspendue ;
  le test de la tâche 1 sur l'événement de fin est mis à jour, avec la raison dans le message de commit ; un cerveau
  sans
  `speech` ne change rien.
- **Preuve :** `npm test`, `npm run scenarios` (aucun scénario existant ne bouge), `npm run typecheck`, `npm run lint`.
- **Exclu :** les motifs `reply`, `ritual`, `spontaneous` ; l'écran ; la sourdine ; toute mesure chiffrée du premier
  mot.

### Tâche 4. Les scénarios du banc (lun-luxuria, `lun:testeur` puis `lun:dev-luxuria`)

- [x] **Ce qui est fait.** Le faux serveur du banc (`src/presence/fakes.ts`) implémente `speech` : il écrit une ligne
  `signal_recu` (`reponse`, `kind`, puis `apres_ms` ou `reason`) dans le journal du joueur, ou `signal_refuse`
  (`reponse`, `kind`, `raison` : `after_ms` ou `reason`) quand le signal est mal formé, aussi strict que le vrai
  serveur sur la forme. Le scénario gagne `liaison` et le joueur écrit une ligne `liaison` (`etape` : `perdue` ou
  `revenue`). Le scénario gagne
  `liaison: { coupee, revient? }` (le joueur appelle `onLink`). Cinq scénarios, quatre fins : `urgence-dite` (posé en
  tâche 1,
  complété de `signal_recu` commencée puis finie), `urgence-coupee-geste` (« Faire taire » ancré sur la parole :
  `coupure_recue` avec les mots entendus, aucun `signal_recu` `pas dite`), `urgence-coupee-voix` (la voix de CrOliX
  suspend
  puis coupe l'annonce, sur le modèle de `arrete-net` : `coupure_recue`), `urgence-jetee` (une réponse sonne, l'annonce
  arrive
  derrière, « Faire taire » : `coupure_recue` de la réponse, `signal_recu` `pas dite` `coupe` de l'annonce, aucun `joue`
  de
  l'annonce), `urgence-liaison-perdue` (liaison coupée pendant l'annonce puis rendue : le signal part **une fois**,
  aucune
  annonce n'est rejouée au retour).
- **Test écrit d'abord :** les attendus de chaque scénario, qui échouent avant la tâche 3 ; le test de compte passe de
  32 à 36.
- **Preuve :** `npm run scenarios` vert, rapport du banc : les cinq scénarios jugés « tenus », les 31 anciens inchangés.
- **Exclu :** le niveau « chaîne » ; un scénario de sourdine ; un scénario de signaux lents (retiré, voir choix 9).

### Tâche 5. Les écrits (lun-docs, `lun:redacteur-plan`)

- [x] **Ce plan dit ce qui a été fait** (01/12) : les PR qui livrent, les cases prouvées, les écarts d'exécution.
  Le reste de la tâche attend la preuve de bout en bout (voir « Ce qui reste »).

- [x] **Ce qui est fait** (01/12, après la preuve de bout en bout). `docs/flux/08-presence-et-parole.md` : S8.6 (le
      core ne tient plus l'urgence « pour dite » : il tient une parole et ses faits ; les signaux du corps ; la
      preuve), S8.7 (une urgence qui n'a pas été dite est notifiée avec son, les 90 secondes, un corps d'avant), S8.9,
      S8.10, S8.11, S8.12 (la coupure d'une annonce, ce qu'elle rend au core) et S8.14 (l'annonce coupée par la
      liaison perdue est signalée une fois, rien n'est rejoué), l'en-tête (« Il n'apprend jamais "dit" » n'est plus
      vrai pour une annonce) et une note sur ce qui n'est pas encore sur `main`. La feuille de route le dit au
      paragraphe « Avec le desktop » (rien n'y était à cocher).
- **Preuve :** `npm run check` et `npm run sync:check` dans lun-docs.
- **Exclu :** toute spec nouvelle ; le mot « une parole » au dictionnaire (question 2).

## Ce que le contradicteur a dit

Un contradicteur (`lun:plan-challenger`, 01/12) a attaqué la première version de ce plan : quatre objections
bloquantes (lignes 1 à 6 de la table), huit sérieuses. Claude a relu les bloquantes dans le code avant de les
retenir. Chaque suite est **intégrée** (où) ou **réfutée** (pourquoi).

| # | Objection | Suite |
| --- | --- | --- |
| 1 | Le plan public décrivait l'intérieur du core (tables, fonctions, file) | Intégrée : le plan n'en garde que « Lun'Anima : 5 tâches, lun-anima#202 » ; le détail est dans l'issue privée (`standards/securite.md`) |
| 2 | La quatrième fin « écartée par le réglage » est fausse : le core ne publie rien quand le réglage est coupé | Intégrée : critère « jetée », choix 7, scénario `urgence-jetee` ; le réglage reste une ligne, sans scénario |
| 3 | « Faire taire » et la liaison perdue jettent des urgences sans trace ; une publication peut n'être reçue par personne | Intégrée : choix 5 et 7 (le corps rend « pas dite », le core note l'absence de corps) |
| 4 | Le rappel d'agenda part avec le même motif et doit ouvrir une parole | Intégrée : choix 3 |
| 5 | Une réponse inconnue peut couper les signaux à tort ; 404 ou 401 d'un core d'avant ? | Intégrée : choix 8 (seule la route absente coupe), vérifiée par la tâche 1 du core |
| 6 | Plusieurs corps : le flux diffuse à chaque onglet | Intégrée : choix 2 et 4 (une règle, testée au core) |
| 7 | « Incertain » perd une urgence ; le sac de signaux est du poids mort | Intégrée : choix 5 et 6 (la porte la traite comme « pas dite », le sac est retiré) |
| 8 | « Retourne à la porte » change la porte et la file, pas seulement une lecture | Intégrée : dit tel quel dans l'issue privée ; seule la file notifie, jamais la route des signaux |
| 9 | La voix de CrOliX est une quatrième façon de couper | Intégrée : tableau des signaux, tâche 3, scénario `urgence-coupee-voix` |
| 10 | Le délai du premier mot ne se prouve pas par un chiffre sur une horloge virtuelle | Intégrée : choix 9, scénario de signaux lents et mesure du desktop retirés |
| 11 | Un seul magasin de faits au core, partagé avec l'axe assistant | Intégrée, précisée : choix 10 (un magasin des traitements du core, que l'axe assistant rejoindra à son étape 7) |
| 12 | OpenAmika n'a pas le signal de voix finie dans `brain/PROTOCOL.md` | **Réfutée en partie :** il existe : `docs/ARCHITECTURE.md:97` (`message/inject/protect/commit/speech_done`, entre le cerveau et la voix). Reste vrai : OpenAmika n'a **pas** de « pas dite » envoyé au cerveau ; ce signal est notre ajout, justifié par le choix 5 |

## Questions pour CrOliX

**Le 01/12, CrOliX a validé ce plan, son niveau et les recommandations ci-dessous** (« Je valide »).

1. **Une urgence incertaine est notifiée avec son, même si elle a peut-être été entendue.** Avis : oui (mieux vaut deux
   avertissements qu'aucun), conforme au cadrage (« une urgence qui n'a pas pu être dite ne se perd pas »). Change ce
   que fait
   le téléphone.
2. **Le mot « une parole » au dictionnaire** dans cette marche, ou à l'étape 2. Avis : à l'étape 2 (il couvrira les
   réponses).
3. **Le niveau.** Avis : `niveau:critique`.
4. **« Faire taire » pendant une réponse, quand une urgence attend derrière.** Aujourd'hui l'urgence est jetée sans
   trace, alors que la voix de CrOliX qui coupe une réponse la laisse passer. Ce plan garde le geste tel quel et y
   ajoute la trace et la notification avec son (critère « Jetée »). L'autre voie : « Faire taire » épargne une
   urgence qui n'a pas commencé, et elle se dit aussitôt. Avis : garder le geste tel quel dans cette marche (elle ne
   change pas ce que la voix fait, elle le fait savoir), et trancher l'autre voie à l'étape 2, avec les coupures.

## Non vérifié

- Le cadrage et ce plan n'ont pas été contestés **avant** la première rédaction ; la contradiction du 01/12 a porté sur
  la
  première version du plan. Cette version révisée n'a pas été recontestée.
- La table du contradicteur regroupe ses douze objections ; son rapport entier, qui cite le core, reste hors de ce
  dépôt.
- Aucun test n'a été lancé pour ce plan : les « déjà couverts » viennent des noms de tests. Les cases cochées plus
  haut reposent sur les tests et le banc de chaque PR (le côté core d'après sa PR, non relancé ici).
- Ce qu'un core d'avant répond sur une route inconnue (404, 401) est figé par un test du core avant le changement ;
  le couple réel n'est pas joué.
- Les 90 s ne sont pas chronométrées sur une vraie annonce, file d'attente comprise (la preuve du 01/12 a joué le
  cas d'un corps d'avant les signaux, sans en mesurer la durée sur le desktop).
- **La preuve de bout en bout ne couvre pas** : le vrai son, le vrai moteur de voix et la vraie fenêtre ; l'envoi réel
  d'une notification au téléphone ; plusieurs corps à la fois ; le redémarrage du core en pleine parole. Ses scripts
  sont hors dépôt : le résultat se lit ici, sans pouvoir être rejoué depuis ce dépôt.
- Le côté core de la fiche de flux (la règle visible, le filet des 90 s, le texte du fil laissé intact) repose sur la
  preuve du 01/12 et sur la PR du core, que ce dépôt public ne montre pas : non relu dans son code ici.
- Le niveau « chaîne » du banc n'a pas été relu ni lancé : le plan ne le demande plus.
- OpenAmika : seuls `docs/ARCHITECTURE.md:97` et le résumé du cadrage ont été relus pour ce plan, pas ses tests.

## Ce qui reste

Les deux PR sont en brouillon : la preuve de bout en bout est faite ; elles attendent l'écoute sur le desktop.

- [x] **La preuve de bout en bout**, le vrai corps contre le vrai core, jouée le 01/12 puis rejouée par la session qui
      pilote (deux exécutions, code de sortie 0).
  - **Montage :** le vrai code du corps (son client du core, son haut-parleur, sa conversation) dans Node, seul le son
    est faux. En face, le vrai core lancé en local, en processus à part, sur une base neuve. Côté core, seuls le
    modèle, le poste (un faux poste qui sert une urgence par le contrat) et l'envoi des notifications (un récepteur
    local qui les compte) sont faux.
  - **Treize cas, tous conformes** (entre parenthèses, le nombre de notifications) : dite en entier (aucune) ; coupée
    après quelques mots, par « Faire taire » et par la voix (aucune, le texte du fil intact) ; « Faire taire » avant le
    premier mot (une, avec son) ; jetée derrière une réponse qu'on fait taire (une) ; liaison tombée après des mots
    puis revenue (aucune : la coupure tranche) ; liaison tombée avant le premier mot (une) ; corps parti, flux fermé
    (une) ; aucun corps abonné (une) ; un corps d'avant les signaux (une seule, à 90 secondes) ; le panneau du core
    ouvert à côté (ne compte pas comme un corps) ; un « fini » qui arrive après la notification (pas de seconde
    notification, la parole est tranchée « dite ») ; réglage coupé (une) ; voix en échec (une).
  - **Le format :** les 17 signaux envoyés par le vrai corps sont tous acceptés par le vrai core, aucun refus.
  - **Une course, du côté sûr** (une notification de trop, jamais une de moins) : quand la liaison tombe après quelques
    mots puis revient, la parole est un court instant « incertaine » avant d'être tranchée « dite ». Notée dans
    lun-anima#206.
  - **Rejouable sur le poste de développement, hors dépôt :** les scripts de la preuve ne sont dans aucun dépôt (dossier
    de travail de la session).
- [ ] **L'écoute sur le desktop** : rien n'a été entendu. Le premier mot n'y a pas été mesuré (choix 9).
- [x] **Les écrits** : la famille de flux 8 (`docs/flux/08-presence-et-parole.md`) et la feuille de route (tâche 5).
- **Les issues ouvertes en route :** lun-anima#204, lun-anima#206, lun-luxuria#115, lun-luxuria#116.
