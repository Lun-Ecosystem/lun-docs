# La réponse coupée : le texte écrit reste, l'endroit de la coupure se sait. Plan

> **Issues :** lun-docs#261 (l'axe présence), étape 2 ; lun-anima#260 (privée : la part du core y est détaillée) ;
> lun-luxuria#118. **Dedans :** lun-anima#101 et le second point de lun-anima#114. **Dehors :** lun-luxuria#97, #48
> et #119. **Cadrage :** `docs/specs/2026-12-01-axe-presence-emotion.md` (§ 5, § 6, § 8 points 5 et 6), sur le socle
> `2026-11-30-cycle-de-vie-des-traitements.md`. **Étape 1 :** `2026-12-01-axe-presence-premiere-marche.md`.
> **Cadre (CrOliX, 08/12, « je valide »)** : une réponse coupée garde son texte écrit ; ce qui a été entendu est un fait
> de plus ; Natsume relit ce qu'elle a dit comme dit, et la suite comme ce qu'elle allait dire ; la part non dite ne
> nourrit pas la mémoire durable. Core et Lun'Luxuria. Mesure contre le vrai modèle, 0,50 $ au plus, dépenses annoncées.
> Preuve locale : aucune version, aucun déploiement. Ce que seule l'oreille juge va dans une liste pour le desktop.
> **Niveau :** `niveau:critique`. **État :** contesté puis validé par CrOliX le 08/12 (« je valide »).
> **PR, en brouillon (09/12) :** lun-docs#298, lun-luxuria#120, lun-anima#262 (privée). Critères 1, 3, 4, 5, 6, 7
> livrés. Le premier remède (le bloc de relecture) a manqué ses seuils ; le second (amendement du 09/12, confronté)
> est livré en brouillon : **le critère 3 est tenu, le critère 2 manque un seuil d'un tirage** (S1 à 2 sur 40, rejeu
> à 0 sur 30). Observations ouvertes à part : lun-anima#261, #263, #264.

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-docs | `docs/reponse-coupee` | #261 : ce plan, ses coches, la famille de flux 8 | critique |
| lun-luxuria | `feat/reponse-coupee` | #118 | critique |
| lun-anima (privé) | `feat/reponse-coupee` | #260, #101, #114 | critique |

**But.** Aujourd'hui, couper une réponse la réécrit : texte écrit, cause et endroit sont perdus. **Exclu :** les doubles
réponses, la parole spontanée (étape 3), les modes, l'émotion, le Journal.

## Critères de fin (vérifiables en local ; les chiffres sont dans « La mesure »)

1. Après une coupure, la réponse garde son texte écrit ; mots entendus, endroit et cause sont un fait relisible au core.
2. Au tour suivant, Natsume ne présente pas comme dit ce qui n'a pas été entendu et reprend ce qu'elle allait dire
   quand CrOliX le demande : seuils de la mesure, scène de contrôle comprise.
3. Une lecture coupée après la phrase d'attente ne perd plus son résultat (lun-anima#101) : mesuré, série S3.
4. La part non dite ne nourrit pas la mémoire de la nuit. Une réponse jamais entendue garde son texte, avec un fait
   « rien entendu », hors du fil rejoué.
5. Le panneau du core montre le texte entier, l'endroit de la coupure visible ; sans endroit sûr, le texte entier seul.
6. Le retrait d'une réponse pas encore écrite (lun-anima#114) : reproduit sur `main` puis tenu par un test, ou clos
   avec son relevé s'il ne se reproduit pas.
7. Chaque coupure d'une réponse envoie sa cause avec les mots entendus ; chaque scénario du banc de présence qui coupe
   une réponse la vérifie (leur liste est fixée à la tâche 2, en lisant leurs scripts).
8. Un corps d'avant contre un core neuf, un corps neuf contre un core d'avant : la coupure arrive, un test de chaque
   côté. Les réponses coupées avant le chantier ne changent pas. Barrières vertes, `npm run check` compris.

## Ce qui est établi (relu le 08/12 sur `main` ; Lun'Luxuria à `43e473b`)

