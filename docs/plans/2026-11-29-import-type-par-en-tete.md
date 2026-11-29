# Lun'Avaritia : l'import range chaque note dans le type dit par son en-tête. Plan

> **Pour l'exécution :** superpowers:executing-plans, tâche par tâche. Cases à cocher (`- [ ]`) pour le suivi.
>
> **Issue :** Lun-Ecosystem/lun-avaritia#64 (`niveau:standard`).
>
> **État :** rédigé le 29/11, à contester puis à valider par CrOliX.
>
> **Source :** l'issue #64 et le besoin redit par CrOliX le 29/11 : créer la base de départ de la bibliothèque en
> important un dossier Markdown qu'il écrit en partie lui-même, sans tout écrire, puis laisser le modèle la
> compléter au fil des notes et des nuits. Le besoin et le périmètre sont validés ; ils ne se rouvrent pas ici.
>
> Code relu sur `main` de lun-avaritia, `7192534` (0.4.0). Le graphe d'abord, puis chaque point dans le code. Les
> lignes citées sont à ce commit.

**But :** une note dont l'en-tête dit `type: Personne` devient, à l'import, une fiche du type Personne. Le type
d'une fiche ne se change plus après sa création : c'est à l'import qu'il se choisit. Le texte de la note reste la
synthèse de la fiche, sans transformation en faits datés.

## Critères de fin

Ceux de #64.

- [ ] Une note avec `type: Personne` devient une fiche de type Personne.
- [ ] Une note sans `type:`, ou d'un type inconnu, devient une fiche « Note ». Pour un type inconnu, la carte
      d'import porte un avertissement qui nomme la note et le type inconnu (voir « À trancher », point 1).
- [ ] Un import sans en-tête se comporte comme avant.
- [ ] Un test par comportement changé ; l'aide de l'écran d'import et le README disent l'en-tête.
- [ ] Prouvé en local : `npm test` et les barrières vertes, sortie dans la PR.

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
action du catalogue ne l'appelle (`parseVault` et `kind: 'import'` ne sortent pas de `brain/`). La carte garde sa
forme `Card` ; seules ses lignes changent.

## Les choix

1. **Le type se résout par son nom, à l'acceptation, et s'annonce à la lecture.** Le brouillon ne change pas de
   forme : il garde déjà l'en-tête. Une seule fonction pure, `noteType(types, note)`, dans `obsidian.ts`, rend
   l'id du type et, le cas échéant, le nom inconnu. Elle sert à trois endroits :
   - la route, juste après `parseVault`, sur `listTypes` : un avertissement par type inconnu, dans
     `payload.warnings`, donc visible dans « À valider » avant d'accepter ;
   - `applyImport`, sur `listTypes` relu dans la transaction : c'est elle qui range la fiche ;
   - `cardOf`, pour la ligne des comptes (choix 4).

   Pourquoi pas un `typeId` gardé dans le brouillon : les types sont des données de l'instance. Entre la lecture et
   l'acceptation, un type peut être renommé, ajouté ou retiré ; un id gardé visait alors un type disparu. Par le
   nom, l'acceptation suit l'état du moment. Un brouillon d'import déjà en attente avant ce chantier en profite
   aussi, sans migration.
2. **La comparaison des noms** ignore la casse, les accents, les espaces autour et les espaces doublés :
   `s.normalize('NFD').replace(/\p{M}/gu, '').trim().replace(/\s+/g, ' ').toLocaleLowerCase('fr')`. « echange »
   trouve « Échange », « personne » trouve « Personne ». Une note écrite à la main tape souvent les capitales sans
   accent, et un fichier venu d'un Mac peut être en NFD. Deux types qui ne diffèrent que par la casse ou un accent :
   le premier par `id` gagne. Seule la clé `type` est lue, en minuscules, comme l'écrit l'export. Une valeur vide
   vaut une absence. Une liste (`Personne, Projet`) n'est pas un nom connu : avertissement, « Note ».
3. **Rien en dur** : aucun nom de type dans le code nouveau. Le repli reste celui d'aujourd'hui (le type « Note »,
   sinon le premier type, `drafts.ts:226`), déplacé dans `noteType` sans changer de règle.
