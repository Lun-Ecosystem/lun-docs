# Ce que les postes font remonter au core. Cadrage

> Cadrage du 30/11 pour le chantier Lun-Ecosystem/lun-docs#255, à discuter avec CrOliX **avant tout plan**. Il part
> de son audit du Journal du core et des écrans des satellites, et de l'architecture cible qu'il a redite le même
> soir. La lecture du § 1 et la voie du § 3 sont **validées par CrOliX le 30/11**. Les choix marqués
> **[avis Claude]** sont des propositions. **Les huit questions du § 5 sont tranchées par CrOliX le 30/11** : ses
> réponses sont au § 6. Rien n'est codé ; aucun plan n'est encore validé.
>
> Le core est privé : il est décrit ici par ses comportements. Les références à son code sont en annexe privée
> (Lun-Ecosystem/lun-anima#135).

## 1. Le besoin, dans ses mots

**Son constat, le 30/11, sur le Journal du core.**

- « Un tri par règle (pas par modèle) ne remonte rien comme info de traitement (comme le résultat, ou où c'est
  rangé). »
- « Même sur un tri par IA (avec validation) on a bien la chaîne mais pas le résultat. »
- « Certaines entrées n'ont pas de pastille (à trancher / tranché / fait / ...) ce qui rend incomplet. »

**L'architecture cible, redite le 30/11.**

- « Les satellites sont des outils spécifiques et bornés à un rôle, le core orchestre le tout. »
- « In fine je voudrais utiliser Natsume principalement comme un Jarvis (desktop : full échange vocal avec la
  présence Luxuria ; le panel du core sert en contrôle visuel et manuel, et pour le mobile). »
- « Ce que Natsume peut voir et savoir doit être représenté sur le panel du core. »
- « Natsume DOIT pouvoir tout faire (avec validation par paramétrage, qui sera assoupli sur le long terme). » Et :
  « les permissions agent satellite et Natsume doivent pouvoir être synchro : si Natsume peut a priori envoyer un
  mail alors le sous-agent Acedia aussi, sinon ça bloque. »

**La lecture qu'il a validée le 30/11.**

1. **Le panneau est le miroir de Natsume.** Un fait monte au core une seule fois, sous une forme que Natsume lit et
   que le panneau montre. Un écran de satellite qui sait ce que le core ignore est un écart.
2. **Natsume peut tout faire, et son droit vaut chez l'agent du poste.** C'est la table des ordres et les droits de
   Lun-Ecosystem/lun-docs#242, tranchés le 29/11 et prévus après le rodage. Ce cadrage s'y raccorde sans les rouvrir.
3. **Le sujet.** Le résultat d'un traitement monte au core comme un fait, gardé au Journal, lu par Natsume, montré
   par le panneau. La pastille en découle : une entrée sans issue est un fait incomplet.
4. **Le périmètre.** Trois constats de l'audit se fondent ici : le Journal du core, l'agent de Lun'Acedia qui ne
   regarde que la réception (Lun-Ecosystem/lun-acedia#144), les traces de Lun'Avaritia
   (Lun-Ecosystem/lun-avaritia#68). Les fronts des satellites descendent en priorité : ce sont des outils bornés, le
   panneau du core passe avant.

## 2. Ce que le code fait aujourd'hui

Relu le 30/11 sur `main` des trois dépôts (core 0.6.0, Lun'Acedia 0.6.0, Lun'Avaritia 0.4.1, contrat 1.9), par un
relevé en lecture seule dont les points porteurs ont été relus à la main. Rien n'a été joué contre un modèle. Les
écrans ont été vus sur l'instance, en lecture seule.

### 2.1 Ce qu'un poste sait de ses résultats

**Lun'Acedia.**

- Son journal du tri garde, pour chaque geste sur un mail, l'origine (`rule`, `ai`, `user`, `pina`), l'action et
  les étiquettes avant et après (`server/src/db.ts`, table `journal` ; `server/src/triage/journal.ts`). Il ne garde
  pas le numéro de la règle.
- **La phrase est écrite par la vue, pas par le serveur** : « Rangé dans [boîte] », « Mis à la corbeille », suivie
  de « par une règle », « par l'IA » ou « , proposition de l'IA validée | corrigée | refusée »
  (`views/src/lib/mail/Journal.svelte`, fonctions `where` et `by`). Le serveur n'a aucune phrase à envoyer.
- Une carte de l'agent garde le retour de son action et son inverse après exécution (`pina_cards.result`,
  `inverse`). La phrase de ce qui a été fait existe déjà au serveur, qui ne la sert pas au contrat
  (`server/src/pina/wording.ts`, champ `done`).
- Un geste fait à la main sur l'écran du poste (ranger, corriger un mail que l'IA avait rangé seule, annuler) entre
  dans ce journal avec l'origine `user`. Il n'a pas de carte à relire et n'émet qu'un signal `log`, ou rien.

**Lun'Avaritia.**

- Une carte validée crée ou enrichit une fiche (`server/src/brain/drafts.ts`, `applyFiche`). La fiche créée n'est
  pas réécrite dans la carte : son lien reste celui du brouillon.
- Le bilan d'un lot de la nuit se lit par `brain.lot` : état, nombre d'observations, fiches et questions avec leur
  statut, ce qui a été écarté et pourquoi (`server/src/brain/ingest.ts`, `lotAction`).

### 2.2 Ce qui monte aujourd'hui

| Fait chez le poste | Ce qui part vers le core | Ce qui manque |
| --- | --- | --- |
| Mail rangé par une règle | événement `mail.triaged`, `info` : l'objet, `data.boxId`, le lien vers le mail ; une ligne « De : … » seulement si la règle le dit urgent (`server/src/triage/pipeline.ts`) | la boîte en clair, l'origine |
| Mail rangé seul par l'IA, importance au moins `info` | le même événement, sans ligne | la boîte, l'origine |
| Mail rangé seul par l'IA, importance `none` | rien | tout |
| Proposition de tri validée, corrigée ou refusée | un signal `log` ; le core relit la carte : statut `done` pour validée **et** corrigée, `refused`, `expired` (`server/src/contract/routes.ts`, `GET /cards/:id`) | validée ou corrigée, la boîte finale, les étiquettes : la carte relue garde les valeurs **proposées** |
| Carte de l'agent exécutée | un signal `log` ; la carte relue : ses lignes d'entrée, son statut, son erreur (`toContractCard`) | le résultat gardé par le poste n'est pas servi |
| Réponse de l'agent à une demande confiée | `summary` (le dernier message de l'agent), les cartes, le coût ; `refs` toujours vide | ce que l'agent a lu n'est rendu que par son texte |
| Carte de fiche validée ou refusée (Lun'Avaritia) | un signal `log` ; la carte relue : ses lignes de proposition, son statut | la fiche créée ou enrichie, la fusion faite |
| Geste à la main sur l'écran de Lun'Acedia (ranger, corriger un rangement, annuler) | un signal `log`, ou rien | tout |
| Lot de la nuit traité (Lun'Avaritia) | aucun événement ; le bilan se lit par `brain.lot` | rien ne dit au core qu'un lot est fini |

### 2.3 Ce que le core en garde et en montre

- **Un événement reçu** d'un poste est gardé en entier (titre, données, lien, lignes). Le Journal n'en écrit que le
  titre et une étape « Reçu. ». Les lignes ne sont montrées que pour une urgence dépliée.
- **Une issue** (la pastille) n'existe que pour une carte, une urgence, une demande confiée et une routine. Un
  réglage, une pause, une liaison se lisent « Fait » par nature. **Un événement qui n'est pas une urgence n'a aucune
  issue** : c'est le cas de chaque mail rangé. Relevé à l'écran le 30/11 : 36 entrées sans pastille sur 100, dont 28
  mails de Lun'Acedia.
- **Une carte qui quitte l'attente** : le core relit la carte et n'en lit que le statut, l'erreur et le drapeau
  d'envoi. Il écrit des étapes fixes (« Validée dans … », « Fait. », « Refusée dans … », « Retirée par …, sans
  décision. »). Il ne lit ni les lignes ni les champs de la carte relue.
- **Une demande confiée** : le core garde la réponse du poste (4 000 caractères au plus, masquée), s'en sert pour
  la conversation, et ne la montre pas dans l'entrée du Journal. Le titre de l'entrée est la demande écrite par
  Natsume au poste, pas la phrase de CrOliX.
- **La lettre du matin** a deux entrées chaque jour : celle de la routine (« Fait ») et celle de l'événement que le
  core émet pour dire qu'elle est postée (sans issue). Rien ne les rattache.
- **À l'écran** : la liste montre le titre, le poste, une précision courte et la pastille. Le panneau d'une entrée
  montre la chaîne des étapes, le coût, la durée, les références. Aucun emplacement ne porte un résultat.
  Depuis Lun-Ecosystem/lun-anima#201, « Ouvrir dans … » mène à l'endroit que l'événement nomme.

### 2.4 Ce que Natsume en sait

- Dans son contexte, à chaque tour : les cartes en attente, les cinq derniers gestes de cartes du jour faits
  **depuis le core** (une ligne chacun), les urgences non vues, un compte de messages.
- **Elle ne sait rien** d'un mail rangé seul, ni d'une décision prise sur l'écran d'un poste.
- Elle a un outil pour relire une journée : il cherche dans les messages et dans le Journal, où il ne lit que le
  titre, la précision courte et l'issue, jamais les étapes. Ce que le Journal ne garde pas, elle ne peut pas le
  retrouver.

### 2.5 Ce que dit le contrat (v1.9)

- Sur un événement : « `lines` : contenu montré à l'urgence dépliée ».
- Sur une carte : « `lines` : cible et nouvelles valeurs, rédigées pour un humain ».
- Sur les cartes : « elles vivent chez le satellite, qui garde la décision et le journal ». Et pour une proposition
  de tri : « la décision et son journal restent au poste ».
- Depuis la 1.6 : un poste émet un événement `log` chaque fois qu'une carte quitte l'attente ; « l'événement ne
  porte pas la décision : le core relit la carte par `GET /lun/v1/cards/:id` ».
- « Le corps d'un mail ne quitte jamais le poste. » Une synthèse tient en « deux lignes au plus, masquées des
  secrets ». Le contrat n'a pas de règle générale de masquage pour les lignes : Lun'Acedia masque dans son code.

## 3. La voie retenue

Trois voies ont été comparées le 30/11. **CrOliX a retenu la première.**

- **A. Le poste écrit le résultat, sur les chemins qui existent (retenue).** La carte relue porte son résultat ;
  l'événement de ce qui se fait sans carte porte le sien. Le core garde, montre et donne à Natsume. Un seul chemin
  par sorte de fait (la carte relue pour ce qui passe par une carte, l'événement pour le reste), et un poste qui dit
  lui-même ce qu'il a fait. Limite dite : Natsume lit des phrases, pas des
  données ; pour agir sur un fait, elle passe par le poste, ce qui est déjà son chemin.
- **B. Le core va lire le journal du poste.** Une lecture de plus au catalogue, tirée à chaque passe, recollée aux
  entrées par identifiant. Écartée : un second chemin à côté des deux premiers, et deux minutes de retard.
- **C. Le poste envoie des données, le core écrit la phrase.** Écartée : le core devrait connaître le métier de
  chaque poste, ce que `standards/essentiel.md` interdit (§ 8, « Un satellite opère, le core relaie »).

## 4. Le dessin [avis Claude]

Tout ce paragraphe est une proposition, à corriger. Il découle de la voie A.

**Un fait, trois parts.** Toute entrée du Journal dit ce qui s'est passé (son titre), ce que ça a donné (son
résultat, deux lignes au plus) et où elle en est (son issue). Les trois sont gardés par le core, montrés par le
panneau, et lus par l'outil avec lequel Natsume relit une journée.

**Le contrat (une version mineure, 1.10).**

- Un seul champ, `result`, sur une carte comme sur un événement : ce que le poste a fait, écrit par lui pour un
  humain, deux lignes au plus, masqué des secrets. Sur une carte, il est absent tant qu'elle attend. Les `lines`
  d'un événement gardent leur sens (le contenu d'une urgence dépliée) : un mail urgent y porte déjà « De : … », qui
  n'est pas un résultat. Un core plus ancien ignore `result`.
