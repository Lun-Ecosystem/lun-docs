# Axe assistant, lot 4b : le Journal dit l'état vrai. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Livré par :** une PR lun-docs (ce plan, les fiches de flux) et une PR du core, en brouillon. Aucune PR d'un poste,
> sauf surprise de la tâche 1 (voir plus bas).
>
> **Issues :** Lun-Ecosystem/lun-docs#313 (le cadre, public). Privées : lun-anima#292 (le relevé et les précisions),
> #172, #173, #208, #217 ; #200 pour les points 1, 3 et 4 seulement. **Cadrage :**
> `docs/specs/2026-12-01-axe-assistant.md` (§ 2.6, § 2.7, § 6, § 7).
>
> **Suite de :** le lot 4a (« ce qui attend, compté une seule fois »), fusionné le 16/12. **Avant :** la marche 5 de
> l'axe (les faits de l'agenda et des tâches).
>
> **Niveau :** `niveau:critique`, celui de l'étape (cadre validé le 17/12). Aucune migration.
>
> **Statut :** le cadre et ses huit critères sont **validés par CrOliX le 17/12** et figés dans lun-docs#313, avec
> la décision de coder le lot sans attendre la version. Le plan est contesté le 17/12 (voir « La contestation ») ;
> **le plan est validé par CrOliX le 17/12** (« je valide tes recommandations ») : les six choix de « Ce que CrOliX
> doit trancher », tels que recommandés. **Exécuté le 17/12**, livré en brouillon : Lun-Ecosystem/lun-docs#317 et la
> PR privée du core. Voir « Ce que l'exécution a montré ». Le plan ne décrit que des comportements vus de l'extérieur ; fichiers, lignes et tests des dépôts privés
> sont dans lun-anima#292.
>
> **Ce que Claude a relu.** Le cadre du 16/12, le plan du lot 4a, les standards d'écriture et du dictionnaire, la
> méthode du plugin ; puis le code du core et de Lun'Acedia sur `main` (17/12), par le graphe puis les fichiers.
> **Chaque constat est marqué : fait (code relu), relevé (pris du relevé, non relu), jugement (Claude).**

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-docs | `docs/axe-assistant-4b` | #313 : ce plan, les fiches de flux, les coches | critique |
| lun-anima (le core) | `feat/assistant-journal` | #292 (précisions), #172, #173, #208, #217, #200 | critique |
| lun-acedia | à ouvrir seulement si la tâche 1 le dit | #292 | critique |

Une branche et une PR par dépôt, en brouillon, jamais empilées. **Aucune version, aucun déploiement.** 0 $ : aucun appel
payant. Une seule suite complète à la fois sur ce poste, lancée par la session principale.

**But.** Que le Journal dise ce qui s'est passé, et le vrai : une demande défaite se lit défaite, un mail rangé seul dit
où et comment, une entrée à plusieurs cartes porte la pire issue, la lettre du matin n'a qu'une ligne, un fait ne
notifie jamais, et une proposition validée au poste ne se lit plus « Retirée ».

## Ce que CrOliX doit trancher

Chaque choix dit sa recommandation, l'alternative, ce qui la porte et l'endroit du plan qui change si elle est prise.

- **A. La pastille d'une demande défaite.** Recommandation : Une issue neuve, « Défait ».
  Alternative : Réemployer « Retirée ».
  Ce qui la porte : « Retirée » dit que rien n'a eu lieu ; ici, c'est fait puis défait.
  Se corrige : tâche 5.
- **B. Les mails rangés seuls.** Recommandation : Une ligne calculée depuis le fait du poste, pour tout rangement seul
  (règle ou IA), échec compris.
  Alternative : Garder la ligne stockée et lui ajouter la phrase.
  Ce qui la porte : Fait : le fait porte déjà la phrase, l'échec et le lien du mail ; la ligne stockée ne garde que le
  sujet.
  Se corrige : tâche 6.
