# Point d'étape du 18/12 : le recadrage par axe

> **Issue :** Lun-Ecosystem/lun-docs#322. **Niveau :** `niveau:trivial` (un écrit, aucun code).
>
> **Demandé par CrOliX le 18/12**, après la fusion des lots [« après le desktop »](2026-12-18-lot-apres-le-desktop.md)
> et [« bibliothèque »](2026-12-18-lot-bibliotheque.md), à treize jours de l'échéance du VIP : vérifier l'avancée,
> inventorier les issues, dire ce qui peut avancer hors de chez lui, se référer aux sources, ne pas se concentrer sur
> un seul axe, et chiffrer l'avancée par axe. Il redit la vision en ses mots : « une IA émotionnelle à la mémoire
> persistante, assistant personnel au quotidien, AI vtuber, personnalité et interaction ».
>
> **État :** les quatre décisions de la section 7 sont **validées par CrOliX le 18/12** (« je valide »), telles que
> recommandées. L'avancement reste dans [« la suite »](2026-12-03-la-suite.md).
>
> **Ce qui le porte :** la [vision](../../vision.md), [« la suite »](2026-12-03-la-suite.md), le
> [point d'étape du 17/12](2026-12-17-point-d-etape.md), les lignes d'arrivée du
> [10/11](../specs/2026-11-10-etat-cible-cadrage.md) ; cinq relevés en lecture seule du 18/12 (l'esprit, le corps,
> l'assistant, la veille avec les références, les 196 issues ouvertes). Les constats repris ont été relus à leur
> source. Chaque point dit s'il est un **fait** ou un **jugement**. L'instance n'a pas été relue ce jour.

## 1. Le constat

**L'assistant est en service et à moitié prouvé ; ce qui fait de Natsume un personnage ne l'est presque pas.** Les
mots que CrOliX met en premier (émotion, personnalité, vtuber) sont ceux que la vision range « par-dessus » les cinq
promesses ou « après le VIP », et que le code de décembre a le moins servis (jugement, d'après les chiffres des
sections 2 et 3).

Ce qui manque au VIP n'est plus surtout du code : une version, une deuxième soirée au desktop, et une semaine d'usage
relevée. Ces trois preuves se jouent chez lui. Hors de chez lui, ce qui peut avancer est ailleurs : la personnalité,
la mémoire qui se voit, les points de tension de l'usage, et le ménage des issues.

## 2. L'avancée par axe

« Prouvé » veut dire : en service, et vu tenir à l'usage ou en recette, à une date écrite. Les autres clauses sont
en service sans preuve datée, sauf mention.

| Axe | Mesure | Chiffre | Ce qui manque |
|---|---|---|---|
| L'assistant (promesse 1) | clauses de la vision prouvées | 4 sur 8 | préparer une réponse, suivre l'agenda (le jour faux du 17/12, corrigé sans version), déplacer un chevauchement, les tâches |
| La bibliothèque (promesse 2) | clauses prouvées | 2 sur 4 | l'usage des fiches liées, la recherche par les mots en conversation |
| La mémoire de Natsume | ses mémoires en service ; prouvées à l'usage ; visibles au panneau | 5 ; 1 ; 0 | la nuit seule est prouvée (huit jours sur huit) ; rien ne se voit (lun-anima#279) ; le rappel se fait par les mots |
| La personnalité | scènes tenues au banc ; situations de la barre jouées | 20 sur 21 ; 0 sur 12 | la barre du 10/11 n'a jamais été jouée ; jugée « pas travaillée » le 17/12 ; aucun réglage à l'écran |
| L'émotion | maillons codés, puis en service, sur 4 (écrire, porter, voir, entendre) | 2 ; 0 | l'instance n'a que le neutre : rien n'est étiqueté ; au banc, 35 % des phrases l'étaient ; ni le visage ni la voix ne s'en servent |
| L'initiative | parole d'elle-même | codée, éteinte | le geste n'a pas été joué le 17/12 |
| Le corps (promesse 3) | clauses tenues au desktop ; gestes tenus ; premier son | 4 sur 7 ; 9 sur 13 ; 3,13 s pour 2,5 s | la voix (délai, timbre français), la scène pas jugée, le petit mode pas joué |
| Le visage (ligne d'arrivée du corps) | points tenus sur 8 | 1, et 1 en partie | deux images fixes, une bouche qui suit le son ; pas d'avatar animé |
| Le téléphone (promesse 4) | clauses prouvées | 2 sur 3 | la notification n'a jamais été jouée en recette |
| Le contrôle (promesse 5) | clauses prouvées | 5 sur 6 | la sauvegarde hors du NAS n'est pas attestée (lun-anima#295) |

**Les cinq promesses ensemble : 17 clauses prouvées sur 28** (fait pour le compte ; le classement de chaque clause
est un jugement, lu dans « la suite » et le point du 17/12). Le banc de présence tient 175 attentes sur 175, mais un
banc dit qu'une marche peut partir, pas qu'elle tient.

**Les lignes d'arrivée du 10/11**, qui disent quand un projet est abouti : 1 point tenu sur 8 pour le corps, 1 sur 7
pour le core (une journée sous son plafond de coût), aucun sur 4 pour la bibliothèque ni sur 5 pour Lun'Acedia. Elles
visent bien au-delà du VIP : c'est la distance entre le VIP et la vision (jugement).

## 3. Où est allé l'effort

PR fusionnées depuis le 01/12 (fait) : 40 au core, 20 à Lun'Acedia, 7 à Lun'Avaritia, 6 à Lun'Luxuria, 49 à
lun-docs. Au core, presque tout a servi l'axe assistant (demander à un poste, le tri, le Journal). L'axe présence a
eu ses six étapes côté core, sans rien d'entendu avant le 17/12.

## 4. Les issues

196 issues ouvertes, aucune PR ouverte (fait, lu le 18/12). Classement lu sur les titres, les étiquettes et le
dernier commentaire de placement : un jugement, pas une relecture de chaque corps.

| Dépôt | assistant | mémoire | esprit | corps | contrôle | front | méthode | Total |
|---|---|---|---|---|---|---|---|---|
| le core | 25 | 7 | 11 | 1 | 9 | 8 | 5 | 66 |
| Lun'Acedia | 24 | 0 | 0 | 0 | 4 | 11 | 5 | 44 |
| Lun'Avaritia | 0 | 6 | 0 | 0 | 0 | 2 | 2 | 10 |
| Lun'Luxuria | 0 | 0 | 2 | 19 | 4 | 5 | 10 | 40 |
| lun-docs | 9 | 0 | 2 | 1 | 5 | 10 | 9 | 36 |
| **Total** | 58 | 13 | 15 | 21 | 22 | 36 | 31 | **196** |

- **Par place :** 4 bloquent le VIP, 58 sont utiles avant lui, 112 viennent après, 5 sont gelées, 2 ne se jugent
  qu'au desktop, 15 sont des chapeaux ou des relevés.
- **Les quatre qui bloquent** : lun-anima#301 et lun-luxuria#129 (corrigées le 18/12, à prouver à la deuxième soirée),
  lun-luxuria#48 (le délai du premier son), lun-luxuria#50 (Discord, sorti des gestes bloquants le 17/12). Aucune ne
  vient de l'assistant ni de la bibliothèque.
- **Un point de tension réel classé « après »** : lun-anima#97, elle ramène les cartes dans le bavardage. Il touche
  la personnalité autant que l'assistant.
- **Quatre peuvent se fermer** (chantier fini, preuve dans leur dernier commentaire) : lun-docs#313, lun-docs#309,
  lun-anima#292, lun-acedia#176. lun-docs#261 (l'axe présence) reste ouverte tant que le son n'est pas livré.
- **35 peuvent se regrouper en onze** : les « suites » et « remarques » d'un même chantier, une issue par dépôt et par
  sujet. Le compte tomberait vers 165.
- **Les plus gênantes pour une semaine d'usage** (jugement) : « J'ai des mails ? » ne regarde que la réception
  (lun-acedia#144), un cache vide se lit « aucun non lu » (lun-acedia#131), Google reste « Connecté » après un refus
  (lun-acedia#104, #103), le Journal sans pagination au téléphone (lun-acedia#171, #172), une demande de rangement
  écrite qui échoue (lun-anima#225, #220, #215).

## 5. La veille et les références

Lu le 18/12 dans la base de veille, le clone de la référence de la présence, et sur internet. Rien n'a été écouté
ni lancé ; tout « manque » reste à confronter à notre code avant d'en faire un chantier.

| Axe | Ce que les références font de mieux | Le moins cher à reprendre |
|---|---|---|
| La personnalité | une histoire racontée plutôt qu'une liste de règles ; une journée à elle, tirée chaque jour ; un metteur en scène entre les tours | de l'écriture seulement : aucun matériel |
| L'émotion | une étiquette par phrase qui pilote la voix, le visage et le geste d'une même clé | quelques émotions réglées et un premier usage au visage ; la voix expressive attend la carte graphique |
| La mémoire | un fait n'entre qu'avec sa citation ; on ajoute sans effacer ; le rappel dit « il y a trois mois » | la mémoire rendue visible ; la recherche par le sens vient après le VIP |
| L'assistant | le résultat d'une tâche marqué « pas encore dit » ; le contenu caché d'un mail nettoyé avant le modèle | le nettoyage du mail, par un cas de test |
| Le corps | un avatar animé piloté par l'émotion ; une voix française sur processeur, sous licence ouverte | une écoute de cette voix contre la nôtre, sur le laptop |

À ne pas reprendre : un personnage qui nie être une IA ; les modèles parole-à-parole, qui remplaceraient le core ; les
services de mémoire lourds pour un NAS. La licence de l'avatar animé de la référence n'est pas tranchée.

Ce qui change un choix : rien d'urgent. Hono 4.13.27 reste à prendre le 21/12 ; des correctifs de Node et du système
du NAS sont sortis (à vérifier chez CrOliX) ; la règle de Google du 01/02/2027 reste à lire (lun-acedia#180).

## 6. Ce qui peut avancer hors de chez lui

Sans le desktop ni le NAS : du cadrage, du code prouvé en local, des mesures annoncées avant. Un petit lot par axe,
plutôt qu'un axe à la fois (jugement).

| Axe | Le lot | Taille | Ce qu'il fait avancer | Sa preuve |
|---|---|---|---|---|
| L'assistant | les points de tension de la semaine d'usage (section 4, dernière puce) | un lot court | le critère du VIP | des tests, et le navigateur à 390 px |
| La mémoire | la mémoire de Natsume visible au panneau, en lecture seule (lun-anima#279, décidée le 11/12) | un chantier court | « une personnalité qui évolue avec ses souvenirs » se lit enfin | le navigateur, en local |
| La personnalité | un cadrage écrit contre la référence, le défaut du bavardage (lun-anima#97), les 21 scènes rejouées comme base | un cadrage, puis un lot | la barre de la personnalité | une mesure payante, chiffrée avant |
| L'émotion | quelques émotions réglées, l'étiquetage remesuré, puis un premier usage au visage | un lot, après un cadrage de design | le premier maillon qui se voit | le banc, sans micro |
| La voix | écouter une voix française sur processeur contre la nôtre | une heure | le timbre jugé « pas top » le 17/12 | son oreille, sur le laptop |
| Le ménage | fermer quatre issues, en regrouper 35 | une heure | une liste lisible | le compte |

Ne se joue que chez lui : la version, la deuxième soirée (le délai, la toux, les raccourcis, le timbre, la barre de
la personnalité à la voix), la sauvegarde hors du NAS, les notifications du téléphone.

## 7. Les quatre décisions (validées le 18/12)

1. **Le VIP garde ses cinq promesses et sa date ; sa preuve se joue en trois temps.** La version dès le 21/12, la
   deuxième soirée le 23/12 au plus tard, puis une semaine d'usage relevée du 24 au 31/12. *Recommandation : oui.*
   Porte : 17 clauses sur 28 sont prouvées, et les onze autres attendent surtout l'usage (fait et jugement).
2. **Hors de chez lui, trois lots en parallèle, un par axe :** les points de tension de l'assistant, la mémoire
   visible, le cadrage de la personnalité. L'écoute de la voix se glisse à côté ; l'émotion au visage attend son
   cadrage de design. *Recommandation : oui, dans cet ordre de départ.* Porte : la personnalité est l'axe le moins
   prouvé (0 sur 12) et celui qu'il a jugé le 17/12 ; la mémoire visible est déjà décidée (fait).
3. **Le ménage des issues :** fermer les quatre chapeaux finis, regrouper les 35. *Recommandation : oui ;*
   lun-docs#261 reste ouverte.
4. **L'ordre d'après le VIP.** La vision y met d'abord la recherche par le sens. Ses mots du 18/12 mettent d'abord le
   personnage : la personnalité, l'émotion qui se voit, le visage. *Recommandation : trancher à la fin du VIP, sur la
   semaine d'usage, sans réécrire la vision maintenant.* Porte : un jugement.

## 8. Non vérifié

- L'instance au 18/12 : la lettre du matin, les cartes en attente, le tempérament et les scores des scènes en
  service.
- Les preuves d'usage de « préparer une réponse », « les tâches » et « régler sa parole et ses postes » : non
  trouvées dans les sources lues, ce qui ne dit pas qu'elles manquent.
- Le classement des 196 issues, fait sans relire chaque corps ; douze placements du core sont incertains.
- Tout ce que la veille rapporte des références sans que le code ou la page ait été lu, et toute écoute de voix.
- Le coût des mesures proposées : chacune sera chiffrée et annoncée avant d'être lancée.