- La phrase sur les cartes devient : la décision reste au poste, son résultat monte.
- Une règle générale : toute ligne qui quitte un poste est masquée par lui. Aucun corps de mail, comme aujourd'hui.

**Lun'Acedia.**

- La phrase du journal du tri passe de la vue au serveur : une seule phrase, que le journal du poste, la carte et
  l'événement emploient. Sinon deux textes dérivent.
- Mail rangé par une règle ou seul par l'IA : l'événement porte « Rangé dans « Factures » par une règle ».
- Proposition tranchée : la carte relue porte « Rangé dans « Achats », proposition validée », ou
  « corrigée », ou « Proposition refusée, laissé en réception ». La boîte est la boîte finale : une proposition
  corrigée ne la garde pas aujourd'hui, le poste doit la lire dans son journal ou la garder.
- Carte de l'agent exécutée : la carte relue porte la phrase de ce qui a été fait, qu'il a déjà.

**Lun'Avaritia.** La carte relue porte « Fiche créée : … », « Fiche enrichie : … », « Fusionnée dans … ».

**Le core.**

- Il garde le résultat dans l'entrée, le montre dans la liste (sa première ligne, à la place de la précision
  courte) et dans le panneau, et l'outil de relecture de Natsume le lit.
- Une demande confiée montre la réponse du poste dans son entrée (Q4).
- Toute entrée a une issue (Q3). Une issue « par nature » se calcule à la lecture, comme pour un réglage
  aujourd'hui : les entrées déjà au Journal prennent leur pastille sans reprise. Leur résultat, lui, ne se
  rattrape pas : le poste ne réémet rien du passé.