4. **L'avertissement**, au registre neutre de `standards/ecriture.md`, sans temps qui vieillisse entre l'attente et
   la carte faite : `« Hugo Maranne » : type « Personnes » inconnu, fiche du type « Note ».` Le nom du type écrit
   est repris tel quel ; le type de repli est son nom réel dans l'instance. Une note sans `type:` ne donne pas
   d'avertissement : un import sans en-tête se comporte comme avant (critère 3).
5. **Les comptes par type, sur la carte du contrat** : une ligne `Types : Personne 2, Note 4`, avant les titres,
   par ordre des types, calculée à chaque lecture par `noteType`. Elle dit donc toujours ce que l'acceptation
   fera. Dans « À valider », l'écran ne lit pas `card.lines` : la ligne n'y paraît pas (voir « À trancher »,
   point 2).
6. **Les avertissements d'une carte d'import en attente** vont aussi sur la carte du contrat : `cardOf` lit
   `p.warnings` tant que le brouillon attend, `d.warnings` ensuite. Une ligne. Sans elle, le core ne verrait pas
   l'avertissement du critère 2.
7. **Pas de doublon d'avertissement à l'acceptation** : `applyImport` n'ajoute un avertissement de type que s'il
   n'est pas déjà dans `p.warnings`. Un type retiré entre la lecture et l'acceptation donne ainsi un avertissement
   neuf, et un type déjà signalé n'en donne pas un second.

## À trancher par CrOliX

1. **Une note sans `type:` ne donne pas d'avertissement.** L'issue dit « sans type, ou avec un type inconnu, la
   fiche reste Note et la carte d'import le dit », et aussi « un import sans en-tête se comporte comme avant ». Un
   avertissement par note sans type ferait d'un coffre de 500 notes simples 500 avertissements. Avis :
   l'avertissement pour un type inconnu seulement ; les notes sans type se lisent dans le compte « Note » de la
   ligne des types (choix 5). L'autre voie : un seul avertissement groupé, « N notes sans type, fiches du type
   Note ».
2. **Les comptes par type dans « À valider ».** Avis : pas dans ce chantier ; la carte du contrat les porte, et
   l'écran montre déjà les avertissements. L'autre voie : la route rend aussi les comptes, et « Dépôts » les écrit
   après « 1 brouillon d'import, N notes ». Quelques lignes de plus, un test d'écran.
3. **Les accents ignorés** (choix 2). Avis : oui, pour une saisie à la main. L'autre voie : la casse seule, plus
   stricte, au prix d'une note « Echange » rangée dans « Note ».

## Tâches

Les tests d'abord, vus en échec, puis le code (`standards/qualite.md`, « Tests »). La tâche 1 précède la 2. La
tâche 4 (lun-docs) part en parallèle des tâches 1 à 3.

