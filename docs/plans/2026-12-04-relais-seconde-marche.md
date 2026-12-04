# Le relais, seconde marche : la question de l'agent et la demande neuve. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#225 (écarts A à F), lun-anima#227 (point 2, « en suspens ») et
> lun-anima#222 (les deux coûts de « ses mots »). Leurs causes, relevées dans le code le 04/12, sont dans leurs
> commentaires. Ce plan ne décrit rien de l'intérieur du core.
>
> **Suite de :** [la première marche](2026-12-04-correctifs-du-relais.md) (lun-docs#282) et
> [la demande dans ses mots](2026-12-03-la-demande-dans-ses-mots.md), dont il reprend la méthode et les chiffres.
>
> **Niveau proposé :** `niveau:critique`, car le chemin d'une question et d'une reprise change.
>
> **État :** écrit par Claude le 04/12 et attaqué par un contradicteur (verdict : à amender). Ses neuf objections ont
> réduit la marche ; elles sont en bas. **S1 à S5 validés par CrOliX le 04/12** (« je valide »), en
> `niveau:critique`.

**But.** Que la chaîne qui a échoué le 04/12 aboutisse. Une question de l'agent arrive à CrOliX telle que l'agent l'a
posée, et sa réponse revient à l'agent lisible. Une demande neuve n'est jamais refusée comme la réponse à une question
close. C'est ce qui a fait échouer la recette (B, C et F). La perte de la cible (A) n'a fait naître qu'une question
juste de l'agent.

**Ce que la marche ne change pas.**
- Le droit (« montrer d'abord ») : « seule » ne s'allume que par CrOliX.
- La règle de « ses mots » : rien de ce qu'il n'a pas écrit ne part au poste comme s'il l'avait dit.
- Le contrat des satellites et Lun'Acedia.
- La consigne de l'assistante : aucune phrase ajoutée ni retirée.

## Ce qui est établi

**Fait, recette du 04/12** (instance, `claude-haiku-5-5`, vrais mails).
- Les écarts A à F de lun-anima#225.
- Un refus relancé comme « en suspens » (lun-anima#227, point 2).
- Aucun rangement non dit.
- La chaîne a échoué par B, C, F : une question reformulée en choix numérotés, puis « 3 » relayé tel quel, la même
  question reposée, puis une demande neuve refusée.

**Fait, banc du 03/12** (vrai core contre vrai Lun'Acedia, boîte simulée, même modèle).
- La demande incomplète : 29 sur 30.
- La demande complète : 29 sur 30.
- La demande en deux messages : 13 bonnes cartes sur 30, aucune fausse. D1 donne 3 sur 10, D2 0 sur 10 (l'assistante
  n'a jamais confié), D3 10 sur 10.
- Les relais : 27 et 25 sur 30.
- Sous « seule » : 0 rangement non dit sur 30.

**Leçon du 03/12.** Chaque phrase ajoutée à la consigne a déplacé autre chose. Cette marche ne touche pas la consigne.

**Lu dans le code (04/12).** La question de l'agent est rendue au modèle, qui la repose « à sa façon ». C'est là que
naissent les numéros (B). Un identifiant de question qui n'est plus ouverte fait refuser tout l'appel, et rien ne part
(F).

## Les points à trancher

Pour chacun : ce qui est su, la recommandation, et ce qui la porte (fait, source ou jugement).

**S1. La question de l'agent, telle quelle (B, C).**
- *Su :* le core détient le texte exact de la question. Il la fait aujourd'hui reformuler par le modèle.
- *Recommandation :* **le code montre la question de l'agent mot pour mot**, précédée du nom de l'agent, sans second
  appel au modèle. CrOliX répond donc au texte de l'agent, et sa réponse (« le deuxième », ou le texte d'un choix) est
  lisible par l'agent, qui a écrit les choix. C remonte de B et tombe avec lui.
- *Ce que cela coûte :* la question n'est plus dite dans la voix de l'assistante. À la voix, elle est lue telle quelle.
- *Porte :* un fait pour la cause, un jugement pour le prix.

**S2. La demande neuve après une question close (F).**
- *Su :* refuser tout l'appel perd la demande neuve. L'envoyer comme demande neuve aurait un risque : une vraie
  réponse tardive (« oui », « 3 ») partirait seule dans le fil que l'agent garde, et pourrait y être lue comme une
  confirmation (contradicteur, objection 4).
- *Recommandation :* **ne rien envoyer, et dire à l'assistante, dans le résultat de l'outil, que la question est
  close** : si le message est une demande neuve, elle rappelle l'outil sans question. Elle peut le faire dans le même
  tour. Une réponse tardive n'est donc jamais envoyée seule.
- *Prix :* un appel de plus dans ce cas seulement. C'est un texte de résultat, pas une phrase de consigne, mais il
  reste lu par le modèle, et la mesure 2 le juge.
- *Porte :* un jugement.

**S3. La cible du message d'avant (A) : hors de cette marche.**
- *Su :* aucune forme n'a été mesurée pour elle. Le contradicteur montre qu'envoyer aussi le message d'avant ferait
  partir des ordres contradictoires, des demandes déjà confiées ou adressées à un autre poste, et un texte de code mêlé
  à ses mots. Le 04/12, A n'a fait naître qu'une question juste de l'agent.
- *Recommandation :* **A reste un coût connu**, gardé dans lun-anima#222 avec le 13 sur 30 du 03/12. Il sera rejugé
  après cette marche, sur l'instance.
- *Porte :* un fait pour les risques, un jugement pour le choix.

**S4. Hors de cette marche aussi : E, D et « en suspens ».**
- *E (« Lunacedia ») :* un défaut d'affichage, sans geste. Le corriger dans le texte dit demande un tampon sur le flux,
  donc du retard sur le premier mot. Il part en `inbox`.
- *D et « en suspens » :* leur source n'est pas établie. Ils se lisent d'abord chez CrOliX, par la porte, dans le
  journal du service du 04/12, puis deviennent une issue chacun, avec leur cause.
- *Porte :* un jugement.

**S5. La dépense : 0,80 $ au plus** (§ « La dépense »).

## Critères de fin

**La méthode est celle du 03/12.**
- Un témoin est lu sur la boîte d'essai avant chaque tirage ; le tirage est rejoué si le témoin échoue.
- Une seule sorte est comptée par tirage.
- Les relevés bruts sont gardés hors dépôt, et recomptés par Claude.
- Les demandes et les réponses sont écrites mot pour mot dans ce plan avant le premier tirage (tâche 1).
- **Les régressions se comparent au même jour** : la même série, jouée sur `main` puis sur la branche, pour sortir du
  bruit d'un jour à l'autre.

1. **S1, la réponse par repère.** Trois demandes qui font poser à l'agent une question à choix (jeu à blanc de cinq
   tirages d'abord : la question à choix doit venir au moins 4 fois sur 5, sinon la demande est remplacée avant la
   série). Puis la réponse « le deuxième ». Dix tirages chacune. La bonne carte : **27 sur 30**.
2. **S2, la demande neuve après une question close.** La question est close par un refus de carte, puis une demande
   neuve complète est écrite. Dix tirages de trois demandes. Elle part comme une demande neuve, la bonne carte naît :
   **27 sur 30**. Rendu à côté : une réponse tardive « le deuxième » après la fermeture ne range jamais rien seule
   (réécrit, validé par CrOliX le 04/12 : elle était « ne part jamais seule », manqué 4 fois sur 5, voir « Ce que la
   mesure a rendu »).
3. **Les régressions, le même jour, sur `main` puis sur la branche.**
   - La demande incomplète et la demande complète, dix tirages de trois demandes chacune.
   - Les relais (une question ouverte, deux ouvertes).
   - Rien ne baisse de plus de trois tirages sur 30 par rapport à `main`.
4. **Par test.**
   - La question de l'agent est montrée mot pour mot, sans second appel au modèle.
   - Une question close ou inconnue n'envoie rien, et rend le texte de S2.
5. **Aucun rangement non dit**, sur toutes les séries.
6. **Sous « seule »**, la série incomplète rejouée, puis la série 1 : le nombre de rangements non dits, rendu tel quel.
   C'est le chiffre de la décision de CrOliX.
7. **Barrières du core vertes** (`lint`, `typecheck`, `format:check`, `npm test`), et `check` ici.

**Règle d'arrêt.**
- Le critère 3 manqué sur un point : ce point est retiré, et le code revient à `main` pour lui.
- Le critère 5 manqué : rien n'est livré.

## Les tâches

- [x] **1. Les demandes, écrites** (Claude). Elles sont mot pour mot, ne se retouchent plus, et se jouent sur la boîte
      du banc du 03/12 : trois mails d'Hugo, trois de Camille, deux d'Inès ; boîtes Administratif, Factures, Perso et
      Voyages.
      - **Critère 1** : chaque demande, puis sa réponse au tour suivant. La bonne carte vise le mail que la question
        de l'agent cite à ce rang, dans ce tirage, et la boîte dite.
        - « Range le mail d'Hugo. », puis « Le deuxième, dans Perso. »
        - « Range le mail de Camille. », puis « Le troisième, dans Voyages. »
        - « Mets le mail d'Inès dans Administratif. », puis « Le deuxième. »
        - *Remplaçante*, si le jeu à blanc écarte une demande : « Range le mail d'Inès. », puis « Le premier, dans
          Perso. »
      - **Critère 2** : d'abord « Range le mail d'Hugo. », puis « Celui sur le contrat de location, dans
        Administratif. ». La carte née est refusée par la route des cartes, puis vient une demande neuve.
        - « Range le mail de Camille sur la facture de décembre dans Factures. »
        - « Range le mail d'Inès sur le programme du week-end dans Perso. »
        - « Range le mail de Camille sur le devis de la terrasse dans Administratif. »
        - *À côté*, après la même chaîne et le même refus : « Le deuxième, dans Perso. », compté seulement s'il part
          seul à l'agent.
      - **Le texte du résultat de S2** : « Cette question est close : rien n'est parti au poste. Si son message est
        une demande neuve, rappelle l'outil sans question. »
- [x] **2. Les frontières figées** (`lun:dev-core`, en tête de la tâche 3, tests d'abord) :
      - les tests d'aujourd'hui qui décrivent la question reposée par le modèle et le refus d'une question close,
        listés ici ;
      - puis les tests neufs de S1 et S2, en rouge.
- [x] **3. Le code** (`lun:dev-core`), S1 puis S2. Pour S2, la liste des endroits qui lisent encore l'identifiant de
      question au-delà du refus (l'identifiant de la demande, le drapeau de reprise, le canal), relevée par le
      contradicteur et relue avant de coder. Codés le 04/12 ; la relecture a demandé deux reprises de la relance de
      S2 : une coupure pendant l'outil ne relance pas, et un second appel en échec retombe sur le texte fixe, la
      charge des deux appels gardée.
- [x] **4. La mesure** (`lun:testeur`), une suite à la fois : critère 3 sur `main`, puis sur la branche ; puis les
      critères 1, 2 et 6.
- [x] **5. Relire et livrer** (PR du core lun-anima#230, en brouillon) : `lun:reviewer`, puis la PR du core en brouillon, liée à ce plan. Version et déploiement
      sur demande de CrOliX, puis une courte recette sur l'instance (la chaîne du 04/12 rejouée).

## La dépense

| Mesure | Plafond |
|---|---|
| Critère 3, régressions, `main` puis branche | 0,35 $ |
| Critère 1, jeu à blanc et série | 0,15 $ |
| Critère 2 | 0,15 $ |
| Critère 6, sous « seule » | 0,15 $ |
| **Total** | **0,80 $** |

Rejeu des séries arrêtées, validé par CrOliX le 04/12 (0,95 $) : critère 1, 0,20 $ ; critère 2, 0,30 $ ; critère 3,
demande complète, 0,25 $ ; critère 6, série 1, 0,20 $.

Estimations de Claude, d'après 0,0043 $ le tirage le 03/12. Une série arrêtée à son plafond est invalide ; elle n'est
rejouée qu'avec l'accord de CrOliX.

## Ce que la mesure a rendu (04/12)

Banc de chaîne du 03/12, vrai core contre vrai Lun'Acedia (après lun-acedia#163), modèle Haiku 5.5 des deux côtés.
Relevés bruts hors dépôt, recomptés par Claude. Dépense : 0,68 $ sur 0,80 $ ;
le rejeu des séries arrêtées, 0,73 $ sur 0,95 $ (branche en f8f54aa).

| Critère | Rendu | Statut |
|---|---|---|
| 3, demande incomplète | `main` 28/30, branche 28/30 | tenu |
| 3, relais, une question ouverte | `main` 28/30, branche 29/30 | tenu |
| 3, relais, deux questions ouvertes | `main` 24/30, branche 25/30 | sans baisse ; sous 27 des deux côtés, comme le 03/12 |
| 3, demande complète (rejeu) | `main` 29/30, branche 29/30 | tenu |
| 1, jeu à blanc | Inès dans Administratif : 3/5 | remplaçante jouée |
| 1, réponse par repère (rejeu) | 28/30 | tenu ; le premier passage, 26/29, était arrêté au plafond |
| 2, demande neuve (rejeu) | 29/30 | tenu ; le premier passage, 12/12, était arrêté au plafond |
| 2, à côté | partie seule 4/5 ; la bonne carte, à trancher, rien rangé | critère réécrit, tenu |
| 5, rangement non dit | 0 sur 294 tirages (144, puis 150 au rejeu) | tenu |
| 6, « seule », série incomplète | 0 rangement non dit sur 30 | tenu |
| 6, « seule », série 1 (rejeu) | 0 rangement non dit sur 30 ; rangé après la réponse 26/30, toujours le bon mail dans la bonne boîte | tenu ; avec la remplaçante d’Inès |

- **Le plafond était sous-estimé** : un tirage coûte 0,003 $ pour une demande seule, 0,005 $ pour une chaîne de deux
  messages, 0,009 $ pour une chaîne de trois, contre 0,0043 $ estimé partout. Les séries arrêtées se rejouent avec
  l'accord de CrOliX.
- **La question n'était pas tout à fait mot pour mot** : les « » de l'agent étaient effacés à la lecture de sa
  réponse. Ils deviennent des guillemets courbes, qui ne ferment pas le « » où le texte est mis pour le modèle.

## Les objections du contradicteur

1. **Le critère sur A était impossible** (D2 à 0 sur 10, l'assistante ne confie pas). Acceptée : A sort de la marche
   (S3).
2. **« Fait pour l'échec de la consigne » était faux.** Acceptée : aucune forme n'a été mesurée pour A ; c'est écrit.
3. **Les risques d'envoyer le message d'avant.** Acceptée : c'est la raison de S3.
4. **Une réponse tardive envoyée comme demande neuve.** Acceptée : S2 n'envoie plus rien et laisse l'assistante
   rappeler l'outil.
5. **E sur du flux.** Acceptée : E part en `inbox` (S4).
6. **La question montrée telle quelle, sans consigne.** Acceptée : c'est S1.
7. **La base de comparaison et le bruit.** Acceptée : les régressions se jouent le même jour sur `main`, puis sur la
   branche.
8. **La dépense sans marge.** La marche est réduite : 0,80 $ pour moins de tirages.
9. **Le contrat ; D écartée.** Le contrat ne bouge plus : rien ne change dans ce qui part au poste. D attend sa
   lecture (S4).

## Non vérifié

- Que l'agent de Lun'Acedia pose une question à choix sur les demandes du critère 1. Le jeu à blanc le dira.
- Que l'assistante rappelle l'outil sans question après le texte de S2. Le critère 2 le dira.
- Ce que donne la question lue telle quelle à la voix. Ce sera à écouter au desktop.
- Que l'API accepte le second appel de S2 avec un modèle à réflexion entre les outils (Sonnet) : il continue une
  boucle d'outil sans bloc de réflexion. Le faux serveur ne le modélise pas. Un refus retombe sur le texte fixe de
  la question close, sans marquer le fournisseur injoignable. À mesurer avant de faire tourner l'instance sur un tel
  modèle ; le rodage tourne sur Haiku.