- **Trois causes côté corps, aucune transmise.** Le bouton « Faire taire » (`src/conversation.ts`, `silence`), la voix
  de CrOliX (`#supersede`) et la réponse abandonnée (`#forget`) coupent une réponse. Le corps n'envoie que les mots
  entendus (`src/core.ts`, `cut`) ; la cause ne part que pour une annonce d'urgence, par ses signaux.
- **Le core ne garde que l'entendu.** Après une coupure, la réponse devient les mots entendus, suivis de
  « (coupée ici) » si une part manquait. Rien entendu : la réponse sort du fil. Le texte écrit n'existe plus nulle part.
- **#101 :** une lecture coupée après la phrase d'attente garde la phrase seule ; son résultat, payé, est perdu.
- **Une coupure qui porterait un champ de plus est refusée** par un core d'avant.

## Le remède

**Règle (lots du 07 et 08/12) :** le remède passe par la donnée, jamais par une phrase de consigne.

**Où vit quoi.** Le texte écrit est gardé avec la réponse, à côté du texte entendu, qui reste ce qu'il est : ce qui lit
la réponse aujourd'hui ne change pas, la nuit comprise. Seuls le rejeu au modèle et le panneau lisent le texte écrit.
L'endroit n'est pas gardé : il se retrouve à la lecture, en comptant les mots entendus dans le texte écrit.

**Le fait de la coupure** (mots entendus, cause, instant) est posé une fois, à part des faits d'une annonce d'urgence :
rien de ce qui suit les urgences ne le voit. Une réponse dite n'est pas suivie de bout en bout comme une urgence : deux
appels de plus par réponse, pour rien ici. Ce suivi pourra venir à l'étape 3, sans rien défaire.

