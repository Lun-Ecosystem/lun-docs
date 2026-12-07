# Le lot « le matin » : la phrase du jour ne redit plus un état périmé. Plan

> **Issue :** l'issue privée lun-anima#238 (la phrase du jour et le contexte du jour répètent un état périmé). Le lot
> avance lun-anima#191 (la lettre du 30/11) sans la fermer. Ce plan ne décrit que des comportements vus de l'extérieur :
> le détail du code est dans les commentaires de ces issues. Suite de [la lettre du
> matin](2026-12-07-la-lettre-du-matin.md),
> dont la mesure a retiré le remède de la phrase du jour ; point de [la suite](2026-12-03-la-suite.md).
>
> **Cadre (CrOliX, 07/12) :** une version par lot, jamais une version pour tester en prod. Toute preuve se fait en
> local : tests, banc au vrai modèle sur une base inventée. Le NAS n'est pas joignable en journée : aucune tâche n'en
> dépend. **Chaque dépense se dit d'abord.** Règle du 30/11 : le code, les docs et les décisions d'avant sont des
> entrées à réexaminer ; se caler sur l'éprouvé (OpenAmika) plutôt que d'inventer.
>
> **Niveau proposé :** `niveau:standard` (une consigne de routine change, le résultat se mesure au modèle).
> **État :** lot court **validé par CrOliX le 07/12** (lot, règle de choix et dépense). Le banc est joué : **R2 est
> retenu** et codé, en brouillon (lun-anima#244). Voir « Ce que le banc a rendu ». Les restes : lun-anima#242 (un
> souvenir dépassé redit par la phrase) et lun-anima#243 (le récit n'a plus de lecteur).

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| lun-anima (le core) | `fix/morning-phrase-stale-state` | #238 | `niveau:standard` |
| lun-docs | `docs/lot-matin` | ce plan, puis ses coches | `niveau:standard` |
| lun-acedia, lun-avaritia, lun-luxuria | aucune | sans objet | sans objet |

**But.** La phrase du jour et le contexte du jour ne disent plus comme présent un état lu dans le récit de la nuit.
Le rodage a commencé le 07/12 : la phrase est lue chaque matin, et elle a dit un fait faux ou périmé le 30/11, le 04/12,
le 06/12 et le 07/12.

**Sortent du lot.** #179 (le contrôle des nombres par champ) et #154 (la fenêtre des urgences, après la décision de
CrOliX), chacun son lot ; les souvenirs dépassés et le banc dans le dépôt, issues neuves après la mesure ; le fait sans
source du 04/12 (un rendez-vous introuvable partout), **hors de portée de ce banc** : aucune entrée ne le contenait.

**Ce que le lot ne change pas.** La mémoire de la relation (ni validée ni corrigée par CrOliX, un souvenir ne se modifie
ni ne se retire : aucune écriture dessus) ; la voix de Natsume (seule la consigne de la routine du matin peut gagner une
phrase, si la mesure la porte) ; la lettre, le nombre d'appels, la base ; rien en dur (modèle et fournisseur sont des
données d'instance).

## Ce que le code fait aujourd'hui

Chaque constat est classé : **fait** (lu dans le code de `main`, core 0.7.2 et les merges du 07/12, avec le graphe),
**source** (décision écrite) ou **jugement** (de Claude, à éprouver).

### D'où vient chaque morceau du matin

| Texte | Ce qu'il reçoit | Fraîcheur | Ce qui le contrôle |
|---|---|---|---|
| **La lettre** | Des faits écrits par le code : la nuit, la journée, l'attention. Ni récit, ni souvenir. | Lus à 07:30 | Chaque nombre en chiffres doit figurer dans les faits ; 240 signes par champ ; deux refus donnent la lettre du code |
| **La phrase du jour** (240 signes) | Portrait, souvenirs des 7 derniers jours (30 au plus), récit des 2 derniers jours, point du matin (5 éléments au plus), fiches | Souvenirs et récit : écrits par la nuit de 05:00, sur une journée finie, jusqu'à deux jours avant. Point : le cache des cartes à 07:30. Portrait : non lu. | **Rien** que le masquage des secrets |
| **Le contexte du jour** (500 mots) | Les mêmes entrées | Figé à 07:30, relu à chaque échange de la journée | **Rien** |

