# Lun'Avaritia : l'import range chaque note dans le type dit par son en-tête. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-avaritia#64 (`niveau:standard`).
>
> **État :** rédigé le 29/11, contesté et réduit le 29/11 (voir « La contestation »). **Validé par CrOliX le 29/11**,
> avec sa réponse sur la note sans `type:` (voir « La réponse de CrOliX »). **Exécuté le 29/11** :
> Lun-Ecosystem/lun-avaritia#66 et Lun-Ecosystem/lun-docs#250, en brouillon. Remarques hors périmètre :
> Lun-Ecosystem/lun-avaritia#65.
>
> **Source :** l'issue #64 et le besoin redit par CrOliX le 29/11 : créer la base de départ de la bibliothèque en
> important un dossier Markdown qu'il écrit en partie lui-même, sans tout écrire, puis laisser le modèle la
> compléter au fil des notes et des nuits. Le besoin et le périmètre sont validés ; ils ne se rouvrent pas ici.
>
> Code relu sur `main` de lun-avaritia, `7192534` (0.4.0). Le graphe d'abord, puis chaque point dans le code. Les
> lignes citées sont à ce commit.

**But :** une note dont l'en-tête dit `type: Personne` devient, à l'import, une fiche du type Personne. Aucun
écran ne change le type d'une fiche : c'est à l'import qu'il se choisit. Le texte de la note reste la
synthèse de la fiche, sans transformation en faits datés.

## Critères de fin

Ceux de #64.

- [x] Une note avec `type: Personne` devient une fiche de type Personne.
- [x] Une note sans `type:`, ou d'un type inconnu, devient une fiche « Note » ; la carte d'import porte un
      avertissement qui nomme la note et le type inconnu, et une ligne qui nomme les notes sans `type:`.
- [x] Un import sans en-tête crée les mêmes fiches qu'avant ; la carte porte en plus la ligne des notes sans type.
- [x] Un test par comportement changé ; l'aide de l'écran d'import et le README disent l'en-tête.
- [x] Prouvé en local : `npm test` et les barrières vertes, sortie dans la PR.

| Dépôt | Branche | Issue | Niveau |
| --- | --- | --- | --- |
| lun-avaritia | `feat/import-type` | #64 | standard |
| lun-docs | `docs/import-type` | #64 (ce plan, la fiche de flux, le cahier) | standard |

## Ce que le code fait aujourd'hui

**La lecture du dossier**, sans modèle.

- `server/src/brain/obsidian.ts:34` : `parseVault(files)` rend `{ notes, warnings }` et ne lève jamais.
- `obsidian.ts:15` : `frontmatterOf` lit un bloc `---` de lignes `clé: valeur`. Les clés sont prises telles
  quelles (`[\w-]+`, sensibles à la casse, l. 21). Les guillemets autour de la valeur sont retirés (l. 24). Une
  liste `- a` / `- b` se joint en `a, b` (l. 25-27). Un bloc illisible donne un avertissement et un en-tête vide
  (l. 48).
- `obsidian.ts:3-8` et `:54` : chaque `ImportedNote` porte `title`, `body`, `links` et `frontmatter`.

**Le brouillon.**

- `server/src/brain/routes.ts:236-254` : `POST /api/import` vérifie la forme et les limites (`MAX_FILES` 2000,
  `MAX_VAULT_CHARS` 20 Mo, l. 33-34), appelle `parseVault`, puis `addDraft` avec
  `{ kind: 'import', fiches: notes, warnings }`. La réponse est `{ draft, notes, warnings }`.
- `server/src/brain/drafts.ts:70` : le brouillon d'import garde les notes entières (`ImportedNoteSchema`), donc
  leur `frontmatter`. Aucun changement de forme n'est nécessaire.

**L'acceptation.**

- `drafts.ts:219-241` : `applyImport` prend le type nommé exactement « Note », sinon le premier type, et crée
  toutes les fiches de ce type (l. 225-231), `synthesis: n.body`. Puis les liens `mentionne` (l. 232-238), avec un
  avertissement par lien introuvable (`warn`). Le `frontmatter` ne sert pas.
- `drafts.ts:312` et `:321-328` : `applyDraft` part des `payload.warnings`, y ajoute ceux de l'acceptation, et les
  écrit dans la colonne `warnings` du brouillon fait.

**La carte.**

- `drafts.ts:407` : `cardOf` est la carte du contrat (lue par le core, `server/src/contract/routes.ts:185-203`).
  Pour un import (l. 445-448) : un titre « Import de N notes » et dix lignes « Note : titre ». Les avertissements
  viennent de `d.warnings` (l. 450), qui vaut `[]` tant que le brouillon attend (`server/src/db.ts:92`). **Une
  carte d'import en attente ne montre donc au core aucun avertissement**, même ceux de la lecture d'aujourd'hui.
