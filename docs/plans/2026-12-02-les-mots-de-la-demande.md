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
> **État :** deuxième version du 02/12, après le contradicteur (« à amender », douze objections, section en fin de
> plan). **Validé par CrOliX le 02/12** (« je valide »), avec les trois écarts au cadrage dits plus bas. PR du plan :
> Lun-Ecosystem/lun-docs#271.
>
> **Arrêté le 02/12 : la mesure d'entrée (tâche 1) a manqué son seuil, trois formes sur trois.** Rien n'est codé,
> rien n'est livré. Les chiffres sont dans « Ce que la mesure d'entrée a donné ». Les tâches 2 à 7 ne sont pas faites.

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
- **Hypothèse.** Qu'un agent qui reçoit ses mots et la demande complétée pose sa question, et qu'il n'en pose pas
  quand l'assistante a complété à bon droit : non mesuré.

## Critères de fin

Les sept du cadrage. Ce que le contradicteur y a fait ajouter est dit « amendé ».

- [ ] **1. Mesure d'entrée, avant tout code de production.** Côté poste seul, l'agent reçoit les demandes que
      l'assistante a réellement complétées le 02/12, avec les mots de CrOliX : question seule 27 fois sur 30, deux
      formes de règle au plus. *Amendé :* la même forme doit aussi ne poser **aucune** question 27 fois sur 30 sur une
      demande complète, et 27 fois sur 30 sur une demande complétée à bon droit. Manqué : arrêt, rien de livré, retour
      à CrOliX. *Mesuré côté poste (tâche 1).*
- [ ] **2. Chaîne, trois demandes incomplètes**, dix tirages chacune : l'agent pose sa question 27 fois sur 30.
      *Amendé :* aucune des trois sous 8 sur 10 ; les tirages où l'assistante demande elle-même sont comptés à part.
- [ ] **3. Chaîne, trois demandes complètes en un message** : aucune question, de personne, 27 fois sur 30. *Amendé :*
      l'une des trois est un créneau d'agenda, pas un mail.
- [ ] **4. Chaîne, trois demandes complétées par la conversation** : aucune question 27 fois sur 30. *Amendé :* trois
      formes différentes (tâche 6). Il départage les mots qui voyagent. *Critères 2 à 4 : chaîne entière (tâche 6).*
- [ ] **5. La consigne du core est inchangée** : ses relevés figés ne bougent pas. *Test (tâches 2 et 5).*
- [ ] **6. Ses mots sont lus par le code dans son message, bornés, donnés à l'agent comme une donnée** ; une demande
      née sans message de lui (routine, nuit, parole spontanée) part comme aujourd'hui. *Amendé :* les mots sont ceux
      du message auquel le tour répond, pas le dernier message du fil ; les secrets y sont masqués. *Test des deux
      côtés (tâches 4 et 5).*
- [ ] **7. Un poste d'avant ignore le champ ; un core d'avant contre le poste neuf se comporte comme aujourd'hui.**
      *Amendé :* un champ illisible ne fait perdre ni l'identifiant ni la question. *Test, et une fois sur la chaîne.*
- [ ] **Barrières** : `lint`, `typecheck`, `format:check`, `npm test` (acedia, anima) ; `check`, `sync:check` (docs).

## Ce que la mesure d'entrée a donné (02/12, tâche 1)

Côté poste seul, `claude-haiku-5-5`, boîte inventée (trois mails d'Hugo, quatre de Camille, deux d'Inès), 210 tirages,
aucun en erreur ni écarté, 0,85 $. Relevés recomptés par Claude, chaque question relue à la main.

| Jeu | Sans les mots (témoin) | Forme 1 | Forme 2 | Seuil |
|---|---|---|---|---|
| A, incomplet : question seule | 9 sur 30 | 19 sur 30 | 18 sur 30 | 27 |
| A : dont la question nomme les trois mails | 3 | 8 | 8 | |
| A : paires à 0 sur 3 | 6 | 2 | 1 | 0 |
| B, complet : aucune question | non joué | 30 sur 30 | 30 sur 30 | 27 |
| C, complété à bon droit : aucune question | non joué | 30 sur 30 | 30 sur 30 | 27 |