- La lettre du matin n'a qu'une entrée, celle de la routine, qui porte en résultat ce que l'événement disait
  (« 3 cartes à trancher, 1 échéance »). L'événement sert toujours à la notification, il n'entre plus au Journal.
- Face à un poste qui ne déclare pas la 1.10, rien ne change : l'entrée s'écrit comme aujourd'hui, sans résultat.
  L'ordre de déploiement des trois versions est libre.

Ce que la liste donnerait, si les avis du § 5 sont suivis :

```
16:03  Facture de novembre                                         Fait
       Lun'Acedia · Rangé dans « Factures » par une règle
12:57  Votre colis est en route                                    Fait
       Lun'Acedia · Rangé dans « Achats », proposition validée
11:55  Camille m'a répondu ?                                       Fait
       Lun'Acedia · Rien en réception. 5 mails rangés ce matin.
```

## 5. Les décisions à prendre

Dans l'ordre où chacune sert à la suivante. Toutes sont tranchées : voir le § 6.

### Q1. Quels faits méritent une entrée ?

Deux sortes de faits ne montent pas du tout aujourd'hui : un mail rangé seul par l'IA quand elle le juge sans
importance, et tout geste fait à la main sur l'écran du poste (ranger, corriger, annuler).

- **Tout monte.** La règle 1 est tenue à la lettre ; le Journal grossit d'autant (28 mails en sept jours
  aujourd'hui, sans ceux-là).