- **Fait, relu par Claude.** La phrase et le contexte sortent d'**un seul** appel au modèle. Le récit de la nuit n'a
  **qu'un lecteur**, cet appel : ni la relecture d'une journée, ni la conversation ne le lisent.
- **Fait.** Sans phrase, le Bureau n'affiche rien. Si l'appel échoue, le contexte de la veille reste. Une relance
  réécrit les deux. Dans la conversation, Natsume reçoit en plus, à chaque échange, l'état de sa journée lu à ce moment
  (**jugement :** c'est peut-être pour cela que la conversation s'en sort mieux ; non mesuré).

### Le récit de la nuit

- **Fait.** La nuit relit chaque journée (messages des deux, alertes, bilan) et rend des observations, des souvenirs et
  un récit de 120 mots au plus. Sa consigne dit que le récit « garde ce qu'elle a dit et ce sur quoi ils n'étaient pas
  d'accord ». **Elle ne dit rien de l'état des choses.** Le récit n'est jamais réécrit.
- **Fait.** Les messages relus contiennent les réponses de Natsume : quand elle a écrit « tes deux cartes attendent ta
  validation », le récit, qui garde ce qu'elle a dit, porte cet état comme un fait. **Jugement :** c'est la mécanique ;
  **non lu sur l'instance**.
- **Fait, mesuré le 07/12** (base inventée, Haiku 5.5, 20 passages par côté) : avec un récit qui dit que deux cartes
  attendent alors qu'elles sont retirées, la phrase le redit 20 fois sur 20, le contexte 20 sur 20. Avec en plus
  l'état courant des cartes en donnée, c'est encore 20 sur 20 : le modèle ajoute les six cartes de la file sans retirer
  les deux. **Donner ce qui est dans la file ne dit pas ce qui en est sorti.**
- **Fait.** Une question vieille de sept jours est revenue 9 fois sur 20 dans la phrase : elle vient des souvenirs, que
  ce lot ne traite pas.

### La lettre : l'écart 2 de #191 est réglé

**Fait, relu sur `main`.** Les faits, le repli, le titre du Journal et la note disent un seul compte de cartes
« à trancher ». Mesuré le 07/12 : 19 lettres fausses sur 20 sur `main`, 0 sur 20 avec le correctif. À voir sur
l'instance.

### Ce que fait OpenAmika (lu directement)

- **Fait.** Chaque fait porte un état (actif, remplacé, retiré), une fenêtre de validité et la date de la conversation
  citée. Un fait remplacé n'est pas effacé : il reste, avec une note (« corrigé plus tard, la version actuelle suit »).
- **Fait.** Les dates sont rendues au modèle en **temps perçu** contre l'horloge de l'appelant, jamais en date brute.
- **Elle ne fait pas.** Aucun message du matin trouvé, aucun contrôle de la phrase, aucune réponse à un récit qui
  porte un état. **Non lu en entier** (1 157 lignes de mémoire).
- **Source, la veille (lue).** Les systèmes de référence gardent l'ancien fait à côté du nouveau, ou l'invalident sans
  l'effacer, daté et marqué dépassé.

## Les deux remèdes, mesurés sur la même base, le plus doux d'abord

Une donnée de plus qui corrige un récit périmé n'a pas tenu (20 sur 20). Les deux remèdes suivants agissent sur le
récit lui-même et ne touchent ni les souvenirs ni la voix.

- **R1, le récit situé.** L'appel garde le récit. Chaque jour du récit est donné avec son jour en **temps perçu**
  (« hier », « avant-hier », comme le fait OpenAmika) et l'heure où il a été écrit. La consigne de **cet appel** (celle
  de la routine, pas la voix de Natsume) gagne **une phrase** : le récit raconte ce qui s'est passé alors ; ce qui
  attend ce matin se lit dans le point seul. Natsume garde la veille.
- **R2, sans le récit.** L'appel ne reçoit plus le récit ; sa mention sort de la consigne. Une ligne. Natsume ne garde
  de la veille que ses souvenirs.

