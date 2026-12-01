# Exposition : tout en privé, un monde d'équipage

> **État :** proposition du 01/12, à valider par CrOliX (#264). Rien n'est décidé ni basculé.
> À la validation, elle devient l'ADR 0015 et remplace l'[ADR 0010](../../adr/0010-lun-luxuria-publique.md).

## Contexte

La [vision](../../vision.md) et l'[ADR 0010](../../adr/0010-lun-luxuria-publique.md) posent un core privé et des
satellites publics, chacun utilisable seul par n'importe qui. Le but était un entre-deux entre un projet tout privé et un projet
tout public : garder Natsume, offrir des outils, et s'ancrer dans une communauté.

Le 1er décembre, trois constats :

- **Rien ne va aujourd'hui vers une communauté** : aucune communication, zéro étoile et zéro fork sur les quatre
  dépôts publics. Le projet n'a qu'un utilisateur.
- **La promesse « utilisable seul » se paie à chaque chantier** : un mode seul à entretenir dans chaque satellite, un
  agent neutre, des plans coupés en une part publique et une part privée
  ([`standards/securite.md`](../../standards/securite.md)), des tests qui interdisent à un écran de nommer le core.
- **Ce qui a de la valeur n'est pas le code.** CrOliX l'a redit : Natsume est le commandant de bord, les agents des
  satellites sont des membres d'équipage, « pas juste des outils », avec un nom et un ton. Le projet construit un
  monde unique, notamment pour le stream. Un monde ne se publie pas en pièces détachées.

## Décision proposée

1. **Les dépôts de code passent en privé** : lun-acedia, lun-avaritia, lun-luxuria. lun-docs reste public et sert de
   journal de développement (retenu par CrOliX le 01/12). Le site reste public et ne renvoie plus vers les dépôts de
   code.
2. **La promesse « utilisable seul par quelqu'un d'autre » est retirée.** L'écosystème se construit pour une seule
   instance. Un poste continue de tenir quand le core est arrêté : c'est de la résilience, pas un produit.
3. **Chaque satellite peut porter un membre d'équipage** : un nom, un ton, un monde. Natsume reste le commandant de
   bord, et la seule personne entière de l'écosystème.
4. **Trois habitudes restent**, parce qu'elles coûtent peu et gardent possible une sortie publique : aucun secret dans
   le code, les données d'instance en réglage, un contrat net entre les services.
5. **Une version publique sort plus tard, à part** : dans un dépôt neuf, sans l'historique, sur décision de CrOliX,
   quand il y a quelque chose à montrer et un canal pour le dire.

## Points à trancher

| Point | Ce qui existe | Recommandation |
|---|---|---|
| Lun'Luxuria est-elle un membre d'équipage ? | Elle est le corps de Natsume ; son mode seul lui donne un agent à elle | Une exception : pas de personnage, c'est Natsume elle-même. Son mode seul n'a plus de raison d'être |
| Qui parle à CrOliX ? | Natsume seule a une voix ; les agents des postes écrivent des cartes et des lignes | Voir « Les échanges entre Natsume et son équipage » : la réponse de CrOliX du 01/12 va plus loin que la question |
| Où vit le lore de l'équipage ? | Le nom, le ton et le contexte d'un agent sont déjà des réglages | Il reste une donnée d'instance, même en privé : rien en dur |
| lun-docs passe-t-il en privé aussi ? | Il porte les plans, les standards et le plugin | **Non, retenu par CrOliX le 01/12** : il reste public, comme journal de développement |
| Que peut dire lun-docs d'un satellite devenu privé ? | La règle interdit « l'intérieur d'un dépôt privé », et `npm run check` cherche le nom de tout dépôt privé du registre suivi d'un chemin | **Validé par CrOliX le 01/12** : le core (et le site) fermés ; un satellite a son code fermé et son récit ouvert. Écrit dans `standards/securite.md`, appliqué par `tools/check-repo.mjs` et le registre |
| La protection de `main` | L'offre gratuite ne la donne pas à un dépôt privé : le core n'en a aucune | Prendre l'offre payante avant de basculer, ou accepter de s'en passer |
| Le site | Il renvoie vers le compte et vers les dépôts | Retirer les liens des dépôts, sans « à venir » : une promesse sans date |
| L'ordre | | Le site d'abord, puis la bascule, une fois les PR en cours fusionnées |
| Ce que ça change dans les flux | Voir la section suivante | Un cadrage à part, après les deux marches en cours |

## Le rôle de Lun'Luxuria, confronté aux sources

Notre coupe : le core pense et décide, et tout le texte de la parole passe par lui ; Lun'Luxuria écoute, parle, coupe,
et portera les sens et les mains. La veille et les projets publics lus le 01/12 la confirment, avec trois réserves.

| Ce que disent les sources | Chez nous | Ce qu'il faut en faire |
|---|---|---|
| L'écoute, la fin de tour et la coupure restent près du son, jamais chez un décideur distant (Home Assistant, AIRI, Pipecat) | Elles sont au corps | Rien : la coupe tient |
| Le cerveau doit savoir ce qui a été dit jusqu'où (Open-LLM-VTuber, Home Assistant) | Le corps rend le texte entendu à la coupure, et les signaux de la première marche | Rien : c'est ce que la marche en cours livre |
| La vue de l'écran et les actions s'exécutent côté application, le modèle propose (computer use) | Prévu au corps, par des cartes | Garder ; trancher où vont les captures avant de coder |
| OpenAmika isole les mains dans des agents à part, dessinés sur la scène par un second modèle | Les mains sont prévues dans le corps | Gelé par CrOliX le 01/12 : chantier hors planning, à revoir plus tard |
| OpenAmika fait tourner cerveau et parole sur le même PC ; aucune source ne mesure un cerveau distant sans carte graphique | Le core est sur le NAS, le corps sur le desktop | À mesurer sur le desktop : personne ne l'a prouvé ni réfuté |
| OpenAmika découpe les phrases côté parole, sur le flux du cerveau | Le core envoie des phrases déjà découpées | À revoir seulement si la mesure du premier mot le demande |
| Un modèle voix à voix décide lui-même de la coupure | Un modèle texte | Hors de portée aujourd'hui (anglais, grosse carte) : à suivre |

Non lu : le code de la couche parole d'OpenAmika, celui d'Open-LLM-VTuber et d'AIRI ; rien de public sur
l'architecture du VTuber tout privé pris en modèle.

## Les échanges entre Natsume et son équipage

Les mots de CrOliX, le 01/12 : « des échanges entre Natsume et son équipage », « leur donner la conscience d'être et
de à qui ils parlent ». Le flux ne masque pas l'agent : pas « Natsume trie le mail », mais « Natsume demande à l'agent
d'Acedia de trier le mail », puis « l'agent d'Acedia dit à Natsume que c'est fait », ou qu'il manque des informations.
Pas de mise en scène à l'écran pour le moment : c'est la nature de l'échange qui change.

Relevé dans le code le 01/12 :

| Ce que la vision demande | Ce qui existe | L'écart |
|---|---|---|
| Natsume connaît son équipage par son nom | Elle connaît le nom du poste. Le nom de l'agent est un réglage du poste, déjà publié par son état de santé et déjà écrit au Journal (« Confié à … ») | Elle ne connaît pas le nom de l'agent : elle « confie à un poste » |
| L'agent sait qui il est | Son nom, son ton et son contexte sont des réglages de l'instance ; son rôle est écrit dans ses consignes | Rien ne lui dit qu'il fait partie d'un équipage |
| L'agent sait qui lui parle | La demande arrive par `POST /agent` avec son seul texte. Le contrat accepte un `context`, que le core n'envoie pas. Les consignes de l'agent parlent à « l'utilisateur », que la demande vienne de l'écran ou du core | L'agent ne distingue pas Natsume de CrOliX |
| L'agent répond à Natsume : fait, ou il manque une information | Il rend un résumé en texte libre et des cartes. Les questions d'avant l'action sont posées par Natsume, d'après le catalogue du poste | Un manque vu par l'agent n'a ni état ni champ : il se perd dans le résumé |
| Le flux dit l'échange | Le Journal dit « Demandé par écrit. » puis « Confié à … » ; le retour est gardé sans ligne à lui. Le poste ne garde pas qui a demandé | La réponse de l'agent ne se lit pas comme une réponse |

La référence : OpenAmika dit à son personnage qui sont ses assistants, par une note écrite dans son ton. Chaque
assistant offre les mêmes gestes (demander, suivre, répondre, arrêter) et rend quatre retours : une avancée, une
question, une approbation à donner, un résultat. Ses assistants, eux, ne savent pas qui leur parle : la vision de
CrOliX va plus loin sur ce point.

Direction **validée par CrOliX le 01/12** (« je valide »), cadrée dans `2026-12-01-core-centre-de-commande.md`
(lun-docs#266), qui corrige aussi la lecture d'OpenAmika faite ici sur ses seuls documents :

1. Natsume reçoit le nom et le rôle de chaque agent, et lui « demande ».
2. Le core dit au poste qui demande, signé comme la cause d'une action ; les consignes de l'agent le disent.
3. L'agent rend une réponse adressée et typée : fait, il manque une information, une carte à valider.
4. Le Journal écrit la demande et la réponse, chacune avec son auteur.

Non lu : la boucle complète de l'agent de Lun'Acedia, les consignes de celui de Lun'Avaritia au-delà de leur première
ligne, le code d'OpenAmika (ses documents seulement).

## Ce que ça change dans les flux

Plusieurs choix du cadrage des traitements ([axe assistant](2026-12-01-axe-assistant.md), § 4) n'étaient gardés que
« pour qu'un poste marche seul ». Cette raison tombe. Rien ne change dans les deux premières marches en cours (un seul
écrivain, des faits qui montent) : elles sont la base dans les deux cas. Ce qui change vient après.

| Point de tension | Pourquoi il existait | Ce qu'il peut devenir | Recommandation |
|---|---|---|---|
| Une carte vit au poste, le core la relit et se corrige | Un poste devait décider sans core | Une carte vit au core, le poste exécute : le choix majoritaire des projets lus | Oui, à l'étape 3 de l'axe assistant, pas encore planifiée |
| Deux niveaux de droits : ceux de Natsume, ceux de l'agent du poste | Chaque poste portait sa propre sécurité | Une seule table des ordres, au core ; le module du poste l'applique et refuse | Oui : c'est le cadrage des droits, encore à écrire |
| Ce qui monte est appauvri, et le poste ne reconnaît pas son core | Le core pouvait être celui de n'importe qui | Le fait monte entier ; le poste connaît son core | Oui. Le masquage des secrets reste, avant qu'un modèle lise |
| Deux journaux, deux façons de défaire | Le poste avait son historique à lui | Les faits au poste, un seul Journal pour CrOliX | À cadrer : les écrans des postes restent |
| Un contrat versionné, des tests « poste neuf, core d'avant » | Des versions pouvaient se croiser | Tout se déploie ensemble : une seule version | Ne plus en écrire ; ne rien retirer maintenant |
| Un mode seul et un agent neutre par satellite | La promesse publique | Retirés, chantier par chantier | Oui, sans urgence |

**Validé par CrOliX le 01/12** : « ça me paraît mieux de centraliser demande et autorisation au core
(centralisation, vrai rôle du core) ». Les cartes et les droits vont au core, les postes exécutent. Le reste de
cette table reste à trancher.

**Qui porte quoi, après.** Le core décide : les droits, les cartes, le Journal, l'attention. Un poste exécute et
connaît son métier : ses objets, ses règles de métier, ses faits. Un membre d'équipage est un personnage et un métier,
pas une autorité.

**Ce qui ne bouge pas.** Un seul écrivain par poste. Des faits jamais modifiés. La sécurité par les cartes. Un contrat
net entre les services.

## lun-docs reste public : ce que ça règle, ce que ça ouvre

Relevé dans le code le 01/12. Le passage en privé est le geste de CrOliX, dépôts et images.

- **Rien ne casse.** La CI de cinq dépôts clone lun-docs sans jeton (`ci.yml` de lun-anima, lun-acedia, lun-avaritia,
  lun-luxuria et du site), et le site lit `registry.yaml` sur `main` par une adresse publique : les deux continuent.
- **Le site retire seul les liens** : il ne construit le lien d'un dépôt que si le registre le dit `public`. Passer les
  trois satellites à `prive` dans `registry.yaml` suffit pour ces liens ; restent ceux vers le compte.
- **La règle, réécrite avec le registre dans cette PR** (les trois satellites sont privés depuis le 01/12) : `standards/securite.md` interdit « l'intérieur d'un dépôt privé », et `tools/check-repo.mjs`
  lit dans le registre le nom de chaque dépôt `prive`. Dès que le registre dit les satellites privés, un plan qui cite
  un chemin de leur code est refusé. Le registre ne change donc qu'avec la règle.
- Non vérifié : combien d'écrits existants de lun-docs le contrôle refuserait, le quota de minutes de CI en privé
  (lun-luxuria a un job sur Windows), et le tirage des images par le NAS une fois les images privées.

## Conséquences

- Les plans ne se coupent plus en deux, et un écran peut nommer le core et Natsume.
- Le mode seul de chaque satellite peut être retiré, chantier par chantier, sans urgence.
- Le lore de l'équipage et le monde deviennent un travail à part entière, écrit dans lun-docs.
- La vitrine du code disparaît ; il reste le site. Les licences MIT des dépôts déjà publiés restent acquises à qui
  les a clonés.
- À vérifier avant la bascule : le quota de minutes de CI d'un dépôt privé, le tirage des images par le NAS, et le
  build du site, qui lit le registre de lun-docs sur `main`.
- À l'acceptation, se réécrivent : le « Principe d'architecture » de la vision, la section « Dépôts publics » de
  `standards/securite.md`, le skill `lun-ecosysteme` ; l'ADR 0010 passe à « remplacée par 0015 ».

## Alternatives écartées

- **Rester tel quel** : on continue de payer pour un public qui n'existe pas.
- **Déplacer la frontière** (un core neutre public, Natsume en couche privée) : séparer le core en deux est un gros
  chantier, et l'équipage, qui fait la valeur du monde, resterait exposé.
- **Tout publier** : le monde et Natsume sont ce que le projet garde.
