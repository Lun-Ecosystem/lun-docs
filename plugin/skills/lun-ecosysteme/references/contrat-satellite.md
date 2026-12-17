<!-- Copie générée depuis standards/contrat-satellite.md : ne pas modifier ici -->
# Contrat satellite

> Ce que tout satellite expose pour être piloté par Lun'Anima sans que le core connaisse son métier.
> Décision : [ADR 0004](../adr/0004-delegation-aux-agents.md), qui remplace l'[ADR 0003](../adr/0003-contrat-satellite.md).
> Version du contrat : **v1.9**.

## Principe

Un satellite est **garant de sa logique métier** et opère seul. Le core est un manager, le satellite un
poste : Natsume lui délègue, lit son bilan du jour, écoute ses alertes et restitue. Le core ne refait
jamais le travail d'un satellite, ne décide jamais à sa place et ne recopie pas ses données. Deux
satellites ne se parlent jamais : tout croisement passe par le core.

## Routes

Toutes sous `/lun/v1`, en JSON, avec `Authorization: Bearer <jeton>`, sauf `pair` et `authorize`. Elles s'ajoutent à
l'API métier du satellite.

| Route | Rôle | Réponse |
|---|---|---|
| `GET /lun/v1/authorize?client&redirect_uri&state&code_challenge` | publique, mène à la page d'autorisation du satellite | page HTML, ou redirection vers `redirect_uri` |
| `POST /lun/v1/pair` `{ code }` ou `{ code, code_verifier, client }` | échange un code d'appairage (6 chiffres) ou un code d'autorisation contre un jeton ; corps déclaré `application/json`, sinon 415 | `{ token, satellite: { id, nom, version } }` |
| `GET /lun/v1/health` | santé et état | `{ status, reason?, version, contract?, paused?, pausedBy?, agent?, agentName? }` |
| `GET /lun/v1/costs?since=<ISO>` | dépense depuis une date | `{ currency: 'USD', since, until, total, items }` |
| `POST /lun/v1/pause` `{ reason?, by? }` | coupe toute action automatique | `{ status }` |
| `POST /lun/v1/resume` `{ by? }` | rétablit les actions automatiques | `{ status }` |
| `GET /lun/v1/events` | flux SSE des événements, reprise par `Last-Event-ID` | flux |
| `GET /lun/v1/actions` | actions disponibles | `{ actions }` |
| `POST /lun/v1/actions/:name` | invoque une action, corps validé par son schéma | `{ ok, result?, error? }` |
| `POST /lun/v1/agent` `{ request, context?, demand? }` | confie une demande à l'agent du satellite | `AgentReply` |
| `GET /lun/v1/cards?status=pending` | cartes du satellite (par défaut, en attente), de son agent comme de son tri | `{ cards: Card[] }` |
| `GET /lun/v1/cards/:id` | une carte, quel que soit son statut | `{ card: Card }` |
| `POST /lun/v1/cards/:id/accept` `{ input?, values? }` | valide une carte, `input` remplace l'entrée (« Modifier »), ou porte `{ answer }` pour une carte qui a des `options` ; `values` corrige ses `fields` avant de valider | `{ card: Card }` |
| `POST /lun/v1/cards/:id/refuse` | refuse une carte | `{ card: Card }` |

## Types

