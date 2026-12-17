# Point d'étape du 17/12

> **Demandé par CrOliX le 17/12**, plus poussé que les précédents : garder le cap contre la [vision](../../vision.md)
> et contre la veille, à quatorze jours de l'échéance du VIP.
>
> **État :** les sept recommandations de la section 5 sont **validées par CrOliX le 17/12** (« je valide les
> recommandations »). L'avancement reste dans [« la suite »](2026-12-03-la-suite.md).
>
> **Ce qui le porte :** l'instance lue le 17/12 dans le navigateur, en lecture seule, sans rien trancher ; cinq relevés
> en lecture seule (le core, les deux postes, le corps, la veille avec la référence de la présence, une recherche sur
> internet) ; les constats repris ici ont été relus dans le code ou à l'écran. Chaque point dit s'il est un **fait**
> ou un **jugement**.

## 1. Le constat

Le cap tient sur la journée, la bibliothèque et le contrôle. Il n'est pas prouvé sur le corps : rien de l'axe présence
n'a tourné en service. Deux défauts vus le 17/12 sur l'instance sont déjà corrigés sur `main`, sans version : le compte d'une pile, et
« Retirée » pour une proposition validée au poste (cause établie le 17/12 par une reproduction locale). Depuis le
14/12, tout le code est allé à l'axe assistant, la promesse déjà la mieux tenue (jugement).

## 2. Ce que l'instance montre le 17/12

En service : le core 0.9.0, Lun'Acedia 0.8.2, Lun'Avaritia 0.4.3.

| Constat (fait, lu à l'écran) | Suite |
|---|---|
| La veille de la nuit et la lettre du matin sont faites à leur heure ; 0,05 $ sur sept jours | rien |
| La lettre du 17/12 est « écrite sans le modèle » ; celles des 15 et 16/12 ne le sont pas. Le panneau ne dit pas pourquoi | lun-anima#296 |
| Neuf cartes attendent, la lettre et le Bureau en disent huit : une pile de deux est comptée une fois | corrigé par le lot 4a, sur `main` |
| Le Journal du core écrit « Retirée » pour des propositions de tri validées dans Lun'Acedia, dont le journal dit bien « validée » | corrigé par la marche 3b, sur `main` du poste : établi le 17/12 par une reproduction locale (lot 4b) |
| Au Bureau, une carte ne montre que son heure : une carte de l'avant-veille se lit comme une carte du matin | lun-anima#294, lot du 17/12 |
| Une carte qui remplace deux faits datés d'une fiche paraît au Bureau comme une fiche enrichie, dans la validation groupée | lun-avaritia#73, lot du 17/12 |
| Le lot de la nuit propose de remplacer un fait daté par un fait d'un autre jour | lun-avaritia#75 |
| Lun'Luxuria n'est pas reliée ; la liste des émotions ne contient que le neutre | section 3, promesse 3 |

## 3. Les cinq promesses

| Promesse | En service | Prouvé par l'usage | L'écart principal |
|---|---|---|---|
| 1. La journée | oui | le tri et la lettre, par le rodage | le déplacement d'un chevauchement n'a pas de résultat écrit contre le vrai compte |
| 2. La bibliothèque | oui | la nuit, huit jours sur huit | la carte qui remplace un fait ; deux issues peuvent doubler des brouillons |
| 3. Le corps | codé, pas relié | non : aucune écoute depuis le 10/11 | la [feuille du desktop](2026-12-17-feuille-du-desktop.md) ; le délai mesuré le 10/11 dépassait la cible |
| 4. Le téléphone | oui | écrire et trancher | la notification n'a pas été jouée en recette |
| 5. Le contrôle | oui | la pause, les coûts, les plafonds, l'appairage | le plus solide |

Deux faits changent la lecture :

- **Le corps peut se relier dès maintenant.** Le core 0.9.0 porte les six étapes de l'axe présence ; il ne manque à la
  version que les marches 3b et le lot 4a. Relier se fait par les écrans : une adresse, une confirmation, un code.
- **Les étapes 5, 6 et 7 de l'axe assistant n'ajoutent aucune fonction** : leur [spec](../specs/2026-12-01-axe-assistant.md)
  (§ 1) les donne pour une refonte du modèle d'état et d'écriture. Les promesses 1 et 2 sont déjà couvertes par du
  code en service.

**La phrase de la vision sur les cartes** disait « aucune écriture d'un poste sans une carte validée ». Deux réglages
de CrOliX écrivent sans carte : une règle de rangement, et le droit « seule » de Natsume chez Lun'Acedia, allumé le
06/12 après la recette sur de vrais mails. Les deux se lisent au Journal et se défont.

## 4. La veille et l'extérieur

- **Hono 4.13.27** (14/12) corrige quatre avis de contournement d'intergiciel ; les trois services sont en 4.13.23.
  La quarantaine de sept jours le rend installable le 21/12 (fait : versions lues dans les trois dépôts).
- **Node** : reconstruire les images prend le correctif du 09/12 (fait pour l'image de base ; la version qui tourne
  n'a pas été relue sur l'instance).
- **La référence de la présence** fait tourner sa boucle vocale chez de vrais utilisateurs. Nos tests et notre banc
  sont plus poussés que les siens, mais rien de notre corps n'a été entendu en service (jugement, d'après son dépôt
  lu au 26/11).