- `app/src/valider/DraftItem.svelte:120-125` : dans « À valider », l'écran liste dix titres puis
  `p.warnings` (ceux du brouillon). Il ne lit pas `card.lines` (`app/src/valider/drafts.ts:33`).

**Les types.**

- `server/src/brain/store.ts:183` : `listTypes` rend `{ id, name, night }` par `id`. `addType`, `renameType` et
  `removeType` (l. 207-225) les changent à tout moment ; `removeType` refuse un type porté par une fiche.
- `server/src/db.ts:46` : `name TEXT NOT NULL UNIQUE`, unicité sensible à la casse et aux accents (SQLite
  `BINARY`). « Personne » et « personne » peuvent coexister.
- `server/src/brain/export.ts:53` : l'export Markdown écrit déjà `type: "Personne"` dans l'en-tête de chaque
  fiche. Une fois les guillemets retirés par `frontmatterOf`, un export réimporté retrouve ses types.

**Les écrans et les écrits.**

- `app/src/screens/Depots.svelte:136-144` : la zone « Importer un coffre Obsidian », aide « Un dossier : seules les
  notes Markdown sont lues. »
- `README.md:27` (lun-avaritia) : « import Obsidian, et export Markdown d'un fichier par fiche », sans l'en-tête.
- lun-docs `docs/flux/07-bibliotheque.md:515-553` (S7.11) : l'étape 5 dit « une fiche par note, du type Note ».
- lun-docs `docs/specs/2026-10-28-lun-avaritia-v1-design.md:48-50` : « chaque note devient une fiche de type
  Note ».

**Le contrat satellite** n'est pas touché : l'import est une route locale de l'écran (`/api/import`), aucune
action du catalogue ne l'appelle (`parseVault` et `kind: 'import'` ne sortent pas de `brain/`). La carte du
contrat (`cardOf`) n'est pas
modifiée.

## Les choix

1. **Le type se résout par son nom, à l'acceptation, et s'annonce à la lecture.** Le brouillon ne change pas de
   forme : il garde déjà l'en-tête. Une seule fonction pure, `noteType(types, note)`, dans `obsidian.ts`, rend
   l'id du type et, le cas échéant, le nom inconnu. Elle sert à deux endroits :
   - la route, juste après `parseVault`, sur `listTypes` : un avertissement par type inconnu, dans
     `payload.warnings`, donc visible dans « À valider » avant d'accepter ;
   - `applyImport`, sur `listTypes` relu dans la transaction : c'est elle qui range la fiche. Elle n'ajoute pas
     d'avertissement : celui de la lecture suffit, et rien n'est dit deux fois.

   Pourquoi pas un `typeId` gardé dans le brouillon : les types sont des données de l'instance. Entre la lecture et
   l'acceptation, un type peut être renommé, ajouté ou retiré ; un id gardé viserait alors un type disparu. Un
   brouillon d'import déjà en attente avant ce chantier est rangé par ses types lui aussi, sans migration.
2. **La comparaison des noms** : le nom exact d'abord ; sinon le nom égal une fois mis en NFC, sans espaces autour
   et en minuscules. « personne » trouve « Personne » ; si « Personne » et « personne » coexistent, chacun trouve le
   sien, et un export réimporté tombe toujours juste. Les accents comptent. Seule la clé `type` est lue, en
   minuscules, comme l'écrit l'export. Une valeur vide, ou un en-tête absent d'un brouillon ancien, vaut une
   absence. Une liste (`Personne, Projet`) n'est pas un nom connu : avertissement, « Note ».
3. **Rien en dur** : aucun nom de type dans le code nouveau. Le repli reste celui d'aujourd'hui (le type « Note »,
   sinon le premier type, `drafts.ts:226`), déplacé dans `noteType` sans changer de règle.
4. **L'avertissement**, au registre neutre de `standards/ecriture.md` :
   `« Hugo Maranne » : type « Personnes » inconnu, fiche du type « Note ».` Le nom du type écrit est repris tel
   quel ; le type de repli est son nom réel dans l'instance.

## La réponse de CrOliX, le 29/11

**Une note sans `type:` est signalée.** Le plan proposait de ne rien dire ; CrOliX a demandé l'avertissement, puis
validé. Pour qu'un coffre de 500 notes simples ne donne pas 500 lignes, il tient en une seule ligne, à la lecture,
dès qu'une note au moins n'a pas de type (ou un `type:` vide) :

`3 notes sans type, fiches du type « Note » : « Atelier », « Jean Martin », « Idées ».`

