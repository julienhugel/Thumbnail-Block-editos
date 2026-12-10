# Brand Picker — App Contentful

App [App Framework](https://www.contentful.com/developers/docs/extensibility/app-framework/) qui ajoute, dans la **sidebar (menu de droite)** des entrées, un sélecteur pour **choisir la marque**. La valeur sélectionnée est enregistrée dans un champ de l'entrée.

- **Emplacements** : `Entry sidebar` (le sélecteur) + `App configuration` (écran de config).
- **Espace cible** : `ovwrfri4z4es` (environnement `main`).
- **Stack** : Vite + React + TypeScript, `@contentful/app-sdk`, `@contentful/react-apps-toolkit`, Forma 36.

## Fonctionnement

- Les marques proposées sont **lues dynamiquement depuis le content type `brand`** (champ d'affichage `name`).
- La marque choisie est **enregistrée comme référence** vers l'entrée Brand — ce qui la rend filtrable efficacement via la Content Delivery API (`fields.brand.sys.id[in]=…` / `links_to_entry`).
- L'app **détecte automatiquement le type du champ cible** (`brand`) :
  - **Référence** (`Link` → brand) : stocke un lien unique (ex. `productModel`).
  - **Liste de références** (`Array<Link>`) : cases à cocher multi-sélection (ex. `knowledgeArticle`).
  - **Texte court** (`Symbol`) : stocke le nom (repli hérité).
- Content type source, champ d'affichage et champ cible sont configurables dans l'écran de configuration.

## Modèle de contenu Group SEB (knowledge base)

Créé et publié dans `ovwrfri4z4es` via `scripts/create-model.mjs` (d'après le *Group SEB Contentful Knowledge Base Search Guide*) :
`brand`, `market`, `applianceFamily`, `productModel`, `manualDocument`, `topicIntent`, `knowledgeArticle`.

Données de base semées via `scripts/seed-seb.mjs` : marques (Tefal, Krups, Rowenta, Moulinex, SEB, WMF), intents, familles d'appareils, marchés (UK, FR).

La marque est une **dimension de recherche de premier ordre** (référence), conformément aux recommandations du guide.

## Développement local

```bash
npm install
npm run dev   # http://localhost:3000
```

Pour tester dans Contentful, on peut pointer l'URL du bundle de l'app définition vers `http://localhost:3000` pendant le dev.

## Déploiement (créer l'app dans l'organisation + installer)

### 1. Créer l'App Definition dans l'organisation

```bash
npm run create-app-definition
```

Le wizard demande de se connecter (token CMA / navigateur), puis :
- choisir **l'organisation** ;
- nommer l'app (ex. `Brand Picker`) ;
- cocher les emplacements **App configuration** et **Entry sidebar** ;
- laisser « Hosted by Contentful ».

Cela crée un fichier `.contentful-app-manifest.json` / met à jour `.env` avec l'`APP_DEFINITION_ID` et l'`ORG_ID`.

### 2. Builder et uploader le bundle

```bash
npm run deploy
```

(équivaut à `npm run build` puis `npm run upload`). Sélectionner « activer » le bundle quand demandé.

### 3. Installer l'app dans l'espace

Dans Contentful : **Apps → Manage apps → (Brand Picker) → Install**, sur l'espace `ovwrfri4z4es` / env `main`.
Puis, dans les **content types** voulus, onglet **Sidebar**, ajouter le widget « Brand Picker ».

### CI / non-interactif

```bash
CONTENTFUL_ORG_ID=... \
CONTENTFUL_APP_DEF_ID=... \
CONTENTFUL_ACCESS_TOKEN=... \
npm run upload-ci
```

## Champ de destination

Pour que la marque soit persistée, le type de contenu doit avoir un champ **Short text** avec l'identifiant configuré (`brand` par défaut). On peut aussi pointer l'app vers un champ existant via l'écran de configuration.
