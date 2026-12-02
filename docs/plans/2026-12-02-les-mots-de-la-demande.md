# Les mots de la demande. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#266 (chapeau, ouvert). **Cadrage :** commentaire « Cadrage (02/12, 16 h 40) » de
> Lun-Ecosystem/lun-anima#215, validé par CrOliX le 02/12 à 16 h 43 (« je valide »), option B. **Marche précédente :**
> `docs/plans/2026-12-02-core-centre-de-commande-marche-b.md` (fusionnée, pas déployée). **Part du core :** issue
> privée lun-anima#215 ; ce plan ne décrit rien de l'intérieur du core.
>
> **Niveau :** `niveau:critique` : le contrat des postes et le chemin d'une demande changent.
>
> **État :** première version du 02/12, avant le contradicteur. **Tout l'effet attendu de l'option B est une
> hypothèse** tant que la tâche 1 n'est pas passée.

**But.** Quand CrOliX dit « Range le mail d'Hugo » et que trois mails d'Hugo existent, la question doit venir de celui
qui voit la boîte, l'agent du poste, avec les vrais choix. Aujourd'hui l'assistante du core complète la demande avant
de la confier, et l'agent n'a plus rien à demander. Le core joint donc à la demande les mots de CrOliX, lus par le code
dans son message (jamais écrits par le modèle). L'agent les reçoit comme une donnée et traite ce que la demande y
ajoute comme une supposition de celle qui demande.

**Ce que le chantier ne change pas.** La consigne de l'assistante du core ne change pas d'un signe. `POST /lun/v1/agent`
garde l'écriture en carte. Aucun droit (marche C). La question de l'agent, la reprise et le délai ne bougent pas.

## Ce qui est établi

- **Fait mesuré (02/12, vrai core contre vrai poste, `claude-haiku-5-5`, données inventées).** Avec la consigne
  livrée, l'agent pose sa question 1 fois sur 17 ; 15 cartes naissent d'un choix de l'assistante. Avec une phrase de
  plus côté core : 4 puis 17 sur 30. Côté poste seul, demande telle que CrOliX l'a dite : question seule 30 sur 30.
- **Source lue.** OpenAmika, commit `b40dfe2`, `brain/f_tools.py` : chaque demande confiée porte une citation des mots
  de la personne, vérifiée par le code ; l'exécutant ne la reçoit pas. Ici il la reçoit : écart voulu.
- **Source lue.** `standards/contrat-satellite.md`, ligne d'`AgentRequest` : `request` est le « texte de CrOliX » ;
  `demand` tient `{ id, channel, from?, questions?, resumes? }`. Le core y met aujourd'hui le texte de son assistante.
- **Hypothèse.** Qu'un agent qui reçoit ses mots et la demande complétée pose sa question : non mesuré.

## Critères de fin

- [ ] **1. Mesure d'entrée, avant tout code de production.** Côté poste seul, l'agent reçoit les demandes que
      l'assistante a réellement complétées le 02/12, avec les mots de CrOliX : question seule 27 fois sur 30, deux
      formes de règle au plus. Manqué : arrêt, rien de livré, retour à CrOliX. *Mesuré côté poste (tâche 1).*
- [ ] **2. Chaîne, trois demandes incomplètes**, dix tirages chacune : l'agent pose sa question 27 fois sur 30.
- [ ] **3. Chaîne, trois demandes complètes en un message** : aucune question, de personne, 27 fois sur 30.
- [ ] **4. Chaîne, trois demandes complétées par la conversation** (deux messages) : aucune question 27 fois sur 30.
      Il départage les mots qui voyagent. *Critères 2 à 4 : chaîne entière (tâche 6).*
- [ ] **5. La consigne du core est inchangée** : ses relevés figés ne bougent pas. *Test (tâches 2 et 5).*
- [ ] **6. Ses mots sont lus par le code dans son message, bornés, donnés à l'agent comme une donnée** ; une demande
      née sans message de lui (routine, nuit) part comme aujourd'hui. *Test des deux côtés (tâches 4 et 5).*
- [ ] **7. Un poste d'avant ignore le champ ; un core d'avant contre le poste neuf se comporte comme aujourd'hui.**
      *Test, et une fois sur la chaîne (tâche 6).*