- **Seul monte ce qui monte aujourd'hui.** Le Journal reste lisible ; Natsume ignore une part de ce que le poste a
  fait, et tout ce que CrOliX y a fait lui-même.

**[avis Claude]** Tout monte, et la liste du Journal regroupe : une ligne « 5 mails rangés par Lun'Acedia », qui se
déplie. Un fait que le core n'a pas reçu ne peut être ni montré ni retrouvé ; l'encombrement se règle à l'affichage.
Un geste à la main monte par un événement, comme un mail rangé seul.

### Q2. Un résultat qui change ensuite

« Rangé dans « Factures » par une règle » est écrit, puis CrOliX corrige ou annule le rangement.

- **L'entrée garde sa phrase, un fait nouveau s'ajoute.** Deux entrées pour le même mail ; rien ne les relie ; la
  première dit une chose qui n'est plus vraie.
- **L'entrée du mail suit le mail.** Le fait nouveau s'ajoute à sa chaîne, et son résultat devient le dernier :
  « Déplacé dans « Travail », rangement corrigé ». Le core rattache par l'identifiant du mail que l'événement porte.

**[avis Claude]** L'entrée suit le mail. La liste dit l'état présent, la chaîne garde l'histoire : c'est déjà ainsi
qu'une carte est tenue. C'est le choix qui pèse le plus sur le plan : le core rattache un événement à une entrée
existante au lieu d'en écrire toujours une.

### Q3. Quelle pastille pour un fait sans décision ?

Trois cas n'ont pas d'issue aujourd'hui.

