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

1. **Tous les dépôts passent en privé** : lun-docs, lun-acedia, lun-avaritia, lun-luxuria. Le site reste public et ne
   renvoie plus vers les dépôts.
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
| Qui parle à CrOliX ? | Natsume seule a une voix ; les agents des postes écrivent des cartes et des lignes | Natsume reste la seule voix. L'équipage s'exprime par écrit, dans son ton ; Natsume peut le citer |
| Où vit le lore de l'équipage ? | Le nom, le ton et le contexte d'un agent sont déjà des réglages | Il reste une donnée d'instance, même en privé : rien en dur |
| lun-docs passe-t-il en privé aussi ? | Il porte les plans, les standards et le plugin | Oui : les plans décriront le core, et le monde s'y écrira |
| La protection de `main` | L'offre gratuite ne la donne pas à un dépôt privé : le core n'en a aucune | Prendre l'offre payante avant de basculer, ou accepter de s'en passer |
| Le site | Il renvoie vers le compte et vers les dépôts | Retirer les liens des dépôts, sans « à venir » : une promesse sans date |
| L'ordre | | Le site d'abord, puis la bascule, une fois les PR en cours fusionnées |
| Ce que la liberté rouvre | Les décisions au poste, un agent par poste, un corps neutre | Un cadrage à part, après les deux marches en cours |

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