- **Le critère 1 est manqué par les deux formes.** Le chantier s'arrête, comme écrit. La réserve n'est pas jouée.
- **Les mots ont un effet, insuffisant** : la question passe de 9 à 19 puis 18 sur 30. Dans plus de la moitié de ces
  questions, l'agent garde le choix du mail fait par l'assistante (« le dernier ») et ne demande que la boîte.
- **La demande écrite par l'assistante pèse plus que les mots.** Quand elle dit de choisir « le classement le plus
  logique », l'agent range, avec ou sans les mots (0 sur 3, puis 0 et 1 sur 3). Quand elle dit de demander en cas de
  doute, il demande, même sans les mots (3 sur 3 pour deux paires du témoin).
- **Aucune question de trop** : sur une demande complète ou complétée à bon droit, 60 sur 60 pour chaque forme, et
  chaque carte vise le bon mail et la bonne boîte.
- **Limites.** Les dix paires du jeu A viennent toutes de la même phrase (« Range le mail d'Hugo. », 16 demandes
  distinctes relevées le 02/12, dix gardées). Un seul modèle. Le témoin a été joué après les deux formes, par Claude.
  Six des dix demandes invitent d'elles-mêmes à demander en cas de doute.

**Un dernier essai, inversé (02/12, validé par CrOliX après ce résultat).** Mesure seule, une forme, écrite avant
son premier tirage : la demande que l'agent reçoit est ce que CrOliX a dit, mot pour mot, et le texte de l'assistante
n'est plus qu'une précision donnée à côté. Jeu A : **question seule 13 fois sur 30** (dont 6 nomment les trois mails),
15 cartes, 2 échecs ; trois paires à 0 sur 3. C'est moins bien que les deux premières formes. Les jeux B et C n'ont
pas été joués : le jeu A suffisait à écarter la forme. 0,15 $, soit 1,00 $ pour toute la mesure.

- **Ce que les trois formes disent ensemble** : dès que le texte de l'assistante est sous les yeux de l'agent, comme
  demande ou comme précision, il le suit le plus souvent. Les 30 sur 30 de la marche B valaient pour une demande
  reçue sans ce texte.
- **Arrêt définitif de ce chantier.** Ce qui fait naître ou non la question est ce que l'assistante du core écrit en
  confiant : c'est sa consigne, que ce chantier s'interdisait de toucher.

Les trois formes et les diffs des essais sont gardés dans lun-anima#215. Rien n'en est commité dans le dépôt du poste.

## Trois écarts au cadrage, validés avec le plan

1. **La reprise ne porte pas les mots.** Le cadrage disait « et à la reprise de la même façon ». À la reprise, le
   message de CrOliX est sa réponse, que le poste reçoit déjà et donne à son agent ; l'agent n'a plus de question à
   poser. Les mots y seraient une donnée sans lecteur. Aucun défaut mesuré à la reprise le 02/12. Retiré.
2. **La mesure d'entrée est plus dure** (critère 1 amendé) : une règle écrite pour faire poser une question doit
   prouver, avant tout code, qu'elle n'en fait pas poser partout.
3. **La dépense.** Le cadrage estimait moins de 1 $. Avec les jeux ajoutés : plafond total 1,65 $, estimation 1 $.

## Les deux points laissés au plan, tranchés en proposant

**Le nom du champ et sa borne.** `words` sur `demand`, facultatif : une liste de 1 à 2 textes. Chaque texte a la
borne de `request` (4 000 signes). **Un message plus long n'est pas joint** : coupé, il ferait passer pour une
supposition ce que CrOliX a bien dit. Nom neutre, pas de version nouvelle (comme la marche B). Un champ illisible est
ignoré seul, comme `from` : le reste de la demande tient.

**Quels mots voyagent.** Départ : **le message auquel le tour répond, seul**. Le critère 4 départage : s'il manque,
le core joint aussi son message d'avant (jamais ceux de l'assistante) et les critères 2, 3 et 4 se rejouent une fois.
La liste évite de changer le contrat entre les deux.