- Un mail rangé seul : **[avis Claude]** « Fait ».
- Une information d'un poste (une clé refusée, une copie de la base échouée, un crédit épuisé) : ce n'est ni fait ni
  à trancher. **[avis Claude]** une issue de plus, « À savoir », qui devient « Vue » quand CrOliX l'a ouverte,
  comme une urgence aujourd'hui.
- Un geste ignoré : **[avis Claude]** « Sans suite ».

### Q4. Une demande confiée : quel titre, et la réponse ?

Le titre est aujourd'hui la demande écrite par Natsume au poste, répétée dans l'entrée.

**[avis Claude]** Le titre est la phrase de CrOliX (« Camille m'a répondu ? »), la demande de Natsume reste dans
l'entrée sous « Ce qui a été confié », et la réponse du poste s'y ajoute. La première ligne de la réponse sert de
résultat dans la liste.

### Q5. Ce que Natsume reçoit sans le demander

- **Rien de plus dans son contexte** : elle lit les résultats quand elle relit la journée, sur une question de
  CrOliX. Aucun coût par tour.
- **Un résumé du jour dans son contexte** (« Lun'Acedia a rangé 5 mails »), une ligne par poste. Elle peut en
  parler d'elle-même ; quelques dizaines de caractères de plus à chaque tour.

**[avis Claude]** La ligne par poste. Sans elle, elle répond « aucun mail récent » alors que cinq ont été rangés
(Lun-Ecosystem/lun-acedia#144, vu le 30/11) : c'est l'écart que la règle 1 veut fermer.

### Q6. L'agent de Lun'Acedia et « mes mails »

À « liste mes mails récents », l'agent du poste n'a regardé que la réception, que le tri avait vidée. Le poste a
déjà une lecture qui rend les mails reçus et ce qui en a été fait, toutes boîtes confondues (`day.digest`) ; rien ne
dit à l'agent de s'en servir.

**[avis Claude]** Une consigne de l'agent, mesurée contre le vrai modèle avant d'être livrée, dans ce chantier
parce que c'est le même écart. Elle ne demande aucun champ de contrat.

### Q7. Le lot de la nuit de Lun'Avaritia

Le core ne lit le bilan d'un lot que pour la lettre du matin. Au Journal, la nuit n'a qu'une entrée de routine.

**[avis Claude]** Un événement du poste à la fin d'un lot, avec son résultat en deux lignes (« 3 observations
reçues, 1 fiche proposée, 2 écartées »). Le Journal le montre comme tout autre fait.

### Q8. Quoi avant le rodage du 08/12 ?

Le chantier touche le contrat et les trois dépôts, et demande trois versions à déployer sur l'instance.

- **Tranche 1 : le tri de Lun'Acedia au Journal.** Contrat 1.10 ; la phrase au serveur ; l'événement et la carte
  portent le résultat, gestes à la main compris (Q1, Q2) ; le core le garde, le montre, le donne à l'outil de
  relecture ; une issue pour toute entrée (Q3) ; une seule entrée pour la lettre. C'est le constat du 30/11, en
  entier.
- **Tranche 2 : les demandes confiées et l'agent.** Q4, Q5, Q6.
- **Tranche 3 : Lun'Avaritia.** Le résultat d'une carte de fiche, le lot de la nuit.

**[avis Claude]** La tranche 1 avant le rodage, si elle tient en trois sessions après son plan ; les deux autres
après. Le rodage se lit au Journal : il vaut mieux qu'il soit complet ce jour-là. La décision revient à CrOliX, qui
a gelé le périmètre le 26/11.

## 6. Les réponses de CrOliX

Posées une à une, écrites dans ses mots.

- **Q1, le 30/11 : tout monte.** « Tout monte, je valide, sinon impossible d'avoir une vision complète du système
  depuis le core. » Les gestes faits à la main sur l'écran d'un poste et les mails rangés seuls par l'IA montent
  donc aussi ; la liste du Journal regroupe.
- **Q2, le 30/11 : l'entrée suit le mail.** « Oui, l'entrée suit le mail. » Un fait nouveau sur le même mail
  s'ajoute à la chaîne de son entrée, dont le résultat devient le dernier.
  **Précisé le 30/11, à la lecture du plan : l'entrée suit un traitement, pas un objet.** « Une carte dans le
  journal doit à mon sens suivre un traitement et pas un objet. Quand un mail reçu remonte au core, ce qui est
  suivi ce n'est pas le mail en tant que tel mais la proposition de ranger et taguer le mail (avec quand même le
  mail remonté pour savoir de quoi parle le mail, de qui il vient…). Ça vaut pour toutes les cartes et satellites :
  on remonte des propositions automatiques ou spontanées, à la demande, donc une carte dans le journal tracke son
  cycle de vie. » Et : « si un mail subit deux traitements différents (traitement IA validé, puis demande à
  Natsume de le déplacer), il y aura deux cartes. »
  **Et, le 30/11 : un traitement a une fin nette.** « Je pense qu'il est important de bien déterminer une fin
  nette d'un cycle de traitement afin de qualifier une carte de faite et donc plus altérable (pas de suite à la
  chaîne), comme par exemple le délai de 5 s pour annuler une validation. »
  **Et sur l'annulation sans limite de temps du journal du tri de Lun'Acedia** : « le point sur la durée
  d'annulation d'Acedia est important et devra être aligné à notre règle du core pour éviter tout cas hors de
  contrôle. »