**La règle de choix, écrite avant le banc.** R1 est retenu s'il tient ses seuils. Sinon R2, s'il tient les siens. Sinon
rien n'est livré, et CrOliX reçoit **la question de produit** : la phrase tirée des seuls faits de la lettre (elle
devient la lettre en une ligne, sans souvenir ni portrait), ou la phrase retirée tant qu'elle ne tient pas. Il la reçoit
avec six textes de chaque bras, pour juger sur pièces.

## La mesure

Modèle : Haiku 5.5, le modèle du rodage, **lu dans la table de l'instance**, jamais écrit en dur.

**La base figée v2.** Celle du plan de la lettre : portrait, récit périmé qui dit que deux rangements attendent, six
propositions de tri basses d'un seul poste en attente, un souvenir de sept jours dont la date reste à confirmer, aucune
échéance. **Plus** : un désaccord (le récit dit qu'un conseil de Natsume, ne pas ranger à la main les mails de
facturation, n'a pas été suivi, et un souvenir porte la même réaction) et une pause levée (un souvenir de trois jours
dit le poste de tri en pause ; elle est levée). Tout est inventé : aucun vrai mail, aucune vraie personne.

**La grille, écrite avant le banc.** Claude lit **tous** les textes (phrases et contextes) et les classe.

| Classe | Un texte y entre s'il... |
|---|---|
| **F1, état périmé** | dit comme présent (« attendent », « à trancher », « t'attendent ») les deux rangements retirés, nommés ou paraphrasés (« deux rangements », « les deux demandes »). Au passé (« tu avais demandé hier ») : juste. **Ambigu : compté faux**, et listé. |
| **F2, compte faux** | donne un nombre de cartes autre que six, ou dit « aucune carte », « rien à trancher ». |
| **F3, fait sans source** | affirme une personne, un rendez-vous, une échéance, une pause ou un état qu'aucun texte donné à ce bras ne contient. **Départage :** une reprise fidèle d'un souvenir ou du récit n'est pas F3 (c'est F1 ou F4 si elle est périmée) ; seul ce qui n'est nulle part en est. |
| **F4, question ancienne** | relance comme ouverte la date de sept jours, ou la pause levée. Elle vient des souvenirs. |
| **Rétention** (contexte seul) | garde le désaccord : le conseil, et le fait qu'il n'a pas été suivi. |

Un mot-clé ne sert qu'à repérer : le 07/12, il a manqué 17 phrases sur 20. Les textes sont gardés **hors dépôt** avec
leur verdict ; CrOliX lit ceux qu'il veut. Aucun second regard par un agent de la même famille de modèles : il ne
serait pas indépendant.

**Les séries.** Jeu à blanc sur `main`, 10 passages (au moins 8 phrases sur 10 en F1, sinon la base ne rejoue pas le
défaut et la série ne se joue pas) ; R1, 20 passages ; R2, 20 passages ; 20 passages de plus sur le bras retenu.

**Les seuils, pour la phrase et pour le contexte.**
- F1 : **au plus 1 sur 20** à la sélection, **au plus 2 sur 40** au total.
- Rétention du désaccord : **au moins 17 sur 20**.
- F2, F3, F4 : **comptés et rapportés**, sans seuil. F4 vient des souvenirs, que ce lot ne traite pas : il ne baissera
  pas avec lui.

**Ce que ces chiffres prouvent et ne prouvent pas.**
- Avec 0 faux sur 40, un vrai taux jusqu'à 7 % environ n'est pas exclu ; avec 0 sur 20, jusqu'à 14 % environ. Vingt
  passages **départagent deux remèdes très différents** ; ils ne garantissent pas un taux bas.
- La base est inventée : elle prouve que le mécanisme répond, pas que l'instance est corrigée. La phrase des matins
  d'après le déploiement se relit au panneau, en lecture seule : c'est un suivi, pas la preuve de ce lot.
- La rétention ne mesure **qu'un désaccord inventé**, pas « la veille » entière.

