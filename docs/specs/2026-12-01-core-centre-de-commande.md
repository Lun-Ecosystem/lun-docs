# Le core, centre de commande : demander, autoriser, répondre. Cadrage

> Cadrage de lun-docs#266, ouvert le 01/12 après la première marche de l'axe assistant (lun-docs#260).
> **État : neuf points validés par CrOliX le 01/12 sous sa condition ; six hypothèses, dont le plan contesté a fait
> trois marches (§ 6). Rien n'est codé.**
> Les mots, les états et la forme d'un fait viennent du socle (`2026-11-30-cycle-de-vie-des-traitements.md`) et de
> l'axe assistant (`2026-12-01-axe-assistant.md`). La part qui touche l'intérieur du core est dans une issue privée.
>
> Ce qui est écrit ici comme un choix est un **[avis Claude]** tant que CrOliX ne l'a pas validé.

## 1. Le besoin, dans ses mots

- **Le 30/11.** « Les satellites sont des outils spécifiques et bornés à un rôle, le core orchestre le tout. »
  « Ce que Natsume peut voir et savoir doit être représenté sur le panel du core. » « Natsume doit pouvoir tout faire
  (avec validation par paramétrage qui sera assoupli sur le long terme). » « Les permissions agent satellite et Natsume
  doivent pouvoir être synchro : si Natsume peut a priori envoyer un mail alors le sous-agent Acedia aussi, sinon ça
  bloque. »
- **Le 01/12.** « Ça me paraît mieux de centraliser demande et autorisation au core (centralisation, vrai rôle du
  core). »
- **Le 01/12.** « Des échanges entre Natsume et son équipage », « leur donner la conscience d'être et de à qui ils
  parlent ». Le flux ne masque pas l'agent : pas « Natsume trie le mail », mais « Natsume demande à l'agent d'Acedia de
  trier le mail », puis « l'agent d'Acedia dit à Natsume que c'est fait sans problème », ou qu'il manque des
  informations. Pas de mise en scène à l'écran pour le moment : c'est la nature de l'échange qui change.
- **Le 01/12, la direction validée (« je valide »).** (1) Natsume reçoit le nom et le rôle de chaque agent, et lui
  « demande ». (2) Le core dit au poste qui demande ; les consignes de l'agent le reprennent. (3) L'agent rend une
  réponse adressée et typée : fait, il manque une information, une carte à valider. (4) Le Journal écrit la demande
  et la réponse, chacune avec son auteur.
- **Le 01/12, la règle rappelée.** « Si des points sont déjà tranchés et sont antérieurs au 30/11 il faut faire
  attention » : le projet a été recadré le 30/11, le code et la doc d'avant sont à éprouver. Les décisions du 29/11
  (lun-docs#242) sont donc reposées ici, une à une (§ 5.2).

## 2. Ce que le code fait aujourd'hui

Relevé du 01/12 sur `main`, après la fusion de la première marche. Les chemins sont ceux de Lun'Acedia
(`server/src/`) ; du core, seul ce qu'un poste ou un écran en voit est écrit ici. Un relevé dit ce que le code fait,
pas ce qu'il faut faire.

| Sujet | Ce qui se passe aujourd'hui |
|---|---|
| Ce que Natsume sait de son équipage | Le nom du poste et son rôle. Le rôle est écrit dans le code du core, pas dans un réglage. Le nom de l'agent, que le poste publie par son état de santé (`agentName`, seulement s'il diffère de « Agent »), ne lui est pas donné |
| Ce que la demande porte | `POST /lun/v1/agent` reçoit le texte de la demande, seul. Ni qui demande, ni d'où (écrit, voix), ni un identifiant. Le contrat accepte un `context` : Lun'Acedia n'y lit que ses clés d'écran (`contract/routes.ts`), Lun'Avaritia le prend comme un texte libre |
| Qui demande | L'en-tête `x-lun-cause`, signé par le core depuis la première marche, n'est lu que pour une action directe (`contract/routes.ts:431`), pas pour une demande à l'agent. Lun'Avaritia ne le lit pas. La cause « natsume » est refusée (403) : ses droits ne sont pas écrits |
| Ce que l'agent croit | Ses consignes disent « Tu tutoies l'utilisateur » (`pina/prompt.ts`), que la demande vienne de l'écran ou du core. Aucun intermédiaire n'y existe. Même chose chez Lun'Avaritia |
| Ce que l'agent rend | `{ summary, cards, refs, cost }`. Le résumé est un texte libre : aucun état. Une information qui manque s'y perd. Lun'Acedia garde le fil du jour, Lun'Avaritia repart de zéro à chaque demande |
| Ce qui manque, vu d'avance | Deux actions de Lun'Acedia déclarent un champ à demander (le début d'un événement, le destinataire d'un brouillon). Le core les lit ; l'agent du poste, non |
| Les cartes | Cinq états chez le poste (en attente, faite, refusée, échouée, expirée). L'écran du poste ou le core les décident. Une carte acceptée s'exécute avec la cause « l'agent » (`pina/agent.ts`) : celui qui avait demandé est perdu |
| Les droits | Lun'Acedia : un effet par action (lire, écrire, supprimer) et un seul réglage, « à valider » ou « immédiat », forcé à « à valider » pour le core ; une suppression passe toujours par une carte. Lun'Avaritia : aucun réglage, son agent n'écrit que des brouillons. Le core ne peut ni lire ni changer ces réglages, et n'a aucune table de droits |
| Le Journal du core | « Demandé par écrit. » ou « à la voix », puis « Confié à … », puis « Proposé par … » pour chaque carte. La réponse de l'agent est gardée mais n'a pas de ligne. Aucune ligne ne dit qui a demandé. Une demande en cours ne se voit pas : la ligne s'écrit après la réponse |
| Le lien | Aucun identifiant de la demande ne voyage vers le poste : ce qui naît chez lui ne se relie pas à elle |
| Lun'Luxuria | Ni agent, ni carte, ni droit, ni demande confiée |