- [ ] **1. Les tests.** Agent `lun:testeur`. Ne touche pas au code de production.
  - Fichiers : `server/src/brain/obsidian.test.ts`, `server/src/brain/inputs.test.ts`, et le test de `cardOf`
    (`drafts.test.ts`, qui teste déjà `cardOf`).
  - `noteType` : `type: Personne` rend l'id de Personne ; `type: "personne"`, `type: echange` et `type:  Projet `
    trouvent leur type ; sans `type:` ou `type:` vide, le repli sans nom inconnu ; `type: Inconnu` et une liste
    `Personne, Projet` rendent le repli et le nom inconnu ; sans type « Note », le premier type ; deux types qui
    ne diffèrent que par la casse, le premier par `id`.
  - Route et acceptation (`inputs.test.ts`, sur le coffre d'exemple du test l. 181) : une note `type: Personne`
    devient une fiche Personne ; une note `type: Personnes` devient une fiche Note, et la réponse de la route
    porte l'avertissement exact du choix 4 ; le test existant (« accepting creates one Note per note ») passe tel
    quel ; un type retiré entre la lecture et l'acceptation donne une fiche Note et un avertissement sur le
    brouillon fait ; un type déjà signalé n'est pas signalé deux fois.
  - Carte : la ligne `Types : …` d'une carte en attente ; les avertissements de lecture sur une carte en attente.
  - Exemples inventés (« Atelier Brisemer », « Hugo Maranne »).
  - Preuve : les nouveaux tests en échec, sortie rendue.
- [ ] **2. Le code.** Un agent développeur généraliste.
  - Fichiers : `server/src/brain/obsidian.ts` (`noteType`, exportée), `server/src/brain/routes.ts` (l. 236-254),
    `server/src/brain/drafts.ts` (`applyImport` l. 219, `cardOf` l. 445-450).
  - Comportement : choix 1 à 7. `parseVault` reste pure et sans base : la route lui ajoute les avertissements de
    type. Le schéma du brouillon ne change pas.
  - Exclu : le texte des notes (pas de faits), le type d'une fiche existante, les autres clés de l'en-tête, le
    contrat, l'écran « À valider ».
  - Preuve : `npm test`, lint, typage et format verts.
- [ ] **3. L'aide et le README.** Le même agent, après la tâche 2.
  - `app/src/screens/Depots.svelte:138` : l'aide devient « Un dossier de notes Markdown. Un en-tête `type:` range
    la note dans ce type, sinon Note. » (à ajuster à la longueur de la zone). Si `Depots.test.ts` lit ce texte, le
    mettre à jour.
  - `README.md:27` : dire l'en-tête `type:`, le repli « Note » et l'avertissement, en une phrase.
  - Preuve : `npm test` vert.
- [ ] **4. Les écrits de lun-docs.** Sur `docs/import-type`. Peut partir en parallèle.
  - `docs/flux/07-bibliotheque.md`, S7.11 : l'étape 3 garde l'en-tête ; l'étape 5 dit le type lu par son nom, le
    repli et l'avertissement ; « Ce que CrOliX voit » ajoute la ligne des types sur la carte du core ; « Non
    vérifié » ne vise plus `obsidian.ts`, relu pour ce plan.
  - `docs/specs/2026-10-28-lun-avaritia-v1-design.md:48-50` : « chaque note devient une fiche du type dit par son
    en-tête, sinon Note ».
  - Preuve : `npm run check` vert.
- [ ] **5. La relecture** du diff contre ce plan et les standards, agent `lun:reviewer`, puis une PR en brouillon
  dans lun-avaritia et une dans lun-docs (plan, flux, cahier).

## Ce qui casse si on se trompe

- **La transaction de l'acceptation** relit les types : `listTypes` est déjà appelé dans `applyImport`, rien de
  nouveau. Un type renommé entre la lecture et l'acceptation range la note par son nouveau nom, donc en « Note »
  si l'en-tête porte l'ancien ; l'avertissement le dit.
- **Un avertissement de lecture devenu faux** : un type inconnu à la lecture, créé avant l'acceptation, range la
  note dans ce type, mais l'avertissement de la lecture reste sur la carte faite. Rare, laissé tel quel.
- **La carte en attente montre désormais les avertissements de lecture au core**, ceux des liens compris. Un coffre
  qui en a beaucoup allonge la carte : la limite à dix titres ne vaut pas pour eux, comme pour la carte faite
  aujourd'hui.

## Hors périmètre

- Transformer le texte d'une note en faits datés ; la synthèse reste le corps de la note.
- Changer le type d'une fiche existante.
- Lire d'autres clés de l'en-tête (alias, étiquettes, dates).
- Créer un type absent de l'instance à partir de l'en-tête.
- Le contrat satellite.
- Les comptes par type dans « À valider » ou « Dépôts », sauf si le point 2 de « À trancher » le décide.
- Une version : elle ne se prépare que sur demande de CrOliX.

## Limites

- Rien n'est rejoué sur l'instance ni dans l'écran : la preuve est celle des tests.
- Le comportement d'Obsidian lui-même (clé `type` ou `Type`, valeur en lien `[[Personne]]`) n'est pas relevé : un
  `type: "[[Personne]]"` est un type inconnu.
