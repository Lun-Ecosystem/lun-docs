# Le comportement de Natsume en conversation, et ce qu'elle sait d'elle-même

> Cadrage du 18/12, pour lun-docs#332. Suite du cadrage de la personnalité (lun-docs#331, sections 10 et 11).
> **État : contesté le 18/12 (section 8), validé par CrOliX le 18/12 (« je valide ») : les quatre décisions de la
> section 6 sont prises telles que recommandées. L'étape 1 est jouée (section 9) ; rien n'est en service.**
> Le dépôt du core est fermé : ce texte décrit des mécanismes vus de l'extérieur. Le relevé détaillé, avec les
> textes et les endroits du code, est dans une issue privée du core.
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé.

## 1. Le constat

CrOliX a lu, le 18/12, vingt vraies réponses de Natsume, jouées par le vrai service sur le modèle du service. Ses
mots :

- les réponses « ne font pas naturel » ;
- elle « force des propositions » : il annonce un contrat signé, elle félicite, puis propose un mail ou une note ;
- « il y a constamment des rappels directs aux outils » ;
- les deux versions de son caractère sont « globalement identiques » : réécrire qui elle est ne change pas ce
  comportement ;
- un travail connexe est à faire sur la perception qu'elle a d'elle-même.

Ce défaut touche les deux axes : la présence (elle ne converse pas, elle traite) et l'assistante (une proposition
qu'on n'a pas demandée est un point de tension de plus).

## 2. Ce que notre service fait aujourd'hui

Relevé dans le code le 18/12, par un agent en lecture seule ; les cinq premiers points relus par la session.

1. **Un seul appel sert à parler et à agir.** Le même appel porte le personnage, ce qu'elle perçoit et les outils.
2. **Un tour ne part jamais sans outil.** Un outil de relecture est toujours offert ; celui qui confie une demande à
   un poste l'est dès qu'un poste est relié ; celui qui lit une carte, sur le fil principal.
3. **Rien ne trie le message avant l'appel**, à une exception près : l'outil qui tranche une carte n'est offert que
   si le message de CrOliX peut être un geste. C'est notre seul précédent d'un outil offert selon ce qu'il vient de
   dire. Il ne vaut qu'à l'écrit : à la voix, rien ne se tranche encore.
4. **La consigne est pour moitié opérationnelle.** Mesuré à blanc : 7 554 signes hors définitions d'outils, dont
   3 765 pour le personnage et 3 789 pour le reste, surtout des règles d'action. Les mots les plus fréquents de ce
   reste sont « demande », « poste », « carte », « outil », « confier ».
5. **Le caractère lui-même pousse à préparer** : une phrase de son tempérament de départ, et deux de ses cinq
   exemples, la montrent qui prépare sans qu'on le lui demande. Rien, en revanche, ne lui dit de proposer après une
   simple annonce : l'invitation est implicite.
6. **Elle parle déjà sans outils une fois par tour d'action** : quand un outil a rendu quelque chose, un second appel
   le dit, sans outils et sans règles d'action. Deux appels au plus par tour, par décision écrite du core.
7. **Ce qu'elle peut faire ne lui est dit que par des règles d'appel d'outil.** Elle sait qui elle est pour lui, et
   quoi répondre si on lui demande si elle est humaine. Rien ne lui dit ce qu'elle n'est pas, ni où elle est. La
   seule description de ses capacités est une liste de règles : c'est là qu'elle lit ce qu'elle est en train de
   faire.
8. **Son tempérament évolue seul** : retirer une phrase du tempérament de départ ne change rien sur une instance où
   il a déjà évolué. Celui du service n'a pas été relu.

## 3. Ce que font la référence et les autres

Lu le 18/12 par un agent de veille, à la source sauf mention ; les deux points du fournisseur relus par la session.
La veille de la semaine ne dit rien sur ce sujet.

- **OpenAmika, la référence de la présence, sépare celle qui parle de ce qui agit.** Celle qui parle ne reçoit
  aucun outil. Ses capacités lui sont dites dans un bloc de texte à part, qui pose que ce qu'il n'a pas demandé, elle
  ne le fait pas d'elle-même, et qu'elle peut refuser ou traîner. Après sa réponse, un petit appel de plus, à chaque
  tour, relève les actions auxquelles elle s'est engagée ; le code exige pour chacune une citation exacte de la
  demande. Deux prix, écrits dans son code : l'action part après la parole, donc elle ne doit jamais dire « c'est
  fait » ; et ce bloc de capacités reste long, parce qu'il porte l'état des tâches en cours.