## 3. Ce que font les autres

Lu le 01/12. OpenAmika : le code de son pont d'assistants (`servers/openamika-agents/`) et de son cerveau
(`brain/f_tools.py`), au commit `b40dfe2`. A2A 1.0 et MCP 2026-07-28 : leurs spécifications. Le reste : d'après la
veille, non relu.

**Ce que vaut OpenAmika comme preuve** : son pont n'est testé que contre de faux serveurs, aucun usage en service
n'est documenté. C'est un modèle écrit, pas un modèle mesuré.

| Question | OpenAmika (code lu) | A2A 1.0 | MCP 2026-07-28 |
|---|---|---|---|
| Dire au personnage qui sont ses agents | Une note par assistant, écrite par l'utilisateur dans la configuration, placée dans le prompt avec l'état de santé et ce qui attend une réponse | La carte d'agent, publiée par l'agent : nom, description, compétences | Non traité |
| Dire à l'agent qui lui parle | Aucun champ. Une consigne de configuration nomme le personnage et la personne (« You are working for Amika […] on behalf of her user ») | Un rôle par message ; l'identité relève de l'authentification, pas du message | Le serveur lie la demande à l'identité vérifiée, jamais à ce que le client déclare |
| Réponse typée | États : en cours, attend une approbation, attend une réponse, fait, échoué, arrêté. Chez un de ses deux assistants, la question est en partie déduite d'un « ? » final | Un seul état « entrée requise » pour la question et l'approbation ; fait, échoué, annulé, rejeté | Un résultat « entrée requise » qui liste ce qui manque ; l'appelant renvoie la même demande complétée |
| Répondre à une question | `answer(job, …)` : la même tâche reprend | Un message de plus, même identifiant de tâche | La même requête, rejouée |
| Trace avec auteurs | Un dialogue en mémoire : elle, l'assistant, la personne, le système. Rien n'est gardé sur disque (non trouvé) | L'historique de la tâche, un rôle par message | Aucune |
| Où se décide une autorisation | L'assistant la demande, la personne la tranche. Le personnage n'a aucun moyen d'approuver : seuls comptent les mots de la personne, recopiés et vérifiés par le code, ou un clic. Choix binaire : une fois, ou non | Chez l'agent qui exécute, selon l'identité authentifiée et ses propres règles | Chez le client, qui montre qui demande |
| Règle par outil | Trois niveaux par outil : seul, à confirmer, interdit | Non traité | Non traité |

