# Le chantier « la mémoire de Natsume se voit ». Plan

> **Livré par :** lun-anima#307 (le code) et Lun-Ecosystem/lun-docs#330 (ce plan, la ligne du dictionnaire).
>
> **Issues :** lun-anima#279 (privée : voir la mémoire de la relation au panneau, en lecture seule). Chapeau :
> Lun-Ecosystem/lun-docs#325. Aucune ligne de ce plan ne dit quoi que ce soit de l'intérieur du core : le détail
> (fichiers, tables, adresses, commandes) est en commentaire de l'issue privée.
>
> **Source :** la décision de CrOliX du 11/12 (la mémoire de la relation se voit au panneau, en lecture seule),
> reprise le 18/12 dans le [point d'étape](2026-12-18-point-d-etape-recadrage.md) (sections 2, 6 et 7), et celle du
> 30/11 : le panneau du core est le miroir de Natsume, il montre tout ce qu'elle voit et sait.
>
> **Cadre :** la [vision](../../vision.md) promet « une personnalité qui évolue avec ses souvenirs ». Aujourd'hui cinq
> mémoires tournent et **aucune ne se voit**. Ce chantier montre ce qui existe, sans rien changer à ce qui s'écrit.
> Il se joue **hors de chez CrOliX** : panneau lancé en local, navigateur, données inventées. Aucune version, aucun
> déploiement, aucune lecture de l'instance.
>
> **Niveau :** `niveau:standard` : la mémoire se lit, elle ne change pas ; le risque (un texte privé qui sort) est
> couvert par des tests nommés (critères 4 et 5). **PR :** une en brouillon par dépôt : lun-anima (privé) et lun-docs
> (ce plan). **État :** contesté le 18/12 (section « Contestation »), **validé par CrOliX le 18/12** (« je valide ») :
> les quatre décisions de la section « Décisions » sont prises telles que recommandées.

| Dépôt | Branche | Issues | Niveau |
|---|---|---|---|
| lun-anima (privé) | `feat/memoire-visible` | #279 | `niveau:standard` |
| lun-docs (public) | `docs/memoire-visible` | ce plan, chapeau #325 | `niveau:trivial` |

**But.** Une page, lisible au bureau et au téléphone, où CrOliX lit ce que Natsume garde de la relation : le
tempérament en service et ses souvenirs. Rien ne s'y change.

## Critères de fin

À jouer en local, sur des données inventées.

1. **La page existe et se trouve.** Sur la fiche de Natsume, la ligne « Mémoire de la relation », aujourd'hui grisée
   sous « bientôt », devient un lien. Il mène à la page, qui a son adresse et son retour à la fiche ; une adresse
   inconnue sous la fiche rend la fiche.
2. **Le tempérament se lit.** Le texte en service, en entier, tel qu'il est gardé, avec sa date, ou « version de
   départ » tant qu'il n'a pas évolué.
3. **Les souvenirs se lisent.** Du plus récent au plus ancien, par journée, avec pour chacun : le texte, la réaction
   si elle existe, la provenance (dit, déduit), les mots cités et qui les a dits, l'origine (conversation ou nom
   d'un poste) et l'heure. Trente par page, « Plus anciens » pour la suite, sans rien perdre ni répéter.
4. **Lecture seule, prouvée.** Aucun bouton ni champ de la page n'écrit quoi que ce soit ; côté service, chaque
   verbe d'écriture sur ces lectures est refusé, par test.
5. **Rien ne sort de la page.** Une valeur secrète inventée, gardée en clair, ressort masquée. Les deux lectures
   interdisent leur mise en cache. Un texte de souvenir ou de tempérament n'entre ni au Journal, ni dans un
   événement, ni dans un journal technique, ni dans une adresse : un test regarde ce que la lecture laisse, rien.
6. **Les états sont écrits.** Chargement, vide, erreur, pour chaque section seule : l'une en échec n'efface pas
   l'autre.
7. **Le téléphone à 390 px.** Une colonne, aucun défilement horizontal, le tempérament replié avec « Tout lire »,
   zones de geste assez grandes. Vu dans Chrome sans interface.
8. **La DA tient.** Composants du kit commun seulement, accent d'Anima en accent seul, mots du dictionnaire, aucune
   phrase du code à la première ou à la deuxième personne ([`ecriture.md`](../../standards/ecriture.md)).
9. **Tests d'abord, vus rouges ; barrières vertes.** Aucun appel payant.

## Ce que le code fait aujourd'hui

Relu sur `main` du core le 18/12. **Fait**, sauf mention. L'instance n'a pas été lue.

| Mémoire | Ce qu'elle tient | Écrite | Écrite pour |
|---|---|---|---|
| Les souvenirs | un fait de la relation, sa réaction, sa provenance, parfois les mots exacts et leur auteur | chaque nuit | l'œil, et le modèle |
| Le tempérament | sa façon d'être, qui évolue seule ; versions gardées | pesé chaque semaine ; une version exige trois souvenirs cités, étalés sur 14 jours | **le modèle** (« Tu parles sec… ») |
| Le portrait de CrOliX | ce qu'elle a compris de lui | chaque semaine | l'œil, et le modèle |
| Le contexte du jour | ses notes pour la journée | chaque matin | le modèle d'abord |
| Le récit de la nuit | la journée racontée | chaque nuit | l'œil, et le modèle |

- **Aucune ne se voit.** Le Journal compte les souvenirs (« 2 souvenirs ») sans les montrer.
- **La fiche de Natsume l'annonce déjà** : « Mémoire de la relation : ce que Natsume retient de la relation,
  consultable, jamais corrigé », grisée sous « bientôt ». Elle n'a pas de sous-page aujourd'hui : une adresse sous
  la fiche rend la fiche.
- **Le tempérament** n'a aucune ligne tant qu'il n'a pas évolué : la version de départ vit dans le code, avec cinq
  échanges d'exemple fictifs. Il se liste et se restaure en ligne de commande seulement.
- **Les souvenirs ne s'effacent ni ne se corrigent.** Leur nombre n'a pas de limite, et la lecture existante les
  rend tous d'un coup : une lecture par pages est à écrire.
- **Les secrets** : une liste fermée, masquée à l'écriture. Rien n'est masqué à la lecture, faute de lecture.
- **Le cache** : les lectures du panneau n'interdisent pas leur mise en cache aujourd'hui ; le travailleur de
  service du panneau ne sert qu'aux notifications et ne garde aucune réponse.
- **Le kit** a déjà les composants qu'il faut (attente, vide, bandeau, pastille, bouton).

## L'écran

Le schéma fixe **le contenu et l'ordre**. Le rendu (densité, espacements, pastilles) se valide sur captures, au
bureau et à 390 px, dans la PR privée du core, avant sa fusion.

```
 < Retour à la fiche de Natsume
 Mémoire de la relation                                              [ lecture seule ]
 Ce que Natsume garde de la relation avec CrOliX. Rien ne s'y corrige.
 ─────────────────────────────────────────────────────────────────────────────────────
 Tempérament                                                    en service depuis le 12/12
   Écrit pour Natsume, lu avant chaque réponse.
   ┃ (le texte entier, en citation)
 ─────────────────────────────────────────────────────────────────────────────────────
 Souvenirs                                                                  34 au total
   Jeudi 17 décembre
     Il préfère les mails courts le matin.                                    [ déduit ]
        Réaction : à garder en tête, sans en faire une règle.
        Conversation · 08:12
     Il termine le devis vendredi.                                               [ dit ]
        « je termine le devis vendredi » · dit par CrOliX
        Conversation · 18:40
   Mercredi 16 décembre
     …
   [ Plus anciens ]
```

- **Ordre :** le tempérament d'abord (court, il change peu), les souvenirs ensuite (long).
- **Les souvenirs** sont rangés par journée de Natsume, celle que la nuit a close, la plus récente en haut ; chaque
  ligne porte l'heure de sa source. La pastille « déduit » est plus discrète que « dit », jamais rouge, et tient
  le contraste AA.
- **Rien d'actif** autre que : le retour, « Tout lire », « Plus anciens », « Réessayer ».

| Section | Chargement | Vide | Erreur |
|---|---|---|---|
| Tempérament | lignes grises | jamais vide : « Version de départ, aucune évolution depuis. », avec son texte | bandeau « Le tempérament ne s'est pas chargé. », « Réessayer » ; les souvenirs restent |
| Souvenirs | lignes grises ; « Plus anciens » se grise pendant sa lecture | « Aucun souvenir gardé. La nuit en écrit à partir de la journée. » | bandeau « Les souvenirs ne se sont pas chargés. », « Réessayer » ; une page suivante en échec garde les lignes lues |

**À 390 px :** une colonne ; « lecture seule » passe sous le titre ; le tempérament s'ouvre replié sur ses premières
lignes, avec « Tout lire » ; la pastille de provenance passe au-dessus du texte ; « Plus anciens » prend la largeur.
Rien ne dépend du survol.

## Ce qui est tranché ici

1. **La plus petite marche qui montre du vrai : deux sections, deux lectures.** Le tempérament en service et les
   souvenirs par pages. Sortent de cette marche : les versions d'avant du tempérament, les souvenirs qui appuient
   une version et le saut vers eux, un état chiffré sur la ligne de la fiche, les filtres, la recherche.
2. **Lecture seule jusqu'au bout.** Pas de bouton « restaurer » : la restauration reste en ligne de commande. Un
   geste d'écran changerait la décision du 11/12 ; il se déciderait à part.
3. **Le service relit, il ne recompose pas.** Aucun résumé, aucun appel au modèle : les textes gardés se rendent
   tels quels, masqués une fois de plus, sans mise en cache.
4. **Pas de migration, aucun contrat de satellite touché.**
5. **Le nom :** « Mémoire de la relation », celui que la fiche et les décisions du 29/10 et du 11/12 emploient déjà ;
   « Tempérament » et « Souvenirs » pour les sections, mots du dictionnaire. Une ligne au dictionnaire fixe le nom
   de l'ensemble.
6. **La preuve ne touche jamais du réel.** La base de la preuve est créée pour elle et n'a jamais tenu une ligne
   réelle ; les captures vont dans la PR privée du core, aucune dans ce dépôt.
7. **Les marches d'après,** dans l'ordre : les versions du tempérament et ce qui les appuie, avec le portrait (même
   forme) ; puis le contexte du jour et le récit de la nuit ; puis les filtres.

## Décisions qui reviennent à CrOliX

### D1. Où vit l'écran

- **Options :** une sous-page de la fiche de Natsume ; un thème de l'Atelier ; une entrée du Journal.
- **Sources et contexte :** la fiche l'annonce déjà ; l'Atelier est le lieu des droits et des réglages
  ([dictionnaire](../../standards/dictionnaire.md)), et rien ici ne se règle ; le Journal est ce que le core a fait.
- **Recommandation : la sous-page de la fiche.**

### D2. Le tempérament, tel qu'il est écrit

- **Le fait :** il est écrit pour le modèle, à la deuxième personne (« Tu parles sec… »). Tant qu'il n'a pas évolué,
  c'est la version de départ, avec ses cinq échanges d'exemple fictifs.
- **Options :** le montrer tel quel ; le reformuler pour l'œil ; ne montrer que sa date.
- **Contexte :** le reformuler ferait afficher un texte qui n'est pas celui en service : le panneau ne serait plus
  un miroir.
- **Recommandation : tel quel, en citation,** sous une phrase qui dit ce que c'est (« Écrit pour Natsume, lu avant
  chaque réponse »), exemples compris.

