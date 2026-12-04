# Les correctifs du relais. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issues :** les issues privées lun-anima#225 (la demande relayée) et lun-anima#227 (les heures, les refus, la
> pause), et l'issue privée lun-acedia#161 (l'écran des modèles). Leurs causes, relevées dans le code le 04/12, sont
> dans leurs commentaires. Ce plan ne décrit rien de l'intérieur du core ni de Lun'Acedia.
>
> **Niveau proposé :** `niveau:standard` pour la première marche (des comportements du code, prouvés par des tests).
> La seconde, qui touche la consigne de l'assistante, aura son propre plan, en `niveau:critique`.
>
> **État :** brouillon du 04/12, écrit par Claude depuis la recette du jour et le code relu, puis attaqué par un
> contradicteur (verdict : à amender ; ses douze objections et ce qu'elles ont changé sont en bas). **Validé par CrOliX
> le 04/12** (« je valide »), en `niveau:standard`.

**But.** Une demande ordinaire, écrite sur un vrai mail, aboutit sous « montrer d'abord ». Le Journal dit ce qui s'est
vraiment passé, et les heures dites sont justes. C'est la condition posée par CrOliX le 04/12 pour rallumer la décision
« seule », puis dater le rodage.

**Deux marches, l'une après l'autre** (T2 : une seule marche en code à la fois).

- **Première marche, ce plan** : ce qui se corrige dans le code et se prouve par un test, sans toucher à la consigne de
  l'assistante.
- **Seconde marche, un plan à écrire après la première** : ce que le modèle décide. Elle traite les écarts A à D et F
  de lun-anima#225, et « en suspens ». Ses formes s'écrivent mot pour mot avant tout tirage, une à la fois, avec leurs
  seuils et leurs règles d'arrêt. Elle rejoue aussi les mesures déjà livrées (« ses mots », la question de l'agent),
  pour voir si elles régressent. Une piste y est à trancher par CrOliX : que le repli envoie ses deux derniers messages
  écrits du jour au lieu du dernier seul. Cette piste touche sa décision du 03/12. **« Seule » reste éteinte jusqu'à
  la fin de la seconde marche.**