**Corrections à la première lecture d'OpenAmika** (`2026-12-01-exposition-privee.md`, faite sur ses documents) : la
note sur un assistant n'est pas écrite « dans son ton » par le système, c'est un champ libre ; il n'y a pas « quatre
retours » mais les six états ci-dessus ; ses assistants ne sont pas aveugles sur qui leur parle, une consigne de
configuration le leur dit.

**Ce qu'aucune source ne dit** : un champ commun pour « au nom de qui » entre celui qui orchestre et celui qui
exécute ; comment prouver qu'une réponse vient bien de la personne (OpenAmika : la citation recopiée) ; un journal
gardé, commun, avec un auteur par message.

## 4. Une lecture commune [avis Claude]

Cette section est une interprétation, pas ses mots.

Le socle validé le 01/12 donne déjà presque tous les mots. Une demande confiée est un **traitement** du core : elle
a une cause (qui demande), un état, et elle est le **parent** de ce qui naît chez le poste (« la chaîne se lit de sa
phrase jusqu'à la carte », axe assistant § 2.7). L'axe la rangeait à sa dernière étape. Les droits y sont laissés
ouverts, avec leur prise : « une sorte, une cause, et le module qui refuse ».

| Ce que l'agent répond | L'état du socle |
|---|---|
| « C'est fait » | fait, avec son résultat |
| « Il y a une carte à valider » | la demande est faite ; la carte est un traitement enfant, proposé |
| « Je n'ai pas pu » | échoué, avec sa raison |
| « Il me manque une information » | aucun : « en attente » y désigne une ressource (un plafond, une pause), « proposé » une carte |

Lu ainsi, ce chantier n'ajoute pas un système : il fait entrer la demande confiée dans le socle, et accroche les
droits à la sorte et à la cause. Un seul mot manque au socle : celui de la question.

## 5. Les points à trancher

Chaque point dit la question, ce que les sources en disent, notre contexte, et une recommandation.

### 5.1 Ce que les quatre points demandent

**P1. La demande confiée devient-elle un traitement du core dès maintenant ?**

- *Les sources.* A2A et OpenAmika font de la demande un objet à part : un identifiant, des états, un historique.
- *Notre contexte.* Aujourd'hui la demande n'existe qu'après la réponse, et rien de ce qu'elle fait naître ne s'y
  relie. L'axe assistant la plaçait en dernière étape, indépendante des autres.
- **Recommandation : oui, c'est la première pierre.** Son identifiant voyage vers le poste, et ce qui naît là-bas la
  nomme comme parent. Sans elle, ni la réponse ni le Journal n'ont où s'accrocher.

**P2. Comment l'agent dit-il son retour ?**

- *Les sources.* OpenAmika, A2A et MCP rendent un état, pas un texte. Là où OpenAmika déduit une question d'un « ? »
  final, son propre code le signale comme un pis-aller.
- *Notre contexte.* Le résumé libre est le seul retour. La règle du projet depuis le 26/11 : un geste ne dépend pas
  de la compréhension du modèle.
- **Recommandation : l'agent déclare son retour par un outil, jamais par son texte.** Trois retours pour commencer :
  fait, question, carte ; l'échec existe déjà. L'avancée en cours de route attend un besoin réel.

**P3. « Il me manque une information » : quel mot au socle ?**

- *Les sources.* OpenAmika a deux états distincts, la question et l'approbation. A2A et MCP n'en ont qu'un pour les
  deux.
- *Notre contexte.* Le socle a dix états, validés le 01/12, qu'aucun poste n'emploie encore tous. « En attente » y
  attend une ressource et se résout seul ; une question attend CrOliX et doit se voir parmi ce qui l'attend.
- **Recommandation : un onzième état, celui de la question**, plutôt que de tordre « en attente » ou « proposé ».
  Nom proposé : « question » ; CrOliX peut le changer. C'est maintenant que l'ajout coûte le moins.

**P4. La réponse de CrOliX reprend-elle la même demande ?**

- *Les sources.* Oui partout : même tâche chez A2A et OpenAmika, même requête rejouée chez MCP.
- *Notre contexte.* Aujourd'hui sa réponse part comme une demande neuve. Lun'Acedia retrouve la question dans son fil
  du jour ; Lun'Avaritia n'a pas de fil.
- **Recommandation : oui, la même demande, par son identifiant.** D'abord chez Lun'Acedia seule. Une seule ligne au
  Journal porte alors tout l'échange.

**P5. Comment l'agent sait-il qui lui parle ?**

- *Les sources.* OpenAmika le dit par une consigne fixe de configuration. A2A et MCP renvoient à l'identité
  vérifiée par la liaison, et MCP interdit de croire ce que l'appelant déclare de lui-même.
- *Notre contexte.* Le core signe déjà la cause d'une action directe ; rien de tel pour une demande à l'agent. Une
  carte acceptée perd celui qui avait demandé.
- **Recommandation : la même cause signée, sur la demande à l'agent.** Elle dit qui demande (Natsume, pour CrOliX) et
  par où (écrit, voix, routine). Les consignes de l'agent ont deux formes : CrOliX à l'écran du poste, ou Natsume
  qui demande pour lui. La carte née de la demande garde cette cause.

**P6. Où vit ce qui présente l'équipage à Natsume ?**

- *Les sources.* OpenAmika : une note par assistant, réglée par l'utilisateur. A2A : l'agent publie lui-même ce
  qu'il est.
- *Notre contexte.* Le rôle de chaque poste est écrit dans le code du core, contre la règle « rien en dur ». Le nom,
  le ton et le contexte d'un agent sont des réglages de son poste (décision du 28/10, d'avant le recadrage : les
  sources la confirment).