### D3. Un souvenir faux

- **Le fait :** une déduction peut être fausse, et rien ne la corrige : c'est la décision du 11/12. L'écran la rend
  visible à son pire moment : lire un souvenir faux sans aucun geste. Le lui dire en conversation n'efface rien ; la
  nuit peut en garder un nouveau, sans que rien le garantisse.
- **Options :** l'écran dit seulement « lecture seule » ; il ajoute « pour la contredire, le lui dire ».
- **Recommandation : « lecture seule », sans promesse.** Une phrase de recours promettrait ce que le code ne tient
  pas. La provenance (« déduit ») et les mots cités disent ce qui est supposé. Si l'usage montre que c'est
  insupportable, c'est la décision du 11/12 qui se rouvre, pas un bouton qui s'ajoute.

### D4. Ces textes au téléphone

- **Le fait :** un souvenir peut porter de la vie privée (santé, proches, opinions), que le masquage des secrets ne
  couvre pas. La page est derrière la clé de l'appareil, comme tout le panneau, qui montre déjà les premières
  lignes de ses mails dans les cartes.
- **Options :** les textes visibles dès l'ouverture ; masqués jusqu'à un geste « afficher ».
- **Recommandation : visibles,** au même niveau que les cartes, et jamais mis en cache. Un geste de plus à chaque
  lecture protège peu : le téléphone a son verrou.