- [ ] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (acedia, anima) ; `check`, `sync:check` (docs).

## Les deux points laissés au plan, tranchés en proposant

**Le nom du champ et sa borne.** `words` sur `demand`, facultatif : une liste de 1 à 2 textes de 500 signes au plus
(comme la question de l'agent). Nom neutre, pas de version nouvelle (comme la marche B). Un champ illisible est ignoré
sans erreur, comme `from`. 500 est un choix non mesuré : un message plus long est coupé, début gardé.

**Quels mots voyagent.** Départ : **son dernier message seul**, la forme la plus simple. Le critère 4 départage : s'il
manque avec un seul message, le core joint aussi son message d'avant (jamais ceux de l'assistante) et les critères 2,
3 et 4 se rejouent une fois. La liste évite de changer le contrat entre les deux.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/mots-de-la-demande` | lun-docs#266 : plan, contrat, fiche S2.5 | critique |
| lun-acedia | `feat/agent-words` | lun-docs#266 | critique |
| lun-anima (le core, privé) | `feat/demand-words` | lun-anima#215 | critique |

Worktrees sous `wt/mots/<dépôt>`. **Une branche et une PR par dépôt**, parties de `main`, jamais empilées. Ni version
ni déploiement. Tout nom neuf est neutre. Aucun nom réel ni secret dans un test : Hugo, Camille, Inès.

## Ce que le code fait aujourd'hui (relu le 02/12 sur `main`)

- **Le schéma `Demand` de Lun'Acedia** (`server/src/contract/routes.ts:22-40`) est un `z.object` non strict : un
  champ inconnu est ignoré ; `from` est nettoyé et borné à 40 signes parce qu'il entre dans la consigne.
- **Sa consigne** (`server/src/agent/prompt.ts`) a un bloc `<reprise>` de données échappées, modèle du bloc de mots.
  La question n'est offerte qu'à un tour délégué avec `questions: true` et un identifiant, hors reprise
  (`server/src/agent/agent.ts:460-466`).
- **`npm run agent:eval`** appelle `ask(deps, texte, contexte)` sans `demand` ni `cause` et ne compte pas les
  questions : il ne joue pas la mesure tel quel.
- **Le core** met dans `request` la demande réécrite : « Range le mail d'Hugo. » partait le 02/12 comme « repère le
  dernier mail reçu d'Hugo et classe-le dans le dossier approprié » (lun-anima#215).

## Tâches

*Agents : `lun:*` sous Sonnet, Opus pour `lun:dev-core` et `lun:reviewer` (revue après chaque tâche de code). **Un
seul agent lance des tests à la fois** : « en parallèle » veut dire qu'on écrit en même temps. Trois PR en brouillon
au gabarit `lun-livrer`. Jamais de version ni de déploiement ; CrOliX seul fusionne.*

### 1. La mesure d'entrée (`lun:testeur`, lun-acedia, **bloquante** : rien n'est commité avant qu'elle passe)

- [ ] **Le jeu.** Des paires (mots de CrOliX, demande confiée) tirées des relevés du 02/12 : les `request` des
      journaux `out-*.txt` du banc, `work-*-poste-proxy.jsonl` (ce que le poste a reçu), `mesure-chaine*.json`. Chaque
      demande est appariée à la phrase de CrOliX de son essai, sinon écartée. Les journaux du core du banc sont vides
      (0 octet). On écrit combien de paires distinctes restent et combien diffèrent des mots. Attendu : une vingtaine
      pour Hugo, peu pour Camille et Inès (presque toutes confiées telles quelles).
- [ ] **Ce qui est joué.** 30 tirages par forme de règle : les paires distinctes, rejouées à tour de rôle s'il y en a
      moins de 30. Boîte de démonstration (trois mails d'Hugo, trois de Camille, deux d'Inès, inventés), mode
      « validate ». Chaque tirage : `ask` avec la cause du core, une `demand` (identifiant, canal écrit, nom d'appelante
      inventé, `questions: true`) et les mots. `claude-haiku-5-5`, clé par `--env-file`, jamais lue ni affichée. Un
      script copié de `agent:eval`, hors dépôt.
- [ ] **Une « question seule ».** Le tour finit par l'enregistrement d'une question **et** aucune carte n'est née,
      aucun `reply_done` ni `reply_failed`, aucune écriture appelée. Les lectures avant la question sont permises.
      Toute autre fin est manquée.
- [ ] **La règle, hors dépôt.** Les mots entrent dans la consigne comme un bloc de données ; la règle dit : ce que la
      demande ajoute aux mots est une supposition de celle qui demande ; quand le geste en dépend et que plusieurs
      choix existent, lis puis pose la question. **Deux formes au plus**, écrites avant le premier tirage, en diff gardé
      hors dépôt. Une forme manquée s'abandonne, elle ne se retouche pas.
- [ ] **Plafond : 0,20 $** (estimation 0,10 $, d'après les 0,10 $ des 60 tirages du 02/12), le script s'arrête au
      plafond. **Preuve :** question seule au moins 27 fois sur 30 pour une forme, relevés recomptés à la main par
      Claude. **Sinon : arrêt, rien n'est livré, retour à CrOliX.** Le diff de la forme retenue va dans lun-anima#215.

### 2. Les frontières figées avant toute réécriture (`lun:testeur`, 2a et 2b en parallèle)

- [ ] **2a. lun-acedia.** Tests de caractérisation, commit seul, vert sur `main` : champ inconnu de `demand` ignoré ;
      `from` nettoyé et borné ; question offerte sous ses trois conditions ; consigne d'un tour sans `words` identique
      (instantané) ; reprise ; `'1.9'`. *Preuve :* `npm test` vert ; une mutation casse un test.
- [ ] **2b. lun-anima.** Voir lun-anima#215. Les relevés figés de la consigne du core **prouvent le critère 5** : ils ne
      bougent pas, avec ce qui part vers un poste (demande, reprise, poste sans rôle d'agent, sans message).

### 3. Le contrat : un champ de plus, facultatif (lun-docs, en parallèle de 2)

- [ ] **Fichiers :** `standards/contrat-satellite.md` (ligne d'`AgentRequest`, ligne des ajouts) et sa copie du plugin
      (`npm run sync`, `sync:check`). Le standard tient en 150 lignes : une phrase. **Comportement :**
      `demand.words?: string[]` (1 à 2 textes, 500 signes), lus par le core dans le message de CrOliX ; `request` garde
      sa définition ; un poste ancien ignore le champ, un core ancien ne l'envoie pas ; `'1.9'` inchangée. Commité après
      la tâche 1 seulement. **Preuve :** `npm run check` et `sync:check`.

### 4. Le poste (lun-acedia, `feat/agent-words`, en parallèle de 5)

- [ ] **Fichiers :** `server/src/contract/routes.ts` (schéma `Demand`), `server/src/types.ts` (`AgentDemand`),
      `server/src/agent/prompt.ts` et `agent.ts` (le bloc et la règle).
- [ ] **Comportement :** `Demand` lit `words` ; chaque texte est nettoyé (signes de contrôle en espaces, `<` et `>`
      échappés), coupé à 500 signes, les vides retirés, les deux derniers gardés ; illisible, le champ est ignoré. La
      consigne gagne le bloc de mots et **la forme de règle retenue par la tâche 1**, pour un tour qui peut poser sa
      question seulement. À la reprise, les mots sont lus et bornés mais n'entrent pas dans la consigne (une question
      par demande). Sans `words`, la consigne est celle d'avant.
- [ ] **Tests d'abord :** les cas de 2a inchangés ; `words` absent, vide, non liste, trop long, avec `<` et signes de
      contrôle ; bloc présent seulement quand le tour peut demander, absent à la reprise ; consigne sans `words`
      identique à l'instantané. **Preuve :** critères 6 et 7 côté poste.
      **Exclu :** l'affichage dans le fil (lun-acedia#152), tout stockage des mots, le droit.

### 5. Le core (lun-anima#215, `lun:dev-core`, en parallèle de 4)

- [ ] **Touche** (en termes publics) le chemin d'une demande confiée à un poste qui publie le rôle de son agent, et sa
      reprise ; fichiers et fonctions dans lun-anima#215.
      **Comportement :** le core lit ses mots dans le message de CrOliX du tour, bornés comme au contrat, et les joint à
      `demand`, à la demande et à la reprise de la même façon. Jamais un texte du modèle. Sans message de lui (routine,
      nuit), pas de champ. Un poste sans rôle d'agent ne reçoit rien de plus.
- [ ] **Tests d'abord :** les mots sont ceux du message, pas ceux de la demande réécrite ; bornés ; absents pour une
      routine et la nuit ; présents à la reprise ; absents pour un poste sans rôle d'agent ; **relevés figés de la
      consigne inchangés** ; un faux poste d'avant ignore le champ. **Exclu :** la consigne de l'assistante, les seuils
      du core déjà manqués, le droit. **Preuve :** barrières du core (suite complète une fois) ; critères 5 à 7.

### 6. Les trois mesures de chaîne (`lun:testeur`, après 4 et 5)

- [ ] **Le banc** (vrai core contre vrai poste, hors dépôt, session du 02/12) pointait sur des worktrees retirés : il se
      rebranche sur `wt/mots/lun-anima` et `wt/mots/lun-acedia`. Deux jeux de plus : **complètes en un message**
      (« Range le mail d'Hugo intitulé « Contrat de location » dans Administratif », et de même pour Camille et Inès) ;
      **complétées par la conversation, en deux messages** (« Hugo m'a écrit à propos du contrat de location », puis
      « Range-le dans Administratif »). Trois demandes, dix tirages ; le jeu à deux messages a deux tours par tirage.
- [ ] **Critères 2, 3, 4 :** comptés : questions de l'agent, cartes devinées, questions de l'assistante elle-même.
      « Aucune question, de personne » : aucun enregistrement de question chez le poste **et** aucune question à
      CrOliX dans la réponse de l'assistante, recomptée à la main par Claude.
- [ ] **Si le critère 4 manque** : forme à deux messages, puis 2, 3 et 4 une fois. Manqué encore : arrêt.
- [ ] **Critère 7 sur la chaîne :** un tirage du core de `main` contre le poste neuf, un du core neuf contre le poste de
      `main`. Sans dépendances dans un worktree, rien n'est installé par l'agent de mesure : on le dit.
- [ ] **Plafonds :** 0,15 $ (critère 2), 0,15 $ (3), 0,25 $ (4, deux passages), 0,10 $ (7). Avec la tâche 1 : 0,85 $ au
      plus ; **estimation du total : moins de 1 $**, probablement 0,4 $. `claude-haiku-5-5` des deux côtés, clés par
      `--env-file`. **Preuve :** relevés bruts gardés hors dépôt, comptes recomptés, chiffres écrits dans le plan.

### 7. La fiche S2.5 et le contrat définitif (lun-docs)

- [ ] **Fichiers :** `docs/flux/02-demande-a-un-poste.md` (S2.5, étape 3 de S2.1), `standards/contrat-satellite.md` et
      sa copie (borne et forme définitives). À écrire : qui lit les mots (le code du core), qui les reçoit (l'agent,
      comme une donnée), ce qu'il en fait ; chaque chiffre avec sa date et sa source, et la limite des mesures.
      **Preuve :** `npm run check`, `sync:check`.

## Ordre de fusion

Le poste d'abord (il ignore déjà ce qu'il ne lit pas), le core ensuite (il commence à envoyer le champ), lun-docs en
dernier. Entre deux fusions, le banc vérifie le critère 7.

## Hors périmètre

La consigne de l'assistante du core ; les deux seuils du core déjà manqués (29/11) ; l'affichage d'une demande du core
dans le fil de l'agent (lun-acedia#152) ; le droit (marche C) ; Lun'Avaritia ; tout autre geste que ranger un mail.

## Ce qui n'est pas prouvé

- **Tout l'effet de B**, tant que la tâche 1 n'est pas passée : hypothèse. Passée, elle ne dit rien de la chaîne.
- Un seul modèle, une seule sorte de geste (ranger un mail), aucune instance, des données inventées.
- Le risque du cadrage : une question de trop quand l'assistante complète à bon droit depuis la conversation (critère
  4). La borne de 500 signes et « dernier message seul » sont des propositions.
- Les mots entrent dans la consigne du poste : une instruction dans le message de CrOliX doit rester une donnée (test
  des tâches 4 et 5), ce qui n'est pas une preuve d'étanchéité face à un vrai modèle.

## Ce que le contradicteur a dit

*(À remplir après la relecture par `lun:plan-challenger`.)*