- **Recommandation : deux parts.** Ce que l'agent est (son nom, son rôle) : le poste le publie, comme un fait. Ce
  qu'il est pour Natsume (une note, dans les mots de l'instance) : un réglage du core, dans l'Atelier. Rien de tout
  cela ne reste dans le code.

**P7. Qu'écrit le Journal ?**

- *Les sources.* OpenAmika tient un dialogue avec un auteur par ligne, en mémoire seulement. A2A garde l'historique
  de la tâche.
- *Notre contexte.* Le Journal est une vue calculée depuis les faits (axe assistant § 2.6). Il est écrit par le
  code, dans le registre neutre (`standards/ecriture.md`, du 25/11, d'avant le recadrage : à confirmer avec ce
  point).
- **Recommandation : deux lignes d'étape, calculées depuis les faits de la demande**, chacune avec son auteur :
  « Natsume demande à l'agent de Lun'Acedia : … », puis « L'agent de Lun'Acedia répond : fait », ou sa question, ou
  sa carte. Une demande en cours se voit dès son départ.

### 5.2 Les décisions du 29/11, reposées

Elles ont été prises dans lun-docs#242, avant le recadrage. Aucune n'est tenue pour acquise.

**R1. La carte est un produit fini** (29/11) : ce qui manque se demande avant, et CrOliX seul la corrige en validant.

- *Les sources.* Approuver ou refuser est binaire chez OpenAmika et dans le SDK d'agents lu. Un cadre cité par la
  veille permet aussi de modifier.
- *Notre contexte.* Le socle ne dit rien de contraire : une carte est un traitement proposé.
- **Recommandation : garder.**

**R2. Natsume demande d'abord ce qui manque, le poste en filet** (29/11). Le premier lot est codé et fusionné.

- *Les sources.* Chez MCP, A2A et OpenAmika, c'est celui qui exécute qui dit ce qui lui manque. Aucune ne fait
  vérifier d'avance par celui qui orchestre.
- *Notre contexte, mesuré le 29/11.* Sur les champs que le poste déclare, la question de Natsume est fiable : 60 sur
  60 pour un créneau sans jour ou sans heure, 6 sur 6 pour un mail sans destinataire. Son prix : un créneau complet
  n'est confié avec ses mots que 29 fois sur 40 (seuil : 36), avec six questions de trop. Le filet du poste n'a
  jamais été codé.
- **Recommandation : garder les deux voies, et coder celle qui manque.** La question de Natsume reste pour les
  champs déclarés, où elle est mesurée. La question typée du poste (P2, P3) couvre ce que lui seul peut voir : c'est
  elle que les sources décrivent.

**R3. Trois niveaux de droit, par poste et par effet** (29/11) : seule, montrer d'abord, jamais.

- *Les sources.* OpenAmika a les trois mêmes niveaux, par outil. Le SDK d'agents lu pose la règle par outil aussi.
- *Notre contexte.* Depuis le socle, l'unité est la sorte de traitement, qui déclare déjà si elle se défait, se
  tient ou est définitive. Les mots de CrOliX du 30/11 demandent le même droit pour Natsume et pour l'agent du poste.