## Les tâches

Tests d'abord (`lun:testeur`), vus rouges ; puis le code ; relecture (`lun:reviewer`) après chaque tâche. Agents sous
Sonnet. Les fichiers et les adresses sont dans le commentaire privé de lun-anima#279.

- [x] **A1. Les tests des lectures du service.** (*parallèle avec A2 et B1*) Les souvenirs par pages de trente, du
  plus récent au plus ancien : chaque page dit s'il en reste et le total ; après la dernière, une liste vide ; une
  borne illisible est refusée en clair ; la borne est un numéro, jamais un texte. Le tempérament en service : sans
  aucune ligne (version de départ), avec une version, avec une version restaurée, avec la version de départ
  restaurée. Gardes : l'origine ne rend que son premier mot ; une valeur secrète inventée, gardée en clair dans un
  souvenir, une citation et un tempérament, ressort masquée ; chaque verbe d'écriture est refusé ; une lecture sans
  clé d'appareil est refusée ; la réponse interdit sa mise en cache ; une lecture n'écrit rien au Journal, aucun
  événement, et rien de son texte dans le journal technique.
- [x] **A2. Les tests de la page.** (*parallèle avec A1 et B1*) La ligne de la fiche devient un lien et sort de
  « bientôt » ; la page rend le tempérament puis les souvenirs ; chaque section prend ses trois états seule ; « Plus
  anciens » ajoute sans perdre ni répéter et s'éteint à la dernière page ; le faux core échoue le test si la page lui
  écrit ; aucune phrase du code ne dit je ni tu ; l'adresse de la page, et une adresse inconnue sous la fiche.