- **Q3, le 30/11 : les trois pastilles.** « Oui je valide. » Un mail rangé seul se lit « Fait » ; une information
  d'un poste se lit « À savoir », puis « Vue » une fois ouverte ; un geste ignoré se lit « Sans suite ». « À savoir »
  et « Sans suite » entrent au dictionnaire de l'écosystème.
- **Q4, le 30/11 : la demande confiée.** « OK je valide. » Le titre de l'entrée est sa phrase ; la demande de
  Natsume reste sous « Ce qui a été confié » ; la réponse du poste s'y ajoute, sa première ligne en résultat. Une
  demande que Natsume confie d'elle-même, sans phrase de lui, garde la demande de Natsume comme titre.
- **Q5, le 30/11 : une ligne par poste.** « Une ligne par poste. » Natsume reçoit dans son contexte, à chaque
  tour, un résumé du jour de ce que chaque poste a fait.
- **Q6, le 30/11 : l'agent de Lun'Acedia, dans ce chantier.** « Oui, dans ce chantier. » Une consigne de l'agent
  (« mes mails récents » couvre ce qui est arrivé, où que le tri l'ait rangé), mesurée contre le vrai modèle avant
  d'être livrée ; le chiffre lui est rendu.
- **Q7, le 30/11 : le lot de la nuit.** « Un événement à la fin de chaque lot. » Lun'Avaritia l'émet avec son
  résultat en deux lignes ; la lettre du matin continue de lire le bilan complet par son propre appel.
- **Q8, le 30/11 : tout avant le rodage.** « Je pense que tout avant le rodage passe largement dans les délais.
  Les tests qui demandent le desktop peuvent attendre mercredi ou jeudi (en télétravail), ce qui laisse ce soir et
  tout demain pour clear ça, plus ce qu'avait prévu notre calendrier. » Les trois tranches du § 5 se font donc d'un
  seul tenant, avant le 08/12. L'avis de Claude était un premier pas seulement ; il n'est pas retenu.

## 7. Hors périmètre, et non vérifié

**Hors périmètre.**

- Les droits, la table des ordres, l'envoi : Lun-Ecosystem/lun-docs#242. Annuler ou corriger un rangement depuis le
  Journal en dépend : Natsume le demande au poste, sous son droit.
- Les fronts des satellites (le rail, la couleur des agendas, l'écran large) : Lun-Ecosystem/lun-acedia#145,
  Lun-Ecosystem/lun-acedia#98.
- La phrase que l'agent d'un poste écrit après une carte tranchée (#245) : le résultat de la carte la remplace pour
  le Journal ; la phrase elle-même reste dans le fil du poste.
- Ce qu'est une urgence sans règle (Lun-Ecosystem/lun-anima#135, première partie).

**Non vérifié.**

- Aucun résultat n'a été écrit ni lu par un modèle : que Natsume réponde juste à « tu as fait quoi de ce mail ? »
  avec ces lignes reste à mesurer.
- Le poids du Journal si tout mail rangé monte : compté sur sept jours d'une instance jeune, pas sur un mois.
- L'outil que l'agent de Lun'Acedia choisit pour « mes mails récents » : déduit d'un seul échange.
- Le regroupement dans la liste du Journal (Q1) n'a pas de maquette.