- **La sauvegarde hors du NAS** est prévue par le guide de déploiement. Qu'elle tourne, et qu'une restauration ait
  été essayée depuis elle, n'est écrit nulle part : lun-anima#295.
- **La règle de Google du 01/02/2027** sur les agents : sa portée pour un compte personnel n'est pas tranchée, et
  aucune page officielle n'a pu être lue le 17/12 : lun-acedia#180.
- **La fenêtre de Lun'Luxuria** peut joindre n'importe quelle adresse, en clair comme en https (fait, lu dans sa
  configuration) : lun-luxuria#126, à resserrer avant de la relier.
- **Rien de neuf** qui change un choix sur la transcription du français sans carte NVIDIA, ni sur la fin de tour.

## 5. Les sept décisions (validées le 17/12)

1. **Une version de `main` avant le lot 4b.** Elle porte les marches 3b, le lot 4a et Hono 4.13.27 ; le core d'abord,
   le premier soir où CrOliX est chez lui à partir du 21/12. *Porte :* les deux défauts vus sur l'instance, corrigés sur `main` (fait) ;
   l'ordre (jugement).
2. **Un lot court avant cette version** (Lun-Ecosystem/lun-docs#315,
   [plan](2026-12-17-lot-apres-le-point-d-etape.md)) : la carte qui remplace un fait, le jour sur une carte du
   Bureau, la permission réseau de Lun'Luxuria.
3. **Le desktop ensuite** : relier le corps et jouer les points bloquants de la
   [feuille du desktop](2026-12-17-feuille-du-desktop.md). *Porte :* c'est la seule promesse sans preuve en service
   (fait).
4. **Le lot 4b après la version ; les étapes 5, 6 et 7 de l'axe assistant après le VIP.** *Porte :* leur spec (fait) ;
   l'ordre (jugement).
5. **La vision amendée d'une phrase** : les deux réglages qui écrivent sans carte y sont dits, plutôt qu'éteints.
6. **Deux issues** : la sauvegarde hors du NAS (lun-anima#295, avant le 31/12), la règle de Google (lun-acedia#180,
   après le VIP et avant le 01/02/2027).
7. **Les deux branches gelées de « ce que les postes font remonter »** sont archivées sous une étiquette locale, leurs
   copies de travail retirées.

## 6. Non vérifié

- Ce qui a été joué sur le desktop depuis le 01/12 ; si les notifications arrivent sur le téléphone.
- La raison de la lettre écrite sans le modèle le 17/12 : elle n'est que dans les journaux du serveur.
- Le texte officiel de la règle de Google ; la licence et l'accès au clonage d'une synthèse vocale sur processeur.
- Les relevés des cinq agents n'ont été relus que sur les points repris ici. Deux de leurs constats étaient faux et
  ne sont pas repris : « le core en service n'a pas les routes de la présence », et « aucune copie hors du NAS n'est
  prévue ».