- [x] **B1. Les données de la preuve.** (*parallèle*) Une quarantaine de souvenirs inventés sur deux mois (dits avec
  citation, déduits, une réaction longue, un texte long, une journée sans souvenir), et un tempérament évolué, dans
  une base créée pour la preuve.
- [x] **B2. Les deux lectures du service.** (*après A1*) Dans le groupe protégé par la clé d'appareil ; rien d'écrit.
- [x] **B3. La page et la ligne de la fiche.** (*après A2*) Avec les composants du kit, sans le modifier.
- [ ] **C1. Le navigateur, au bureau puis à 390 px.** (*après B*) Panneau du worktree construit, puis regardé ; pour
  les critères 2, 3, 6, 7 et 8 : ce qui a été regardé et vu, une capture par largeur dans la PR privée.
  **Reste ouvert le 18/12 :** au bureau, la page a été regardée sur le vrai service, avec une base de preuve
  inventée ; à 390 px elle ne l'a été que sur un faux serveur, et les captures ne sont pas jointes à la PR privée.
  À regarder sur le téléphone à la prochaine version.
- [x] **C2. Les barrières.** Tests du service et du panneau, types, construction, `npm run check` de lun-docs.
- [ ] **D1. lun-docs.** Ce plan coché (fait) ; la ligne du dictionnaire (faite) ; une ligne dans « la suite » à la
  fusion.

## Contestation

Le plan a été attaqué le 18/12 ; ses constats sur le code ont été relus. Intégré : la marche réduite à deux lectures
(les versions, les souvenirs cités et le saut sortent) ; D3 et D4, qui manquaient ; l'interdiction de cache et le
journal technique au critère 5 ; la règle de la preuve ; les quatre cas du tempérament en service ; le rangement par
journée ; la sous-page qui n'existe pas dans la navigation. Réfuté : une maquette statique avant le code ; l'écran
tient en deux sections de composants existants, et il se valide sur captures avant la fusion.

## Hors du chantier

- Toute écriture, correction, suppression ou validation d'un souvenir ; la restauration depuis l'écran.
- Le portrait, le contexte du jour, le récit de la nuit, les versions du tempérament, les filtres, la recherche.
- Ce qui s'écrit dans ces mémoires, par qui et quand ; la façon dont elles nourrissent le modèle.
- La version, le déploiement, la lecture de l'instance.

## Limites

- **Ce que la preuve locale ne dira pas :** si la page se lit bien sur de **vrais** souvenirs (leur nombre, leur
  longueur, leur écriture), ni sur un tempérament long à 390 px. Les souvenirs réels peuvent être mal écrits
  (troisième personne, dates relatives : lun-anima#304) : la page le montrera avant que ce soit corrigé. La première
  vraie lecture se fait chez CrOliX, avec la version du lot qui la portera.
- **Le masquage couvre une liste fermée** de secrets : une adresse, une santé, une opinion s'affichent telles quelles.
- **Non vérifié :** le contenu et la taille de l'instance ; l'accès à la fiche depuis chaque écran du téléphone ; la
  provenance « validé », dont l'écriture n'a pas été trouvée dans le code.
