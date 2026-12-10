# Edito Thumbnail — App Contentful

App [App Framework](https://www.contentful.com/developers/docs/extensibility/app-framework/) qui fait **remonter au premier niveau** l'image enfouie à quelques niveaux de référence dans une entrée (ex. un **block édito → composant imbriqué → Image with Focal Point → asset**) pour l'afficher comme **thumbnail** sur l'entrée parente — afin que les **cartes de référence natives** et la **liste des entrées** de Contentful la montrent, sans que l'éditeur ait à cliquer dans toute la structure.

- **Emplacements** : `Entry sidebar` (résolution + sync + aperçu) + `App configuration`.
- **Espace cible (démo)** : `ovwrfri4z4es` (environnement `main`).
- **Stack** : Vite + React + TypeScript, `@contentful/app-sdk`, `@contentful/react-apps-toolkit`, Forma 36.

## Le problème

Un « block édito » n'est identifié dans les listes et les cartes de référence que par son **nom interne**. L'image distinctive, elle, vit **plusieurs niveaux plus bas** dans des entrées imbriquées. Contentful n'affiche une vignette sur une carte **que si l'entrée possède un champ média de premier niveau** — il ne suit pas les références. Résultat : les éditeurs doivent ouvrir chaque block puis descendre dans les composants imbriqués pour voir de quelle image il s'agit.

## La solution

L'app résout **la première image atteignable** par un parcours en largeur des références sortantes (profondeur max configurable, 3 par défaut), puis écrit cet asset dans un champ **`thumbnail` (Media, un asset)** de premier niveau. Les cartes et listes natives l'affichent alors automatiquement.

- **Générique** : la résolution ne dépend d'aucun chemin codé en dur, donc la **même app** fonctionne pour toutes les maisons Kering (YSL compris) sans configuration par modèle.
- **Auto-sync** : re-résout à chaque sauvegarde (`onSysChanged`) — changer l'image imbriquée met la vignette à jour sans action de l'éditeur.
- **Sûre** : n'écrit **que** le champ `thumbnail`, ne modifie jamais la structure imbriquée, ne publie et ne supprime rien.

## Configuration (écran App configuration)

| Paramètre | Défaut | Rôle |
|---|---|---|
| `thumbnailFieldId` | `thumbnail` | Champ Media de premier niveau où l'image est écrite. |
| `maxDepth` | `3` | Nombre de sauts de référence suivis (1–8). La plus proche gagne. |
| `autoSync` | `true` | Re-résout/écrit à chaque sauvegarde. Sinon, bouton manuel dans la sidebar. |
| `allowedEnvironments` | *(vide)* | Liste blanche d'environnements. Vide = tous. |

## Prérequis

- **Node.js ≥ 18**
- Un **CMA token** Contentful (CFPAT-…) avec accès à l'organisation et à l'espace cible
- L'**org id** et le **space id** cibles

## Installation — deux options

### Option A — Upload du bundle ZIP (hébergé par Contentful, sans outils)

Pour installer sans ligne de commande, via l'interface Contentful :

1. **Org settings → Apps → Create app** (ou ouvrir l'App Definition existante).
2. **Frontend → Hosted by Contentful → Upload** : déposer `edito-thumbnail-bundle.zip`.
3. **Locations** : cocher **App configuration** et **Entry sidebar**.
4. **Install to space**, renseigner la config (voir tableau ci-dessus).
5. Sur chaque content type : ajouter un champ **`thumbnail` (Media, un asset)** et, dans l'onglet **Sidebar**, ajouter le widget « Edito Thumbnail ».

> Le ZIP `edito-thumbnail-bundle.zip` contient le contenu de `build/` (généré par `npm run build`). Pour le régénérer : `npm run build` puis zipper le dossier `build/`.

### Option B — Source + script (recommandé, tout automatisé)

Décompresser `edito-thumbnail-src.zip` (ou cloner le repo GitHub), puis :

```bash
npm install
cp .env.example .env   # puis renseigner le token / les ids
CONTENTFUL_ACCESS_TOKEN=<CMA token> \
CONTENTFUL_ORG_ID=<org id> \
CONTENTFUL_SPACE_ID=ovwrfri4z4es \
CONTENTFUL_ENV_ID=main \
CONTENTFUL_TARGET_CT=campaignModule \
npm run setup
```

Le script : crée/réutilise l'App Definition dans l'org → build → upload + active le bundle → installe sur l'espace → pour chaque content type cible : ajoute le champ `thumbnail` (si absent) + ajoute le widget sidebar. **Idempotent** (sûr à relancer).

> Réutiliser l'`App definition id` affiché en fin de setup pour installer l'app sur d'autres espaces/maisons sans la recréer.

## Mise en place manuelle — 2 étapes par content type

Si tu n'utilises pas le script (Option A), pour chaque content type :

1. Ajouter un champ **`thumbnail` (Media, un asset)** de premier niveau, restreint aux images (le script `add-thumbnail-field` le fait automatiquement).
2. Dans l'onglet **Sidebar** du content type, ajouter le widget « Edito Thumbnail ».
3. Passer le champ de **liste de blocks** du parent en **vue cartes** (`entryCardsEditor`) pour que les vignettes s'affichent.

## Fixture de démo (déjà créée dans `ovwrfri4z4es`)

Un exemple fidèle aux écrans du client est en place, reproduisant l'image enfouie à 2 composants de profondeur :

```
📝 Block Édito (Demo)  demoEditoBlock   (thumbnail = vide, rempli par l'app)
   └─ section ─▶ 🧩 Edito Section (Demo)  demoEditoSection
        └─ component ─▶ 🧱 Edito Component (Demo)  demoEditoComponent
              └─ media ─▶ 📷 Image with Focal Point  imageWithFocalPoint
                    └─ image ─▶ Asset (le visuel distinctif)
```

- **5 blocks** : `YSL Libre — Block 01…05` (Hero, Editorial, Lookbook, Product grid, Newsletter), chacun avec une image différente.
- **1 page parente** : `📄 Edito Page (Demo)` → `YSL — Libre Eau de Parfum (Edito Demo)` qui liste les 5 blocks (la vue où l'on voit les cartes de référence).

Pour brancher l'app sur cette fixture :

```bash
cd edito-thumbnail && npm install
CONTENTFUL_ACCESS_TOKEN=<CMA token> \
CONTENTFUL_ORG_ID=<org id> \
CONTENTFUL_SPACE_ID=ovwrfri4z4es \
CONTENTFUL_ENV_ID=main \
CONTENTFUL_TARGET_CT=demoEditoBlock \
npm run setup
```

Ensuite, ouvrir chaque block une fois (ou laisser l'auto-sync agir) : le champ `thumbnail` se remplit et les cartes de la page parente affichent le visuel.

## Développement local

```bash
npm install
npm run dev   # http://localhost:3002
```

Pointer l'URL du bundle de l'App Definition vers `http://localhost:3002` pendant le dev.