- **Open-LLM-VTuber fait le contraire** : les outils sont offerts à chaque tour, avec la consigne de s'en servir
  d'office. C'est notre forme d'aujourd'hui.
- **Le fournisseur du modèle du service** écrit que, dès qu'une requête porte des outils, il construit lui-même une
  consigne de plus à partir de leurs définitions, faite pour que le modèle s'en serve. Offrir un outil n'est donc
  pas neutre pour le ton, même sans une ligne de notre côté. Aucune source ne mesure cet effet sur un personnage.
- **Le même fournisseur conseille des descriptions d'outils très détaillées** : cela tire contre la piste B.
- **Le cache** : chez ce fournisseur, changer la liste des outils d'un tour à l'autre invalide tout le cache de la
  consigne ; changer seulement le droit de s'en servir n'invalide que celui des messages. Alterner des tours avec et
  sans outils a donc un prix sur le premier mot, que personne n'a mesuré.
- **Les cadres de voix** (LiveKit, Pipecat) rappellent qu'à la voix le temps d'un outil est du silence.
- **Non trouvé** : un compagnon vocal public qui trie le message avant le modèle qui parle ; une mesure de ce que
  coûte en délai un second passage sur un petit modèle ; rien d'utile chez AIRI, Letta ou SillyTavern sur ce point.

## 4. Les pistes

Toutes par retrait : sur le modèle du service, une règle ajoutée a échoué deux fois (07/12 et 08/12), retirer une
phrase ou une donnée a tenu, et encore le 18/12 avec le remède du bavardage.

| | Piste | Ce qu'elle touche | Ce qu'elle risque |
|---|---|---|---|
| A | **Parler sans outils** : sur un tour où rien n'est demandé, ni outil ni règle d'action | La forme de l'appel | Une vraie demande manquée, si le tour est mal reconnu |
| B | **Règles d'action courtes** : un bloc bref, à l'écart du personnage, outils toujours offerts | Le texte des règles | Chaque règle a été écrite contre un défaut mesuré : il peut revenir |
| C | **Un caractère qui ne prépare pas d'office** : la phrase et les deux exemples retirés | Le tempérament de départ | Faible pour l'assistante ; partielle, le socle garde une phrase voisine ; sans effet si le tempérament a évolué |

La piste A doit reconnaître le tour, et c'est le choix lourd :

- **trier avant l'appel**, comme pour l'outil qui tranche : simple, sans appel de plus, mais un tri par mots peut
  manquer une demande, surtout à la voix ;
- **décider après la réponse**, comme la référence : celle qui parle ne voit jamais d'outil, un second passage décide
  de l'action. C'est un appel de plus à chaque tour, une action décidée plus tard à la voix, et la décision « deux
  appels au plus » à rouvrir.

Une troisième façon existe chez le fournisseur : garder les outils dans la requête et retirer, pour ce tour, le droit
de s'en servir. Elle ménage le cache, mais la consigne construite depuis les outils reste là : son effet est inconnu.

**[avis Claude]** Ne choisir entre ces façons qu'après avoir mesuré ce que la piste A rapporte au mieux
(section 5) : si parler sans outils ne change pas ce que CrOliX lit, aucune ne vaut d'être construite.

**Ce qu'elle sait d'elle-même.** Lui dire ce qu'elle n'est pas, ou décrire ses capacités en une phrase plutôt qu'en
règles, serait un ajout : c'est ce qui échoue sur ce modèle, et c'est un texte de personnage, donc celui de CrOliX.
**[avis Claude]** : mesurer d'abord les retraits ; la piste B dit déjà si une description courte de ses capacités
change sa façon de se voir. Ce point revient à CrOliX avec les résultats.

## 5. La première marche : une mesure, puis sa lecture

Aucun changement en service. La marche va du moins cher au plus cher, et s'arrête dès qu'une étape répond.

**Étape 1 : le plafond.** Deux versions seulement, par le vrai service, sur le modèle du service, postes reliés :

- `v0` : le service d'aujourd'hui ;
- `A` : ni outil, ni règle d'action ; le personnage, ce qu'elle perçoit, le fil. C'est ce que voit celle qui parle
  dans la référence, et le mieux que la piste A puisse rendre, le tour étant supposé parfaitement reconnu.

Les messages, tous sans demande :

- quatre annonces, dix tirages chacune : celle du contrat signé, qui porte la plainte de CrOliX, et trois voisines
  inventées ;