Les dix premiers titres sont nommés, dans l'ordre du dossier ; au-delà, la ligne finit par « et N autres ». Au
singulier : `1 note sans type, fiche du type « Note » : « Atelier ».` Le critère 3 de l'issue change donc : les
fiches créées sont les mêmes qu'avant, la carte porte une ligne de plus.

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`, « Tests »). Un agent à la fois.

- [x] **1. Les tests.** Agent `lun:testeur`. Ne touche pas au code de production.
  - Fichiers : `server/src/brain/obsidian.test.ts` (il existe, à compléter) et `server/src/brain/inputs.test.ts`.
  - `noteType` : `type: Personne` rend l'id de Personne ; `type: "personne"` et `type:  Projet ` trouvent leur
    type ; « Personne » et « personne » coexistent : chacun trouve le sien ; sans `type:`, `type:` vide ou en-tête
    absent, le repli sans nom inconnu ; `type: Inconnu` et une liste `Personne, Projet` rendent le repli et le nom
    inconnu ; sans type « Note », le premier type.
  - Route et acceptation (`inputs.test.ts`) : une note `type: Personne` devient une fiche Personne ; une note
    `type: Personnes` devient une fiche Note, et la réponse de la route porte l'avertissement exact du choix 4 ; un
    type retiré entre la lecture et l'acceptation donne une fiche Note, sans erreur.
  - Critère 3 : sur le coffre d'exemple (`server/src/testing/vault/`, des notes sans en-tête et des en-têtes sans
    `type:`), la liste des avertissements est **égale** à celle d'aujourd'hui plus la ligne des notes sans type, et
    toutes les fiches sont « Note ». Le test existant (l. 181) ne compare qu'un nombre minimal : il devient une
    égalité.
  - La ligne des notes sans type : son texte exact au singulier et au pluriel ; onze notes sans type nomment dix
    titres « et 1 autre » ; un dossier où toutes les notes ont un type ne la porte pas.
  - Exemples inventés (« Atelier Brisemer », « Hugo Maranne »).
  - Preuve : les nouveaux tests en échec, sortie rendue.
- [x] **2. Le code.** Un agent ordinaire.
  - Fichiers : `server/src/brain/obsidian.ts` (`noteType`, exportée), `server/src/brain/routes.ts` (l. 236-254),
    `server/src/brain/drafts.ts` (`applyImport`, l. 219).
  - Comportement : choix 1 à 4, et la ligne des notes sans type (« La réponse de CrOliX »). `parseVault` reste pure
    et sans base : la route lui ajoute les avertissements de type. Le schéma du brouillon ne change pas.
  - Exclu : `cardOf`, le texte des notes (pas de faits), le type d'une fiche existante, les autres clés de
    l'en-tête, le contrat, l'écran « À valider ».
  - Preuve : `npm test`, lint, typage et format verts.
- [x] **3. L'aide et le README.** Le même agent, après la tâche 2.
  - `app/src/screens/Depots.svelte:138` : l'aide devient « Un dossier de notes Markdown. Un en-tête `type:` range
    la note dans ce type, sinon Note. » (à ajuster à la longueur de la zone). Si `Depots.test.ts` lit ce texte, le
    mettre à jour.
  - `README.md:27` : dire l'en-tête `type:`, le repli « Note » et l'avertissement, en une phrase.
  - Preuve : `npm test` vert.
- [x] **4. Les écrits de lun-docs.** Sur `docs/import-type`, après la tâche 2.
  - `docs/flux/07-bibliotheque.md`, S7.11 : l'étape 3 garde l'en-tête ; l'étape 5 dit le type lu par son nom, le
    repli et l'avertissement ; « Non vérifié » ne vise plus `obsidian.ts`, relu pour ce plan.
  - `docs/specs/2026-10-28-lun-avaritia-v1-design.md:48-50` : « chaque note devient une fiche du type dit par son
    en-tête, sinon Note ».
  - Preuve : `npm run check` vert.
- [x] **5. La relecture** du diff contre ce plan et les standards, agent `lun:reviewer`, puis une PR en brouillon
  dans lun-avaritia et une dans lun-docs (plan, flux, cahier).
- [ ] **6. La preuve à l'écran**, en local. **Non cochée** : le navigateur n'était pas joignable depuis la
  session ; l'essai a été joué par l'API du serveur de démonstration (voir « Ce que l'exécution a trouvé »). Le
  plan demandait : un dossier de trois notes inventées (un type connu, un type inconnu,
  sans en-tête) importé par l'écran des dépôts, la carte lue dans « À valider », acceptée, les trois fiches lues.
  Si l'écran ne peut pas être ouvert sur le poste de la session, la PR le dit.

## Ce qui casse si on se trompe

- **La transaction de l'acceptation** relit les types : `listTypes` est déjà appelé dans `applyImport`, rien de
  nouveau.
- **Un avertissement de lecture devenu faux** : un type inconnu à la lecture, créé avant l'acceptation, range la
  note dans ce type, mais l'avertissement de la lecture reste sur la carte faite. Rare, laissé tel quel.

## Hors périmètre

- Transformer le texte d'une note en faits datés ; la synthèse reste le corps de la note.
- Changer le type d'une fiche existante.
- Lire d'autres clés de l'en-tête (alias, étiquettes, dates).
- Créer un type absent de l'instance à partir de l'en-tête.
- Le contrat satellite et la carte du contrat.
- Les comptes par type, sur la carte ou à l'écran.
- Une version : elle ne se prépare que sur demande de CrOliX.

## Limites

- **Un type renommé ou retiré entre la lecture et l'acceptation** range la note en « Note » sans le dire : aucun
  avertissement n'est ajouté à l'acceptation. Il en va de même d'un brouillon d'import resté en attente depuis
  avant ce chantier, qui n'a pas eu d'avertissement de type à la lecture.
- **La carte du contrat d'un import en attente ne montre aucun avertissement**, ni ceux des liens ni ceux des
  types : `cardOf` lit ceux du brouillon fait. L'écart existait avant ce chantier ; l'écran « À valider », lui, les
  montre. Une issue `inbox` le garde.
- **Les accents comptent** : `type: Materiel` ne trouve pas un type « Matériel », et la carte le signale.
- Le comportement d'Obsidian lui-même (clé `type` ou `Type`, valeur en lien `[[Personne]]`) n'est pas relevé : un
  `type: "[[Personne]]"` est un type inconnu.
- Rien n'est rejoué sur l'instance.

## Ce que l'exécution a trouvé, le 29/11

- **Le changement** tient en 48 lignes ajoutées dans trois fichiers du serveur, plus l'aide et le README. 685 tests,
  lint, typage et format verts.
- **La relecture** (`lun:reviewer`) n'a rien trouvé de bloquant. Deux défauts corrigés : une instance sans aucun
  type écrivait « undefined » dans les avertissements et laissait un brouillon impossible à accepter (l'import y est
  maintenant refusé, `400`) ; aucun test ne prouvait que l'avertissement nomme le type de repli réel (un test sur
  un type « Note » renommé le prouve). Le type inconnu est cité sans ses espaces autour.
- **L'essai** sur le serveur de démonstration, trois notes inventées envoyées à l'import : la réponse porte
  l'avertissement du type inconnu et la ligne de la note sans type ; après acceptation, la note `type: personne`
  est une fiche Personne, la note `type: Organisations` une fiche Note. Le type de la troisième fiche n'a pas été
  relu dans cet essai ; son test le couvre. **L'écran n'a pas été vu.**
- **Limites ajoutées** : une liste d'un seul élément (`type:` puis `- Personne`) est lue comme ce nom et range la
  fiche ; l'aide de l'écran et le README disent « sinon Note », ce qui devient faux si ce type est renommé.

## La contestation, le 29/11

Par `lun:plan-challenger`. Sept objections ; le plan en sort plus petit.

1. Le plan tranchait à la place de CrOliX le cas de la note sans `type:`, en réécrivant le critère de l'issue.
   **Retenue** : la question lui a été posée, et sa réponse est écrite plus haut.
2. La ligne des comptes par type sur la carte du contrat : aucun critère ne la demande, l'écran ne la lit pas, et
   recalculée à chaque lecture elle devenait fausse sur une carte faite après un renommage. **Retenue** : retirée.
3. Ignorer les accents et les espaces doublés servait un type que la migration retire ; le plus petit `id` rangeait
   mal une note quand deux types ne diffèrent que par la casse. **Retenue** : le nom exact d'abord, puis la casse
   et les espaces autour, en NFC.
4. Les avertissements d'une carte en attente lus par `cardOf` : un écart réel, mais qui change ce que le core lit
   et qu'aucun critère ne demande. **Retenue autrement** : sorti du chantier, gardé en « Limites » et en `inbox`.
5. La déduplication des avertissements à l'acceptation comparait des phrases, que le renommage du type de repli
   faisait différer. **Retenue par la version la plus petite** : aucun avertissement à l'acceptation, la limite
   est écrite.
6. Le critère 3 n'avait pas de preuve : le test existant compare un nombre minimal d'avertissements ;
   `obsidian.test.ts` existe déjà ; un brouillon ancien peut ne pas porter d'en-tête. **Retenue** : une égalité
   sur le coffre d'exemple, le fichier complété, l'en-tête absent traité comme une absence, et une preuve à
   l'écran en tâche 6.
7. Le « But » se lisait comme une décision nouvelle sur le type d'une fiche. **Retenue** : reformulé.