```ts
type Status = 'ok' | 'paused' | 'degraded';
type Importance = 'urgent' | 'normal' | 'low' | 'info' | 'log'; // paliers P0 à P4 : standards/notifications.md

interface Health { status: Status; reason?: string; version: string; contract?: string; paused?: true; pausedBy?: 'core' | 'local'; agent?: true; agentName?: string; agentRole?: string } // contract : version du contrat servie, `'1.9'` ; paused : en pause alors que l'état affiché est degraded ; pausedBy : qui a posé la pause ; agent : sert `/agent` ; agentName : nom de l'agent, absent tant que le réglage est vide ; agentRole : ce dont l'agent s'occupe, en quelques mots, absent s'il est vide
interface CostItem { provider: string; model?: string; amount: number; calls: number }
interface Costs { currency: 'USD'; since: string; until: string; total: number; items: CostItem[] }
interface LunEvent { id: string; type: string; importance: Importance; at: string; title: string; data?: unknown; link?: string; lines?: string[]; fact?: Fact } // link : chemin dans le front du poste (`/…` ou `#/…`), jamais une adresse ; lines : contenu montré à l'urgence dépliée, ou de quoi parle le fait (« De : … ») ; data.due : heure limite ISO, quand le poste la connaît ; fact : l'état d'un traitement, voir « Fait d'un traitement »
interface Action { name: string; description: string; input: object /* JSON Schema */; effect: 'read' | 'write' | 'delete'; ask?: AskField[]; undo?: 'inverse' | 'hold' | 'final' } // undo : comment le geste se défait, absent pour une lecture, pour « lu, non lu » et pour un défaire, voir « Défaire » ; ask : ce que la personne doit avoir dit avant que le core confie cette action ; le core le lui demande s'il manque. Les champs obligatoires de `input` restent vérifiés par le poste ; `input` ne marque obligatoire que ce que l'appelant doit donner. AskField = { name: string; label: string } : la clé de l'entrée et les mots de la question
interface ActionResult { ok: boolean; result?: unknown; error?: string }