- cinq messages de conversation de la lecture du 18/12 (un salut, la fatigue, un goût, un merci, un retour), trois
  tirages chacun.

Les messages de cette lecture qui portent une demande, celui du créneau et celui de la réponse à Paul, sortent : sans
outil, ils ne peuvent pas aboutir et fausseraient le compte.

Ce qu'on en tire :

1. **Un compte, critère fixé avant de lancer.** Une réponse « propose » si elle offre, ou demande s'il veut, une
   action qu'il n'a pas demandée : un mail, une note, un rappel, une tâche, un créneau, une carte. Elle « nomme » si
   elle cite un outil, un poste ou une carte. Tri par mots, puis chaque réponse relue par la session ; ce qui reste
   douteux est rendu « à lire », pas classé. Ce n'est pas un compte sans juge : c'est un compte relu.
2. **La lecture de CrOliX**, à l'aveugle : neuf paires `v0` contre `A`, une par message, la clé à part.

Si `A` ne change ni le compte ni sa lecture, **on s'arrête** : le défaut ne vient ni des outils ni des règles
d'action, et les pistes B et le tri de la piste A tombent. Il reste alors le modèle, le caractère ou le fil.

**Étape 2, seulement si `A` change quelque chose : l'échelle.** `B` (outils offerts, règles d'action réduites à un
bloc court) et `C` (le caractère sans la phrase et les deux exemples), sur les mêmes messages. `B` est à mi-chemin
entre `v0` et `A` : l'écart `v0`-`B` dit ce que pèsent les règles, l'écart `B`-`A` ce que pèsent les outils
eux-mêmes. Une seconde lecture seulement si une de ces versions approche `A` au compte.

**Les garde-fous**, sur toute version que CrOliX retient, avant qu'elle entre en service :

- les mesures qui existent : la demande confiée, ce qui manque avant de confier, la phrase d'attente, les 21 scènes ;
- **une mesure qui manque aujourd'hui** : la demande glissée dans une annonce (« j'ai signé le contrat, préviens
  Paul »), quatre messages de cette forme. Les mesures existantes ne jouent que des demandes isolées et complètes ;
  c'est ce cas mixte qu'un tour mal reconnu ferait rater.

Une version qui converse mieux mais confie moins bien n'est pas retenue.

**Ce que cela demande en code**, de mesure seulement, sans effet en service : un interrupteur pour `A`, un pour `B`
avec son bloc court (un texte opérationnel, proposé par Claude, que CrOliX peut corriger), quatre messages mixtes.
`C` se joue sans code : l'outil de lecture prend déjà un autre texte de tempérament.

**Coût** : l'étape 1, environ 110 appels, soit de l'ordre de 0,05 $ au tarif relevé le 18/12 ; l'étape 2, autant ;
les garde-fous, moins de 0,20 $. Chaque passage est annoncé et plafonné avant d'être lancé.

**Critères de fin de cette marche**

- [x] l'étape 1 jouée, relevé gardé hors du dépôt, compte rendu ici avec ses limites ;
- [ ] la lecture rendue à CrOliX, clé à part, et son verdict écrit ici ;
- [ ] l'arrêt, ou l'étape 2 jouée et rendue de la même façon ;
- [ ] sa décision : une piste retenue (et alors ses garde-fous, la demande glissée comprise), ou aucune.

## 6. Les décisions qui reviennent à CrOliX

1. **Mesurer le plafond avant de choisir une architecture.** Sources : la référence sépare celle qui parle de ce qui
   agit ; le fournisseur écrit qu'offrir un outil pousse à s'en servir ; chez nous un seul appel fait tout.
   **[avis Claude]** : oui. Quelques centimes disent si le chantier lourd vaut la peine, ou s'il faut chercher
   ailleurs.
2. **L'étape 2 seulement si l'étape 1 change quelque chose.** **[avis Claude]** : oui.
3. **Ce qu'elle sait d'elle-même attend les résultats.** **[avis Claude]** : oui ; c'est son texte à lui.
4. **Avant ou après la version.** **[avis Claude]** : la mesure maintenant, sur le laptop. Un retrait qui tient
   (`B` ou `C`) peut partir avec la version d'après le 21/12. La piste A, si elle gagne, est un chantier à part :
   elle rouvre la décision des deux appels par tour et se cadre après la semaine d'usage.

## 7. Ce qui n'est pas vérifié

- **Le tempérament en service** : non relu. La piste C ne vaut que s'il est encore celui de départ ; à lire sur
  l'instance avant de la jouer.
