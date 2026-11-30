# Mettre l'écosystème en service sur le NAS. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche, dans l'ordre et avec ses points d'arrêt.
> Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-docs#190 (`niveau:critique`).
>
> **État au 22/11.** Rédigé, contesté (« à amender », quatre bloquants), amendé, puis **validé par CrOliX le 22/11**
> avec ses sept recommandations (« Décisions de CrOliX, le 22/11 »). La tâche 3 est **faite, en brouillon, non
> répétée** : la PR de la pile, dans le dépôt du core. Les correctifs des satellites sont en brouillon :
> Lun-Ecosystem/lun-acedia#81, Lun-Ecosystem/lun-avaritia#44 (une variable vide vaut absente), et
> Lun-Ecosystem/lun-acedia#80 (lun-acedia#76, une connexion d'événements par onglet). **Le verrou : le moteur Docker
> du laptop est arrêté**, la répétition (tâche 5) l'attend. Aucune commande n'a été jouée sur le NAS par la session ;
> l'accès SSH n'est pas encore préparé. C'est la prod, avec les vraies données de CrOliX.
>
> **Révision du 23/11.** Aucune décision ne change ; seuls changent qui fait quoi et par quel moyen. Le 22/11 au
> soir, CrOliX a choisi « la garde sur le NAS, et le laptop au minimum » (décision 2) : la session ne joue plus de
> commande libre par SSH. Sa clé est restreinte, par une commande forcée, à **la porte** de l'hôte
> (`tools/prod-gate/README.md`, Lun-Ecosystem/lun-docs#193), qui ne joue que des
> gestes nommés. Chaque étape de la session nomme donc son geste ; une étape sans geste revient à CrOliX. La session ne
> copie rien vers le NAS et n'y écrit aucun fichier. La porte et la clé restreinte se posent avant toute séance (P9).
> L'état des lieux a été fait le 23/11 par CrOliX lui-même (tâche 1).
>
> **État au 23/11.** Remplace l'état du 22/11 ci-dessus. Les correctifs des satellites sont fusionnés. La porte est
> fusionnée (Lun-Ecosystem/lun-docs#193), pas encore posée. Le moteur Docker du laptop tourne : la première moitié
> de la répétition est jouée (tâche 5). Restent les versions `0.2.0`, puis le second temps de la répétition avec les
> images publiées. Aucune commande n'a été jouée sur le NAS par la session.
>
> **Pause de l'hôte, le 23/11.** La partie sur l'hôte est mise de côté. Les séances restent sur le réseau local de
> CrOliX (décision du 22/11, maintenue le 23/11 : pas d'ouverture par le réseau privé depuis l'extérieur), et il
> s'absente de chez lui. Ce qui s'y joue attend son retour, marqué « au retour de CrOliX chez lui ». Fait depuis : la
> pile fusionnée (lun-anima#126) ; les `0.2.0` d'Acedia et d'Avaritia publiées ; celle du core fusionnée ou en cours
> de publication (lun-anima#127). Avance sans l'hôte, sur le laptop : le second temps de la répétition (tâche 5), le
> client du réseau privé (P7), la pose de la porte préparée (P9 : CrOliX peut relire son README d'avance).
>
> **État au 27/11.** L'hôte a repris le 26/11 au soir : les versions du jour déployées par la porte (le core 0.4.0
> puis 0.4.1, Lun'Acedia 0.4.0, Lun'Avaritia 0.3.1), le fournisseur de modèle réglé par l'écran (tâche 10, en
> partie), la restauration à part et le retour arrière joués (tâches 11 et 12, en partie). La lettre du matin du
> 27/11 est écrite à 7 h 30. Chaque case dit ce qui a été relevé et ce qui ne l'a pas été ; les relevés bruts sont
> dans l'issue privée.
>
> Code relu sur `main` : Lun'Anima `365c7e6`, Lun'Acedia `bf724e3`, Lun'Avaritia `9c53768` ; le graphe d'abord, puis
> les fichiers. Lun'Anima est privé : ce plan dit les gestes, les critères, les risques et les décisions, en
> comportement. Ses fichiers, ses commandes, ses variables, son déploiement et ses lignes sont dans la part privée du
> chantier, postée dans une issue privée ([`securite.md`](../../standards/securite.md), « Dépôts publics »). Aucun nom
> du réseau privé, aucune adresse, aucun compte n'entre ici : ils s'écrivent « le nom du NAS », « l'adresse d'Acedia
> dans le réseau privé ». Le relevé brut de l'état des lieux va dans l'issue privée ; ce plan n'en garde qu'un résumé.

**But :** le core, Lun'Acedia et Lun'Avaritia tournent en continu sur le NAS, chacun dans son conteneur avec sa base
neuve, joints en HTTPS par le réseau privé, avec le vrai compte Google. Tout ce qui conditionne la semaine de rodage
y est vérifié par un geste et une preuve. Lun'Luxuria reste sur le desktop : c'est la session suivante.

**Source :** l'issue et ses critères ; l'[ADR 0014](../../adr/0014-mvp-sur-le-nas.md) ;
l'[ADR 0008](../../adr/0008-acces-exterieur.md) pour l'accès ;
[`environnements.md`](../../standards/environnements.md), « Prod : le NAS » et « Interdit » ;
[`securite.md`](../../standards/securite.md) ; la [feuille de route](2026-11-07-feuille-de-route-mvp.md), « Le
recadrage du 20/11 » ; le [recadrage du VIP](../specs/2026-11-19-recadrage-vip.md) (une semaine d'usage sans point de
tension) ; le [plan du 08/11](2026-11-08-bascule-nas.md), la base ; la [mise en service du
desktop](../mise-en-service-desktop.md), la recette du 07 au 10/11 ; le plan
[tenir en continu](2026-11-12-tenir-en-continu.md) ; le chapeau Lun-Ecosystem/lun-docs#185. Deux décisions de CrOliX
du 22/11 : les commandes sur le NAS se jouent depuis le laptop, par SSH, avec un compte limité ;
Lun-Ecosystem/lun-acedia#76 est corrigé avant. Depuis le 23/11, la porte de l'hôte (`tools/prod-gate/README.md`) et
[`environnements.md`](../../standards/environnements.md), « Jouer une commande sur la prod », en brouillon.

**Critères de fin**, ceux de l'issue, chacun avec ses tâches :

1. **Un état des lieux du NAS est écrit** avant toute installation : Docker et Compose, le réseau privé, la place,
   l'accès SSH par un compte limité à ce qu'il faut, rien d'ouvert sur la box. Tâche 1.
2. **Une version de chaque serveur est publiée** depuis `main`, et la page d'installation est relue contre le code
   d'aujourd'hui. Tâches 2 et 3.
3. **Les trois serveurs tournent sur le NAS**, chacun dans son conteneur avec sa base, joignables par le réseau privé
   en HTTPS ; les satellites sont reliés au core ; les secrets ne sont dans aucun dépôt. Tâches 5 à 9.
4. **Ce qui conditionne la semaine est vérifié sur le NAS** : Google en production ; le téléphone ; le premier
   appareil relié sans terminal ; un redémarrage et une nuit rattrapée ; une copie de chaque base et une restauration
   essayée ; une mise à jour et un retour arrière ; le fournisseur de modèle réglé par l'écran. Tâches 4, 5 et 9 à 15.
5. **Les vérifications en attente de #185** sont faites : les chevauchements d'agenda sur de vrais événements,
   l'export téléchargé depuis le téléphone, l'agent sans nom en dur. Tâche 16.
6. **La page de mise en service est à jour** et dit comment refaire chaque geste ; ce qui a surpris est écrit.
   Tâche 17. L'accès ouvert pour le chantier est refermé ou justifié : tâche 18.

| Dépôt | Branche | Issue | Niveau |
|---|---|---|---|
| `lun-docs` : le plan, la page du NAS | `docs/mise-en-service-nas` | Lun-Ecosystem/lun-docs#190 | `critique` |
| `lun-anima` : la PR de version, la pile et sa page relues | à créer | une issue privée, à ouvrir | `critique` |
| `lun-acedia` : la PR de version, le `.env.example`, le lien de restauration | à créer | à ouvrir | `standard` |
| `lun-avaritia` : la PR de version, le `.env.example`, le lien de restauration | à créer | à ouvrir | `standard` |

**Le niveau.** `critique` : la prod, les vraies données, les vrais secrets, un accès au NAS. Le code applicatif ne
change pas. La pile change par une PR relue (tâche 3), puis tourne en entier sur le laptop (tâche 5) avant d'entrer
sur le NAS.

## Ce que l'interdit demande, et comment ce plan le tient

`environnements.md`, « Interdit » : pas de « tests à faire une fois sur la prod » ; pas de version non fusionnée sur
la prod ; le vrai compte Google seulement sur la prod. L'ADR 0014 : tout se prouve d'abord en local.

- **La pile entière tourne d'abord sur le laptop** (tâche 5) : les nœuds du réseau privé à côté de chaque app, le
  HTTPS, le premier appareil, la liaison, la copie et la restauration, la mise à jour et le retour arrière, le fuseau,
  le chemin des bases. Le NAS ne rejoue ensuite que ce qui dépend de lui : son système, sa mémoire, un redémarrage, la
  sauvegarde hors du NAS.
- **L'image prouvée est l'image publiée.** La répétition se joue deux fois : d'abord en entier, avec des images
  construites sur le laptop ; puis plus court, avec les images tirées du registre après leur release. Le premier
  démarrage sur le NAS compare leur empreinte à celle de la seconde.
- **Aucun code non fusionné n'entre sur le NAS.** Le NAS ne reçoit que des images publiées par l'organisation et la
  pile copiée depuis `main`, par CrOliX.
- **Un écart trouvé sur le NAS ne se corrige pas sur le NAS.** Il s'écrit, le geste s'arrête, CrOliX tranche ; un
  correctif passe par un chantier sur le laptop, une PR, une version. Un geste de la pile ou du déploiement qui échoue
  ne rend à la session qu'un code et une ligne fixe : le détail reste sur l'hôte, dans le fichier d'erreurs de la
  porte, **que CrOliX lit**. La session ne peut donc pas diagnostiquer ; elle s'arrête, et c'est lui qui tranche.
- **Le vrai compte Google n'entre que sur le NAS**, à la tâche 13, après l'arrêt C. La répétition tourne sans Google.

## Ce que le code fait aujourd'hui

### Le déploiement du core (privé), en comportement

Le dépôt du core porte la pile des trois serveurs (ADR 0008) : un conteneur par app, à côté d'un conteneur du réseau
privé qui lui donne son nom et son HTTPS ; l'app n'écoute que dans ce conteneur, rien n'est publié sur le NAS. Depuis
la PR de la pile (tâche 3, en brouillon, non répétée) :

- **Les bases** vivent dans trois volumes **créés une fois, avant le premier démarrage**, hors de la pile : l'arrêt de
  la pile avec effacement ne peut plus les effacer. La pile a un nom fixe : déplacer son dossier ne change aucun
  volume.
- **Le dossier des copies** est obligatoire : un sous-dossier par app, **créé d'avance par CrOliX**, inscriptible par
  l'utilisateur des images. S'il manque, l'app ne démarre pas ; s'il n'a pas les bons droits, elle démarre mais
  chaque copie échoue, et le dit.
- **Les fichiers d'environnement des apps** ne portent plus l'adresse d'écoute, le port ni le chemin de la base : ces
  lignes sont retirées, les valeurs par défaut sont les bonnes sous Docker.
- **Le fuseau** est fixé à Paris pour chaque app ; **les journaux** de chaque conteneur sont bornés ; l'image du réseau
  privé est épinglée ; **les noms des nœuds** sont réglables, ceux de la prod par défaut.
- **Chaque app attend que son nœud soit prêt** avant de démarrer, et redémarre avec lui quand Compose le redémarre.
- **La clé d'inscription** est vidée puis révoquée après l'inscription des trois nœuds : le démarrage suivant recrée
  les trois nœuds et redémarre les apps, **sans réinscription** (l'état de chaque nœud vit dans son volume). À
  vérifier dans la console : les trois mêmes nœuds, aucun nouveau, aucun nom suffixé.
- **Le geste de mise à jour** prend un verrou ; tire l'image seulement si elle manque ; **arrête l'app et copie sa
  base entière** (avec ses fichiers annexes) dans le dossier des copies, sous un nom provisoire renommé une fois fini ;
  démarre la nouvelle version ; attend sa santé ; **n'écrit la nouvelle version qu'une fois l'app saine**. À tout
  échec, une interruption comprise, il relance la version en service, dit l'étape, et **dit que la base n'est pas
  remise** et où est la copie d'avant. **Le retour arrière** ne demande plus le registre : l'image d'avant est déjà
  là. Ni l'un ni l'autre ne remet la base.
- **Revenir avec la base** : l'app arrêtée tout du long, la base courante mise de côté, la copie d'avant la mise à jour
  remise, **puis** le retour à la version. La copie à prendre : la plus récente faite avant de quitter la version vers
  laquelle on revient.
- **Une restauration essayée à part** a son propre fichier de pile : sans réseau, un volume jetable, les copies en
  lecture seule, un nom de projet à lui ; son effacement n'atteint jamais les vraies bases.
- **Ses limites, écrites dans sa page** : une app reste saine pour Docker quand son nœud est tombé ; un nœud relancé
  seul par Docker (un redémarrage du moteur ou du NAS) peut laisser son app sur un réseau disparu, injoignable mais
  saine ; la parade est de redémarrer l'app par Compose. Si le core tombe, personne n'est prévenu.

Les noms exacts sont dans la part privée.

### Les versions

- Les trois serveurs sont en `v0.1.0`, publiées le 06/11. Chaque dépôt publie son image `linux/amd64` sur GHCR quand
  CrOliX publie une release dont le tag vaut la version ; la CI de chaque PR construit déjà l'image. Rien ne vérifie
  que le tag est posé sur `main` : c'est à CrOliX de choisir `main` en publiant. Sur `main`, les trois CI sont vertes.
- `git.md`, « Release » : la PR `chore(release): <projet> x.y.z` est fusionnée par CrOliX, le tag posé par CrOliX
  seul ; l'agent prépare la PR, ne pose jamais de tag et ne crée jamais de release (le hook de garde bloque
  `gh release create`).
- Depuis le 06/11 : dans le core, deux fournisseurs de modèle au choix dans l'écran, une clé par fournisseur chiffrée
  en base, une migration, l'historique qui garde les appels d'outil ; dans Acedia, les chevauchements d'agenda et
  l'agent sans nom en dur ; dans Avaritia, l'export téléchargé. Avaritia a deux migrations depuis `v0.1.0`, toutes deux
  des ajouts (une colonne, deux index : `server/src/db.ts`).
- **Les correctifs des satellites**, en brouillon, entrent dans leur `0.2.0` : une variable d'environnement posée mais
  vide vaut absente (le chemin de la base, le port ; dans Acedia aussi l'intervalle de synchronisation, borné, et
  l'adresse de retour Google) ; la sonde de santé lit le port comme le serveur (lun-acedia#81, lun-avaritia#44).
  lun-acedia#76 : une connexion d'événements par onglet, cinq onglets au plus en HTTP/1.1, prouvé dans Chrome
  (lun-acedia#80) ; derrière le HTTPS du réseau privé, à vérifier sur le NAS (tâche 9).

### Ce que chaque app sait déjà faire pour tenir en continu

- **La copie de la base** : chaque serveur copie la sienne dans `backups/`, à côté d'elle, dès qu'il écoute puis chaque
  heure si celle du jour manque ; sept au plus. Chaque copie écrite laisse au journal « Base copiée : » suivi de son
  **chemin réel** (Acedia et Avaritia `server/src/backup.ts:73`, le core de même) : c'est la preuve bon marché qu'une
  base est bien dans son volume. Aucune commande ne fait une copie à la demande.
- **La nuit manquée** : jouée une fois dans la minute qui suit le démarrage, comme la lettre du matin (mise en service
  du desktop, § 7). La nuit et le matin du core tournent à l'heure de Paris quel que soit le fuseau du conteneur
  (plan de bascule, § 1). **Cela ne vaut que pour eux** (fuseau, ci-dessous).
- **Les notifications** : seul le core envoie des Web Push, avec des clés qu'il crée et garde lui-même : aucune clé de
  notification à créer à la main. Côté téléphone : la PWA installée depuis l'adresse HTTPS du core, les notifications
  autorisées. Une origine qui change oblige à se réabonner. **Si le core tombe, personne n'est prévenu** : c'est lui qui
  prévient.
- **Le premier appareil** : sur une base neuve, la page de chaque app montre le code du premier appareil, déjà saisi,
  seulement sur la machine qui l'héberge, à son adresse locale, sans en-tête de relais (lun-anima#113, lun-acedia#73,
  lun-avaritia#40). Derrière le relais HTTPS du réseau privé, **aucune page ne montre ce code**, et le NAS n'a pas
  d'écran. Le code part au journal de chaque serveur au démarrage. Il expire en dix minutes ; un redémarrage de l'app
  en donne un neuf tant qu'aucun appareil n'est appairé.
- **Les gardes d'Acedia au premier jour**, lues dans le code : l'IA ne range rien seule tant que le seuil reste à 100,
  sa valeur par défaut (`server/src/triage/pipeline.ts:57-58,274-280`) ; une base neuve n'a aucune règle (aucune n'est
  créée au démarrage, seulement par l'écran, `server/src/triage/rules.ts:85-92`) ; la première synchronisation lit les
  500 derniers mails sans les mettre en file de tri : seuls ceux arrivés après la connexion sont triés
  (`server/src/gmail/sync.ts:18,97-140`, la condition à la ligne 118).

### Le fuseau horaire, faux dans les conteneurs aujourd'hui

Une image tourne en temps universel tant qu'on ne lui donne pas de fuseau, et la pile n'en donne aucun.

- **Acedia** écrit l'heure des cartes avec l'heure locale du serveur (`server/src/pina/wording.ts:51-63`,
  `getHours()` et `toLocaleTimeString` sans fuseau) et place minuit d'un jour sans heure en heure locale
  (`server/src/agenda/time.ts:1-9`). En temps universel, chaque « à 10 h » serait faux d'une à deux heures selon la
  saison, et les événements sur la journée décalés. Les chevauchements, eux, écartent les journées entières et
  calculent leur créneau à l'heure de Paris (`server/src/agenda/overlaps.ts:44-55`) : l'heure de leur carte reste
  pourtant écrite par le texte commun, donc fausse.
- **Les trois apps** datent leurs copies du jour local du conteneur (`ymd`, `server/src/backup.ts:11-12` des
  satellites, de même dans le core) : en temps universel, la copie de 0 h 30 porte la date de la veille.
- **La parade** : le fuseau réglé pour chaque app dans la pile, par la PR de la tâche 3 ; Node lit le fuseau par ses
  propres données horaires, à prouver dans la répétition (tâche 5), puis sur le NAS par l'heure d'un événement réel
  (tâche 13).

### Ce que la page d'installation dit encore, et le code ne fait plus ou pas

Relu le 22/11, confirmé par la contestation, sans rien jouer. Les lignes du core sont dans la part privée. **Les dix
écarts sont corrigés par la PR de la pile et les correctifs des satellites (tâche 3), en brouillon, non répétés.**

1. **Le chemin de la base laissé vide fait tomber les trois serveurs.** La page dit de le laisser vide. Une ligne vide
   dans un fichier d'environnement de Compose donne une chaîne vide, pas une variable absente : Acedia
   (`server/src/main.ts:41`) et Avaritia (`server/src/main.ts:22`) font `resolve(root, process.env.DB_PATH ?? …)`, la
   chaîne vide passe le `??`, la base devient le dossier de l'app ; le core fait de même. **Pire, un chemin faux mais
   non vide** crée la base hors du volume, sans erreur, puisque le dossier de l'app appartient à l'utilisateur du
   conteneur : elle disparaîtrait à la recréation du conteneur. La preuve : la ligne « Base copiée : » au journal,
   dont le chemin doit être dans le volume (tâches 5 et 8).
2. **Le premier appareil** n'a de code qu'au journal sous Docker : la page ne dit pas comment l'obtenir sans terminal.
3. **Relier un satellite par la commande sans code** ouvre un navigateur : impossible dans un conteneur. Le chemin qui
   marche est l'écran (Atelier › Postes, le code donné par le satellite), règle de la maison.
4. **Les deux fournisseurs** : la page ne dit ni la clé d'Anthropic, ni que la clé et le modèle se règlent par
   l'écran, chiffrés en base.
5. **La clé du réseau privé** : la page demande une clé réutilisable et préapprouvée, sans étiquette. Un nœud sans
   étiquette voit sa clé de nœud expirer (180 jours par défaut chez Tailscale, à vérifier dans la console) : les trois
   apps deviendraient injoignables un jour, sans erreur de leur côté.
6. **Les copies et la restauration** : la page ne dit ni où sont les copies sur le NAS, ni comment en restaurer une ;
   les README d'Acedia et d'Avaritia renvoient à la page du desktop.
7. **Avant une mise à jour**, rien ne copie la base, et un retour arrière remet une image plus ancienne sur une base
   déjà migrée : une migration ne se défait pas.
8. **Les `.env.example` d'Acedia et d'Avaritia** ne disent pas `LLM_PRICES`, que les deux lisent
   (`server/src/llm/models.ts:98-101`) et que la page du desktop (§ 11) demande pour un modèle sans prix.
9. **L'image du réseau privé** n'est pas épinglée : une mise à jour peut changer de version sans le dire.
10. **Le fuseau et les journaux** : ni l'un ni l'autre n'est réglé (ci-dessus) ; les journaux des conteneurs
    grossissent sans borne.

### Les droits que demande Acedia à Google

Fixés dans le code (`server/src/google/oauth.ts:17-23`) : Gmail en modification, en envoi et en réglages de base ;
l'Agenda entier ; Tasks. Ce n'est pas « au plus juste » au sens de `securite.md` (l'Agenda entier, par exemple, quand
Acedia lit et déplace des événements). **Écart connu**, à ouvrir en issue dans lun-acedia, pas à corriger ici.

## L'accès au NAS depuis le laptop

Décision de CrOliX du 22/11 : la session qui pilote joue les commandes depuis le laptop, par SSH, avec un compte
limité. **Depuis le 23/11, par la porte** : la clé de la session n'ouvre qu'elle, la porte ne joue que les gestes de sa
table, et la session les appelle par le lanceur du plugin (`environnements.md`, « Jouer une commande sur la prod »).
Aucune copie de fichier, aucun shell, aucun transfert. Constaté sur le laptop : aucun accès SSH au NAS n'est
configuré ; le client du réseau privé n'est pas en ligne de commande ; le client Docker est installé, son moteur
n'est pas démarré ; deux clients SSH, celui de Windows (OpenSSH 9.5, dont le service d'agent est désactivé) et
celui de Git Bash (OpenSSH 10.2).

**Ce que dit la documentation d'UGREEN**
([se connecter en SSH](https://ai.ugreen.com/blogs/how-to/connect-nas-ssh-root-access), lue le 22/11) :
SSH s'active dans UGOS, Panneau de configuration › Terminal ; un port, un niveau de sécurité, un accès limité au réseau
local au choix, une **désactivation automatique** à régler ; la connexion se fait **avec un compte administrateur**
d'UGOS, puis `sudo -i` pour root ; une clé Ed25519 se dépose dans `~/.ssh/authorized_keys`, après avoir activé le
dossier personnel du compte. Elle ne dit pas si un compte standard peut se connecter en SSH, ni comment UGOS range le
groupe `docker`. **À vérifier dans l'état des lieux.**

**Ce qu'un compte limité à Docker veut dire.** Appartenir au groupe `docker` vaut les droits de root (documentation de
Docker). Un compte qui pilote Docker n'est donc pas limité en pouvoir. Il l'est par : ce qu'il n'est pas (pas le
compte de CrOliX, pas `sudo`, sans mot de passe utilisable) ; une clé à lui seul, restreinte à la porte ; le temps ;
la table fermée des gestes ; des interdits écrits ; une fin écrite (tâche 18). La porte borne ce que la clé peut
demander, pas le compte (son README, « Ce qu'elle ne ferme pas »).

**Où.** Sur le réseau local, quand CrOliX est chez lui. Le réglage d'UGOS qui limite SSH au réseau local est mis.
Avant la première séance, CrOliX vérifie qu'il est sur son réseau local : la session refuse de jouer sur le NAS sans
lui. Une séance commencée chez lui se termine avant qu'il parte, la clé retirée.
Aucun nœud du réseau privé pour le NAS lui-même (option écartée, « À trancher »).

**La durée.** Le service d'agent SSH de Windows garde les clés chargées d'un redémarrage à l'autre (rangées dans le
registre de l'utilisateur) et n'accepte pas de durée de vie (`ssh-add -t` y échoue :
[Win32-OpenSSH#1487](https://github.com/PowerShell/Win32-OpenSSH/issues/1487),
[#1510](https://github.com/PowerShell/Win32-OpenSSH/issues/1510)) : il reste désactivé. La séance passe par l'agent de
Git Bash, un processus qui ne garde rien sur le disque, lancé par CrOliX sur un emplacement fixe. **CrOliX** y charge
la clé en tapant sa phrase de passe, dans son propre terminal, avec une durée de vie de la séance (`ssh-add -t`,
**à vérifier** sur ce client : essai en P5). Jamais la session, jamais par la conversation. À la fin de chaque séance :
la clé retirée (`ssh-add -D`), l'agent arrêté, et vérifié (`ssh-add -l` ne répond plus) ; SSH désactivé dans UGOS ou
laissé à sa désactivation automatique.

**Les commandes.** La **liste fermée** est désormais la table des gestes de la porte (`gestes` la donne, avec ce que
rend chacun) : un geste absent de la table est refusé (code 65), rien n'est joué. La part privée garde, tâche par
tâche, les gestes appelés et leurs arguments. Devant un refus, un geste qui manque, ou un échec au milieu d'une tâche :
arrêt, et CrOliX tranche. **Un échec ne dit rien de plus qu'un code et une ligne fixe** ; le détail est dans le
fichier d'erreurs de la porte, sur l'hôte, que lui seul lit. Un geste qui manque s'ajoute par une PR de la porte,
relue par CrOliX, qui la repose (son README, « Ajouter un geste ») : jamais pendant une séance.

**Les interdits de la session**, noir sur blanc :

- **Tout ce qui efface** : un volume, un conteneur avec ses volumes, un nettoyage global de Docker, une suppression ou
  un déplacement dans un dossier de données ou de copies, l'arrêt de la pile avec effacement.
- **Tout ce qui peut afficher un secret** : une inspection de conteneur ou d'image sans format choisi ; l'environnement
  d'un conteneur ; l'affichage d'un fichier d'environnement, de la configuration d'accès au registre ou des clés SSH ;
  la configuration résolue de la pile sans filtre.
- **Tout ce qui peut afficher un code d'appairage** : le journal brut d'un conteneur. La session ne lit un journal qu'à
  travers le geste `copy-line <app>`, qui ne garde que la ligne « Base copiée » ; elle ne lit jamais le code du
  premier appareil. Les lignes de la nuit, du matin et des erreurs n'ont pas de geste : elles se voient par les
  écrans, ou CrOliX les lit.
- **Toute écriture de fichier sur le NAS** : la pile, les fichiers d'environnement, la porte, son journal sont posés
  par CrOliX. La session ne copie rien vers le NAS.
- **L'élévation de privilège** : `sudo`, `su`, un conteneur lancé en root ou en mode privilégié.
- **Tout réglage du système du NAS** : comptes, partages, SSH, réseau, mises à jour, sauvegardes : ce sont les gestes de
  CrOliX, dans UGOS.

**Les gestes qui affichent un secret ou un code, et leur forme sûre** (la table de la page de la pile, en
comportement ; les commandes exactes sont dans la part privée) :

| Le geste interdit | Ce qu'il affiche | La forme sûre, seule dans la porte |
|---|---|---|
| La configuration résolue de la pile | les fichiers d'environnement, la clé d'inscription | `services` |
| L'inspection d'un conteneur | son environnement, donc ses clés | `health <app>`, `image-digest <app>` |
| L'environnement d'un conteneur | ses clés | aucune : il ne se lit pas |
| Le journal d'un conteneur | le code du premier appareil | `copy-line <app>` |
| Un fichier d'environnement, l'accès au registre | les clés, le jeton | `env-length <app> <nom>` |

Pendant l'inscription d'un nœud, la clé d'inscription paraît aussi dans la liste des processus du NAS : la session ne
la lit pas ; la clé est courte et révoquée juste après.

**Ce que la clé n'empêche pas.** La clé de pilotage ne sert qu'à la session. CrOliX saisit ses secrets, et pose tout
fichier, par son propre chemin : l'éditeur de fichiers d'UGOS s'il atteint le dossier du déploiement, ou une session
SSH à lui, avec son compte d'administration (tâches 6 et 7).
Une restriction de la clé par adresse casserait au premier changement d'adresse du laptop : elle n'est pas mise ; la
limite au réseau local est celle d'UGOS.

## Où vivent les secrets, les bases et leurs copies

- **Le dossier du déploiement**, avec les fichiers d'environnement (les clés maîtresses, les identifiants Google) :
  hors de tout partage réseau, de toute sauvegarde, des instantanés et de la corbeille, si UGOS le permet (à lire à
  l'état des lieux). Droits `600` pour les fichiers, au compte de pilotage.
- **Les bases** : dans leurs volumes nommés, tels que codés.
- **Les copies des bases** : le dossier des copies de chaque app est monté sur un dossier du stockage protégé du NAS
  (par la PR de la tâche 3), et **seul ce dossier** est sauvegardé hors du NAS. Il porte les copies du jour, celles
  d'avant une mise à jour et les bases mises de côté. La sauvegarde le prend **en entier, sauf les noms cachés** (qui
  commencent par un point) : tout ce qui s'écrit en cours porte un tel nom. Rien ne retire les dossiers mis de côté :
  CrOliX les retire à la main, une fois l'app vue saine quelques jours, en gardant au moins la dernière copie d'avant
  mise à jour.
- **Les clés maîtresses** ont leur copie dans le gestionnaire de mots de passe de CrOliX, et nulle part ailleurs hors
  du NAS. Une copie de base volée sans sa clé ne rend ni les jetons Google, ni les clés des fournisseurs. **Une clé
  maîtresse perdue rend illisible ce qu'elle chiffre** : chez Acedia, les jetons Google et les clés d'IA (l'écran du
  compte Google reste alors sur « Vérification… », lun-acedia#62) ; chez Avaritia, les clés d'IA ; dans le core, les
  liaisons aux satellites, les clés des fournisseurs et les abonnements du téléphone. Tout se refait par les écrans ;
  les données elles-mêmes restent lisibles.

## Ce que CrOliX prépare avant la tâche 1

Dans l'ordre. Lui seul : cela touche ses comptes et ses accès. La session ne fait rien avant.

- [x] **P1. Le compte de pilotage**, dans UGOS : un compte dédié qui n'est pas le sien, standard (décision 1), sans
  mot de passe utilisable, son dossier personnel tel que le README de la porte le veut (étape 4 : à root, aucun
  fichier de clés). *Bon quand* : le compte existe et n'est pas dans le groupe des administrateurs.
- [x] **P2. Le dossier du déploiement**, dans UGOS : hors partage, hors sauvegarde, hors instantanés si possible ;
  écriture pour le compte de pilotage seul. *Bon quand* : il ne paraît dans aucun partage réseau ni aucune tâche de
  sauvegarde.
- [x] **P3. SSH activé** dans UGOS : port choisi, niveau élevé, limité au réseau local, désactivation automatique.
  *Bon quand* : l'écran d'UGOS le montre.
- [x] **P4. La clé SSH dédiée**, sur le laptop, dans son terminal : Ed25519, avec une phrase de passe ; la partie
  publique déposée par lui à la pose de la porte (P9), dans le fichier de clés du compte, hors de son dossier
  personnel, restreinte à la porte. *Bon quand* : la partie privée n'existe que sur le laptop.
- [x] **P5. L'agent de la séance** : il lance l'agent de Git Bash sur l'emplacement de la part privée, charge la clé
  avec une durée de vie, puis essaie une connexion. *Bon quand* : `ssh-add -l` montre la clé avec sa durée, et le
  lanceur obtient `gestes` sans mot de passe (après P9). Si la durée de vie est refusée, il le dit.
  *Au retour de CrOliX chez lui* pour l'essai de connexion. P1 à P3 se règlent dans UGOS par CrOliX : il choisit de
  les faire d'avance ou à son retour.
- [x] **P6. Le moteur Docker du laptop**, démarré, pour la répétition. *Bon quand* : `docker info` répond.
- [x] **P7. Le client du réseau privé sur le laptop**, connecté, pour joindre les apps en HTTPS. *Bon quand* :
  `tailscale status` répond. Chaque appareil qui ouvre les écrans doit y être : sans son client, le laptop
  n'atteignait pas le site (constaté le 23/11).
- [x] **P8. Les valeurs de l'instance**, dans la part privée : le nom du NAS, le compte de pilotage, le dossier du
  déploiement, le port SSH. Elles ne vont dans aucun dépôt. Sur le laptop, il en pose les variables du lanceur et du
  filet avant d'ouvrir la session (`environnements.md`, « Jouer une commande sur la prod »).
- [x] **P9. La porte et la clé restreinte**, posées par lui avec son compte d'administration, **avant toute séance**,
  en suivant le README de la porte, « La poser » : le script hors d'atteinte du compte, son en-tête rempli, le journal
  et son fichier d'erreurs, le bloc du serveur SSH pour ce seul compte, la clé de P4 sur une seule ligne restreinte,
  la configuration effective relue, les fichiers d'environnement contrôlés. *Bon quand* : les essais de « Vérifier
  qu'elle tient » donnent leurs codes (65, 64, une copie refusée, un transfert refusé), `gestes` et `version`
  répondent, et le journal a une ligne par essai. À refaire après chaque changement de la porte, des clés, du serveur
  SSH ou d'un réglage SSH dans UGOS. Son README se relit d'avance, sur le laptop. *Au retour de CrOliX chez lui.*

## Les tâches

**Qui fait quoi.** CrOliX : ce qui touche ses comptes, ses secrets et les gestes irréversibles (publier une version,
entrer un secret, le vrai compte Google, régler UGOS, redémarrer le NAS, effacer ou mettre de côté une base). La
session qui pilote : les gestes de la porte, par le lanceur depuis le laptop, et la répétition sur le laptop. Elle
n'écrit aucun fichier sur le NAS : poser un fichier, c'est CrOliX, comme tout ce qu'aucun geste ne couvre. Les
agents : le code et la doc, sur le laptop, par PR.

**L'ordre.** 1, 2, 3 et 4 partent ensemble (2 et 3 se croisent : la PR de la pile n'attend pas les versions). 5 se
joue en deux temps : le premier (images construites localement) n'attend que le moteur Docker du laptop ; le second
attend 2 et 3 fusionnées et publiées. **Arrêt B**, puis 6 à 12 se suivent. **Arrêt C**, puis 13 à 16. 17 se tient
tout du long. 18 en dernier, après l'**arrêt D**.

**Les points d'arrêt**, où CrOliX valide avant de continuer :

- **A**, après l'état des lieux (tâche 1) : il lit le relevé et dit « on continue » ou renvoie le plan. Le relevé est
  fait par lui le 23/11 ; restent ouverts les points d'UGOS de la tâche 1.
- **B**, avant la première écriture sur le NAS (avant la tâche 6) : les versions sont publiées, la pile corrigée, la
  répétition faite et son relevé lu, l'adresse de retour acceptée par Google (tâche 4), la porte posée et vérifiée
  (P9), les gestes de chaque tâche relus. *Au retour de CrOliX chez lui.*
- **C**, avant d'entrer le vrai compte Google (avant la tâche 13) : les trois serveurs tournent, les appareils et la
  liaison sont faits, la règle de copie hors du NAS est posée et vue, une restauration a été essayée, la mise à jour
  et le retour arrière joués. *Au retour de CrOliX chez lui.*
- **D**, avant de refermer l'accès (tâche 18) : il dit ce qui reste ouvert et pourquoi. *Au retour de CrOliX chez lui.*
- **E**, chaque fois qu'une base est effacée, remplacée ou mise de côté, même dans une tâche de la session : la
  session s'arrête, CrOliX dit « vas-y ». *Au retour de CrOliX chez lui.*

**Pour chaque geste sur le NAS** : le geste de la porte, ce qu'on attend, comment on le vérifie, comment on revient en
arrière. Les arguments sont dans la part privée, par numéro de tâche. Une sortie qui surprend, un refus ou un échec
arrête la tâche : la session n'a qu'un code et une ligne fixe, CrOliX lit le fichier d'erreurs et tranche.

### Tâche 1. L'état des lieux, en lecture seule (CrOliX) : fait le 23/11, sauf les points d'UGOS

- [x] **Fait le 23/11 par CrOliX lui-même**, avant la porte, en lecture seule. Son relevé est dans la part privée.
- [ ] **Restent ouverts**, que lui seul voit dans les écrans d'UGOS : ce que montre l'écran des conteneurs (un projet
  Compose, son journal, la relance) ; s'il notifie l'arrêt d'un conteneur ; ses mises à jour automatiques et si elles
  redémarrent le moteur ; SSH pour un compte standard ; un dossier hors partage et hors sauvegarde.
  *Au retour de CrOliX chez lui.*
- Après la porte, la session peut relire une part du système par ses gestes de lecture : `versions`, `memory`,
  `space`, `ps`, `volumes`. Le reste de la liste ci-dessous n'a pas de geste : c'est le relevé de CrOliX.

Ce qu'elle regarde, et ce qu'on attend :

- **Le système** : la version d'UGOS et du noyau ; l'architecture (`x86_64`, les images sont `amd64`) ; les outils
  du shell dont la porte et le geste de déploiement ont besoin (la part privée les nomme).
- **Docker** : la version du moteur ; **Compose 2.17 au moins**, la version qui sait redémarrer une app avec son nœud
  (« introduce `restart` for depends_on »,
  [notes de version de Compose 2.17.0](https://github.com/docker/compose/releases/tag/v2.17.0)) ; si le compte de
  pilotage parle au moteur sans `sudo` ; où Docker range ses données et si ce dossier est sur le stockage protégé
  (le groupe de disques, sa redondance).
- **La place et la mémoire** : l'espace libre ; la mémoire totale et libre.
- **Ce qui tourne déjà** : les conteneurs, les projets Compose, les ports écoutés par l'hôte.
- **`/dev/net/tun`** présent : les nœuds du réseau privé tournent en mode noyau.
- **L'heure** : synchronisée ; le fuseau de l'hôte.
- **Le réseau privé** : HTTPS et noms courts activés (console, par CrOliX) ; les noms `anima`, `acedia`, `avaritia`
  libres (aucun nœud existant ne les porte, sinon la prod prendrait un nom suffixé).
- **UGOS, par CrOliX dans ses écrans** : où mettre le dossier du déploiement hors sauvegarde, instantanés et corbeille ;
  les instantanés et la sauvegarde disponibles ; si UGOS notifie l'arrêt d'un conteneur ; si ses mises à jour
  automatiques (du système, de son app Docker) redémarrent le moteur, et quand ; si son écran Docker montre les
  conteneurs d'un projet Compose, leur journal, et sait les relancer ; si SSH est accepté pour un compte standard.
- **La box**, par CrOliX : rien n'est redirigé vers le NAS ; UPnP du NAS coupé.

**Seuil d'arrêt**, qui renvoie le plan à CrOliX : Compose plus ancien que 2.17 ; une architecture autre que
`x86_64` ; pas de `/dev/net/tun` ; moins de 2 Go de mémoire libre ou 10 Go d'espace libre ; des données Docker hors du
stockage protégé ; un port ouvert sur la box ; SSH refusé au compte standard (décision 1) ; aucun endroit hors
sauvegarde pour le dossier du déploiement ; un outil qu'un geste de la porte appelle absent de l'hôte (le geste se
réécrit sans lui, par PR).

**Preuve** : le relevé brut dans l'issue privée ; un résumé sans valeur de l'instance dans la PR de lun-docs.
**Exclu** : installer, régler. **Point d'arrêt A.**

### Tâche 2. Les versions publiées (un agent prépare, CrOliX publie)

- [x] **Dans l'ordre** : Avaritia, après lun-avaritia#44 ; puis le core ; puis Acedia, après lun-acedia#80
  (lun-acedia#76) et lun-acedia#81. Avaritia et le core partent en parallèle de la tâche 1.
- [x] **Depuis quel commit** : la tête de `main` le jour de la PR de version. Le SHA est écrit dans la PR.
- [x] **Les numéros** : `0.2.0` pour les trois (décision 6).

Pour chaque dépôt :

1. **Avant** : CI verte sur le commit, dont la construction de l'image.
2. **La PR de version** : `chore(release): <projet> 0.2.0`, préparée par l'agent `livreur`, qui monte la version et
   liste les chantiers regroupés. Fusionnée par CrOliX.
3. **La release** : publiée par CrOliX, tag `v0.2.0` **sur `main`**, notes générées par GitHub.
4. **Après** : le workflow vert ; l'image sur GHCR sous `0.2.0`. La preuve de l'image elle-même est la répétition.

**Retour arrière** : une release ratée se retire par CrOliX (la release et l'image), la version se republie en
`0.2.1` ; jamais un tag déplacé. Une faute trouvée par la répétition donne une `0.2.1`, et la répétition se rejoue.
**Exclu** : un correctif de code dans la PR de version.

### Tâche 3. La pile et sa page, relues contre le code (un agent) : faite, en brouillon, non répétée

- [x] **Lun'Anima** : la PR de la pile, dans le dépôt du core, en brouillon jusqu'à la répétition. Elle corrige la page
  des écarts 1 à 10 et porte les gestes décrits plus haut (« Le déploiement du core, en comportement »). **Rien n'a
  tourné.**
- [x] **Lun'Acedia et Lun'Avaritia** : une variable vide vaut absente, la sonde lit le port comme le serveur
  (lun-acedia#81, lun-avaritia#44, en brouillon). `LLM_PRICES` dans leur `.env.example` : dans ces PR ou à la tâche 17.
- **Ce qui reste** : le second temps de la répétition (tâche 5). La pile est fusionnée (lun-anima#126).

### Tâche 4. Le projet Google de prod, créé dans la console (CrOliX, avant l'arrêt B)

- [x] **Le vrai compte** crée, dans la console Google seulement, le projet de prod **en mode Personnel** (décision 4),
  par les gestes de `docs/brancher-google.md` de Lun'Acedia : les API Gmail, Agenda et Tasks activées, les cinq
  droits du code déclarés dans « Accès aux données ». Le mode est définitif et lie le projet au compte qui le crée.
- [x] Un client OAuth « Application Web » dont l'adresse de retour autorisée est celle d'Acedia en HTTPS dans le
  réseau privé, suivie de `/oauth/callback`. Le nom est connu d'avance : le nom du nœud et celui du réseau. Aucun
  secret n'est copié ailleurs : l'identifiant et le secret restent dans la console jusqu'à la tâche 13. Le vrai
  compte n'entre pas dans Acedia avant l'arrêt C.
- **On attend** : la console enregistre l'adresse (règles de Google : HTTPS, pas d'adresse IP, un domaine de la liste
  des suffixes publics, [règles](https://developers.google.com/identity/protocols/oauth2/web-server)).
- **Arrêt** si la console refuse l'adresse ; si elle refuse le mode Personnel au vrai compte (compte Workspace,
  protection avancée) ; ou si elle bloque l'app pour ses droits (Gmail en modification est un droit restreint) : le
  plan revient à CrOliX.

### Tâche 5. La répétition sur le laptop (la session ; CrOliX pour la clé et les codes) : première moitié jouée le 23/11

**Ce que la première moitié a prouvé**, images construites sur le laptop, sans Google :

| Le geste | Le constat |
|---|---|
| Le premier démarrage | les nœuds sains en 16 s, puis les apps |
| La base | dans son volume, à l'utilisateur des images |
| La copie du jour | écrite, avec sa ligne au journal |
| Le fuseau | l'heure de Paris dans les trois apps |
| La mémoire | environ 400 Mo pour les six conteneurs |
| La mise à jour | sa copie d'avant complète, fichiers annexes compris |
| Le retour arrière | sans registre |
| Une version déjà en place, une image introuvable | rien ne change |
| Une interruption | rattrapée (jouée par un signal d'arrêt, pas par Ctrl-C) |
| L'essai de restauration | sain ; son effacement ne touche pas les vrais volumes |
| Un nœud relancé seul | l'app se dit saine mais ne répond plus ; la relancer la remet |
| Le HTTPS | les trois apps, certificat contrôlé |
| La liaison | le core joint les satellites par leurs adresses |
| La clé vidée | les trois nœuds sains sous les mêmes noms, aucun nouveau ; les liaisons tiennent |

La pile entière sur le moteur Docker du laptop, **démarré par CrOliX** (fait le 23/11). Elle se joue
**avant le NAS, en deux temps** : d'abord en entier, avec des images **construites localement**, sur la pile de la
tâche 3 encore en brouillon ; puis, une fois les `0.2.0` publiées, **plus court**, avec les images **tirées du
registre** : la première installation, le déploiement, le HTTPS, les empreintes. Un relevé écrit, lu à l'arrêt B.
La clé d'inscription est créée par CrOliX, **éphémère et étiquetée** ; les nœuds prennent des noms d'essai,
distincts de ceux de la prod. Ce qu'elle joue, du plus risqué au moins risqué :

- [x] **La première installation** sur des volumes neufs, les copies montées : le propriétaire des sous-dossiers ; la
  base créée dans son volume ; la ligne du journal qui dit où la copie est écrite, avec un chemin dans le dossier des
  copies.
- [ ] **Le geste de déploiement contre le vrai Docker** : une mise à jour, et sa copie d'avant lisible ; un retour
  automatique sur une version malsaine ; un retour arrière sans registre ; une version qui n'existe pas ; une
  interruption au milieu ; les droits du fichier d'environnement gardés.
- [ ] **La restauration à la place, puis l'essai à part** (tâche 11) : les volumes des bases vérifiés intacts avant et
  après l'essai à part.
- [ ] **Le réseau privé** : les nœuds sains et chaque app qui les attend ; la clé vidée, puis le démarrage suivant
  sans réinscription ni nom suffixé ; la sonde de santé injoignable depuis un autre nœud ; le HTTPS des trois apps ; le
  core qui joint les satellites.
- [ ] **Un nœud relancé seul** : son app devient-elle injoignable en restant saine ; la parade (redémarrer l'app par
  Compose) la remet-elle ; et le relancement de l'app seule depuis un écran suffit-il.
- [x] **Le fuseau, lu par Node** dans chaque conteneur (pas par la commande de date du système : l'image peut ne pas
  avoir les données de fuseau) ; une copie datée du jour de Paris.
- [ ] **Le premier appareil et la liaison** : CrOliX lit le code dans l'écran du moteur Docker du laptop ; la session
  ne le lit pas. Acedia et Avaritia reliées au core par l'écran ; un événement du satellite arrive au Journal du core.
- [x] **Les empreintes** des images publiées, notées au second temps ; **la mémoire** de chaque conteneur, relevée.
- [x] **La fin** : la pile arrêtée, les volumes d'essai retirés (sur le laptop, rien de réel), **les nœuds d'essai
  retirés de la console** par CrOliX, la clé éphémère expirée. *Vérifié* : la console ne montre plus aucun nœud d'essai.

**Ce que la répétition ne prouvera pas**, et qui se joue sur le NAS : son système et sa version de Docker et de
Compose ; son écran Docker (journal, relance) ; ses droits, ses partages, sa sauvegarde hors du NAS et ses
instantanés ; un redémarrage du NAS et l'ordre dans lequel son moteur relance les conteneurs ; ses mises à jour
automatiques ; sa mémoire ; Google sur le vrai compte ; la limite des onglets derrière le HTTPS du réseau privé.

**Exclu** : Google ; une clé de fournisseur réelle, sauf une clé de développement pour un seul tour.

### Tâche 6. Préparer le NAS, sans secret (CrOliX pour les fichiers ; la session, par la porte) ; **arrêt B avant**

*Au retour de CrOliX chez lui.*

- [x] **CrOliX** copie la pile depuis `main`, au commit de la PR de la pile, dans le dossier du déploiement, et compare
  l'empreinte des fichiers à celle du dépôt (aucun geste ne la lit).
- [x] **CrOliX** crée les fichiers d'environnement depuis leur modèle, **sans aucun secret** : les versions, le dossier
  des copies, l'adresse de retour Google d'Acedia ; **les lignes de l'adresse d'écoute, du port et du chemin de la base
  retirées** des fichiers des apps. Droits `600`, le dossier en `700`. Il les contrôle (README de la porte, étape 7).
- [x] **Le dossier des copies et ses trois sous-dossiers**, sur le stockage protégé : créés par **CrOliX**, à
  l'utilisateur des images (la session ne peut pas le régler sans élévation).
- [x] **Les trois volumes des bases**, créés une fois, vides : la session, par `volumes-create`.
- **Vérifier** : la session, par `services` (la liste des services, sans les valeurs), `volumes` (les trois volumes
  présents) et `space` ; CrOliX, les droits (aucun geste ne les lit).
- **Revenir en arrière** : le dossier du déploiement vidé, par CrOliX ; les volumes vides retirés par lui (arrêt E).
- **Exclu** : démarrer un conteneur, se connecter au registre.

### Tâche 7. Les secrets (CrOliX)

*Au retour de CrOliX chez lui.*

Chaque secret est saisi par CrOliX : sur le NAS, par l'éditeur de fichiers d'UGOS ou une session SSH à lui ; ou par
l'écran de l'app. **Jamais** dans la conversation, dans un dépôt, dans une ligne de commande (l'historique du shell),
ni dans un journal. Les clés maîtresses ont leur copie dans son gestionnaire de mots de passe.

- **La clé d'inscription du réseau privé.** Créée dans la console, préapprouvée, **étiquetée**, de courte durée.
  Saisie dans le fichier du déploiement ; vidée et révoquée dès les trois nœuds en ligne (tâche 8). L'état de chaque
  nœud reste dans son volume.
- **Le jeton de lecture des images.** Un jeton GitHub classique limité à `read:packages`, rangé dans son gestionnaire
  de mots de passe. Saisi par lui à la connexion au registre, par l'entrée standard, **juste avant un tirage** ; la
  session tire par `pull`, qui **déconnecte** du registre quoi qu'ait donné le tirage : le jeton ne reste pas en
  clair sur le NAS entre deux tirages. La connexion au registre n'est jamais un geste de la porte.
  Échéance de 90 jours, rappel noté.
- **La clé maîtresse de chaque app.** Tirée sur le NAS par lui (32 octets en base64), écrite dans le fichier de l'app
  par une commande dont la ligne ne porte pas la valeur, copiée dans son gestionnaire. Sans échéance.
- **L'identifiant et le secret OAuth de Google.** Le client de la tâche 4, saisis dans le fichier d'Acedia à la tâche
  13 seulement.
- **La clé du fournisseur de modèle du core** et **les clés d'IA d'Acedia et d'Avaritia** : par leurs écrans, avec
  leur échéance (tâche 10), chiffrées en base.
- **Les clés de notification** : le core les crée lui-même.
- **Vérifier** : la session, chaque ligne attendue non vide, par sa seule longueur (`env-length <app> <nom>`, pour
  les seuls noms de l'en-tête de la porte) ; CrOliX, les droits `600` (aucun geste ne les lit).
- **Revenir en arrière** : un secret mal saisi se ressaisit ; un secret qui a pu fuir se révoque et se remplace.

### Tâche 8. Le premier démarrage (la session, par la porte ; CrOliX pour le registre et la console)

*Au retour de CrOliX chez lui.*

- [x] CrOliX se connecte au registre ; la session tire les trois images par `pull`, qui se déconnecte ensuite ; elle
  lit l'empreinte de chaque image par `image-digest <app>` et la compare à celle de la répétition ; puis tout démarre
  par `up`.
- **On attend** : chaque nœud sain, puis chaque app saine (`ps`, `health <app>`) ; trois nœuds en ligne, étiquetés, à
  leur nom de prod, pas un nom suffixé (la console, par CrOliX) ; depuis le laptop, chaque app en HTTPS avec un
  certificat valide (la première visite de chaque adresse échoue environ 35 s, « connexion non sécurisée » : le
  certificat n'est demandé qu'à elle ; ensuite tout passe) ; « Base copiée : » par `copy-line <app>`, avec un
  chemin dans le dossier des copies, et le fichier visible par `copies <app>`.
- [x] **La clé d'inscription** vidée par CrOliX puis révoquée dans la console ; le démarrage suivant, par `up`, recrée
  les nœuds et redémarre les apps. **On attend** : les six conteneurs sains de nouveau (`ps`) ; dans la console, les
  trois mêmes nœuds, aucun nouveau.
- **Vérifier** : la mémoire de chaque conteneur (`container-memory`, et `memory` pour l'hôte), contre le relevé de la
  tâche 1 et la répétition ; l'heure de Paris lue par Node dans chaque conteneur (`node-time <app>`).
- **Revenir en arrière** : chaque app arrêtée par `stop <app>`, **sans effacement** ; les volumes des bases ne partent
  pas avec elles. Arrêter les nœuds ou la pile entière : aucun geste, c'est CrOliX.

### Tâche 9. Les premiers appareils et la liaison (CrOliX)

*Au retour de CrOliX chez lui.*

- [x] **Le premier appareil de chaque app** : CrOliX lit le code dans l'écran Docker d'UGOS, s'il montre le journal
  (tâche 1). Le navigateur du laptop d'abord : le core, Acedia, Avaritia, chacun à son nom HTTPS. Un code expiré (dix
  minutes) : un redémarrage de l'app, depuis l'écran d'UGOS ou par le geste `restart <app>` de la session, en donne
  un neuf ; un code encore valide est redonné tel quel. Chaque démarrage écrit sa ligne : CrOliX prend la
  **dernière**. **Si aucun écran ne montre le code, le
  critère « sans terminal » n'est pas tenu sur le NAS** : c'est un écart ouvert, écrit dans la page et dans l'issue ;
  CrOliX lit alors le code par sa propre session SSH. La session ne le lit jamais : aucun geste ne le montre.
- [x] Le téléphone, par un code donné par l'appareil appairé (Atelier › Appareils, Réglages › Appareils et
  applications) : sans terminal.
- [x] **Relier Acedia et Avaritia au core, par l'écran**, et l'adresse de leur page dans Atelier › Postes.
- **Écart du 23/11** : le code de premier appareil d'un satellite part dans sa liaison au core ; le navigateur s'appaire ensuite par une commande sur le NAS. Le critère « sans terminal » ne tient pas ici (lun-docs#199).
- [ ] **Six onglets d'Acedia** ouverts sur son adresse HTTPS, dans le navigateur du laptop : tout répond, et changer
  d'écran affiche (lun-acedia#76, vérifié dans Chrome en HTTP/1.1 seulement).
- **Vérifier** : la Constellation montre les deux satellites joignables ; un événement émis par un satellite après la
  liaison arrive au Journal du core.
- **Revenir en arrière** : révoquer un appareil ou une liaison par l'écran.
- **Exclu** : appairer Luxuria (la session du desktop).

### Tâche 10. Le fournisseur de modèle, par l'écran (CrOliX)

*Au retour de CrOliX chez lui.*

- [ ] **Avant la clé**, une phrase au core : l'écran dit qu'aucune clé n'est enregistrée pour le fournisseur. De même
  dans Acedia et Avaritia avant leur clé d'IA. C'est « l'alerte quand une clé manque ».
- [ ] **La clé d'Anthropic**, saisie dans l'écran du core, avec son échéance ; le fournisseur Anthropic et le modèle
  Claude Haiku 5.5 choisis dans l'écran (raisonnement coupé : le réglage par défaut du core pour ce modèle) ; les
  plafonds du jour et de la nuit relus. *Le 26/11, par CrOliX : le modèle est réglé par l'écran. Non relevés :
  l'échéance de la clé, les plafonds.*
- [ ] **Un premier tour de conversation** : une réponse en flux, puis un outil (« relis ma journée ») ; l'écran des
  dépenses dit le fournisseur et un coût non nul. *Le 26/11, par CrOliX : la réponse arrive et l'outil a lu la
  journée ; une proposition de tri validée depuis le core est appliquée dans Acedia. Non relevé : l'écran des
  dépenses.*
- [ ] Les clés d'IA d'Acedia et d'Avaritia, par leurs Réglages, avec un modèle qui a un prix.
- **Vérifier** : la mise à jour de la tâche 12, ou un redémarrage, garde la clé et le choix.
- **Revenir en arrière** : la clé retirée de l'écran et révoquée chez le fournisseur.

### Tâche 11. Copies, sauvegarde hors du NAS, restauration essayée (la session, par la porte ; CrOliX ; arrêt E)

*Au retour de CrOliX chez lui.*

- [ ] **Les copies** : celle du jour de chaque base, dans son dossier de copies (`copies <app>`), avec sa ligne au
  journal (`copy-line <app>`). *Le 26/11 : quatre nuits de copies par app ; `copy-line` ne rend rien, les conteneurs
  venant d'être recréés. À relire après une nuit.*
- [ ] **La copie hors du NAS** : la règle posée par CrOliX dans UGOS, sur les seuls dossiers des copies et les seuls
  fichiers `<nom>-AAAA-MM-JJ.db`, vers un autre support ; sa première exécution vue. Avant l'arrêt C.
- [x] **Une restauration à part, jouée le 26/11** sur la copie du jour : les trois essais démarrent sains, sans
  réseau ; le contrôle d'intégrité répond `ok` dans les trois bases restaurées, lu par CrOliX ; les trois conteneurs
  et volumes d'essai retirés par lui, les apps en service intactes.
- [ ] **Reste ouvert** : l'entrée repère, non jouée (la copie du 26/11 date d'avant toute entrée créée exprès).
  L'étape entière, telle qu'écrite : pour chaque app, **une entrée repère** créée par l'écran avant la copie (une règle
  nommée dans Acedia, une fiche dans Avaritia, une phrase dans le core) ; la copie faite ; la copie recopiée dans un
  volume jetable **avec l'image de l'app elle-même** (`trial-load <app> <date>`) ; l'app démarrée sur ce volume **sans
  aucun réseau**, par la pile (un fichier d'essai qui lit l'environnement comme elle, guillemets compris :
  `trial-up <app>`). On attend : elle répond à son contrôle de santé (`trial-health <app>`) ; le contrôle d'intégrité
  de SQLite répond `ok` et l'entrée repère est dans la base restaurée : **aucun geste aujourd'hui** (le contrôle
  d'intégrité est un geste à venir de la porte), donc CrOliX les lit, ou la tâche attend ces gestes. Puis le conteneur
  et le volume jetables sont retirés **par CrOliX** (arrêt E ; jamais un geste de la porte).
- [ ] **Une restauration à la place, sur Acedia et Avaritia sans vraies données**, avant l'arrêt C : l'app arrêtée
  (`stop <app>`) ; la base mise de côté dans le dossier des copies (arrêt E), jamais effacée, et la copie remise :
  **CrOliX**, aucun geste ne remet une copie ; l'app redémarrée (`start <app>`), saine (`health <app>`), et sa ligne
  « Base copiée » (`copy-line <app>`) ; la clé d'IA saisie avant la copie **se vérifie** dans Réglages
  (le déchiffrement est vrai, avec la même clé maîtresse) ; le satellite relié de nouveau au core, un événement vu au
  Journal ; puis le retour à la base mise de côté (CrOliX, l'app arrêtée par `stop <app>`).
- **Revenir en arrière** : la base mise de côté remise à sa place, par CrOliX ; rien ne s'efface avant que la
  restauration soit vérifiée.
- **Exclu** : restaurer à la place une base qui porte de vraies données.

### Tâche 12. Une mise à jour, puis un retour arrière (la session, par `deploy` ; CrOliX pour la base ; arrêt E)

*Au retour de CrOliX chez lui.*

Avaritia a deux migrations depuis `v0.1.0`, deux ajouts. Le geste dit donc qu'un retour arrière tolère une migration
qui ajoute, rien de plus : **la vraie parade reste la copie d'avant la mise à jour**, que le geste fait désormais
lui-même. Joué dans la répétition, puis une fois sur le NAS, sur Avaritia, avant toute vraie donnée.

**Joué le 26/11 sur le NAS, aux versions du jour et dans l'autre sens** : Avaritia en `0.3.1`, ramenée à `0.3.0` par
le retour arrière, puis remise en `0.3.1` par `deploy`. Aucune migration entre ces deux versions : le retour sur une
base migrée reste prouvé par la répétition seule.

- [x] `deploy <app> 0.1.0` passe Avaritia à `0.1.0`. CrOliX se connecte au registre avant, et s'en déconnecte
  après : la porte ne quitte le registre qu'après `pull`, pas après `deploy`. *Le 26/11 : `deploy avaritia 0.3.1`
  depuis `0.3.0`, saine ; l'image d'un satellite se tire sans connexion au registre.*
- [ ] **La copie d'avant, vérifiée** : elle existe dans le dossier des copies, entière (la base et ses fichiers
  annexes), sous son nom définitif (`copies <app>`) ; la version écrite n'a changé qu'une fois l'app saine (aucun
  geste ne lit la version écrite : CrOliX, ou la sortie ordinaire de `deploy`). *Le 26/11 : une copie d'avant par
  geste, sous son nom définitif. Non relevé : qu'elle est entière.*
- [x] **Le retour arrière** remet `0.2.0`, sans le registre (`deploy <app> rollback`). Il dit que la base n'est
  pas remise. *Le 26/11 : il remet `0.3.0`, saine, et le dit.*
- [ ] **Revenir avec la base**, dans l'ordre (arrêt E) : l'app arrêtée (`stop <app>`) ; la base courante mise de
  côté et la copie d'avant remise, **par CrOliX** (aucun geste) ; **puis** le retour à la version
  (`deploy <app> rollback`). Joué dans la répétition ; sur le NAS seulement si le retour arrière
  simple laisse une base que `0.2.0` ne lit pas.
- **On attend** : ou `0.1.0` répond, puis le retour arrière remet `0.2.0` ; ou `0.1.0` ne répond pas et le geste remet
  seul `0.2.0`, en le disant. Dans les deux cas la liaison tient et l'entrée repère est là.
- [ ] **Restés ouverts après la répétition, à jouer sur l'hôte** : une vraie interruption au clavier (sur le laptop,
  jouée par un signal d'arrêt) ; les droits des fichiers (le disque du laptop ne les distingue pas) ; le retour
  automatique sur une version qui ne démarre pas (il faut une image cassée exprès) ; la pile jouée à travers la porte.

### Tâche 13. Google en production (CrOliX) ; **arrêt C avant**

*Au retour de CrOliX chez lui.*

- [x] L'identifiant et le secret du client de la tâche 4 dans le fichier d'Acedia ; Acedia redémarrée.
- [x] **Le vrai compte**, connecté par CrOliX dans Acedia, Réglages › Compte Google, au projet en mode Personnel de
  la tâche 4.
- [ ] **Les gardes du premier jour**, tenues jusqu'à la fin de la semaine de rodage (décision 7) : le seuil reste à
  100 ; aucune règle avant qu'il en crée une ; la première synchronisation ne trie pas l'historique.
- **Vérifier** : le consentement n'affiche pas « Google n'a pas validé cette application » ; Acedia dit Google
  connecté ; aucun mail ancien n'entre en file ; un mail arrivé après la connexion
  donne une proposition qui attend ; **l'heure d'un vrai événement** est juste dans l'agenda et sur une carte.
- **Revenir en arrière** : déconnecter dans Acedia ; retirer l'accès de l'app dans le compte Google ; vider les deux
  valeurs.

### Tâche 14. Le téléphone (CrOliX)

*Au retour de CrOliX chez lui.*

- [x] Le client du réseau privé ; la PWA du core installée depuis son adresse HTTPS ; les notifications autorisées.
  Acedia et Avaritia de même s'il les veut. **Point d'attention** : sur Android, le client du réseau privé peut ne
  laisser passer que les applications d'une liste blanche. Le navigateur doit y être : hors de la liste, les adresses
  des apps sont introuvables alors que le téléphone est joint (constaté le 23/11 ; côté nœud, les octets reçus de ce
  pair ne bougent pas).
- [ ] **Une notification de bout en bout** : un événement qui en mérite une arrive sur le téléphone verrouillé, et son
  toucher ouvre le bon écran.
- **Revenir en arrière** : se désabonner ; révoquer l'appareil.

### Tâche 15. Un redémarrage du NAS, une nuit rattrapée, et la surveillance (CrOliX ; la session vérifie)

*Au retour de CrOliX chez lui.*

- [ ] Un soir, CrOliX éteint le NAS par UGOS et le rallume le lendemain après 5 h.
- **On attend** : sans rien taper, les six conteneurs repartent, chaque nœud avant son app ; les trois apps répondent ;
  la nuit manquée jouée dans la minute, puis la lettre du matin ; les copies du jour faites, datées du jour de Paris ;
  le téléphone joint les trois apps.
- **La session vérifie**, par la porte : `ps` et `health <app>` ; `copies <app>` et `copy-line <app>` pour les
  copies du jour. La nuit manquée et la lettre du matin n'ont pas de geste : CrOliX les voit au Journal du core et
  sur le téléphone. L'ordre de départ des nœuds et des apps : son écran d'UGOS.
- **La surveillance** : si UGOS notifie l'arrêt d'un conteneur (tâche 1), CrOliX l'active ; sinon, **un coup d'œil
  quotidien** à la Constellation et à l'écran Docker d'UGOS, accepté par lui et écrit dans la page. La parade sans SSH :
  relancer le conteneur depuis l'écran d'UGOS. Les mises à jour automatiques d'UGOS qui redémarrent le moteur : une
  fenêtre choisie par lui, hors de 5 h.
- **Revenir en arrière** : rien à défaire ; un conteneur resté arrêté se relance depuis l'écran, et l'écart s'écrit.

### Tâche 16. Les trois vérifications de #185 (CrOliX, sur le téléphone et le vrai compte)

*Au retour de CrOliX chez lui.*

- [ ] **Les chevauchements** : deux vrais événements de son agenda principal qui se chevauchent, dont il est le seul
  organisateur ; la carte propose d'en déplacer un ; acceptée, l'événement bouge dans Google, à la bonne heure. Un
  conflit sur un agenda secondaire donne une carte qui signale.
- [ ] **L'export** de la bibliothèque d'Avaritia, téléchargé depuis le téléphone et ouvert.
- [ ] **L'agent sans nom en dur** : aucun texte d'Acedia, sur le téléphone ni au Journal du core, ne porte « Pina ».

### Tâche 17. La page de mise en service du NAS (un agent, tout du long)

- [ ] **`docs/mise-en-service-nas.md`**, publique : ce que CrOliX voit et fait, geste par geste, sans commande, chemin
  ni variable du core (renvoi à la page privée). Elle remplace celle du desktop pour l'usage ; l'en-tête de
  `mise-en-service-desktop.md` y renvoie. Elle dit comment refaire chaque geste, le coup d'œil quotidien, et l'écart du
  premier appareil s'il reste ouvert.
- [ ] **« Ce qui a surpris »**, tenue pendant les tâches 1 à 16.
- [ ] La page d'installation du core, ce que l'installation a appris, dans une PR privée ; les README d'Acedia et
  d'Avaritia, leur lien de restauration vers la nouvelle page ; l'issue des droits Google d'Acedia ouverte.
- [ ] La feuille de route : l'état du chantier.
- **Vérifier** : `npm run check`, `npm test`, `npm run sync:check` ; la page relue par le `reviewer`.

### Tâche 18. Refermer l'accès (CrOliX, après l'arrêt D)

*Au retour de CrOliX chez lui.*

- [ ] SSH désactivé dans UGOS ; la clé retirée du fichier de clés du compte, puis la porte retirée ou gardée (README
  de la porte, « La retirer ») ; le compte de pilotage désactivé, ou gardé avec sa raison écrite (les mises à jour de
  la semaine) et une date de revue. Le journal de la porte et son fichier d'erreurs : relus, puis gardés ou retirés.
- [ ] **L'ancien écosystème d'essai du NAS**, arrêté, archivé et retiré par CrOliX le 23/11 : après le rodage, il
  efface ses volumes et ses images, et révoque les clés de son ancien fichier.
- [ ] L'agent de la séance arrêté ; la clé privée gardée ou détruite, selon ce choix.
- [ ] Le jeton de lecture des images : dans le gestionnaire seulement, aucune connexion au registre restée ouverte.
- **Vérifier** : depuis le laptop, le lanceur n'obtient plus `gestes` ; la console du réseau privé ne montre que les
  nœuds voulus.

## Le soir du 30/11 : la feuille à suivre

Cette section ne change aucune décision et ne coche aucune case : rien n'est joué. Elle **ordonne** en une soirée les
cases encore ouvertes qui se jouent sur l'instance, et renvoie à chacune par son intitulé. L'agenda du 29/11
([feuille de route](2026-11-07-feuille-de-route-mvp.md), § 3) prévoyait le NAS le 02/12 ; CrOliX l'avance au lundi
30/11. Le jeudi 03/12 reste la recette sur l'instance. Elle est placée après la tâche 18 parce que le plan n'a pas de
section de fermeture à part : la fermeture est la tâche 18, qui vient après le rodage, donc après ce soir.

**Ce que le soir rend.**

- Une copie hors du NAS posée et vue, et une restauration essayée à part sur les trois bases, sans rien remplacer.
- Un retour arrière joué sur l'instance, avec sa copie d'avant lue.
- Au choix de CrOliX, le dernier geste : l'arrêt d'une nuit du NAS et son rallumage.

**La règle du soir.** Toute base porte de vraies données : le core et Lun'Acedia depuis le 24/11, la bibliothèque
depuis le 29/11 (27 notes de départ). **Aucune restauration à la place ne se joue** sur ces trois bases. L'essai à part
(`trial-*`) tient lieu de preuve. Tout ce qui efface, remplace ou met de côté une base reste à CrOliX, arrêt E.

### Avant de commencer

- **La clé de la session** est rechargée par CrOliX, dans son terminal : elle dure quatre heures. Une étape ne se
  commence pas si la clé risque d'expirer en route ; en cas de doute, la clé est rechargée d'abord. La session ne
  touche jamais à la clé.
- **L'heure.** Le plan cite la nuit manquée et la lettre du matin, jouées dans la minute qui suit un démarrage, et un
  rallumage « après 5 h » ; la lettre du 27/11 est écrite à 7 h 30. D'après la consigne du soir, la nuit du core
  tourne à 5 h et la lettre à 7 h 30. Rien ne coupe le NAS, ne redémarre une app ni ne lance un `deploy` dans l'heure
  qui précède 5 h, ni pendant la lettre.
- **Le point de départ.** La session joue `gestes` et `version` : la porte répond, et le numéro est relu (voir « Non
  vérifié »). Si la porte refuse ou ne répond pas, le soir s'arrête : la pose se contrôle par son README, « Vérifier
  qu'elle tient », par CrOliX.
- **Les noms d'apps** de la porte sont ceux de son en-tête : `<app>` ci-dessous vaut chacun des trois, l'un après
  l'autre.
- **Un échec ne dit qu'un code et une ligne fixe** : le détail est dans le fichier d'erreurs de la porte, que CrOliX
  lit. La session s'arrête et CrOliX tranche.

### Les étapes, dans l'ordre

De la moins risquée à la plus risquée. Une étape ne commence qu'une fois la précédente tenue, ou décidée sans elle par
CrOliX.

#### Étape 1. Le relevé de départ

Coche, en partie : tâche 11, « Les copies ».

| | |
|---|---|
| **Qui** | la session, par la porte |
| **Gestes** | `ps` ; `health <app>` ; `copies <app>` ; `copy-line <app>` ; `space` ; `volumes` ; `container-memory` |
| **Ce qu'on fait** | relever les six conteneurs, la santé de chaque app, les copies du jour, le volume, les trois volumes de bases, la mémoire |
| **Tenu si** | six conteneurs sains ; une copie par jour depuis le 27/11 dans chaque dossier (`copies <app>`) ; le volume à 3 % environ (`space`) ; trois volumes de bases (`volumes`) ; `copy-line <app>` rend une ligne « Base copiée » au chemin du dossier des copies |
| **Sinon** | une app malsaine ou une copie du jour absente : le soir s'arrête, issue ouverte, CrOliX lit le fichier d'erreurs. `copy-line <app>` ne rend rien : noter « non relevé » (le geste ne lit que les 500 dernières lignes), ce n'est pas un échec de la copie |

La case « Les copies » ne se coche qu'avec la ligne du journal **et** le fichier : le relevé de ce soir donne les deux,
ou dit lequel manque.

#### Étape 2. Les points restés ouverts d'UGOS

Coche : tâche 1, « Restent ouverts ». Prépare la surveillance de la tâche 15.

| | |
|---|---|
| **Qui** | CrOliX, dans UGOS, seul (aucun geste) |
| **Ce qu'on fait** | lire : ce que montre l'écran des conteneurs (projet Compose, journal, relance) ; si UGOS notifie l'arrêt d'un conteneur ; ses mises à jour automatiques, et si elles redémarrent le moteur ; SSH pour un compte standard ; le dossier du déploiement hors partage et hors sauvegarde |
| **Tenu si** | chaque point a une réponse écrite, lue dans l'écran et non déduite. Une mise à jour automatique qui redémarre le moteur a sa fenêtre choisie, hors de 5 h |
| **Sinon** | un point sans réponse reste ouvert, écrit tel quel. Un dossier du déploiement dans une sauvegarde, ou une mise à jour automatique à l'heure de la nuit : à corriger par CrOliX dans UGOS avant l'étape suivante |

Les points déjà prouvés par la pose de la porte (SSH par le compte de pilotage, dossier hors partage) se notent comme
tels, sans rejouer.

#### Étape 3. La copie hors du NAS

Coche : tâche 11, « La copie hors du NAS ». Tient une condition de l'arrêt C.

| | |
|---|---|
| **Qui** | CrOliX, dans UGOS. La session relit par `copies <app>` et `space` |
| **Ce qu'on fait** | poser la règle sur les **seuls** dossiers des copies et les **seuls** fichiers `<nom>-AAAA-MM-JJ.db`, vers un autre support ; lancer sa première exécution |
| **Tenu si** | la première exécution est vue finie, et chaque copie du jour des trois bases est sur l'autre support (relevé par CrOliX). Aucun nom caché (un point devant) ne part : tout ce qui s'écrit en cours porte un tel nom |
| **Sinon** | la règle échoue ou prend un autre dossier : elle est désactivée, rien n'est modifié dans les copies, une issue est ouverte. **La règle ne s'arrête jamais en supprimant quoi que ce soit** : ni la source, ni la cible |

La session relit `copies <app>` après l'exécution : la liste n'a pas changé. Une restauration depuis le support
extérieur (rouvrir une copie venue de là) n'est pas dans le plan : à vérifier le soir même si CrOliX veut la jouer.

#### Étape 4. L'essai de restauration à part, sur les trois bases

Coche : tâche 11, « Reste ouvert » (l'essai à part, avec son entrée repère) ; tâche 5, « La restauration à la place,
puis l'essai à part », pour le seul point « les volumes des bases vérifiés intacts avant et après l'essai ».

| | |
|---|---|
| **Qui** | la session par la porte pour le chargement, le démarrage et la santé ; CrOliX pour le contrôle d'intégrité, pour lire l'entrée repère et pour retirer l'essai (arrêt E) |
| **Gestes** | `volumes`, puis `trial-load <app> <date>`, `trial-up <app>`, `trial-health <app>` ; puis `volumes` de nouveau et `health <app>` |
| **Ce qu'on fait** | par app, l'une après l'autre : charger la copie d'une date dans un volume jetable avec l'image de l'app, démarrer l'app dessus **sans réseau**, lire sa santé |
| **Tenu si** | `trial-health <app>` répond sain ; CrOliX lit `ok` au contrôle d'intégrité de SQLite et retrouve l'entrée repère dans la base restaurée ; après son retrait de l'essai, `volumes` rend les trois mêmes volumes qu'avant et `health <app>` rend sain pour l'app en service |
| **Sinon** | une base d'essai malsaine, ou un contrôle d'intégrité qui ne répond pas `ok` : **c'est un constat sur la copie**, pas sur la base en service. S'arrêter, ne rien restaurer, une issue qui bloque le rodage, et la copie du jour suivante est relue. Un geste `trial-*` refusé par la porte (code 69) : la pose est fautive, arrêt |

**L'entrée repère.** Le plan veut une entrée créée par l'écran **avant** la copie. Les copies du jour de ce soir sont
déjà écrites : une entrée créée maintenant n'y est pas. Deux voies, au choix de CrOliX le soir même :

- **Une entrée déjà connue**, présente avant minuit : pour la bibliothèque, l'une des 27 notes de départ ; pour le
  core et Lun'Acedia, une entrée qu'il sait y avoir créée avant le 30/11. La copie du 30/11 est alors celle chargée.
  À vérifier le soir même : que la copie du 30/11 est postérieure à l'import de la bibliothèque.
- **Une entrée neuve**, créée ce soir : l'essai attend la copie du 01/12, écrite après minuit, et se joue le
  lendemain. Cela déplace l'étape, pas le reste du soir.

**Ce que la porte ne donne pas** : le contrôle d'intégrité (geste à venir) et la lecture de l'entrée repère. Sans eux,
l'étape ne se tient qu'avec la lecture de CrOliX, ce que le plan écrit déjà (tâche 11). Le retrait de l'essai (conteneur
et volume jetables) est à lui : jamais un geste de la porte.

#### Étape 5. Un retour arrière, avec sa copie d'avant

Coche : tâche 12, « La copie d'avant, vérifiée » ; et le retour arrière joué sur l'instance (« Le retour arrière »,
dont le plan dit qu'il a été joué le 26/11 : voir « Ce que le plan écrit et l'état contredit »).

| | |
|---|---|
| **Qui** | la session, par `deploy` ; CrOliX connecté ou non au registre selon l'état de l'image ; CrOliX lit la copie d'avant |
| **Gestes** | `deploy <app> rollback`, puis `deploy <app> <version>` pour revenir à la version en service ; autour de chacun `copies <app>`, `health <app>`, `ps` |
| **Ce qu'on fait** | **une seule app**. Avaritia en premier choix, comme le plan. Avant : lire dans les notes de version qu'aucune migration n'est ajoutée entre la version d'avant et la version en service ; sinon une autre app, ou le soir saute l'étape. Le retour arrière remet la version d'avant, sans registre, et dit que la base n'est pas remise. Puis la mise à jour revient à la version en service (0.4.1 pour la bibliothèque) |
| **Tenu si** | après chaque geste, l'app est saine (`health <app>`) ; une copie d'avant nouvelle est dans `copies <app>`, sous son nom définitif, **entière** (la base et ses fichiers annexes, à la taille de la base courante : CrOliX compare dans le gestionnaire de fichiers) ; la version en service est celle attendue ; le satellite relié au core montre « joignable » à la Constellation, et la bibliothèque garde ses 27 notes |
| **Sinon** | le geste dit l'étape qui a échoué et relance la version en service. Si l'app est saine : s'arrêter, issue, **bloquante pour le rodage** si c'est le retour arrière lui-même qui échoue. Si l'app n'est pas saine, `restart <app>` une fois ; si elle reste malsaine, **arrêt E** : la base n'est pas remise par la session ; CrOliX décide de « Revenir avec la base », avec la copie d'avant qu'il vient de lire |

Le retour arrière ne remet jamais la base. Il se joue sur une app dont la base n'a **pas** été migrée entre les deux
versions : une migration ne se défait pas. La case « Revenir avec la base » n'est pas jouée ce soir (tableau suivant).

### Ce qui ne se joue pas ce soir

| Ce qui reste | Où ça va |
|---|---|
| Six onglets d'Acedia sur son adresse HTTPS (tâche 9) | jeudi 03/12 : c'est de l'usage |
| Une notification de bout en bout sur le téléphone verrouillé (tâche 14) | jeudi 03/12 |
| Les chevauchements, l'export de la bibliothèque, l'agent sans nom en dur (tâche 16) | jeudi 03/12 |
| Les clés d'IA des postes, les coûts, les plafonds, l'écran des dépenses (tâche 10) | jeudi 03/12 |
| Une carte refusée qui ne revient pas, la lettre lue, une pause | jeudi 03/12 |
| Les gardes du premier jour d'Acedia (tâche 13) | tenues tout le rodage, comme dit |
| Une restauration à la place sur une base qui porte de vraies données (tâche 11) | **ne se joue pas** : l'essai à part l'a remplacée ; elle ne se rouvre que sur décision de CrOliX le soir même, avec arrêt E |
| « Revenir avec la base » (tâche 12) | reste ouvert ; ne se joue qu'en secours de l'étape 5, sur décision de CrOliX |
| Le retour automatique sur une version qui ne démarre pas (tâche 12, « Restés ouverts ») | reste ouvert : il demande une image cassée exprès, que la porte ne produit pas |
| Les droits des fichiers, la vraie interruption au clavier (tâche 12) | reste ouvert (laptop, ou lecture par CrOliX) |
| Les cases de la répétition encore ouvertes (tâche 5 : déploiement contre le vrai Docker, réseau privé, nœud relancé seul, premier appareil) | reste ouvert : joué sur le laptop, pas sur le NAS ; voir « Ce que le plan écrit et l'état contredit » |
| La page de mise en service et « Ce qui a surpris » (tâche 17) | tout du long ; la feuille de route et ce plan se remettent à jour après le soir |
| La fermeture de l'accès (tâche 18) | après le rodage, arrêt D |

### L'arrêt d'une nuit

**Le dernier geste, au choix de CrOliX** : ce soir, ou un autre soir avant le 08/12. Il coûte **une nuit de
l'instance** : pas de nuit du core, pas de lettre du matin tant que le NAS est éteint. Le plan veut que la nuit
manquée soit rattrapée au rallumage (tâche 15) ; ce soir est l'essai.

| | |
|---|---|
| **Avant** | les étapes 1 à 5 sont tenues, la copie hors du NAS a fini sa première exécution, aucune app en cours de `deploy`, l'heure est loin de 5 h |
| **Qui** | CrOliX éteint le NAS par UGOS, puis le rallume après 5 h, sans rien taper. La session ne peut ni éteindre ni rallumer : aucun geste |
| **Au rallumage, sans rien taper** | les six conteneurs repartent, chaque nœud avant son app ; les trois apps répondent |
| **La session relit**, une fois la clé rechargée | `ps`, `health <app>`, `copies <app>`, `copy-line <app>`, `node-time <app>` |
| **CrOliX regarde** | au Journal du core, la nuit manquée jouée dans la minute qui suit le démarrage, puis la lettre du matin ; la lettre sur le téléphone ; les trois apps jointes depuis le téléphone ; dans la console du réseau privé, les trois mêmes nœuds, aucun nouveau ni nom suffixé ; la copie du jour de Paris faite pour chaque base |
| **Si ça ne tient pas** | un conteneur resté arrêté se relance depuis l'écran d'UGOS ; une app saine mais injoignable se relance par `restart <app>` (la parade écrite : un nœud relancé seul laisse son app sur un réseau disparu). L'écart s'écrit ; il ne se corrige pas sur le NAS |

Rien ne se défait. Le lendemain matin, l'ordre de départ se lit dans l'écran d'UGOS.

### Ce que le soir décide

Une proposition ; c'est CrOliX qui tranche.

| Constat | Suite |
|---|---|
| Les étapes 1 à 5 tiennent | les cases correspondantes se cochent dans ce plan, par une PR séparée, avec ce qui a été relevé et ce qui ne l'a pas été |
| Le retour arrière ne revient pas, ou laisse l'app malsaine | une issue qui **bloque le rodage** du 08/12 ; arrêt E, CrOliX décide de « Revenir avec la base » |
| Une copie d'avant est absente ou incomplète | une issue qui bloque le rodage : la parade d'une mise à jour est cette copie |
| La copie hors du NAS ne part pas, ou prend un mauvais dossier | la règle est désactivée ; le rodage ne commence pas sans copie hors du NAS ; une issue, et l'étape se rejoue avant le 08/12 |
| Un essai de restauration n'est pas sain, ou son entrée repère manque | une issue qui bloque le rodage ; la copie du lendemain est essayée ; aucune restauration à la place |
| Le contrôle d'intégrité n'a pas de geste et CrOliX ne peut pas le lire | la case reste ouverte, écrite telle quelle ; le geste à venir de la porte entre dans la liste du rodage |
| Une mise à jour d'UGOS redémarre le moteur à l'heure de la nuit | la fenêtre est changée par CrOliX avant l'arrêt d'une nuit |
| La nuit manquée n'est pas rattrapée, ou un nœud ne repart pas | une issue ; la tâche 15 reste ouverte ; la parade (relancer l'app) est écrite |
| Un geste manque (intégrité, version écrite, droits) | une PR de la porte, relue et reposée par CrOliX, jamais pendant la séance |
| L'arrêt d'une nuit n'est pas joué | il reste ouvert, repris un autre soir avant le 08/12 ; il ne bloque rien d'autre |

### Non vérifié

- **Ce qui est dit du NAS ce soir** (les versions, les copies du jour, le volume à 3 %, les deux mises à jour du 29/11)
  vient de CrOliX, vérifié le 29/11 ; l'étape 1 le relit.
- **Le nom des apps** de la porte et la version écrite de la porte : le script publié répond `4` à `version`, et ce plan
  écrit plus haut « version 2 ». À relire par `gestes` et `version` le soir même.
- **L'heure de la nuit du core** (5 h) et celle de la lettre (7 h 30) viennent de la consigne du soir et du plan, qui
  écrit « après 5 h » sans nommer l'heure de la nuit.
- **Les migrations** entre les versions en service et celles d'avant (étape 5) : non relues ici.
- **Que la copie du 30/11 est postérieure à l'import des 27 notes**, et qu'une entrée du core et d'Acedia existe avant
  elle : à vérifier le soir même.
- **Le comportement d'une restauration depuis l'autre support**, et la rotation des sept copies (si les copies d'avant
  une mise à jour comptent dans ces sept) : le plan ne le dit pas.
- **Ce que montre l'écran Docker d'UGOS**, ses notifications et ses mises à jour : lus par CrOliX seul.
- **`copy-line <app>`** ne lit que les 500 dernières lignes du journal : une copie ancienne peut ne pas y être.

### Ce que le plan écrit et l'état contredit

À corriger par une PR, pas dans cette feuille.

- Tâche 12 dit le retour arrière joué le 26/11 sur le NAS (case cochée) ; l'état du soir dit qu'aucun n'a été joué.
- Tâche 11, « Une restauration à la place, sur Acedia et Avaritia sans vraies données » : ces deux apps en portent.
  Sa ligne « Exclu » dit le contraire de la case.
- Tâche 5 : les cases ouvertes sont des cases de la répétition sur le laptop, alors que « Les empreintes » du second
  temps est cochée : la répétition est-elle finie ? Le plan ne le dit pas.
- Les mentions « Au retour de CrOliX chez lui » et l'état du 23/11 (`0.2.0`, une porte « pas posée ») sont périmées.
- Tâche 11, « L'entrée repère » : écrite avant la copie, alors que les copies du jour sont déjà faites.

## Décisions de CrOliX, le 22/11

Les sept recommandations, validées avec le plan :

1. **Le compte de pilotage** : un compte standard d'UGOS dans le groupe `docker`. S'il est refusé en SSH, retour vers
   CrOliX avant d'en créer un autre. Il vaut root par Docker : la limite est la clé, le temps, la liste fermée.
2. **Une garde technique** sur les commandes de la session vers le NAS, en plus de la règle écrite : dans un chantier à
   part, **avant la première écriture sur le NAS** (avant la tâche 6). C'est la porte de l'hôte (lun-docs#193,
   « la garde sur le NAS, et le laptop au minimum », le 22/11 au soir) ; la liste fermée est sa table de gestes.
3. **Le premier appareil** : constater ce que montre l'écran Docker du NAS ; sinon l'écart reste ouvert et écrit.
   Rien n'est codé avant le MVP.
4. **Google** (décision de CrOliX du 23/11, Lun-Ecosystem/lun-acedia#83 ; elle remplace « en Production non
   validé ») : un projet en mode Personnel et son client propres à la prod, créés par le vrai compte dans la console à
   la tâche 4, avant l'arrêt B. L'identifiant et le secret attendent la tâche 13 ; le vrai compte n'entre dans Acedia
   qu'après l'arrêt C.
5. **Les versions** : CrOliX les publie lui-même.
6. **Les numéros** : `0.2.0` pour les trois serveurs.
7. **Les gardes du premier jour d'Acedia** (seuil à 100, aucune règle d'office, pas de tri de l'historique) tiennent
   jusqu'à la **fin de la semaine de rodage**.

**Options écartées**, avec leur raison :

- **Un nœud du réseau privé pour le NAS lui-même**, pour les séances hors de chez lui : un changement du système du
  NAS, un accès durable, et une première règle d'accès dans le réseau privé peut couper le téléphone et le lien du
  core vers les satellites. Les séances se font sur le réseau local.
- **La session qui lit le code du premier appareil au journal** : le code ouvre l'app ; elle ne le lit jamais.
- **Les bases dans un dossier du NAS plutôt que dans les volumes** : un changement de conception du déploiement, des
  droits que la session n'a pas, une preuve sur le laptop qui n'en était pas une. Seul le dossier des copies est monté.
- **Attendre la première vraie mise à jour pour essayer le retour arrière** : le geste doit être connu avant d'en avoir
  besoin.
- **Une copie de la base à la main avant une mise à jour** : le geste de déploiement la fait lui-même ; la tâche 12 la
  vérifie.

## Risques

- **Perdre une base.** Parade : aucun geste qui efface dans la table de la porte ; l'arrêt E ; les copies sur le
  stockage protégé et hors du NAS ; une copie d'avant chaque mise à jour ; les clés maîtresses dans le gestionnaire ;
  une restauration essayée avant les vraies données.
- **Une base hors de son volume, sans erreur** (écart 1). Parade : le chemin réel lu dans « Base copiée : » à la
  répétition et au premier démarrage.
- **Un secret qui fuit.** Parade : saisi par CrOliX seul ; les interdits d'affichage ; droits `600` ; le dossier du
  déploiement hors de toute sauvegarde ; le jeton du registre déconnecté après chaque tirage ; la clé d'inscription
  révoquée après usage ; `npm run check` sur chaque PR publique ; un secret qui a pu fuir se révoque et se remplace.
- **Un NAS qui redémarre mal**, ou un nœud qui repart après son app, qui garde un contrôle de santé vert sans réseau.
  Parade : la répétition et la tâche 15 le constatent ; le coup d'œil quotidien ; la relance depuis l'écran d'UGOS.
- **Le core tombé, personne prévenu.** Parade : la notification d'UGOS si elle existe, sinon le coup d'œil quotidien.
- **Un accès SSH laissé ouvert.** Parade : la clé restreinte à la porte ; limité au réseau local ; la désactivation
  automatique d'UGOS ; la clé retirée de l'agent à chaque fin de séance, et vérifiée ; l'agent de Windows, qui garde
  les clés, désactivé ; la tâche 18.
- **Une release ratée.** Parade : la répétition sur l'image publiée ; une image introuvable ne change rien ; une
  version qui ne répond pas est remplacée seule par la précédente ; une release ratée se republie en version suivante.
- **Le NAS trop juste en mémoire.** Parade : le seuil de la tâche 1 ; la mémoire relevée à la répétition et au premier
  démarrage ; au-delà, une limite par conteneur, par PR.
- **Les nœuds du réseau privé qui expirent, ou un nom suffixé.** Parade : la clé étiquetée ; les nœuds d'essai retirés
  avant le premier démarrage sur le NAS ; les noms vérifiés à la tâche 8.
- **Les noms des apps publics.** Le HTTPS du réseau privé passe par des certificats publics : leurs noms, et celui du
  réseau, sont écrits dans les journaux publics de certificats (documentation de Tailscale, à relire). L'ADR 0008 ne
  le dit pas. Rien n'y est lisible du contenu ; CrOliX le sait avant la tâche 8.
- **Les journaux qui remplissent le disque.** Parade : la borne de la tâche 3.

## Hors périmètre

L'accès sans réseau privé (un domaine, un relais : la cible de l'ADR 0008). Une machine dédiée. Lun'Luxuria et la
voix : la session du desktop, juste après. L'installation pour quelqu'un d'autre : en fin de VIP. Brancher Google par
l'écran (lun-acedia#55, après le MVP). La validation de l'app par Google. Réduire les droits Google d'Acedia (une
issue s'ouvre). Tout correctif de code applicatif.

## Ensuite

- **La session du desktop, pour la voix** : Luxuria reliée au core du NAS, la mesure des gestes, la langue, le délai
  contre les 2,5 s (feuille de route, « Le recadrage du 20/11 », point 2).
- **La semaine de rodage**, sur le NAS : la porte du MVP. Ses mises à jour passent par une release, la copie d'avant
  et le geste de déploiement, jamais par un fichier changé sur le NAS.

## Limites

- **Rien n'a tourné sur le NAS.** La pile a tourné sur le laptop le 23/11, images construites localement : la
  première moitié de la répétition (tâche 5). Le second temps, sur les images publiées, reste à jouer.
- **Non confirmé dans la documentation d'UGREEN** : SSH pour un compte standard ; le groupe `docker` ; l'écran Docker
  d'UGOS (journal, relance, projets Compose) ; la notification d'un conteneur arrêté ; les mises à jour automatiques ;
  un dossier hors sauvegarde, instantanés et corbeille. Tout cela se lit à la tâche 1, dans les écrans d'UGOS, par
  CrOliX : encore ouvert au 23/11.
- **La porte est fusionnée, pas posée** (lun-docs#193) : sa table peut changer avant d'être posée. Les gestes
  nommés ici sont ceux de sa version 2 ; une tâche dont le geste change se relit à l'arrêt B.
- **Ce que la porte n'a pas encore** : le contrôle d'intégrité de la base d'essai et la lecture de l'entrée repère
  (tâche 11) ; les lignes de la nuit, du matin et des erreurs au journal (tâche 15) ; la version écrite par le
  déploiement (tâche 12) ; les droits des fichiers et l'empreinte de la pile (tâches 6 et 7). En attendant, CrOliX.
- **Non confirmé sur le laptop** : la durée de vie des clés dans l'agent de Git Bash (P5) ; les nœuds du réseau privé
  en mode noyau sous le moteur Docker du laptop (tâche 5).
- **Non confirmé chez les tiers** : l'expiration des nœuds sans étiquette chez Tailscale ; l'acceptation par la console
  Google de l'adresse du réseau privé (tâche 4).
- La visibilité des images d'Acedia et d'Avaritia sur GHCR n'a pas pu être lue (jeton sans `read:packages`).
