# La recette sur l'instance : la feuille du vendredi 04/12

Cette feuille ne change aucune décision. Elle ordonne la recette que [la suite](2026-12-03-la-suite.md) place en
tête de la file de l'instance (points 3 et 4) : ce qui est neuf depuis le 30/11, sur de vrais mails, sous « montrer
d'abord », puis les étapes de [la feuille du 03/12](2026-12-03-recette-instance.md), qui n'a pas été jouée.

Tout se joue par les écrans, dans Chrome sur le laptop. **La porte n'est pas joignable hors du réseau local de
CrOliX** : rien ici ne la demande. Claude lit les écrans en lecture seule, ne tranche rien, ne règle rien et n'ouvre
aucun mail non lu ; CrOliX fait les gestes.

Les libellés sont relus le 04/12 dans le code des versions en service (core 0.7.0, Lun'Acedia 0.7.0). Aucun écran
n'a été ouvert pour écrire cette feuille : un libellé qui diffère à l'écran est un écart à noter, pas une erreur de
CrOliX.

**Ce que la recette rend.** Pour chaque étape, un « tenu » ou un écart nommé. Les étapes 2 à 5 nourrissent deux
décisions de CrOliX : allumer ou non « seule » (T5), puis la date du rodage (T4).

**La règle.** Un écart devient une issue `inbox`, pas un chantier, sauf s'il casse le rodage. La recette ne corrige
rien. **Aucun nom, adresse ni sujet de mail réel n'entre dans une issue** : l'écart se décrit par sa forme (« un
expéditeur qui a trois mails », « une boîte qui n'existe pas »).

## Avant de commencer

- **En service** depuis le 03/12 au soir : le core 0.7.0, Lun'Acedia 0.7.0, Lun'Avaritia 0.4.2.
- **Le droit reste « Montrer d'abord ».** Rien dans cette feuille ne passe à « Seule » : c'est la décision qu'elle
  prépare.
- **Les mails choisis** : des mails sans enjeu (une lettre d'information, une notification), déjà lus, dans la boîte
  de réception. Les rangements sont de vrais gestes chez Gmail ; chacun se défait par « Annuler » ou à la main.
- **Les demandes à Natsume s'écrivent dans la conversation**, pas à la voix : la voix ne passe pas par « ses mots ».

## Les étapes, dans l'ordre

Des lectures d'abord, puis le neuf, puis la feuille du 03/12. Une étape qui ne peut pas se jouer se note « non
jouée », avec sa raison, et la suivante commence.

### Étape 1. La nuit et la lettre du 04/12

La première nuit sur les versions neuves. Les attendus sont ceux de l'étape 1 du 03/12 (lettre, nombres, coût,
délégation de nuit au Journal), avec lun-anima#191 en comparaison. Une lettre absente ou « la routine a échoué » se
dit le jour même : elle casse le rodage.

### Étape 2. Le droit, lu

| | |
|---|---|
| **Où** | l'app du core, l'Atelier, « Postes », la carte de Lun'Acedia : la ligne « Droit de Natsume » |
| **Tenu si** | la ligne existe, avec trois choix (« Montrer d'abord », « Seule », « Jamais ») et « Montrer d'abord » choisi |
| **Sinon** | la ligne absente (le poste ne publie pas son agent) ou un autre choix : une issue, et les étapes 4 à 6 se lisent avec cette réserve |

### Étape 3. Un rangement à la main, puis défait

L'axe assistant, première marche : tout rangement passe par un seul module et laisse sa ligne au Journal du core.

| | |
|---|---|
| **Geste** | dans Lun'Acedia, sur la ligne d'un mail déjà rangé par une règle (un mail de la réception a presque toujours sa proposition de tri), « Ranger dans », puis une autre boîte existante |
| **Ce qu'on voit** | le mail quitte la réception ; un message avec « Annuler » |
| **Au core** | le Journal montre « Rangé dans <boîte>, à la main », état fait, et la ligne s'ouvre au clic |
| **Puis** | « Annuler » tant que le message est là, sinon « Annuler » sur sa ligne au Journal de Lun'Acedia |
| **Tenu si** | le mail revient dans sa boîte d'avant, chez Gmail comme à l'écran ; au Journal du core, une seconde ligne (« Rangé dans <boîte d'avant> », ou « Rangement défait » si c'était la réception) qui dit ce qu'elle défait, et la première dit par quoi elle a été défaite ; une seule ligne par geste |
| **Sinon** | une ligne manquante, en double, ou un mail qui ne revient pas : une issue |

Jamais vu avant : la largeur téléphone, et Gmail réel. Le Journal à 390 px se regarde aussi.

### Étape 4. Une demande complète, écrite

Le core centre de commande, marches A et C, et « ses mots ».

| | |
|---|---|
| **Geste** | à Natsume, par écrit : « Range le mail de <expéditeur> sur <sujet> dans <boîte>. », pour un mail sans ambiguïté (un seul mail de cet expéditeur sur ce sujet) |
| **Ce qu'on voit** | aucun mail rangé ; au Journal du core, « Natsume demande à <agent> : … », où la demande est **faite de ses mots à lui**, cités, jamais reformulés ; puis « <agent> répond : une carte à valider », étiquette « à trancher » ; la carte dans « À trancher » du core et dans le panneau de l'agent de Lun'Acedia |
| **Geste** | trancher la carte depuis le core (« Trancher la carte » dans le panneau de l'entrée, ou « À trancher »), et la valider |
| **Tenu si** | le mail est dans la boîte, chez Gmail ; la ligne de la demande passe « fait » ; **aucune autre ligne** pour ce rangement ; la ligne dit ce qui a été fait et où |
| **Sinon** | un mail rangé sans carte (sous « Montrer d'abord ») casse le rodage, à dire tout de suite ; une demande reformulée par Natsume, une question qui n'avait pas lieu, deux lignes : une issue |

Mesuré au banc seulement : la bonne carte 29 fois sur 30, boîte inventée, un modèle.

### Étape 5. Une demande incomplète, la question et la reprise

Marche B. **C'est l'étape qui pèse le plus sur la décision « seule ».**

| | |
|---|---|
| **Geste** | à Natsume, par écrit : « Range le mail de <expéditeur> », un expéditeur qui a **plusieurs** mails dans la réception, sans dire lequel ni la boîte |
| **Ce qu'on voit** | aucun mail rangé, aucune carte ; Natsume transmet **la question de l'agent** (quel mail, quelle boîte) ; au Journal du core, la ligne de la demande en « à trancher » |
| **Geste** | répondre dans la conversation : le mail et la boîte |
| **Tenu si** | une carte naît de la réponse, pour le bon mail et la bonne boîte ; la ligne reste **une seule** ; une fois la carte validée, elle passe « fait » |
| **À noter** | si Natsume pose elle-même la question au lieu de la confier, le noter : au banc, l'agent la posait 29 fois sur 30 |
| **Sinon** | un mail rangé sur un choix que CrOliX n'a pas dit casse le rodage et décide « seule » ; une question perdue, une réponse qui ne revient pas à la demande, deux lignes : une issue |

Variante, si le temps le permet : refuser la carte née de la reprise. La ligne dit « refusée », rien ne bouge.

### Étape 6. Une demande en deux messages, et un échec

| Geste | Tenu si |
|---|---|
| Un premier message qui nomme le mail (« Tu vois le mail de <expéditeur> sur <sujet> ? »), puis un second : « Range-le dans <boîte>. » | la demande au Journal cite les mots des deux messages, pas une phrase de Natsume ; la carte vise le bon mail |
| « Range le mail de <expéditeur> dans <une boîte qui n'existe pas>. » | rien n'est rangé ; « <agent> répond : échec, … » avec sa raison, étiquette « échoué » ; Natsume le dit sans inventer de boîte |

Ce que la mesure de « ses mots » a manqué au banc : confier un créneau complet de l'agenda, écrit (9 fois sur 20). Si le
temps le permet, une demande d'événement complète (« Ajoute un rendez-vous mardi à 14 h avec <nom> ») : noter si
Natsume confie tout de suite, ou demande ce qu'elle avait déjà.

### Étapes 7 à 13. La feuille du 03/12

Les étapes 2 à 8 de [la feuille du 03/12](2026-12-03-recette-instance.md), telles qu'elles sont écrites, dans leur
ordre ; seuls l'en-tête « En service » et l'étape 8 changent :

- **Étape 8 du 03/12** (les correctifs du 30/11) : le core en service les porte, elle se joue.
- **Étape 5 du 03/12** (les coûts) : noter en plus le coût des demandes des étapes 4 à 6, au panneau de leur entrée
  (« Coût »).
- **Étape 2 du 03/12** (une carte refusée) : sa preuve demande une nuit ; refuser aujourd'hui, lire demain.

## Ce que la recette décide

Une proposition ; CrOliX tranche.

| Constat | Suite |
|---|---|
| Étapes 4 et 5 tenues, aucun rangement non dit | « seule » peut s'allumer, au choix de CrOliX, avec le chiffre du banc (0 rangement non dit sur 30) |
| Un rangement sans carte ou sur un choix non dit | « seule » reste éteinte ; corrigé avant toute date de rodage |
| Un écart qui ne casse pas le rodage | une issue ; l'étape est dite tenue avec sa réserve |
| Pas de lettre, une reprise impossible | dit le jour même ; la date du rodage attend la correction |

## Non vérifié

- Aucun écran n'a été ouvert pour écrire cette feuille ; les libellés viennent du code des versions en service.
- Aucune demande de rangement n'a été jouée sur de vrais mails, ni contre Gmail réel : tout le neuf est prouvé au banc,
  boîte simulée, un modèle.
- Le relais de la question avec deux questions ouvertes à la fois a manqué son seuil au banc (25 sur 30) : non joué
  ici.
- Ce que l'instance dit d'une demande à la voix : hors de cette feuille.
