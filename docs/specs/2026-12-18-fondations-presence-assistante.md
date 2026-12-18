# Les fondations : la présence et l'assistante

> Point méthodique du 18/12, pour lun-docs#334, demandé par CrOliX. **État : analyse compilée et confrontée à la
> veille ; les questions de la section 6 lui remontent une par une, sa réponse s'écrit sous chacune.**
> Rien n'est décidé ici tant qu'une question n'a pas sa réponse. Ce qui est écrit comme un choix est un
> **[avis Claude]**. Le dépôt du core est fermé : ce texte décrit des mécanismes vus de l'extérieur.

## 1. Pourquoi ce point

Le 18/12, CrOliX lit pour la seconde fois de vraies réponses de Natsume, cette fois le service contre une version
sans outil ni règle d'action (lun-docs#332). Son verdict : « globalement mieux », mais les deux versions restent
« très semblables, à quelques exceptions ». Il prend alors de la hauteur, en ses mots :

- on construit en même temps deux systèmes qui pourraient exister séparés : une présence IA, comme OpenAmika, et
  un logiciel de gestion dopé à l'IA, « un Jarvis connecté à la vie numérique de l'utilisateur » ;
- les problèmes d'aujourd'hui viennent du concours entre ces deux axes, qui « se mangent l'un l'autre » ;
- on fonce dans un mur : il faut « se repositionner et revoir les fondations du projet ».

## 2. Ce que nos fondations disent

Quatre textes, écrits par nous, soudent les deux systèmes ou les séparent.

1. **La vision** (`vision.md`) : « une présence rendue possible par l'IA, dont la tâche est d'assister CrOliX au
   quotidien », « à la frontière entre Jarvis (Iron Man) et Neuro-sama (Vedal) », « elle reste une assistante, quel
   que soit son ton ». Une seule entité, les deux rôles à la fois.
2. **Le pilotage** (dit le 24/11) : Natsume est la manageuse, les postes sont ses agents, CrOliX est le CEO qui
   n'échange qu'avec elle ; il ne doit jamais passer par l'écran d'un poste pour décider.
3. **Son caractère** : il la définit par son métier. Elle s'occupe de ses affaires, avec la fierté de ce métier, et
   ses exemples de ton sont des scènes de travail.
4. **L'usage cible**, qui sépare déjà : le 05/11, « mobile en assistante le jour ; le soir, app de présence sur le
   desktop, conversation naturelle » ; le 26/11, la voix d'abord sur le desktop, tout par le panneau en déplacement,
   où il est les trois quarts du temps.

Les trois premiers fusionnent ; le quatrième décrit deux moments distincts. Le service a suivi les trois premiers.

## 3. Où les deux axes se mangent

| Point de collision | Ce qui est mesuré ou constaté |
|---|---|
| Qui elle est | Même sans aucun outil, elle traite une annonce comme un dossier : 9 offres sur 10 au contrat signé (18/12) |
| Un seul appel pour parler et agir | 21 réponses sur 55 nomment une carte ou un poste ; aucune sans outils (18/12) |
| Ce qu'elle perçoit à chaque tour | 22 réponses sur 55 annoncent l'état des cartes sans qu'on le demande (18/12) ; 27 sur 30 les ramenaient avant le remède du matin |
| Les exemples de son caractère | Un détail d'un exemple de travail revient comme un souvenir (18/12) |
| Tout passe par elle | Chaque geste doit exister à la voix, à l'écrit et au panneau ; trancher à la voix est encore verrouillé |
| Le modèle | La voix veut un petit modèle rapide ; l'assistante veut des règles, et une règle ajoutée échoue sur ce modèle (07/12, 08/12) |
| Le temps | La présence ne s'éprouve que chez lui, au desktop ; l'assistante s'éprouve partout, mais attend les soirées |

Dans l'autre sens, la présence coûte aussi à l'assistante : chaque règle d'action est écrite pour tenir à la voix,
et chaque retrait fait pour le naturel doit repasser les mesures de la demande confiée.