- **Recommandation : garder les trois niveaux, changer la maille.** Un droit par sorte, avec une valeur de départ
  par effet. Le même droit vaut pour Natsume et pour l'agent du poste quand il agit pour elle.

**R4. Le core envoie le droit avec la demande** (29/11) ; le « à valider » forcé de Lun'Acedia disparaît.

- *Les sources.* Elles nuancent : A2A fait décider celui qui exécute, selon ses propres règles, et MCP met en garde
  contre ce que l'appelant déclare. OpenAmika, lui, tient ses règles au centre.
- *Notre contexte.* Centraliser au core est une décision du 01/12. Une seule personne, une seule instance : la
  liaison appairée est la seule garde, comme pour les actions directes. Le module du poste est déjà le seul endroit
  qui écrit.
- **Recommandation : garder, en le disant ainsi.** Le droit est une donnée du core, réglée dans l'Atelier. Il
  voyage avec la cause signée. Le module du poste l'applique et refuse. Un poste seul garde son propre réglage.

**R5. La table des ordres commence par les sept gestes sur une carte** (29/11) : le code tranche, pas le modèle.

- *Les sources.* OpenAmika l'appuie nettement : son personnage n'a aucun moyen d'approuver, seuls les mots de la
  personne comptent, recopiés et vérifiés par le code.
- *Notre contexte.* À la voix, rien ne se tranche aujourd'hui.
- **Recommandation : garder, hors de la première marche.** La vérification par citation est à reprendre à ce
  moment-là.

**R6. L'envoi reste à part, au niveau « jamais »** (29/11).

- *Les sources.* La norme des messageries fait tenir l'envoi par celui qui envoie (décision du 01/12 sur la tenue).
- *Notre contexte.* Aucun agent n'envoie aujourd'hui.
- **Recommandation : garder, hors de ce chantier.**

### 5.3 Le périmètre et l'ordre

**S1. La première marche.**

- *Notre contexte.* Ranger un mail est la seule sorte déjà écrite sur le module, et prouvée de bout en bout.
- **Recommandation : un seul flux, sur cette sorte.** CrOliX demande à Natsume de ranger un mail. La demande part
  comme un traitement, avec sa cause. L'agent de Lun'Acedia range, ou pose sa question, ou rend une carte. Le Journal
  écrit la demande et la réponse. Le droit de cette seule sorte est écrit, sans quoi la cause « natsume » reste
  refusée. Preuve : les deux vrais serveurs et un vrai modèle.
- *Dehors* : l'écran des droits dans l'Atelier (une table de départ suffit), Lun'Avaritia, les gestes à la voix,
  l'envoi, la note sur l'équipage si elle demande un écran.

**S2. La place dans l'axe assistant.**

- *Notre contexte.* L'axe prévoit en étape 2 « la forme d'un fait et ce que chaque sorte déclare, écrits au
  contrat ». Ce chantier ajoute au contrat la cause sur la demande, le retour typé et le droit.
- **Recommandation : avant les étapes 3 à 6, et l'étape 2 s'écrit avec lui.** Les sortes suivantes naîtront ainsi
  avec leur droit et leur auteur, au lieu d'y revenir.

## 6. Les réponses de CrOliX

**Le 01/12, une seule réponse pour l'ensemble**, dans ses mots : « je ne vais pas valider un à un les points (trop).
Si tes recommandations se basent sur des faits testés ou des sources confrontées, je les valide telles que
proposées. »

Chaque point est donc classé selon ce sur quoi sa recommandation repose. Un point qui ne remplit pas la condition
n'est pas validé : il reste une hypothèse de travail **[avis Claude]**, que le plan fera contester ou mesurer.