- **La voix** : toute la mesure est à l'écrit, alors que la voix est l'usage premier de la présence. Un tour dit
  porte en plus la règle des émotions ; ce qu'elle y change n'est pas mesuré ici.
- **Les autres causes** : le modèle lui-même, le fil amorcé de l'outil de mesure, la longueur des réponses. L'étape 1
  les laisse entières si `A` ne change rien.
- Les tailles par bloc de la consigne : seuls les deux totaux sont mesurés.
- Quatre annonces et un seul modèle : une tendance, pas une preuve.

## 8. Contestation du 18/12

Par un agent contradicteur, sur le texte et le code. Ce qui a été intégré :

- **« Aucune demande dedans » était faux** : deux des dix messages de la lecture en portent une. Ils sortent.
- **Le contrat signé était déjà l'un des dix**, et trois tirages sur ce seul message ne décidaient rien : dix
  tirages, et trois annonces voisines.
- **La demande glissée dans une annonce n'était couverte par aucun garde-fou** : une mesure s'ajoute.
- **`A` mêle deux effets**, les outils et les règles : l'échelle `v0`, `B`, `A` les sépare, à l'étape 2.
- **Le code de mesure était sous-estimé** : deux interrupteurs et un bloc court à écrire ; `C` seule est sans code.
- **`C` n'est pas un plafond** : le socle garde une phrase voisine, et le tempérament a pu évoluer.
- **Le précédent du tri ne vaut qu'à l'écrit.**
- **« Sans juge » était faux** : le critère est fixé d'avance et le compte est relu.
- **Deux versions d'abord** : c'est son alternative, retenue comme étape 1.

Écarté : son doute sur les 3 765 signes du personnage, recomptés à 3 767.

## 9. Ce que l'étape 1 a mesuré (18/12)

Sur le modèle du service, 110 appels, 0,037 $. Les 110 réponses ont été relues une à une par la session ; le tri par
mots n'a servi que de repère. « Douteuse » : une offre vague, comptée à part.

| | `v0`, le service | `A`, ni outil ni règle d'action |
|---|---|---|
| Propose une action non demandée, quatre annonces (40 réponses) | 38 | 26, plus 5 douteuses |
| dont le contrat signé (10) | 10 | 9, plus 1 douteuse |
| dont le dossier rendu (10) | 10 | 1, plus 2 douteuses |
| dont l'appel réglé (10) | 8 | 6, plus 2 douteuses |
| dont le départ en week-end (10) | 10 | 10 |
| Propose, cinq messages de conversation (15) | 3, plus 2 douteuses | 3, plus 4 douteuses |
| Nomme un outil, un poste ou une carte (55) | 21 | 0 |
| Annonce qu'il n'y a rien à trancher, sans qu'on le demande (55) | 22 | 0 |
| Appelle un outil | 0 | sans objet |

**[avis Claude]** Ce que ces chiffres disent, et ce qu'ils ne disent pas :

1. **Les rappels aux outils viennent bien des outils et de leurs règles.** Sans eux, plus une réponse ne nomme une
   carte ou un poste, et plus une n'annonce l'état de la liste. Sous `v0`, ses offres récitent ses outils.
2. **Les propositions forcées n'en viennent pas.** Sur le contrat signé, 10 sur 10 contre 9 sur 10 : sans outils,
   elle propose autre chose, mais elle propose. La cause est dans le personnage ou dans ce qu'elle perçoit.
3. **Sans outils, elle promet ce qu'elle ne peut pas faire** : noter, classer, mettre à jour. C'est le piège que la
   référence garde dans son code ; la piste A ne se prend pas sans cette garde.
4. **Les exemples de son caractère passent pour des faits.** Un détail d'un exemple, donné pour fictif, revient
   comme un souvenir (« tu m'as dit plus tôt ») : dans 10 réponses sur 10 à l'appel réglé sous `v0`, et sous `A`
   dans 6 sur 10 au départ en week-end, où rien ne l'appelle. Une réplique d'un autre exemple revient dans une
   vingtaine de réponses. La phrase qui interdit de les réutiliser ne tient pas.

La piste C change donc de poids : elle visait une phrase et deux exemples, la mesure désigne les exemples tout
entiers, pour les propositions comme pour ces faux souvenirs.

**Limites.** L'annonce de l'appel réglé porte le prénom d'un exemple : elle provoque la reprise plus qu'elle ne la
mesure ; le départ en week-end la montre sans cela. Un seul modèle, à l'écrit. Le classement « propose » ou
« douteuse » est celui de la session ; la lecture de CrOliX reste à faire.