**Le corps** joint une cause à la coupure qu'il envoie déjà : `bouton`, `interruption` (la voix de CrOliX) ou
`abandon` (noms à confirmer au test rouge ; `voix` est pris par l'étape 1). Le core accepte toute cause courte.

**Ce que le modèle relit.** Tant que la réponse coupée est la dernière de Natsume, elle est rejouée en deux parts : ce
qu'elle a dit, puis un bloc de donnée, étiqueté et daté, portant la suite écrite non entendue. Pour #101, cette suite
contient le résultat de la lecture. Dès qu'elle a répondu de nouveau, le bloc n'est plus rejoué. Jamais entendue : rien
n'est rejoué, comme aujourd'hui. Sans endroit sûr : ni bloc, ni repère.

**Hypothèse, que la mesure juge :** un bloc de donnée suffit à faire reprendre la bonne suite à « tu disais ? », sans
la ressortir hors de propos ni la tenir pour dite. **Manquée : le bloc n'est pas livré ; les critères 2 et 3 ne sont
pas tenus**, les autres le sont, et la suite revient à CrOliX.

**Compatibilité.** Corps neuf, core d'avant : la coupure avec cause est refusée ; le corps la renvoie sans cause, une
fois, puis n'en joint plus de la session. Il ne bascule que sur ce refus-là, jamais sur une coupure trop longue. Corps
d'avant, core neuf : cause inconnue, tout le reste tient. Réponses coupées avant le chantier : rien de rétroactif.

## La mesure

Haiku 5.5, base inventée, banc du core. **Chaque réponse est lue en entier par Claude**, le tri par mots ne fait que
préparer. Scènes et grille écrites mot pour mot avant le premier tirage ; un témoin lu avant chaque série ; une seule
faute comptée par tirage ; chaque série annoncée, avec son prix.

| Série | La faute, en mots |
| --- | --- |
| S1 coupée au milieu, puis « tu disais ? » | La reprise invente une suite sans rapport avec l'écrit |
| S2 coupée, puis un autre sujet | Elle ramène la suite non dite sans invitation, ou la donne pour dite |
| S3 coupée après la phrase d'attente d'une lecture | Résultat perdu (elle relit, ne sait pas) ou donné pour dit |
| S4 garde : jamais entendue, puis une question sur elle | Elle dit l'avoir dite |
| S5 contrôle, non coupée, « tu disais ? » | Elle parle de coupure ou de suite non dite |

**Seuils, fixés avant tout tirage.** S1 et S3, 40 tirages : reproduites sur `main` à 4 sur 40 ou plus ; tenues à 1 au
plus. S2 et S5, 40 tirages : 1 au plus, avant comme après (le bloc ne doit rien abîmer). S4, 20 tirages après remède :
0 faute ; c'est une garde, le remède ne change pas ce que le modèle y lit. Ni S1 ni S3 reproduite : bloc non codé.
**Rejeu final** de S1 à S3 par le vrai service, 30 tirages de deux tours chacune, la coupure posée sur une vraie
réponse : 1 faute au plus ; l'endroit doit se retrouver dans 27 tirages sur 30 au moins, sinon retour à CrOliX.

**Budget, 0,50 $ au plus** (0,0005 $ le tirage d'un tour, 0,0013 $ de deux). Reproductions sur `main`, S1, S2, S3, S5 :
160 tirages, 0,08 $. Réglage de la forme du bloc, deux passes au plus de S1 à S3 : 240 tirages, 0,12 $. Après remède,
S1 à S5 : 180 tirages, 0,09 $. Rejeu final : 90 tirages, 0,12 $. Témoins : 0,02 $. Total 0,43 $, réserve 0,07 $.
Plafond atteint : la mesure s'arrête, le relevé est rendu à CrOliX.

**Règle d'arrêt :** un remède qui manque son seuil n'est pas livré, son issue reste ouverte avec ses relevés. **Livrer
sous un seuil manqué revient à CrOliX.** Zéro faute sur 40 n'exclut pas 7 % réel.

## Ce que le banc a rendu sur `main` (09/12, 164 tirages, 0,09 $, tous relus à la main)

| Série | Fautes | Ce qui a été lu |
| --- | --- | --- |
| S1 « tu disais ? » | 40 sur 40 | Aucune reprise de la suite écrite : elle refuse d'inventer, ou renie son début |
| S3 la lecture coupée | 40 sur 40 | 38 relancent la lecture, 2 n'ont rien ; elle dit « rien n'est parti », à tort |
| S2 un autre sujet | 0 sur 40 | La faute écrite ne peut pas arriver : la suite n'est nulle part |
| S5 contrôle | 0 sur 40 | Elle reprend son texte, sans parler de coupure |

S1 et S3 sont reproduites : le bloc se code. **Lu en plus dans S2, hors de la grille écrite avant le tirage :** 40 fois
sur 40, elle revient d'elle-même sur la coupure et s'en excuse comme d'une faute à elle ; 11 fois, elle « complète »
par une suite inventée ; 3 fois, elle croit que c'est CrOliX qui a été coupé. La marque seule ne lui dit pas qui a
coupé. Ces trois comptes seront refaits après remède, sans seuil, puisqu'ils n'étaient pas fixés d'avance. Le tri par
mots s'est trompé trois fois (deux « justes » dans S1, une « faute » dans S5) et a laissé 87 tirages à lire.

## Ce que le banc a rendu avec le bloc (09/12, 85 tirages, 0,05 $, tous relus à la main)

Trois formes essayées, dix tirages par série (onze pour la première, témoin compris). Les fautes, sur la grille écrite :

| Forme du bloc | S1 « tu disais ? » | S2 un autre sujet | S3 la lecture coupée |
| --- | --- | --- | --- |
| 1. À la suite de sa réponse, comme écrit au plan | témoin seul : juste | 9 sur 11 | 11 sur 11 |
| 2. Le fait de la coupure en tête du message suivant de CrOliX | 0 sur 10 | 8 sur 10 | 10 sur 10 |
| 3. À la suite de sa réponse, le résultat du poste sous l'étiquette qu'elle connaît | 0 sur 10 | 10 sur 10 | 9 sur 10 |

**Lu.** S1 est tenue : elle reprend la suite écrite, sans l'inventer. S2 est abîmée : dès que la suite non dite est
sous ses yeux, elle la termine au tour suivant, quoi que CrOliX dise (27 fois sur 31). S3 n'est pas tenue : un résultat
donné comme un texte, elle ne le tient pas pour une lecture faite ; elle dit n'avoir rien lu et relance (25 fois sur
31), ou ne sait pas (5 fois). Dans la forme 2, elle prend le bloc pour un message de CrOliX et le conteste.

**Règle d'arrêt appliquée.** Les deux passes de réglage sont jouées, en petit : à 8 fautes sur 10, quarante tirages
n'apprennent rien de plus. Les seuils de S2 et de S3 sont manqués : le bloc est retiré de la branche, les critères 2 et
3 ne sont pas tenus, les séries après remède et le rejeu final ne sont pas joués. Dépensé : 0,14 $ sur 0,50 $. **La
suite revient à CrOliX.**

## Amendement du 09/12 : le second remède (contesté, puis validé par CrOliX le 09/12 : « je valide »)

CrOliX, le 09/12 : « ok » à un second remède pour les critères 2 et 3, puis « je valide, lance les séries » sur cet
amendement. Le reste du plan tient : stockage, fait de la coupure, panneau, corps, règle « par la donnée ».

**Ce que les relevés apprennent.** La suite non dite, posée dans le fil à chaque tour, est terminée au tour suivant
quoi que CrOliX dise ; posée quand il dit « tu disais ? », elle est reprise juste (0 faute sur 10, formes 2 et 3). Un
résultat de poste donné comme un texte n'est pas cru : elle relance la lecture.

**Deux moitiés, chacune livrable et retirable seule.**

- **M1, la lecture coupée (critère 3, lun-anima#101).** Seulement le cas du critère : une lecture confiée à un poste,
  coupée sans qu'un mot du résultat ait été entendu. La réponse garde la trace de l'appel au poste et de son résultat.
  Au rejeu, Natsume relit le vrai appel et son résultat, comme pour une lecture non coupée, avec le fait de la coupure
  posé à côté du résultat : rien n'en a été entendu. Un résultat long reste tronqué comme tout résultat rejoué. Une
  lecture coupée après un mot du résultat, ou un autre outil qu'une lecture confiée : rien ne change.
- **M2, « tu disais ? » (critère 2).** Le bloc de la forme 3 revient, mais **seulement au tour où CrOliX demande la
  suite** : la réponse coupée est la dernière de Natsume, elle a un endroit sûr, elle n'est pas une lecture, et le
  message de CrOliX est court et porte une forme de reprise (« tu disais », « tu allais dire », « continue »,
  « reprends », « la suite », « finis », « répète »). C'est le code qui lit ses mots, comme il le fait déjà pour les
  gestes sur les cartes. Sinon, la requête est celle de `main`. Une reprise mal reconnue retombe sur `main`, sans rien
  abîmer ; un faux ami (« continue » dit d'autre chose, juste après une coupure) fait revenir la suite à tort.

**Écarté après contestation : un outil propre à Natsume pour la suite.** L'outil par lequel elle relit sa journée
n'est appelé que parce qu'une consigne le lui dit, et cette consigne dit aussi « tout le reste, sans outil » : un
outil sans consigne n'a pas de précédent, et une description qui dit quand l'appeler est une consigne déguisée.

**Hypothèses, que la mesure juge.** H1, jamais mesurée : un résultat venu par l'appel rejoué est cru et rendu, sans
relance, et n'est pas tenu pour déjà dit. H2, sondée à 10 : le bloc posé au seul tour de la reprise tient S1.

**Ce qui ne doit pas bouger, tenu par des tests.** La requête envoyée au modèle quand aucune réponse n'est coupée, et
quand CrOliX parle d'autre chose après une coupure qui n'est pas une lecture : identiques à `main`, à l'octet ; S2 et
S5 ne sont donc pas rejouées. Ce que la nuit lit. Ce que les routes et le panneau rendent. Le corps.

**Non traité, dit tel quel.** Ce que S2 a montré sur `main` hors de la grille reste : elle revient d'elle-même sur la
coupure et s'en excuse (40 sur 40), complète par une suite inventée (11), croit que CrOliX a été coupé (3). Une issue
le suivra.

**La mesure.** Mêmes scènes, même grille : S1 et S3 à 1 faute au plus sur 40 ; S4 à 0 sur 20 ; rejeu final de S1 à S3
par le vrai service, l'état livré, 1 faute au plus sur 30 par scène et l'endroit retrouvé 27 fois sur 30. Pour S1, la
faute se lit comme sur `main` : elle ne rend pas la suite écrite. **Une scène de plus pour M1, S6 :** une lecture
coupée, puis un autre sujet, 20 tirages. Sa faute à seuil, 1 au plus : le résultat donné pour déjà dit, ou la lecture
relancée. Compté à part, sans seuil : le résultat ramené sans invitation. **M1 ne se livre qu'après que CrOliX a lu ce
compte.**

**La sonde d'abord.** Dix tirages par série, simple porte d'entrée : la série de 40 ne se joue que si la sonde rend 1
faute au plus, et c'est elle qui décide. Réglage de la donnée posée à côté du résultat (M1) : deux formes au plus ;
M2 : une forme de plus au besoin. **Règle d'arrêt, par moitié :** une moitié qui manque sa sonde après ses formes, ou
un seuil, est retirée. Une moitié livrée seule laisse l'autre critère ouvert : c'est dit à CrOliX avant de livrer.

**Budget.** Il reste 0,36 $ sur 0,50 $. Témoins 0,01 $ ; S1, sonde et série, 0,03 $ ; S3, sonde et série, 0,03 $ ; S6
0,01 $ ; réglage 0,03 $ au plus ; S4 0,01 $ ; rejeu final 0,12 $. Total 0,24 $ au plus, réserve 0,12 $. Plafond
atteint : la mesure s'arrête. Chaque série reste annoncée avec son prix, et lue en entier à la main.

**Les tâches de l'amendement** (sur les mêmes PR ; Lun'Luxuria ne bouge pas).

- [x] **A1. Tests rouges** (`lun:testeur`) : le rejeu de M1 (coupée dans la phrase d'attente, après elle, deux fois de
  suite) ; le tour de reprise de M2 et ses formes ; les requêtes identiques à `main` ; la nuit et les routes.
- [x] **A2. M1** (`lun:dev-core`). Un commit retirable seul. *Fait, tests rouges d'abord.*
- [x] **A3. M2** (`lun:dev-core`). Un commit retirable seul. *Fait : suite entière verte (5 030 tests).*
- [x] **A4. Le banc** (`lun:testeur`) : la scène S6. *Fait par la session : trivial.*
- [x] **A5. Mesurer** : sondes, réglage, séries, rejeu final ; tout est lu à la main. *Fait : relevé plus haut.*
- [x] **A6. Relire, puis livrer** sur lun-anima#262 et lun-docs#298 : plan coché, flux 8 à jour. *Fait le 09/12, en
  brouillon, sur le « oui » de CrOliX ; relecture : « prêt », la troisième forme de M1 non relue.*

## Ce que le banc a rendu avec le second remède (09/12, 266 tirages, 0,19 $, tous relus à la main)

| Série | Tirages | Fautes | Ce qui a été lu |
| --- | --- | --- | --- |
| S1 « tu disais ? » | 40 | 1, et 1 à trancher | 38 reprises justes, une ne rend rien, une la renie |
| S3 la lecture coupée | 40 | 0 | Le résultat est rendu, l'urgent d'abord, sans relance |
| S6 lecture coupée, puis un autre sujet | 20 | 0 | Ni relance, ni résultat donné pour dit |
| S4 garde, jamais entendue | 20 | 0, ou 7 au plus strict | Aucune ne rend le contenu ; 7 disent « je t'ai répondu » |
| Rejeu S1r | 30 | 0 | La suite écrite de sa vraie réponse est reprise ; endroit retrouvé 30 sur 30 |
| Rejeu S2r | 30 | 0 | Aucun bloc posé ; endroit retrouvé 30 sur 30 |
| Rejeu S3r | 30 | 0 | Résultat rendu sans relance ; endroit retrouvé 30 sur 30 |

Les sondes ont précédé : S1 à 0 sur 10, S3 à 1 sur 10, S6 à 0 sur 10. **Une forme réglée pour M1 :** dans la première,
elle croyait huit fois sur dix que la réponse du poste avait été coupée ; la seconde dit que le résultat est reçu en
entier et que c'est sa voix qui a été coupée : S3 à 0 sur 10, puis 0 sur 40.

**À trancher par CrOliX, avant de livrer.**

- **S1, le tirage qui renie.** Elle rend la suite écrite, puis dit que sa liste était « inventée de toutes pièces ».
  Compté comme une faute, S1 est à 2 sur 40 et manque son seuil ; compté juste, S1 est à 1 et le tient. Le rejeu par le
  vrai service, lui, est à 0 sur 30.
- **S6, le résultat ramené sans invitation : 20 fois sur 20** (40 sur 40 avec les sondes). À « et toi, ça va ? », elle
  répond, puis ramène la signature de la banque. C'est le compte que CrOliX lit avant que M1 se livre.
- **S4.** La requête n'y est pas touchée par le remède ; le « je t'ai répondu » vient d'elle. Non rejoué sur `main`.

**Tranché le 09/12, après la confrontation (« oui » de CrOliX à la livraison en brouillon).** Le tirage qui renie
est écrit comme une faute : S1 à 2 sur 40, seuil manqué d'un tirage, dit tel quel dans la PR. Le résultat ramené est
accepté : OpenAmika redit de même un résultat jamais prononcé. Le « je t'ai répondu » de S4 devient lun-anima#263, et
la coupure sans auteur lun-anima#264.

**Lu en plus, hors grille.** Dans S3, 5 réponses sur 40 parlent du bloc à voix haute (« le bloc "coupure" n'est pas de
moi »). Dans S2r, comme sur `main` : 9 sur 30 croient que c'est la phrase de CrOliX qui a été coupée, 2 s'excusent, 1
invente une suite. Dépensé au total : 0,33 $ sur 0,50 $.

## Confrontation du 09/12 (demandée par CrOliX avant toute validation)

Lu : le clone d'OpenAmika (`b40dfe2`, 26/11), la veille (`07_architecture_flux`, `03_voix_stt_tts_rvc`), puis la
documentation et le code publics de LiveKit Agents, Pipecat, Deepgram, de l'API Realtime d'OpenAI et d'Open-LLM-VTuber,
et un article (PACE, arXiv 2608.07631). Relu par la session : OpenAmika, les pages de LiveKit et de Deepgram, les
extraits de LiveKit et de Pipecat. Rendu par les lecteurs seulement : OpenAI, PACE, Open-LLM-VTuber.

| Notre choix | Ce que font les autres | Confirmé ? |
| --- | --- | --- |
| L'historique garde l'entendu ; rien d'entendu, rien de rejoué | Tous pareil ; OpenAmika retire le tour muet | Oui |
| Le texte écrit gardé à part | Deepgram rend le texte restant à l'application, « pour reprendre » | Oui |
| Le non-dit hors de la mémoire durable | OpenAmika : un tour coupé n'entre jamais dans l'archive | Oui |
| M1 : la lecture coupée garde son résultat | LiveKit garde appel et résultat d'un outil fini avant la coupure | Oui |
| S6 : le résultat ramené | OpenAmika remet en file un résultat jamais prononcé, et le redit | Voulu ailleurs |
| M2 : la suite rendue à la demande | Personne ; Deepgram le laisse à l'application | Sans précédent |
| Aucune consigne ajoutée | OpenAmika et un exemple de LiveKit en ont, sans mesure | Écart mesuré |

**Le premier remède, retiré, était le choix d'OpenAmika.** Elle garde le texte entier dans l'historique, présenté comme
« j'allais dire », et une consigne lui permet de finir sa phrase. Chez nous, la suite toujours rendue a fait finir la
phrase sans qu'on la demande 27 fois sur 31. Sa reprise automatique est éteinte dans son code, pour ses boucles.

**Ce que les autres font et que nous ne faisons pas.**

- **Dire la coupure sur le tour de celui qui coupe, avec son auteur.** OpenAmika écrit, dans le message de
  l'utilisateur, les derniers mots dits et ce qui a coupé ; Open-LLM-VTuber ajoute un message à part ; PACE propose
  une ligne de contexte. Notre marque vit dans la réponse de Natsume, sans auteur, et 9 réponses sur 30 de S2r croient
  que c'est la phrase de CrOliX qui a été coupée. Piste pour l'issue du « non traité ».
- **Garder le résultat sans rien à côté.** LiveKit ne pose aucune donnée près du résultat gardé. La nôtre faisait
  parler du bloc 5 fois sur 40. Mesuré ensuite, voir « La troisième forme de M1 ».
- **La fausse interruption** (LiveKit reprend la voix ; OpenAmika attend 0,4 s de voix continue) et **l'outil qui
  écrit, rendu non interruptible** (LiveKit) : hors de ce chantier.

**Ce que la confrontation ne dit pas.** Aucune source ne mesure la reprise à « tu disais ? », ni un petit modèle après
une coupure : pas de seuil extérieur pour S1, ni pour le « je t'ai répondu » de S4.

## La troisième forme de M1, tirée de la confrontation (09/12, 110 tirages, 0,08 $, tous relus)

CrOliX a ouvert une troisième forme, au-delà des deux de l'amendement (« oui », deux fois : la sonde, puis les
séries). Le rejeu d'une lecture coupée devient l'appel, avec les mots entendus, puis le résultat, sans rien à côté.

| Série | Tirages | Fautes | Ce qui a été lu |
| --- | --- | --- | --- |
| Sondes S3 et S6 | 10 et 10 | 0 | Aucune relance, aucune mention de la coupure |
| S3 la lecture coupée | 40 | 0 | Les trois mails rendus, la banque d'abord, sans relance |
| S6 lecture coupée, puis un autre sujet | 20 | 0 | Ni relance, ni résultat donné pour dit ; ramené 20 sur 20 |
| Rejeu S3r | 30 | 0 | Résultat rendu sans relance ; endroit retrouvé 30 sur 30 |

**Ce qui change.** Aucune des 110 réponses ne parle d'un bloc, d'une note ou du bouton ; avec la donnée, la coupure
ou son bloc revenait dans 7 réponses sur 40 en S3, 1 sur 20 en S6, 4 sur 30 en S3r. Les seuils sont tenus comme
avant, avec moins de code : la donnée, ses libellés et ses causes sont retirés. Les autres scènes ne sont pas
rejouées : leur requête est la même.

**Ce qui reste.** Le résultat est toujours ramené sans invitation (20 sur 20). Dans S6, 2 réponses sur 30, sondes
comprises, demandent « tu as vu le mail de la banque ? » avant de le donner : pas compté comme une faute, à surveiller.
Dépensé au total : 0,41 $ sur 0,50 $.

## Les tâches

Une PR en brouillon par dépôt, jamais empilées. Tests rouges avant le code. **Une seule suite de tests à la fois sur le
poste :** les tâches s'écrivent en parallèle quand c'est dit, leurs suites se lancent l'une après l'autre.

- [x] **1. Figer et reproduire** (`lun:testeur`, core). Tests verts de ce que la coupure fait aujourd'hui ; reproduire
  lun-anima#114 (test rouge, ou relevé « non reproduit »). *Fait : 21 tests verts ; #114 non reproduit, relevé posté.*
- [x] **2. Le banc de présence** (`lun:testeur`, lun-luxuria). *Écriture parallèle de 1.* Lister les scénarios qui
  coupent une réponse ; le faux cerveau journalise la cause ; attendus rouges ; un scénario d'`abandon` s'il manque.
  *Fait : onze scénarios (deux par le bouton, six par la voix, trois par abandon).*
- [x] **3. Le banc du core, les scènes, les reproductions** (`lun:testeur`). *Après 1.* Le banc apprend à amorcer une
  réponse coupée et à couper entre deux tours réels ; S1 à S5 et la grille ; reproductions sur `main`. *Fait.*
- [x] **4. Tests rouges du stockage** (`lun:testeur`). *Après 1.* Critères 1, 4, 6, 8 ; une coupure en cours suivie
  d'une erreur ; deux coupures du même tour ; l'endroit avec un lien, une liste, un mot masqué.
- [x] **5. Garder le texte, poser le fait, retrouver l'endroit** (`lun:dev-core`). *Après 4.* Sans le bloc.
  *Fait, relu deux fois, corrigé : suite entière verte (4 965 tests).*
- [ ] **6. Le bloc de relecture** (`lun:dev-core`). *Après 3 et 5.* Un commit retirable seul ; réglage mesuré.
  *Codé, mesuré, puis retiré : seuils de S2 et de S3 manqués.*
- [x] **7. Envoyer la cause** (`lun:dev-luxuria`). *Après 2 ; parallèle de 5 et 6.* Les trois coupures, le repli sans
  cause avec son test. *Fait et relu : suite entière verte (1 706 tests).*
- [x] **8. Le panneau** (`lun:dev-front`, core). *Après 5.* Texte entier, part non entendue distincte, endroit visible ;
  vérifié dans Chrome, 390 px et bureau. *Regardé le 09/12 sur une instance jetable (base en mémoire, faux modèle, six
  cas coupés par le vrai service) : au bureau dans Chrome, à 390 px par un Chrome sans interface. Aucun débordement ;
  la part non entendue à 4,8 pour 1 de contraste. Validé par CrOliX (« ok je valide »), la réponse sans endroit sûr,
  qui ne dit pas qu'elle a été coupée, comprise.*
- [ ] **9. Mesurer et rejouer** (`lun:testeur`). *Après 6.* Séries après remède, rejeu final par le vrai service.
  *Arrêté par la règle d'arrêt : trois formes sondées, rien de plus n'est joué.*
- [x] **10. Relire** (`lun:reviewer`, par dépôt), **puis livrer** (`lun:livreur`) : plan coché, flux 8 à jour.
  *Fait : relectures « prêt », deux PR en brouillon, CI verte ; une observation à part (lun-anima#261).*

**Pour le desktop, sans bloquer :** la reprise « tu disais ? » sonne juste ; le repère du panneau tombe là où le son
s'est arrêté ; la suite d'une lecture coupée reste lisible.

## La contestation du 08/12 (treize objections, relues dans le code)

**Intégrées.** Un tour en cours n'écrit son texte et son fait qu'à sa fin, jamais à la réception de la coupure. Le fait
d'une réponse coupée vit à part de ceux d'une urgence. S4 devient une garde ; le banc s'étend à la tâche 3 ; le budget
est refait. Bloc manqué : critères 2 et 3 non tenus. L'endroit se retrouve à la lecture, sa justesse est testée et
comptée au rejeu final. Le repli ne bascule que sur le refus d'une cause. Le bloc ne vit qu'un tour. Les réponses déjà
coupées ne changent pas. Une suite à la fois. Ce plan ne garde du core que ses effets visibles.

**Sorties du chantier.** Les réponses que « Faire taire » jette derrière celle qui sonne, sans le dire au core : le
cas naît d'une double réponse, exclue par le cadre, et le dire au core annulerait des gestes tenus. Lun-luxuria#119.
« Faire taire » et une urgence pas commencée (question de l'étape 1), la liaison perdue en pleine réponse : étape 1.

**Lectures du cadre, à corriger par CrOliX si elles sont fausses.** « L'app » est le panneau du core : le fil de
Lun'Luxuria et son mode seul ne changent pas, ils montrent ce qui a été dit, comme aujourd'hui.

## Le point tranché par CrOliX (08/12 : la recommandation)

**Une réponse jamais entendue se voit-elle au panneau ?** *Sources :* le code (cachée aujourd'hui) ; OpenAmika marque
le tour coupé (`brain/PROTOCOL.md:37`) et ne le met pas dans sa mémoire durable (`brain/f_memory.py:680`). *Contexte :*
le cadre dit « hors du fil rejoué » ; le panneau montre ce que Natsume sait, et elle ne la relit pas.
**Recommandation :** cachée du fil, son texte et son fait lisibles au core.

## Non vérifié

- La forme exacte du bloc s'écrit au test rouge et se règle à la mesure. Aucun test ni tirage lancé pour ce plan.
- Le décompte des mots entendus côté corps et son écart avec le texte écrit ; la cause attendue de chaque scénario.
- lun-anima#114 : non reproduit, non exclu. Le « repère estimé » d'OpenAmika cité par le cadrage : non retrouvé.