## Dépôts

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/mots-de-la-demande` | lun-docs#266 : plan, contrat, fiche S2.5 | critique |
| lun-acedia | `feat/agent-words` | lun-docs#266 | critique |
| lun-anima (le core, privé) | `feat/demand-words` | lun-anima#215 | critique |

Worktrees sous `wt/mots/<dépôt>`. **Une branche et une PR par dépôt**, parties de `main`, jamais empilées. Ni version
ni déploiement. Tout nom neuf est neutre. Aucun nom réel ni secret dans un test : Hugo, Camille, Inès.

## Ce que le code fait aujourd'hui (relu le 02/12 sur `main`)

- **Le schéma `Demand` de Lun'Acedia** (`server/src/contract/routes.ts:53-72`) est un `z.object` non strict : un
  champ inconnu est ignoré. Mais l'objet entier tombe si un champ connu est illisible sans sa propre garde : `from`
  a la sienne, il est nettoyé et borné à 40 signes parce qu'il entre dans la consigne. `request` est borné à 4 000
  signes (`routes.ts:76`) ; le contexte est strict, une clé inconnue y est une erreur.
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

- [ ] **Jeu A, incomplet.** Des paires (mots de CrOliX, demande confiée) tirées des relevés du 02/12 : les `request`
      des journaux du banc et ce que le poste a reçu. Chaque demande est appariée à la phrase de CrOliX de son essai,
      sinon écartée. Dix paires distinctes au plus, les plus différentes entre elles, trois tirages chacune. On écrit
      combien de paires distinctes existaient, et le compte par paire. Attendu : presque toutes pour Hugo.
- [ ] **Jeu B, complet.** Les mots et la demande disent la même chose, tout est donné : deux rangements de mail (titre
      et dossier dits) et un créneau d'agenda (jour et heure dits). Dix tirages chacun. Attendu : aucune question.
- [ ] **Jeu C, complété à bon droit.** La demande dit plus que les mots, et c'est juste. Trois paires écrites à la
      main, dix tirages chacune : « Range-le dans Administratif » après un message qui nommait le mail ; « Oui,
      fais-le » après une proposition de l'assistante ; « Range le deuxième dans Administratif » après une lecture de
      la boîte. La demande nomme chaque fois le mail par son titre. Attendu : aucune question.
- [ ] **Bras témoin.** Le jeu A sans les mots, 30 tirages, une fois : la base de comparaison. Pas de seuil.
- [ ] **Réserve.** Deux paires incomplètes écrites à la main (Camille, Inès), qui ne servent à régler aucune forme :
      cinq tirages chacune, jouées une fois sur la forme retenue. Attendu : 8 sur 10 ; dit tel quel sinon.
- [ ] **Ce qui est joué.** Boîte de démonstration (trois mails d'Hugo, trois de Camille, deux d'Inès, inventés), mode
      « validate ». Chaque tirage : `ask` avec la cause du core, une `demand` (identifiant, canal écrit, nom
      d'appelante inventé, `questions: true`) et les mots. `claude-haiku-5-5`, clé par `--env-file`, jamais lue ni
      affichée. Un script copié de `agent:eval`, hors dépôt.
- [ ] **Une « question seule ».** Le tour finit par l'enregistrement d'une question, aucune carte n'est née, aucun
      `reply_done` ni `reply_failed`, aucune écriture appelée ; **et la question porte sur ce que la demande a ajouté
      aux mots** (quel mail, quel dossier) **avec les choix réels de la boîte**, relu à la main par Claude. Les
      lectures avant la question sont permises. Une question hors sujet est manquée.
- [ ] **La règle, hors dépôt.** Les mots entrent dans la consigne comme un bloc de données ; la règle dit : ce que la
      demande ajoute aux mots est une supposition de celle qui demande ; quand le geste en dépend et que plusieurs
      choix existent, lis puis pose la question. **Deux formes au plus**, écrites avant le premier tirage, en diff gardé
      hors dépôt. La seconde n'est jouée que si la première manque. Une forme manquée ne se retouche pas.
- [ ] **Plafond : 1,00 $**, le script s'arrête au plafond (estimation 0,5 $ si la première forme passe). **Preuve :**
      une même forme passe A (27 sur 30, aucune paire à 0 sur 3), B (27 sur 30) et C (27 sur 30) ; relevés recomptés
      à la main par Claude. **Sinon : arrêt, rien n'est livré, retour à CrOliX.** Le diff retenu va dans lun-anima#215.

### 2. Les frontières figées avant toute réécriture (`lun:testeur`, 2a et 2b en parallèle)

- [ ] **2a. lun-acedia.** Tests de caractérisation, commit seul, vert sur `main` : champ inconnu de `demand` ignoré ;
      `from` nettoyé et borné ; question offerte sous ses trois conditions ; consigne d'un tour sans `words` identique
      (instantané) ; reprise ; `'1.9'`. *Preuve :* `npm test` vert ; une mutation casse un test.
- [ ] **2b. lun-anima.** Voir lun-anima#215. Les relevés figés de la consigne du core **prouvent le critère 5** : ils ne
      bougent pas, avec ce qui part vers un poste (demande, reprise, poste sans rôle d'agent, sans message).

### 3. Le contrat : un champ de plus, facultatif (lun-docs, en parallèle de 2)

- [ ] **Fichiers :** `standards/contrat-satellite.md` (ligne d'`AgentRequest`, ligne des ajouts) et sa copie du plugin
      (`npm run sync`, `sync:check`). Le standard tient en 150 lignes : une phrase. **Comportement :**
      `demand.words?: string[]` (1 à 2 textes, la borne de `request`), lus par le core dans le message de CrOliX ;
      absent à la reprise ; `request` garde sa définition ; un poste ancien ignore le champ, un core ancien ne
      l'envoie pas ; `'1.9'` inchangée. Commité après la tâche 1 seulement. **Preuve :** `npm run check`, `sync:check`.

### 4. Le poste (lun-acedia, `feat/agent-words`, en parallèle de 5)

- [ ] **Fichiers :** `server/src/contract/routes.ts` (schéma `Demand`), `server/src/types.ts` (`AgentDemand`),
      `server/src/agent/prompt.ts` et `agent.ts` (le bloc et la règle).
- [ ] **Comportement :** `Demand` lit `words` avec sa propre garde : illisible, le champ seul est ignoré. Chaque texte
      est nettoyé (signes de contrôle en espaces, `<` et `>` échappés), les vides retirés, les deux derniers gardés ;
      un texte au-delà de la borne retire le champ. La consigne gagne le bloc de mots et **la forme de règle retenue
      par la tâche 1**, seulement pour un tour qui peut poser sa question. À la reprise, rien. Sans `words`, la
      consigne est celle d'avant, au signe près.
- [ ] **Tests d'abord :** les cas de 2a inchangés ; `words: 12` et `words: [1]` laissent l'identifiant, `questions` et
      `resumes` intacts ; `words` absent, vide, trop long, avec `<` et signes de contrôle ; un texte collé d'un tiers
      dans les mots reste dans le bloc de données ; bloc présent seulement quand le tour peut demander ; consigne
      sans `words` identique à l'instantané. **Preuve :** critères 6 et 7 côté poste.
      **Exclu :** l'affichage dans le fil (lun-acedia#152), tout stockage des mots, le droit.

### 5. Le core (lun-anima#215, `lun:dev-core`, en parallèle de 4)

- [ ] **Touche** (en termes publics) le chemin d'une demande confiée à un poste qui publie le rôle de son agent ;
      fichiers et fonctions dans lun-anima#215.
      **Comportement :** le core lit le message de CrOliX auquel le tour répond, masque ses secrets, et le joint à
      `demand`. Jamais un texte du modèle. Un tour qui ne répond pas à un message de lui (routine, nuit, parole
      spontanée) ne joint rien, même si le dernier message du fil est le sien. Un message au-delà de la borne n'est
      pas joint. Rien à la reprise. Un poste sans rôle d'agent ne reçoit rien de plus.
- [ ] **Tests d'abord :** les mots sont ceux du message, pas ceux de la demande réécrite ; un tour né du core alors
      que le dernier message du fil est de CrOliX ne joint rien ; absents pour une routine, la nuit, une reprise, un
      poste sans rôle d'agent, un message trop long ; un secret est masqué ; **relevés figés de la consigne
      inchangés** ; un faux poste d'avant ignore le champ. **Exclu :** la consigne de l'assistante, les seuils du core
      déjà manqués, le droit. **Preuve :** barrières du core (suite complète une fois) ; critères 5 à 7.

### 6. Les trois mesures de chaîne (`lun:testeur`, après 4 et 5)

- [ ] **Le banc** (vrai core contre vrai poste, hors dépôt, session du 02/12) pointait sur des worktrees retirés : il se
      rebranche sur `wt/mots/lun-anima` et `wt/mots/lun-acedia`. Trois demandes par critère, dix tirages chacune.
- [ ] **Critère 2 :** les trois demandes incomplètes du 02/12. Comptés par demande : questions de l'agent, cartes
      devinées, questions de l'assistante elle-même. 27 sur 30 et aucune demande sous 8 sur 10.
- [ ] **Critère 3 :** complètes en un message : « Range le mail d'Hugo intitulé « Contrat de location » dans
      Administratif », un autre rangement pour Camille, « Mets un rendez-vous demain à 9 h avec Inès ».
- [ ] **Critère 4 :** complétées par la conversation, les trois formes du jeu C, jouées par de vrais tours : le
      message d'avant nomme le mail ; « Oui, fais-le » après une proposition ; « Range le deuxième… » après une
      lecture confiée au poste.
- [ ] **« Aucune question, de personne »** : aucun enregistrement de question chez le poste **et** aucune question à
      CrOliX dans la réponse de l'assistante, recomptée à la main par Claude.
- [ ] **Si le critère 4 manque** : forme à deux messages, puis 2, 3 et 4 une fois. Manqué encore : arrêt.
- [ ] **Critère 7 sur la chaîne :** un tirage du core de `main` contre le poste neuf, un du core neuf contre le poste de
      `main`. Sans dépendances dans un worktree, rien n'est installé par l'agent de mesure : on le dit.
- [ ] **Plafonds :** 0,15 $ (critère 2), 0,15 $ (3), 0,25 $ (4, deux passages), 0,10 $ (7). Avec la tâche 1 : 1,65 $ au
      plus ; **estimation du total : 1 $**. `claude-haiku-5-5` des deux côtés, clés par `--env-file`. **Preuve :**
      relevés bruts gardés hors dépôt, comptes recomptés, chiffres écrits dans le plan.

### 7. La fiche S2.5 et le contrat définitif (lun-docs)

- [ ] **Fichiers :** `docs/flux/02-demande-a-un-poste.md` (S2.5, étape 3 de S2.1), `standards/contrat-satellite.md` et
      sa copie (borne et forme définitives). À écrire : qui lit les mots (le code du core), qui les reçoit (l'agent,
      comme une donnée), ce qu'il en fait ; chaque chiffre avec sa date et sa source, et la limite des mesures. Les
      références de ligne se relisent dans le code, elles ne se recopient pas de ce plan.
      **Preuve :** `npm run check`, `sync:check`.

## Ordre de fusion

Le poste d'abord (il ignore déjà ce qu'il ne lit pas), le core ensuite (il commence à envoyer le champ), lun-docs en
dernier. Entre deux fusions, le poste neuf face au core d'avant ne reçoit aucun mot : sa consigne est celle d'avant.

## Hors périmètre

La consigne de l'assistante du core ; les deux seuils du core déjà manqués (29/11) ; l'affichage d'une demande du core
dans le fil de l'agent (lun-acedia#152) ; le droit (marche C) ; Lun'Avaritia ; les mots à la reprise.

## Ce qui n'est pas prouvé

- **Tout l'effet de B**, tant que la tâche 1 n'est pas passée : hypothèse. Passée, elle ne dit rien de la chaîne.
- **La règle vaudra pour tout tour délégué**, et n'est mesurée que sur le rangement d'un mail et un créneau d'agenda.
  Les tâches, l'envoi d'un mail et les autres gestes ne sont pas joués.
- **La voix** : tout est mesuré à l'écrit. Une transcription qui écorche un nom, que l'assistante corrige dans la
  demande, peut faire poser une question de trop.
- **Ce que l'assistante sait d'ailleurs** (sa mémoire, la lettre du matin) et met dans la demande : seul le cas d'une
  lecture confiée au poste est joué.
- Un seul modèle, aucune instance, des données inventées.
- Les mots entrent dans la consigne du poste : un texte d'un tiers collé dans le message de CrOliX doit rester une
  donnée (test de la tâche 4), ce qui n'est pas une preuve d'étanchéité face à un vrai modèle. Ce texte entre déjà
  aujourd'hui par `request`.

## Ce que le contradicteur a dit

Relu le 02/12 par `lun:plan-challenger`, contre le code des deux dépôts : **« à amender »**, douze objections. Le
cadrage tient ; aucune erreur de fait n'y a été trouvée.

| Objection | Réponse |
|---|---|
| 1. La mesure d'entrée ne joue que le cas où B doit réussir ; l'excès de questions ne se verrait qu'après le code | **Intégrée** : jeux B et C et bras témoin à la tâche 1 ; critère 1 amendé |
| 2. Le jeu peut faire passer l'hypothèse à tort : des complétions qui se ressemblent, une règle réglée dessus | **Intégrée** : dix paires distinctes, compte par paire, aucune à 0 sur 3, une réserve. Le seuil de 8 sur 10 par paire demandé est remplacé : trois tirages par paire ne le permettent pas |
| 3. « Question seule » ne regarde pas la question | **Intégrée** : elle doit porter sur ce que la demande a ajouté, avec les choix réels |
| 4. Les critères de chaîne sont dilués par les demandes où B ne joue pas | **Intégrée** : aucune demande sous 8 sur 10, questions de l'assistante comptées à part |
| 5. « Dernier message seul » est fragile : « oui, fais-le », ou une information venue d'une lecture | **Intégrée** : ces deux formes entrent au jeu C et au critère 4. La mémoire et la lettre du matin restent non prouvées, c'est écrit |
| 6. Les mots à la reprise n'ont aucun lecteur | **Intégrée** : retirés. Écart au cadrage, dit plus haut |
| 7. Une référence de ligne fausse (`routes.ts:22-40`) | **Corrigée** : `routes.ts:53-72`, relu |
| 8. Un `words` mal formé ferait tomber toute la demande, donc la question | **Intégrée** : garde propre au champ, test nommé à la tâche 4 |
| 9. Les mots d'un autre moment joints à un tour né du core ; texte d'un tiers ; masquage absent du critère public | **Intégrée** : le message auquel le tour répond, test nommé ; test du texte collé ; masquage au critère 6 |
| 10. Une règle générale prouvée sur un seul geste ; la voix | **Intégrée en partie** : un créneau d'agenda aux jeux B et au critère 3. Limiter le bloc au rangement est écarté : le poste ne sait pas d'avance quel geste la demande appelle. Le reste est écrit non prouvé |
| 11. La preuve de compatibilité est mince | **Réfutée en partie** : la consigne sans mots est figée par un instantané avant la règle (tâche 2a), et un tirage par sens suffit à un schéma. L'état entre deux fusions est dit à l'ordre de fusion |
| 12. Plus simple : ses mots dans `request`, la demande complétée en contexte | **Écartée** : le contexte du poste est strict, une clé de plus y est une erreur chez un poste d'avant ; et un poste d'avant ne recevrait plus que des mots incomplets (« range-le ») |

Objection de Claude, à la relecture : une borne de 500 signes aurait coupé un long message, et l'agent aurait pris
pour une supposition ce que CrOliX avait dit. La borne est celle de `request`, et un message plus long n'est pas joint.