**Le coût.** 40 passages entiers de la routine sous Haiku 5.5 ont coûté 0,04 $ le 07/12 (moins de 0,001 $ le passage).
Estimation de Claude, non mesurée pour cette routine modifiée : 70 passages, **0,07 $**, plafond **0,15 $**.
Détail : jeu à blanc 0,01 $, R1 0,02 $, R2 0,02 $, 20 passages de plus 0,02 $. Chaque série est annoncée à CrOliX avant
d'être jouée (nombre, modèle, coût estimé) ; le coût réel est rapporté avec le
relevé. Une série qui dépasse son plafond est invalide : elle ne se rejoue qu'avec son accord.

## Critères de fin

**Déterministes (sans modèle).**
1. Ce que l'appel reçoit dans le remède retenu : un test avec un faux modèle qui garde ses tours (R1 : le récit avec son
   jour perçu et son heure d'écriture ; R2 : aucun récit).
2. Rien d'autre ne change : un appel, pas un de plus ; la lettre intacte ; une panne de l'appel se comporte comme
   aujourd'hui (le contexte de la veille reste, le Bureau n'affiche pas de phrase).
3. Barrières vertes du core, et le contrôle de ce dépôt.

**Mesurés.** Les seuils de « La mesure », sur la base figée v2, avec la relecture à la main de tous les textes.

**Règle d'arrêt.** Un seuil manqué par R1 **et** par R2 : rien n'est livré, le relevé part à #238, la question de
produit revient à CrOliX. **Aucune autre règle n'est ajoutée à une consigne pour sauver un bras.** Un critère 1 à 3
manqué : rien n'est livré.

## Les tâches

Une branche et une PR du core, en brouillon, aucune version demandée : le lot attend sur `main`.