| Point | Sur quoi la recommandation repose | État |
|---|---|---|
| P1. La demande confiée, un traitement du core | A2A (spécification lue), OpenAmika (code lu) | validé sous sa condition |
| P2. Le retour déclaré par un outil | Les trois sources rendent un état ; OpenAmika signale sa déduction comme un pis-aller | validé sous sa condition |
| P4. La réponse reprend la même demande | Les trois sources, unanimes | validé sous sa condition |
| P5. La cause signée sur la demande à l'agent | A2A et MCP : l'identité vient de la liaison vérifiée ; OpenAmika : une consigne | validé sous sa condition |
| P6. L'équipage : le poste publie, le core règle la note | A2A (la carte d'agent), OpenAmika (la note de configuration) | validé sous sa condition |
| R1. La carte, produit fini | OpenAmika (code lu) et un SDK d'agents (page lue) : approuver est binaire | validé sous sa condition |
| R2. Les deux voies pour ce qui manque | Notre mesure du 29/11, et les trois sources | validé sous sa condition |
| R5. La table des ordres, les gestes d'abord | OpenAmika (code lu) : seuls les mots de la personne, vérifiés par le code | validé sous sa condition |
| R6. L'envoi à part, « jamais » | La norme des messageries, lue pour le cadrage de l'axe | validé sous sa condition |
| P3. Un onzième état pour la question | Les sources sont partagées : deux états chez OpenAmika, un seul chez A2A et MCP | hypothèse |
| P7. Deux lignes d'étape au Journal | Aucune source ne garde un journal commun avec auteurs. Repose sur ses mots du 01/12 | hypothèse sur la forme ; le principe est le point 4 qu'il a validé |
| R3. Le droit par sorte de traitement | Les trois niveaux sont appuyés (OpenAmika, par outil). La maille « sorte » vient du socle, pas d'une source | niveaux validés ; maille en hypothèse |
| R4. Le core envoie le droit | Appuyé en partie : A2A fait décider celui qui exécute selon ses propres règles | hypothèse |
| S1. La première marche | Un choix de périmètre, sans source | hypothèse |
| S2. Avant les étapes 3 à 6 de l'axe | Un choix d'ordre, qui modifie l'ordre validé le 01/12 | hypothèse |

**Ce que le plan a fait des six hypothèses**, après contestation le 01/12
(`docs/plans/2026-12-01-core-centre-de-commande-premiere-marche.md`, « Ce que le contradicteur a dit ») :

- **S1 tombe.** Le contradicteur a jugé la marche trop grosse : elle est coupée en trois. **A** : qui demande, la
  réponse typée (fait, échec, carte), le Journal ; toute écriture passe encore par une carte. **B** : la question et
  la reprise. **C** : le droit.
- **P3** (un état pour la question) se tranche en B, après une mesure avec un vrai modèle.
- **R3 et R4** (la maille du droit, son chemin) se tranchent en C. Le contradicteur note qu'une seule sorte existe :
  un seul réglage suffirait d'abord.
- **P7 et S2** restent en jeu dans A : le contradicteur les juge tenables.
- Des points validés, deux sont précisés par le code relu : P5, la cause est lue sur la demande à l'agent seulement,
  la route des actions directes ne change pas (lun-acedia#149) ; P6, le rôle publié par le poste prime, et le core
  garde sa table pour un poste qui ne publie rien.

CrOliX valide le plan de la marche A en une fois.

## 7. Ce que ce chantier ne porte pas

- Agir sur le PC : gelé le 01/12.
- L'équipage rendu visible dans la présence. Une référence pour ce jour-là : OpenAmika dessine le côté de ses
  assistants sur une petite figure à part, avec six attitudes (reçoit, réfléchit, parle, surprise quand il y a une
  question ou une approbation, contente, inquiète). Sa voix et son corps sont publiés sous une licence d'usage
  personnel : ils se lisent, ils ne se reprennent pas.
- Les étapes 2 à 6 de l'axe présence (lun-docs#261).
- Le dessin des écrans : ils lisent des vues ; leur forme vient après le modèle.

## 8. Non vérifié

- OpenAmika en service avec de vrais assistants : ses tests tournent contre de faux serveurs.
- La fin de la spécification A2A (ses annexes), et la page MCP sur la demande d'information dans sa version datée :
  c'est le brouillon qui a été lu.
- Les cadres cités d'après la veille seule, non relus.
- Le poids, dans les consignes de Natsume, de ce qui présente l'équipage.
- Ce que coûte la reprise d'une même demande chez Lun'Avaritia, qui n'a pas de fil.
- Les fiches de flux d'avant le 30/11 qui décrivent une demande confiée (`docs/flux/02`, `03`, `13`) : elles sont à
  éprouver comme le reste, et n'ont pas servi de source ici.