- **C. L'issue d'une entrée à plusieurs cartes.** Recommandation : La pire : Échoué, puis Refusée, puis Retirée, puis
  Fait ; sans migration.
  Alternative : La dernière réglée (comme aujourd'hui) ; ou une colonne neuve (une migration).
  Ce qui la porte : Une carte échouée ne doit pas se perdre sous une carte faite ; la voie sans migration réemploie la
  colonne qui note déjà « réglée ».
  Se corrige : tâche 4.
- **D. La lettre du matin.** Recommandation : Une seule ligne, celle de la routine, qui porte le compte ; l'événement du
  matin ne fait plus de ligne.
  Alternative : Garder les deux lignes et les relier.
  Ce qui la porte : Règle 1 d'écriture ; ce qu'il sert d'autre (notification, lettre) ne change pas.
  Se corrige : tâche 7.
- **E. Les lignes d'avant le lot.** Recommandation (amendée après la contestation) : **aucune date de départ.** Une
  ligne écrite ne bouge jamais. Une ligne calculée dit le vrai pour toutes les demandes : une demande défaite la
  semaine dernière se lit « Défait » elle aussi. Pour un mail rangé seul, la garde est la ligne déjà écrite : un mail
  qui a sa ligne d'avant la garde, sans ligne calculée en double.
  Alternative : une date de départ écrite une fois par le core ; une demande défaite avant elle resterait « Fait ».
  Ce qui la porte : Fait : une ligne de demande est recalculée à chaque lecture, elle n'a jamais été écrite ; la
  laisser « Fait » alors qu'elle est défaite est le défaut même du critère 1. La garde par la ligne existante tient
  sans horloge, sur une base restaurée comme après un retour à la version d'avant.
  Se corrige : tâches 5 et 6.
- **F. Les points de #200.** Recommandation : Le point 3 est le critère 4 ; le point 4 est réglé pour les mails rangés
  seuls (le lien du mail est gardé), pas pour les autres lignes d'événement ; le point 1 est relu à la tâche 1.
  Alternative : Les prendre tous dans ce lot.
  Ce qui la porte : Garder le lot dans la définition « le Journal dit l'état vrai » ; le dessin des écrans est hors
  étape.
  Se corrige : tâche 1.

## Critères de fin (figés le 17/12 dans lun-docs#313 ; #173 vient du cadre du 16/12)

1. **Une demande dont le geste est défait se lit défaite** : sa pastille dit « Défait », pas « Fait » (#217). La ligne
   d'un geste fait seul puis défait suit la même règle.
2. **Un mail rangé seul** (par une règle ou par le tri) **dit ce qui a été fait** : sa ligne porte la phrase du poste et
   la pastille « Fait ». Un rangement seul qui échoue se voit « Échoué » au Journal, sans notification (tranché le
   16/12, point 5 du cadre). Un poste d'avant, sans faits, garde sa ligne d'aujourd'hui.
3. **Une entrée à plusieurs cartes** reste « À trancher » tant qu'une carte attend (déjà vrai). Quand plus aucune
   n'attend, elle porte **la pire issue**, pas celle de la dernière carte réglée (#172).
4. **Une seule ligne pour la lettre du matin** : celle de la routine, avec sa pastille, « sans le modèle » quand c'est
   le cas, et le compte (« Lettre du matin : 8 cartes à trancher »).
5. **L'importance d'un fait est écrite `log` à l'arrivée** (#208) : plus aucun lecteur ne relit une importance brute.
6. **Les lignes déjà écrites ne bougent pas.** Une garde le tient. Une ligne calculée n'est pas une ligne écrite :
   elle dit le vrai, pour hier comme pour demain (choix E).
7. **Une proposition de tri validée à l'écran du poste se lit « Validée dans Lun'Acedia »**, pas « Retirée ». La cause
   est à établir d'abord (tâche 1). **Ce critère peut se clore sans correctif** : si le défaut ne se reproduit pas
   sur `main`, il est noté avec ce qui diffère de la version en service, et revu sur l'instance après la version.
   **Établi le 17/12 (tâche 1) : la cause est au poste en service, et `main` du poste la corrige déjà.** Voir « Ce
   que l'exécution a montré ».
8. **#173** : une délégation qui reprend une entrée née d'une lecture en porte le coût et la méta (ou l'issue est fermée
   avec sa preuve, si `main` le fait déjà).
9. Tests d'abord, barrières vertes, aucun appel payant, aucune version. Un poste d'avant et un core d'avant continuent
   de se lire.

## Ce que le code fait aujourd'hui

Relu le 17/12 sur `main` (core après le lot 4a, Lun'Acedia 0.8.2). Rien exécuté.

- **Fait. Le Journal est à moitié une vue.** Les lignes des demandes et des gestes de mails se calculent à la lecture
  depuis les faits des postes. Les autres lignes (événements, cartes, routines) sont écrites une fois.
- **Fait. Une demande défaite.** Sa ligne dit « défait » dans sa méta et son étape finit par « Défait. », mais sa
  pastille suit l'état de la demande : « Fait ». Le geste fait seul puis défait garde de même « Fait », et dit « défait
  par … » dans sa méta. La pastille « Défait » n'existe pas.
- **Fait. Un mail rangé seul** (cause : une règle ou le tri) a un fait chez le core, que la vue du Journal écarte
  exprès,
  « parce qu'il a déjà sa ligne ». Cette ligne est l'événement « mail trié » : le sujet du mail et « Reçu. », rien de ce
  qui a été fait. Le fait, lui, porte la phrase (« Rangé dans … , par une règle »), le sujet, le lien du mail et, si le
  rangement échoue, l'échec. Un rangement qui échoue n'émet pas l'événement « mail trié » : rien ne se voit.
- **Fait. Un mail rangé seul avec une urgence** (la règle pose l'étiquette urgente) est un événement urgent, avec sa
  ligne
  « À trancher » : ce comportement doit rester.
- **Fait. Une entrée à plusieurs cartes** est « À trancher » tant qu'une carte attend. À la dernière carte réglée, elle
  prend l'issue de cette carte seule. Une carte « plus en attente » (sans issue) efface la pastille de l'entrée, même si
  une autre carte a été refusée. Ce que garde chaque carte de l'entrée : un seul drapeau, « réglée ».
- **Fait. La lettre du matin a deux lignes.** La ligne de la routine (« Lettre du matin », pastille, « sans le modèle »)
  est écrite à la fin du passage. L'événement « lettre postée » écrit la sienne juste après (« La lettre du matin : 8
  cartes à trancher. », sans pastille). L'événement sert aussi la notification du téléphone.
- **Fait. L'importance d'un fait.** À la porte, un fait est traité en `log`, mais la base garde l'importance telle que
  le
  poste l'a envoyée. Sept lectures la relisent brute : deux dans les notifications, une dans le signal « urgent » de
  l'écoute des postes, trois dans la lettre et le point du matin, une dans la reprise de l'historique. Lun'Acedia envoie
  ses faits en `log` : aujourd'hui, rien ne se voit (relevé du 01/12 confirmé).
- **Fait. #173.** Une délégation qui reprend une entrée née d'une lecture y écrit ses étapes, mais ni son coût ni sa
  méta. Les trois appels concernés (l'accueil, la veille de nuit, la conversation sans demande) existent encore.
- **Fait. La proposition validée au poste.** Le core, lisant une carte `done`, écrit « Validée dans … » ; lisant une
  carte expirée ou inconnue, il écrit « Retirée par …, sans décision » et ne revient jamais sur cette issue. Le poste
  sert `done` une proposition acceptée ou corrigée, `expired` une proposition retirée ou dont plus aucun mail n'attend,
  et un 404 « Carte inconnue » pour un mail rangé seul. **La cause du « Retirée » vu le 17/12 n'est pas établie.**
  Trois pistes à départager : une lecture du core faite entre le retrait de la proposition (le mail a quitté la boîte)
  et son état « acceptée » ; une proposition redevenue « rangée seule » avant la lecture ; un état intermédiaire servi
  pendant « Tout valider ». Jugement, non lu jusqu'au bout.
- **Relevé. La date de départ** n'existe pas : aucune garde de date au Journal aujourd'hui.

## Les choix de forme

Ils suivent les choix du tableau « Ce que CrOliX doit trancher ». Chacun dit ce qui le porte.

### 1. La pastille « Défait » (A)

- *Choix.* Une issue neuve du Journal, « Défait », ton neutre. Elle s'ajoute aux issues d'aujourd'hui sans en toucher
  une. Une demande dont un geste fait seul est défait par un fait fini la porte ; un geste fait seul et défait aussi.
  Seul un défaire **réussi** défait : un défaire échoué laisse « Fait ».
- *Là où elle se voit.* La pastille, le filtre du Journal, la recherche par mot entier (« défait »), et le mot du Bureau
  qui nomme l'issue d'une ligne.
- *Ce qui la porte.* Fait : l'état de la demande, calculé à la lecture, sait déjà qu'elle est défaite (sa méta le dit).
  Jugement : la pastille dit l'issue de la demande, pas seulement l'état du dernier geste.
- *Une ligne stockée ne peut pas porter cette issue* (sa table la refuse) : aucune n'en a besoin, elle ne concerne que
  des lignes calculées.

### 2. Le mail rangé seul dit où (B)

- *Choix.* Un fait de cause « règle » ou « IA » devient une ligne calculée, comme celui de CrOliX : le sujet du mail
  pour
  titre, la phrase du poste pour méta, « Fait » ou « Échoué », le lien du mail gardé. L'événement « mail trié » cesse
  d'écrire sa ligne stockée **quand le fait du même rangement l'a précédé, dans le même passage** (pas un fait plus
  ancien du même mail : un mail défait puis rangé de nouveau garderait sinon la ligne d'un autre rangement) ; sans
  fait (un poste d'avant), il écrit la sienne comme avant. À la lecture, un fait dont le mail a déjà sa ligne écrite
  ne fait pas de ligne calculée. Un mail rangé seul avec une urgence garde sa ligne d'urgence.
- *Notification.* Aucune : un fait est `log` à la porte (choix 5 du cadre), un échec seul ne notifie pas.
- *Volume.* Le tri range seul des mails que l'IA classe sans importance : ils n'avaient aucune ligne, ils en auront une.
  Lu sur l'instance le 17/12 : le seuil de rangement seul du tri est à 100 %, le journal du poste ne montre sur trois
  jours aucun rangement fait seul par l'IA, et deux ou trois rangements par règle par jour, qui ont déjà leur ligne :
  le volume ajouté est aujourd'hui proche de zéro, et grandirait si le seuil baissait.
  Jugement : un Journal qui dit « ce qui a été fait » les montre. À regarder à l'écran sur la démonstration : si le
  volume gêne, un filtre des mails rangés seuls est une demande d'écran, hors de ce lot.
- *Ce qui la porte.* Fait : le fait porte la phrase, l'échec et le lien ; l'ordre d'arrivée (fait, puis événement) est
  celui du poste sur un seul flux.

### 3. La pire issue (C)

- *Choix.* Quand plus aucune carte de l'entrée n'attend, l'entrée prend la pire issue de ses cartes. Ordre :
  Échoué, Refusée, Retirée, Fait. Une carte « plus en attente » sans issue compte pour rien : elle ne cache pas une
  autre.
- *Ce que cela coûte à la base.* Chaque carte d'une entrée ne garde qu'un drapeau « réglée ». **Sans migration :** ce
  drapeau prend une valeur par issue (0 attend, 1 réglée sans issue, 2 à 5 pour Fait, Retirée, Refusée, Échoué). Les
  lectures qui testent « attend encore » ne changent pas. La colonne garde un nom qui ment (« réglée » porte un rang) :
  noté dans le code, à rendre à son vrai nom à la prochaine migration. **Avec migration :** une colonne d'issue, propre,
  mais quatre tests de base « N migrations avant la dernière » se décalent. Recommandation : sans migration.
- *Les entrées déjà réglées ne bougent pas* : le rang n'est lu qu'au dernier règlement.
- *Une carte réglée deux fois* (un échec, puis une reprise) garde le rang de son dernier règlement : c'est l'état vrai
  de la carte. Un test le dit.
- *Relu par le contradicteur :* la colonne n'a que trois lecteurs, tous des tests « attend encore » ; un core d'avant
  lit donc juste une base écrite par le neuf.
- *Ce qui la porte.* Fait : le cas du relevé (une carte refusée, une « plus en attente » : l'entrée perd sa pastille).

### 4. Une seule ligne pour la lettre (D)

- *Choix.* La ligne de la routine porte le compte, écrit comme la règle 1 d'écriture : « Lettre du matin : 8 cartes à
  trancher, 1 échéance », sans point final. Le compte vient des faits de la lettre ; un passage en échec, sans faits,
  garde « Lettre du matin » seul. L'événement « lettre postée » reste émis (la notification du téléphone, le suivi du
  jour), et ne fait plus de ligne.
- *Relances.* Un passage de plus le même jour écrit sa ligne de routine, comme aujourd'hui : le critère parle de la
  paire événement et routine, pas des relances manuelles.
- *Les cas.* Lettre écrite sans le modèle : le compte vient des mêmes faits, la ligne le porte avec « sans le modèle ».
  Lettre en échec : « Lettre du matin » seul, pastille « Échoué ».
- *La notification du téléphone* lit l'événement, pas la ligne du Journal : son lien ne doit pas mener à une ligne
  disparue. Un test relit chaque lecteur de l'événement (tâche 7).
- *Ce qui la porte.* Fait : la ligne de routine est écrite avant l'événement, sans les faits ; elle doit les recevoir.

### 5. L'importance, une fois (#208)

- *Choix.* À l'arrivée, un événement qui porte un fait valide est stocké `log`, et le signal « urgent » de l'écoute ne
  se lève pas pour lui. Les sept lectures n'ont rien à changer. Aucune migration : les faits d'avant sont déjà `log`
  (relevé, à confirmer par un test sur une base semée).
- *Contrat.* Inchangé : le poste envoie ce qu'il veut, le core ne retient que `log`.
- *Une huitième lecture*, trouvée par le contradicteur : à l'entrée, avant l'écriture, la porte reçoit encore
  l'importance brute. Un test dit qu'un fait envoyé `urgent` n'y lève rien. Un mail rangé par une règle qui pose
  l'étiquette urgente garde son urgence : elle est portée par l'événement « mail trié », qui n'est pas un fait.

### 6. La garde des lignes d'avant (E)

- *Choix.* Aucune date. Une ligne écrite n'est jamais réécrite. Un mail rangé seul qui a déjà sa ligne écrite la
  garde, et son fait ne fait pas de ligne calculée. Une demande défaite se lit « Défait », quelle que soit sa date.
- *Repli.* Si la tâche 2 montre que la ligne écrite d'un mail ne se retrouve pas depuis son fait, la date de départ
  redevient la garde, pour les mails rangés seuls uniquement : à dire à CrOliX avant de coder.
- *Les deux sens de version.* Une base écrite par le core neuf, rouverte par le core d'avant puis de nouveau par le
  neuf, se lit juste : un test le dit.

### 7. La proposition validée au poste (critère 7)

- *Trois sorties à prévoir*, selon la tâche 1 : **reproduit sur `main`, cause au core** : corrigé dans ce lot (tâche 8)
  ;
  **reproduit, cause au poste** : le lot s'étend à Lun'Acedia, **à dire à CrOliX avant de coder** ; **non reproduit** :
  noté, avec ce qui diffère de la version en service.
- *Le geste de preuve, en lecture seule, sans rien changer à l'instance.* Relire, sur l'instance, le détail d'une des
  lignes vues le 17/12 : « Retirée par …, sans décision » désigne un 404 ; « Retirée : mail … » désigne un retrait du
  poste. Cela départage deux des trois pistes avant toute reproduction.

## Ce que CrOliX verra changer

- **Une demande défaite** se lit « Défait » dans le Journal, au filtre et dans le mot du Bureau.
- **Un mail rangé seul** dit où et par qui (« Rangé dans … , par une règle »), et un rangement qui échoue se voit «
  Échoué »,
  sans notification. « Ouvrir dans Lun'Acedia » mène au mail.
- **Une entrée à plusieurs cartes** garde une pastille qui dit le pire de ce qui s'est passé.
- **La lettre du matin** n'a plus qu'une ligne par jour, avec son compte.
- **Une proposition validée au poste** se lit « Validée dans Lun'Acedia ».
- **Plus de lignes** de mails rangés seuls (ceux de l'IA sans importance). Les lignes d'avant ne changent pas.

## Les tests existants dont l'attente change

Détail (fichier, ancienne et nouvelle valeur) dans les précisions privées. **Calculés à la main sur `main`, jamais
joués ; `lun:testeur` les confirme avant d'écrire le code.**

| Où | Test | Ancienne valeur | Nouvelle valeur |
|---|---|---|---|
| core, vue du Journal | « un fait de cause règle ou IA est gardé, sans ligne » | aucune ligne | une ligne (cas règle, cas IA) |
| core, vue du Journal | « la ligne dit défait une fois le défaire arrivé » (demande) | pastille inchangée | pastille « Défait » |
| core, vue du Journal | « un défaire et ce qu'il défait » | pastille « Fait » aux deux lignes | « Défait » à la première |
| core, lettre du matin | le titre de la ligne de routine | « Lettre du matin » | « Lettre du matin : N cartes à trancher » |
| core, lettre du matin | les tests qui comptent les lignes du Journal après la lettre | deux lignes | une |
| core, porte d'attention | la table des événements et de leur ligne (« lettre postée ») | une ligne | aucune |

**Des gardes, pas des rouges :** « un défaire échoué reste Fait », « sans fait, l'événement écrit sa ligne », « une
ligne écrite ne bouge pas », « une urgence garde sa ligne » sont vertes avant le code et doivent le rester.

Les tests qui fixent aujourd'hui l'issue d'une entrée à plusieurs cartes, ceux de la lecture d'un poste et ceux qui
sèment des faits `urgent` sont à vérifier avant d'écrire le code : ils s'ajoutent à ce tableau s'ils bougent.

## Les tâches

Chaque tâche de code commence par ses tests. Le graphe se lit avant tout fichier. Aucune tâche ne rend rouge un test
existant, sauf ceux du tableau ci-dessus. `lun:reviewer` relit chaque tâche de code avant la suivante. Si une tâche
ajoute une migration (non prévue), elle le dit, et décale quatre tests de base « N migrations avant la dernière ».

- [x] **1. Reproduire, relire, trancher la suite** (lun-anima, lun-acedia, lecture et banc local). (a) Valider une
  proposition à l'écran d'un vrai Lun'Acedia de démonstration relié à un core jetable : une seule, puis plusieurs par
  « Tout valider », et lire le Journal du core. (b) Relire la ligne vue le 17/12 sur l'instance, en lecture seule.
  (c) Relire #173 et le point 1 de #200 sur `main`. *Preuve :* un court relevé dans lun-anima#292, avec l'une des trois
  sorties du choix 7 ; #173 dite à faire ou fermée avec sa preuve. *Agent :* `lun:testeur` (le banc), Claude (la
  lecture). **Parallèle avec 2, 3 et 9.** Ne décide que la tâche 8.
- [x] **2. Tests du core, rouges** (lun-anima). Une demande défaite et un geste défait se lisent « Défait » (un défaire
  échoué non) ; un rangement seul d'une règle et de l'IA a sa ligne, un échec aussi, sans notification ; l'événement
  « mail trié » n'écrit pas sa ligne quand le fait l'a précédé, l'écrit sans fait, l'écrit pour une urgence ; la pire
  issue de trois cartes en quatre cas (échec, refus, retrait, « plus en attente ») ; la ligne de la lettre porte le
  compte et l'événement n'en écrit pas ; un fait envoyé `urgent` ne laisse rien dans la file des notifications ni ne
  lève le signal « urgent » ; les lignes d'avant la date ne bougent pas ; #173. *Preuve :* rouges pour la bonne raison.
  *Agent :* `lun:testeur`. **Parallèle avec 1, 3 et 9** (les fichiers de test sont distincts).
- [x] **3. L'importance une fois** (lun-anima, #208). L'importance d'un fait stockée `log`, le signal « urgent » non
  levé pour lui, la porte ne recevant plus l'importance brute d'un fait. *Preuve :* les tests de la
  tâche 2 sur ces deux points verts. *Agent :* `lun:dev-core`. *Dépend de 2.* **Parallèle avec 4 et 8.**
- [x] **4. Pire issue et #173** (lun-anima, #172, #173). Le rang noté à la place du drapeau ; la pire issue au dernier
  règlement ; le coût et la méta repris sur l'entrée née d'une lecture (si la tâche 1 le confirme). *Preuve :* tâche 2
  verte sur ces cas. *Agent :* `lun:dev-core`. *Dépend de 2 et 1.* **Parallèle avec 3 et 8 ; avant 5** (le même module d'écriture).
- [x] **5. La pastille « Défait »** (lun-anima, et l'UI du core, #217). L'issue neuve, calculée pour une demande et un
  geste fait seul défaits, quelle que soit leur date ; la pastille, le filtre, la recherche, le mot du Bureau. À
  sonder d'abord : chaque endroit où une issue entre dans une requête (filtre, tri, recherche) et chaque table de
  l'écran indexée par issue. *Preuve :* tâche 2 verte ; coup
  d'œil
  Chrome à 1280 et 390 px sur une ligne défaite, lecture seule. *Agent :* `lun:dev-core`, `lun:dev-front` pour l'écran.
  *Dépend de 3 et 4.*
- [x] **6. Le mail rangé seul** (lun-anima). Les faits de cause règle et IA vus par la vue (sous la garde de la ligne déjà
  écrite), l'événement « mail trié » sans sa ligne quand le fait du même rangement l'a précédé. *Preuve :* tâche 2 verte sur ces cas ; coup d'œil
  Chrome sur une ligne rangée par une règle et une échouée. *Agent :* `lun:dev-core`. *Dépend de 3 et 5* (la même vue).
- [x] **7. La lettre en une ligne** (lun-anima). La ligne de routine reçoit le compte ; l'événement « lettre postée »
  ne fait plus de ligne ; la notification, le suivi du jour et la lettre ne changent pas. *Preuve :* tâche 2 verte, et
  un test qui relit chaque lecteur de l'événement. *Agent :* `lun:dev-core`. *Dépend de 2.* **Parallèle avec 3, 4 et
  8.**
- [x] **8. La proposition validée au poste** (selon la tâche 1). Le correctif de la cause, au core ; au poste seulement
  après accord de CrOliX. *Preuve :* le cas de la tâche 1, rejoué, lit « Validée dans … ». *Agent :* `lun:dev-core`.
  *Dépend de 1.* Peut être vide.
- [x] **9. Fiches et spec** (lun-docs). Les fiches 03 (l'issue d'une entrée à plusieurs cartes), 04 (le rangement seul
  et sa ligne) et 06 (la lettre en une ligne) ; la spec § 2.6 et § 6 (le Journal dit l'état vrai, les lignes d'avant ne
  bougent pas) ; le contrat inchangé. *Preuve :* `npm run check`, `npm run sync:check` verts. *Agent :* Claude
  (`lun:redacteur-plan`). **Après 6 et 7**, quand la forme est arrêtée.
- [x] **10. Preuve et livraison.** La suite complète du core, une à la fois ; le banc de chaîne à blanc, s'il charge
  toujours (0 $) ; la preuve locale : sur la chaîne de démonstration, un mail rangé par une règle, un défait, une
  entrée à deux cartes, la lettre, et la proposition validée ; les PR en brouillon, plan coché. *Agent :* session
  principale, `lun:livreur`. *Dépend de 1 à 9.*

## Hors périmètre

Le dessin des écrans du Journal et du Bureau (#212, et le reste de #200) ; les faits de l'agenda, des tâches et de
Lun'Avaritia ; les réglages et les routines ; la tenue de cinq secondes ; les droits de Natsume par sorte ; un filtre
des mails rangés seuls ; le lien « Ouvrir dans Lun'Acedia » des lignes d'événement autres que les mails rangés seuls
(il demanderait une colonne neuve) ; tout numéro de version.

## Risques et limites

- **Plus de lignes au Journal** : les mails que l'IA range seule sans importance en gagnent une. Le volume n'est pas
  mesuré.
- **Le rang réemploie une colonne** : un lecteur futur qui testerait « réglée » à l'égalité (et non « attend »)
  se tromperait. Noté dans le code, à rendre à son vrai nom à la prochaine migration.
- **Des demandes d'avant changent de pastille** : une demande défaite la semaine dernière passe de « Fait » à
  « Défait ». C'est voulu (choix E) : la ligne était fausse.
- **La lettre relancée** le même jour écrit sa ligne de routine de plus ; le critère ne les compte pas.
- **Une cause au poste** (choix 7) ouvrirait un chantier de plus ; le plan s'arrête alors et le dit.

## Ce que l'exécution a montré

- **Tâche 1, la proposition validée au poste (17/12) : reproduit, cause établie, déjà corrigé sur `main`.** Le poste
  en service valide une proposition en deux temps : il range le mail, puis pose ses étiquettes, et n'écrit qu'ensuite
  que la proposition est acceptée. Entre les deux, la proposition attend encore alors que son mail a quitté la boîte
  de réception : si le core lit la carte à cet instant, il la reçoit retirée et l'écrit « Retirée », une fois pour
  toutes. Cela touche une proposition qui a une boîte **et** une étiquette à poser, validée à l'écran du poste, une à
  une comme par « Tout valider ». La marche 3b écrit le mail et la proposition d'un seul geste : la fenêtre n'existe
  plus. Preuve : un test du core relié à un vrai poste de démonstration, sans dépense, rouge trois fois sur trois
  contre le poste en service, vert trois fois sur trois contre `main` (rejoué vert par la session).
- **Ce que cela décide.** La tâche 8 est vide : aucun correctif au core, aucun chantier au poste. Le test reste, en
  garde. Le défaut cesse sur l'instance quand la version qui porte la marche 3b y est déployée. Les lignes déjà
  écrites « Retirée » ne sont pas relues (critère 6).
- **Non joué :** le signal réel entre le poste et le core (la lecture simultanée est forcée dans le test) ; le geste
  de carte du core, témoin.
- **Tâche 2, les tests.** Trente-quatre rouges pour la bonne raison avant le code, vingt-huit gardes vertes avant et
  après. La ligne déjà écrite d'un mail se retrouve depuis son fait : le repli par une date n'a pas eu à jouer.
- **Tâches 3, 4 et 7.** L'importance d'un fait est écrite `log` à l'arrivée, d'un seul endroit. La pire issue tient
  sans migration ; une carte que l'entrée ne connaissait pas compte pour son propre rang. La délégation qui reprend
  une entrée y pose son coût et sa méta sans rien écraser. La ligne de la lettre porte le compte, avec les mots de la
  notification. Relecture : « prêt », quatre fois.
- **Tâche 5.** « Défait », ton neutre, à la pastille, à la recherche et dans le mot du Bureau. Le Journal n'a pas de
  filtre par issue : aucun n'a été ajouté.
- **Tâche 6, un défaut trouvé par la relecture et corrigé.** La garde contre le doublon comparait le mail, pas le
  rangement : un mail qui avait sa ligne d'avant, rangé de nouveau, perdait la ligne de son second rangement. Une
  ligne écrite cache désormais le rangement qui la précède, et lui seul. Seul le rangement d'un mail a sa ligne : un
  autre objet d'une règle attend son étape.
- **Tâche 8 : vide**, voir plus haut.
- **La preuve.** La suite entière du core : 310 fichiers, 5 408 tests. Vu dans Chrome à 1280 px sur un core jetable :
  les deux lignes « Défait », un mail rangé par une règle avec sa phrase, un rangement échoué, la lettre avec son
  compte.
- **Ce que « Ce que j'ai fait » en dit.** Une demande défaite y compte comme confiée, ni faite ni échouée ; sa ligne
  dit « , défait ». Laissé ainsi.
- **Limites écrites dans la PR du core :** un fait déjà stocké avec une autre importance la garde ; un événement qui
  arriverait avant son fait donnerait deux lignes ; la recherche ne trouve pas la méta ajoutée à une entrée déjà née ;
  les lignes déjà écrites « Retirée » ne sont pas relues.

## La contestation du 17/12

Un contradicteur a relu le plan contre le code : « à amender », aucune objection bloquante, tout est intégré.

- **La date de départ retirée** : elle n'était nécessaire que pour ne pas doubler les mails rangés seuls ; la garde
  par la ligne déjà écrite la remplace, et une demande défaite se lit « Défait » quelle que soit sa date (choix E).
- **La pire issue sans migration, confirmée** : la colonne réemployée n'a que des lecteurs « attend encore ».
- **Une huitième lecture de l'importance**, à l'entrée de la porte : ajoutée à la tâche 3.
- **Le rangement seul borné au même passage**, pour qu'un mail rangé de nouveau garde sa ligne.
- **Le volume**, lu sur l'instance : proche de zéro aujourd'hui.
- **L'issue neuve** : sonder les requêtes et les tables de l'écran avant de coder (tâche 5).
- **La lettre** : les cas sans le modèle et en échec dits ; le lien de la notification relu par un test.
- **L'ordre** : la pire issue avant la pastille (même module), les fiches après la forme ; les gardes dites comme
  des gardes ; le critère 7 peut se clore sans correctif.

## Non vérifié

- Les étapes exactes de la chaîne de démonstration (poste de démonstration relié à un core jetable) : les scripts
  existent,
  l'enchaînement n'a pas été rejoué.
- Que les faits déjà stockés soient tous `log` (déduit du poste, pas lu sur l'instance).
- Les tests qui bougent : seuls ceux du tableau sont calculés ; les autres sont à sonder avant le code.
- Le point 1 de #200 (titre brut d'une délégation) : le code lit encore la demande telle que confiée ; à rapprocher à la
  tâche 1 de ce que dit l'écran.
- La ligne d'un mail rangé seul à l'écran : tenue par des tests, pas regardée.