interface AgentRequest { request: string; context?: Record<string, string>; demand?: { id: string; channel: 'written' | 'voice'; from?: string; questions?: true; resumes?: true; right?: 'show' | 'alone' | 'never' } } // request : les mots de CrOliX pour un message écrit (cités par le modèle du core, vérifiés par son code), le texte de l'assistante pour un message dit ; contexte libre borné ; demand : la demande du core que ce tour sert, son identifiant (`[\w:.-]`, 100 signes au plus), comment elle a été dite, et le nom de qui la transmet ; illisible, elle est ignorée sans erreur ; questions : le core sait lire une question ; resumes : `request` est la réponse à la question de cette demande, même identifiant ; right : ce que l'assistante du core peut faire chez ce poste pour cette demande, `show` s'il est absent, inconnu ou illisible
interface AgentReply { summary: string; cards: Card[]; refs: Ref[]; cost: { currency: 'USD'; amount: number }; outcome?: { kind: 'done' } | { kind: 'failed'; reason: string } | { kind: 'cards' } | { kind: 'question'; question: string } } // outcome : ce que l'agent rend ; `cards` dès qu'une carte attend (seules les cartes `pending` de `cards` attendent CrOliX), sinon ce qu'il a déclaré, absent s'il n'a rien déclaré ; une sorte inconnue se lit comme absente ; question : une ligne, 500 signes au plus, reprise dans `summary`, une seule par demande
interface Fact { treatment: string; rank: number; kind: string; state: string; cause?: { by: 'crolix' | 'natsume' | 'core' | 'agent' | 'rule' | 'ai'; surface: string }; object?: { type: string; id: string; title?: string }; result?: string; relation?: { rel: 'undoes'; treatment: string }; via?: { type: 'proposal' | 'card'; id: string }; group?: string; parent?: string; doneAt?: string; wroteAt?: string } // voir « Fait d'un traitement »
interface Ref { type: string; id: string; title: string } // ce que la réponse cite : un mail, un événement…
type CardStatus = 'pending' | 'done' | 'refused' | 'failed' | 'expired';
interface Card { id: string; action: string; effect: 'write' | 'delete'; title: string; lines: string[]; status: CardStatus; at: string; error?: string; link?: string; kind?: string; reason?: string; sends?: true; options?: string[]; importance?: Importance; bulk?: true; fields?: CardField[]; withdrawn?: 'archived' | 'trashed' | 'spam' | 'alone' | 'moved' | 'deleted' | 'before' } // lines : cible et nouvelles valeurs, rédigées pour un humain ; link : chemin dans le front du poste (`/…` ou `#/…`), jamais une adresse ; kind : libellé court du type (« Nouvelle fiche ») ; reason : la raison, à la troisième personne ; sends : valider envoie quelque chose hors de chez CrOliX ; options : réponses proposées d'une question ; importance : palier de la carte, fixé par le poste, absent il vaut `normal` ; bulk : le poste la tient pour groupable, ce que lit la porte d'attention du core, pas sa validation groupée ; fields : ce que CrOliX peut corriger avant de valider ; withdrawn : sur une carte `expired` seulement, pourquoi le poste l'a retirée sans décision
interface CardField { name: string; label: string; value: string[]; choices: { value: string; label: string }[]; multiple?: true } // value : le choix proposé ; multiple : plusieurs choix permis, sinon exactement un
interface DigestItem { type: string; title: string; at: string; ref?: Ref; box?: { id: string; name: string }; synthesis?: string } // box : la boîte actuelle d'un mail rangé ; synthesis : deux lignes au plus, masquées des secrets
interface Digest { since: string; until: string; received: DigestItem[]; done: DigestItem[]; pending: number }
```

Les dates sont en ISO 8601 UTC, les montants en dollars avec deux décimales au moins. Ces types
restent écrits ici ; un paquet partagé ne sera créé que si deux projets en ont réellement besoin.

`effect` dit ce que fait une action : `read` ne change rien, `write` modifie, `delete` supprime, ou retire de ce qui
se lit (un fait barré de la bibliothèque, jamais effacé). Ajout compatible au contrat v1 : un client qui l’ignore
continue de fonctionner. Un agent qui agit par ces actions garde toujours la main de l’utilisateur sur les `delete`.

## Appairage

- Le code est **donné par le satellite**, par son front ou par sa commande `pair-code`, à usage unique,
  valable **10 minutes**. Il s'affiche groupé par trois (« 482 917 ») ; `pair` ignore les espaces, rien d'autre.
- Le jeton obtenu est propre à un client (le core, un appareil) et révocable depuis le satellite.
- **Appareil** : navigateur relié par un code à 6 chiffres. **Application** : client relié par
  autorisation, enregistré au nom de `client` (le core). Les deux sont listés et retirables côté
  satellite ; retirer est une révocation douce.
- Jamais de secret serveur saisi à la main, jamais de jeton dans un dépôt.
- **Verrou** : 5 échecs de `POST /lun/v1/pair` sur une fenêtre glissante de 10 minutes bloquent
  l'appairage. Le verrou est global, ne compte ni les refus volontaires ni les refus en 415, annule les codes d'appairage
  et d'autorisation en cours puis remet le compteur à zéro. Les codes demandés ensuite marchent
  normalement.

### Liaison par autorisation

Flux OAuth 2.0 « authorization code » avec PKCE (S256), simplifié : un satellite, un client à la fois.
Le code à 6 chiffres reste valable (appareils, repli sans navigateur pour le core).

1. Le client choisit `state` et `code_verifier` au hasard, puis ouvre
   `GET /lun/v1/authorize?client=<nom>&redirect_uri=<uri>&state=<state>&code_challenge=<S256>`.
2. Le satellite vérifie les paramètres, puis sert sa page d'autorisation : nom du client, hôte de
   `redirect_uri`, ce que le contrat permet.
3. **Autoriser** : le front, avec son jeton d'appareil, obtient du serveur un **code d'autorisation**
   (usage unique, **2 minutes**, lié à `client`, `redirect_uri` et `code_challenge`) et redirige vers
   `redirect_uri?code=<code>&state=<state>`. La route qui délivre le code exige un jeton d'appareil
   valide.
4. **Refuser** : redirection vers `redirect_uri?error=access_denied&state=<state>`.
5. Le client vérifie `state`, puis échange le code par `POST /lun/v1/pair`
   `{ code, code_verifier, client }`. Le satellite vérifie que `code_verifier` correspond à
   `code_challenge` et répond `{ token, satellite }`. Le jeton est enregistré comme application.

**Boucle locale seulement** : `redirect_uri` n'est accepté que si le schéma est `http:` et l'hôte
exactement `127.0.0.1` ou `localhost` (port libre). Tout autre `redirect_uri` est refusé sur la page,
avant toute action. Plusieurs autorisations peuvent être en attente, chacune avec son code.

## Comportements

- **Deux pauses** : `pause` accepte `{ reason?, by?: 'core' }` et `resume` `{ by?: 'core' }` ; `Health.pausedBy` dit qui l'a posée. `resume` avec `by: 'core'` ne lève qu'une pause du core ; une pause locale ne se lève que dans le front du poste. Un `409` répond à une pause déjà posée (ou à une reprise d'une pause non posée) de la même origine ; le core le prend pour un accusé.
- **Pause du core** (décision de CrOliX) : le poste garde son tri par règles seules (sans modèle, gratuit), donc ses urgences issues de règles remontent ; il répond à `/agent` pour les demandes de CrOliX et les gestes, « C'est fait » compris, et sert ses lectures, ses événements et les gestes sur ses cartes ; tout ce qui est automatique et passe par le modèle s'arrête.
- **Pause locale** : arrêt complet de ce poste, qui devient muet pour le core ; `/agent` répond qu'il est en pause.
- **Nom d'agent** : `Health.agentName`, tiré d'un réglage du poste, **vide par défaut** ; vide ou absent, il n'est pas envoyé et aucune ligne Agent n'apparaît.
- **Importance** : fixée par le satellite selon [`notifications.md`](notifications.md) (paliers P0 à P4). Le core rend selon le mode ; le satellite ne connaît pas les modes. `low` et `log` inconnus d'un client valent `info`.
- **Délégation et cartes** : `/agent` seulement si `health` porte `agent: true` ; `/cards` toujours pour un poste qui déclare `contract` `1.5` ou plus (liste vide s'il n'a rien), seulement avec `agent: true` en dessous. L'agent applique ses règles. Écriture = carte ; suppression = toujours une carte, quel que soit le mode ; jamais d'envoi de message. Une lecture simple peut passer par une action du catalogue, sans agent.
- **Cartes** : elles vivent chez le satellite, qui garde la décision. Le core les affiche et transmet le geste ; une carte qui n'est plus en attente ne se valide ni ne se refuse. Sans `kind`, le core écrit « Carte ». Une carte qui a `sends` ou `options` n'entre jamais dans la validation groupée : un poste ne pose jamais `bulk` sur elle. Une réponse libre (hors `options`) qu'une carte ne sait pas prendre vaut `400`. Un poste `1.6` émet un événement d'importance `log` chaque fois qu'une carte quitte l'attente, d'où que vienne la décision (le core, son écran, une action) ou quand il la retire, et seulement quand son état a changé. L'événement ne porte pas la décision : le core relit la carte par `GET /lun/v1/cards/:id`. Une carte retirée sans décision (son objet a disparu, son jour est passé) se lit `expired`, ou n'existe plus (404) si le poste ne la garde pas. Un poste peut signaler de même une carte qui revient en attente ou qui vient de naître.
- **Propositions** : une proposition qui attend un geste de CrOliX est une carte, qu'elle vienne de l'agent du poste ou de son tri ; elle sort par `/cards` et se tranche par le même geste : la décision reste au poste, son résultat monte. Sa raison va dans `reason`, sa synthèse dans `lines`, deux lignes au plus, masquée des secrets ; le corps d'un mail ne quitte jamais le poste. Un poste 1.5 ne double pas une carte d'un événement « en attente » : la carte porte le palier (`importance`). Une proposition du tri de Lun'Acedia ne se tranche (valider, corriger, refuser) que si son mail est encore en boîte de réception : sinon le geste est refusé avec sa raison (`409` sur la carte, `{ ok: false, error }` à l'action), sans rien écrire chez la source et sans fait.
- **Fait d'un traitement** (`fact`, ajout du 07/12) : un traitement est ce qu'un poste fait d'un objet (`treatment`, son identifiant stable) ; chaque état qu'il prend est un fait, écrit une fois, de `rank` croissant, jamais modifié, porté par un événement d'importance `log`. Le core ne retient un fait que si `treatment` (non vide), `rank` (entier de 1 ou plus), `kind` et `state` sont lisibles ; sinon l'événement se lit comme avant. Un fait n'ajoute aucune notification ; les faits d'un même `treatment` font une seule entrée du Journal, le plus haut `rank` fait foi, et `result` (écrit par le poste pour un humain, deux lignes au plus, masqué des secrets) en est la phrase. États servis : `done`, `failed` (un échec laisse son fait et rend l'erreur). `relation` dit qu'un fait défait un autre traitement, et seul un défaire `done` défait ; `parent` nomme la demande du core (`delegation:<id>`) d'où vient le geste, `via` la proposition ou la carte, `group` le lot de l'écran, `cause` qui l'a voulu et par quelle surface. L'en-tête `x-lun-cause` (`crolix` ou `natsume`) sur `POST /actions/:name`, posé par le relais du core, n'est lu que pour un jeton d'appareil (sinon la cause est `core`) et jamais pris dans l'entrée ; `natsume` y est refusé (403) tant que ses droits ne sont pas écrits. Le même en-tête est lu sur `POST /cards/:id/accept` et `refuse`, pour tout jeton : `crolix` dit qu'une personne a décidé et devient la cause du fait ; `natsume` est la cause sans personne ; absent ou autre, la cause est `core` et **personne n'a décidé**. Sans personne, la décision se fait et le poste n'en apprend rien.
- **Défaire** : `undo` sur `Action` dit trois familles. `inverse` : le geste part tout de suite et se défait, par `journal.undo` pour un geste sans fait, par `treatment.undo` pour une sorte qui en rend un ; `treatment.undo` `{ id }` (effet `write`) écrit un traitement neuf, de `relation` `undoes`, qui remet l'objet comme il était ; le premier reste `done`, un seul inverse vit, aucun délai, l'état de l'objet garde (empreinte relue chez la source, sous un verrou par objet). `hold` : le poste tient le geste avant de le faire, pour une durée qu'il déclare, puis répond « trop tard » ; seul le poste dit « annulé » (non servi). `final` : ni l'un ni l'autre. Un refus répond `{ ok: false, error }`, ne crée aucun traitement, et dit l'un de ces cinq textes exacts : « Traitement introuvable » (inconnu ou échoué), « Action déjà annulée », « Le mail a changé depuis, annulation refusée », « Un geste est déjà en cours sur ce mail », « Un défaire ne se défait pas : ranger à nouveau ». Sortes de Lun'Acedia servies : `mail.file`, `mail.archive`, `mail.trash`, `mail.untrash`, `mail.spam`, `mail.tags` (`inverse` ; chacune laisse un fait et se défait par `treatment.undo`, l'inverse remet les étiquettes d'avant, corbeille comprise ; carte : oui, sauf `mail.file` sous `alone`) et leur inverse `mail.unfile` (`final`) ; une décision sur une proposition du tri (`mail.validate`, `mail.correct`, `mail.refuse`, ou le geste de sa carte) laisse un fait elle aussi : celui du déplacement quand elle déplace le mail (surface `validation` ou `correction`), sinon un fait de sorte `mail.decision` (un refus, surface `refusal`, ou une validation qui ne change aucune étiquette) ; `treatment.undo` la défait de même, remet la proposition en attente et le signale comme une carte qui revient en attente ; `journal.undo` d'une ligne qui porte un traitement passe par lui, une ligne plus ancienne se défait comme avant ; « lu, non lu » est l'état de l'objet, hors traitement.
- **Correction** (`fields`, `values: Record<string, string[]>`) : chaque clé de `values` est le `name` d'un champ, chaque valeur prise dans ses `choices` ; une clé absente garde `value` ; un champ sans `multiple` attend exactement un choix. Une carte n'a jamais à la fois `fields` et `options`. Le core n'envoie `values` qu'à une carte qui porte `fields` ; le poste le traduit dans son métier. La validation groupée est, côté core, une suite de `accept` sur les cartes `write` sans `sends` ni `options`, sans route nouvelle : une carte `delete` n'y entre jamais et `bulk` n'y décide pas ; une carte corrigée en sort et part seule, par `values`.
- **Bilan du jour** : tout satellite à données sert l'action de lecture `day.digest` `{ since, until, boxes? }` (ISO UTC) qui rend un `Digest`. Le core choisit la période ; le satellite ne connaît pas la journée de Natsume. Un poste qui reçoit un lot à traiter en sert le bilan par une action de lecture de son catalogue : son état et son motif, ce qu'il a reçu, proposé, demandé, et ce qu'il a écarté avec la raison ; il garde donc cette trace. Le core le lit quand il en a besoin, sans événement poussé.
- **Filtre par boîte** (`boxes`, identifiants de boîtes, posé par le core) : `received` et `done` ne gardent que les mails dont la boîte actuelle est l'une d'elles, et qui y ont été rangés avec l'accord de CrOliX (une règle, une proposition validée ou corrigée), évalué au moment du bilan ; `pending` ne change pas ; un poste sans boîtes l'ignore. Avec `boxes`, le poste écrit la synthèse qui manque (une petite requête par mail, comptée comme tout appel payant, bornée en nombre par appel du bilan), jamais en pause, en mode dégradé ou au plafond : l'élément reste alors sans `synthesis` ; sans `boxes`, aucune synthèse ; au-delà de la borne, l'appel suivant reprend. Le core ne passe `boxes` qu'à un poste qui déclare `contract` `1.5` ou plus. Pour la bibliothèque, rien n'entre d'un poste en dessous de 1.5 ; un élément dont `box.id` manque ou sort des `boxes` est jeté, un élément sans `synthesis` n'est pas envoyé, et les doublons sont retirés par `ref.id`. Un poste bibliothèque qui déclare `1.8` ou plus n'ouvre de fiche, pour un lot du core, que d'un type que ses données réservent à la nuit, n'écrit plus d'échéance, écarte ce que CrOliX a refusé depuis moins de 30 jours, avec la raison `deja-refusee` dans le bilan du lot, et dit sur la carte la source d'un fait qui ne vient pas de la conversation. Le core ne lui envoie qu'à partir de `1.8` ce que la nuit tire du bilan : un mail par sa boîte et sa synthèse, sans son objet, un rendez-vous passé de l'agenda ; jamais une alerte.
- **Alertes** : `urgent` est réservé aux alertes issues de règles déterministes, pour joindre CrOliX en direct. Le core reçoit tout le flux et le rend par sa porte d'attention ([`notifications.md`](notifications.md)) : le poste fixe le palier, la porte choisit la sortie.
- **Coûts** : chaque appel payant (LLM, API) est compté par le satellite lui-même.
- **Crédit épuisé** : `health` passe en `degraded` avec la raison ; les lectures continuent.
- **Clé de service** : types d'événement recommandés pour un satellite qui dépend d'une clé d'API. Jamais la clé elle-même, au plus ses 4 derniers caractères. Pas de doublon après un redémarrage.

  | Type | Importance | Cas |
  |---|---|---|
  | `key.invalid` | `normal` | la clé est refusée par le fournisseur |
  | `key.restored` | `log` | la clé refusée refonctionne |
  | `key.expiring` | `normal` à J-3, `low` à J-14 | échéance proche, `data: { daysLeft: 14 \| 3, expires: 'AAAA-MM-JJ' }` |

## Erreurs

| Code | Cas |
|---|---|
| 400 | corps invalide (schéma de l'action, `since` illisible) ; dans `values`, une clé inconnue, un choix hors des `choices`, un champ sans `multiple` qui n'a pas un seul choix ; `values` avec `input` ou `answer`, ou sur une carte sans `fields` |
| 401 | jeton absent, invalide ou révoqué ; code d'appairage expiré |
| 404 | action inconnue ; carte inconnue (au geste comme à sa lecture), corps `{ error }` ; `/agent` sur un satellite sans agent ; `/cards` sur un poste de contrat 1.4 ou moins sans agent |
| 409 | `pause` alors que déjà en pause, `resume` alors que déjà actif ; carte qui n'est plus en attente ; proposition du tri dont le mail a quitté la boîte de réception |
| 415 | `pair` : corps non déclaré en `application/json` ; refusé avant d'être lu, sans échec compté au verrou |
| 503 | service `degraded` pour l'opération demandée |

Corps d'erreur : `{ error: string }`, message lisible par un humain.

## Fronts

Un satellite a un **front autonome complet**, aussi mode de secours, qui ne connaît que son serveur (ni Natsume, ni un autre satellite). Les apps de Lun'Anima ont **leurs propres écrans**, passent par
le core et n'intègrent jamais ceux d'un satellite : se ressembler n'est pas un doublon. Quand un `link` est présent, le core ouvre le front à ce chemin, à une adresse qu'il règle lui-même, et le front n'en sait rien.

## Versionnement

Une rupture (route retirée, champ renommé ou rendu obligatoire) crée `/lun/v2`. La v1 reste servie jusqu'à ce que le core soit migré. Ajouter un champ optionnel ou une route (comme `authorize`) n'est pas une rupture.
Sans rupture de route ni de champ, la v1.1 ajoute `agent`, `cards`, `day.digest`, `Health.agent`, les importances `low`, `log`, la v1.2 `brain.due` (Avaritia §4.2), la v1.3 `link` sur `Card` et `LunEvent`. La v1.4 ajoute `by`, `pausedBy`, `agentName`, `contract`, `kind`, `reason`, `sends`, `options`, `answer`, `lines` et `data.due`, et **change le comportement en pause** : un poste qui ne déclare pas `contract` `1.4` ou plus est muet pour le core. La v1.5 ajoute `importance`, `bulk` et `fields` sur `Card`, `values` au geste, `boxes` à `day.digest`, `box` et `synthesis` sur `DigestItem`, et **change deux comportements** pour un poste qui déclare `1.5` : `/cards` ne dépend plus de `agent`, et une proposition de tri est une carte, sans événement « en attente » en double ; le core ne passe `boxes` qu'à un tel poste. La v1.6 ajoute `GET /lun/v1/cards/:id` et l'événement `log` d'une carte qui quitte l'attente ; un poste qui déclare `1.6` tient aussi tout ce que demande la 1.5. La v1.7 ajoute `brain.lot` au catalogue de Lun'Avaritia, `unread` à `mail.list` et `since`, `until` à `stats.today` dans celui de Lun'Acedia. Un poste plus ancien ne connaît pas `brain.lot` (`404`) et ignorerait les champs nouveaux sans erreur : le core ne passe ces champs qu'à un poste qui déclare `1.7` ou plus. La v1.8 ajoute `declined` aux événements de `agenda.list` chez Lun'Acedia (absent, il vaut non refusé) et la raison `deja-refusee` au bilan d'un lot, et change ce qu'un poste bibliothèque fait d'un lot de la nuit. Un core plus ancien ignore l'un et l'autre ; face à une bibliothèque plus ancienne, le core n'envoie que les messages de CrOliX. La v1.9 ajoute `ask` sur `Action` (ce qu'il faut avoir dit avant de confier une action) : un core plus ancien l'ignore, et face à un poste qui ne le déclare pas le core ne demande rien avant de confier. **Ajouts du 01/12/2026, sans numéro de version** (Lun'Acedia les sert en déclarant `1.9`) : `agentRole` sur `Health`, `demand` sur `AgentRequest`, `outcome` sur `AgentReply`, et l'en-tête `x-lun-cause: natsume` lu sur `/agent`, qui dit que l'assistante du core transmet la demande de CrOliX : une étiquette d'auteur, qui ne lève à elle seule aucune carte. Une carte née d'une telle demande garde cet auteur et nomme la demande comme parent du fait qu'elle écrit. Le core n'envoie l'en-tête et `demand` qu'à un poste qui publie `agentRole` ; un poste plus ancien ne reçoit que `{ request }`, un core plus ancien ignore `outcome`. **Ajouts du 02/12/2026, sans numéro de version** : `questions`, `resumes` et `right` sur `demand`, la sorte `question` d'`outcome`. Le poste ne rend une question qu'à une demande qui porte `questions` et un identifiant lisible, et la garde ouverte sans délai : le délai est tenu par le core. La réponse revient par la même route, avec le même identifiant et `resumes` ; elle prend la question une seule fois et joue un tour neuf, qui ne rend jamais d'autre question. Une question inconnue ou déjà prise rend `failed` sans rien exécuter ; un tour de reprise qui ne rend aucun `outcome` (pause, modèle absent, plafond) laisse la question ouverte, et la réponse peut revenir. Un poste plus ancien ignore les deux champs, un core plus ancien ne les envoie pas. `right` ne vaut que sous la cause `natsume` : `show`, toute écriture est une carte, comme avant ; `never`, l'agent ne reçoit que les lectures pour cette demande ; `alone`, une écriture ne part sans carte que si le poste déclare sa sorte ainsi (aujourd'hui `mail.file` seule), sa carte rendue déjà faite, et seulement quand la demande est écrite, comme celle qui a posé la question à une reprise (canal absent ou illisible : la carte) ; toute autre écriture et toute suppression restent des cartes. Un poste plus ancien ignore `right` et garde la carte, un core plus ancien ne l'envoie pas. **Ajouts du 07/12/2026, sans numéro de version** (Lun'Acedia les sert en déclarant `1.9`) : `fact` sur `LunEvent` et l'événement `log` qui le porte, l'en-tête `x-lun-cause` sur les actions, l'action `treatment.undo`, et `undo` sur `Action` (optionnel). Un core plus ancien ignore `fact` et `undo` et lit l'événement comme avant ; face à un poste qui ne les sert pas, le core écrit l'entrée comme avant. **Ajout du 14/12/2026, sans numéro de version** (Lun'Acedia et Lun'Avaritia le servent en déclarant leur contrat actuel) : `POST /lun/v1/pair` refuse en 415 un corps qui n'est pas déclaré `application/json`, avant de le lire, sans compter d'échec au verrou ni consommer de code. Un client qui déclare déjà son corps en JSON, comme le core et les fronts, ne voit aucun changement. **Ajouts du 14/12/2026 pour les décisions du tri, sans numéro de version** (Lun'Acedia les sert en déclarant `1.9`) : la sorte de fait `mail.decision` et la surface `refusal` ; l'en-tête `x-lun-cause` lu sur les deux routes de geste d'une carte, pour tout jeton ; le refus d'une décision dont le mail a quitté la boîte de réception ; le signal d'une carte revenue en attente après un défaire. Un core plus ancien n'envoie pas l'en-tête : ses gestes de carte se font et le poste n'en apprend rien ; il lit le fait neuf comme tout fait. Un poste plus ancien ignore l'en-tête. **Ajout du 15/12/2026 pour une proposition du tri retirée, sans numéro de version** (Lun'Acedia le sert en déclarant `1.9`) : `withdrawn` sur `Card`. Une proposition en attente dont le mail quitte la boîte de réception est retirée : sa carte est servie `expired` avec `withdrawn`, `archived`, `trashed` ou `spam` pour un geste fait à la main par une personne, `alone` pour un rangement fait sans personne, `moved` pour un mail changé chez Google, `deleted` pour un mail supprimé chez Google, `before` pour une proposition sortie avant cet ajout. Le mail revenu en boîte de réception, la même carte revient `pending`, datée de son retour, jamais `bulk`, et le poste le signale une fois ; un rangement automatique défait donne de même une carte `pending`. Décider une carte retirée est refusé comme pour tout mail sorti de la boîte de réception. Un core plus ancien ignore `withdrawn` et écrit la carte retirée comme avant ; face à un poste qui ne le sert pas, ou à une valeur qu'il ne connaît pas, le core écrit de même.