## 4. Ce qui est déjà séparé

- **La gestion existe à part** : Lun'Acedia a son agent, ses écrans, son tri ; Lun'Avaritia sa bibliothèque ; la
  nuit, la lettre du matin, les cartes et le panneau du core tournent sans conversation.
- **La présence existe à part** : Lun'Luxuria est le corps ; le core porte l'identité, l'humeur, la mémoire de la
  relation.
- **Le seul point de fusion** : le tour de conversation du core, où la même Natsume est la présence et le guichet.
- **Des prises existent dans le service** : chaque tour connaît sa surface, voix ou écrit ; des modes existent ; un
  outil est déjà offert selon la surface ; quand un outil a répondu, elle parle déjà dans un appel sans outils.

## 5. Ce que la veille établit

Lu le 18/12 par un agent de veille, sans qu'aucune préférence lui soit donnée : la base de veille (fiches des
compagnons, des assistants, de la personnalité, des agents, de l'architecture) et le dépôt de la référence. Aucune
vérification sur internet : ce qui suit vaut ce que valent les fiches, sauf OpenAmika, relu dans son dépôt.

- **Presque tous choisissent un camp.** Une douzaine de projets font la présence seule (Neuro-sama, Open-LLM-VTuber,
  les compagnons grand public), une vingtaine la gestion seule (tri de mail, automatisation, agents sans
  personnage). Cinq seulement touchent les deux.
- **Deux formes de mélange existent, pas trois.**
  - *Un seul personnage qui fait tout dans le même tour* : AIRI, avec des validations affichées comme des cartes
    dans la conversation. C'est notre forme. Livrée, pas éprouvée par l'usage.
  - *Un personnage qui parle, des agents à part qui agissent* : OpenAmika, seule. Elle parle toujours la première ;
    les agents sont des programmes séparés, avec leurs propres données, qui ne s'adressent jamais à l'utilisateur :
    avancement, questions, validations et résultats passent par elle. Un greffier relève, après sa réponse, ce
    qu'elle a accepté de faire, citation de la demande à l'appui. Son personnage n'est pas défini comme une
    assistante, et ce qu'on ne lui a pas demandé, elle ne le fait pas d'elle-même.
- **Aucun projet de la veille ne bascule un même personnage entre des registres** selon la surface, l'heure ou
  l'activité. Le plus proche est un conseil de Home Assistant : un assistant séparé pour l'administration, parce
  que ses outils « agissent sans demander ». Ce sont deux assistants, pas deux registres.
- **Le seul lien écrit entre personnalité et utilité** : la fidélité d'un personnage baisse dans les longues
  conversations tournées vers un but, et cela se paie en suivi des consignes.
- **Rien n'est prouvé par l'usage pour le mélange.** Les présences seules le sont (Neuro-sama, Tolan) ; OpenAmika
  date du 03/11/2026 et la veille n'en a aucun retour d'usage.
- **Les trous** : aucune mesure de la friction entre personnalité et utilité chez un assistant ; rien sur le
  naturel de la conversation ni sur les propositions non demandées ; rien sur deux produits partageant une mémoire.

**Ce que cette lecture change à l'analyse.** L'option des deux registres, que Claude recommandait avant de lire la
veille, n'a aucun précédent. Et la référence de la présence ne sépare pas le canal, elle sépare les rôles : tout
passe encore par elle, mais elle n'est pas celle qui fait, ni définie par ce qu'on lui confie.

## 6. Les questions, une par une

Chaque question porte ses sources, notre contexte, les options et un avis. La réponse de CrOliX s'écrit dessous.
Les questions 2 à 9 ont été récrites le 18/12 après sa réponse à la première. Seule la question en cours est
développée ; les suivantes le sont quand leur tour vient.

### Question 1. Quel rapport entre la présence et l'assistante ?

