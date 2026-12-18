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
Les questions 2 à 7 dépendent de la première : elles sont posées ici dans leur forme la plus probable, et se
récrivent si la première en décide autrement.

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
- **Réponse de CrOliX** :

### Question 2. « Tout passe par Natsume » : la règle tient-elle encore ?

Passer par un écran pour gérer est-il un échec de la vision, ou un chemin de plein droit ?

### Question 3. Son caractère garde-t-il son métier ?

Quand elle est en présence : la fierté du métier et les exemples de travail restent-ils dans ce qu'elle est ? C'est
son texte à lui.

### Question 4. Que perçoit-elle quand elle est en présence ?

Les cartes, les urgences, les résultats des postes : tout, rien, ou les urgences seules.

### Question 5. Qui décide du registre, et que devient une vraie demande faite en présence ?

Par la surface, par un mode qu'il règle, ou par la demande elle-même.

### Question 6. Que garde le VIP du 31/12, et que devient la semaine d'usage ?

Ce qui est jugé du 24 au 31/12, et l'ordre des chantiers qui en découle.

### Question 7. Que devient la phrase de la vision ?

La récriture de `vision.md`, dans la même PR, une fois les six premières réponses écrites.

## 7. Ce qui n'est pas vérifié

- Qu'un registre de présence, sans le métier dans son caractère ni les cartes dans ce qu'elle perçoit, donne des
  réponses que CrOliX trouvera naturelles : rien ne l'a mesuré.
- La mesure du 18/12 est à l'écrit, sur un seul modèle, et son classement est celui de la session.
- L'archive du premier écosystème n'a pas été lue, sur sa demande : elle n'est citée que comme une image.