**Ce que la première marche ne change pas.** La consigne de l'assistante. Le droit (« montrer d'abord »). Le contrat
des satellites : la tâche 2 se sert d'un résultat que le contrat porte déjà. Les deux sens de « pause »
(lun-docs#243). Le Bureau (lun-anima#228). La phrase du jour (lun-anima#191).

## Ce qui est établi

**Fait (recette du 04/12, instance, `claude-haiku-5-5`, vrais mails).** Aucun rangement non dit. Pourtant :

- une demande pendant la pause du tri a laissé une ligne « Fait » au Journal ;
- quatre heures de mails ont été dites une heure trop tôt ;
- l'identifiant technique du poste est apparu deux fois dans les réponses ;
- l'écran des modèles de Lun'Acedia a dit « Aucun modèle choisi » un matin, alors qu'un modèle servait. Relu à 11 h 15 :
  le modèle s'affiche.

**Lu dans le code (04/12).**

| Écart | Comportement en cause |
|---|---|
| « Fait » pendant la pause | le poste en pause répond sans dire qu'il n'a rien fait ; le core prend toute réponse pour un succès |
| Les heures | l'outil de lecture rend des heures universelles, et le modèle de l'agent les convertit lui-même |
| L'identifiant du poste | il arrive au modèle par des données, pas par la consigne |
| L'écran des modèles | l'écran dit « aucun modèle » tant que la réponse n'est pas arrivée ; la migration est hors de cause |

## Critères de fin

Chacun est prouvé par un test qui échoue avant le correctif et passe après. Les noms des tests sont donnés dans la PR
de leur dépôt.

1. Pendant la pause d'un poste, une demande confiée laisse au Journal une ligne « échoué », avec la raison « en
   pause ». Elle ne laisse jamais « fait ». Pendant cette pause, une réponse à une question ouverte laisse la question
   ouverte.
2. Hors pause, une lecture qui aboutit reste « fait », comme aujourd'hui.
3. Les heures que l'outil de lecture rend se lisent en heure de Paris, en hiver comme en été. Un mail reçu à 00 h 06
   heure de Paris se lit 00 h 06, sans double conversion. Les heures des cartes sont vérifiées par le même test.
4. Aucun identifiant de poste dans les données rendues au modèle du core : son nom à la place.
5. L'écran des modèles de Lun'Acedia (Tri et Agent) dit « Chargement… », puis le modèle, ou bien l'erreur. Il ne dit
   jamais « Aucun modèle choisi » tant que la réponse n'est pas arrivée.
6. Les barrières de chaque dépôt (tests, types, lint, format) sont vertes.

## Les tâches

Une branche et une PR par dépôt (Lun'Acedia, puis le core). Chaque tâche commence par son test rouge.

- [x] **1. Lire avant d'écrire** (Claude). Trois lectures :
      - le fuseau du conteneur de Lun'Acedia et les conversions vers Paris qui existent déjà, pour ne pas convertir
        deux fois ;
      - ce que le core fait d'un résultat « échoué » sur une reprise ;
      - les tests qui figent aujourd'hui le « fait ».

      Ce qui contredit le plan revient à CrOliX avant le code.

      **Lu le 04/12.**
      - L'image de Lun'Acedia ne fixe aucun fuseau. Les heures des cartes suivent celui du processus. Une heure écrite
        avec le fuseau de Paris explicite tient quel que soit le conteneur, et ne convertit jamais deux fois.
      - Le contrat dit qu'un tour de reprise sans résultat (pause, modèle absent, plafond) laisse la question ouverte.
        Le poste en pause garde donc ce silence pour une reprise, et ne rend « échoué » qu'à une demande neuve.
      - **Contredit le plan (tâche 3).** Le core lit déjà un « échoué » déclaré par le poste : la ligne du Journal se
        calcule depuis les faits de la demande, et un test le prouve (`chat/delegation-trace.test.ts`, « failed as the
        agent declares it »). Le « Fait » du 04/12 venait d'une réponse sans résultat, lue « faite par le texte », comme
        pour un poste d'avant. La tâche 2 suffit ; la tâche 3 n'a pas de code.
      - **Contredit le plan (tâche 5).** L'identifiant du poste n'arrive pas au modèle par une donnée : c'est la valeur
        de l'outil, que le modèle doit connaître, et la consigne dit déjà de nommer le poste par son nom. L'écart E est
        un choix du modèle : il part dans la seconde marche.
- [x] **2. La pause dite** (Lun'Acedia) : en pause, le poste rend le résultat « échoué » que le contrat porte déjà,
      avec la raison « en pause », sans consommer la question d'une reprise. Critères 1 et 2, côté poste.
- [ ] ~~**3. Le core lit ce résultat**~~ (retirée, CrOliX le 04/12 : le core le fait déjà, voir la tâche 1) (core) : « échoué, en pause » au Journal. Un ancien poste, sans résultat, garde le
      comportement d'aujourd'hui. Critères 1 et 2. Ordre de fusion : Lun'Acedia d'abord, puisque le core sait déjà
      lire ce résultat.
- [x] **4. Les heures de Paris** (Lun'Acedia, outil de lecture et cartes). Critère 3.
- [ ] ~~**5. Le nom du poste**~~ (retirée, CrOliX le 04/12 : un choix du modèle, dans la seconde marche) (core, données rendues au modèle). Critère 4.
- [x] **6. L'écran des modèles** (Lun'Acedia, Réglages). Critère 5.
- [ ] **7. Relire et livrer** : un relecteur par dépôt, puis les PR en brouillon. Version et déploiement sur demande de
      CrOliX. Ensuite, une courte recette sur l'instance : une demande pendant la pause du tri, et « J'ai des mails ? »
      avec ses heures.

**Ce que l'exécution a rendu (04/12).** Lun'Acedia seule, PR lun-acedia#163.
- Relu par un relecteur (Opus). Son point bloquant : les dates servies hors UTC sortaient du contrat. Corrigé : le
  contrat, les écrans et le core gardent l'UTC, et seul ce que lit le modèle de l'agent passe en heure de Paris.
- Critères 1, 2, 3, 5 et 6 prouvés par des tests rouges avant le correctif ; suite complète verte (1617).
- Critère 4 retiré avec la tâche 5.
- Restes hors de la marche : lun-acedia#162 (le modèle du tri lit encore l'UTC, le fuseau écrit en dur).

## Le coût

Aucune mesure au modèle dans cette marche, aucune dépense d'API.

## Les objections du contradicteur

- **1 à 3, 7, 8 (les seuils, les consignes, la source de D).** Acceptées : tout ce qui dépend du modèle part dans la
  seconde marche, avec ses formes écrites avant tirage et ses règles d'arrêt.
- **4 (la cible du message d'avant).** Acceptée : la piste du repli est un choix de CrOliX, à poser dans la seconde
  marche.
- **5 (la question close refusée).** Acceptée : F part dans la seconde marche ; le refus testé ne bouge pas ici.
- **6 (le contrat).** Réfutée sur pièce : le contrat porte déjà un résultat « échoué » avec sa raison. Acceptée sur
  l'ordre de fusion et sur la reprise en pause, écrits aux tâches 2 et 3.
- **8 (le fuseau).** Acceptée : lecture à la tâche 1, et un test en hiver et en été.
- **9 (le périmètre).** En partie acceptée : la question est retirée. Le nom du poste et l'écran restent dans la marche,
  qui est petite. « Le refus tranché » part dans la seconde marche, sa cause étant le modèle.
- **10 (les preuves).** Acceptée : chaque critère a son test rouge, nommé dans la PR.
- **11 (public et privé).** Acceptée : le tableau décrit des comportements.
- **12 (petits points).** Acceptée : le niveau est revu.
- **Limite.** Le contradicteur n'a lu ni les issues privées ni le graphe : il n'avait pas l'outil. Ses objections
  reposent sur les plans. Claude a relu dans le code la cause de la pause et le résultat « échoué » du contrat.

## Non vérifié

- Le fuseau du conteneur de Lun'Acedia (tâche 1).
- Que le core sache déjà écrire « échoué » depuis ce résultat sur une demande neuve. C'est ce que fait l'échec de
  l'étape 6 du 04/12, mais le chemin n'a pas été relu.