- **Sources** : sections 2 à 5.
- **Options** :
  1. *Le statu quo* : une seule Natsume qui parle et agit dans le même tour. La forme d'AIRI, et la nôtre.
  2. *Elle parle, d'autres agissent* : la forme d'OpenAmika. Natsume est une présence, définie par qui elle est et
     non par son métier. La gestion est le système derrière elle : les postes, leurs agents, la nuit, les cartes.
     Tout peut encore passer par elle, mais seulement ce qu'il demande ; ce qu'il n'a pas demandé, elle ne le
     propose pas.
  3. *L'assistante d'abord* : Natsume est un Jarvis avec un ton ; la présence attend l'après-VIP.
  4. *Une seule Natsume, deux registres* selon l'endroit où il lui parle. Tirée de son usage, sans précédent dans
     la veille.
  5. *Deux produits* : la présence d'un côté, le logiciel de gestion de l'autre, reliés par la mémoire seulement.
- **[avis Claude]** : l'option 2. Trois raisons. C'est la seule forme de mélange décrite en détail, et celle de la
  référence déjà retenue pour la présence. Elle garde l'entité unique de la vision et l'image de la manageuse, prise
  au sérieux : une manageuse entend une demande et la confie, elle ne récite pas les outils de son équipe. Et elle
  répond à ce que la mesure du 18/12 montre : retirer les outils ne suffit pas, c'est ce qu'elle est qui doit
  changer. L'option 4 est écartée parce qu'elle contient l'option 2 (une vraie demande faite en présence doit bien
  être confiée) et y ajoute deux consignes à tenir. **Ce qui reste une hypothèse** : que cette forme donne des
  réponses qu'il trouvera naturelles ; elle n'est éprouvée par l'usage ni chez nous ni chez la référence.
- **Ce que l'option 2 coûte** : un passage de plus pour décider de l'action, donc la décision « deux appels au plus
  par tour » à rouvrir ; son caractère à récrire sans son métier, ce qui est son texte à lui ; une garde pour
  qu'elle ne dise jamais « c'est fait » avant que ce le soit.
- **Réponse de CrOliX (18/12, donnée comme non définitive)** : aucune des cinq telle quelle. Il va plus loin que
  l'option 2 : **deux parties**. Devant, Natsume, « la vtubeuse », l'être à qui il parle. Derrière, cachée, toute la
  logistique de l'assistant dans **un unique outil de type Jarvis**, qui peut garder un agent manageur et des
  sous-agents par pôle de travail. Une barrière entre « à qui je parle » et « qui traite » : le core ne serait plus
  Natsume, mais un outil. Voir la section 6 bis pour ce qu'il a précisé.

### Question 2. Par où passe-t-il pour gérer ?

Natsume reste-t-elle la seule porte de la gestion, ou la régie a-t-elle la sienne ?

- **Sources** : son but ultime, « retirer toute interface et toute manipulation manuelle », avec un repli sur le
  mobile ; l'usage du 26/11, la voix au desktop et tout par le panneau en déplacement ; OpenAmika, où les agents ne
  s'adressent jamais à l'utilisateur ; la règle du 24/11, le CEO n'échange qu'avec la manageuse.
- **Options** :
  1. *Une seule porte* : tout se demande à Natsume, à la voix ou à l'écrit ; la régie n'a qu'un panneau de secours.
  2. *Deux portes de plein droit* : Natsume, et le panneau de la régie, qui suffit seul à tout faire.
  3. *Deux interlocuteurs* : Natsume pour la présence, et l'agent de la régie à qui il parle directement pour gérer.
- **[avis Claude]** : l'option 2. Natsume est la porte de la voix et de la conversation ; le panneau de la régie est
  une porte entière, pas un secours, parce qu'il est en déplacement les trois quarts du temps et que la voix ne
  voyage pas. L'option 3 recrée deux personnages à tenir ; l'option 1 fait dépendre toute la gestion de la partie
  la plus fragile aujourd'hui.