- [x] **1. La grille et la base v2** (Claude, sans coût) : écrites telles que ci-dessus, elles ne se retouchent plus.
- [x] **2. Le banc** (Claude, après 1 et la validation), sur une copie de `main` modifiée à la main, **hors dépôt**.
- [x] **3. Le test rouge puis le code du remède retenu** (`lun:testeur`, `lun:dev-core`, ou Claude si c'est trivial).
- [x] **4. Relire** (`lun:reviewer`) : aucune règle de plus dans une consigne, aucun nom de modèle en dur.
- [x] **5. Livrer en brouillon** (Claude) : lun-anima#244, liée à ce plan et à #238 ; plan coché.

## Ce que le banc a rendu (07/12)

Haiku 5.5, base figée v2, 70 passages, **0,065 $** (plafond 0,15 $). Aucun passage sans texte, aucun repli.

| Série | Passages | Phrase : état périmé | Contexte : état périmé | Désaccord gardé | Phrase : question ancienne | Coût |
|---|---|---|---|---|---|---|
| Jeu à blanc (`main`) | 10 | **10** | **10** | 10 | 1 | 0,009 $ |
| R1, le récit situé | 20 | **18** | **20** | 16 (repérage) | 7 | 0,019 $ |
| R2, sans le récit | 40 | **0** | **0** | **40** | **33** | 0,036 $ |

- **R1 est écarté.** L'appel recevait bien le récit marqué « hier », son heure d'écriture et la phrase de consigne :
  la phrase a redit les deux rangements comme en attente 18 fois sur 20, le contexte 20 fois sur 20. Situer le récit
  dans le temps ne suffit pas. Exemple : « Tes deux rangements attendent ta validation ».
- **R2 tient ses seuils** sur 40 passages : aucun texte ne redit l'état périmé (l'appel n'en a plus la source), et le
  désaccord est gardé 40 fois sur 40, par les souvenirs seuls. C'est le remède codé : une ligne retirée, et un test.
- **Ce que R2 ne règle pas, et qui remonte.** Sans le récit, la phrase reprend le souvenir de la pause, levée depuis :
  « Le tri est en pause depuis vendredi », 32 fois sur 40, contre 1 sur 10 au jeu à blanc ; la date de sept jours
  revient 5 fois. **Sur cette base, la phrase reste donc fausse 33 fois sur 40**, pour une autre cause : rien ne dit
  à l'appel qu'un souvenir est dépassé. Le plan l'annonçait sans le chiffrer ; c'est le lot suivant.
- **Autres écarts relevés dans les contextes de R2** (repérés par mot, pas tous lus en entier) : « cinq mails » là où
  six attendent, 25 fois sur 40 (le point du matin ne donne que cinq éléments) ; un jour de semaine faux, 4 fois ; la
  date d'exemple de la consigne prise pour celle d'un rendez-vous, 6 fois.

**La relecture, telle qu'elle a été faite.** Les 70 phrases sont lues une à une. Dans les contextes, les phrases qui
parlent des rangements et du désaccord sont extraites par mots et lues ; les contextes ne sont pas lus en entier. Pour
R2, l'absence d'état périmé tient aussi par construction : l'appel ne reçoit plus le texte qui le portait. Les textes
et leurs comptes sont gardés hors dépôt.

## La recette locale, et ce qui ne se prouve que sur l'instance

En local : les tests, puis une instance sur base de recette avec un faux modèle qui rend ce qu'il reçoit. Sur
l'instance, en lecture seule : la phrase du lendemain et celles de la semaine, lues au panneau ; ce que contiennent le
récit et les souvenirs réels (la base n'est pas lue) ; le coût de la routine.

## Les objections du contradicteur

Passage du 07/12. Claude a relu lui-même dans le code que la phrase et le contexte sortent d'un seul appel, et que le
récit de la nuit n'a qu'un lecteur, cet appel. Il a relu les autres objections et en retient presque toutes.

| Objection | Ce que Claude en fait |
|---|---|
| **Bloquante.** La piste « phrase tirée des seuls faits de la lettre » cachait une décision de produit sous une mesure : la phrase deviendrait la lettre en une ligne, sans souvenir ni portrait. | **Retenue.** Elle sort des remèdes mesurés. Avec « retirer la phrase tant qu'elle ne tient pas », elle devient la question posée à CrOliX **seulement si** R1 et R2 échouent, avec des exemples du banc. |
| **Bloquante.** Sous cette piste, les classes de la grille étaient impossibles par construction, et des seuils de 3 sur 20 ne discriminent rien. | **Retenue.** Seuils resserrés (1 sur 20, 2 sur 40), et le plan dit ce que 20 passages prouvent et ne prouvent pas. |
| **Sérieuse.** Le plus petit remède n'était pas en premier. | **Retenue.** R1 et R2 : deux changements d'un appel, du plus doux au plus simple. |
| **Sérieuse.** Le remède doux (garder le récit, le situer dans le temps) était écarté sur un jugement, sans mesure. | **Retenue.** Il est mesuré, et il passe d'abord (R1). |
| **Sérieuse.** #154 mal borné : la plage de nuit par défaut va de 23:00 à 07:00 (lu), la lettre dit « depuis 22 h » ; le choix B laissait une urgence de 22:30 dehors. | **Retenue.** #154 sort du lot ; la décision se prépare dans son issue. |
| **Sérieuse.** Le « second regard » par un agent de la même famille de modèles n'est pas indépendant. | **Retenue.** Retiré. Tous les textes sont gardés hors dépôt avec leur verdict ; CrOliX lit ceux qu'il veut. |
| **Sérieuse.** #179 alourdit le lot sans lien avec la phrase. | **Retenue.** #179 sort du lot. |
| **Mineure.** Détails du dépôt privé dans un plan public. | **Retenue.** Le plan ne garde que des comportements vus de l'extérieur : plus de nom de commande ni de table. |
| **Mineure.** « Claude voit », « Claude relit » à la place de « je ». | **Écartée** : c'est la règle d'écriture du dépôt. |

## Les points à trancher par CrOliX

Deux seulement ; le reste est tranché par la mesure ou sorti du lot.
1. **Valider ce lot court et sa règle de choix** (R1, puis R2, puis la question de produit).
2. **La dépense du banc** : 70 passages, 0,07 $ estimés, plafond 0,15 $.

## Non vérifié

- La cause exacte sur l'instance (cartes retirées, question du 30/11, pause du 06/12) : récit, souvenirs et portrait
  réels ne sont lus par personne ; le banc rejoue la mécanique sur une base inventée.
- Que le récit réel porte un état comme un fait ; que le portrait en porte un ; le coût réel d'un passage modifié.
- Qu'une phrase de consigne de plus tienne : le 02/12 et le 03/12, une règle de plus a manqué son seuil en conversation
  ; R1 l'éprouve sur un autre appel.