- **Réponse de CrOliX (18/12, pas de décision fixe)** : cela dépend d'une recherche, la scène de Natsume sur
  mobile. Il cite OpenAmika, des applications de présence, la mascotte Mora des téléphones RedMagic. Aujourd'hui le
  core et chaque poste ont leur interface, reliées par des liens depuis le core : « en vrai ce n'est pas pratique ».
  Il voit deux possibilités : ne passer que par Natsume, quel que soit le support ; ou accepter de parler
  directement à la régie, donc perdre sa voix là où Natsume n'est pas disponible. **Recherche rendue le 18/12,
  ci-dessous ; la question reste ouverte.**
- **La recherche : la scène de Natsume sur mobile** (agent de veille, dépôt de la référence relu, neuf
  recherches) :
  - *OpenAmika n'a pas d'application mobile.* Le téléphone ouvre la page de l'avatar dans son navigateur, par un
    réseau privé ; le micro et le haut-parleur sont au téléphone, tout le reste (oreilles, voix, mémoire, yeux)
    tourne sur le PC, qui doit avoir une carte graphique et rester allumé. « Entièrement sur mobile » ne se trouve
    ni dans son dépôt ni ailleurs.
  - *Notre corps est déjà à moitié une page web* : le micro, la détection de voix, la scène et la liaison au serveur
    tournent dans un navigateur. Ce qui reste lié au PC : la transcription, la synthèse, la conversion de voix, et
    la fenêtre.
  - *Trois formes* : tout sur le téléphone (la transcription y tient, la synthèse y est plus lente que la parole,
    sa voix propre n'y est mesurée nulle part) ; le téléphone en client léger d'une machine à la maison (sa voix
    est gardée, mais la machine doit être allumée et joignable ; aucun délai publié) ; la voix chez un fournisseur
    en ligne (rapide, payante, et ce n'est plus son timbre).
  - *Mora* : la mascotte d'un espace de jeu, alertes et rappels ; où tourne son modèle n'est écrit nulle part.
  - *Non trouvé* : un compagnon vocal publié qui garde sa voix propre sur un téléphone seul.
- **[avis Claude] après la recherche** : sa voix sur mobile est possible sous une seule forme aujourd'hui, le client
  léger, et à une condition, une machine à carte graphique allumée chez lui. Hors de cette condition Natsume reste
  joignable à l'écrit, comme aujourd'hui : ce qu'on perd alors est sa voix et sa scène, pas elle. Les deux
  possibilités de CrOliX se rapprochent : Natsume est la porte partout, à la voix quand sa chaîne vocale est
  joignable et à l'écrit sinon ; le panneau de la régie reste la porte de ce qui se regarde et se traite en nombre.

### Question 3. Que dit la régie à Natsume sans qu'il le demande ?

- **Sources** :
  - la mesure du 18/12 : 22 réponses sur 55 annoncent l'état des cartes sans qu'on le demande ; avant le remède du
    matin, 27 sur 30 ramenaient les cartes dans une conversation sans rapport ;
  - notre socle : une urgence se dit en premier, même au milieu d'autre chose ;
  - OpenAmika : ce qu'elle sait de ses agents est un bloc court et vivant, les tâches en cours, un résultat tout
    juste arrivé, un agent injoignable ; rien d'autre ;
  - la veille : une mémoire qui injecte des souvenirs sans rapport échoue une fois sur deux, et la fidélité d'un
    personnage baisse dans les conversations tournées vers un but.
- **Options** :
  1. *Rien* : elle ne sait de la gestion que ce qu'il lui dit, ou ce qu'elle va demander.
  2. *Les urgences, et le sort de ce qu'elle a confié* : une urgence passe la barrière ; ce qu'elle a transmis lui
     revient (en cours, fait, refusé), pour qu'elle ne dise jamais « c'est fait » à tort.
  3. *En plus, un mot de sa journée* : quelques phrases écrites par la régie, en prose et sans liste (une journée
     chargée, une chose attendue arrivée), pour qu'elle le ressente sans le traiter.
  4. *Tout, comme aujourd'hui* : la liste des cartes, les résultats, les comptes.
- **[avis Claude]** : l'option 2 d'abord, l'option 3 ensuite et mesurée. La mesure montre qu'une liste donnée
  devient une proposition ; l'option 2 est ce que fait la référence. L'option 3 est ce que demande « une capacité de
  ressentir », mais c'est un ajout dont rien ne dit qu'il ne ramène pas le défaut : il se joue sur de vraies
  réponses avant d'entrer. Dans l'autre sens, de Natsume vers la régie, rien ne change : ses mots à lui, recopiés
  tels quels, comme aujourd'hui et comme la référence.
- **Réponse de CrOliX** :

### Question 4. Qui est Natsume sans son métier ?

Son caractère n'est plus défini par ce qu'on lui confie. Ce qui reste, ce qui s'ajoute, et qui écrit ce texte.

### Question 5. Quelle forme pour la régie ?

Un seul agent et des outils, ou un manageur et des sous-agents par pôle ; nos modules regroupés, ou un projet de
type Jarvis existant qui reçoit nos modules. Demande d'abord un inventaire de nos pièces et une lecture de ces
projets.

### Question 6. Qu'est-ce qu'une pièce valide ?

Le critère qui dit ce qui se garde : en service, testé, éprouvé par son usage, ou seulement utile à la cible.

### Question 7. Les règles de travail : quoi, et quand ?

Les normes de lun-docs, les règles des sous-agents, les hooks. Avant la restructuration, ou écrites pour elle.

### Question 8. L'approche : d'où repart-on ?

Posée en dernier, sur sa demande. Archiver les dépôts et rassembler les pièces valides dans une structure neuve, ou
poser la barrière devant le système actuel et simplifier derrière.

### Question 9. Que devient `vision.md`, et qu'est-ce qui remplace l'échéance ?

La récriture de la vision dans la même PR ; l'échéance du 31/12 tombe (section 6 bis) : ce qui dit, à sa place,
qu'une étape est atteinte.

## 6 bis. Ce que CrOliX a précisé le 18/12

Dit en développant sa pensée, « à ne pas prendre comme réponse définitive » :

- **Le but** : « créer un être intelligent, fort d'une personnalité, d'une mémoire, d'une capacité de ressentir, qui
  sera mon bras droit au quotidien ». Le but ultime : retirer au plus toute interface et toute manipulation manuelle
  de son quotidien, avec un repli sur le mobile.
- **L'origine du royaume** : il voulait proposer les satellites comme des outils open source. Cette volonté est
  tombée entre-temps ; l'architecture qu'elle justifiait est restée.
- **Son doute** : un royaume de six ou sept applications est peut-être un anti-patron ; Lun'Luxuria y est une
  exception qui lie bizarrement le core opérationnel et la présence.
- **Ses références, en deux familles** : les compagnons de type OpenAmika, bons dans leur rôle de discussion ; les
  projets de type Jarvis, centres de commande qui gèrent tout par des agents.
- **L'échéance du 31/12** : « totalement arbitraire, on peut la drop sans problème ».
- **Sur l'approche**, pas tranchée : dans l'immédiat, il serait d'avis d'archiver les dépôts, en rassemblant les
  pièces valides pour la restructuration. Il veut d'abord améliorer les règles de travail.
- **[avis Claude]**, rendu le 18/12 : la cible en deux parties, oui ; ne pas repartir de zéro ; récrire les règles
  de travail pour la cible plutôt qu'avant elle. L'approche se tranche à la question 8.

## 7. Ce qui n'est pas vérifié

- Qu'un registre de présence, sans le métier dans son caractère ni les cartes dans ce qu'elle perçoit, donne des
  réponses que CrOliX trouvera naturelles : rien ne l'a mesuré.
- La mesure du 18/12 est à l'écrit, sur un seul modèle, et son classement est celui de la session.
- L'archive du premier écosystème n'a pas été lue, sur sa demande : elle n'est citée que comme une image.
